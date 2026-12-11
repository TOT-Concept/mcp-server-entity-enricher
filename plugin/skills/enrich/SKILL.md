---
name: enrich
description: Enrich one entity or a list of entities against an Entity Enricher schema, from model knowledge, a web search or the user's documents, and report what was really obtained. Use when the user asks Entity Enricher to enrich, complete or fill in records, to extract a file into one of its schemas, or to process a list or a spreadsheet of records with one of its schemas.
compatibility: Requires the Entity Enricher MCP server (https://entityenricher.ai/api/mcp/) connected, and a saved schema.
---

# Enrich entities

An enrichment asks a model to fill a schema for one entity, validates the answer and saves it as a record. When the schema is linked to a database, the result is then admitted to it and delivered to the user's own database. These are three separate outcomes: a run can produce a valid answer and still write nothing to the database. Report each one for what it is.

## 1. Choose the schema and read its contract

Find the schema with `list_schemas`. When none fits, the `create-schema` skill makes one.

Read it with `get_schema`. For a schema linked to a database, read the version enrichment uses: `get_schema(schema_id=..., version="published")`. Its `input_contract` says what the input must hold:

- `identifying_keys` are the properties that name the entity. They guide the input; other field names are accepted.
- Every `preserve` path is a value that belongs to the user and that the model does not research. It must be supplied. Never invent one: ask the user for it. When the user expects that value to be researched, the schema is wrong, and `preserve` is to be removed from the property.
- Each item of a list the input supplies carries its `array_item_keys`.

An input that carries no value is refused; `input_contract_unsatisfied` names the paths at fault.

## 2. Obtain the user's decisions before starting

Ask in one message, and only what the user has not already said.

- **Web search.** `enable_web_search` has to be decided: left out, the tool starts nothing and answers `web_search_undecided`. One answer holds for the whole run.
- **Languages.** `languages` lists the output languages. The first one is used for ordinary text; a property marked multilingual gets one value per language. Left out, the output is in English.
- **Documents.** Uploading a file sends it to Entity Enricher, a hosted service: name the files, say so, and upload them only on the user's yes. Then upload each file with `upload_attachment` and pass the ids as `attachment_ids`. In a batch the documents apply to every entity: when each entity has its own document, enrich them one call at a time.
- **Which model.** By default the run is yours: no credits, and every model call passes through this conversation. `use_platform_models=true` runs it on the organization's best-scoring model, billed. Several models whose answers are merged field by field run on the platform too: name them only when the user did. For a long list, state this trade-off and let the user choose.

## 3. Run

One entity goes to `enrich_entity`, a list to `start_batch_enrichment`, which returns a `job_id` and the `total`. On your own model, answer the job's requests as the `run-on-own-model` skill describes.

A check may find that the entity is not of the schema's type. For one entity the run stops and waits: relay the reasoning to the user, and continue only on their word. On your own model this is a pause, answered with `answer_job_question`; on the platform the call returns `classification_warning`, and a new call with `force_after_classification_warning=true` goes past it. In a batch, an entity that clearly does not match is skipped as `classification_mismatch` and the batch goes on.

Follow a batch with `get_job_status`, on its entity counters. Read its records with `list_records(job_id=...)`, every page. One entity may have several records, so a count of records is not a count of enriched entities.

## 4. Read the three outcomes

1. **What was generated.** With several models, look at `failed_models` first: the merge and the database write wait for all of them, and the `record_id` returned may be one surviving model, not a merge. `get_record` gives the full output, the `failed_expertises`, whether the record is `partial`, and what the model declared it did not know.
2. **What the database admitted** (a schema linked to a database). `database.status` is `saved`, `partial` or `rejected`, and `database_warning` says why: missing values, list items left out, references detached, keys in collision, a shared entity overwritten. A batch counts them as `db_saved`, `db_partial` and `db_rejected`.
3. **What reached the user's database.** `get_record` reports, under `database_sync`, the delivery state for each database. An admitted result is not yet a delivered one.

## 5. Report what was really obtained

- the values filled, and those missing or declared unknown;
- the sources the run really used: the model's knowledge alone, a search (name the sources), the documents;
- with several models, where they disagreed and how the `fusion` block says it was settled;
- the database outcome, at the level you checked;
- for a batch, the entities enriched, skipped and failed.

An answer that fits the schema, or on which two models agree, is not thereby true or current. Present the values as what the run returned.

When part of a run failed, do not start it all again. `enricher://docs/enrichment-and-fusion` gives the way back: `retry_expertises` on the record that holds failed domains, or the missing model alone with `enrich_entity` and `database_sync=false`, followed by `merge_records`. A run refused for lack of credits is not retried: tell the user.

## Guides

The guides are MCP resources. A client that cannot read resources finds the same texts at https://github.com/TOT-Concept/mcp-server-entity-enricher/tree/main/examples/recipes.

- `enricher://docs/enrichment-and-fusion`: preparing a run, reading its result, recovering a failed model.
- `enricher://docs/batch-enrichment`: a list of entities, its counters and partial failures.
- `enricher://docs/documents`: uploads, formats and page limits.
- `enricher://docs/database-sync`: admission and delivery to the user's database.
