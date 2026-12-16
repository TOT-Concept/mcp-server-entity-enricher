<!-- Generated from the packaged MCP guide; do not edit this copy. -->

# Schema from samples

Design a reusable schema from reviewed examples, including identity, relationships and multilingual fields.

## Choose the entry point

If you already have representative JSON instances, pass them to `create_schema_from_sample` as `entity_samples`; a flat table (a spreadsheet or .csv file) goes as text in `samples_csv` instead — see below. If you already have a schema, use `save_schema`; a sample instance and a schema document are different inputs. Otherwise, from a description of the subject, there are two ways and the user chooses: `generate_sample` designs examples from the request (or from uploaded sources), which the user corrects before the schema mirrors them; `create_schema_from_description` skips the samples, proposes the entities and their links, and pauses for the user to choose the ones the schema holds (`enricher://docs/documents`). Schema authoring requires the editor role. Generation runs on your own model by default, billed at the plan's own-model commission only; on the platform it is billed at the platform price. Analysis (`analyze_sample`, `analyze_schema`) always runs on the platform and is billed. Mechanical edits do not call a model.

## Choose the structure

`keep_structure` decides what the schema is organised around. Omitted, it is false for records you pass in and true with `sample_record_id`.

- **Business model** (`keep_structure=false`): the records are read for what they mean — entities, the facts of each, their links — and the schema follows that model, whatever the layout of the records. The job pauses on its questions, then on the model it read (entities, their sources and their links); show each to the user and answer with `answer_job_question` — `exclude` leaves entities out of the schema, `extend:<Entity>` reads more entities from one of them (see `enricher://docs/documents`). Use it for an export, a spreadsheet, or any data whose shape is an accident of where it came from.
- **Kept structure** (`keep_structure=true`): the schema mirrors the samples field for field. Use it when another system expects exactly this shape, and for samples `generate_sample` produced, which already carry a settled shape. Everything below about consistent field names across samples applies to this choice.

Ask the user when you cannot tell which one they need.

## Generate representative samples

Write the entity type, required information, scope and size/depth budget in `generate_sample.request`. Pass the number of instances separately in `sample_count` (1–20). Each sample is one instance of the same type, not a wrapper around several instances. Three varied samples are a useful starting point for schema generation: repeated related objects under different parents can expose fields that belong to the relationship. This is a recommendation, not a requirement or proof that all relationships are correctly modeled.

`typical_objects` names concrete instances; remaining slots are chosen together by the first generation. The first sample establishes the field set; subsequent variants reuse it. Inspect `samples_note` for under-delivery or an attachment-imposed cap. To grow a set you already hold, pass it as `existing_samples`: the new samples reproduce its first sample's exact field set, never repeat an instance of the set, and only the new ones are returned (`sample_count` counts the new samples; not available with attachments). With attachments, generation is source-grounded and capped at one sample; read [Documents](documents.md).

The job can return running, paused or completed. Relay questions under `pause` through `answer_job_question`; otherwise poll `get_job_status`. Knowledge mode can pause too. `auto_answer=true` authorizes the generator to use default interpretations without pausing. A failed job is not an approved sample. Retrieve persisted sample-generation records through the returned record IDs or `list_records(job_id=...)`.

## Review the contract

Review scope, property names, types, representative missing fields, arrays, identities and relationships. Group consequential changes into one proposal. Do not silently change factual values or structure; a choice already explicitly authorized need not be asked again.

A scalar naming a reusable real-world object remains a value. A keyed nested entity can have its own table and identity. Keep facts about that entity separate from facts about its relationship to the parent: a role or a per-parent designation belongs to the relationship. Knowledge-mode generation may restructure these sites before review and reports changes in `warnings`; source mode respects the source shape.

Samples contain one language, not objects keyed by language code. Set a property's `multilingual` flag through `update_schema_property` after generation when needed. Enrichment's `languages` controls the requested translations. `create_schema_from_sample` has no free-text `instructions` parameter.

Optional `analyze_sample` reports ambiguous or unmappable names, missing unit/period/range context, and mixed entity/relationship facts. It persists an analysis record but leaves the sample unchanged. Review suggested names and structural corrections before using them; this pass is not a mandatory gate.

## Generate and inspect

Call `create_schema_from_sample` with one or more `entity_samples`, a successful `sample_record_id`, or both. Explicit samples replace the stored samples; omitted `attachment_ids` inherit the record's sources, while `[]` deliberately removes them. The schema covers the union of observed fields; missing or null observations make fields nullable. Use consistent field names, including across items of an array; completely disjoint item fields are rejected.

`samples_csv` takes CSV text whose first row is ALWAYS the header and whose data rows are the samples; never pass it together with `entity_samples`. The delimiter is `,`, `;` or tab. Headers become identifier keys (`Author Name` → `author_name`, diacritics folded). Each column gets one type read over every row — integer, number, boolean or text — an empty cell is null, and decimal commas (`8,99`) are read as numbers in `;`- or tab-separated text. A leading zero or an integer too long to keep exact keeps the column as text, and so do unit-bearing cells, which generation canonicalizes itself. Over 20 rows, 20 are kept, pulling in a later row for any column the first rows leave empty. A text that is not such a table is refused with an `error_code` naming the fault (`csv_header_is_value` when the first row holds data, `csv_header_missing`, `csv_header_duplicate`, `csv_row_too_wide`, `csv_not_tabular`); a missing header row is never guessed. Relay the result's `csv_import` (rows kept of the total, renamed headers) to the user.

Decide `generate_semantic_ids` before generation when repeated entities need resolution across runs. It requires an organization embedding model and adds embedding cost; obtain agreement unless already authorized. Stable machine identifiers can also make good database keys. Human labels may vary and create duplicate rows; semantic resolution can itself make wrong matches, so inspect its warnings. Retrofitting semantic IDs requires regenerating or editing the relevant objects.

`detect_multilingual` is left to its default (`true`) unless the user wants no translated field: generation then marks the text whose value changes with the language (prose, labels each language has its own word for), and an enrichment asked for several languages returns those properties once per language. With `false` no property is multilingual and every text property holds one value; a property can still be made multilingual afterwards with `update_schema_property`. The same parameter exists on `create_schema_from_documents` and `create_schema_from_description`.

Generation preserves the reviewed relationship structure and reports residual identity-scoping problems as annotations. It can canonicalize names/values: fold Latin diacritics from property names, move embedded units into names, normalize unsupported dates to integer years, and collapse per-language sample objects. Inspect the saved sample and returned warnings rather than assuming byte-for-byte identity.

Compare the schema to the reviewed samples. Use `get_schema_part` and property tools for approved targeted edits, `patch_schema` for a part they do not reach (an enum vocabulary), `update_schema` for a full replacement, or edit samples and regenerate when the sample contract itself must change. There is no MCP tool named `edit_schema`. Generated vocabularies are open by default; close only an exhaustive set. See [Schema reference](schema-reference.md), then [Enrichment and fusion](enrichment-and-fusion.md).
