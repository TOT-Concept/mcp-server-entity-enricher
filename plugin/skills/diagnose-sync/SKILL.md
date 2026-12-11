---
name: diagnose-sync
description: Find why data enriched by Entity Enricher is not arriving in the user's database, or arrives incomplete. Use when the user says rows of an Entity Enricher sync are missing, its database is empty or out of date, the sync is stuck or in quarantine, the ee-database client does not connect, or an Entity Enricher result shows a database status of waiting, partial or rejected.
compatibility: Requires the Entity Enricher MCP server (https://entityenricher.ai/api/mcp/) connected, and a schema linked to a database.
---

# Find why data does not reach the database

A value travels through five stages before it is a row in the user's database: the schema is published, the result is admitted, the change is queued, a client applies it, the row is there. Check them in this order and stop at the first that fails: what comes after it cannot have worked.

Entity Enricher never connects to the user's database. Never ask for its address or its password: every check below goes through Entity Enricher or through the client the user runs.

## 1. Check the stages in order

| Stage | Check | It stops here when | Next step |
|---|---|---|---|
| 1. Published | `get_schema(schema_id=..., version="published")` | `not_found`: the schema was linked and never published | Publish it (`migrate-schema`) |
| 2. Admitted | `get_record`, under `database_sync` | `rejected` or `partial`, or no database outcome at all | `recover-run`. `waiting` is not a failure: the sync keeps no copy and waits for a client to read through |
| 3. Queued | `list_database_syncs(schema_id=...)` | Changes in quarantine, or `snapshot_required` | Quarantine is released in the web app; the client applies the snapshot again |
| 4. Applied | The sync hosts in the same listing, then `describe_database(database_id=...)` | Pending changes that do not move; `not_connected`, `queries_unsupported` or `queries_off` | `get_database_setup_instructions` gives the commands to run on the machine that reaches the database |
| 5. In the database | `query_entities`, or `run_database_query` for read-only SQL | The row is absent | Two absences are by design: a list item a later enrichment left out, an enrichment that changed nothing |

Zero pending changes is not proof of health on its own: look at the quarantine too. Pairing a new client replaces the credential of the previous one: say so before the user pairs a second machine.

## 2. Report

Name the stage where the data stops, what you saw there, and the remedy. Say what the user has to do themselves: run or update the client, release a quarantine in the web app.

## Guide

`enricher://docs/database-sync` describes every stage: § Read the real outcome for stages 2 and 3, § Publish and connect for stage 4, § Reading the database itself for stage 5. A client that cannot read MCP resources finds it at https://github.com/TOT-Concept/mcp-server-entity-enricher/tree/main/examples/recipes.
