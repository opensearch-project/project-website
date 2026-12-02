---
layout: post
title: "Faster Kernels and a New Sandbox: AVX-512 Optimizations and Intel SVS in OpenSearch k-NN"
authors:
  - mulugetam
  - izaakk
  - vamshin
  - navneev
date: 2026-11-30
has_science_table: true
categories:
  - technical-posts
meta_keywords: OpenSearch k-NN, vector search performance, Intel AVX-512, FP16 vector search, BF16 scalar quantization, cosine similarity SIMD, Intel SVS, Scalable Vector Search, Vamana, LeanVec, LVQ, HNSW, k-NN sandbox
meta_description: Learn how AVX-512 kernels speed up cosine similarity and add BF16 scalar quantization in OpenSearch k-NN, and how Intel SVS, the first engine in the new k-NN sandbox, compares with Faiss HNSW at matched recall.
excerpt: "OpenSearch k-NN gets native AVX-512 cosine scoring, BF16 scalar quantization, and a new sandbox for experimental engines. Its first tenant, Intel SVS, delivered 1.5× to 2.6× the query throughput of Faiss HNSW with FP16 at matched recall while using 37% to 40% less graph memory."
---

Every vector search query repeats one operation over and over: comparing the query with a stored vector. The faster that comparison runs, the more queries the same hardware can serve. On modern CPUs it can lose speed in two ways. The processor can do the math faster than memory can deliver the vectors, so it waits; and for some distance metrics and data types, the comparison doesn't use the processor's fastest instructions.

We tackled the second issue with two pull requests to the plugin's native, memory-optimized scoring engine: the C++ SIMD layer that compares queries against millions of quantized and half-precision vectors. Both are available in OpenSearch 3.9 and later. The first brings first-class SIMD support to cosine similarity. The second expands our Faiss-backed storage options with BFloat16 (BF16) scalar quantization, introducing a distinct throughput-versus-recall trade-off.

Kernel-level tuning is only half of this story. Both halves pull on the same thread: getting more queries per second out of the same AVX-512 cores. The first half tightens the kernels we already ship. The second half opens the door to engines designed around compression from the start: the k-NN repository now has a sandbox, an in-tree home for experimental engines that get real CI and real reviews without touching what a default build ships. Its first tenant is Intel SVS (Scalable Vector Search), a single-layer graph engine with compression built in. At matched recall on three 5–10-million-vector datasets, SVS delivered **1.5× to 2.6× the query throughput of Faiss HNSW with FP16 while using 37% to 40% less graph memory**.

## Bringing native SIMD execution to cosine similarity

Cosine similarity is one of the most widely used metrics in vector search, but in the plugin's memory-optimized scoring engine, it had long been treated as an afterthought.

If you used scalar-quantized (SQ) vectors, the SIMD scorer ran dot products in vector registers, but the final score adjustment, `(1 + dot) / 2`, had to happen downstream in a separate post-processing step outside the kernel. FP16 was in an even worse spot: cosine bypassed SIMD kernels entirely and dropped straight into Lucene's scalar delegate, leaving 512-bit vector units completely untouched. Neither representation enjoyed a clean, native cosine execution path.

[PR #3386](https://github.com/opensearch-project/k-NN/pull/3386) resolved this disparity by introducing dedicated `FP16_COSINE` and `SQ_COSINE` similarity types that fold the `(1 + dot) / 2` transformation directly into the SIMD kernel. Callers receive finished `[0, 1]` scores immediately without supplementary memory passes or post-processing loops.

On processors supporting AVX-512 FP16, `FP16_COSINE` now binds to a dedicated kernel utilizing `_mm512_fmadd_ph`, packing 32 FP16 elements into each 512-bit register. Accumulating directly into FP16 registers is numerically safe here because cosine inputs are guaranteed to be unit-length (L2-normalized), eliminating the risk of dynamic range overflow. Under the hood, we replaced an unwieldy `bool IsMaxIP` template parameter with a clear `enum class SQMetricMode { MAX_IP, L2, COSINE }`, integrating the new kernels across AVX-512, ARM NEON, and scalar dispatch tables.

Evaluating Cohere-10M highlights the contrasting starting points of each format:

| Path | Before | After | Throughput delta | Latency delta |
|---|---|---|---|---|
| FP16 cosine | 299.72 QPS | 329.87 QPS | +10.06% (min QPS +15.61%) | p50: -7.83%, p99: -10.89% |
| SQ 32x cosine | 131.45 QPS | 133.09 QPS | +1.25% | p99.9: -4.68% |

The asymmetry reflects the architectural shift. FP16 jumped by over 10% in average QPS and nearly 16% in minimum QPS because it graduated from an unaccelerated fallback to a true 512-bit SIMD implementation. In contrast, SQ cosine was already executing its dot product in SIMD; moving a single scalar formula inside the kernel yielded a tidy code cleanup, but only minor throughput movement.

## Broadening 16-bit storage with BF16 scalar quantization

While tuning existing kernels delivers reliable wins, storage footprint is often the primary concern in large-scale vector deployments. Scalar quantization halves the memory footprint compared to uncompressed FP32, making it much easier to keep indexes memory-resident. Until recently, however, Faiss-backed indexes in OpenSearch k-NN offered only FP16 for 16-bit scalar quantization.

FP16 reserves 10 bits for mantissa precision and only 5 bits for its exponent. When embeddings exhibit wide variance or pronounced outliers, values can easily exceed that narrow dynamic range, requiring clipping strategies that introduce distortion.

With [PR #3190](https://github.com/opensearch-project/k-NN/pull/3190), we registered `bf16` as a first-class Faiss SQ encoder. BFloat16 takes an alternate approach to 16 bits: it mirrors FP32's 8-bit exponent and reduces the mantissa to 7 bits. Because it shares the exact dynamic range of single-precision floats, BF16 eliminates clipping concerns entirely (in fact, the encoder explicitly forbids `clip=true`).

To make this practical at runtime, we introduced hardware-tailored kernel paths that use a reusable, page-aligned query buffer. On processors supporting AVX-512 BF16 (such as Intel Sapphire Rapids), inner products take advantage of native dot-product instructions (`_mm512_dpbf16_ps`). On processors with baseline AVX-512 support without BF16 extensions, vectors are widened to FP32 during compute. (L2 distance similarly unpacks to FP32 across architectures, as modern x86 lacks a dedicated BF16 subtraction instruction.) In isolated microbenchmarks, the native AVX-512 BF16 inner product path outpaced the generic AVX-512 fallback route by up to **45%**.

To see how that translates to full searches, we ran Cohere-10M using cosine similarity (`m=16`, `ef_construction=256`) over multiple test iterations:

| `ef_search` | Quantization | Average QPS | Recall@100 |
|---|---|---|---|
| 256 | None (FP32) | 4,679.4 ± 36.1 | 0.9390 |
| 256 | FP16 | 5,177.7 ± 65.3 | 0.9392 |
| 256 | **BF16** | **5,286.0 ± 13.4** | **0.9316** |
| 512 | None (FP32) | 2,889.4 ± 365.0 | 0.9684 |
| 512 | **FP16** | **3,670.4 ± 115.3** | **0.9676** |
| 512 | BF16 | 3,473.5 ± 204.5 | 0.9568 |

The trade-offs here are instructive. At `ef_search=256`, BF16 sets the high-water mark for throughput, beating uncompressed FP32 by ~13% and edging past FP16 while maintaining tighter variance. But that speed comes at a price: its truncated mantissa costs roughly three-quarters of a recall point compared to FP16 (0.9316 vs. 0.9392). When search depth increases to `ef_search=512`, FP16 overtakes BF16 in raw QPS while preserving higher recall.

## Opening a sandbox for experimental engines

Until this year, every engine in OpenSearch k-NN (Faiss, Lucene, NMSLIB) was hard-coded into the plugin. Adding a fourth meant changing core code, and an unproven engine had nowhere to live while it was being proved. The sandbox proposal in [issue #3283](https://github.com/opensearch-project/k-NN/issues/3283) fixed that in two steps: [PR #3437](https://github.com/opensearch-project/k-NN/pull/3437) added generic engine extension points and an opt-in build, and [PR #3551](https://github.com/opensearch-project/k-NN/pull/3551) added the first tenant, Intel SVS, with no SVS-specific code in core (both merged in September 2026). Like the [OpenSearch core sandbox](https://github.com/opensearch-project/OpenSearch/tree/main/sandbox), it gives new engines a home in the main repository with the project's CI and code review, it needs a flag to build, and it is not included in the default build.

That flag is one Gradle property, `-Pknn.sandbox.enabled=true`; with it, each tenant is bundled as its own jar with its own JNI library. The extension points themselves are part of every build and do nothing until an engine registers:

- **Engine layer**. A tenant registers as a Java service and becomes an engine selectable by name in a mapping, with its capabilities declared as flags. A broken tenant is skipped with a warning, so one bad experimental jar cannot take a node down.
- **JNI layer**. A tenant ships its own native library and handles the native index operations itself; the Faiss and NMSLIB paths are untouched. For SVS that library is `libopensearchknn_svs*.so`, built from an SVS-enabled Faiss.
- **Query layer**. A tenant declares and validates its own query-time `method_parameters` (for SVS, `search_window_size` and `search_buffer_capacity`); nodes that do not understand one reject the query rather than dropping it.

A pure-Java fixture engine under `sandbox/common` exercises all three contracts in CI on every pull request and is the reference for the tenant walkthrough in `sandbox/README.md`.

## Landing the first tenant: Intel SVS

[Intel SVS](https://github.com/intel/ScalableVectorSearch) pairs a **Vamana** graph (a single-layer proximity graph, where HNSW is multi-layer) with compression that lives inside the index. **LVQ** (locally-adaptive vector quantization) is scalar quantization with the bounds set per vector rather than once for the whole dataset or per dimension, so each vector uses the full range of its 4 or 8 bits per dimension; at 8 bits that is a quarter of the float32 size, at 4 bits an eighth. **LeanVec** goes one step further for high-dimensional embeddings: it first projects each vector to fewer dimensions with a transformation learned from the data, then applies LVQ. Neither technique is new to production: [Redis Query Engine](https://redis.io/blog/tech-dive-comprehensive-compression-leveraging-quantization-and-dimensionality-reduction/) has shipped SVS-Vamana with LVQ and LeanVec since September 2025, and SVS is integrated into [Faiss upstream](https://github.com/facebookresearch/faiss/wiki/CPU-Faiss---Intel-SVS-%E2%80%90-Overview). Redis recommends LeanVec from 768 dimensions up, which covers all three datasets below.

The bottleneck is memory, not arithmetic, and compression shrinks what every hop of a graph search has to read. The LeanVec 4×8 configuration we benchmark walks the graph on 4-bit vectors with a quarter of the dimensions (192 instead of 768 on Cohere) and reranks the surviving candidates against an 8-bit copy of the full vector kept in the same index (`primary_bits` and `residual_bits` in the index mapping). Neither step reads a float32 vector.

LVQ and LeanVec are available on Intel CPUs only; the Vamana graph itself, with the `flat` and `sq` encoders, is not limited to Intel CPUs.

SVS is a sandbox tenant, so no released OpenSearch distribution contains it yet. Every SVS number below comes from the public `3.9.0.0` tag, built from source with `-Pknn.sandbox.enabled=true` on a snapshot core.

## Measuring SVS against HNSW at matched recall

Throughput is not comparable without matched recall, so we fix recall first: both engines are tuned to recall@100 = 0.95 ± 0.005 against brute-force ground truth, on indexes merged to one segment per shard. The cluster is two `r8i.4xlarge` data nodes (16 vCPU, 128 GiB, Intel Xeon 6; 32 GiB heap) driven by one `m7i.16xlarge` OpenSearch Benchmark client. A second run agreed with every throughput number within 2.5%.

| Engine | Build parameters | Query knob at recall 0.95 (Cohere/BioASQ/OpenAI) |
|---|---|---|
| HNSW-FP16 | Faiss HNSW, `m=32`, `ef_construction=100`, SQ fp16 encoder | `ef_search` 256/480/96 |
| SVS LeanVec | `svs_vamana`, degree 64, `construction_window_size=100`, LeanVec 4×8 at D/4 | `search_window_size` 144/448/80 (buffer 1.5× the window) |

![Bar charts comparing SVS LeanVec with HNSW-FP16 at recall@100 of 0.95: throughput is 2.6×, 1.6×, and 1.5× higher and graph memory per node is 37%, 38%, and 40% lower on the Cohere 768D, BioASQ 1024D, and OpenAI 1536D datasets](/assets/media/blog-images/2026-11-30-avx512-kernels-sandbox-intel-svs-knn/svs-vs-hnsw-matched-recall.png){:class="img-centered"}

*Figure 1: Both engines calibrated to recall@100 = 0.95 ± 0.005 on force-merged indexes, two r8i.4xlarge data nodes. Labels above each pair: SVS ÷ HNSW throughput (left) and graph-memory change (right).*

At the 0.95 operating point:

| Workload | HNSW-FP16 QPS | SVS LeanVec QPS | SVS/HNSW | Graph memory per node |
|---|---|---|---|---|
| Cohere 768D, 10M | 2,804 (recall 0.9513) | 7,194 (recall 0.9493) | 2.6× | 16.9 → 10.7 GiB (-37%) |
| BioASQ 1024D, 10M | 2,126 (recall 0.9481) | 3,435 (recall 0.9541) | 1.6× | 21.7 → 13.4 GiB (-38%) |
| OpenAI 1536D, 5M | 4,270 (recall 0.9517) | 6,413 (recall 0.9527) | 1.5× | 15.6 → 9.4 GiB (-40%) |

| Latency at 200 clients, p50/p99 (ms) | HNSW-FP16 | SVS LeanVec |
|---|---|---|
| Cohere 768D, 10M | 66.5/118.1 | 20.3/68.9 |
| BioASQ 1024D, 10M | 84.7/151.5 | 52.3/84.6 |
| OpenAI 1536D, 5M | 38.6/86.7 | 19.5/86.6 |

At matched recall, SVS LeanVec delivered **1.5× to 2.6× the throughput of HNSW-FP16 with 37% to 40% less graph memory**, with p50 latency cut by 38% to 69% on every dataset and p99 cut by 42% on Cohere and 44% on BioASQ (equal on OpenAI). Divide throughput by graph memory per node and SVS served 2.5× to 4× as many queries per GiB as HNSW-FP16 at recall 0.95 (672 vs 166 on Cohere).

On Cohere the lead grows with recall up to 0.98, because HNSW walks full-dimension FP16 vectors while SVS walks 4-bit reduced vectors and reranks from the 8-bit copy it already holds:

| Recall@100 (Cohere 768D, 10M) | HNSW-FP16 QPS | SVS LeanVec QPS | SVS/HNSW |
|---|---|---|---|
| 0.90 | 4,355 | 8,431 | 1.9× |
| 0.95 | 2,804 | 7,194 | 2.6× |
| 0.98 | 1,222 | 5,145 | 4.2× |
| 0.99 | 693 | 2,355 | 3.4× |

At recall 0.98, HNSW-FP16 has fallen below 1,300 QPS while SVS still serves over 5,000; at 0.99 both engines slow and SVS keeps a 3.4× lead in throughput and 5.4× per GiB. SVS graph memory stayed flat through the query phase on every configuration: no full-precision vectors are read at query time.

This post covers search. Indexing throughput, build time, and the memory a merge needs are a story of their own; we have measured them and will publish them separately.

## Practical takeaways

- **If you already use FP16 vectors**: You get a ~10% throughput boost on cosine similarity if your processor supports AVX-512 FP16.
- **When evaluating FP16 vs. BF16**: BF16 is not an automatic replacement for FP16, but rather a specialized tool. If your vectors span broad dynamic ranges or your deployment demands peak throughput at lower `ef_search` thresholds, BF16 is an appealing choice. If your accuracy budget cannot afford a dip in recall, FP16 remains the more balanced 16-bit format.
- **Always test on your own data**: Processor support for newer vector extensions (such as AVX-512 FP16 and AVX-512 BF16 on architectures like Sapphire Rapids, versus older processors with only baseline AVX-512) and the mathematical distribution of your embeddings will ultimately dictate the gains. Profile throughput, latency, and recall together before settling on production index configurations.
- **If HNSW memory is your constraint**: At matched recall, SVS LeanVec served 1.5× to 2.6× the throughput of HNSW-FP16 in 37% to 40% less graph memory, and on Cohere the lead grew to over 4× at recall 0.98. To try it, build the k-NN plugin from source with `-Pknn.sandbox.enabled=true` on a snapshot core on an Intel host, start with `dimensions` at one quarter of your vector dimension and `knn.algo_param.index_thread_qty` at your vCPU count, and calibrate `search_window_size` to your recall target on your own data before comparing throughput (we needed 80 to 448 across three datasets).
- **If you have an engine idea of your own**: `sandbox/README.md` walks through the anatomy of a tenant, and the fixture engine under `sandbox/common` is a complete working example you can copy.

## Acknowledgments

We thank the following OpenSearch k-NN maintainers and contributors for their design feedback and code reviews on the work described in this post:

- [Manasvi Goyal](https://github.com/ManasviGoyal)
- [Dooyong Kim](https://github.com/0ctopus13prime)
- [Kunal Kotwani](https://github.com/kotwanikunal)
- [Naveen Tatikonda](https://github.com/naveentatikonda)
- [Vikash Tiwari](https://github.com/Vikasht34)
