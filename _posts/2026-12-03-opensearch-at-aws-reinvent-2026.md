---
layout: post
title: "OpenSearch at AWS re:Invent 2026: search is the retrieval layer for agents"
authors:
  - rkhoury
  - agani
date: 2026-12-03
categories:
  - community
meta_keywords: OpenSearch, AWS re:Invent 2026, e-commerce search, hybrid search, agentic search, OpenSearch 3.10, OpenSearch Software Foundation
meta_description: A recap of the OpenSearch booth at AWS re:Invent 2026, from an e-commerce search demo to what agents in production mean for search and the OpenSearch 3.10 features that support them.
excerpt: From November 30 to December 4, we joined the OpenSearch booth at AWS re:Invent 2026 as a member of the OpenSearch Software Foundation. Here is what we showed, what we heard, and why search is becoming the retrieval layer for agents.
featured_blog_post: false
featured_image: /assets/media/blog-images/2026-12-03-opensearch-at-aws-reinvent-2026/opensearch-booth.jpg
---

From November 30 to December 4, [Adelean](https://www.adelean.com/) was in Las Vegas for AWS re:Invent 2026. It was our first edition as a member of the OpenSearch Software Foundation, which we joined in September, and we spent most of the week on the OpenSearch booth (#2124) at the Venetian Expo, presenting our e-commerce search demo.

re:Invent means thousands of sessions and a lot of walking. For us, it was first and foremost a week on the booth, alongside the OpenSearch Project team and the other Foundation members, plus the keynote, the sessions, and many conversations with the community.

## A week on the OpenSearch booth

Our program on the booth included the following:

- Being on the booth every day, with the "E-commerce search at scale with OpenSearch" demo, presented by Amine and Roudy. It shows what OpenSearch brings to product search: hybrid search, query understanding, and relevance at catalog scale, along with a presentation of agentic commerce.
- Signal, the evening hosted by the OpenSearch Project on Wednesday at HaSalon, to meet the community and users.

The booth is also about conversations: users sharing their use cases, visitors discovering the difference between the open-source project, the Foundation, and the managed services built on it, and potential contributors. One message came up in every exchange: OpenSearch is Apache 2.0 licensed, governed by a neutral foundation within the Linux Foundation, and anyone can contribute.

![Roudy and Amine on the OpenSearch booth at AWS re:Invent 2026](/assets/media/blog-images/2026-12-03-opensearch-at-aws-reinvent-2026/opensearch-booth.jpg){:class="img-centered"}

The demo walked through the full path of an e-commerce query: searching a product catalog, tuning which fields count and how much, and finally letting an agent turn a photographed shopping list into a cart.

![Product search in the demo console](/assets/media/blog-images/2026-12-03-opensearch-at-aws-reinvent-2026/product-search.jpg){:class="img-centered"}

## Agents in production

The theme of the week was clear from the CEO keynote on Tuesday: the main users of the cloud are no longer only humans, they are agents. They read more data, call more tools, and generate traffic spikes that infrastructure was never designed for. Three things still keep companies from handing them real work: trust, cost, and security.

The sessions extended that message. Almost all of them started from the same observation: building an agent has become easy, running it in production much less so. Several talks showed how to treat an agent like any other piece of software, with its skills, tools, models, and policies going through CI/CD pipelines with evaluation and versioning. Trust can be broken down into four steps: scope the agent to its task, know which agent is acting, bound what it does and says, and be able to audit it afterward. Several sessions also covered cost: how to keep it under control without giving up new models as they come out.

The vocabulary has changed. Nobody talks about prompts or demos anymore, but about versions, verifiable bounds, budgets, and audit trails. For anyone used to running search engines in production, this is familiar ground.

## What it means for search

The word "search" was barely mentioned during the keynote, and yet it was everywhere. An agent is only as good as what it retrieves. Connecting a user's words to the right data is a relevance problem. It is the daily job of an e-commerce search engine when it understands that a query for a "warm sweater" should bring up wool.

OpenSearch is moving in the same direction:

- Hybrid search (lexical and semantic) works with a new [fusion mode](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/fusion-mode/), without a search pipeline: score normalization and combination (RRF, min-max, and others) are declared directly in the query, and a hybrid query can now be nested inside a `bool` query.

![Hybrid fusion moves into the query](/assets/media/blog-images/2026-12-03-opensearch-at-aws-reinvent-2026/hybrid-fusion-mode.svg){:class="img-centered"}

- Agentic search relies on search templates: the large language model (LLM) fills in parameters instead of writing the whole query, which makes it more predictable.

![The LLM fills a search template instead of writing the query](/assets/media/blog-images/2026-12-03-opensearch-at-aws-reinvent-2026/agentic-search-templates.svg){:class="img-centered"}

- In OpenSearch Dashboards, Agent Traces follows an agent conversation down to the LLM call or tool call that fails.

You can find these features and more in the [OpenSearch 3.10 release](https://opensearch.org/blog/explore-opensearch-3-10/).

## Takeaways

1. **Agents are going to production.** The debate is no longer about what they can do, but about how to trust them, control their cost, and secure them.
2. **Relevance moves upstream.** Agents need a layer that maps business vocabulary to the right data, which is what good search already does.
3. **Search is the foundation.** An agent is only as good as what it retrieves, and relevance remains a craft.

Thank you to the OpenSearch Project team for hosting us on the booth, and to everyone who stopped by to talk search. See you at the next event!
