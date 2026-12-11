---
name: get-started
description: Explain what Entity Enricher can do and take the user to the right first step. Use when the user asks what Entity Enricher can do, how to start with it, or what it can do with their documents or their data.
compatibility: Requires the Entity Enricher MCP server (https://entityenricher.ai/api/mcp/) connected.
---

# Get started with Entity Enricher

Entity Enricher does three things, in this order. A schema describes the entities the user works with and the facts wanted about each. An enrichment has a model fill that schema for one entity, from its own knowledge, from a web search or from the user's documents. A database sync delivers the results to the user's own database as tables.

Where the user starts depends on what they hold and what they want at the end. Find out both, then hand over to the skill of that step.

## 1. Look at what the organization already has

`list_schemas` shows the schemas, `get_stats` how much has been enriched so far. For a schema the user names, `list_database_syncs(schema_id=...)` shows whether it feeds a database. An organization that already has a schema rarely needs a new one.

## 2. Ask what is not yet known

Two questions, in one message, skipping what the user already said:

- **What do you start from?** Documents, records or a table of your own, a list of names, or only an idea of what you want to know.
- **What do you want at the end?** An answer once, a list enriched regularly, tables in your own database kept up to date, or a choice between models.

## 3. Hand over to the right skill

| The user wants | Skill |
|---|---|
| To define what to extract or to enrich, and has no schema for it | `create-schema` |
| To change a schema that exists | `refine-schema`, or `migrate-schema` when it feeds a database |
| To fill a schema for one entity or a list, or to extract a file into it | `enrich` |
| To understand a run that failed or came back incomplete | `recover-run` |
| The data in their own database | `connect-database` |
| To know why the database is missing data | `diagnose-sync` |
| To ask questions about the data, or to correct it | `query-data` |
| To know which model to use | `choose-model` |
| To sort out duplicates among recognised things | `curate-vocabulary` |

Most first requests come down to `create-schema` followed by `enrich`. Say the path in one sentence before starting it.

## 4. Say what it costs and what it does not promise

- By default a job runs on your own model: no credits are spent. The user may ask for the platform's models instead, which are billed.
- Some steps depend on the plan and on the role: a database sync and a benchmark need an owner on a plan that includes them. A refusal says which limit was met; relay it as it is.
- A result that fits the schema is not thereby true. Say which sources a run really used.
- A document or a record reaches Entity Enricher only when the user agrees to send it: the other skills ask before each upload.
- Entity Enricher never connects to the user's database, and never needs its password.

For a question about the product that neither the tools nor the guides answer, `ask_support` asks the product's support assistant. Each question counts against a daily quota.

## Guides

`enricher://docs` is the index of the guides, one per area of the product. A client that cannot read MCP resources finds them at https://github.com/TOT-Concept/mcp-server-entity-enricher/tree/main/examples/recipes.
