---
name: run-on-own-model
description: Answer the model calls an Entity Enricher job hands back when it runs on your own model, which is the default of every start tool. Use as soon as an Entity Enricher tool result or job status carries llm_requests or pending_llm_requests, and before starting an enrichment, a batch, a sample, a schema generation, a database-model classification or an arbitrated merge without use_platform_models=true.
compatibility: Requires the Entity Enricher MCP server connected.
---

# Run a job on your own model

Every Entity Enricher job is a sequence of model calls: one per step of a schema generation, one or more per entity of an enrichment. By default none of them reaches a model of the platform. The job parks each call as a pending request, you run it on your own model and hand the completion back, and the platform validates it exactly as it validates a provider's answer. Only the plan's commission is billed, on the platform's own token count of each call, and the records are stamped with the model key `mcp::client`.

For these calls you stand where a model provider stands. Each request already holds its prompt, its conversation and the shape of the expected answer: produce that completion, and nothing else.

## 1. Settle the user's decisions before starting

A pending request expires, so a job is not the moment to ask the user something. Obtain their decisions first; the skill of the task (`create-schema`, `enrich`, `connect-database`) says which. Web search is one of them on the tools that take `enable_web_search`: left out, the tool starts nothing and answers `web_search_undecided`.

## 2. Answer the requests one at a time

1. Call the start tool. It returns the job's status with `llm_requests`, or a `job_id` whose status `get_job_status` reads. When the return carries `job_url`, give that link to the user before anything else: it is the live page of the job — a sample or schema generation opens in the Workflow Editor, where the user may also answer its questions.
2. Take the first entry of `llm_requests`. It is complete: `systemPrompt`, `messages`, `tools`, `toolChoice`, `maxTokens` and its `attachments`. The other entries are envelopes that only say what they are for; each comes back complete once the one before it is answered. `get_job_status(job_id, llm_request_id=...)` reads any of them whole.
3. Run the request as a provider would: the system prompt and the whole conversation, with the listed tools. When `toolChoice.mode` is `required`, the answer is exactly one `tool_use` block for the listed tool, its `input` conforming to that tool's `inputSchema`. When it is `auto`, you may call the `submit_*` tools and finish with a text answer.
4. Hand it back with `answer_llm_request`, in the form the request names under `answer_with`. `"result"` (one required tool): `answer_llm_request(job_id=..., request_id=..., result={...})`, `result` being the object that tool expects and nothing around it. `"response"` (several tools, or a text answer): `answer_llm_request(job_id=..., request_id=..., response=...)`, `response` being the completion in the MCP `CreateMessageResult` shape: `{"role": "assistant", "model": "<your model>", "stopReason": "toolUse", "content": [{"type": "tool_use", "id": "...", "name": "...", "input": {...}}]}`, or a single text block with `"stopReason": "endTurn"`.
5. The call returns what comes next: another request, a pause on a question for the user, or the terminal result. Repeat until the status is terminal. A call of yours that fails loses nothing — the request waits until `expires_at` — so correct it and send it again rather than ending your turn. If you must stop, tell the user the job still waits for you, until what time, and that asking you to continue resumes it.

A request that repeats the system prompt or the tool list of an earlier one carries `same_as` in their place, naming the request to reuse them from.

## 3. Keep each answer valid

- **One answer, one request.** The `request_id` binds an answer to its conversation. A batch parks several entities at once: `purpose` and `preview` say which entity or step a request is about. Never answer a request with the result of another.
- **Only what is asked.** The answer is saved as a record and may be written to the user's database. A value you do not know is declared the way the request's prompt says, never guessed to fill a field.
- **A rejected answer comes back.** `answer_llm_request` still succeeds; the same conversation returns as a new request whose last user message is a `tool_result` with `isError: true` carrying the validation error, summarized as `rejected_answer_error`. Read the error, correct the input, answer again. An enrichment asks a smaller request instead, limited to the rejected properties. The number of corrections is limited, like for any model.
- **Answer without interruption.** A request expires fifteen minutes after it was parked, or after your last answer to the same job when that is later (`expires_at`). An expired request fails the job with `llm_request_timeout`, together with every other request it had pending.

## 4. Read the files from your own copy

Documents the platform extracts to text are already inside `messages`. A PDF, an image or an audio file is listed under `attachments` with its `filename`, its `sha256` and a `uri`. A file you uploaded is a file you hold: read your copy, whatever its format. The `uri` is for a file you do not hold, one a colleague uploaded from the web app: read it once and reuse it for every request of the job.

A file is therefore never a reason to move a job to the platform, nor to replace a document with a text extraction of your own.

## 5. Search the web when the job asks for it

A job started with `enable_web_search=true` marks each request `web_search_requested: true`, and its system prompt ends by asking you to ground the answer with your own search tool and to say what you could not verify. The platform records no source for such a run. Keep the sources you used: the report to the user is the only place they will appear.

## 6. Report how the job ran

Tell the user the job ran on your model, billed at the plan's own-model commission only, and name the sources you searched when you did. Then report the result as the skill of the task describes.

A pause on a question is answered with `answer_job_question`, never while requests are pending: it then answers `llm_request_pending`. `cancel_job` abandons the job and fails its pending requests.

Some failures are defects of the product, not mistakes of yours: a rejection whose error does not match the `inputSchema` you were given, a request too large or truncated to run, a request that expires while you are answering it, a `purpose` that does not say what is expected. Say so to the user instead of retrying blindly.

## When to run on the platform instead

`use_platform_models=true` on the start tool runs the job on the platform's models, billed, on the organization's best-scoring model for the task. The choice is the user's. Offer it when they ask for a specific model or for several models to be compared, and for a long list of entities, where every call would otherwise pass through this conversation.

## Guide

The `llm-delegation` guide holds the full protocol. A client that cannot read MCP resources finds it in the examples/recipes folder of this plugin's public repository.
