---
name: recover-run
description: Find what failed in an Entity Enricher enrichment and recover only that part. Use when an Entity Enricher run failed or timed out, when its result is partial, misses values or lists failed models, when one of its batches skipped or lost entities, when its job cannot be found, or when the database rejected or only partly accepted its result.
compatibility: Requires the Entity Enricher MCP server connected.
---

# Recover a failed or partial run

A run is made of parts: one per model, and within a model one per expertise domain of the schema. When one part fails the others usually succeeded and were saved. Recover the part that failed; a run started again from the top pays twice for what worked and may overwrite it.

The tools and their parameters are in the guides listed at the end. This skill adds the order of the checks and what to ask the user at each step.

## 1. Find what exists

Read `get_job_status`. A job that cannot be found says nothing about its outcome: jobs are kept for a while only. The records are what lasts: `list_records(job_id=...)`, every page, then `get_record` on each.

## 2. Name the case, then recover only that part

Go down the table and stop at the first line that matches.

| What you find | Case | Recover with | Ask the user |
|---|---|---|---|
| A run refused for credits or for a limit of the plan | Not a failure of the run | Nothing: do not retry | Relay the balance, or the limit and what was requested; when a prompt limit carries `complete_profile_url`, give the user that link: completing the organization's contact details there resets the quotas, once |
| A run on your own model that failed with `llm_request_timeout` | A request went unanswered | Start the job again and answer its requests without interruption (`run-on-own-model`) | Nothing: nothing was billed |
| A batch entity skipped as `classification_mismatch` | The entity is not of the schema's type | `enrich_entity` on each entity the user confirms | Which skipped entities are what the schema describes |
| A record with `failed_expertises`, or marked `partial` | Some domains of one model failed | `retry_expertises` on that record | Web search, as for the first run |
| A run with several models where one left no record | A model failed entirely | That model alone with `enrich_entity(database_sync=false)`, then `merge_records` | Another model, when the failure repeats on the same one |
| A good output whose `database.status` is `rejected` or `partial` | The database did not take it | Correct the cause named in `database_warning`, often the schema, then `sync_records_to_database` | The correction, before it is made |

`cancel_job` stops what has not started. It undoes neither the records saved nor what was written to the database.

## 3. Report

Say what failed and why, what was recovered and how, which models produced the final result, and what was written to the database. When the user keeps the answer of one surviving model, say that it is not a merge and that the failed run wrote nothing to the database.

## Guides

The guides are MCP resources. A client that cannot read resources finds the same texts in the examples/recipes folder of this plugin's public repository.

- `enrichment-and-fusion`, § Recover a failed model: `retry_expertises`, the lone model and the merge.
- `batch-enrichment`: partial failures of a list.
- `database-sync`, § Read the real outcome: why the database refuses or trims a result, and `sync_records_to_database`.
