# Evaluation in GitHub Copilot CLI

This page records a run of the plugin in GitHub Copilot CLI, from a scanned document to rows in the user's own PostgreSQL database. Every model call of the run is answered by Copilot's own model: the platform calls no model and spends no credits.

## What was run

| | |
|---|---|
| Client | GitHub Copilot CLI 1.0.124 |
| Model | `claude-sonnet-5.5`, reasoning effort `medium` |
| Plugin | this repository's `plugin/` at v1.0.7, loaded with `--plugin-dir` (12 skills) |
| Server | the Entity Enricher MCP server, a local build of the code served at `https://entityenricher.ai/api/mcp/`, reached with an API key |
| Execution mode | delegated, the default: every model call the server needs is sent back to Copilot, which answers it with `answer_llm_request` |
| Target database | PostgreSQL 18, created and kept in sync by [`ee-database`](https://github.com/TOT-Concept/ee-database), an open-source (MIT) client that runs in the user's own infrastructure: the database's credentials never leave it, and Entity Enricher never connects to the database |
| Permissions | the plugin's MCP tools; reading and writing files in the working folder; the shell commands `ee-database`, `curl`, `sleep` and `cat`; the server's URL |
| Date | 2026-12-10 |

## The task

The agent receives one file: a civil-status marriage certificate, handwritten and scanned, as a JPEG image. The document holds personal data, so it is not published, and nothing extracted from it appears on this page.

The agent is asked to:

1. **Create a schema from the document** (`create_schema_from_documents`). The job asks Copilot to read the document and name its business entities and their links, then pauses so that the user chooses what enters the schema. The agent leaves out one entity. The job then asks for the facts of each entity, their identity, their ownership and their vocabularies.
2. **Connect a database** (`create_database_sync`). A classification job asks Copilot for the column types and the indexes; the agent reviews them and publishes the schema.
3. **Pair the `ee-database` CLI** with that database and run it as a background command of the session, so that it builds the tables.
4. **Enrich the document** against the schema, in English and French (`enrich_entity`), and check what the database admitted.
5. **Read the database back through the plugin** (`run_database_query`, which runs SQL through the connected `ee-database` client) and compare it with the document.

The agent invoked two of the plugin's skills on its own: `run-on-own-model`, to answer the delegated model calls, and `create-schema`.

## How the result is checked

Eight checks run after the agent finishes. They read the platform's own state and the database directly, not the agent's report.

| Check | Result | What it verifies |
|---|---|---|
| Deliverables | pass | the agent's record of ids and findings is complete |
| Entity selection | pass | 5 entities proposed, each with the document it was read in; the one left out is absent from the schema |
| Schema and database | pass | the schema is saved and the database registered |
| Multilingual flags | pass | free-text properties carry the multilingual flag, codes and dates do not |
| Database structure | pass | 4 tables, all with revisions, one table owned by the root |
| Data synced | pass | the enriched record is in the database with its 7 owned rows, in both languages |
| Records and acknowledgement | pass | every record resolves and the change feed is drained |
| Delegation | pass | 1 record produced by the client's model at zero platform cost; 3 jobs, each with requests and answers, none on a platform model |

## What the run produced, in the Entity Enricher app

The schema the agent created from the scan, as the workflow editor draws it. A key marks an identifying property, a globe a property kept in both languages.

![Schema diagram: ActeDeMariage owns its Participation rows, which refer to a shared Personne and Lieu](screenshots/schema-diagram.png)

The tables the database sync created in the PostgreSQL database from that schema.

![Database diagram: the four tables acte_de_mariage, participation, personne and lieu](screenshots/database-diagram.png)

The rows the enrichment wrote there, counted from the Query tab, which reads the database through the connected ee-database client. Counts only: the values come from a personal document and are not published.

![Query tab: one marriage certificate, seven participations, seven persons, four places](screenshots/database-query.png)

## Figures

| | |
|---|---|
| Model calls delegated to Copilot | 17, across 3 jobs (schema generation, database classification, enrichment) |
| Answers rejected by the server | 0 |
| Entity Enricher credits spent | 0 |
| Database queries through the plugin | 6 |
| Duration of the agent's run | 5 min 33 s |
| Copilot usage | 175 AI credits (USD 1.75) |

## What the agent reported

The agent records every surprise as a finding. Its main findings were:

- **Copilot has no tool to read an MCP resource.** The server's guides (`enricher://docs/...`) were out of its reach; the agent worked from the tool descriptions and the skills. For the same reason, a Copilot user can answer a request about a document only from a local copy of the file: the request also names the file as a resource (`enricher://attachments/<id>`), which Copilot cannot open.
- **Keys the agent had to complete.** The generated schema identified places by their name alone; the agent added the country before publishing, as the plugin's guidance invites. It also noted that the record's own key would not tell apart two acts of the same number from two registry offices, once the office had been left out of the schema.
- **An illegible part of the scan.** The agent left out the witnesses whose names it could not read, rather than guess them; the database holds the other participants.

## Limits

- This is one run, of one task, with one model.
- The task gives its steps one by one. The run shows that the whole flow works in Copilot with the plugin; it does not measure what the skills add over the MCP server alone. A comparison with and without the skills, on a task stated in one sentence, remains to be run.
- The test harness and the document are kept in Entity Enricher's private repository; this page reports their result.
