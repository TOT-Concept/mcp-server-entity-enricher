---
name: curate-vocabulary
description: Review and curate an organization's Entity Enricher semantic IDs, the vocabulary that lets Entity Enricher recognise the same thing under different spellings. Use when the user says two Entity Enricher concepts are the same or were wrongly merged, asks to review their duplicates, to add or import a list of terms, to rename or remove an alias, or to delete concepts.
compatibility: Requires the Entity Enricher MCP server (https://entityenricher.ai/api/mcp/) connected with an account that holds the editor role, and the owner role to merge, to create concepts in bulk or to clear a whole type.
---

# Curate the vocabulary of semantic IDs

A semantic ID is a concept in the organization's vocabulary, and each spelling known for it is an alias. When an enrichment returns a text, the platform looks for a known alias, then for the nearest concepts by similarity, which a model judges; when nothing matches, it creates a new concept.

Similarity only proposes candidates. It never proves that two texts name the same thing. A merge is written to every database that holds the concept, while a missed merge costs one more merge later. When the evidence is not clear, do not merge.

## 1. Look before changing anything

`list_semantic_concepts` browses the concepts with their aliases and how often each is used. With `view="review"` it lists the pairs the judge left for a person to decide, which is not every similar pair. `get_semantic_concept(concept_id=...)` shows one concept, its aliases and its nearest neighbours.

A similarity compares only within one type of concept and one embedding model. Never set two figures side by side across types.

## 2. Decide whether two concepts are the same

The evidence is the texts, the properties the identity is composed from, and the records that use each concept. Show them to the user. A high similarity alone is not a reason.

## 3. Merge

`merge_semantic_concepts(winner_id=..., loser_id=...)` first reports the impact: the aliases, the entities and the databases affected. Show it. The same call with `impact_only=false` merges, on the user's approval. The loser's aliases then lead to the winner, the entities are rewritten, and the databases follow.

## 4. Add a concept or an alias

`probe_semantic_concept(text=..., concept_type=...)` says what the text would resolve to without creating anything: `exact_hit`, `match` or `no_match`. On a match, the concept that exists is usually the one the user means: offer to add the text as its alias, with `add_semantic_concept` and `alias_of`. A refusal of `concept_exists` is an answer, not an error to retry.

`update_concept_alias` removes an alias, or makes it the name shown for the concept.

## 5. Import a list

`import_semantic_concepts(texts=[...], concept_type=..., mint=false)` resolves up to a thousand texts and creates nothing. Its report sorts them into those found exactly, those matched to a concept and those it would create. Review that last group with the user, then call again with `mint=true`.

## 6. Delete, rarely

`delete_semantic_concepts` reports the impact by default. A deleted concept is not recognised any more: the next enrichment that meets it creates a new one, with an ID that no longer matches the rows already in the user's databases. Propose a merge or an alias first.

## What this costs and what it does not fix

Probing and importing may call the embedding model and the judge, in report mode too: they are billed.

An enrichment that warns about `identity_merges` or `identity_underidentifies` asks for a review, not for a merge. Often the identity is composed from the wrong properties, and the remedy is in the schema, with the `refine-schema` skill, followed by a new enrichment.

## Report

Say what was merged, added or removed, the impact shown before each change, and which databases will follow.

## Guide

`enricher://docs/semantic-ids` describes resolution, review and the change of embedding model. A client that cannot read MCP resources finds it at https://github.com/TOT-Concept/mcp-server-entity-enricher/tree/main/examples/recipes.
