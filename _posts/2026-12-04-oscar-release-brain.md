---
layout: post
title: "From chat assistant to release brain: The next chapter of OSCAR"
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

Last September (2025), we introduced [OSCAR](https://opensearch.org/blog/meet-oscar-the-ai-chat-assistant-that-makes-opensearch-releases-easier-for-everyone/), the OpenSearch Conversational Automation for Releases, as a beta chat assistant that lived in the OpenSearch Slack workspace. It had a simple promise: make OpenSearch releases easier for everyone, not just the handful of people who already know where every dashboard, Jenkins job and wiki page lives.

A year later, that promise has been tested by real releases. This post covers what OSCAR is, what we built after the beta, where it stands today, and what happened when an external contributor used OSCAR, and the release team around it, to ship OpenSearch and OpenSearch Dashboards releases.

## A quick refresher: What is OSCAR?

OpenSearch ships on a regular cadence across dozens of repositories, and a release involves a lot of coordination: tracking build and integration test health, triggering Jenkins workflows, chasing component owners, and announcing progress in the right Slack channels. For a newcomer, the barrier to entry is high. Much of the knowledge is scattered, and much of the work is repetitive.

OSCAR is a multi-agent assistant built on Amazon Bedrock. You ask it questions in natural language, and a supervisor agent routes your request to a specialist: one for metrics, one for Jenkins, and a knowledge base for documentation.

For the full story of how OSCAR started, including its architecture and the 3.2.0 pilot, read the [original announcement](https://opensearch.org/blog/meet-oscar-the-ai-chat-assistant-that-makes-opensearch-releases-easier-for-everyone/).

## What did we learn?

Running OSCAR through several releases showed us where the beta was limited. We captured those gaps in a public [enhancement proposal](https://github.com/opensearch-project/oscar-ai-bot/issues/18), with the goal of taking OSCAR to general availability:

- **Scattered information.** Even though OSCAR knew where everything was, it lacked the orchestration required to summarize a release.
- **No common framework.** Jenkins and metrics were modular, but there was no standard interface for adding new services.
- **Jenkins onboarding was expensive.** Only three workflows were onboarded, each with heavily customized code that had to change whenever the workflow's parameters changed with no single source of truth.
- **Custom DSL Metrics queries.** A custom query builder restricted what users could ask and broke when index mappings changed.
- **The knowledge base went stale.** It was a manual snapshot of documentation.
- **Errors were opaque.** Intermittent Bedrock throttling surfaced as a generic "unexpected error" message, and some users gave up on OSCAR because of it.
- **Deployments were manual.** Stacks depended on each other through a long list of environment variables.

Each of these became its own tracked piece of work. Here is how they turned out.

## So what's new?

### New agents

**GitHub Specialist**

Release work involves routine GitHub housekeeping: merging automated version-increment and release-notes PRs across 40+ repositories, transferring issues, and commenting on many related issues at once. The GitHub specialist lets release managers do all of this from Slack. OSCAR can search and list issues and PRs, check CI status and reviewers, merge PRs individually or in bulk across the organization, transfer issues between repos, post comments across multiple issues, open meta-issues that link related sub-issues, look up repository maintainers, and create tags or branches from a given commit. It also responds to @mentions forwarded from GitHub webhooks, picking up Slack thread context so you don't have to repeat yourself.

**Security Advisories Agent**

Security is a priority for every OpenSearch release. A release can't ship with unpatched vulnerabilities of medium or higher severity that have been publicly known for more than 60 days. The [Security Advisories platform](https://advisories.opensearch.org/projects) tracks CVEs across every component in OpenSearch and OpenSearch Dashboards, but staying on top of them used to fall on the release manager, who checked dashboards, matched CVEs to owners and chased fixes by hand.

The Security Advisories agent brings that work into Slack:

- **Ask, and get what stands in the way of the release.** Ask for "all CVEs for the 2.19.6 release components". OSCAR works out the branch, confirms the age and severity thresholds and returns the CVEs grouped by severity and component. Unpatched CVEs also count toward the release readiness verdict.
- **Details go only to the right people.** The agent follows the advisories platform's access model. Admins see everything and maintainers see details for their own projects. Everyone else gets a link to the dashboards, with no details of specific CVEs, which stay sensitive until they are fixed.
- **From finding to fixing.** OSCAR can open pull requests that bump vulnerable dependencies in npm and Maven projects, on main or on release branches such as 2.19 or 3.8, so fixes reach patch releases too. It confirms that the patched version exists before it proposes a fix and can fix many dependencies in one batch. Maintainers still review and merge every pull request.

### Enhancements to existing agents

**A Jenkins agent that scales**

Jenkins jobs are now discovered dynamically, so OSCAR can map a request like "run the docker scan for 3.8.0" to the right job and work out its required and optional parameters. That removed the per-workflow custom code that made the beta expensive to maintain. We also added:

- **Log retrieval**, so you can ask OSCAR why a build failed instead of digging through the Jenkins UI.
- **Two-person approval (2PR)** for critical workflows.
- **A single source of truth** for Jenkins workflows, which reduces maintenance overhead.

**A metrics agent that understands questions**

The metrics agent has moved to OpenSearch's own [agentic search](https://docs.opensearch.org/latest/vector-search/ai-search/agentic-search/index/) feature, so you could ask open-ended questions about build, test and release data without OSCAR maintaining query builders. For example, "which components are failing integration test for rpm x64 of 3.10.0 release". As we learned where that approach was less predictable, we moved to purpose-built OpenSearch DSL queries for more accurate, repeatable results. 

## OSCAR as the release state brain

The biggest enhancement since the beta was promoting OSCAR from a release chat assistant to an **intelligent release state brain** of the OpenSearch release process. As proposed in the [RFC](https://github.com/opensearch-project/oscar-ai-bot/issues/159), it is an advisory layer that continuously monitors release readiness, interprets partial or changing criteria, communicates a clear Red/Yellow/Green verdict with its reasoning, and proactively nudges the release manager as the release window approaches, all while keeping a human firmly in the decision seat.

OpenSearch follows a time-boxed release cadence. Each release moves through version increment, feature freeze, code complete, release candidate, go/no-go and release. Before the release window opens, a set of **entrance criteria** must be satisfied, such as owners assigned, documentation drafted and security reviews complete. Before the release ships, **exit criteria** must be met, such as integration tests passing, no unpatched CVEs older than 60 days, performance benchmarks posted and the release blog ready. These criteria are defined in [RELEASING.md](https://github.com/opensearch-project/.github/blob/main/RELEASING.md#entrance-criteria-to-start-release-window) and tracked on an auto-generated GitHub release issue that serves as the canonical record for each version.

Tracking them was painful in five ways:

- **Manual, scattered state tracking.** The release manager updated the criteria tables by hand, checking Jenkins chore jobs, 40+ component repositories, documentation PRs, etc. There was no single, machine-queryable view of release readiness.
- **No proactive alerting.** Nothing nudged the release manager when a deadline approached and criteria were still unmet, so gaps such as unmerged release notes or build issues were found reactively, often too late to fix without delaying the release.
- **No interpretive layer.** The chore jobs reported raw pass/fail per component, but nothing added them up into an answer to "is this release ready?" The release manager had to mentally synthesize more than a dozen criteria across OpenSearch and OpenSearch Dashboards.
- **Undocumented decisions.** The Go/No-Go call happened in meetings, issues and Slack threads, with no record of what the state was when the decision was made, who made it, or whether automation agreed.
- **Inconsistent cadence.** There was little urgency early in the cycle and a scramble in the final days before the window opened.

OSCAR now addresses all five by dividing the work among four agents, each with one job:

- **OSCAR is the brain.** As the top level orchestrator, OSCAR decides the cadence from the release dates, interprets the criteria, predicts a Red/Yellow/Green verdict with reasoning, notifies the release manager, answers ad-hoc questions and captures the human's decision.
- **Jenkins is the hands.** It runs the criteria checks on a schedule, every six hours, and performs every write: the per-criterion state in the metrics cluster, the updates to the release issue and the recorded Go/No-Go decision.
- **The metrics cluster is the memory.** Two dedicated indices hold the release schedule and a document per criterion, a machine-readable mirror of the release issue, so OSCAR can reason about it and dashboards can chart it.
- **The GitHub release issue stays the system of record.** It remains the human-facing canonical state. Jenkins writes back the criteria it can verify itself, and people keep the ones that need judgment, such as sanity testing and roadmap updates.

OSCAR does not drive the release. It never advances the release window, triggers release jobs unattended, writes to the metrics cluster or edits the release issue's criteria tables. It advises, and a human decides.

The following diagram shows how the four parts fit together.

<img src="/assets/media/blog-images/2026-12-04-oscar-release-brain/oscar-architecture.png" alt="Architecture of OSCAR as the release state brain" class="img-centered"/>

### Other enhancements

**A unified framework for new capabilities**

We moved OSCAR to a plugin-style architecture. Every agent, including Jenkins, metrics and the later additions, follows the same base interface and registers with the supervisor, which routes requests to the right one. Adding a new capability means implementing that interface rather than reworking the core. Check out the [on-boarding guide](https://github.com/opensearch-project/oscar-ai-bot/blob/main/ONBOARDING.md) for more details.

**Automatic knowledge base updates**

Documentation is now synced into the knowledge base automatically instead of by hand, and it now includes release notes, so OSCAR can answer questions about what changed in a given version.

**Better error handling**

OSCAR handles Bedrock throttling and other failures gracefully, distinguishes retryable from non-retryable errors, and raises CloudWatch alarms and notifications when something is unhealthy. Instead of a dead-end message, users get an explanation.

**Safety built in**

As OSCAR gained more power, we invested more in guardrails:

- **Bedrock guardrails** on inputs and outputs, with graceful handling when they trigger.
- **Two-person approval** for critical operations.
- **Identity mapping** between Slack and GitHub users, so permissions follow the person.
- **Prompt injection defenses** for any agent that reads untrusted content.


## A win for the community: starting with release 3.7.0

The goal behind OSCAR was never just automation. It was to lower the barrier so that someone who has never run an open source release can take part in one. With OpenSearch 3.7.0, that happened.

An external contributor, with no prior experience of an open source release, joined the release team and helped ship 3.7.0. The release team mentored them, and OSCAR kept the state of the release visible and took care of the mechanics, so they could spend their time understanding how a release comes together.

Here is what they told us:

> *Thank you for all the knowledge sharing during this release process. It was a great experience. This was my first time being involved in an open-source project release, and I just wanted to say thanks to everyone on the release team for this opportunity.*
>
> *The release process was super organized, and I really appreciated all the patience and help while I was getting up to speed and asking lots of questions along the way.*
>
> *I learned a ton from this experience and have a much better understanding of how everything comes together behind the scenes. Looking forward to being involved again and hopefully taking on more tasks in future releases.*

That is the outcome we were aiming for. Mentors and good documentation remain essential, and OSCAR helps a newcomer get from "where do I even start?" to "I can do this" faster.

## What's next

### From release state brain to release manager

As the release state brain, OSCAR knows where a release stands, explains why and recommends what to do next. But it acts only when someone asks. The release manager still triggers every build, test, lock, promotion and tag by hand, and when something fails, they have to notice it and find the right person to fix it.

Patch releases make the cost clear. They are repetitive and follow a fixed timetable, yet each one needs the same manual steps at the same points in the schedule. With 2.x and 3.x patch lines now running in parallel, that load doubles.

So the next step is to move OSCAR from reporting and recommending to doing. Moving closer to 1-click release goal, the aim is to design **autonomous release orchestrator**, so OSCAR can drive a release from kickoff to post-release checks on its own, following the release timeline without waiting to be asked.

### OSCAR as a general project companion

OpenSearch is an open source project, and a few people hold the permissions for many small administrative chores, which makes them a bottleneck. Building on the GitHub agent, we want OSCAR to take on more of this work in Slack, such as:

- Repository and maintainer housekeeping: creating repositories, updating maintainer lists and CODEOWNERS, and managing team membership.
- Issue and PR triage: routing new issues to the right repository and nudging stale pull requests.
- Contributor onboarding: answering questions about governance, ownership and contribution guides.

Each capability keeps the existing safeguards: per-action permissions, confirmation for changes, two-person approval for access changes, and audit logging.

### Enhancing the OSCAR architecture

OSCAR was built on classic Amazon Bedrock Agents, which is reaching end of life. We plan to move OSCAR to [Amazon Bedrock AgentCore](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-frameworks/amazon-bedrock-agent-core.html), a managed service for building, deploying, and operating agents securely at scale. We expect this to bring:

- **Less infrastructure to manage**, since hosting, scaling and isolation are handled for us.
- **Easier tool integration**, so existing services can be exposed to agents in a consistent way.
- **Better context and security**, through managed memory and identity controls.
- **Better visibility**, with tracing and monitoring of how agents behave in production.

Together, this should make OSCAR faster to improve and easier for contributors to extend. Existing safeguards carry over, and we will migrate gradually so releases are never at risk.

### More on our list

- Finer-grained access control for all agents, so permissions can be set per action.
- Wider CVE remediation, including other projects under the OpenSearch Project and trickier dependency cases.

## Get involved

- Ask OSCAR a question in the [OpenSearch Slack workspace](https://opensearch.org/slack/).
- Browse the code, file issues and join the discussion in the [oscar-ai-bot repository](https://github.com/opensearch-project/oscar-ai-bot).
- Read the [original announcement](https://opensearch.org/blog/meet-oscar-the-ai-chat-assistant-that-makes-opensearch-releases-easier-for-everyone/) to see where it all started.
- If you want to help with a future release, tell the release team. We'll pair you with a mentor.

OSCAR got this far through contributions from many people, and we'd love for you to be one of them.
