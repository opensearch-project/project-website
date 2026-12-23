---
layout: post
title: "So you and your agent want better OpenSearch documentation?"
authors:
  - kolchfa
date: 2026-11-09
categories:
  - community
meta_keywords: OpenSearch documentation, getting started, installation, OpenSearch clients, Data Prepper, documentation search, documentation style guide
meta_description: Learn how the OpenSearch documentation has changed since 2024, including content reorganized to match the way you learn, improved site search, new getting started guides, tested installation and client guides, and a published style guide.
excerpt: Since 2024, we've redesigned the OpenSearch documentation site, reorganized the content to match the way you learn, improved site search, tested the installation and client guides, and published a style guide that you and your AI agent can follow. This post describes these changes and explains how you can help us continue improving the documentation.
has_science_table: true
---

If you haven't read the OpenSearch documentation recently, you'll find that much of it has changed. When you open [docs.opensearch.org](https://docs.opensearch.org/latest/), you'll see a redesigned website that's easier to read and navigate. Headings and body text now use new fonts, and a top menu helps you move between documentation sections. In the API section, code samples show multiple languages in tabs, so you can switch to the language you use without leaving the page. The **View as Markdown** link on each page displays the page content as Markdown, which you can add to an AI agent's context. By popular request, the site now has a dark mode, as shown in the following image.

![The Analyze API page in dark mode, showing the top menu, the left navigation, the page actions, and the On this page menu](/assets/media/blog-images/2026-11-09-whats-changed-in-the-opensearch-documentation/dark-mode.png)

But the most important changes aren't the visual ones. The [So you want better OpenSearch documentation?](https://opensearch.org/blog/so-you-want-better-opensearch-documentation/) blog post described the problems that OpenSearchCon Europe 2024 attendees reported with the OpenSearch documentation. Most of our work since then has focused on addressing these problems in the content. Over the same period, the way you read and contribute to the documentation has also changed. Today, you might ask an AI agent to answer a question or draft a page, so the documentation needs to be complete, correct, and consistent for agents and humans alike.

In this blog post, we'll present what's changed and how you can help us continue improving the documentation.

## What's changed in the documentation

Since 2024, we've concentrated on improving content and filling coverage gaps. For example, the new [Scripting](https://docs.opensearch.org/latest/scripting/) section explains Painless scripting, Lucene expressions, and script security; the [Aggregations](https://docs.opensearch.org/latest/aggregations/) section now documents every supported aggregation; and the [Query DSL](https://docs.opensearch.org/latest/query-dsl/) section includes previously missing parameters and corrected examples. We also reorganized the content, improved search, and updated the instructions based on testing against the latest OpenSearch version.

### Content organized the way you learn

[The 2024 blog post](https://opensearch.org/blog/so-you-want-better-opensearch-documentation/) suggested evaluating the documentation against the four [Diátaxis](https://diataxis.fr/) content types. The documentation includes all four types: tutorials (for example, [Analyze your data](https://docs.opensearch.org/latest/getting-started/analyze-data/)), how-to guides (for example, [Hybrid search](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/index/)), explanations (for example, [Introduction to OpenSearch](https://docs.opensearch.org/latest/getting-started/intro/)), and reference pages (for example, the [API reference](https://docs.opensearch.org/latest/api-reference/)).

While these content types are a useful way to describe documentation, in practice, you don't learn a feature in four separate stages. Usually, you need a short explanation, then a procedure, and then the relevant reference details. We structured most feature pages to present information in this order. For example, the [Highlight query matches](https://docs.opensearch.org/latest/search-plugins/searching-data/highlight/) page explains how highlighters split and score text, guides you in choosing a highlighter, and then lists all highlighting options.

At the site level, the left navigation follows the order in which you typically explore OpenSearch: get started, install and secure your cluster, add data, query data, add AI capabilities, and then visualize and monitor your data in OpenSearch Dashboards.

We also moved pages to the sections where you're most likely to look for them, so related topics are now grouped. For example, [distributed tracing](https://docs.opensearch.org/latest/tuning-your-cluster/monitoring/telemetry/distributed-tracing/), which traces requests inside OpenSearch itself, is now in **Monitoring your cluster** > **Telemetry**, next to [Query Insights](https://docs.opensearch.org/latest/tuning-your-cluster/monitoring/query-insights/).

When OpenSearch provides more than one way to complete a task, the documentation presents the options so that you can choose the one that fits your use case. In OpenSearch Dashboards, you can build visualizations using the **Visualize** application or the visualization editor. The [Building data visualizations](https://docs.opensearch.org/latest/dashboards/visualize/index/) page describes when to use each one. Similarly, you can analyze observability data using either the classic observability apps or the apps in an Observability workspace, and the [Exploring observability data](https://docs.opensearch.org/latest/observing-your-data/exploring-data/) page compares the apps side by side for each task.

### More relevant search results

We updated how the documentation appears both in search engines and in the site's own search.

Search engines no longer index older versions of the documentation, so search results link to the current version of each page. Google's AI-generated answers now also cite the OpenSearch documentation and blog posts.

To improve the documentation site search, we started by tuning the query. We then tested whether semantic or hybrid search would return better results. Semantic search works best for natural language questions, so before testing, we analyzed the length of readers' searches. The following table shows the distribution of search lengths in the 111,178 searches on the documentation site from May 2025 to May 2026.

| Search length | Share of searches |
| :--- | ---: |
| One word | 77.5% |
| Two words | 16.0% |
| Three or more words | 6.5% |

Most searches were one or two words long, and fewer than 1% were phrased as questions. Based on this, we expected that semantic or hybrid search wouldn't improve the results.

To test this hypothesis, we ran 282 real reader searches using each method. Semantic search returned less relevant results than tuned keyword search. Hybrid search returned results of about the same relevance as keyword search: the two methods scored within 0.02 of each other on normalized discounted cumulative gain at 10 (NDCG@10), which measures the quality of the top 10 results.

As expected, semantic and hybrid search also took longer to return results because each search first converts the query into a vector embedding using a machine learning model. The site search runs as you type, so we measured the latency on a local cluster for each partial query sent while typing `connect to opensearch from python`. The following table shows the average latency for each search method.

| Search method | Average latency |
| :--- | ---: |
| Keyword | 2 ms |
| Semantic | 14 ms |
| Hybrid | 16 ms |

Based on these results, we continued to use keyword search. To measure how much tuning improved the results, we compared the tuned query to the original query on 30 typical searches, such as `bool query` and `terms aggregation`. The most relevant page now appears in the top three results for 28 of these searches, compared to 22 for the original query, and in the top five results for all 30. The share of searches that return no results also decreased from 15% in 2024 to under 6% in 2026. Most of the remaining searches with no results are for topics that the documentation doesn't describe, such as other products or unrelated subjects.

Each search result now shows the full page title and the page location in the navigation, which makes it easier to determine whether a result applies to the topic you're searching for.

### Getting started guides for major OpenSearch areas

If you're new to OpenSearch or a particular area, you can learn the basics quickly by following one of several new getting started guides. The main [Getting started with OpenSearch](https://docs.opensearch.org/latest/getting-started/) guide is a single path that takes you from installing OpenSearch and OpenSearch Dashboards to indexing and searching your data. It ends with a new tutorial that uses the sample flight dataset. From there, you can continue to the [OpenSearch Dashboards getting started guide](https://docs.opensearch.org/latest/dashboards/getting-started/), which takes you from your first login to building visualizations and dashboards.

Other major areas provide their own starting points:

- [Vector search](https://docs.opensearch.org/latest/vector-search/getting-started/): Create a vector index and run your first similarity search.
- [Data Prepper](https://docs.opensearch.org/latest/data-prepper/getting-started/): Install Data Prepper, run pipelines, and ingest Apache logs into OpenSearch. This guide replaces a page that still described Data Prepper 1.x.
- [Observability](https://docs.opensearch.org/latest/observing-your-data/#getting-started): Choose a getting started guide for logs, traces, or metrics, and then follow the steps to ingest your data, select the observability apps for each task, and configure alerts.
- [Security plugin](https://docs.opensearch.org/latest/security/getting-started/): Take the first steps in securing a cluster.

### Instructions tested against live clusters

Whether you read a page yourself or ask an AI agent to read it, the examples need to work. We reviewed and tested documentation across the site, comparing descriptions with source code and running examples against the latest OpenSearch version. Here are some highlights:

- **[Installation guides](https://docs.opensearch.org/latest/install-and-configure/):** We followed each installation guide step by step (Docker, tarball, RPM, Debian, Windows, Helm, Ansible, and the Kubernetes Operator) and fixed every step that didn't work.
- **[Language client guides](https://docs.opensearch.org/latest/clients/):** We rewrote and tested the guides for all eight clients: Java, Python, JavaScript, Go, Ruby, PHP, Rust, and .NET. Each guide documents the current client release and uses the same example in every language.
- **[Data Prepper](https://docs.opensearch.org/latest/data-prepper/):** We compared every Data Prepper source, processor, sink, and buffer page against the source code. We documented 326 previously missing settings for 36 plugins, tested each new setting in a running Data Prepper pipeline, and corrected setting names, defaults, and examples.
- **[OpenSearch Dashboards](https://docs.opensearch.org/latest/dashboards/):** We updated step-by-step procedures and screenshots to match the current UI. We also audited the 275 documentation links in OpenSearch Dashboards itself and found that 246 were out of date. We fixed 241 of them in the product, so help links in new OpenSearch Dashboards releases open the correct documentation pages.
- **[Logstash](https://docs.opensearch.org/latest/tools/logstash/):** We rewrote the documentation and tested every example against OpenSearch 3.9.0, Logstash OSS 8.19.23, and an Amazon OpenSearch Service domain. The installation instructions now use the tarball and Docker instead of a discontinued image.
- **[Jaeger trace analytics](https://docs.opensearch.org/latest/observing-your-data/trace/trace-analytics-jaeger/):** In the previous Docker Compose example, Jaeger didn't store any trace data in OpenSearch, a problem first reported in 2023. We rewrote the example for Jaeger v2 and the current OpenSearch version, and trace data from the example application now appears in trace analytics.
- **[Rolling upgrade lab](https://docs.opensearch.org/latest/migrate-or-upgrade/rolling-upgrade/rolling-upgrade-lab/):** The previous lab upgraded a 1.3.7 cluster to 2.5.0, and its steps didn't apply to 3.x. The updated lab upgrades a 2.19.6 cluster to 3.9.0.

### Style rules and the verifications that enforce them

Hundreds of community members contribute to the documentation, so we published the [OpenSearch Content Style Guide](https://style-guide.opensearch.org/) to keep pages written by different authors consistent. The style guide includes information about writing documentation, blog posts, UI text, and error messages. You can check grammar, punctuation, and capitalization rules in the [Writing Guide](https://style-guide.opensearch.org/WRITING_GUIDE.html); learn the syntax for callouts, tables, and code blocks in the [Markdown Formatting Guide](https://style-guide.opensearch.org/MARKDOWN_FORMATTING_GUIDE.html); or follow the [API Style Guide](https://style-guide.opensearch.org/API_STYLE_GUIDE.html) to structure an API reference page. The style guide is searchable, so you can quickly confirm whether _command line_ needs a hyphen or whether _log in_ is one word or two.

We also expanded the [Vale](https://vale.sh/) rules that enforce the style guide and run automatically on every pull request. One new rule flags a sentence that introduces a table and ends in a colon instead of a period.

## How you can help

Many of the changes described in this post started with reader feedback. If a page has incorrect, unclear, or missing information, use the feedback form on the page or [open an issue](https://github.com/opensearch-project/documentation-website/issues/new/choose) in the `documentation-website` repository. You can also submit a fix directly by opening a pull request. For more information, see the [contribution guidelines](https://github.com/opensearch-project/documentation-website/blob/main/CONTRIBUTING.md).

When we tested the documentation, the most common source of errors was a code change that had been merged without a matching documentation update. If you're a developer, help us keep the documentation current by opening a documentation pull request for every code change that affects users.

The following tips can help a documentation pull request pass review faster.

### Draft your page

Before you start writing, decide whether your content belongs in a blog post or in the documentation. Content that readers will need to find months from now to complete a task belongs in the documentation. If you're not sure, see [Blog post or documentation?](https://style-guide.opensearch.org/BLOG_STYLE_GUIDE.html#blog-post-or-documentation) in the Blog Style Guide.

Whether you write documentation yourself or with an AI agent, use the following resources:

- Read the [published style guide](https://style-guide.opensearch.org/) or provide your agent with the [Markdown source files](https://github.com/opensearch-project/documentation-website/tree/main/style-guide).
- Start from one of the [page templates](https://github.com/opensearch-project/documentation-website/tree/main/templates), such as the API or procedure template.
- Run Vale locally at the suggestion level: `vale --minAlertLevel=suggestion path/to/file.md`. Suggestion-level rules flag colloquialisms, phrasal verbs, and other patterns that are unsuitable for documentation. Fixing these patterns makes documentation easier to read and translate into other languages. Pull request checks report only errors and warnings, so you'll see these suggestions only when you run Vale yourself.

You don't need to know where your page belongs in the navigation. If you have questions about placement, mention them in your issue or pull request. Your reviewer will place the page during the documentation review.

### Test before you submit

Before you open a pull request, test the code and the documentation:

- Run every example against a running cluster.
- Build the documentation site locally to verify that your page renders correctly. We rewrote the site rendering code, which decreased the build time from about 7 minutes to under 4---though you might miss the cup of coffee you had while you waited for the build.

## Thank you to our contributors

More than 200 community members contributed to the documentation repository in each of the last two years. Their submissions ranged from one-line fixes for errors that they found while using OpenSearch to new documentation that was thousands of lines long. Thank you to everyone who has helped improve the documentation!

We look forward to your next contribution. If you have questions, join us in the [#documentation](https://opensearch.slack.com/archives/C052GAV1MQF) channel in the [OpenSearch Slack workspace](https://opensearch.org/slack/).
