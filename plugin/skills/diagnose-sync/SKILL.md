---
name: diagnose-sync
description: Find why enriched data is not arriving in the user's database, or arrives incomplete. Use when the user says rows are missing, the database is empty or out of date, a sync is stuck or in quarantine, the ee-database client does not connect, or a result shows a database status of waiting, partial or rejected.
compatibility: Requires the Entity Enricher MCP server (https://entityenricher.ai/api/mcp/) connected, and a schema linked to a database.
---

# Find why data does not reach the database

A value travels through five stages before it is a row in the user's database: the schema is published, the result is admitted, the change is queued, a client applies it, the row is there. Check them in this order and stop at the first that fails. What comes after it cannot have worked.

Entity Enricher never connects to the user's database. Never ask for its address or its password: every check below goes through Entity Enricher or through the client the user runs.

## 1. Is the schema published?

`get_schema(schema_id=..., version="published")`. An answer of `not_found` means the schema was linked and never published: nothing has been sent yet. The `migrate-schema` skill publishes it.

## 2. Was the result admitted?

`get_record` on a record that should be in the database, under `database_sync`:

- `rejected`: nothing was written. The reason names what was missing or in conflict.
- `partial`: the entity was written without the parts the reason lists.
- `waiting`: the database keeps no copy of the data on the platform, and no client was connected to read from. It is written when one connects. This is not a failure.
- no database outcome at all: the run did not write. A run with several models writes only when all of them succeed, and a run started with `database_sync=false` never writes. The `recover-run` skill handles both.

## 3. Is the change queued or blocked?

`list_database_syncs(schema_id=...)` counts the changes pending and those in quarantine.

- Pending and not moving: no client is applying them. Go to step 4.
- In quarantine: the database refused a change, a constraint that existing rows break for instance. Quarantine is handled in the web app; tell the user what is held and why.
- A registration marked `snapshot_required`: the first script, which creates the tables, has to be applied again before the feed resumes. The client does it.

Zero pending is not proof of health on its own: look at the quarantine too.

## 4. Is a client applying the changes?

The same listing shows the sync hosts. `describe_database(database_id=...)` asks the client a question, and its error says the client's state: `not_connected`, `queries_unsupported` for a client too old to answer, `queries_off` for one started without queries.

When no client runs, `get_database_setup_instructions(database_id=...)` returns the commands to install, pair and run it on the machine that reaches the database. Pairing a new client replaces the credential of the previous one.

## 5. Is the row in the database?

`query_entities` reads the entities and `run_database_query` runs read-only SQL, both through the client. Two absences are by design: an item of an owned list that a later enrichment left out is deleted, and an enrichment that changed nothing sends nothing.

## 6. Report

Name the stage where the data stops, what you saw there, and the remedy. Say what the user has to do themselves: run or update the client, release a quarantine in the web app.

## Guide

`enricher://docs/database-sync` describes every stage. A client that cannot read MCP resources finds it at https://github.com/TOT-Concept/mcp-server-entity-enricher/tree/main/examples/recipes.
