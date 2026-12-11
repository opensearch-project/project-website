---
layout: post
title: "Hybrid search as a building block: Enable fusion mode in OpenSearch 3.10"
authors:
  - gaievski
  - seanzheng
  - kolchfa
date: 2026-11-30
categories:
  - technical-posts
meta_keywords: hybrid search, hybrid query, fusion mode, in-query fusion, rescore, function_score, search relevance, OpenSearch 3.10
meta_description: Use fusion mode in OpenSearch 3.10 to nest hybrid queries inside other queries, combine several in one request, and rescore the fused results.
excerpt: Fusion mode, also called in-query fusion, is a new execution mode for the hybrid query in OpenSearch 3.10 that you select for each query. A hybrid query in fusion mode can be nested in other queries, used more than once in a request, or rescored after fusion.
has_science_table: true
has_math: false
---

OpenSearch 3.10 introduces **fusion mode**, also called *in-query fusion*, an execution mode that normalizes and combines the subquery scores before the main query runs, so other queries and operations can use the combined score. When you add a `fusion` block to an existing `hybrid` query, you can boost the combined score using `function_score`, combine it with other queries in `dis_max` or `bool`, and rerank the results using the `rescore` parameter.

A hybrid query that includes a `fusion` block runs in fusion mode, and a query without one continues to use classic hybrid search. Fusion mode is enabled by default in OpenSearch 3.10, and all nodes in the cluster must run OpenSearch 3.10 or later.

Since its introduction in OpenSearch 2.10, classic hybrid search has fused subquery scores in a search pipeline between the query and fetch phases. This approach requires the `hybrid` query to be at the top level of the request, preventing it from being wrapped in or combined with other queries. Although support for the `rescore` parameter was added in OpenSearch 2.18, rescoring still operates on individual subqueries before fusion.

In this post, we'll explore how fusion mode changes the hybrid search execution model, explain how it makes the combined score available to other query operations, and provide practical examples. We'll also compare fusion mode with classic hybrid search, examine how to choose an appropriate fusion window, and share benchmark results that illustrate the trade-offs between relevance and latency.

## Why classic hybrid search must be the top-level query

Consider a product catalog that combines lexical and vector search. You need to multiply a hybrid score by a product-rating signal, place an exact stock-keeping unit (SKU) match ahead of the fused list, blend title-focused and description-focused strategies in one request, and rerank the top candidates with a phrase query. Each of these operations needs the combined score as its input.

In classic hybrid search, a search pipeline's normalization or score ranker processor combines subquery scores after the query phase. The examples in this post use a `products` index whose embedding fields are populated by a [text-embedding ingest pipeline](https://docs.opensearch.org/latest/ingest-pipelines/processors/text-embedding/).

Classic hybrid search works in two stages:

1. Each shard builds a result list for every subquery.
2. A phase-results processor on the coordinating node normalizes the scores, combines the result lists, and passes the ranked results to the fetch phase.

Because the combined score isn't available during the main query phase, other queries can't operate on it. This is why the hybrid query must be at the root of the query tree. Its scoring configuration is stored in a search pipeline, and any rescore operation runs on individual subqueries before normalization.

For example, OpenSearch rejects the following request, which attempts to wrap a classic hybrid query in `function_score`:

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

The four requirements from our product catalog scenario all encounter the same underlying limitation:

- **Apply a rating signal**: An enclosing `function_score` query is rejected, as the preceding request shows. The same is true of `constant_score`.
- **Prioritize an exact SKU match**: Combining a hybrid query and a boosted SKU `term` query inside `dis_max` is also rejected. With `bool` and a filter, or with `boosting`, normalization can instead be silently bypassed.
- **Combine multiple search strategies**: A request containing two hybrid queries is rejected.
- **Rerank with a phrase query**: Classic hybrid search has supported the `rescore` parameter since OpenSearch 2.18, but the rescorer operates on each subquery before normalization. Consequently, normalization can diminish the effect of the rescore boost.

Fusion mode addresses these limitations by making the combined score available earlier in the execution process.

## The `fusion` block

Fusion mode retains the existing `hybrid` query structure and introduces an optional `fusion` object.

The `fusion` object supports two ways to configure normalization and combination:

- **Inline configuration**: Specify the normalization and combination techniques directly in the `fusion` object. This approach doesn't require a search pipeline.
- **Pipeline configuration**: To reuse the techniques defined in an existing search pipeline, set `source` to `pipeline`.

If a `fusion` object doesn't set `source` to `pipeline`, OpenSearch ignores any search pipeline attached to the request or index. It uses the techniques specified in the `fusion` object and the built-in defaults (`min_max` normalization and `arithmetic_mean` combination) for any technique that you don't specify. OpenSearch doesn't return an error or warning, so a `fusion` object that contains only `window_size` uses the defaults even if the index has a search pipeline with different techniques.

The examples in the following sections use both approaches. For a complete list of supported options, see [Fusion parameters](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#fusion-parameters).

If a hybrid query doesn't include a `fusion` block, it continues to use classic execution. Existing search pipelines remain supported, and classic hybrid search and fusion mode can coexist in the same cluster.

### Fusion window size

The `window_size` parameter determines the number of documents that each subquery contributes to fusion. The default `window_size` is 100. Choosing a window size involves a trade-off between relevance and latency.

Classic hybrid search collects each shard's top results, so the overall candidate pool grows with the number of shards. Fusion mode maintains a single global top `window_size` for each subquery. Consequently, the default fusion window can be shallower than the candidate pool available to classic hybrid search on a multi-shard index.

Choosing the optimal value depends on the number of relevant documents your queries have. A query containing one or two relevant documents is unaffected by the default window. A shallow window reduces relevance the most for a query with hundreds of relevant documents, of which the top 100 results contain only a fraction. Recall@100 measures that fraction. Before you choose a value, compare relevance for your own queries at the default window of 100 and at a larger window, such as 400. The benchmarks later in this post measure relevance at different window sizes.

For information about window limits and how `window_size` interacts with `k` and `pagination_depth`, see [Candidate window size](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#candidate-window-size).

The window size cannot exceed the query clause limit, and the query's own clauses count toward that limit. For more information, see [Window size limits](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#window-size-limits).

## Combining results before or after the main query

Classic hybrid search and fusion mode differ primarily in when OpenSearch combines the subquery scores and which documents it combines: the top results from each shard or the global top results of each subquery. Both modes normalize and combine scores on the coordinating node using the same techniques.

The following diagram compares the two execution paths.

![Two flow diagrams. In classic hybrid search, every shard runs the subqueries and returns its top results per subquery; the coordinating node pools the per-shard lists and a search pipeline processor normalizes and combines them before the fetch phase, so the combined score exists only after the query phase. In fusion mode, the coordinating node runs each subquery as its own search during query rewrite, keeps each subquery's global top window_size candidates, normalizes and combines them, and rewrites the hybrid query into a standard query that then runs on the shards with enclosing queries, sort, aggregations, and rescore; for a plain top-level request that second trip is not needed.](/assets/media/blog-images/2026-11-30-in-query-fusion-hybrid-search/figure-1-where-fusion-happens.png){:class="img-centered"}

### Classic hybrid search combines results after the query phase

In classic hybrid search, each shard returns its top `size` (or `pagination_depth`) documents for every subquery.

The coordinating node collects these per-shard result lists. Each list can contain up to `size × number of shards` candidates. A search pipeline processor then normalizes and combines the scores between the query and fetch phases.

The combined score is produced only after the main query has finished running, so enclosing queries and other operations in the request cannot use it.

### Fusion mode combines results during query rewrite

Fusion mode moves the fusion operation earlier, into the query rewrite phase.

The coordinating node runs each subquery as an independent search across all shards and retains its global top `window_size` candidates. These searches honor routing, preference, timeout, point in time, and the hybrid query's own `filter`.

The coordinating node then normalizes and combines the candidate lists and replaces the hybrid query with a standard query. This replacement contains:

- The ranked documents and their combined scores.
- Any remaining matching documents without combined scores, when needed for total hit tracking or aggregations.

The resulting standard query can then be processed by enclosing queries, sorting, aggregations, and rescore.

For a simple top-level request, OpenSearch can assemble the result page directly from the subquery results without another round trip to the shards. Default total hit tracking can still require a lightweight count request.

More complex request structures, including enclosing queries, multiple hybrid queries in fusion mode, rescore, aggregations, and sorting, require a second round trip.

### Why use a global window?

Fusion mode uses a global candidate window, so the size of the fused pool depends on the number of subqueries and the window size instead of the number of shards.

Each subquery contributes its global top `window_size` documents instead of a separate top list from every shard.

As an alternative approach, we explored performing fusion independently on each shard in [Simplified hybrid query for self-contained shard-level hybrid search](https://github.com/opensearch-project/neural-search/issues/1777). However, that approach lost relevance as the number of shards increased.

Reconstructing the classic hybrid search candidate pool for each shard would also require a separate search for every subquery on every shard. A global window avoids that approach while providing a consistent candidate depth.

## Request shapes that can use the combined score

Because fusion mode produces the combined score during query rewrite, other queries and operations in the request can use it. The following diagram shows the request shapes that can use the combined score.

![Diagram of a hybrid query with fusion as a building block. Lexical and neural subqueries feed the hybrid query in fusion mode, whose combined score is used by four surrounding query shapes: function_score for business signals, dis_max to put an exact match first, bool.should or nesting to combine several strategies, and rescore to rerank the final candidates. A filter inside the hybrid query runs before fusion; the enclosing queries act after it.](/assets/media/blog-images/2026-11-30-in-query-fusion-hybrid-search/figure-2-building-block.png){:class="img-centered"}

Table 1 compares how classic hybrid search and fusion mode process each request shape.

**Table 1: Classic hybrid search compared with fusion mode**

| Request shape | Classic hybrid search | Fusion mode |
|---|---|---|
| Hybrid inside `function_score` or `dis_max` | Rejected | The enclosing query operates on the combined score |
| Hybrid inside `bool` with a filter, or inside `boosting` | Not supported; normalization may be bypassed | The enclosing query operates on the combined score |
| Multiple hybrid queries in one request | Rejected | Supported as sibling or nested hybrid queries in fusion mode |
| `rescore` | Applied to individual subqueries before normalization | Applied to the combined results |

The examples in the following sections address, in order, the four product catalog requirements described in [Why classic hybrid search must be the top-level query](#why-classic-hybrid-search-must-be-the-top-level-query): applying a rating signal, prioritizing an exact SKU match, combining multiple search strategies, and reranking with a phrase query. Each of these request shapes requires an additional round trip to the shards, so it adds latency compared with a simple top-level hybrid query in fusion mode.

### Boost and prioritize results

An enclosing `function_score` query can apply a business signal, such as a product rating, to the combined score.

The following request filters out-of-stock products before fusion and then multiplies the combined score by a product-rating factor:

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
                  "k": 300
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

You can also use `dis_max` to prioritize an exact SKU match over the fused results. The following request combines a boosted `term` query on the `sku` field with a hybrid query in fusion mode:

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
                    "k": 300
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

A `boosting` query can similarly demote out-of-stock products.

Pay attention to where you place filters. A `filter` inside the hybrid query runs before fusion and determines which documents compete for the candidate window.

By contrast, a filter in an enclosing query runs after fusion and can remove documents from the already-selected window. For more information, see [Nesting a hybrid query](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#nesting-a-hybrid-query).

### Run multiple hybrid queries in one request

A request can contain multiple hybrid queries in fusion mode.

For example, you can run one hybrid query using title-based signals and another using description-based signals, then merge their combined scores using `bool.should`:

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
                    "k": 300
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
              "normalization": {
                "technique": "min_max"
              },
              "combination": {
                "technique": "arithmetic_mean",
                "parameters": {
                  "weights": [0.5, 0.5]
                }
              }
            },
            "queries": [
              {
                "match": {
                  "description": "walnut coffee table"
                }
              },
              {
                "neural": {
                  "description_embedding": {
                    "query_text": "walnut coffee table",
                    "model_id": "<model_id>",
                    "k": 300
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

Each hybrid query has its own normalization, combination technique, and weights.

You can also nest a hybrid query in fusion mode inside another one, allowing fusion at multiple levels. When you merge scores from separate hybrid queries, make sure their scales are comparable. For example, a reciprocal rank fusion (RRF) score is much smaller than a `min_max` arithmetic mean score.

Sibling hybrid queries in fusion mode run concurrently. However, every additional nesting level introduces another round trip to the shards.

The `plugins.neural_search.hybrid.fusion.max_leg_searches` setting limits the total number of subquery searches allowed in a request. For more information, see [Related settings](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#related-settings).

### Rescore the combined results

Classic hybrid search supports the `rescore` parameter, but it applies the rescorer to each subquery before score normalization.

Fusion mode changes this behavior. When the hybrid query in fusion mode is at the top level of the request, a standard `query` rescorer can rerank the already-fused candidate window.

The following example uses a phrase query to rerank the fused results:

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
              "k": 300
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

Post-fusion rescoring can promote a document returned by only one subquery above documents returned by both subqueries. However, it cannot introduce documents that weren't included in the fused candidate window.

For guidance on configuring `rescore.window_size` and rescore weights, see [Rescoring](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#rescoring).

There are two important restrictions:

- The hybrid query in fusion mode must be the top-level query in a request that uses the `rescore` parameter. Thus, you can't combine the `function_score` rating boost and phrase rescorer in the same request.
- Only the `query` rescorer type is supported. You can, however, chain multiple `query` rescorers.

## Migrating an existing hybrid query to fusion mode

To decide whether a query should use fusion mode, see [Choosing between a search pipeline and fusion mode](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/index/#choosing-between-a-search-pipeline-and-fusion-mode). Most existing hybrid queries can be migrated by adding a `fusion` block. You can either specify `"fusion": "pipeline"` to reuse the techniques defined in the existing search pipeline or provide an inline `fusion` object.

However, switching from classic hybrid search to fusion mode can change result pages. Before moving production traffic, compare rankings, total hit counts, and the ordering of tied documents against your relevance judgments. For step-by-step instructions, see [Migrating a hybrid query to fusion mode](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#migrating-a-hybrid-query-to-fusion-mode). To roll back, you can disable fusion mode for the entire cluster; OpenSearch then rejects requests that contain `fusion` instead of running them as classic hybrid queries. For more information, see [Disabling fusion mode](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#disabling-fusion-mode).

### Differences in results

Fusion mode can return different rankings, pages, and total hit counts than classic hybrid search for the same query.

In the benchmarks described in [Benchmarking fusion mode against classic hybrid search](#benchmarking-fusion-mode-against-classic-hybrid-search), the average top-10 overlap with classic hybrid search using `min_max` normalization was 66--90 percent at the default window size, depending on the dataset. At matched candidate depth (a window of 1,023), the average overlap increased to 97--99 percent.

Pagination behavior also differs. Fusion mode returns ranked documents up to the end of the fused candidate window. A request for a page beyond that window returns a partial or empty page with HTTP status 200. Classic hybrid search instead returns HTTP status 400 when `from` is greater than the total number of combined results across all shards.

The value of `hits.total` can differ as well. Fusion mode counts the union of documents matched by the subqueries, subject to the requested threshold and any enclosing filter. Classic hybrid search can return a lower total when a shard's candidate queue fills.

### Current limitations

Fusion mode does not yet support several features, including:

- `min_max` normalization with lower or upper bounds.
- Cross-cluster search.
- `terminate_after`.
- gRPC requests.
- Custom routing in which documents share an `_id` across different routing values.
- A hybrid query in fusion mode defined inside a [`template`](https://docs.opensearch.org/latest/query-dsl/specialized/template/) or [`wrapper`](https://docs.opensearch.org/latest/query-dsl/specialized/wrapper/) query.

For the complete list, see [Limitations](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#limitations).

## Benchmarking fusion mode against classic hybrid search

We evaluated classic hybrid search and fusion mode using the same subqueries, normalization and combination techniques, and weights across eight public datasets.

The benchmarks focused on three questions:

1. How well does fusion mode preserve relevance?
2. What is the latency cost for a simple top-level request?
3. How does `window_size` affect the trade-off between candidate depth and latency?

One important difference affects the comparison: in classic hybrid search, the k-NN `k` value applies independently to each shard, whereas the fusion window is global. We therefore evaluated both the default fusion window of 100 and a larger window matched to approximately `k × number of shards`.

### Benchmark configuration

We ran the benchmarks on the OpenSearch 3.10 release build using:

- Three Amazon Elastic Compute Cloud (Amazon EC2) `r5.8xlarge` data nodes.
- Two cluster manager nodes.
- 12 primary shards per index.
- No replicas and no force merge.

We indexed eight public datasets containing a total of 5.9 million documents. Each document used a 768-dimensional `all-mpnet-base-v2` embedding stored as a Lucene Hierarchical Navigable Small World (HNSW) vector with cosine similarity.

Each search request combined a `match` subquery and a `neural` subquery with `k = 100`. We used `min_max` normalization and `arithmetic_mean` combination with equal weights. As a result, the latency measurements include in-cluster model inference.

We used all judged queries for relevance measurements.

For latency measurements, we used the server-side `took` value with the request cache disabled. Each query was executed three times, alternating between classic hybrid search and fusion mode. We used up to 1,000 queries per dataset.

### Relevance at matched candidate depth

The `window_size` parameter controls the trade-off between relevance and latency.

Table 2 shows normalized discounted cumulative gain at rank 10 (NDCG@10) for fusion mode at different window sizes, compared with classic hybrid search.

**Table 2: NDCG@10 by dataset and fusion window**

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

At matched candidate depth, fusion mode preserves the relevance of classic hybrid search. At a window of 1,023, the 95 percent confidence interval for the NDCG@10 difference includes zero on seven of the eight datasets. On the eighth, Amazon ESCI, the difference is −0.0006 with an interval of [−0.0009, −0.0003], which is measurable because the dataset has 8,956 judged queries. We computed the intervals using a paired bootstrap with 10,000 samples drawn from the results for each query.

At the default window size of 100, the relevance gap depends primarily on the number of judged relevant documents for each query, not the overall corpus size.

Quora, where queries have only one or two relevant documents, shows virtually no difference between classic hybrid search and fusion mode.

TREC-COVID shows the largest gap. Each of its 50 queries has hundreds of judged relevant documents, and classic hybrid search retrieves only 14 percent of them in its top 100 results. With a fusion window of 100, NDCG@10 is 0.0873 lower than classic hybrid search.

By contrast, DBPedia contains nine times as many documents as the next-largest dataset but shows a much smaller difference of 0.0099.

These results reinforce the importance of choosing a fusion window based on the relevance characteristics of your queries rather than corpus size alone.

### Latency and the `track_total_hits` setting

For a simple top-level request without aggregations, sorting, collapse, highlighting, or rescore, the latency difference depends on the `track_total_hits` setting.

When `track_total_hits` is disabled, fusion mode can skip the second round trip to the shards. In our benchmarks, its p50 latency was at or below that of classic hybrid search on every dataset.

Requesting an exact hit count requires the additional round trip, adding 6.3--15.6 ms with eight concurrent clients. The largest increase occurred on the largest corpus. With a single client, the cost was 5.2--12.6 ms.

Table 3 shows the server-side latency of both modes at the default window, with and without an exact hit count. Values are reported as `p50 / p90 / p99`. The first pair shows results with `track_total_hits` disabled; the second pair shows results with an exact total requested.

**Table 3: Server-side `took` in milliseconds at the default window with eight concurrent clients**


| Dataset | Classic | Fusion | Classic, exact total | Fusion, exact total |
|---|---|---|---|---|
| NFCorpus | 65 / 101 / 120 | 65 / 101 / 121 | 66 / 104 / 127 | 73 / 109 / 147 |
| SciDocs | 101 / 118 / 152 | 100 / 117 / 147 | 103 / 121 / 147 | 110 / 127 / 151 |
| WANDS | 67 / 88 / 121 | 67 / 89 / 120 | 68 / 91 / 111 | 76 / 99 / 131 |
| FiQA | 102 / 120 / 158 | 101 / 119 / 148 | 104 / 122 / 159 | 111 / 129 / 170 |
| TREC-COVID | 105 / 121 / 142 | 102 / 118 / 153 | 109 / 126 / 157 | 116 / 133 / 149 |
| Amazon ESCI | 76 / 105 / 135 | 75 / 104 / 132 | 85 / 111 / 137 | 94 / 121 / 149 |
| Quora | 109 / 128 / 162 | 106 / 125 / 165 | 115 / 135 / 175 | 123 / 143 / 184 |
| DBPedia | 97 / 133 / 172 | 93 / 127 / 167 | 105 / 142 / 178 | 120 / 154 / 179 |

### Effect of increasing the window size

Four of the eight datasets were largely not affected by the fusion window size. On the other four, increasing the window to 400 recovered 60--90 percent of the relevance gap.

At a window size of 400 with eight concurrent clients, the latency of fusion mode stayed within 1 ms of classic hybrid search when `track_total_hits` was disabled. When an exact hit count was requested, the difference was at least 23 ms.

The following chart shows the amount of recovered relevance gap as `window_size` increases for the four datasets in which the gap exists.

![Line chart of the share of the classic hybrid search relevance gap that fusion mode recovers as window_size rises from 100 to 1,023, for WANDS, TREC-COVID, Amazon ESCI, and DBPedia. All four curves are concave: each climbs steeply to 26--60 percent recovered by a window of 200, reaches 60--90 percent at 400, and then flattens close to parity with classic hybrid search at windows of 800--1,023, so the first increases in the window recover far more of the gap than the last.](/assets/media/blog-images/2026-11-30-in-query-fusion-hybrid-search/figure-3-window-recovery.png){:class="img-centered"}

Relevance does not increase linearly with the window size. Increasing the window from 100 to 200 recovers 26--60 percent of the gap, depending on the dataset. At 400, recovery reaches 60--90 percent. Beyond 400, each increase recovers less of the gap. At windows of 800--1,023, relevance is close to that of classic hybrid search.

This suggests that a window of 400 can be a useful starting point for datasets sensitive to candidate depth, although the optimal value depends on the relevance characteristics and latency requirements of your workload.

### Request shapes not yet benchmarked

The preceding latency results apply to simple top-level hybrid queries in fusion mode.

Enclosing queries, multiple hybrid queries in fusion mode, and post-fusion rescore all require the additional round trip to the shards. We did not benchmark these request shapes.

Rather than extrapolating from the top-level results, measure them against the closest classic hybrid search and application-side alternatives.

These request shapes can also introduce an additional model inference when a nested `neural` subquery is involved.

For a discussion of the features that add latency in fusion mode and ways to reduce their impact, see [Performance considerations](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#performance-considerations).

## What's next

In future releases, we plan to expand fusion mode with the following improvements:

- Adding rescore details to explain output.
- Correcting document identity behavior under custom routing.
- Supporting `min_max` normalization bounds.
- Adding gRPC support.
- Establishing a policy for deriving a default fusion window.
- Adding an OpenSearch Benchmark operation.
- Benchmarking the new request shapes on release builds.

We plan to deprecate classic hybrid search in a future major release, so we recommend using `fusion` for new queries and migrating existing queries as the remaining limitations are addressed. For more information about the deprecation plan, see [RFC #2129](https://github.com/opensearch-project/neural-search/issues/2129).

You can try fusion mode in OpenSearch 3.10 by adding `fusion` to a hybrid query. Read the [fusion mode documentation](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/), compare your results with classic hybrid search, and share feedback through [RFC #1930](https://github.com/opensearch-project/neural-search/issues/1930) or the [OpenSearch forum](https://forum.opensearch.org/).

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