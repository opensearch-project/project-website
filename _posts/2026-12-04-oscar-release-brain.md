---
layout: post
title: "From chat assistant to intelligent release orchestrator: The next chapter of OSCAR"
authors:
  - sayaligaikawad
date: 2026-12-04
categories:
  - technical-posts
tags:
  - oscar
  - releases
  - ai-agents
---

In September 2025, we introduced [OSCAR](https://opensearch.org/blog/meet-oscar-the-ai-chat-assistant-that-makes-opensearch-releases-easier-for-everyone/), the OpenSearch Conversational Automation for Releases, as a beta chat assistant in the OpenSearch Slack workspace.

OSCAR had a simple goal: to make OpenSearch releases easier for everyone, not just the handful of people who already knew where to find the dashboards, Jenkins jobs, and wiki pages.

A year later, that goal has been put to the test across multiple releases. In this blog post, we'll review what OSCAR is and what we've built since the beta release. We'll also showcase how OSCAR helped an external contributor release OpenSearch and OpenSearch Dashboards releases.

## A quick refresher: What is OSCAR?

OpenSearch releases follow a regular cadence across dozens of repositories. Coordinating a release involves tracking build and integration test health, triggering Jenkins workflows, contacting component owners, and communicating progress across several Slack channels.

For newcomers, getting involved can be challenging. Much of the knowledge needed to navigate the process is scattered across different systems, and much of the work is repetitive.

We built OSCAR as a multi-agent assistant hosted on Amazon Bedrock. When you interact with OSCAR in natural language, a supervisor agent routes each request to the appropriate specialist, including agents for metrics, Jenkins, and a documentation knowledge base.

For the full story of how OSCAR started, including its architecture and the 3.2.0 pilot, see the [original announcement](https://opensearch.org/blog/meet-oscar-the-ai-chat-assistant-that-makes-opensearch-releases-easier-for-everyone/).

## What did we learn?

Using OSCAR across several releases helped us identify the limitations of the beta version. We documented these gaps in a public [enhancement proposal](https://github.com/opensearch-project/oscar-ai-bot/issues/18), outlining the work needed to bring OSCAR to general availability.

The main challenges were:

- **Scattered information**: OSCAR knew where to find information but lacked the orchestration needed to bring the information together into a meaningful release summary.
- **No common framework**: Jenkins and metrics were modular, but there was no standard interface for integrating additional services.
- **Expensive Jenkins onboarding**: Only three workflows had been integrated. Each required heavily customized code that needed updating whenever workflow parameters changed, because no central file defined their configuration.
- **Limited metrics queries**: A custom query builder restricted the questions you could ask and was vulnerable to changes in index mappings.
- **An outdated knowledge base**: Documentation was maintained as a manual snapshot, making it difficult to keep information current.
- **Opaque errors**: Intermittent Amazon Bedrock throttling appeared as a generic "unexpected error." Without useful feedback, some users discontinued using OSCAR.
- **Manual deployments**: Deployment stacks depended on one another through a lengthy list of environment variables, making deployments difficult to manage.

We turned each of these challenges into a tracked improvement. Here's what we built.

## What's new?

Since the beta, OSCAR has gained two new agents. Additionally, OSCAR's Jenkins and metrics agents have been updated to require less custom code.

### New agents

The GitHub specialist and the Security Advisories agent bring two areas of release work into Slack that previously required separate tools.

#### GitHub specialist

Release work involves a considerable amount of routine GitHub housekeeping. This includes merging automated version increment and release notes pull requests across more than 40 repositories, transferring issues, and posting comments on multiple related issues.

The GitHub specialist brings these capabilities directly into Slack, allowing release managers to handle common GitHub operations without switching between tools.

OSCAR can now perform the following tasks:

- Search and list GitHub issues and pull requests.
- Verify CI status and identify reviewers.
- Merge pull requests individually or in bulk across the organization.
- Transfer issues between repositories.
- Post comments across multiple issues.
- Create meta-issues that link related subissues.
- Search for repository maintainers.
- Create tags and branches from a specified commit.

The agent also responds to GitHub @mentions forwarded through webhooks. It retrieves the context from the corresponding Slack thread, so you don't have to repeat information in later messages.

#### Security Advisories agent

Security is a critical part of every OpenSearch release. A release cannot be published with unpatched vulnerabilities of medium or higher severity that have been publicly known for more than 60 days.

The [OpenSearch Security Advisories platform](https://advisories.opensearch.org/projects) tracks CVEs across all OpenSearch and OpenSearch Dashboards components. Previously, monitoring these vulnerabilities was largely a manual responsibility for release managers, who had to monitor dashboards, identify component owners, and track fixes.

The new Security Advisories agent can perform these tasks in Slack:

- **Identify the release blockers**: Ask OSCAR for "all CVEs for the 2.19.6 release components." OSCAR determines the relevant branch, verifies the severity and age thresholds, and returns the results grouped by severity and component. Unpatched CVEs are also factored into the release readiness verdict.

- **Respect access permissions**: The agent follows the existing access model of the Security Advisories platform. Administrators can see all vulnerability details, while maintainers can access details for their own projects. If you aren't an administrator or a maintainer, you receive a link to the dashboards without specific CVE details, which remain sensitive until the vulnerabilities are fixed.

- **Move from identifying vulnerabilities to fixing them**: OSCAR can open pull requests to update vulnerable dependencies in npm and Maven projects. It supports both the main branch and release branches, such as 2.19 and 3.8, allowing fixes to be included in patch releases. Before proposing a fix, OSCAR verifies that the patched version is available. It can also address multiple dependencies in a single batch. Maintainers remain responsible for reviewing and merging every pull request.

### Enhancements to existing agents

The Jenkins and metrics agents now require less custom code to maintain.

#### A Jenkins agent that scales

Previously, integrating a new Jenkins workflow required custom code for that specific workflow. This made onboarding expensive and ongoing maintenance difficult.

OSCAR now discovers Jenkins jobs dynamically. When given a request such as "Run the docker scan for 3.8.0," it identifies the appropriate job and determines the parameters that are required and optional. This eliminates the need for per-workflow custom code. 

We also introduced several additional capabilities:

- **Log retrieval**: You can ask OSCAR why a build failed instead of navigating through the Jenkins UI to find the relevant logs.
- **Two-person approval (2PR)**: Critical workflows require approval from two people before execution.
- **Centralized workflow definitions**: Jenkins workflow definitions are now maintained in one location, reducing duplication and ongoing maintenance.

#### A metrics agent that understands questions

The metrics agent now uses OpenSearch's own [agentic search](https://docs.opensearch.org/latest/vector-search/ai-search/agentic-search/index/), so you can ask open-ended questions about build, test, and release data without requiring OSCAR to maintain custom query builders. For example, you can ask "Which components are failing integration tests for the RPM x64 build of the 3.10.0 release?"

For requests that require complete, repeatable results, such as calculating the release readiness verdict or getting CVE information, OSCAR supplements agentic search with fixed OpenSearch query DSL queries.

## OSCAR as an intelligent release assistant

The biggest change since the beta has been evolving OSCAR from a conversational release assistant into a source of **release intelligence** for the OpenSearch release process.

As described in the [RFC](https://github.com/opensearch-project/oscar-ai-bot/issues/159), OSCAR now acts as an advisory layer that continuously monitors release readiness, interprets criteria as they evolve, and communicates a Red/Yellow/Green verdict along with its reasoning. It also proactively reminds release managers as important deadlines approach, while keeping humans firmly in control of release decisions.

### Understanding release readiness

OpenSearch releases follow a fixed schedule with set dates for each stage. Each release progresses through several stages:

1. Version increment
2. Feature freeze
3. Code complete
4. Release candidate
5. Go/No-Go vote
6. Release

Before the release window opens, a set of **entrance criteria** must be satisfied. These include assigning owners, preparing documentation, and completing security reviews.

Before a release can be shipped, it must meet a separate set of **exit criteria**, including passing integration tests, having no unpatched CVEs older than 60 days, publishing performance benchmarks, and preparing the release blog.

These requirements are defined in [RELEASING.md](https://github.com/opensearch-project/.github/blob/main/RELEASING.md#entrance-criteria-to-start-release-window) and tracked in an automatically generated GitHub release issue, which serves as the canonical record for each version.

Previously, tracking these requirements presented major challenges:

- **Manual, scattered state tracking**: Release managers had to update criteria tables by hand, monitoring Jenkins chore jobs, more than 40 component repositories, documentation pull requests, and other sources. There was no centralized, machine-readable view of release readiness.

- **No proactive alerts**: No alert automatically reminded release managers when deadlines approached and criteria remained unmet. As a result, issues such as unmerged release notes or failing builds were often discovered reactively, sometimes too late to address without delaying the release.

- **No interpretation of overall readiness**: Chore jobs reported individual pass/fail results for each component, but no component consolidated those results into an answer to the fundamental question: "Is this release ready?" Release managers had to manually assess more than a dozen criteria across OpenSearch and OpenSearch Dashboards.

- **Undocumented release decisions**: Go/No-Go decisions were made across meetings, GitHub issues, and Slack discussions. There was no consistent record of the release state at the time of the decision, who made it, or whether automated checks agreed.

- **An inconsistent sense of urgency**: There was little urgency early in the release cycle, followed by a scramble during the final days before the release window opened.

### How OSCAR addresses these challenges

OSCAR now addresses all these challenges by dividing responsibilities among four components, each with a clearly defined role:

- **OSCAR is the brain**: As the top-level orchestrator, OSCAR determines the monitoring cadence based on release dates, interprets the criteria, and predicts a Red/Yellow/Green readiness verdict with supporting reasoning. It notifies the release manager, answers ad hoc questions, and records the human's decision.

- **Jenkins is the hands**: Jenkins checks the criteria every six hours and performs all write operations. These include writing the state of each criterion to the metrics cluster, updating the GitHub release issue, and recording Go/No-Go decisions.

- **The metrics cluster is the memory**: Two dedicated indexes store the release schedule and a document for each criterion. Together, they provide a machine-readable representation of the release issue that OSCAR can use for reasoning and dashboards can use for visualization.

- **The GitHub release issue remains the system of record**: It continues to serve as the canonical, human-facing record of release status. Jenkins updates the criteria it can verify automatically, while people remain responsible for criteria requiring human judgment, such as sanity testing and roadmap updates.

Importantly, **OSCAR does not drive the release itself**. It does not advance the release window, trigger release jobs unattended, write directly to the metrics cluster, or edit the criteria tables in the release issue. Its role is to monitor, interpret, and advise. A human makes the decisions.

The following diagram illustrates how these four components work together.

<img src="/assets/media/blog-images/2026-12-04-oscar-release-brain/oscar-architecture.png" alt="Architecture of OSCAR as an intelligent release assistant" class="img-centered"/>

### Other enhancements

Beyond the agents, we changed how OSCAR is extended, how it updates its knowledge base, how it reports errors, and how it protects write operations.

#### A unified framework for new capabilities

We moved OSCAR to a plugin-style architecture. Every agent, including Jenkins, metrics, and newer additions, now follows the same base interface and registers with the supervisor, which routes requests to the appropriate agent.

This makes extending OSCAR much simpler. Adding a new capability requires implementing the common interface rather than modifying the core architecture.

For more information, see the [onboarding guide](https://github.com/opensearch-project/oscar-ai-bot/blob/main/ONBOARDING.md).

#### Automatic knowledge base updates

Documentation is now synchronized into OSCAR's knowledge base automatically rather than being updated manually. We also added release notes, allowing OSCAR to answer questions about what changed in a particular version.

#### Better error handling

OSCAR now handles Amazon Bedrock throttling and other failures more gracefully. It distinguishes between retryable and non-retryable errors and raises Amazon CloudWatch alarms and notifications when a component or service is unhealthy.

Instead of showing you a generic error message, OSCAR provides a more useful explanation of what went wrong.

#### Built-in safety

As OSCAR gained additional capabilities, we also invested in stronger safeguards:

- **Amazon Bedrock guardrails** protect both inputs and outputs, with graceful handling when a guardrail is triggered.
- **Two-person approval** is required for critical operations.
- **Identity mapping** connects Slack and GitHub users so that permissions are applied to the correct person.
- **Prompt injection defenses** protect agents that process untrusted content.

## A new contributor on the 3.7.0 release team

OSCAR was never intended to be just another automation tool. One of its primary goals was to lower the barrier to participation, making it possible for someone with no previous open source release experience to become part of the process.

With OpenSearch 3.7.0, we saw that goal become a reality.

Himanshu Ramchandani, an external contributor with no prior experience participating in an open source release, joined the release team and helped release version 3.7.0.

The release team provided mentorship, while OSCAR kept release status visible and handled much of the operational work. This allowed the contributor to focus on learning how the release process works and understanding how all the pieces fit together.

Here is what Himanshu shared about the experience:

> Thank you for all the knowledge sharing during this release process. It was a great experience. This was my first time being involved in an open-source project release, and I just wanted to say thanks to everyone on the release team for this opportunity.

> The release process was super organized, and I really appreciated all the patience and help while I was getting up to speed and asking lots of questions along the way.

> I learned a ton from this experience and have a much better understanding of how everything comes together behind the scenes. Looking forward to being involved again and hopefully taking on more tasks in future releases.

This is exactly the outcome we hoped to achieve. Mentorship and good documentation will always be essential, but OSCAR helps newcomers get from "Where do I even start?" to "I can do this" much faster.

## What's next?

Our upcoming work focuses on automating more of the release process, extending OSCAR to project administration tasks, and migrating OSCAR to Amazon Bedrock AgentCore.

### From release intelligence to release management

As an intelligent release assistant, OSCAR knows the release status and can explain it and recommend the next steps. However, it still acts primarily when you ask it to.

Release managers must still manually trigger builds, tests, locks, promotions, and tags. When any of these fail, the release manager must notice the problem and find the right person to address it.

Patch releases make this particularly apparent. They are repetitive and follow a predictable schedule, yet each one requires the same manual steps at the same points in the release timeline. With the 2.x and 3.x patch release lines now running in parallel, this workload effectively doubles.

Our next step is to extend OSCAR from reporting and recommending to executing release operations.

Moving closer to a one-click release experience, our goal is to build an **autonomous release orchestrator** that can manage a release from kickoff through post-release checks, following the established timeline without waiting for someone to initiate every step.

### OSCAR as a general project companion

OpenSearch is a large open-source project, and many routine administrative tasks still depend on a relatively small number of people who hold the necessary permissions. This can create bottlenecks.

Building on the GitHub agent, we want to expand OSCAR's role in Slack to handle more of these tasks, including:

- **Repository and maintainer administration**: Creating repositories, updating maintainer lists and CODEOWNERS files, and managing team membership.
- **Issue and pull request triage**: Routing new issues to the appropriate repositories and sending reminders about stale pull requests.
- **Contributor onboarding**: Answering questions about project governance, ownership, and contribution guidelines.

These capabilities will retain the safeguards already built into OSCAR, including per-action permissions, confirmation before making changes, two-person approval for access changes, and audit logging.

### Enhancing the OSCAR architecture

OSCAR was originally built on Amazon Bedrock Agents, a platform that is approaching end of life.

We plan to migrate OSCAR to [Amazon Bedrock AgentCore](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-frameworks/amazon-bedrock-agent-core.html), a managed service for building, deploying, and operating agents securely at scale.

We expect this migration to provide several benefits:

- **Less infrastructure to manage**: Hosting, scaling, and isolation are handled by the managed service.
- **Simpler tool integration**: Existing services can be exposed to agents through a consistent integration model.
- **Better context management and security**: Managed memory and identity controls provide stronger foundations for agent interactions.
- **Improved observability**: Tracing and monitoring make it easier to understand and troubleshoot agent behavior in production.

Together, these improvements should make OSCAR easier to extend and faster to evolve. Existing safeguards will carry over, and we'll migrate gradually to ensure that releases are never put at risk.

### Additional improvements

We also have several additional improvements planned:

- Finer-grained access control for all agents, so permissions can be configured at the individual action level.
- Broader CVE remediation capabilities, including support for other projects under the OpenSearch Project and more complex dependency scenarios.

## Get involved

There are several ways to explore OSCAR and contribute:

- Ask OSCAR a question in the [OpenSearch Slack workspace](https://opensearch.org/slack/).
- Explore the code, file issues, and join discussions in the [oscar-ai-bot repository](https://github.com/opensearch-project/oscar-ai-bot).
- Read the [original announcement](https://opensearch.org/blog/meet-oscar-the-ai-chat-assistant-that-makes-opensearch-releases-easier-for-everyone/) to learn how the project started.

Many members of the OpenSearch community have contributed to OSCAR, and we'd love for you to be one of them.

**Interested in helping with a future release?** Reach out to the release team on the [Releases Slack channel](https://opensearch.slack.com/archives/C0561HRK961), and we'll pair you with a mentor.