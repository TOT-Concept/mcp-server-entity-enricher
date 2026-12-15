<!-- Generated from the packaged MCP guide; do not edit this copy. -->

# Documents and source-grounded samples

Choose extraction, knowledge enrichment or a two-pass combination, and preserve attachment provenance across calls.

## Upload once and reuse

`upload_attachment` takes a filename and base64 bytes without a `data:` prefix. It returns `id` and `requires_capability`; pass IDs through `attachment_ids`. The server detects content and applies the administrator's MIME policy: extract to text or send model-readable binary. Formats include PDF, PNG/JPEG, MP3/WAV/M4A/OGG/FLAC, DOCX/ODT/RTF/DOC, XLSX, PPTX, EPUB, HTML, CSV, TXT and Markdown. Actual acceptance depends on policy and file validation.

A PDF's upload also returns its `page_count`. The organization's plan limits the PDF pages of one run, all its PDFs added up: one limit for schema authoring (`create_schema_from_documents`, `create_schema_from_sample`, `generate_sample`), one for enrichment. A run over the limit is refused with `pdf_page_limit_exceeded` (it carries `limit` and `requested`) and the document is never truncated; a PDF whose pages cannot be counted (it needs a password, or is damaged) is refused with `pdf_page_count_unavailable` on a limited plan. The limit holds on your own model too: attach fewer or shorter PDFs, or tell the user their plan's limit.

Leave model selection on `auto` unless an explicit model is needed: it intersects task and attachment requirements. A listed capability is nominal, not proof that the provider accepts every combined media/tool/output mode or has quota available. Uploading a file does not run a model; consuming it in a generation/enrichment can incur charges.

Keep attachments required by saved schemas, future enrichments or regeneration. `delete_attachment` removes the stored source permanently. Existing records do not disappear, but the source is no longer reusable. Cleanup is a deliberate retention decision, not a mandatory step after each run.

## A schema from documents

`create_schema_from_documents` reads the uploaded documents straight into a schema: there is no sample to generate or review first. The documents are read for the business they describe — which entities they are about, which fact belongs to which entity, how the entities are linked — and the schema follows that model, never the layout of a page. A fact that holds for a thing in one record only (the address or the occupation a person declares that day) is placed on an association entity that links the record to the thing, so the thing stays one entity whatever roles it plays; `pause.entities` marks associations. Say in `instructions` what the schema should cover and, with several files, whether they are several records of one kind or parts of one record.

The job pauses once on the model it read, after the entities and their links and before any attribute is read. Show it to the user: an entity corrected or left out here costs two calls at most, while in the finished schema it means moving or deleting properties by hand. The job's page (`job_url`, in the start tool's return) shows the same model on a diagram, and the user may answer there instead: read `get_job_status` before answering yourself, as a model already answered in the page is no longer paused. The pause carries:

- `pause.sources`: the documents read, under the ids the entities cite (`D1`, `D2`…; `records` for pasted records).
- `pause.entities`: each entity, named by the type name code derives from the kind it was read as (each word capitalized and joined: spaces, punctuation and accents removed) — the name `exclude` and `root` take — with its definition, `root`, `association`, `sources` (the documents it was read in — an entity read in one document of several is worth pointing out) and `linked` (a record reaches it from the root).
- `pause.relationships`: the links, as `{source, name, target, many}`.
- `pause.root_candidates`: the other entities one record could be about, most plausible first.
- `pause.questions`: the choices that would change the entities, each default already applied.
- `pause.remarks`: the changes already asked in this run, oldest first; the reading of the links and of the facts applies them too.
- `pause.final`: true on the last proposal the run can make (the fourth). Only `exclude` is still applied: a root, a remark or another answer cannot have the model proposed again, so offer the user the selection alone.

Answer with `answer_job_question(job_id, answers={...})`:

| Answer | Effect |
|---|---|
| `"exclude": {"option_ids": ["<entity>", …]}` | Those entities stay out of the schema. The schema keeps what a record reaches from the root through the entities that are not excluded: what only an excluded entity reached goes with it, and so does an association left with none of the entities it linked. |
| `"root": {"option_ids": ["<entity>"]}` | Another entity of `pause.root_candidates` becomes the root. The model is read and proposed again: associations are defined from the record, so the entities may change. |
| `"remark": {"text": "…"}` | A change in the user's own words; the model is proposed again. |
| `"<question id>": {"option_ids": […]}` | An answer other than the default has the model proposed again. |

No answers accepts the model as shown. An entity with `linked: false` is left out whatever the answer: the documents link it to nothing the root reaches, and the run does not invent a link — name the link in a `remark` to have it read. `pause.excluded` lists what an earlier answer of the same run excluded; it stays excluded on a new proposal unless `exclude` is sent again. On the platform (`use_platform_models=true`) the run does not pause: it keeps every linked entity.

On your own model, the requests that follow the pause still list every entity in their catalog, the ones left out included. Answer them as asked: place each fact on the entity it describes, an entity you excluded like any other. The platform drops the facts placed on an entity left out, which is what keeps them off the entities kept. When that catalog lacks a kind of thing the documents describe, declare it under `missing_entities` as the request asks and list its facts on it: spread over another entity, they become one property per thing.

In the result, each fact and each link carries `provenance` (where the documents state it, the document named by its file name; a link several documents state names each of them), and `coverage` lists what the documents hold and the schema does not: `excluded` (the entities left out, each with its `sources` and its `reason`: `user`, `unlinked` or `cascade`), and `left_out` (layout, boilerplate). The facts of an excluded entity are in no property. An entity listed under `excluded` may be one the model shown at the pause did not hold: the reading of the facts names a kind of thing the first reading missed, and that entity joins the schema when the documents link it to one the root reaches, and is listed as `unlinked` or `cascade` otherwise. `added` lists the entities the schema holds although the pause did not show them: the reading of the facts declared them and a link reaches them, so nobody reviewed them. Relay to the user the entities under `added`, and those excluded as `unlinked` or `cascade`. Semantic IDs, when requested, go on the root and on shared entities only, decided per type: a type shared at one property carries one wherever it is used. A property that leads back to its own type is always shared; when it may hold facts of one record only, `suggestions` says to give it a separate type.

The same reading applies to the user's own records: `create_schema_from_sample` builds a business model from `entity_samples` by default, and mirrors their structure with `keep_structure=true`.

With neither documents nor records, `create_schema_from_description` builds the same model from a description of the subject (`description`): the entities and their links are proposed from the model's own knowledge, and the job pauses on them in the same way. `pause.sources` is then empty and no entity cites a source; the answers are the same, and a `remark` is how the user adds, merges, splits or renames an entity until the model suits them. Nothing is read, so the result carries no `provenance` and `coverage.left_out` is empty. With `enable_web_search=true`, the entities and their facts are read from what the web publishes about the subject (registries, reference databases, data standards), and each entity at the pause lists the `pages` the search returned that it was read in — show them with the entities. On `create_schema_from_documents` the same parameter only completes the closed vocabularies from their published definition: the entities and facts stay those of the documents. It is one of two ways to start from a description — the other is `generate_sample`, whose samples the user corrects before `create_schema_from_sample` mirrors them (`enricher://docs/schema-from-sample`). Ask the user which they prefer: choosing the entities, or correcting example data.

## Sample modes

Without `attachment_ids`, `generate_sample` designs an example using model knowledge. `enable_web_search=true` can ground external facts if supported. With attachments, it extracts the document or describes observable image attributes; external search does not relax the source-only rule. This restriction describes **sample generation**: attachment-backed `enrich_entity` follows its enrichment prompt and schema, not a general promise of source-only extraction.

Multiple attachments are not an instruction to return one record per file. The sample planner distinguishes complementary pages/views of one entity from different instances of a common type. In the first case it combines values; in the second it chooses one reference file under their common type. It can ask to exclude an outlier; incoherent sources fail with `incoherent_attachments`. Inspect the terminal `attachment_coherence` verdict. Attachments force `sample_count` to one, even when several files were uploaded.

In either mode a materially ambiguous request can pause. The response's `pause` contains questions. `answer_job_question.answers` maps each question ID to `{"option_ids": [...], "text": ...}`; omitted questions use defaults. Relay decisions to the user unless the choices/defaults were already authorized. `auto_answer=true` makes sample generation autonomous, accepting those interpretations. After a wait window, a running response is normal: continue through `get_job_status`.

## Extraction plus external research

For a request combining media identification and research, first generate a source-mode sample with search off. Confirm the identity or uncertainty it reveals. Then call `generate_sample` without attachments, using the confirmed identity in the request or `typical_objects`, with web search enabled. The two calls produce separate records. Combine them explicitly in the conversation if needed; retain which facts came from the source and which were researched. Do not portray a guessed identity as confirmed.

These two passes are for samples, whose source mode never searches. Enrichment needs no such split: `enrich_entity` and `start_batch_enrichment` take `attachment_ids` and `enable_web_search` in the same call. Say that a call researched the web only when it ran with `enable_web_search=true`.

## Carry sources into a schema

After reviewing a successful sample, pass its `sample_record_id` to `create_schema_from_sample` to inherit all stored samples and linked attachments. Add edited `entity_samples` to replace the JSON while preserving attachment inheritance. Explicit `attachment_ids=[]` means no inherited attachments; a nonempty list replaces them. Generation returns links to the saved schema and record. Continue with [Schema from samples](schema-from-sample.md).
