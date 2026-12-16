# Entity Enricher

Entity Enricher is an AI harness for building enrichment workflows and relational
databases. Start with documents, spreadsheets, or records from an existing database, and
enrich them with information from the web and model knowledge. Generate a schema from
examples or refine one yourself. Each enrichment field defines a question for the model to
answer and the shape the answer must take. Reuse the schema to enrich one record or a
batch, validate the output, and inspect missing values or failed steps.

Use the model you are already talking to, choose a model on the Entity Enricher platform,
or let the platform select one automatically. Benchmark models for quality, speed, and
cost. Run the same enrichment with several models and combine their answers field by
field. When the models disagree, an optional judge model can select the best-supported
answer for each unresolved field. Use semantic IDs to recognize the same entity across
records.

Turn published schemas into normalized tables with keys and relationships in a
PostgreSQL or SQL Server database you control. Link schemas that have an
entity in common so they feed the same tables of one database. The open-source
[ee-database](https://github.com/TOT-Concept/ee-database) client runs on your server or
laptop and keeps the database credentials on that machine. When you publish a schema
change that affects the database structure, Entity Enricher generates the migration and
ee-database applies it alongside ongoing data updates.

## Install

In GitHub Copilot CLI:

```
copilot plugin marketplace add TOT-Concept/mcp-server-entity-enricher
copilot plugin install entity-enricher@entity-enricher
```

In Cursor, add this repository as a plugin marketplace, then install **entity-enricher**.
In VS Code, add `TOT-Concept/mcp-server-entity-enricher` to the `chat.plugins.marketplaces`
setting, then install **entity-enricher**.

## What the plugin installs

- **The Entity Enricher connector**, the hosted server at `https://entityenricher.ai/api/mcp/`.
  The first time the assistant uses it, your browser opens the Entity Enricher sign-in page; once
  you authorize it, the assistant acts with your own account and role. There is no key to create
  or paste, and you can revoke the connection at any time under **Settings → API Keys →
  Connected Apps** in Entity Enricher.
- **Twelve skills**, one per kind of request. The assistant loads the matching skill on its own:
  it knows which step to start with, which decisions are yours to take, and what to report
  at the end.

| Skill | When you ask to |
|---|---|
| [`get-started`](skills/get-started/SKILL.md) | find out what Entity Enricher can do for you and where to begin |
| [`create-schema`](skills/create-schema/SKILL.md) | get a schema from documents, from your own records or from a description |
| [`refine-schema`](skills/refine-schema/SKILL.md) | review a schema, or add, rename, move or remove a field |
| [`migrate-schema`](skills/migrate-schema/SKILL.md) | change a schema that already feeds a database, and publish the change |
| [`enrich`](skills/enrich/SKILL.md) | enrich one entity or a list, or extract a file into a schema |
| [`recover-run`](skills/recover-run/SKILL.md) | understand a run that failed or came back incomplete, and recover the failed part |
| [`connect-database`](skills/connect-database/SKILL.md) | receive the data as tables in your own PostgreSQL or SQL Server database |
| [`diagnose-sync`](skills/diagnose-sync/SKILL.md) | find why data is not arriving in your database |
| [`query-data`](skills/query-data/SKILL.md) | ask questions about the synced data, or correct it |
| [`choose-model`](skills/choose-model/SKILL.md) | compare models on your own task |
| [`curate-vocabulary`](skills/curate-vocabulary/SKILL.md) | review duplicates and aliases among semantic IDs |
| [`run-on-own-model`](skills/run-on-own-model/SKILL.md) | (used by the others) answer a job's model calls on the assistant's own model |

## Try it

- *Build a competitor watch for Notion, Coda and Airtable (pricing, key features, funding, latest launches), run it on two models, and flag where they disagree.*
- *Here is a PDF of our product catalogue: build a schema from it and extract every product.*
- *Enrich these twenty companies with my schema and tell me which fields stayed empty.*
- *Send the results to my PostgreSQL database as tables.*

## What it costs

By default every job runs on the model you are talking to: Entity Enricher builds the
prompts, checks each answer against the schema, saves the results and syncs your
database; only the plan's commission on your own model's calls is billed in credits. Ask for
the platform's models instead and the job runs on the organization's best-scoring model for
the task, billed in credits at the platform price. Some steps
depend on your plan and role: a database sync and a benchmark need an owner on a plan
that includes them.

## Good to know

- A result that fits the schema is not thereby true. The assistant reports which sources a run
  really used, and which fields stayed empty or failed.
- Entity Enricher never connects to your database and never needs its password.
- What you enrich or upload is stored in your organization's account, under its retention
  settings; see the [privacy policy](https://entityenricher.ai/privacy).

## Links

[Website](https://entityenricher.ai) ·
[Documentation](https://entityenricher.ai/docs/integrations/mcp) ·
[Support on Discord](https://discord.gg/J6VMdmhvX) ·
[Terms](https://entityenricher.ai/terms) ·
[Developer reference](https://github.com/TOT-Concept/mcp-server-entity-enricher)
