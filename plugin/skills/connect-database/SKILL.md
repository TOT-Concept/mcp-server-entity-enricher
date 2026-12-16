---
name: connect-database
description: Connect an Entity Enricher schema to the user's own PostgreSQL or SQL Server database, so that enriched entities arrive there as relational tables with keys and relationships. Use when the user wants the data of an Entity Enricher schema in their database, asks for its tables, a sync or a replica, or asks how to set up the ee-database client.
compatibility: Requires the Entity Enricher MCP server connected with an owner account on a plan that includes database sync, a saved schema, and a machine that reaches the target database to run the ee-database client.
---

# Connect a schema to the user's database

Entity Enricher never connects to the user's database. It turns the schema into tables, then produces a first script that creates them and a feed of changes. A client the user runs next to their database, ee-database, applies both. The address and the password of the database stay on that machine: never ask for them, and when the user gives a connection string, tell them it is not needed here and do not pass it to any tool.

Three things succeed separately, and each is checked on its own: a result is admitted by Entity Enricher, a change of tables is applied, a change of data is delivered.

## 1. Obtain the decisions that commit

Most options have a sound default. Ask about the ones below, and propose the defaults for the rest.

- **Which database engine.** `dialect` is `postgres`, the default, or `sqlserver` (2022 or later). Changing it afterwards restarts the sync on a new, empty database, and only the web app can do it.
- **The database's name.** `name` is the physical database, existing or to be created.
- **What identifies each entity.** A stable identifier makes a better key than a name, which drifts. Read the schema's entities with the user and agree on what tells two of them apart.
- **Who owns what.** An owned object belongs to one parent; a shared object is the same row for every parent that points at it. A fact that holds for one relationship only must not sit on a shared object. An owned list is replaced by each enrichment: an item a later answer leaves out is deleted from the database. A user who needs the history must know it now.

Two defaults lock once the tables exist: `pk_strategy` (`surrogate`: generated identifiers, with the schema's keys kept unique) and the engine. `on_gaps` decides what is written when a required value is missing; its default leaves out the incomplete list items and keeps the rest. `purge_entity_state` and `state_mode='live'` hand the only copy of the data to the user's database: set them only on an explicit request, and relay the `custody_warning`.

## 2. Register the schema

When the user already has a database sync that holds some of the same entities, the new schema joins it rather than getting a database of its own: `link_schemas` links it to a schema of that sync, by the root or shared entity they have in common. Run it with `validate_only=true` first, show the user every difference it asks to settle, and send their choices. Then go to step 3. Otherwise:

`create_database_sync(schema_id=..., name=..., dialect=...)` links the schema, not yet published, and starts a classification: a job that proposes, for the database, the keys, the SQL types, the indexes and, for each relationship, whether its target is shared. It runs on your own model by default; answer its requests, found under `classification_job_id`, as the `run-on-own-model` skill describes.

Read the answer before going on:

- `registration_notices`: relay them. With `sqlserver`, one of them counts the indexes and foreign keys the schema declares and that engine does not create.
- `stamped_keys`: the keys really chosen. An item that shows `owner_keys` and `reference_keys` with an empty `database_keys` is identified by its owner and by what it points at.
- `classification_skipped`: no classification ran. Publication will refuse until every relationship has a `shared` verdict: run `classify_database_model`, or set `shared` with `update_schema_property` once the user agrees.

## 3. Review the tables with the user

Read the working copy with `get_schema` and say in plain words what will exist: which entities get a table of their own, what the key of each is, which are shared. Correct a proposal with `update_schema_property`. After an edit that adds a property or changes a type, `classify_database_model` judges what is new and leaves the rest.

## 4. Publish

Nothing reaches the database before the first publication.

1. `publish_schema(schema_id=..., validate_only=true)` returns the blockers, the warnings and, for each database, the exact `migration_sql`. Show them. `unserved` lists what a SQL Server database will not create.
2. When the preview asks for a `key_language`, choose it with the user: it is the language of multilingual keys, shared by every schema of the database and locked afterwards.
3. When `requires_confirm` is true, show the transformations and the `physical_changes` it lists, and pass `confirm_transforms=true` only on the user's explicit approval.
4. `publish_schema(schema_id=...)` publishes. The feed starts.

## 5. Connect the client

A machine already connected as a sync host can create the database and start the sync by itself. With exactly one such host, registration assigned it. With several, `connected_hosts` lists them: ask the user, then `assign_sync_host(database_id=..., host=...)`.

Otherwise `get_database_setup_instructions(database_id=...)` returns the steps that set up the client. Give them to the user as returned, to run on the machine that reaches the database. Pairing opens a page in their browser where the owner confirms; the credential goes straight to the client and never through this conversation. Do not make up a path, a flag or a secret.

## 6. Check the first delivery

Send something: one entity with the `enrich` skill, or records that already exist with `sync_records_to_database`. Then read each level:

- admitted: `database.status` on the result;
- queued: `list_database_syncs(schema_id=...)` counts the changes pending and those in quarantine. Zero pending is not proof on its own: look at the quarantine too;
- delivered: `get_record` reports the delivery state under `database_sync`.

When the client is recent enough to answer queries, `describe_database` and `query_entities` read the user's database itself. It is the only confirmation that does not rest on an acknowledgement.

## 7. Report

Say what exists now: the registration, the tables and their keys, what is locked, whether a client is connected, what was delivered. Say which of the three levels you verified and which you did not. List what remains for the user to do, the commands to run first.

## Guides

The guides are MCP resources. A client that cannot read resources finds the same texts in the examples/recipes folder of this plugin's public repository.

- `database-sync`: identity and ownership, the options, publication, the client, what each engine does differently.
- `schema-reference`: the flags the property tools set.
- `enrichment-and-fusion`: reading a result's database outcome.
