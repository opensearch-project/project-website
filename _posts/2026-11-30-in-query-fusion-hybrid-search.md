---
layout: post
title: "In-query fusion: Making hybrid search composable in OpenSearch 3.10"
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

OpenSearch 3.10 introduces **in-query fusion**, a new execution mode that makes hybrid search more flexible by allowing other queries and operations to act on the fused score. By adding a `fusion` block to an existing `hybrid` query, you can use the fused score with query types such as `function_score`, `dis_max`, and `bool`, as well as `rescore`.

Since its introduction in OpenSearch 2.10, classic hybrid search has fused subquery scores in a search pipeline between the query and fetch phases. This approach requires the `hybrid` query to be at the top level of the request, preventing it from being wrapped in or combined with other queries. Although support for `rescore` was added in OpenSearch 2.18, rescoring still operates on individual subqueries before fusion.

In this post, we'll explore how in-query fusion changes the hybrid search execution model, explain how it makes the fused score available to other query operations, and walk through practical examples. We'll also compare the two execution modes, examine how to choose an appropriate fusion window, and share benchmark results that illustrate the trade-offs between relevance and latency.

A hybrid query that includes a `fusion` block is called a **fused hybrid query**. A query without one continues to use classic hybrid search.

## Why classic hybrid search must be the top-level query

Since its introduction in OpenSearch 2.10, the hybrid query has been required to sit at the top level of a search request.

In classic hybrid search, a search pipeline's normalization or score ranker processor combines subquery scores after the query phase. The examples in this post use a `products` index whose embedding fields are populated by a [text-embedding ingest pipeline](https://docs.opensearch.org/latest/ingest-pipelines/processors/text-embedding/).

Classic hybrid search works in two stages:

1. Each shard builds a result list for every subquery.
2. A phase-results processor on the coordinating node normalizes the scores, combines the result lists, and passes the ranked results to the fetch phase.

Because the fused score isn't available during the main query phase, other queries can't operate on it. This is why the hybrid query must be at the root of the query tree. Its scoring configuration lives in a search pipeline, and any rescore operation runs on individual subqueries before normalization.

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

- **Apply a rating signal:** An enclosing `function_score` query is rejected, as shown above. The same is true of `constant_score`.
- **Prioritize an exact SKU match:** Combining a hybrid query and a boosted SKU `term` query inside `dis_max` is also rejected. With `bool` and a filter, or with `boosting`, normalization can instead be silently bypassed.
- **Combine multiple search strategies:** A request containing two hybrid queries is rejected.
- **Rerank with a phrase query:** Classic hybrid search has supported `rescore` since OpenSearch 2.18, but the rescorer operates on each subquery before normalization. Consequently, normalization can diminish the effect of the rescore boost.

In-query fusion addresses these limitations by making the fused score available earlier in the execution process.

## The `fusion` block

In-query fusion retains the existing `hybrid` query structure and introduces an optional `fusion` object. The OpenSearch documentation refers to this execution mode as *fusion mode*.

Fusion mode is enabled by default in OpenSearch 3.10. All nodes in the cluster must run OpenSearch 3.10 or later.

The `fusion` object supports two ways to configure normalization and combination:

- **Inline configuration:** Specify the normalization and combination techniques directly in the `fusion` object. This approach doesn't require a search pipeline.
- **Pipeline configuration:** Set `source` to `pipeline` to reuse the techniques defined in an existing search pipeline.

The examples below demonstrate both approaches. For a complete list of supported options, see [Fusion parameters](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#fusion-parameters).

If a hybrid query doesn't include a `fusion` block, it continues to use classic execution. Existing search pipelines remain supported, and both execution modes can coexist in the same cluster.

### Sizing the fusion window

The `window_size` parameter determines how many documents each subquery contributes to fusion. Its default value is 100.

Choosing a window size involves a trade-off between candidate depth and relevance.

Classic hybrid search collects each shard's top results, so the overall candidate pool grows with the number of shards. In-query fusion instead maintains a single global top `window_size` for each subquery. Consequently, the default fusion window can be shallower than the candidate pool available to classic hybrid search on a multi-shard index.

Whether this affects relevance depends primarily on how many relevant documents a query has.

For queries with only one or two relevant documents, the default window is unlikely to make a difference. Queries with hundreds of relevant documents are more sensitive because a smaller window can exclude candidates that classic hybrid search would have retrieved.

Recall@100 provides a useful, inexpensive way to estimate this sensitivity. The benchmarks later in this post measure relevance at different window sizes; see [Choosing the fusion window](#choosing-the-fusion-window).

For details about window limits and how `window_size` interacts with `k` and `pagination_depth`, see [Candidate window size](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#candidate-window-size).

One additional constraint is worth noting: leave sufficient headroom below the query clause limit. The window is capped at `indices.query.bool.max_clause_count - 1`, which defaults to 1,023. Near this limit, an exact hit count can fail at the shard level because the query's own clauses add to the window's clause count. Reduce the window size as the number of query clauses increases.

## Fusing before or after the main query

The two execution modes differ primarily in when fusion occurs and which candidates are available to it.

[Figure 1: Comparison of classic hybrid search and in-query fusion execution paths.]

Both modes perform score normalization and combination on the coordinating node using the same techniques. The difference is the point in the search lifecycle at which this happens.

### Classic hybrid search: Fusion after the query phase

In classic hybrid search, each shard returns its top `size` (or `pagination_depth`) documents for every subquery.

The coordinating node collects these per-shard result lists. Each list can contain up to *size × number of shards* candidates. A search pipeline processor then normalizes and combines the scores between the query and fetch phases.

At this point, the fused score becomes available, but the main query has already executed. Nothing else in the request can use that score.

### In-query fusion: Fusion during query rewrite

In-query fusion moves the fusion operation earlier, into the query rewrite phase.

The coordinating node executes each subquery as an independent search across all shards and retains its global top `window_size` candidates. These searches honor routing, preference, timeout, point in time, and the hybrid query's own `filter`.

The coordinating node then normalizes and combines the candidate lists and replaces the hybrid query with a standard query. This replacement contains:

- The ranked documents and their fused scores.
- Any remaining matching documents without fused scores, when needed for total-hit tracking or aggregations.

The resulting standard query can then be processed by enclosing queries, sorting, aggregations, and rescore.

For a simple top-level request, OpenSearch can assemble the result page directly from the subquery results without another round trip to the shards. Default total-hit tracking can still require a lightweight count request.

More complex request structures—including enclosing queries, multiple fused hybrid queries, rescore, aggregations, and sorting—require a second round trip.

### Why use a global window?

In-query fusion uses a global candidate window, so the size of the fused pool depends on the number of subqueries and the window size, rather than the number of shards.

Each subquery contributes its global top `window_size` documents instead of a separate top list from every shard.

An alternative approach—performing fusion independently on each shard—was explored in [Simplified hybrid query for self-contained shard-level hybrid search](https://github.com/opensearch-project/neural-search/issues/1777). However, that approach lost relevance as the number of shards increased.

Reconstructing the classic hybrid search candidate pool for each shard would also require a separate search for every subquery on every shard. A global window avoids that approach while providing a consistent candidate depth.

## Request shapes that can use the fused score

Let's return to the four product catalog requirements and see how in-query fusion addresses each one.

Each example below uses a request structure that requires the additional round trip to the shards. This introduces latency compared with a simple top-level fused hybrid request.

[Figure 2: Fused hybrid queries as building blocks for other query operations.]

**Table 1: Classic hybrid search versus in-query fusion**

| Request shape | Classic hybrid search | In-query fusion |
|---|---|---|
| Hybrid inside `function_score` or `dis_max` | Rejected | The enclosing query operates on the fused score |
| Hybrid inside `bool` with a filter, or inside `boosting` | Not supported; normalization may be bypassed | The enclosing query operates on the fused score |
| Multiple hybrid queries in one request | Rejected | Supported as sibling or nested fused hybrid queries |
| `rescore` | Applied to individual subqueries before normalization | Applied to the fused results |

### Boost and combine with `function_score`, `dis_max`, `bool`, or `boosting`

Because in-query fusion produces the fused score before the main query executes, an enclosing `function_score` can now use it.

The following request filters out-of-stock products before fusion and then multiplies the fused score by a product-rating factor:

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

You can also use `dis_max` to prioritize an exact SKU match over the fused results. The following request combines a boosted `term` query on the `sku` field with a fused hybrid query:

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

A `boosting` query can similarly demote out-of-stock products.

Pay attention to where you place filters. A `filter` inside the hybrid query runs before fusion and determines which documents compete for the candidate window.

By contrast, a filter in an enclosing query runs after fusion and can remove documents from the already-selected window. For more information, see [Nesting a hybrid query](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#nesting-a-hybrid-query).

### Run multiple hybrid queries in one request

In-query fusion also allows a request to contain multiple fused hybrid queries.

For example, you can run one hybrid query using title-based signals and another using description-based signals, then combine their fused scores with `bool.should`:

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
                  "description": "mid-century living room furniture"
                }
              },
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

Each hybrid query has its own normalization, combination technique, and weights.

You can also nest a fused hybrid query inside another fused hybrid query, allowing fusion at multiple levels. When combining separately fused scores, make sure their scales are comparable. For example, a reciprocal rank fusion (RRF) score is much smaller than a `min_max` arithmetic-mean score.

Sibling fused hybrid queries execute concurrently. However, every additional nesting level introduces another round trip to the shards.

The `plugins.neural_search.hybrid.fusion.max_leg_searches` setting limits the total number of subquery searches allowed in a request. For details, see [Related settings](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#related-settings).

### Rescore the fused results

Classic hybrid search supports `rescore`, but it applies the rescorer to each subquery before score normalization.

In-query fusion changes this behavior. When the fused hybrid query is at the top level of the request, a standard `query` rescorer can rerank the already-fused candidate window.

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

Post-fusion rescoring can promote a document returned by only one subquery above documents returned by both subqueries. However, it cannot introduce documents that weren't included in the fused candidate window.

For guidance on configuring `rescore.window_size` and rescore weights, see [Rescoring](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#rescoring).

There are two important restrictions:

- The fused hybrid query must be the top-level query in a request that uses `rescore`. Consequently, you can't combine the `function_score` rating boost and phrase rescorer in the same request.
- Only the `query` rescorer type is supported. You can, however, chain multiple `query` rescorers.

## Migrating an existing hybrid query to in-query fusion

Most existing hybrid queries can be migrated by adding a `fusion` block. You can either specify `"fusion": "pipeline"` to reuse the techniques defined in the existing search pipeline or provide an inline `fusion` object.

However, switching execution modes can change result pages. Before moving production traffic, compare rankings, total-hit counts, and the ordering of tied documents against your relevance judgments.

In our benchmarks, the top 10 results overlapped with classic hybrid search in 66–90% of positions at the default window size. At matched candidate depth, the overlap increased to 97–99%.

Pagination behavior also differs. In-query fusion returns ranked documents up to the end of the fused candidate window. A request for a page beyond that window returns a partial or empty page with HTTP status 200. Classic hybrid search instead returns HTTP status 400 when a request exceeds its `pagination_depth`.

The value of `hits.total` can differ as well. In-query fusion counts the union of documents matched by the subqueries, subject to the requested threshold and any enclosing filter. Classic hybrid search can return a lower total when a shard's candidate queue fills.

### Current limitations

Fusion mode does not yet support several features, including:

- `min_max` normalization with lower or upper bounds.
- Cross-cluster search.
- `terminate_after`.
- gRPC requests.
- Custom routing in which documents share an `_id` across different routing values.

For the complete list, see [Limitations](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#limitations).

For guidance on choosing between the two execution modes, see [Choosing between a search pipeline and fusion mode](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/index/#choosing-between-a-search-pipeline-and-fusion-mode).

You can disable in-query fusion cluster-wide, for example, to roll back a migration. Set `plugins.neural_search.hybrid.fusion.enabled` to `false`. OpenSearch will then reject requests containing `fusion` rather than execute them as classic hybrid queries.

For details, see [Disabling fusion mode](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#disabling-fusion-mode).

When `plugins.neural_search.stats_enabled` is set to `true`, the `GET /_plugins/_neural/stats` endpoint reports request and technique counters. Statistics are disabled by default.

## Benchmarking in-query fusion against classic hybrid search

We evaluated the two execution modes using the same subqueries, normalization and combination techniques, and weights across eight public datasets.

The benchmarks focused on three questions:

1. How well does in-query fusion preserve relevance?
2. What is the latency cost for a simple top-level request?
3. How does `window_size` affect the trade-off between candidate depth and latency?

One important difference affects the comparison: in classic hybrid search, the k-NN `k` value applies independently to each shard, whereas the fusion window is global. We therefore evaluated both the default fusion window of 100 and a larger window matched to approximately *k × number of shards*.

### Benchmark configuration

We ran the benchmarks on the OpenSearch 3.10 release build using:

- Three Amazon Elastic Compute Cloud (Amazon EC2) `r5.8xlarge` data nodes.
- Two cluster manager nodes.
- Twelve primary shards per index.
- No replicas and no force merge.

We indexed eight public datasets containing a total of 5.9 million documents. Each document used a 768-dimensional `all-mpnet-base-v2` embedding stored as a Lucene Hierarchical Navigable Small World (HNSW) vector with cosine similarity.

Each search request combined a `match` subquery and a `neural` subquery with `k = 100`. We used `min_max` normalization and `arithmetic_mean` combination with equal weights. As a result, the latency measurements include in-cluster model inference.

We used all judged queries for relevance measurements.

For latency measurements, we used the server-side `took` value with the request cache disabled. Each query was executed three times, alternating between execution modes. We used up to 1,000 queries per dataset.

### Relevance at matched candidate depth

The `window_size` parameter controls the trade-off between relevance and latency.

Table 2 shows normalized discounted cumulative gain at rank 10 (NDCG@10) for in-query fusion at different window sizes, compared with classic hybrid search.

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

At the default window size of 100, the relevance gap depends primarily on the number of judged relevant documents per query, not the overall corpus size.

Quora, where queries have only one or two relevant documents, shows virtually no difference between the execution modes.

TREC-COVID shows the largest gap. Each of its 50 queries has hundreds of judged relevant documents, and classic hybrid search retrieves only 14% of them in its top 100 results. With a fusion window of 100, NDCG@10 is 0.0873 lower than classic hybrid search.

By contrast, DBPedia contains nine times as many documents as the next-largest dataset but shows a much smaller difference of 0.0099.

These results reinforce the importance of choosing a fusion window based on the relevance characteristics of your queries rather than corpus size alone.

### Latency and the `track_total_hits` setting

For a simple top-level request—one without aggregations, sorting, collapse, highlighting, or rescore—the latency difference depends on the `track_total_hits` setting.

When `track_total_hits` is disabled, in-query fusion can skip the second round trip to the shards. In our benchmarks, its p50 latency was at or below that of classic hybrid search on every dataset.

Requesting an exact hit count requires the additional round trip, adding between 6.3 and 15.6 ms. The largest increase occurred on the largest corpus. With a single client, the differences were smaller.

**Table 3: Server-side `took` in milliseconds with eight concurrent clients**

Values are p50 / p90 / p99. The first pair shows results with `track_total_hits` disabled; the second pair shows results with an exact total requested.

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

### Choosing the fusion window

Four of the eight datasets were largely insensitive to the fusion window. On the other four, increasing the window to 400 recovered 60–90% of the relevance gap.

When `track_total_hits` is disabled, increasing the window keeps latency within 1 ms of classic hybrid search. When an exact hit count is requested, the latency difference is at least 23 ms.

The following chart shows how much of the relevance gap is recovered as `window_size` increases for the four datasets where a gap exists.

[Figure 3: Percentage of the classic hybrid search relevance gap recovered at different fusion window sizes.]

The gains are not linear. Increasing the window from 100 to 200 recovers 26–60% of the gap, depending on the dataset. At 400, recovery reaches 60–90%. Beyond that, the improvements become progressively smaller, with windows of 800–1,023 bringing results close to classic hybrid search.

This suggests that a window of 400 can be a useful starting point for datasets sensitive to candidate depth, although the optimal value depends on the relevance characteristics and latency requirements of your workload.

### Request shapes not yet benchmarked

The preceding latency results apply to simple top-level fused hybrid requests.

Enclosing queries, multiple fused hybrid queries, and post-fusion rescore all require the additional round trip to the shards. We did not benchmark these request shapes.

Rather than extrapolating from the top-level results, measure them against the closest classic hybrid search and application-side alternatives.

These request shapes can also introduce an additional model inference when a nested `neural` subquery is involved.

For a discussion of the features that add latency in fusion mode and ways to reduce their impact, see [Performance considerations](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/#performance-considerations).

## Relevance and latency: Key findings

In-query fusion makes hybrid queries composable by producing the fused score during query rewrite, before the main query executes. This allows other query operations to use that score.

In OpenSearch 3.10, you can now:

- Apply business signals using an enclosing `function_score` query.
- Combine an exact-match query with fused results using `dis_max`.
- Run multiple hybrid search strategies in a single request.
- Rerank fused candidates using a `query` rescorer.

These request shapes were previously rejected or could silently bypass normalization. Each one now works with the fused score, although each also requires an additional round trip to the shards.

Our benchmarks show that in-query fusion can preserve the relevance of classic hybrid search when candidate depth is matched. NDCG@10 differences were effectively negligible on seven of the eight datasets and -0.0006 on the eighth.

At the default window size of 100, relevance depends on how many relevant documents each query has. Increasing the window improves recall and can substantially reduce the relevance gap.

Latency depends on `track_total_hits`. When exact hit counts are not required, p50 latency for in-query fusion was at or below classic hybrid search across all eight datasets. Requesting an exact count added 6.3–15.6 ms in our benchmarks.

## What's next

In-query fusion is the execution path we plan to build on. Classic hybrid search is expected to be deprecated in a future major release, so we recommend using `fusion` for new queries and migrating existing queries as the remaining limitations are addressed.

Planned improvements include:

- Adding rescore details to explain output.
- Correcting document identity behavior under custom routing.
- Supporting `min_max` normalization bounds.
- Adding gRPC support.
- Establishing a policy for deriving a default fusion window.
- Adding an OpenSearch Benchmark operation.
- Benchmarking the new request shapes on release builds.

You can try in-query fusion in OpenSearch 3.10 by adding `fusion` to a hybrid query. Read the [fusion mode documentation](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/), compare your results with classic hybrid search, and share feedback through [RFC #1930](https://github.com/opensearch-project/neural-search/issues/1930) or the [OpenSearch forum](https://forum.opensearch.org/).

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