# Entity Enricher MCP Server

[Entity Enricher](https://entityenricher.ai) is an AI harness for building enrichment
workflows and relational databases. Start with documents, spreadsheets, or records from an
existing database, and enrich them with information from the web and model knowledge.
Describe what you want with a schema, where each field is a question for the model and the
shape its answer must take; run it on one record or a batch, compare and combine several
models, and deliver the results as normalized tables in a PostgreSQL or SQL Server database
you control. The [plugin's README](plugin/README.md) presents it in full.

This repository documents its MCP server and holds the plugin that installs it in Claude,
Cursor and GitHub Copilot.

A hosted [Model Context Protocol](https://modelcontextprotocol.io) server for
[Entity Enricher](https://entityenricher.ai), available at
`https://entityenricher.ai/api/mcp/` (Streamable HTTP).

From an MCP-compatible client you can:

- Run any job on your client's own model, the default: no platform model call, only the plan's own-model commission is billed (`use_platform_models=true` opts out).
- Design reusable schemas from sample data or documents and edit properties directly.
- Enrich single entities or lists, with multilingual fields and multiple models.
- Fuse results and recover failed expertise domains without repeating successful work.
- Resolve recurring objects to semantic identities and curate their aliases or uncertain matches.
- Derive relational tables and migrations for your PostgreSQL or SQL Server database.
- Benchmark enrichment, sample generation and schema generation on your own tasks.

Schema validation and model agreement do not establish factual truth or freshness.
Inspect the actual sources, failures and partial outcomes. A successful generation,
entity-layer admission and application on your external replica are distinct outcomes.

The MCP server needs no local installation. Optional database delivery uses
[ee-database](https://github.com/TOT-Concept/ee-database) on your replica host; its DSN stays
there. Managed hosts can provision automatically; manual pairing is also supported.

## Run jobs on your own model

By default every start tool runs its job on your own model: the job makes no platform model
call — the model behind your MCP client answers every model call of the
job, and the platform keeps building the prompts, enforcing the output schema, validating and
normalizing each answer, saving the records and syncing the databases. `use_platform_models=true`
runs the job on the platform's billed models instead, on the organization's benchmark-best model
for the task (the result's `model_selection` says which and why); name a platform model only when
the user named one.

A call answered on your model is billed like a call on the organization's own provider keys:
only the plan's commission, on the platform's own token count of the request and the answer,
priced at a reference model. Plans with prompt quotas count these calls with the own-key calls,
apart from the platform's, at a multiple of the plan's limits (three by default).

1. Start the job with no explicit model (omitted or `auto`), deciding `enable_web_search` where
   the tool takes it (omitted returns `web_search_undecided`: ask the user first). It pauses as
   soon as its first model call is ready.
2. Read `llm_requests` on `get_job_status`: each entry is one model call in MCP
   `sampling/createMessage` shape (system prompt, messages, tools, toolChoice) with a `purpose`
   naming the step and an `expires_at` deadline. Binary attachments are referenced as
   `enricher://attachments/{id}` resources, never inlined; extracted text is already in the messages.
3. Run the request on your own model and hand the result back with `answer_llm_request`: the
   output object alone (`result`) when the request lists one required tool, the full MCP result
   (`response`) otherwise. The platform validates it exactly as it validates a provider's answer; a rejected answer comes
   back as the same conversation with the error in a failed tool result, to fix and answer again.
4. Repeat until the job completes. Records are stamped with the model key `mcp::client`; an unanswered request fails the job after fifteen minutes (`llm_request_timeout`).

Protocol details and edge cases — the opt-out onto platform models, the web-search decision,
concurrent requests, repair requests on enrichment, attachments, timeouts — are in the
[delegated LLM calls](examples/recipes/llm-delegation.md) guide.

[A complete run in GitHub Copilot CLI](eval/results.md) shows the mode end to end: from a
scanned document to a schema, a database and its rows, with every model call answered by
Copilot's own model.

## Install as a plugin

The plugin bundles the server connection and the [skills](#skills) in one install. The
first tool call opens the sign-in page (OAuth); there is no key to paste.

| Client | Install |
|---|---|
| Claude Code | `claude plugin marketplace add TOT-Concept/mcp-server-entity-enricher`, then `claude plugin install entity-enricher@entity-enricher` (or in a session: `/plugin install entity-enricher --marketplace TOT-Concept/mcp-server-entity-enricher`) |
| GitHub Copilot CLI | `copilot plugin marketplace add TOT-Concept/mcp-server-entity-enricher`, then `copilot plugin install entity-enricher@entity-enricher` |
| Cursor | Add this repository as a plugin marketplace, then install **entity-enricher** |
| VS Code | Add `TOT-Concept/mcp-server-entity-enricher` to the `chat.plugins.marketplaces` setting, then install **entity-enricher** |

To connect only the server, without the skills, follow the quickstart below.

## Quickstart

### Option 1 — OAuth (recommended)

For claude.ai, Claude Code, Cursor, and any MCP client that implements the standard OAuth
flow. **No API key to create or paste** — the client discovers the authorization server
automatically, your browser opens the Entity Enricher consent screen, and the connection acts
on your behalf with your own role. Revoke it anytime under **Settings → API Keys → Connected
Apps**.

<details open>
<summary><strong>Claude Code</strong></summary>

```bash
claude mcp add --transport http entity-enricher https://entityenricher.ai/api/mcp/
```

Then run `/mcp` in a session and pick **Authenticate** — your browser opens the consent page.
More options (project `.mcp.json`, API-key fallback): [examples/claude-code/](examples/claude-code/)
</details>

<details>
<summary><strong>claude.ai</strong></summary>

**Settings → Connectors → Add custom connector** with URL
`https://entityenricher.ai/api/mcp/`, then click **Authorize** on the consent screen.
Walkthrough: [examples/claude-ai-remote.md](examples/claude-ai-remote.md)
</details>

<details>
<summary><strong>Cursor / other OAuth-capable clients</strong></summary>

Register the URL with no headers and the client prompts you to sign in:
[examples/cursor/mcp.json](examples/cursor/mcp.json)
</details>

### Option 2 — API key (static JSON configuration)

For clients configured via a JSON file rather than an interactive sign-in (Claude Desktop,
Continue, Zed) — and for headless/CI use.

1. In the [Entity Enricher web UI](https://entityenricher.ai): **Settings → API Keys → New
   organization access key**. Pick a role — operator (read-mostly), editor (create/edit
   schemas), or owner (full control, required for benchmarks). Copy the `ent_…` value; it's
   only shown once.
2. For **Claude Desktop**, edit `~/Library/Application Support/Claude/claude_desktop_config.json`
   (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

   ```json
   {
     "mcpServers": {
       "entity-enricher": {
         "url": "https://entityenricher.ai/api/mcp/",
         "headers": { "X-API-Key": "ent_your_key_here" }
       }
     }
   }
   ```

   Restart Claude Desktop. Full file: [examples/claude-desktop/](examples/claude-desktop/)

### Try it

> Build a competitor watch for Notion, Coda and Airtable (pricing, key features, funding,
> latest launches), run it on two models, and flag where they disagree.

The client discovers the tools, has a schema generated and shows you a sample to review,
then enriches the three companies and returns each result with a link.
Automatic model selection is available; consequential choices are reviewed when needed.

## Guides and tool descriptions

Server instructions explain the workflows. Tool descriptions explain individual calls,
including preconditions, costs and consequential effects. Detailed modeling, recovery and
migration guidance is loaded only when needed.

Use MCP `resources/list` to discover the guide index (`enricher://docs`) and each guide,
then `resources/read` on the desired URI. Guides do not run a model. Clients decide how
resources enter model context; reading them is not guaranteed to be token-free.

The following public recipes are generated from the **same packaged Markdown** the server
serves. Edit the source guides in the main repository, not these generated copies.

| Guide | MCP resource |
|---|---|
| [Delegated LLM calls](examples/recipes/llm-delegation.md) | `enricher://docs/llm-delegation` |
| [Schema from samples](examples/recipes/schema-from-sample.md) | `enricher://docs/schema-from-sample` |
| [Schema format and editing](examples/recipes/schema-reference.md) | `enricher://docs/schema-reference` |
| [Documents](examples/recipes/documents.md) | `enricher://docs/documents` |
| [Enrichment, fusion and recovery](examples/recipes/enrichment-and-fusion.md) | `enricher://docs/enrichment-and-fusion` |
| [Batch enrichment](examples/recipes/batch-enrichment.md) | `enricher://docs/batch-enrichment` |
| [Benchmarks](examples/recipes/model-benchmark.md) | `enricher://docs/model-benchmark` |
| [Database sync](examples/recipes/database-sync.md) | `enricher://docs/database-sync` |
| [Semantic identities](examples/recipes/semantic-ids.md) | `enricher://docs/semantic-ids` |
| [Product support](examples/recipes/support.md) | `enricher://docs/support` |

If a client cannot read MCP resources, use these public links. The guides complement
individual tool contracts; ordinary calls do not require reading them all.

## Skills

A guide explains one area of the product. A skill starts from what the user asks: it gives
the agent the procedure for that request — which tool to start with, which decisions belong
to the user, what to report at the end — and points to the guides for the detail.

The skills in [`plugin/skills/`](plugin/skills/) follow the [Agent Skills](https://agentskills.io/specification)
format: one folder per skill, holding a `SKILL.md`. The [plugin](#install-as-a-plugin)
installs them with the server. Without it, copy the folders into your client's skills
directory (Claude Code: `.claude/skills/` in a project, or `~/.claude/skills/`). They call
the tools of this MCP server, which must be connected.

The list, one line per skill with the request it answers, is in the
[plugin's README](plugin/README.md#what-the-plugin-installs).

## Tools

<!-- TOOL_TABLE_START — generated by backend/scripts/generate_mcp_tool_table.py; do not edit by hand -->
**75 tools**, spanning the full schema-authoring and enrichment surface:

| Category | Tool | Description |
|---|---|---|
| Discovery | `list_models` | List available model keys, nominal capabilities, languages, strategies, auto-selected defaults and organization profile_limits. |
| Schemas | `generate_sample` | Generate editable sample JSON from a free-text request for schema authoring. |
| Schemas | `list_schemas` | List saved schemas in your organization, pinned first. |
| Schemas | `get_schema` | Read a saved schema with its properties, annotations and input_contract. |
| Schemas | `create_schema_from_sample` | Generate and auto-save a schema from records, returning schema_id, schema content and record links. |
| Schemas | `create_schema_from_documents` | Generate and auto-save a schema directly from uploaded documents (PDF, image, office, text), with no sample step, returning schema_id, schema content and record links. |
| Schemas | `create_schema_from_description` | Generate and auto-save a schema straight from a description of a subject, with no document and no sample step, returning schema_id, schema content and record links. |
| Schemas | `extend_schema` | Extend a saved schema with new entities and facts, keeping everything it holds. |
| Schemas | `save_schema` | Save a directly authored schema and return its ID and link. |
| Schemas | `update_schema` | Edit a saved schema's metadata or replace its full schema_content without an LLM call. |
| Schemas | `patch_schema` | Change part of a saved schema by sending only that part: a JSON Merge Patch (RFC 7396) merged into the working copy's schema_content. |
| Schemas | `get_schema_part` | Read only the schema fragment needed for an edit. |
| Schemas | `get_enum_candidates` | List observed values outside each open enum's current vocabulary, with counts from recent enrichment records. |
| Schemas | `update_schema_property` | Edit or remove one property by path without replacing the full schema. |
| Schemas | `add_schema_property` | Add a property under the root (parent_path=''), an object path or '$defs.X'. |
| Schemas | `move_schema_property` | Move one property into the root, an object path or '$defs.X', preserving its flags and expertise. |
| Schemas | `resolve_unify_proposal` | Resolve one pending entity-type unification proposal from get_schema. |
| Schemas | `nest_schema_region` | Materialize an entity region from get_schema's x-entityMap. |
| Schemas | `publish_schema` | Publish a database-linked schema's working copy as the contract used by enrichment and replicas. |
| Schemas | `link_schemas` | Link two saved schemas that have a root or shared entity in common, by name. |
| Schemas | `unlink_schema` | Take a schema out of the schemas it is linked to, and off the database they feed. |
| Schemas | `delete_schema` | Soft-delete a saved schema by UUID. |
| Schemas | `analyze_sample` | Analyze sample property ambiguity and relationship identity scoping before schema generation. |
| Schemas | `analyze_schema` | Analyze a saved schema's property ambiguity and relationship identity scoping, writing annotations to the schema. |
| Enrichment & fusion | `start_batch_enrichment` | Start billed asynchronous enrichment of an entity list against exactly one of schema_id or target_schema. |
| Enrichment & fusion | `enrich_entity` | Enrich one entity against exactly one of schema_id or target_schema, returning structured output, record_id, costs and any database outcome. |
| Enrichment & fusion | `retry_expertises` | Retry only an existing record's failed expertise domains, then update its output and attempt the run's fusion/synchronization. |
| Enrichment & fusion | `merge_records` | Fuse two or more records of the same entity, one per model, into a new arbitration record; two records produced by the same model are refused (duplicate_model). |
| Job control | `get_job_status` | Read a job's status, progress and compact terminal summary with persisted record IDs. |
| Job control | `cancel_job` | Request cancellation of a pending, running or paused LLM job. |
| Job control | `answer_job_question` | Resume a paused job with answers to the questions returned under pause. |
| Job control | `answer_llm_request` | Submit the result of one pending model call of a delegated job: a job the user started on the client's own model (every start tool's default unless use_platform_models=true or an… |
| Records & stats | `list_records` | List compact, paginated records in your organization, most recent first. |
| Records & stats | `get_record` | Read one persisted record's structured_output, entity_input_data, validation errors, expertise verdicts and metrics. |
| Records & stats | `get_stats` | Read organization-wide record totals, success rate, tokens and cost summary, with by_model: per model composite key, its records, successes, cost and mean LLM time. |
| Benchmarks | `list_benchmark_scenarios` | List compact benchmark scenario summaries and total. |
| Benchmarks | `get_benchmark_scenario` | Read one benchmark scenario with per-model quality, cost and speed results. |
| Benchmarks | `get_benchmark_result` | Read one model's benchmark result in full: its output (structured_output), the scoring breakdown (quality_detail: per-field scores, judge verdicts and the findings that update the… |
| Benchmarks | `get_benchmark_scenario_results` | Filter, rank and limit a scenario's per-model benchmark results. |
| Benchmarks | `create_benchmark_scenario` | Create a reusable benchmark with a mandatory scoring judge. |
| Benchmarks | `update_benchmark_scenario` | Edit a benchmark's test definition or scoring configuration. |
| Benchmarks | `set_benchmark_reference` | Save the gold reference for an enrichment or schema-generation benchmark. |
| Benchmarks | `delete_benchmark_scenario` | Delete a benchmark scenario and its stored results. |
| Benchmarks | `run_benchmark` | Start billed asynchronous execution and scoring of a benchmark. |
| Attachments | `upload_attachment` | Upload base64 file bytes as reusable source material; returns id and requires_capability. |
| Attachments | `delete_attachment` | Permanently delete an attachment in your organization, including its stored file. |
| Database Sync | `list_database_syncs` | List a saved schema's database registrations, linked schemas, options and sync hosts. |
| Database Sync | `list_entity_states` | Browse a schema's current merged entity rows, not per-run records. |
| Database Sync | `create_database_sync` | Register a saved schema for relational synchronization to PostgreSQL or SQL Server. |
| Database Sync | `assign_sync_host` | Assign or clear the host provisioning a database sync. |
| Database Sync | `classify_database_model` | Start a billed analysis proposing database keys, SQL types, indexes and relationship ownership on a linked schema. |
| Database Sync | `delete_database_sync` | Delete a database registration and its queued deltas, stopping its feed. |
| Database Sync | `get_database_setup_instructions` | Return non-secret install, browser-confirmed pairing and run instructions for an ee-database sync client. |
| Database Sync | `fetch_database_deltas` | Read the next ordered window of SQL deltas for a database sync. |
| Database Sync | `ack_database_deltas` | Acknowledge every delta through up_to_id after successful application, releasing its lease. |
| Database Sync | `sync_records_to_database` | Validate and inject stored or supplied enrichment output into the entity layer and linked syncs. |
| Semantic IDs | `list_semantic_concepts` | Browse organization concepts with aliases, usage counts and type/model facets. |
| Semantic IDs | `get_semantic_concept` | Read one concept's aliases, identity source keys, linked records and nearest neighbors within its own type/model slice. |
| Semantic IDs | `probe_semantic_concept` | Preview identity resolution without adding a concept or increasing its usage. |
| Semantic IDs | `add_semantic_concept` | Add an identity concept at zero usage, or add text as an alias using alias_of. |
| Semantic IDs | `update_concept_alias` | Remove or promote a concept alias using alias IDs from get_semantic_concept. |
| Semantic IDs | `import_semantic_concepts` | Resolve 1..1000 texts against one concept type. |
| Semantic IDs | `merge_semantic_concepts` | Merge a loser concept into a winner. |
| Semantic IDs | `delete_semantic_concepts` | Delete concepts selected by ids, concept_types or unused_only. |
| Semantic IDs | `migrate_semantic_embeddings` | Inspect or migrate the organization's concept embedding space. |
| Product support | `ask_support` | Ask Entity Enricher's product-support assistant a question about the application itself: how a feature, a tool or a setting works, what an error_code, a limit, a status or a… |
| Product support | `confirm_support_action` | Give the user's decision on a change the product-support assistant proposed. |
| Product support | `get_support_conversation` | Read one of your support threads with every turn: your questions (role user), the assistant's answers (assistant) and the support team's follow-ups (admin, with author_name). |
| Product support | `list_support_conversations` | Your support threads, newest activity first, with message_count and unread_for_user (a support team follow-up you have not read). |
| Other | `describe_database` | List the objects of the database a database sync writes to — tables, views, indexes, constraints, sequences, functions, procedures, triggers, types, extensions — with the columns… |
| Other | `run_database_query` | Run SQL on the database a database sync writes to, through its ee-database client, READ-ONLY: every statement runs in a transaction the client always rolls back (PostgreSQL… |
| Other | `query_entities` | Read the entities a database sync holds, in the schema's terms rather than the tables': `SELECT <Type> [(path, …)] [WHERE …] [ORDER BY path [DESC]] [LIMIT n] [OFFSET n]`, where a… |
| Other | `ask_database` | Translate a plain-language question about a database sync's entities into SQL with schema paths (the language of query_entities). |
| Other | `preview_entity_write` | Preview an UPDATE, INSERT or DELETE in SQL with schema paths on a database sync's entities — nothing is written. |
| Other | `confirm_entity_write` | Apply a write previewed with preview_entity_write. |
<!-- TOOL_TABLE_END -->

Tool signatures are the callable contract. The wrappers share backend services, but do not
expose every REST/UI option. Schema mutations require editor; benchmark mutations/runs
require owner plus a benchmark-enabled plan. Database registration/credentials require
owner plus a sync-enabled plan. See each tool for its requirements.

## Data resources

| Resource template | Meaning |
|---|---|
| `enricher://schemas/{schema_id}` | Schema working copy as Markdown. For a linked published contract use `get_schema(version="published")`. |
| `enricher://records/{record_id}` | Output and metrics as Markdown; `get_record` adds expertise and database-delivery diagnostics. |
| `enricher://attachments/{attachment_id}` | The bytes of an uploaded attachment, served with their real media type — how a job that delegates its LLM calls hands you a PDF, image or audio file. |

## Jobs and errors

Long-running work uses this server's start → poll → fetch interface. Start tools return a
`job_id`; `generate_sample` can already be paused or completed when it returns. Poll
`get_job_status`, answer paused questions through `answer_job_question`, and retrieve records
by `list_records(job_id=...)`. A missing in-memory job is not proof of completion; check for
persisted records. Cancellation does not undo earlier records or database writes.

A job running on your model (the default) pauses on `llm_requests` as well as on questions;
see [Run jobs on your own model](#run-jobs-on-your-own-model).

Most failures return `success: false`, `error_code` and `message`; some older tools return
only `error` or `message`. A successful MCP transport response does not imply successful
work. Inspect classification warnings, failed model legs, and partial/rejected database
outcomes even when an output is present. Detailed recovery is in the enrichment guide.

## Scope and limitations

- The MCP single/batch enrichment tools do not expose web-search activation; sample generation does.
- Batch enrichment has no fixed 100-entity cap, but live quotas/credits can stop remaining work.
- The batch tool has no `database_sync=false` option; the single-entity tool does.
- Record deletion/restoration, detailed cost analytics, benchmark result import/export and some database administration remain in the web app or REST API.
- Schema documents use the supported JSON Schema dialect with Entity Enricher annotations; see the schema reference before authoring one directly.

## Links

- [Public MCP documentation](https://entityenricher.ai/docs/integrations/mcp)
- [REST API reference](https://entityenricher.ai/docs/api)
- [Client configurations](examples/)
- [Evaluation in GitHub Copilot CLI](eval/results.md)
- [MCP Registry](https://registry.modelcontextprotocol.io) — `ai.entityenricher/enricher`; manifest: [server.json](server.json)

## About this repository

| Path | Contents |
|---|---|
| [`plugin/`](plugin/) | The plugin package for Copilot, Cursor and VS Code: the Agent Plugins manifest and server connection (`plugin.json`, `mcp.json`), Cursor's manifest (`.cursor-plugin/`), the logos in `assets/`, and the [skills](#skills) |
| [`claude-plugin/`](claude-plugin/) | The plugin package for Claude: its manifest (`.claude-plugin/`), server connection (`.mcp.json`), icon and README, with a copy of the skills of `plugin/`. It is separate because the Claude directory refuses the schema and server addresses the Agent Plugins files must carry |
| [`openai-plugin/`](openai-plugin/) | The package submitted to OpenAI (ChatGPT, Codex) as a ZIP, with the logos and skills of `plugin/`: its server connection carries the OAuth block OpenAI requires, which the other clients refuse |
| [`.claude-plugin/`](.claude-plugin/), [`.github/plugin/`](.github/plugin/), [`.cursor-plugin/`](.cursor-plugin/) | The marketplaces that list the plugin: Claude Code's lists `claude-plugin/`; Copilot CLI's (read before Claude's) and Cursor's list `plugin/` |
| [`server.json`](server.json) | The server's entry in the [MCP Registry](https://registry.modelcontextprotocol.io) |
| [`examples/`](examples/) | Configurations to connect the server without the plugin, and the [guides](#guides-and-tool-descriptions) the server serves as resources |
| [`eval/`](eval/) | A recorded run of the plugin in GitHub Copilot CLI |

The server itself is embedded in the Entity Enricher backend and maintained in the private
monorepo; this directory is synced from it as a git subtree, so changes are made there.
Licensed under the [MIT License](LICENSE).
