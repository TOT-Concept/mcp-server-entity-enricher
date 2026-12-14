<!-- Generated from the packaged MCP guide; do not edit this copy. -->

# Enrichment, fusion and recovery

Enrich an entity, interpret its actual outcome and recover partial model failures without repeating successful work.

## Prepare a run

Choose a saved schema with `list_schemas`, then read `get_schema`. For a database-linked schema read its published version; for an unlinked draft use the working copy. Follow `input_contract`: caller-owned preserve values and keys of supplied array items are required. Identifying field names are guidance, not the only accepted input names. Never fabricate a preserve value; if it should be researched, correct the schema with authorization instead.

Omit `models` or use `["auto"]`: by default that is your own model. On the platform (`use_platform_models=true`), auto is the organization's pinned default for the task or, without one, its best model by blended benchmark score (quality/speed/cost weights), restricted to models that satisfy the run — attachments, web search, thinking (`reasoning_effort`). The result names the pick and the score behind it (`model_selection`). Auto chooses **one** model, so it does not fuse. Name `provider::model` keys only when the user named them (two or more fuse); a model you choose yourself bypasses the benchmarks. Omit strategy or use `auto` to choose single-pass, expert-domain or multi-expertise execution from the schema. Use `list_models` for explicit keys or account limits; its full catalogue can be large and need not be fetched for every default run.

Pass `languages` for the output: the first language is used for ordinary text, and fields marked multilingual receive all requested languages. Sample language, schema-description language and enrichment languages are separate choices. Attachments supply additional source material. `enable_web_search` decides whether the answers are grounded with a search: your own search tool on your own model, the provider's builtin search on the platform where the model supports it. Omitted on your own model, the tool starts nothing and returns `web_search_undecided`: ask the user. Report a search only when the run made one; a model's advertised search capability is not research.

Generation, classification, expertise retries, semantic resolution and optional LLM arbitration can incur costs. Multiple models/domains and benchmark repetitions can multiply work; an API call is not necessarily one provider call. Model availability means a usable key exists, not current provider quota. Plan and credit failures carry details to explain or reduce the request; do not repeatedly retry exhausted account credits.

## Interpret success

On your own model (the default), `enrich_entity` returns as soon as its first model call waits for you: answer the `llm_requests` as [Delegated LLM calls](llm-delegation.md) describes. On the platform it is synchronous up to `timeout_seconds`. A timeout cancels the job but an in-flight leg may still persist a partial record; inspect its `job_id`. For long runs use `start_batch_enrichment`, including a one-entity batch when its parameter differences are acceptable.

An optional classifier can return `success=false`, `error_code="classification_warning"` and a `classification` object. Relay its reasoning and confidence. Re-call with `force_after_classification_warning=true` only after approval to bypass it. The retry is a new call without classification, not a continuation token. On your own model the warning pauses the job instead: relay it and answer with `answer_job_question`.

With two or more models, automatic fusion and entity-layer admission wait for all models to succeed. Inspect `failed_models`: `record_id` can identify a surviving model, not a fusion. The `fusion` block reports the actual method and applied arbiter; passing `arbitration_model` does not prove that it succeeded. Rule-based fallback can still produce a result.

Schema compliance and agreement between models are not proof of factual truth or freshness. Report validation failures, declared unknowns, sources actually used and unresolved disagreements. Consult `get_record` for full output, `failed_expertises`, `partial`, actual fusion sources and costs.

## Recover a failed model

1. Read `list_records(job_id=...)` and inspect the failed model's record with `get_record`.
2. If that record has failed expertise domains, call `retry_expertises` on **that record**, using its `entity_input_data` and `saved_schema_id`. The retry reads the documents the record was enriched from and answers in the record's languages: supply neither. Poll the job, then read the record again. Retrying updates the existing record; records are not universally immutable.
3. If the failed leg persisted no record, retry only that model (or an agreed substitute) with `enrich_entity(database_sync=false)`, then `merge_records` with the surviving and recovered record IDs. A merge takes one record per model: two records produced by the same model are refused with `duplicate_model`. Calling `retry_expertises` on the successful sibling returns `no_failed_expertises`.
4. Retry a transient failure on the same model; consider a substitute for a reproducible schema/capability failure. Report the actual source models if a substitution changes them. An explicit-model compatibility failure in an asynchronous start may justify one retry with `auto`; do not cycle blindly through models.

A manual merge can enter the entity layer even when the original multi-model job failed its all-models gate. Disabling sync on the recovery leg avoids an intermediate write before the merge. If keeping only a surviving unfused result instead, state that the failed multi-model run did not write it to the linked database.

## Jobs and database outcomes

Poll asynchronous jobs with `get_job_status`. Running is not failure; paused jobs need `answer_job_question`. Terminal summaries include persisted record IDs and batch database outcome counts. Request `include_result=true` only for detailed outcomes, then fetch selected records. Pagination and `records_truncated` matter on large runs. Unknown jobs may have expired, been lost on restart or never existed: search persisted records without assuming completion. Cancellation does not undo records or database writes.

Distinguish generated output, entity-layer admission and replica delivery. Check `database.status` (`saved`, `partial`, `rejected`) and relay `database_warning`; partial children, detached references, key collisions or overwritten shared entities can coexist with successful generation. Correlate stored rows by `database.entity_keys`, not input spelling. `get_record.database_sync` and `list_database_syncs` provide delivery diagnostics; `list_entity_states` is server-side state only. See [Database sync](database-sync.md).

`sync_records_to_database` revalidates an output against the current published contract. A record ID alone reuses that output; supplying changed output creates a new derived record. Output without a record ID requires `saved_schema_id`. Use this for corrected/rejected results or a run that opted out of sync. It still passes admission and semantic resolution; it cannot force invalid values into a replica.
