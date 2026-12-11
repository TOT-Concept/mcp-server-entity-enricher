---
name: query-data
description: Answer questions about the entities in the database an Entity Enricher schema syncs to, and correct their values. Use when the user asks how many, which or what about the data Entity Enricher enriched, wants a list, a filter or a count of it, asks to see the tables of an Entity Enricher sync, or asks to change, add, delete or enrich again some of its entities.
compatibility: Requires the Entity Enricher MCP server (https://entityenricher.ai/api/mcp/) connected, a schema linked to a database, and an ee-database client (1.8.0 or later) running with queries enabled.
---

# Query and correct the data

The user's database is read through the client they run next to it, never by a direct connection, and always read-only. A change of value does not go to the database either: it goes through Entity Enricher, which checks it like the result of an enrichment and then sends it to the database. Every change is previewed first and applied only once the user has seen the preview.

## 1. Find the database

`list_schemas`, then `list_database_syncs(schema_id=...)` gives the `database_id` every tool below takes, and the database engine.

## 2. Read

Ask in the schema's terms when you can. `describe_database(database_id=..., view="schema_paths")` lists the entity types and the paths of their properties. A query names a type and paths joined by dots: `SELECT <Type> (path, …) WHERE … ORDER BY path LIMIT n`, run with `query_entities(database_id=..., text=...)`. It returns one row per entity.

From a question in plain words, `ask_database(database_id=..., question=...)` writes that query. It runs on your own model by default: answer its request as the `run-on-own-model` skill describes. Its result holds the query as `text`, the `assumptions` made in reading the question, and `unanswerable` when the paths cannot answer. It does not run the query: pass `text` to `query_entities`.

For what the schema's terms do not express, a count or a total across tables for instance, `describe_database(database_id=...)` lists the tables and their columns, and `run_database_query` runs SQL in the database's own dialect.

When you answer the user:

- state the assumptions, so they can correct the reading of their question;
- say when a result was cut short (`truncated`);
- give the query you ran.

## 3. Change

`preview_entity_write(database_id=..., text=...)` takes one `UPDATE`, `INSERT`, `DELETE` or `ENRICH` statement in the same terms and writes nothing. It returns, for each entity, the value before and after, whether the change would be admitted, and a confirmation code valid for ten minutes.

Show the preview. Point out what the user may not expect:

- a change to a value that an identity is composed from can land the entity on another concept, or merge it with an entity that already holds that identity. The preview says which;
- a later enrichment writes its own value over the change, unless the value is pinned. Ask whether the value must be kept; pass `pin=true` only then;
- a statement with no `WHERE` touches every entity of the type. It needs `every_entity=true`, on the user's explicit word.

`confirm_entity_write` applies the change, given the database and the confirmation code the preview returned. An answer of `conflict` means an entity changed since the preview: preview again. `ENRICH` starts a batch enrichment and returns its `job_id`.

## 4. When the client does not answer

`not_connected`, `queries_unsupported` and `queries_off` describe the client, not the data: it is not running, too old, or started without queries. A change also needs the client started with queries in write mode. The `diagnose-sync` skill takes it from there.

## 5. Report

Give the answer, how the question was read and the query that ran. For a change, say what changed on which entities, and whether the values are pinned.

## Guide

`enricher://docs/database-sync`, section "Reading the database itself", holds the query language in full. A client that cannot read MCP resources finds it at https://github.com/TOT-Concept/mcp-server-entity-enricher/tree/main/examples/recipes.
