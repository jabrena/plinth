# Beyond the Repository: Why Your Domains Need Knowledge Bases for AI Agents
Written by Juan Antonio Breña Moral

## Introduction

In 2026, the industry keeps moving at a high pace to integrate the new pieces of the modern AI stack into Enterprise Java Software development: `language` / `decision` and other models, AI agent tools, engineering harnesses with Agent plugins, and [agentic pipelines with different complexity](https://www.javaadvent.com/2025/12/delegating-java-tasks-to-supervised-ai-dev-pipelines.html). This speed has a downside: when these elements are wired into development workflows without the right context, they can introduce bugs that pass every check in their own repository and still reach production.

The motivation of this article is to raise awareness of a specific blind spot: in many enterprise scenarios, the context of a single repository is **not** enough to implement an issue safely. By the end, you will see why specifications alone do not close that gap, what a software engineering knowledge base is, how AI agents should use it, and how to keep it alive and measure whether it helps.

## Why AI agents need better context?

When frontier models lack context, they fill the gaps with *assumptions*, and because the models are non-deterministic, those assumptions can change from one run to the next. Even a trivial Java task shows this. Without guidance, an agent may wonder where the new class should live, whether to compile with `javac` or with Maven, whether the generated `.class` files belong in the commit, or whether to print with `System.out.println` or with `IO.println` from Java 25.

This is the *easy* case. All of these answers live inside the repository, and today they are well covered by files such as `AGENTS.md`, agent skills. In the IDE, any remaining gaps are cheap to close: you continue the conversation, correct the agent, and after a few iterations the result is what you expected. That approach does not scale once agents run in pipelines and open pull requests on their own. There is nobody in the loop to correct them, so they have to get it right the first time.

The hard case starts outside the repository. Consider a common enterprise landscape: ***a large microservice architecture with hundreds of services*** where the services are not organized by domain and subdomain. They grew over the years, team by team, and the only map of who calls whom is scattered across `Wikis`, `OpenAPI` and `Avro` files owned by other teams, and the heads of a few senior engineers. An agent working on one of these services sees only that service. It cannot see the services that consume it.

Ask that agent to rename `customerId` to `clientId` in the `Order` record of one service. Inside the repository, the change is correct. It compiles, the unit tests pass, the integration tests pass, and the acceptance criteria are met. Then the change is deployed and production breaks. The mobile app consumed that field through an OpenAPI contract, a Flyway migration changed the database column, the Kafka event schema changed under the fraud and notification services, and the data lake ETL jobs and BI reports still expect the old name. Without clear domain boundaries, none of those consumers are visible from the repository where the change was made. The repository cannot always be the unit of correctness.

A better specification would not have saved this change. Specifications solve task ambiguity: they say what the change should do. They do not solve system blindness: they do not say what else the change will affect.

The missing context sits in layers:

[![Four nested context layers: Task inside Repository (code, tests), inside System (consumers, contracts, other repositories), inside Organization (ownership, decisions, business constraints)](jcconf-1.png)](https://jabrena.github.io/plinth/jcconf-2026/index.html#/7/4)

Most coding agents start at the task and the repository, but many dependency failures live in the system and organization layers. AI may also amplify Conway's Law. Organizations design systems that mirror their communication structures, and the places where teams rarely talk are exactly where the system and organization layers are poorly documented. A human crossing that boundary usually pauses to ask the other team. An agent does not know there is a boundary, so it generates changes across it faster than anyone can review them.

The obvious workaround, putting every engineering guideline and every system description into every conversation, does not scale either. It fills the context window and still misses whatever nobody wrote down.

Part of the knowledge that would have prevented the failure already exists, in contracts, schemas, ADRs and wiki pages, but it is fragmented and not accessible to AI agents. The rest is tacit: it lives in people's heads and has to be captured deliberately. Like user prompts, that knowledge should be decoupled from any particular agent and treated as another IT asset: something an organization owns, versions, reviews and maintains.

## What is a software engineering knowledge base?

A software engineering knowledge base is a structured, curated and reusable collection of knowledge that developers and AI agents can draw on. Its purpose is to make the **system** and **organization** layers as visible to an agent as the repository already is.

The natural unit for organizing it is the domain. Each domain, or bounded context, describes its own language, rules, contracts and consumers, and a shared context map describes how domains relate to each other. If your services are not organized by domain yet, building the knowledge base is a good way to start drawing those boundaries, because writing down "who consumes this contract" forces the question "which domain does this belong to?".

The tables below group the knowledge by the context layer it serves. The examples are about *your organization's* choices: models already know what Spring Boot or SOLID are; they do not know which framework version you standardized on, which rules you enforce, or why.

**System layer: what else a change touches**

| Knowledge category | Examples |
|---|---|
| Integration knowledge | Service catalog, consumer map, contract ownership, which services publish and subscribe to which topics |
| Data mapping knowledge | Domain-to-database mappings, DTOs, API and event schemas, compatibility rules, downstream ETL and reporting dependencies |
| Architectural knowledge | Domain boundaries and context map, Hexagonal architecture, Strategic DDD, ADRs |

**Organization layer: who decides and what constrains the change**

| Knowledge category | Examples |
|---|---|
| Domain knowledge | Business rules, ubiquitous language, constraints |
| Organizational knowledge | Ownership, standards, security policies, governance, change approval paths |
| Strategic knowledge | Business goals, capabilities |
| Regulatory knowledge | Compliance requirements, legal constraints |
| Service operations knowledge | Service-level objectives, incident impact, delivery processes |

**Engineering practices: how the organization builds software**

| Knowledge category | Examples |
|---|---|
| Framework knowledge | Approved frameworks and versions (Spring Boot, Quarkus, Micronaut, Jakarta EE) and the reasons behind those choices |
| Quality knowledge | Testing patterns, enforced PMD and Sonar rules, review checklists |
| Build and delivery knowledge | Maven conventions, CI/CD pipelines, profiling, observability |

Engineering practices often overlap with what already lives in `AGENTS.md` or agent skills. The difference is scope: those files describe *one* repository, while the knowledge base holds what is shared across repositories and teams.

A knowledge base entry does not need to be complex. A versioned Markdown file per contract is enough to start:

```markdown
---
type: contract
domain: ordering
name: Order
owner: team-checkout
reviewed: 2026-11-20
---

# Order contract

## Fields
- `customerId` (string, required): identifier of the customer in the CRM domain.

## Consumers
| Consumer | Domain | Channel | Owner |
|---|---|---|---|
| mobile-app | channels | OpenAPI `GET /orders/{id}` | team-mobile |
| fraud-service | risk | Kafka `orders.v1` (Avro) | team-risk |
| notification-service | engagement | Kafka `orders.v1` (Avro) | team-engagement |
| orders ETL | analytics | `orders` table, column `customer_id` | team-data |

## Change rules
- Breaking changes require a new version and a deprecation window of 90 days.
- Notify the owners of every consumer before merging.
```

## Using a knowledge base in your daily work

Knowledge bases have long helped people find relevant information when addressing an issue. Today, they can provide the same foundation for both software engineers and AI agents:

| Stage | Role | Examples |
|---|---|---|
| Sources | Raw material the knowledge comes from | Contracts, schemas, ADRs, postmortems, wiki pages |
| Knowledge base | Curated knowledge, organized per domain | Versioned entries with an owner and a review date |
| Engineers | Browse and maintain the knowledge | Web interface |
| AI agents | Query the knowledge while planning and implementing changes | MCP server |

Exposing the knowledge base through an MCP server is necessary, but it is not sufficient. An agent that is blind to the system does not know what it does not know, so it will not ask a question it has no reason to ask. Access has to come with **retrieval triggers**: explicit points in the workflow where consulting the knowledge base is mandatory, for example:

- An agent skill or rule that says: *before changing a public API, an event schema or a database table, query the knowledge base for its consumers and owners.*
- A step in the agentic pipeline that runs an impact query on the files changed in a pull request and attaches the result to the review.
- A step in specification refinement, in OpenSpec, Spec Kit or similar frameworks, that adds the affected consumers and constraints to the specification before any code is written.

The knowledge base does not replace deterministic guardrails such as consumer-driven contract tests (Pact), schema registry compatibility checks or database migration reviews. Those guardrails catch a breaking change *after* it is written. The knowledge base helps the agent *plan* the right change in the first place, and it covers what guardrails cannot express: ownership, business constraints, regulatory obligations and consumers that have no automated test, like a BI report.

## Replaying the rename with a knowledge base

Go back to the rename of `customerId` to `clientId`, and run it again with a knowledge base and a retrieval trigger in place:

1. The agent receives the issue and plans to modify the `Order` record.
2. Its skill detects that `Order` is a public contract and triggers a query to the knowledge base through MCP: *who consumes `Order.customerId`?*
3. The knowledge base returns the entry above: the mobile app through OpenAPI, the fraud and notification services through the `orders.v1` Avro schema, and the analytics ETL through the `customer_id` column, together with the change rules.
4. The agent changes its plan. Instead of a rename, it proposes an additive change: add `clientId`, keep `customerId` as deprecated, dual-write the column, and publish a new event version.
5. The pull request lists every affected consumer and its owner. Because the change crosses domain boundaries, the pipeline does not auto-merge it and requests review from the owning teams.

The model, the prompt and the specification are the same as in the first attempt. The only difference is that the agent could see the system and organization layers. That is the essence of the idea.

## How is this different from…?

- **`AGENTS.md` or agent skills?** They describe how to work inside *one* repository and travel with it. The knowledge base describes what is shared *across* repositories and teams. Skills are a good place to put the retrieval triggers that point to the knowledge base.
- **RAG over Wiki?** RAG retrieves fragments from whatever was written, at query time, with no guarantee that the content is current, consistent or owned. A knowledge base is curated, structured per domain, versioned and reviewed, so the answer to "who consumes `Order`?" is one entry with an owner, not five contradictory pages.
- **Contract tests and schema registries?** They are deterministic safety nets and you should keep them. They detect a broken contract after the change is written; the knowledge base informs the plan before it is written, and covers consumers and constraints that no test captures.

## Who should maintain it?

Ownership should be federated, mirroring the organization itself:

- **Platform Engineering or technical architecture teams** own the knowledge base as a shared product: the storage, the entry schema, the MCP server, its security and access control, and the retrieval triggers distributed to agents.
- **Domain teams** own the content of their domain: their contracts, consumers, rules and decisions. Nobody outside the team can keep that knowledge correct.

Content enters the knowledge base from several sources. Some is extracted from artifacts that already exist, such as OpenAPI and Avro files, ADRs and service catalogs. Some is captured from tacit knowledge, for example when a postmortem reveals a consumer that nobody had documented. And part of the maintenance can be delegated to agents themselves, following the [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) pattern described by Andrej Karpathy: an LLM reads new sources and integrates them into a persistent, interlinked set of Markdown pages, flagging contradictions with existing content, while humans review the changes.

Freshness matters more than completeness. A stale knowledge base is worse than none, because agents treat its content as truth. Every entry should have an owner and a review date, entries past their review date should be flagged, and changes to contracts should update the related entries in the same pull request. Because the knowledge base can contain sensitive regulatory, security or organizational knowledge, the MCP server should apply the same access control as the original sources.

## Measuring effectiveness

Usage alone does not prove that a knowledge base works. Measure first whether outcomes improve, then whether the knowledge base is being used.

**Outcome metrics**

- Breaking changes across service boundaries detected before merge versus after deployment.
- Change failure rate (DORA) for changes made by agents and by engineers.
- Agent pull requests reverted or reworked because of a missed consumer or constraint.
- Incidents whose postmortem names missing knowledge as a cause.

**Usage metrics**

Instrument the MCP server with observability tools to track requests, users or agents, latency, errors and feedback. Add a correlation ID and, when possible, link each request to an issue, pull request or agent run. Record metadata instead of sensitive content whenever possible.

Comparing similar changes with and without knowledge base usage shows correlation, not causation, so consider factors such as issue complexity, team, model and workflow.

## Conclusion

Specifications tell an agent *what* to change. A knowledge base tells it *what else* the change touches: who consumes it, who owns it, and which rules constrain it. As agents move from the IDE into pipelines that open pull requests without a human in the loop, the repository can no longer be the only context they see.

A practical first step: pick one domain, document its public contracts and their consumers as versioned entries with an owner, expose them through MCP, and add one retrieval trigger to your agents: *before changing a public contract, ask who consumes it.*

## Sources

- https://github.com/jabrena/plinth
- https://jabrena.github.io/plinth/jcconf-2026/index.html
- https://jabrena.github.io/plinth/dvbe26/index.html
- https://www.javaadvent.com/2025/12/delegating-java-tasks-to-supervised-ai-dev-pipelines.html
- https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
