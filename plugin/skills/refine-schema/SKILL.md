---
name: refine-schema
description: Review and change an existing Entity Enricher schema, one property at a time. Use when the user asks to review, clean up or improve an Entity Enricher schema, to add, rename, move, retype or remove one of its fields, to make a field multilingual, required or supplied by the caller, to close a list of allowed values, or to turn repeated fields into an entity of their own.
compatibility: Requires the Entity Enricher MCP server (https://entityenricher.ai/api/mcp/) connected with an account that holds the editor role or above.
---

# Review and change a schema

A schema is changed in place, one property at a time. A targeted edit keeps what the generation decided everywhere else: what identifies each entity, the keys, the annotations. A document rewritten whole loses them without saying so.

When the schema is linked to a database, an edit changes a working copy. Enrichment and the database keep reading the published version until the change is published, and a change of structure is then a migration: the `migrate-schema` skill covers it.

## 1. Read what the change touches

`get_schema` gives the whole document, or an index when it is large. `get_schema_part(schema_id=..., path=...)` reads one fragment: no path for the index, `$defs.Type` for an entity type, `$enums.Name` for a list of allowed values, a dotted path such as `items[].name` for one property, where `[]` enters the items of a list.

The fragment says what the user must know before agreeing: whether the type is used in several places, whether the property takes part in what identifies an entity, whether a database is linked. A property inside `$defs.Type` changes for every place that uses that type: name those places.

## 2. Agree on the changes

Group them into one proposal. For each, say what it changes in what the model is asked and, on a linked schema, in the database. Never change a property the user did not mention.

The flags a user most often means:

| The user says | Flag |
|---|---|
| "This value may be missing" / "is required" | `nullable`: left out or false, enrichment must return a value |
| "I give this value, do not research it" | `preserve` |
| "I want it in several languages" | `multilingual` |
| "This is what names the entity" | `identifying` |
| "Only these values are allowed" | a list of allowed values, closed only when it is exhaustive |

## 3. Apply with the property tools

`update_schema_property` changes one property: its name (`new_name`), its type, its description, its `flags`, where a null clears a flag, or removes it with `remove=true`. `add_schema_property` adds one, `move_schema_property` moves one.

Read `applied_repairs` in each answer: the server corrects combinations it does not accept and says so. A refusal that protects an identity is not an obstacle to work around. A property that an identity is composed from cannot be removed or moved out of reach; tell the user, and when the identity itself must change, the schema is to be generated again.

`update_schema` replaces the whole document. Keep it for what the property tools do not reach, the lists of allowed values among them, and read `ignored_keywords` afterwards: a keyword the schema format does not know is dropped, not refused.

## 4. Use the review aids when the user asks for a review

- `analyze_schema` marks the properties whose meaning is ambiguous and the facts placed on the wrong entity. It runs on the platform and is billed: ask first. It annotates; it changes no structure.
- `get_enum_candidates` lists the values recent enrichments returned outside each open list of allowed values. Propose to admit them, to reject them, or to close the list.
- `resolve_unify_proposal` settles a pending proposal to treat two places as one entity type. Accepting may make properties optional and changes the other places that use the type.
- `nest_schema_region` turns flat properties that describe one thing into an object or an entity of its own.

The last two answer with a preview by default. Show it, then call again with `dry_run=false` once the user agrees.

## 5. Report

List the changes applied, the corrections the server made, and what was refused and why. On a linked schema, say that the working copy changed and the published version did not, and which changes need a publication.

## Guide

`enricher://docs/schema-reference` holds the document format, every flag and the path syntax. A client that cannot read MCP resources finds it at https://github.com/TOT-Concept/mcp-server-entity-enricher/tree/main/examples/recipes.
