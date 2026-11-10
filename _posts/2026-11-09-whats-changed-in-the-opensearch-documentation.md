---
layout: post
title: "What's changed in the OpenSearch documentation since 2024"
authors:
  - kolchfa
date: 2026-11-09
categories:
  - community
meta_keywords: OpenSearch documentation, getting started, installation, OpenSearch clients, Data Prepper, documentation search, documentation style guide
meta_description: Learn how the OpenSearch documentation has changed since 2024, including new getting started paths, rewritten and tested installation and client guides, a complete Data Prepper reference, reliable version handling, and rebuilt site search.
excerpt: In 2024, the community told us what made the OpenSearch documentation hard to use. Since then, we've added getting started paths across the documentation, rewritten and tested the installation and client guides, reorganized the navigation around the way you work with OpenSearch, made sure that search engines show the current version, and rebuilt site search. This post walks through what changed and where to find it.
---

In June 2024, the blog post [So you want better OpenSearch documentation?](https://opensearch.org/blog/so-you-want-better-opensearch-documentation/) collected community feedback from OpenSearchCon Europe. The feedback was clear: the reference content was solid, but the documentation was hard to navigate, search engines kept returning outdated versions of pages, and site search needed work. In this blog post, we'll walk through what has changed since then, so you know what to expect when you open [docs.opensearch.org](https://docs.opensearch.org/latest/) today.

## The navigation follows the way you work with OpenSearch

We reorganized the top-level navigation to follow the order in which you work with OpenSearch: getting started, setting up and securing a cluster, getting data in, querying it, adding AI capabilities, and visualizing and monitoring your data in OpenSearch Dashboards, followed by the reference sections. Related topics that used to be spread across the site now sit together. For example:

- [Search](https://docs.opensearch.org/latest/search-plugins/) is the starting point for querying. It compares the query languages and leads to [Query DSL](https://docs.opensearch.org/latest/query-dsl/), [SQL and PPL](https://docs.opensearch.org/latest/sql-and-ppl/), [aggregations](https://docs.opensearch.org/latest/aggregations/), and [vector search](https://docs.opensearch.org/latest/vector-search/), which follow it in the navigation.
- Vector search content that used to be scattered across machine learning, search, and field type pages is now one section that starts with the basics.
- Topics for running a cluster are grouped by task, such as availability and recovery, workload management, load protection, and performance tuning.
- Reporting moved into the OpenSearch Dashboards section, next to the dashboards and visualizations that it exports.

Within sections, long pages that covered many features were split so that each page describes one feature, starting with what it does and when to use it. For example, each [mapping parameter](https://docs.opensearch.org/latest/mappings/mapping-parameters/index/) and each [pipeline aggregation](https://docs.opensearch.org/latest/aggregations/pipeline/index/) now has its own page with examples. To keep large sections easy to browse, we added a fifth navigation level.

The new [Concepts](https://docs.opensearch.org/latest/getting-started/concepts/) page explains the core terms that the rest of the documentation relies on, such as indexes, shards, replicas, mappings, analyzers, and relevance, and links to the page that covers each one in depth.

## A getting started path for each major area

[Getting started with OpenSearch](https://docs.opensearch.org/latest/getting-started/) is now a single continuous path. You install OpenSearch and OpenSearch Dashboards, learn how to send requests, create and manage documents, bulk-load data, and search it. The path ends with a new tutorial that analyzes the sample flight data that Dashboards loads in one click: you filter and sort the data, group it with aggregations, and see the same aggregations power a visualization. Each step builds on the data from the step before it, so you never have to re-create anything.

Other major areas have their own starting points:

- [Getting started with OpenSearch Dashboards](https://docs.opensearch.org/latest/dashboards/getting-started/) guides you from your first login through exploring data and building visualizations and dashboards.
- [Getting started with vector search](https://docs.opensearch.org/latest/vector-search/getting-started/) shows you how to create a vector index and run your first similarity search.
- [Getting started with Data Prepper](https://docs.opensearch.org/latest/data-prepper/getting-started/) replaces a single page that described Data Prepper 1.x. It covers installing Data Prepper using Docker or the Linux archive, configuring and running pipelines, and an end-to-end tutorial that ingests Apache logs into OpenSearch.
- [Ingesting observability data](https://docs.opensearch.org/latest/observing-your-data/ingesting-observability-data/) is the entry point to a restructured observability section. The getting started tutorial now takes you from ingesting logs to querying them and building a panel.
- [Getting started with the Security plugin](https://docs.opensearch.org/latest/security/getting-started/) covers the first steps in securing a cluster.

## Installation guides were rewritten and tested on every platform

Installation is the first thing most new users read, so we rewrote the [installation guides](https://docs.opensearch.org/latest/install-and-configure/) from the top. The landing page now leads with the quickstart and a single table of installation methods, grouped by type, that shows which methods install both OpenSearch and OpenSearch Dashboards.

We then installed OpenSearch and Dashboards with every method, following the documentation step by step on a clean host: Docker, tarball, RPM, Debian, Windows, Helm, Ansible, and the Kubernetes Operator. Every step that failed was fixed. We also added the following:

- Sections on preparing OpenSearch and OpenSearch Dashboards for production, which list what to change after a test installation: demo certificates, authentication, role mappings, published demo passwords, TLS, multiple nodes, and snapshots.
- "Common issues" sections that show the exact error messages you see, so that searching for an error leads you to the fix. Many of these come from the most-viewed installation threads on the community forum.
- A consistent structure for every Dashboards installation page, ending with how to open Dashboards, including on a remote host.

## Client guides that run as written

The [language client](https://docs.opensearch.org/latest/clients/) pages are where you go to connect an application to OpenSearch, and many of them hadn't been substantially updated since they were first written. We rewrote and tested the guides for all eight clients: Java, Python, JavaScript, Go, Ruby, PHP, Rust, and .NET.

Every client guide now teaches the same example, so you can compare clients or move between them. Each one creates an index with explicit settings and mappings, indexes documents individually and in bulk, searches with pagination and a date range query, and updates and deletes documents. Each page has a single sample program that connects to a secured cluster, with comments that mark the lines to change for a cluster without security. Every client is documented at its current release, and the examples for connecting to Amazon OpenSearch Service and Amazon OpenSearch Serverless were tested against real AWS resources.

## Complete reference for Data Prepper plugins

We compared every source, processor, sink, and buffer page in the [Data Prepper](https://docs.opensearch.org/latest/data-prepper/) plugin reference against the source code and documented every setting that was missing. Each newly documented setting was validated by running it in Data Prepper. We also fixed incorrect setting names, defaults, and examples, and rewrote the file source page to cover following log files as they grow, resuming after a restart, and handling rotated logs.

## Sections rewritten and tested against a running cluster

Beyond installation and clients, we're going through the documentation section by section, running every example against a live OpenSearch cluster and checking each description against the source code. When a page passes, you can trust that its requests work as written for the current version. The following sections have been rewritten or tested so far:

- [Aggregations](https://docs.opensearch.org/latest/aggregations/) now documents every supported aggregation, using consistent examples built on a sample dataset that you can also explore in Dashboards.
- [SQL and PPL](https://docs.opensearch.org/latest/sql-and-ppl/) is now a top-level section that documents every command.
- The [OpenSearch Dashboards](https://docs.opensearch.org/latest/dashboards/) section was reorganized, with step-by-step procedures and screenshots that match the current UI. We also audited every documentation link in Dashboards itself and fixed the help links upstream, so that they open the page they describe.
- A new [Scripting](https://docs.opensearch.org/latest/scripting/) section explains Painless and Lucene expressions, script contexts, field access, and script security. Pages that use scripts now link to it.
- The [ML Commons](https://docs.opensearch.org/latest/ml-commons-plugin/) pages and generative AI tutorials were tested with real model calls, and tutorials that used to be maintained separately in the ml-commons repository now live in one place in the documentation.
- The [vector search](https://docs.opensearch.org/latest/vector-search/), mappings, analyzers, ingest pipelines, and search results customization sections, and the parameter tables in the API reference.
- [Observability](https://docs.opensearch.org/latest/observing-your-data/) is organized around the classic observability apps and the observability workspace apps, so you can tell which app to use.
- The [Logstash](https://docs.opensearch.org/latest/tools/logstash/) pages and the [rolling upgrade lab](https://docs.opensearch.org/latest/migrate-or-upgrade/rolling-upgrade/rolling-upgrade-lab/) were rewritten for current versions.

## Search takes you to the current page

In 2024, one of the most common complaints was that search engines returned pages for old OpenSearch versions. Older versions of the documentation are no longer indexed by search engines, so a web search or an AI assistant answer takes you to the current version of the page. We also rebuilt how the documentation is indexed for the site search, which runs on OpenSearch, so that each result shows the page's own title and where the page belongs in the documentation.

## Consistent writing across the whole site

The documentation has hundreds of contributors, so consistency requires shared rules. We published the [OpenSearch Content Style Guide](https://style-guide.opensearch.org/), a searchable site that covers documentation, blog posts, UI text, and error messages. We also rebuilt the configuration of Vale, the automated style checker that runs on every pull request. Contributors now get feedback they can act on, and every section of the documentation was brought in line with the checks.

## Improved usability and easier contribution

Some of the changes you notice every day are small. The documentation site has a dark mode, and tabbed code samples show the same example in multiple languages, so you can switch to the language you use without leaving the page. We also rewrote the site rendering code so that the site builds much faster. As a result, contributors can preview their changes sooner, and merged fixes appear on the documentation site sooner.

## Thank you to our contributors

More than 200 people opened pull requests in the documentation repository in each of the last two years. Developers document the features they build, and community members fix what they find. Thank you to everyone who contributed.

## Help us improve the documentation

Many of these changes started with a comment from a reader. If something on a page is wrong, unclear, or missing, use the feedback form at the bottom of the page or [open an issue](https://github.com/opensearch-project/documentation-website/issues/new/choose) in the `documentation-website` repository. You can also contribute a fix directly. To get started, see the [contribution guidelines](https://github.com/opensearch-project/documentation-website/blob/main/CONTRIBUTING.md).

If you're a developer, the most valuable contribution is a documentation issue or pull request for each change that affects users. When we tested the documentation, the most common source of errors was a code change that shipped without a matching documentation update.

If you last visited the documentation a while ago, start with [Getting started](https://docs.opensearch.org/latest/getting-started/) and see what's new.
