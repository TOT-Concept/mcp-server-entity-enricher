---
name: migrate-schema
description: Change an Entity Enricher schema that is already linked to a database and publish the change safely. Use when the user edits, renames, retypes or removes fields of an Entity Enricher schema whose data syncs to their database, asks why such a change has not reached the database, or asks to publish an Entity Enricher schema.
compatibility: Requires the Entity Enricher MCP server (https://entityenricher.ai/api/mcp/) connected with an account that holds the editor role or above, and a schema linked to a database.
---

# Change a schema linked to a database

A schema linked to a database has two versions. The working copy is the one edits change. The published version is the one enrichment and the database read. A change reaches the database only when it is published, as a migration that the user's client applies before any data that needs it.

Some migrations rewrite data that already sits in the user's database: a key that changes, a type that changes, a column renamed. Those are never published on your own judgement. The user approves the exact changes first.

## 1. Edit the working copy

Make the edits as the `refine-schema` skill describes. Two points matter for the database:

- Rename with `new_name` on `update_schema_property`. The rename is then recorded as such, and the migration renames the column instead of dropping it and creating an empty one.
- After adding a property or changing a type, `classify_database_model` proposes the key, the SQL type and the ownership of what is new, and leaves the rest alone.

A change of wording, a description for instance, is not a change of structure: it applies without a publication.

## 2. Preview the publication

`publish_schema(schema_id=..., validate_only=true)` publishes nothing and returns:

- the difference between the two versions;
- the blockers, which nothing can confirm away. Two are common: a relationship with no `shared` verdict yet, and another schema linked to the same database that disagrees on a shared table;
- the warnings;
- `migration_sql`, the exact statements for each database, and `unserved`, what a SQL Server database will not create.

## 3. Obtain the user's approval

Show the statements. When `requires_confirm` is true, show both lists it rests on: the transformations of the difference and the `physical_changes` of each database. Say for each what happens to the data already there.

Say also what cannot be undone by a later edit: the key strategy and the language of multilingual keys are locked once the tables exist. A constraint that becomes stricter is checked against the rows already in the database; rows that break it put the migration in quarantine.

## 4. Publish

`publish_schema(schema_id=...)` publishes. Add `confirm_transforms=true` only when the preview asked for it and the user approved those changes.

## 5. Check that the database took it

A migration is applied by the user's client, after the call returns. `list_database_syncs(schema_id=...)` shows the changes still pending and those in quarantine. When they do not clear, the `diagnose-sync` skill finds where they stop.

## 6. Report

Say what was published, which statements ran or are waiting, what the user approved, and what is now locked.

## Guides

The guides are MCP resources. A client that cannot read resources finds the same texts at https://github.com/TOT-Concept/mcp-server-entity-enricher/tree/main/examples/recipes.

- `enricher://docs/database-sync`: publication, migrations, what each database engine does differently.
- `enricher://docs/schema-reference`: renames and the flags that shape the tables.
