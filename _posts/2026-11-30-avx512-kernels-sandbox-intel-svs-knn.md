---
layout: post
title: "Faster vector search in OpenSearch: AVX-512 optimizations and the Intel SVS engine"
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
meta_description: Learn how AVX-512 kernels speed up cosine similarity and add BF16 scalar quantization in OpenSearch k-NN, and how Intel SVS, the first engine in the new k-NN sandbox, compares to Faiss HNSW at matched recall.
excerpt: "OpenSearch k-NN adds native AVX-512 cosine scoring, BF16 scalar quantization, and a new sandbox for experimental engines. The first sandbox engine, Intel SVS, delivered 1.5–2.6x the query throughput of a Faiss HNSW index that stores FP16 vectors at matched recall, while using 37%–40% less graph memory."
---

Every vector search query repeats one operation many times. The operation compares the query with a stored vector. The faster the comparison runs, the more queries the same hardware can serve. On modern CPUs, two factors can affect the speed of these comparisons. First, for some distance metrics and data types, the comparison doesn't use the processor's fastest instructions. Second, the processor can perform mathematical operations faster than memory can deliver the vectors, which leaves the processor waiting for data. In this blog post, we'll describe the improvements to the OpenSearch k-NN plugin that address both factors.

To use the processor's fastest instructions for vector comparisons, we made two changes to the C++ single instruction, multiple data (SIMD) kernels that the k-NN plugin's memory-optimized search uses to compare queries with quantized and half-precision vectors. The first change adds native SIMD support for cosine similarity. The second adds BFloat16 (BF16) scalar quantization to the Faiss engine. BF16 can offer higher throughput than half-precision floating point (FP16), at some cost in recall. Both changes are available in OpenSearch 3.9 and later and increase the number of queries that existing Advanced Vector Extensions 512 (AVX-512) cores can serve.

To reduce the time that the processor spends waiting for memory, we added Intel Scalable Vector Search (SVS), a single-layer graph engine that compresses vectors within the index. SVS is the first engine in a new k-NN sandbox for developing experimental engines. Sandbox engines are built and tested using the project's continuous integration (CI) and are subject to code review but are excluded from the default build. At matched recall on three datasets of 5--10 million vectors, SVS delivered **1.5--2.6x the query throughput of a Faiss Hierarchical Navigable Small World (HNSW) index that stores FP16 vectors while using 37%--40% less graph memory**.

## Adding native SIMD support for cosine similarity

Cosine similarity is one of the most widely used metrics in vector search, but the SIMD scorer that memory-optimized search uses didn't compute cosine scores directly for scalar-quantized (SQ) or FP16 vectors.

For SQ vectors, the SIMD scorer computed dot products in vector registers, but the final score adjustment, `(1 + dot) / 2`, ran in a separate post-processing step outside the kernel. For FP16 vectors, cosine similarity entirely bypassed the SIMD kernels and ran in Lucene's scalar delegate, leaving 512-bit vector units unused.

To provide a native cosine execution path, [PR #3386](https://github.com/opensearch-project/k-NN/pull/3386) added the `FP16_COSINE` and `SQ_COSINE` similarity types, which apply the `(1 + dot) / 2` transformation in the SIMD kernel. The kernel returns final scores in the `[0, 1]` range, so no additional memory passes or post-processing loops are needed.

On processors that support AVX-512 FP16, `FP16_COSINE` now uses a dedicated kernel that calls `_mm512_fmadd_ph` and packs 32 FP16 elements into each 512-bit register. Accumulating the dot product directly in FP16 registers is numerically safe because cosine inputs are guaranteed to be unit length (L2 normalized). Internally, we replaced the `bool IsMaxIP` template parameter with `enum class SQMetricMode { MAX_IP, L2, COSINE }` and added the new kernels to the AVX-512, ARM NEON, and scalar dispatch tables.

To measure the effect of native cosine scoring, we ran the Cohere-10M benchmark using cosine similarity with FP16 and SQ 32x vectors. The following table shows the benchmarking results with and without native SIMD cosine scoring.

| Vector encoding | Without native cosine scoring | With native cosine scoring | Throughput change | Latency change |
| :--- | :--- | :--- | :--- | :--- |
| FP16 | 299.72 QPS | 329.87 QPS | +10.06% (min QPS +15.61%) | p50: -7.83%, p99: -10.89% |
| SQ 32x | 131.45 QPS | 133.09 QPS | +1.25% | p99.9: -4.68% |

The results reflect a more substantial improvement in throughput for FP16 vectors than for SQ vectors. For FP16, the average number of queries per second (QPS) increases by 10% and the minimum increases by 16% because cosine similarity scoring for FP16 vectors now runs in a 512-bit SIMD kernel instead of the unaccelerated fallback. For SQ vectors, cosine similarity scoring already computed the dot product in SIMD, so moving the score formula into the kernel simplified the code but only modestly increased throughput.

## Supporting BF16 scalar quantization in Faiss

Although kernel optimization improves throughput, memory usage is often the main concern for large vector indexes. Compared to uncompressed 32-bit floating point (FP32), 16-bit scalar quantization reduces memory usage by half, so a node can keep twice as many vectors in memory.

Before OpenSearch 3.9, Faiss indexes in OpenSearch k-NN supported only the FP16 format for 16-bit scalar quantization. FP16 uses 10 bits for the mantissa and only 5 bits for the exponent, which limits the range of FP16 values. Embeddings with wide variance or extreme outliers can contain values outside this range. These values require clipping, leading to distortion.

In [PR #3190](https://github.com/opensearch-project/k-NN/pull/3190), we added `bf16` as a Faiss SQ encoder. BF16 allocates the 16 bits differently: it keeps FP32's 8-bit exponent and reduces the mantissa to 7 bits. Because BF16 has the same dynamic range as FP32, it doesn't require clipping (in fact, the encoder explicitly rejects `clip=true`). 

To accelerate BF16 distance computation at runtime, we introduced processor-specific kernel paths that store the query in a reusable, page-aligned buffer. On processors that support AVX-512 BF16 (such as Intel Sapphire Rapids), inner product computation uses the native dot product instruction (`_mm512_dpbf16_ps`). On processors that support AVX-512 but not the BF16 extension, vectors are converted to FP32 for computation. L2 distance computation also converts vectors to FP32 on all architectures because x86 processors lack a dedicated BF16 subtraction instruction. In isolated microbenchmarks, the native AVX-512 BF16 inner product path is up to **45% faster** than the AVX-512 FP32 path.

To measure how BF16 quantization affects throughput and recall for complete searches, we ran the Cohere-10M benchmark using cosine similarity (`m=16`, `ef_construction=256`). We performed multiple test iterations at two `ef_search` values and compared the results to those of the FP16 and unquantized FP32 formats. The `ef_search` parameter specifies the number of candidates that HNSW considers during search. Higher `ef_search` values increase recall but reduce throughput. The following table shows the benchmarking results.

| `ef_search` | Quantization | Average QPS | Recall@100 |
| :--- | :--- | :--- | :--- |
| 256 | None (FP32) | 4,679.4 ± 36.1 | 0.9390 |
| 256 | FP16 | 5,177.7 ± 65.3 | 0.9392 |
| 256 | **BF16** | **5,286.0 ± 13.4** | **0.9316** |
| 512 | None (FP32) | 2,889.4 ± 365.0 | 0.9684 |
| 512 | **FP16** | **3,670.4 ± 115.3** | **0.9676** |
| 512 | BF16 | 3,473.5 ± 204.5 | 0.9568 |

The results demonstrate the trade-offs between throughput and recall. At `ef_search=256`, BF16 shows the highest throughput---about 13% higher than uncompressed FP32 and about 2% higher than FP16---while exhibiting the lowest variance. However, BF16's truncated mantissa reduces recall by 0.0076 compared to FP16 (0.9316 for BF16 and 0.9392 for FP16). At `ef_search=512`, FP16 has both higher QPS and higher recall than BF16.

## Creating a sandbox for experimental engines

Before September 2026, every engine in OpenSearch (Faiss, Lucene, and NMSLIB) was hardcoded into the k-NN plugin. Integrating another engine required changing core code, and an experimental engine could not be added to the repository without becoming part of every build. [Issue #3283](https://github.com/opensearch-project/k-NN/issues/3283) proposed creating a sandbox in the k-NN repository for experimental algorithms and optimizations that are not yet production ready. The proposal was implemented using two pull requests. [PR #3437](https://github.com/opensearch-project/k-NN/pull/3437) introduced generic engine extension points and an optional build flag for sandbox engines. [PR #3551](https://github.com/opensearch-project/k-NN/pull/3551) integrated Intel SVS as the first sandbox engine without any SVS-specific code in the plugin's core code. Like the [OpenSearch core sandbox](https://github.com/opensearch-project/OpenSearch/tree/main/sandbox), the k-NN sandbox keeps new engines in the main repository. The new engines are reviewed, built, and tested but are not included in the default build.

To build an experimental engine, specify the Gradle flag `-Pknn.sandbox.enabled=true`. When the flag is set, each sandbox engine (_tenant_) is packaged as a separate JAR in the k-NN plugin, and its Java Native Interface (JNI) library is built separately. The sandbox provides the following extension points:

- **Engine layer**: A tenant registers as a Java service, declares its capabilities as flags, and becomes an engine that you can select by name in a mapping. If a tenant fails to load, the plugin logs a warning and skips it, so a defective experimental JAR does not cause the node to fail.
- **JNI layer**: A tenant provides its own native library and performs its own native index operations, so the existing Faiss and NMSLIB JNI code remains unchanged. For SVS, the library is `libopensearchknn_svs*.so`, built from an SVS-enabled version of Faiss.
- **Query layer**: A tenant declares and validates its own query-time `method_parameters` (for SVS, `search_window_size` and `search_buffer_capacity`). Nodes that don't recognize a parameter reject the query instead of ignoring the parameter.

The extension points are included in every build and have no effect until an engine registers.

A pure-Java test engine in the `sandbox/common` directory tests all three extension points in CI on every pull request. The test engine is also the reference implementation for the tenant guide in [`sandbox/README.md`](https://github.com/opensearch-project/k-NN/blob/main/sandbox/README.md).

## Introducing Intel SVS, the first sandbox engine

[Intel SVS](https://github.com/intel/ScalableVectorSearch) combines a **Vamana** graph (a single-layer proximity graph, as opposed to the multi-layer HNSW graph) with compression applied within the index. Locally adaptive vector quantization (**LVQ**) is scalar quantization that sets bounds for each vector instead of configuring them once for the whole dataset or for each dimension, so each vector uses the full range of its 4 or 8 bits per dimension. At 8 bits, an LVQ vector is a quarter of the FP32 size; at 4 bits, it's an eighth. **LeanVec** adds dimensionality reduction before LVQ for high-dimensional embeddings: it projects each vector to fewer dimensions using a transformation learned from the data and then applies LVQ. Both techniques are already used in production: [Redis Query Engine](https://redis.io/blog/tech-dive-comprehensive-compression-leveraging-quantization-and-dimensionality-reduction/) has supported SVS-Vamana with LVQ and LeanVec since September 2025, and SVS is integrated into the [main Faiss project](https://github.com/facebookresearch/faiss/wiki/CPU-Faiss---Intel-SVS-%E2%80%90-Overview). Redis recommends LeanVec for embeddings of 768 or more dimensions, which includes all three datasets in the following benchmarks.

Graph search on these datasets is limited by the speed of memory access rather than computation. Each time the search moves to a node in the graph, it reads the vectors of the node's neighbors from memory to compute their distances to the query. Compression reduces the amount of data read at each node, so the search runs faster. The LeanVec 4x8 configuration that we benchmarked traverses the graph using 4-bit vectors with a quarter of the dimensions (192 instead of 768 for Cohere). It then reranks the remaining candidates using an 8-bit copy of the full vector that is stored in the same index (`primary_bits` and `residual_bits` in the index mapping). Neither step reads an FP32 vector.

LVQ and LeanVec are supported only on Intel CPUs. The Vamana graph itself, using the `flat` or `sq` encoder, is not limited to Intel CPUs.

Because SVS is a sandbox tenant, it is not part of any released OpenSearch distribution. We measured all SVS results in the following sections by running the k-NN plugin built from source against a snapshot build of OpenSearch core. We built the plugin from the public `3.9.0.0` release tag using `-Pknn.sandbox.enabled=true`.

## Comparing SVS and HNSW performance

We compared two configurations: HNSW-FP16, a Faiss HNSW index that stores FP16 vectors, and SVS LeanVec, an SVS Vamana index that uses LeanVec compression. We used three datasets: Cohere (768 dimensions, 10 million vectors), BioASQ (1,024 dimensions, 10 million vectors), and OpenAI (1,536 dimensions, 5 million vectors). 

Throughput comparisons are meaningful only at matched recall, so we calibrated recall first. We tuned both configurations to recall@100 = 0.95 ± 0.005 against brute-force ground truth on indexes merged to one segment per shard. The cluster consisted of two `r8i.4xlarge` data nodes (16 vCPU, 128 GiB, Intel Xeon 6; 32 GiB heap). OpenSearch Benchmark ran on one `m7i.16xlarge` instance. We ran the full benchmark twice, and the second run produced throughput values within 2.5% of the first one for every configuration.

The following table lists the build and query parameter values that produced recall@100 = 0.95 for each configuration.

| Configuration | Build parameters | Query parameter | Cohere | BioASQ | OpenAI |
| :--- | :--- | :--- | :--- | :--- | :--- |
| HNSW-FP16 | Faiss HNSW, `m=32`, `ef_construction=100`, `sq` encoder (`fp16` type) | `ef_search` | 256 | 480 | 96 |
| SVS LeanVec | `svs_vamana`, `degree=64`, `construction_window_size=100`, LeanVec 4x8 reduced to D/4 dimensions | `search_window_size` (buffer capacity = 1.5 x window size) | 144 | 448 | 80 |

The following figure compares throughput and graph memory for SVS LeanVec and HNSW-FP16 at recall@100 = 0.95.

![Bar charts comparing SVS LeanVec with HNSW-FP16 at recall@100 of 0.95: throughput is 2.6x, 1.6x, and 1.5x higher and graph memory per node is 37%, 38%, and 40% lower on the Cohere 768D, BioASQ 1024D, and OpenAI 1536D datasets](/assets/media/blog-images/2026-11-30-avx512-kernels-sandbox-intel-svs-knn/svs-vs-hnsw-matched-recall.png){:class="img-centered"}

*Figure 1: Both configurations calibrated to recall@100 = 0.95 ± 0.005 on force-merged indexes, two `r8i.4xlarge` data nodes. The labels above each pair show the SVS-to-HNSW throughput ratio (left) and the change in graph memory (right).*

The following table lists throughput and graph memory for each dataset at recall@100 = 0.95.

| Workload | HNSW-FP16 QPS | SVS LeanVec QPS | Throughput ratio (SVS/HNSW) | Graph memory per node |
| :--- | :--- | :--- | :--- | :--- |
| Cohere 768D, 10M | 2,804 (recall 0.9513) | 7,194 (recall 0.9493) | 2.6x | 16.9 → 10.7 GiB (-37%) |
| BioASQ 1024D, 10M | 2,126 (recall 0.9481) | 3,435 (recall 0.9541) | 1.6x | 21.7 → 13.4 GiB (-38%) |
| OpenAI 1536D, 5M | 4,270 (recall 0.9517) | 6,413 (recall 0.9527) | 1.5x | 15.6 → 9.4 GiB (-40%) |

The following table lists p50 and p99 latency at 200 concurrent clients.

| Workload | HNSW-FP16 p50 (ms) | HNSW-FP16 p99 (ms) | SVS LeanVec p50 (ms) | SVS LeanVec p99 (ms) |
| :--- | :--- | :--- | :--- | :--- |
| Cohere 768D, 10M | 66.5 | 118.1 | 20.3 | 68.9 |
| BioASQ 1024D, 10M | 84.7 | 151.5 | 52.3 | 84.6 |
| OpenAI 1536D, 5M | 38.6 | 86.7 | 19.5 | 86.6 |

At matched recall, SVS LeanVec delivers **1.5--2.6x the throughput of HNSW-FP16 while using 37%--40% less graph memory**. Additionally, SVS reduces p50 latency by 38%--69% on every dataset and reduces p99 latency by 42% on Cohere and 44% on BioASQ. On OpenAI, p99 latency is the same for both configurations. At recall@100 = 0.95, SVS delivers 2.5--4x higher query throughput per GiB of graph memory than HNSW-FP16 (672 compared to 166 on Cohere).

We also measured throughput for the Cohere dataset at four recall@100 targets. The following table shows the results.

| Recall@100 (Cohere 768D, 10M) | HNSW-FP16 QPS | SVS LeanVec QPS | Throughput ratio (SVS/HNSW) |
| :--- | :--- | :--- | :--- |
| 0.90 | 4,355 | 8,431 | 1.9x |
| 0.95 | 2,804 | 7,194 | 2.6x |
| 0.98 | 1,222 | 5,145 | 4.2x |
| 0.99 | 693 | 2,355 | 3.4x |

The SVS throughput advantage over HNSW-FP16 increases as the target recall rises from 0.90 to 0.98. This is because HNSW traverses full-dimension FP16 vectors, while SVS traverses 4-bit reduced vectors and reranks the candidates using 8-bit copies of the full vectors stored in the same index. At recall 0.98, HNSW-FP16 serves fewer than 1,300 queries per second, and SVS serves more than 5,000. At recall 0.99, throughput decreases for both configurations, but SVS still provides 3.4x the throughput of HNSW-FP16 and 5.4x the throughput per GiB of graph memory. SVS graph memory remains constant during the query phase in every configuration because no full-precision vectors are read at query time.

## Choosing a configuration

To select the best configuration for your use case, consider the following recommendations:

- **If you already use FP16 vectors**: In OpenSearch 3.9 and later, cosine similarity search on FP16 vectors provides about 10% higher throughput on processors that support AVX-512 FP16.
- **If you're evaluating FP16 and BF16 formats**: If your vectors span a wide dynamic range or your deployment requires maximum throughput at lower `ef_search` values, use BF16. If lower recall is unacceptable, use FP16.
- **If your primary goal is reducing HNSW memory usage**: Consider SVS LeanVec, which used 37%--40% less graph memory than HNSW-FP16 at matched recall in our benchmarks. To try SVS, build the k-NN plugin from source using `-Pknn.sandbox.enabled=true` against a snapshot build of OpenSearch core on an Intel host. Start with `dimensions` set to one quarter of your vector dimension and `knn.algo_param.index_thread_qty` set to your vCPU count. Then calibrate `search_window_size` to your recall target on your own data before comparing throughput. In our benchmarks, the calibrated values ranged from 80 to 448 across three datasets.

Regardless of your use case, always test your configuration on your own data. Performance improvements depend on the mathematical distribution of your embeddings and on your processor type. Processors such as Intel Sapphire Rapids support the AVX-512 FP16 and AVX-512 BF16 extensions, but older processors support only baseline AVX-512. Measure throughput, latency, and recall before choosing a production index configuration.

## What's next?

In this blog post, we presented search performance improvements provided by native SIMD cosine scoring, BF16 scalar quantization, and the Intel SVS engine. During our benchmarking, we also measured indexing throughput, build time, and merge memory for the SVS engine. We plan to publish the results of these additional tests in a future post.

To develop your own sandbox engine, review [`sandbox/README.md`](https://github.com/opensearch-project/k-NN/blob/main/sandbox/README.md), which describes the components of a tenant and how to add a tenant to the build. Then copy the test engine in the `sandbox/common` directory and use it to implement your tenant.

## Acknowledgments

We thank the following OpenSearch k-NN maintainers and contributors for their design feedback and code reviews:

- [Manasvi Goyal](https://github.com/ManasviGoyal)
- [Dooyong Kim](https://github.com/0ctopus13prime)
- [Kunal Kotwani](https://github.com/kotwanikunal)
- [Naveen Tatikonda](https://github.com/naveentatikonda)
- [Vikash Tiwari](https://github.com/Vikasht34)
