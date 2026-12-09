---
name: recover-run
description: Find what failed in an Entity Enricher enrichment and recover only that part. Use when a run failed or timed out, when a result is partial, misses values or lists failed models, when a batch skipped or lost entities, when a job cannot be found, or when the database rejected or only partly accepted a result.
compatibility: Requires the Entity Enricher MCP server (https://entityenricher.ai/api/mcp/) connected.
---

# Recover a failed or partial run

A run is made of parts: one per model, and within a model one per expertise domain of the schema. When one part fails the others usually succeeded and were saved. Recover the part that failed; a run started again from the top pays twice for what worked and may overwrite it.

## 1. Find what exists

Read `get_job_status`. A job that cannot be found says nothing about its outcome: jobs are kept for a while only. The records are what lasts: `list_records(job_id=...)`, every page, then `get_record` on each.

Name the case before acting:

| What you find | Case |
|---|---|
| A record with `failed_expertises`, or marked `partial` | A. Some domains of one model failed |
| A run with several models where one left no record | B. A model failed entirely |
| A good output whose `database.status` is `rejected` or `partial` | C. The database did not take it |
| A batch entity skipped as `classification_mismatch` | D. The entity is not of the schema's type |
| A run on your own model that failed with `llm_request_timeout` | E. A request went unanswered |
| A run refused for credits or for a limit of the plan | F. Not a failure of the run |

## 2. Recover the part that failed

**A.** `retry_expertises` on that record, with the record's own `entity_input_data` as `entity_data` and its `saved_schema_id` as `schema_id`. Only the failed domains run again, and the record is updated. Web search has to be decided as for the first run. The same call on a record that has no failed domain answers `no_failed_expertises`.

**B.** Run the missing model alone with `enrich_entity` and `database_sync=false`, then `merge_records(result_ids=[...])` with the surviving record and the new one. The switch keeps the single model's answer out of the database, so the merge is the only write. A failure that looks temporary is retried on the same model; one that repeats calls for another model, with the user's agreement.

**C.** Read why in `database_warning`: a required value missing, two entities with the same key, a reference that could not be kept. Correct the cause, which is the schema more often than the output. Then send the result again with `sync_records_to_database`: an item with a `record_id` alone resends the stored output, one that adds a corrected `structured_output` saves a new record derived from it. The result is checked against the published schema again; nothing forces an invalid value in.

**D.** This is the check doing its work. Show the user which entities were skipped and why. One that they confirm goes through `enrich_entity` on its own.

**E.** Start the job again and answer its requests without interruption, as the `run-on-own-model` skill describes. Nothing was billed.

**F.** Do not retry. Tell the user what the refusal says: the balance, or the limit and what was requested.

`cancel_job` stops what has not started. It undoes neither the records saved nor what was written to the database.

## 3. Report

Say what failed and why, what was recovered and how, which models produced the final result, and what was written to the database. When the user keeps the answer of one surviving model, say that it is not a merge and that the failed run wrote nothing to the database.

## Guides

The guides are MCP resources. A client that cannot read resources finds the same texts at https://github.com/TOT-Concept/mcp-server-entity-enricher/tree/main/examples/recipes.

- `enricher://docs/enrichment-and-fusion`: reading a result, recovering a failed model.
- `enricher://docs/batch-enrichment`: partial failures of a list.
- `enricher://docs/database-sync`: why the database refuses or trims a result.
