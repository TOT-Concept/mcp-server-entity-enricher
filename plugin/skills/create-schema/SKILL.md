---
name: create-schema
description: Create an Entity Enricher schema from the user's documents, from their own records (JSON, CSV, a spreadsheet, a database export) or from a plain description of an entity type, or extend a saved one. Use when the user asks Entity Enricher for a schema, a data model or the fields to extract, or has chosen Entity Enricher to turn their files or records into structured data. A request to structure a document that does not name Entity Enricher is not enough, so ask whether the user wants Entity Enricher to process it before using this skill.
compatibility: Requires the Entity Enricher MCP server connected with an account that holds the editor role or above.
---

# Create a schema

A schema names the entities a user works with, the facts kept about each and how the entities are linked. Every enrichment and every database sync reads it, so an entity that is wrong here is paid for in every later run.

You do not write the schema. Entity Enricher generates it in many small steps, each judging one question (what is an entity, what identifies it, which type holds for every observed value), and records each judgement where the user can review it. Your part is to pick the entry point, obtain the few decisions that belong to the user, run the generation and report what came out. `save_schema` is for a schema document the user already holds, never for one you composed from their data.

## 1. Pick the entry point from what the user holds

| The user holds | Calls |
|---|---|
| Documents: PDF, image, office file, text | `upload_attachment` for each file, then `create_schema_from_documents` |
| Their own records as JSON | `create_schema_from_sample` with `entity_samples`: 1 to 20 instances of one entity type |
| A table: CSV, spreadsheet, export | `create_schema_from_sample` with `samples_csv`: the first row is the header |
| Only a description of the subject | The user chooses between two ways. `create_schema_from_description`: the entities are proposed and the user chooses the ones the schema holds. Or `generate_sample`, a review of the samples with the user, then `create_schema_from_sample` with `sample_record_id` |
| A saved schema to complete: entities an earlier run left out, more about one of its entities, new documents | `extend_schema` with the schema's id, and `attachment_ids` for new documents: only what is new is generated (guide `documents`, *Extend a saved schema*) |

From a description, ask the user which way they want unless they said it: choosing the entities of the model (step 4), or correcting example data first (step 5). The first suits a subject made of several linked things; the second suits a user who thinks in terms of one record and its fields. Both can search the web.

Records that come with supporting documents take both: the records as samples, the uploaded documents as `attachment_ids`.

Uploading a file, or passing records, sends them to Entity Enricher, a hosted service. Do it only once the user has said they want Entity Enricher to process them: name the files or records, say that they will be sent to Entity Enricher, and wait for their yes. A request to make a schema from a document is not that yes unless it names Entity Enricher. Asked once, the yes covers the files named; a file added later is asked about again.

## 2. Obtain the user's decisions before starting

Ask in one message, and only what the user has not already said. Everything else has a sound default.

- **What the schema covers** (documents). The scope, the level of detail and, with several files, whether they are several records of one kind or parts of one record. It goes in `instructions`. From records there is no such parameter: the user's wishes go in the answer to the pause of step 4. From a description, it is the `description` of `create_schema_from_description`, or the `request` of `generate_sample`.
- **Which structure** (records). Left to its default, the generation reads the records for what they mean and builds the schema on that model, whatever their layout. That suits an export or a spreadsheet, whose shape is an accident of where it came from. `keep_structure=true` mirrors the records field for field instead, which is what the user needs when another system expects exactly this shape. Ask when you cannot tell.
- **Semantic IDs.** `generate_semantic_ids=true` lets the same real-world thing be recognised across records that spell it differently. It needs an embedding model set on the organization and adds a cost to every enrichment. Propose it when the data holds things several records point at and no stable machine identifier names them; enable it only with the user's agreement.
- **Multilingual fields.** Left to its default, the generation marks the text whose value changes with the language (descriptions, labels each language has its own word for), and an enrichment asked for several languages returns those fields once per language. `detect_multilingual=false` generates a schema in which every text field holds one value. Pass it when the user says their data is in one language or that they want no translated field; do not ask otherwise.
- **Web search** (description, through samples). `generate_sample` called without `enable_web_search` starts nothing and answers `web_search_undecided`: ask the user whether the samples should be grounded with a search, then call again with `true` or `false`.
- **Web search** (description, through the entities). `create_schema_from_description` with `enable_web_search=true` reads the entities and their facts from what the web publishes about the subject, and each entity at the pause lists the `pages` it was read in: show them with the entities. Propose it for a subject that public registries or data standards describe; it defaults to `false`. On `create_schema_from_documents` it only completes the closed vocabularies; the entities stay those of the documents.

## 3. Run the generation on your own model

Leave `model` and `use_platform_models` alone unless the user asks for the platform's models. The job then runs on your model: it comes back with `llm_requests`, and you answer each one with `answer_llm_request` until the status is terminal, as the `run-on-own-model` skill describes. Only the plan's own-model commission is billed.

A request that names a file you uploaded is answered from your own copy of that file. A PDF is therefore no reason to move the run to the platform. `use_platform_models=true` runs the job on the organization's best-scoring model for the task, and it is billed.

## 4. Stop on the model the generation read

A generation from documents, from records read for their meaning, or from a description through `create_schema_from_description`, pauses after the entities and their links are read, before any fact is. An entity corrected or left out at this point costs a few calls at most; in the finished schema it means moving or deleting properties by hand. So show each pause to the user and wait for their answer.

It may first pause on its questions (`pause.event` is `schema_model_questions_pause`), before any entity is shown: each question of `pause.questions`, whose default is already applied, and — after the first reading only — `pause.roots`, the root proposed (first) and the other entities one record could be about. `pause.extending`, when set, names the entity whose extension asks them. Answer each question under its id, and `root` with another entity of `pause.roots`.

Then it pauses on the model (`schema_model_pause`). Present it in the user's language as a short list, not as the raw payload:

- each entity of `pause.entities` with its definition, naming the root and the associations (an association links a record to a thing and holds what is true of that thing in this record only);
- the links of `pause.relationships`;
- an entity read in only some of the documents (`sources`, against `pause.sources`; both are empty from a description);
- an entity with `linked: false`: no link reaches it from the root, so it stays out whatever the answer, unless the user names the link in a remark;
- what each entity could add to the model (`extension`; empty when nothing), and the entities an extension added (`extended_from`), those the last answer's extensions added first (`just_added`);
- `pause.notes`: what the last answer could not do, such as an extension that found nothing.

Answer with `answer_job_question(job_id, answers={...})`: the user's exclusions, the entities they extend (`extend:<Entity>`, with what to add in their own words when they say), or a remark in their own words. The keys of `answers` are in the `documents` guide, § A schema from documents.

The job's page (`job_url`, which you gave the user at the start) shows the same pauses, the model on a diagram, and the user may answer there instead. Read `get_job_status` before answering: a pause already answered in the page is gone, and the job goes on without you.

No answers accepts the model as shown. An extension or a remark has the model read again — an extension may first pause on its own questions — and the job pauses again: show the new model. There is no limit: the user extends and asks for changes until the model suits them. `pause.remarks` lists the changes already asked.

The pause carries `expires_at`, ten minutes ahead: past it the run accepts the model as shown and carries on. A user who takes longer is normal. When they answer, read `get_job_status` first; if the run moved on or failed with `llm_request_timeout`, start it again and give their choice to the new pause. On your own model nothing was billed.

After the pause, answer the requests that follow as the `documents` guide describes: they still list the excluded entities.

On the platform's models the run does not pause and keeps every linked entity. Tell the user the review happens on the result instead.

## 5. From a description, through samples: review them first

Three varied instances (`sample_count=3`) are a good start: the same related object appearing under different parents shows which facts belong to the relationship. When the job pauses on questions, relay them to the user and answer with `answer_job_question`.

Show the samples and review them together: scope, property names, types, missing fields, lists, what identifies each thing. Group the changes into one proposal. Never change a fact or the structure silently.

Then call `create_schema_from_sample(sample_record_id=...)`, adding `entity_samples` when the user edited the JSON. Generated samples already carry a settled structure, so this generation mirrors them and does not pause.

## 6. Report what came out

The result is a first draft the user reviews in the schema editor. Tell them:

- the schema's name and its link, `schema_url`. A run on your own model returns the `schema_id` without the link: `get_schema` gives it;
- the root and the entities, in a few lines;
- what nobody reviewed: the entities under `coverage.added`, and those under `coverage.excluded` whose `reason` is `unlinked` or `cascade`;
- from a table, `csv_import`: the rows kept out of the total and the headers that were renamed;
- the `suggestions` and `warnings` of the result, before applying any of them.

A result too large to inline comes as `result_summary`, the result without its long values such as the schema, with `result_omitted_chars`: read it with `get_job_status(job_id, include_result=true)`, or the schema by parts with `get_schema_part`.

Changes the user asks for afterwards go through the property tools (`get_schema_part`, `update_schema_property`, `add_schema_property`, `move_schema_property`), not through a rewritten document.

When the run fails, give the `error_code` and its message rather than a guess. On `pdf_page_limit_exceeded`, let the user choose which documents to keep: a document is never truncated.

## Guides

The guides are MCP resources. A client that cannot read resources finds the same texts in the examples/recipes folder of this plugin's public repository.

- `documents`: uploads, page limits, the pause on a model read from documents, what the result reports, extending a saved schema.
- `schema-from-sample`: sample review, the CSV rules, what generation normalizes.
- `schema-reference`: the schema document's format and the property tools.
