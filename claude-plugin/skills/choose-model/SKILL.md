---
name: choose-model
description: Compare models on the user's own Entity Enricher task with a benchmark and recommend one. Use when the user asks which model is best, cheapest or fastest for an Entity Enricher enrichment, sample generation or schema generation, wants to compare models on one, or asks why Entity Enricher picked a model automatically.
compatibility: Requires the Entity Enricher MCP server connected with an owner account on a plan that includes model benchmarks.
---

# Choose a model with a benchmark

A benchmark is one fixed task, a scenario, given to several models of the platform. Each model is scored on quality, by a judge model that compares its answer with a reference, on speed and on cost. The scores are what the platform uses to pick a model when a run is left on automatic selection.

A benchmark always runs on the platform and is billed: each model, each repetition and the judging. Agree on the budget before running.

## 1. Look at what already exists

`list_benchmark_scenarios`, then `get_benchmark_scenario_results(scenario_id=...)`. The answer may already be there. When the user asks why a model was picked for a run, the run's result names the pick and the score behind it as `model_selection`.

## 2. Define the scenario with the user

| The task to compare | What the scenario fixes |
|---|---|
| Enrichment | a schema and one entity to enrich, as `enrich_entity` takes it |
| Sample generation | the request for the sample |
| Schema generation | the records, or the documents, to read |

Choose the entity or the sources with the user: the ranking holds for tasks that resemble them. A scenario also needs a judge model; propose a strong one from `list_models` and let the user decide. `description` is a note that no model reads.

`create_benchmark_scenario` saves the scenario and runs nothing.

## 3. Obtain a verified reference

Enrichment and schema generation are scored against a reference: the expected answer. A model's answer can serve as a draft, but it is not a reference until its values are checked against a trusted source or the user signs it off. Only then call `set_benchmark_reference` with `reference_verified=true`. A reference nobody checked ranks the models by how much they agree with one of them.

Sample generation takes no reference: the judge scores it against a rubric.

## 4. Run a bounded set of models

`run_benchmark(scenario_id=..., model_keys=[...])`. Leaving out both `model_keys` and `providers` runs every active model, which is rarely what the budget allows. Agree on the list first.

An organization runs one benchmark at a time. A launch made while another runs is queued: the answer carries `queue_position` and the job stays `pending`. Keep reading `get_job_status`; do not launch again.

## 5. Read the results

`get_benchmark_scenario_results` ranks the models by `overall`, `quality`, `cost` or `speed`. `overall` blends the three with the organization's own weights, and is empty when one of them is missing. `get_benchmark_result` shows one model's answer and how each part was scored.

Before recommending, look at the tags of each row: a result marked `stale` or `stale_score` was obtained before the scenario or its reference changed, and no longer compares with the others.

A scoring pass may correct the reference itself, when a model's answer proved it wrong. Those corrections are logged with the scenario; tell the user when some were made, so they can correct by hand, with `set_benchmark_reference`, the ones they reject (a later scoring pass may apply the same correction again).

## 6. Recommend and report

Name the model, and what the recommendation rests on: the scenario, the reference, the judge, the weights. A score is relative to all four. One scenario is not the user's whole workload: say so when the choice matters, and offer a second scenario on a different kind of entity.

## Guide

The `model-benchmark` guide holds the scenario types, the references and the reading of scores. A client that cannot read MCP resources finds it in the examples/recipes folder of this plugin's public repository.
