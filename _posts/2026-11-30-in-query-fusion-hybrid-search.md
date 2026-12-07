---
layout: post
title: "Hybrid search is now composable: In-query fusion in OpenSearch 3.10"
authors:
  - gaievski
  - seanzheng
  - kolchfa
date: 2026-11-30
categories:
  - technical-posts
meta_keywords: hybrid search, hybrid query, fusion mode, in-query fusion, rescore, function_score, search relevance, OpenSearch 3.10
meta_description: Use in-query fusion in OpenSearch 3.10 to nest hybrid queries inside other queries, combine several in one request, and rescore the fused results.
excerpt: In-query fusion is a new execution mode for the hybrid query in OpenSearch 3.10 that you select for each query. A fused hybrid query can be nested in other queries, used more than once in a request, or rescored after fusion.
has_science_table: true
has_math: false
---

Consider a product catalog that combines lexical and vector search. You need to multiply a hybrid score by a product-rating signal, place an exact stock-keeping unit (SKU) match ahead of the fused list, blend title-focused and description-focused strategies in one request, and rerank the top candidates with a phrase query. Each of these operations has to act on the fused score.

Until now, none of these operations was possible: classic hybrid search fuses scores in a search pipeline between the query and fetch phases, so the hybrid query must be the top-level query, can't be wrapped in or combined with other queries, and its fused result can't be rescored.

OpenSearch 3.10 introduces in-query fusion, an execution mode that you select for each query and that fuses subquery scores during query rewrite. Add a `fusion` block to the existing `hybrid` query, and the fused score becomes a regular score that `function_score`, `dis_max`, `bool`, and `rescore` can all act on. A query that contains `fusion` is a fused hybrid query; one without it is a classic hybrid query.

## Why classic hybrid search must be the top-level query

Since its introduction in OpenSearch 2.10, the hybrid query has had to be the top-level query in a request. In classic hybrid search, a search pipeline's normalization or score ranker processor fuses subquery scores after the query phase. The examples in this post use a `products` index in which a [text-embedding ingest pipeline](https://docs.opensearch.org/latest/ingest-pipelines/processors/text-embedding/) populates the embedding fields.

Classic hybrid search builds one result list for each subquery on every shard. A phase-results processor on the coordinating node then normalizes the scores, combines the lists, and passes the ranked list to the fetch phase. Because the fused score does not exist during the main query, the hybrid query must be at the root. Its scoring configuration is stored in a search pipeline, and rescore operates on each subquery before normalization.

For example, OpenSearch rejects the following request, which wraps a classic hybrid query in `function_score`:

```json
POST /products/_search?search_pipeline=hybrid-minmax
{
  "query": {
    "function_score": {
      "query": {
        "hybrid": {
          "queries": [
            {
              "match": {
                "title": "walnut coffee table"
              }
            },
            {
              "neural": {
                "title_embedding": {
                  "query_text": "walnut coffee table",
                  "model_id": "<model_id>",
                  "k": 100
                }
              }
            }
          ]
        }
      },
      "functions": [
        {
          "field_value_factor": {
            "field": "average_rating",
            "modifier": "log1p",
            "missing": 1
          }
        }
      ],
      "boost_mode": "multiply"
    }
  }
}
```

Each of the four requirements fails for the same reason:

- **Rating signal:** An enclosing `function_score` is rejected, as the preceding request shows; so is `constant_score`.
- **SKU match:** Putting the hybrid query and a boosted SKU `term` query under `dis_max` is rejected too, while `bool` with a filter or `boosting` can silently bypass normalization rather than fail.
- **Two strategies in one request:** Two hybrid queries in one search body are rejected.
- **Phrase rerank:** Classic hybrid search has accepted `rescore` since OpenSearch 2.18, but it applies the rescorer to each subquery before normalization, so normalization can reduce the boost's effect.

## The `fusion` block

In-query fusion keeps the existing `hybrid` query and adds an optional `fusion` object. The documentation calls this execution mode *fusion mode*. It is enabled by default in OpenSearch 3.10, and all nodes in the cluster must run OpenSearch 3.10 or later.

The `fusion` object can specify the normalization and combination techniques inline, in which case the query doesn't require a search pipeline, or it can set `source` to `pipeline` to reuse the techniques from an existing search pipeline. The examples in the following sections use both forms. For all parameters, see [Fusion parameters](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#fusion-parameters).

A query without `fusion` uses classic execution, so existing search pipelines remain usable, and both modes can run in the same cluster.

### Sizing the fusion window

The `window_size` parameter sets the number of documents that each subquery contributes to fusion. The default is 100.

The window size is the main trade-off that in-query fusion introduces. Classic hybrid search pools each shard's own top list, so its candidate pool grows with the shard count; in-query fusion keeps a single global top `window_size` instead. On a multi-shard index, the default window is therefore shallower than the classic hybrid search pool, and whether that shallower pool reduces relevance depends on how many relevant documents a query has.

The appropriate value depends on how many judged relevant documents each query has. A query with one or two relevant documents is unaffected by the default window; a shallow window reduces relevance the most for a query with hundreds of relevant documents, of which classic hybrid search recalls only a fraction. Recall@100 is a cheap proxy. The benchmarks later in this post measure relevance for each window; for the results, see [Choosing the fusion window](#choosing-the-fusion-window). For the window size limits and how the window interacts with `k` and `pagination_depth`, see [Candidate window size](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#candidate-window-size).

Leave headroom below the clause limit: the window is capped at `indices.query.bool.max_clause_count - 1`, 1,023 by default. Near that boundary, an exact hit count can fail at the shard level because the query's own clauses add to the window's clauses, so reduce the window as the number of query clauses increases.

## Fusing after or before the main query

The following diagram compares the two execution paths.

![Two flow diagrams. In classic hybrid search, every shard runs the subqueries and returns its top results per subquery; the coordinating node pools the per-shard lists and a search pipeline processor normalizes and combines them before the fetch phase, so the fused score exists only after the query phase. In in-query fusion, the coordinating node runs each subquery as its own search during query rewrite, keeps each subquery's global top window_size candidates, normalizes and combines them, and rewrites the hybrid query into a standard query that then runs on the shards with enclosing queries, sort, aggregations, and rescore; for a plain top-level request that second trip is not needed.](/assets/media/blog-images/2026-11-30-in-query-fusion-hybrid-search/figure-1-where-fusion-happens.png){:class="img-centered"}

Both modes fuse scores on the coordinating node with the same normalization and combination techniques; they differ in when fusion happens and which candidates it receives.

Classic hybrid search fuses after the main query. Each shard returns its top `size` (or `pagination_depth`) documents for each subquery. The coordinating node pools those lists, which hold up to *size × shards* candidates for each subquery, and the search pipeline's processor normalizes and combines them between the query and fetch phases. Nothing else in the request can use the fused score.

In-query fusion fuses before the main query, during query rewrite. The coordinating node runs each subquery as its own search across all shards and keeps its global top `window_size` candidates; routing, preference, timeout, point in time, and the hybrid query's own `filter` apply to these searches. It fuses those lists and replaces the hybrid query with a standard query: the ranked documents with their fused scores plus, when totals or aggregations need them, the remaining matches without a fused score. Enclosing queries, sort, aggregations, and rescore then run on that standard query.

For a plain top-level request, OpenSearch can assemble the page from the subquery results without a second round trip to the shards (default total-hits tracking can add a lightweight count request). Enclosing queries, several fused hybrid queries, rescore, aggregations, and sort need the second round trip.

In-query fusion uses a global window so that the size of the fused pool depends only on the number of subqueries and the window size. Each subquery contributes its global top `window_size` documents instead of *size × shards*. Fusing inside each shard ([Simplified hybrid query for self-contained shard-level hybrid search](https://github.com/opensearch-project/neural-search/issues/1777)) lost relevance as shards were added, and rebuilding the classic hybrid search pool for each shard requires one search for each subquery on each shard.

## Request shapes that use the fused score

The following examples address the four requirements from the catalog scenario, in order. Each of these request shapes needs the second round trip to the shards that a plain fused request can skip, so each one adds latency compared with a plain fused request. The following diagram shows the request shapes that can act on the fused score.

![Diagram of a hybrid query with fusion as a building block. Lexical and neural subqueries feed the fused hybrid query, whose fused score is used by four surrounding query shapes: function_score for business signals, dis_max to put an exact match first, bool.should or nesting to combine several strategies, and rescore to rerank the final candidates. A filter inside the hybrid query runs before fusion; the enclosing queries act after it.](/assets/media/blog-images/2026-11-30-in-query-fusion-hybrid-search/figure-2-building-block.png){:class="img-centered"}

Table 1 compares how each request shape behaves in the two modes.

**Table 1: Classic hybrid search and in-query fusion at a glance.**

| Request shape | Classic hybrid search | With `fusion` |
|---|---|---|
| Hybrid inside `function_score` or `dis_max` | Rejected. | The enclosing query scores the fused result. |
| Hybrid in `bool` with a filter, or in `boosting` | Not supported. Normalization may be bypassed. | The enclosing query scores the fused result. |
| Several hybrid queries in one request | Rejected. | Supported as sibling or nested fused hybrid queries. |
| `rescore` | Applied to each subquery before normalization. | Applied to the fused results. |

### Boost and combine with `function_score`, `dis_max`, `bool`, or `boosting`

Because fusion happens first, an enclosing `function_score` can operate on the fused score. The following request filters the results to in-stock products before fusion and then multiplies the fused score by a rating factor:

```json
POST /products/_search
{
  "query": {
    "function_score": {
      "query": {
        "hybrid": {
          "fusion": {
            "window_size": 300,
            "normalization": {
              "technique": "min_max"
            },
            "combination": {
              "technique": "arithmetic_mean",
              "parameters": {
                "weights": [0.3, 0.7]
              }
            }
          },
          "filter": {
            "term": {
              "in_stock": true
            }
          },
          "queries": [
            {
              "match": {
                "title": "walnut coffee table"
              }
            },
            {
              "neural": {
                "title_embedding": {
                  "query_text": "walnut coffee table",
                  "model_id": "<model_id>",
                  "k": 100
                }
              }
            }
          ]
        }
      },
      "functions": [
        {
          "field_value_factor": {
            "field": "average_rating",
            "modifier": "log1p",
            "missing": 1
          }
        }
      ],
      "boost_mode": "multiply"
    }
  }
}
```

The following request places an exact SKU match ahead of the fused results by combining a boosted `term` query on the `sku` field with the fused hybrid query in a `dis_max` query:

```json
POST /products/_search?search_pipeline=hybrid-minmax
{
  "size": 10,
  "query": {
    "dis_max": {
      "queries": [
        {
          "term": {
            "sku": {
              "value": "WCT-4823",
              "boost": 10
            }
          }
        },
        {
          "hybrid": {
            "fusion": {
              "source": "pipeline",
              "window_size": 300
            },
            "queries": [
              {
                "match": {
                  "title": "walnut coffee table"
                }
              },
              {
                "neural": {
                  "title_embedding": {
                    "query_text": "walnut coffee table",
                    "model_id": "<model_id>",
                    "k": 100
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

You can also use a `boosting` query to demote out-of-stock products. In contrast, the hybrid query's own `filter` runs before fusion, so use it to restrict which documents compete for the window.

A filter in an enclosing query runs after fusion and can remove documents from the window. For how this affects the results, see [Nesting a hybrid query](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#nesting-a-hybrid-query).

### Run several hybrid queries in one request

A request can contain multiple fused hybrid queries. For example, the following request fuses title signals in one hybrid query and description signals in another, and then combines the two fused scores using `bool.should`:

```json
POST /products/_search
{
  "size": 10,
  "query": {
    "bool": {
      "should": [
        {
          "hybrid": {
            "fusion": {
              "window_size": 300,
              "normalization": { "technique": "min_max" },
              "combination": {
                "technique": "arithmetic_mean",
                "parameters": { "weights": [0.3, 0.7] }
              }
            },
            "queries": [
              { "match": { "title": "walnut coffee table" } },
              {
                "neural": {
                  "title_embedding": {
                    "query_text": "walnut coffee table",
                    "model_id": "<model_id>",
                    "k": 100
                  }
                }
              }
            ]
          }
        },
        {
          "hybrid": {
            "fusion": {
              "window_size": 300,
              "normalization": { "technique": "min_max" },
              "combination": {
                "technique": "arithmetic_mean",
                "parameters": { "weights": [0.5, 0.5] }
              }
            },
            "queries": [
              { "match": { "description": "mid-century living room furniture" } },
              {
                "neural": {
                  "description_embedding": {
                    "query_text": "mid-century living room furniture",
                    "model_id": "<model_id>",
                    "k": 100
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

Each hybrid query has its own normalization, combination, and weights. A fused hybrid query can also be a direct subquery of another fused hybrid query, so you can apply fusion at more than one level. Keep score scales comparable when combining separately fused values: a reciprocal rank fusion (RRF) score is much smaller than a `min_max` arithmetic-mean score.

Sibling fused hybrid queries run concurrently, but each additional nesting level adds another round trip to the shards. The `plugins.neural_search.hybrid.fusion.max_leg_searches` setting limits the total number of subquery searches in a request. For more information, see [Related settings](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#related-settings).

### Rescore the fused results

Classic hybrid search already supports rescore, but it applies rescore to each subquery before normalization. In-query fusion changes the input to rescore: when the fused hybrid is the request's top-level query, a standard `query` rescorer reranks the already-fused window. The following request reranks the fused window using a phrase query:

```json
POST /products/_search?search_pipeline=hybrid-minmax
{
  "size": 10,
  "query": {
    "hybrid": {
      "fusion": {
        "source": "pipeline",
        "window_size": 300
      },
      "queries": [
        {
          "match": {
            "title": "walnut coffee table"
          }
        },
        {
          "neural": {
            "title_embedding": {
              "query_text": "walnut coffee table",
              "model_id": "<model_id>",
              "k": 100
            }
          }
        }
      ]
    }
  },
  "rescore": {
    "window_size": 300,
    "query": {
      "rescore_query": {
        "match_phrase": {
          "title": {
            "query": "walnut coffee table",
            "slop": 1
          }
        }
      },
      "query_weight": 1.0,
      "rescore_query_weight": 0.1
    }
  }
}
```

A post-fusion rescorer can promote a document that only one subquery returned above documents that both subqueries returned. It cannot add documents that fusion did not rank. For guidance on setting `rescore.window_size` and the rescore weights, see [Rescoring](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#rescoring).

The fused hybrid query must be the top-level query in a request that uses rescore, so you can't use the `function_score` rating boost and the phrase rescorer in the same request. Only the `query` rescorer type is supported, and you can chain multiple `query` rescorers.

## Moving a hybrid query to in-query fusion

You can migrate most hybrid queries by adding `fusion` to the query, either as `"fusion": "pipeline"` to keep the existing pipeline's techniques or as an inline `fusion` object. Result pages will differ from those of classic hybrid search, so compare rankings, totals, and tied-document order with your relevance judgments before you move traffic.

With `min_max`, the top 10 results overlapped with those of classic hybrid search on 66–90 percent of positions at the default window and 97–99 percent at matched depth. Pages end with the ranked documents: a request for a page beyond them returns a partial or empty page with HTTP status 200, whereas classic hybrid search returns HTTP status 400 beyond its `pagination_depth`. `hits.total` also differs: in-query fusion counts the union matched by the subqueries, up to the requested threshold and within an enclosing filter, while classic hybrid search can return a lower total when a shard's candidate queue fills.

Fusion mode doesn't yet support some features, including `min_max` normalization with lower or upper bounds, cross-cluster search, `terminate_after`, gRPC requests, and custom routing in which documents share an `_id` across different routing values. For more information, see [Limitations](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#limitations). For guidance on which mode fits a query, see [Choosing between a search pipeline and fusion mode](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/index/#choosing-between-a-search-pipeline-and-fusion-mode).

To disable in-query fusion for the entire cluster, for example, to roll back a migration, set the `plugins.neural_search.hybrid.fusion.enabled` setting to `false`. OpenSearch then rejects requests that contain `fusion` instead of running them as classic hybrid search. For more information, see [Disabling fusion mode](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#disabling-fusion-mode).

When `plugins.neural_search.stats_enabled` is `true`, `GET /_plugins/_neural/stats` reports request and technique counters. Stats are disabled by default.

## Benchmarking in-query fusion against classic hybrid search

We compared the modes with the same subqueries, techniques, and weights on eight public datasets. We measured whether in-query fusion preserves relevance, its latency cost for a plain top-level request, and how `window_size` trades candidate depth for latency.

In classic hybrid search, the k-NN `k` applies to each shard, while the fusion window is global, so we compared both the default window of 100 and a matched window near *k × shards*.

### Benchmark configuration

We ran the benchmarks on the OpenSearch 3.10 release build: three Amazon Elastic Compute Cloud (Amazon EC2) `r5.8xlarge` data nodes, two cluster manager nodes, 12 primary shards per index, no replicas, no force merge. Eight public datasets totaling 5.9 million documents were indexed with 768-dimensional `all-mpnet-base-v2` embeddings as Lucene Hierarchical Navigable Small World (HNSW) vectors with cosine similarity. Each request paired a `match` subquery with a `neural` subquery at `k = 100`, using `min_max` and `arithmetic_mean` at equal weights, so latency includes in-cluster model inference.

Relevance measurements used all judged queries. Latency measurements used the server-side `took` value with the request cache disabled, three repetitions, alternating between modes for each query, and up to 1,000 queries for each dataset.

### Relevance at matched candidate depth

The `window_size` parameter controls the trade-off between relevance and latency. The following table shows how normalized discounted cumulative gain at rank 10 (NDCG@10) changes with `window_size`.

**Table 2: NDCG@10 by dataset and fusion window, for in-query fusion and classic hybrid search.**

| Dataset (documents) | Classic | Fusion, window 100 | Fusion, window 200 | Fusion, window 400 | Fusion, window 1,023 |
|---|---:|---:|---:|---:|---:|
| NFCorpus (3,633) | 0.3642 | 0.3650 | 0.3664 | 0.3662 | 0.3640 |
| SciDocs (25,657) | 0.2132 | 0.2178 | 0.2159 | 0.2145 | 0.2139 |
| WANDS (42,994) | 0.7378 | 0.7170 | 0.7242 | 0.7311 | 0.7370 |
| FiQA (57,600) | 0.4373 | 0.4411 | 0.4422 | 0.4393 | 0.4361 |
| TREC-COVID (171,331) | 0.7253 | 0.6380 | 0.6605 | 0.6906 | 0.7281 |
| Amazon ESCI (482,105) | 0.3718 | 0.3637 | 0.3668 | 0.3689 | 0.3712 |
| Quora (522,931) | 0.8933 | 0.8934 | 0.8935 | 0.8936 | 0.8933 |
| DBPedia (4,635,922) | 0.3730 | 0.3631 | 0.3690 | 0.3720 | 0.3732 |

At the default window of 100, the size of the gap depends on how many judged relevant documents each query has, and corpus size has little effect. Quora, in which each query has one or two relevant documents, is unchanged. In TREC-COVID, each of the 50 queries has hundreds of judged relevant documents, and classic hybrid search returns only 14 percent of them in the top 100, so a window of 100 has the largest gap: 0.0873 NDCG@10 below classic hybrid search. DBPedia is nine times the size of the next-largest corpus and loses only 0.0099.

### Latency and the `track_total_hits` setting

For a plain top-level query at the default window (one without aggregations, sort, collapse, highlighting, or rescore), the latency difference depends on the `track_total_hits` setting. With `track_total_hits` disabled, in-query fusion skips the second round trip, and its p50 latency is at or below that of classic hybrid search on every dataset.

Requesting an exact count requires the second round trip, which adds 6.3–15.6 ms, most on the largest corpus. With one client the differences are smaller.

**Table 3: Server-side `took` in milliseconds at the default window, eight concurrent clients.** Percentiles are p50 / p90 / p99. The first pair has `track_total_hits` disabled; the second requests an exact total.

| Dataset | Classic | Fusion | Classic, exact total | Fusion, exact total |
|---|---:|---:|---:|---:|
| NFCorpus | 65 / 101 / 120 | 65 / 101 / 121 | 66 / 104 / 127 | 73 / 109 / 147 |
| SciDocs | 101 / 118 / 152 | 100 / 117 / 147 | 103 / 121 / 147 | 110 / 127 / 151 |
| WANDS | 67 / 88 / 121 | 67 / 89 / 120 | 68 / 91 / 111 | 76 / 99 / 131 |
| FiQA | 102 / 120 / 158 | 101 / 119 / 148 | 104 / 122 / 159 | 111 / 129 / 170 |
| TREC-COVID | 105 / 121 / 142 | 102 / 118 / 153 | 109 / 126 / 157 | 116 / 133 / 149 |
| Amazon ESCI | 76 / 105 / 135 | 75 / 104 / 132 | 85 / 111 / 137 | 94 / 121 / 149 |
| Quora | 109 / 128 / 162 | 106 / 125 / 165 | 115 / 135 / 175 | 123 / 143 / 184 |
| DBPedia | 97 / 133 / 172 | 93 / 127 / 167 | 105 / 142 / 178 | 120 / 154 / 179 |

### Choosing the fusion window

Four of the eight datasets were insensitive to the window; the other four recovered 60–90 percent of their gap at a window of 400. With `track_total_hits` disabled, a larger window keeps latency within 1 ms of classic hybrid search; with an exact count, the difference is 23 ms or more.

The following chart shows how that recovery accumulates on the four datasets that have a gap to close.

![Line chart of the share of the classic hybrid search relevance gap that in-query fusion recovers as window_size rises from 100 to 1,023, for WANDS, TREC-COVID, Amazon ESCI, and DBPedia. All four curves are concave: each climbs steeply to 26–60 percent recovered by a window of 200, reaches 60–90 percent at 400, and then flattens close to parity with classic hybrid search at windows of 800–1,023, so the first increases in the window recover far more of the gap than the last.](/assets/media/blog-images/2026-11-30-in-query-fusion-hybrid-search/figure-3-window-recovery.png){:class="img-centered"}

### Request shapes not yet benchmarked

Enclosing queries, multiple fused hybrid queries, and post-fusion rescore always need the second round trip to the shards, and we didn't benchmark them. Measure them against the closest classic hybrid search and application-side alternatives instead of extrapolating from the top-level results.

These shapes can also add a second model inference for a nested `neural` subquery. For the request features that add latency in fusion mode and the options that reduce it, see [Performance considerations](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#performance-considerations).

## Relevance and latency results

In-query fusion makes the hybrid query composable: the fused score is produced during query rewrite, so the rest of the request's `query` can act on it. An enclosing `function_score` or `dis_max`, several hybrid strategies in one request, and a `query` rescorer over the fused window previously failed or silently bypassed normalization. In OpenSearch 3.10 they work, and each one costs another round trip to the shards. In-query fusion is generally available in OpenSearch 3.10 and is enabled by default.

At matched candidate depth the NDCG@10 difference is indistinguishable from zero on seven of the eight datasets and −0.0006 on the eighth, so in-query fusion matches the ranking quality of classic hybrid search for a plain top-level request, and at the default window, relevance depends on `window_size`. Latency depends on the `track_total_hits` setting: with `track_total_hits` disabled, the p50 latency of in-query fusion was at or below that of classic hybrid search on every dataset; requesting an exact count adds 6.3–15.6 ms.

## What's next

In-query fusion is the execution path we plan to build on: classic hybrid search is expected to be deprecated in a future major release, so we recommend using `fusion` for new queries and migrating existing queries as the remaining limitations are resolved. Planned improvements include rescore detail in explain output, correct document identity under custom routing, support for `min_max` normalization bounds, gRPC support, a policy for deriving a default fusion window, an OpenSearch Benchmark operation, and benchmarks of the new request shapes on release builds.

Try in-query fusion in OpenSearch 3.10 by adding `fusion` to a hybrid query, read the [fusion mode documentation](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/), compare the results with classic hybrid search, and share feedback on [RFC #1930](https://github.com/opensearch-project/neural-search/issues/1930) or the [OpenSearch forum](https://forum.opensearch.org/).

## References

1. [RFC: In-query fusion for the hybrid query](https://github.com/opensearch-project/neural-search/issues/1930)
2. [Meta issue for in-query fusion](https://github.com/opensearch-project/neural-search/issues/1931)
3. [Hybrid query documentation](https://docs.opensearch.org/latest/query-dsl/compound/hybrid/)
4. [Fusion mode documentation](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/)
5. [Rescoring hybrid queries](https://docs.opensearch.org/latest/query-dsl/compound/hybrid/#rescoring-hybrid-queries)
6. [Original hybrid-search announcement for OpenSearch 2.10](https://opensearch.org/blog/hybrid-search/)
7. [BEIR dataset repository](https://github.com/beir-cellar/beir) (Quora, TREC-COVID, and NFCorpus)
8. [WANDS dataset repository](https://github.com/wayfair/WANDS)
9. [Amazon ESCI dataset repository](https://github.com/amazon-science/esci-data)

## Acknowledgments

Thank you to [`dbwiddis`](https://github.com/dbwiddis) for the RRF, `z_score`, and `l2` work, and to [`vibrantvarun`](https://github.com/vibrantvarun), [`bzhangam`](https://github.com/bzhangam), and [`owaiskazi19`](https://github.com/owaiskazi19) for reviewing the implementation and helping refine its behavior.
