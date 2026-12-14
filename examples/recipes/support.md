<!-- Generated from the packaged MCP guide; do not edit this copy. -->

# Product support: ask the assistant

Ask the product-support assistant any question about Entity Enricher itself, continue the thread you opened, decide the changes it proposes, and read the support team's follow-ups.

## When to ask

The assistant knows the product: features, tools and settings, what an `error_code`, a limit or a warning means, why a result or a schema looks the way it does, what a plan includes. Ask when the tool descriptions and these guides do not answer, and before telling the user that something is impossible or guessing at a cause. Describe the situation in the message: the tool you called, the `error_code` or message you got, the schema, job or record concerned (ids are fine, secrets never).

Every question counts against the organization's daily support quota (a plan limit; the free plan allows a few dozen a day). Each `ask_support` result says `questions_remaining` (`null` = unlimited), and the call fails with `support_question_limit_reached` once it is spent. Ask one well-stated question rather than a series of fragments, and do not ask the same question twice.

## One thread per topic

`ask_support` without `conversation_id` opens a thread and returns its id. Pass that id to the next question on the same topic: the assistant keeps the context of the exchange, and the support team reads one coherent thread. A new topic is a new thread. `list_support_conversations` finds the id of a thread opened earlier, in this session or another; `get_support_conversation` reads a whole thread.

The call blocks until the answer is complete, up to about five minutes, and returns the full reply. `support_unavailable` means the relay failed before answering; the question still counts and the thread exists — read it later rather than asking again at once.

## What the assistant sees and changes

An organization decides whether the assistant may work on its data (Settings › Organization, **Support access to data**, on by default). When it may, the assistant reads schemas, records, jobs and databases with the rights of the user who asks, so it can look at the object you name instead of asking you to describe it. When it may not, it answers from the product documentation alone.

The assistant never changes anything by itself. A change it wants to make comes back to you:

1. `ask_support` returns early with `pending_action`: the tool the assistant wants to call, its `title`, its `arguments`, and `expires_in_seconds`.
2. Show that change to the user and ask for their decision. Never decide in their place.
3. `confirm_support_action(conversation_id, action_id, approved)` carries the answer. `approved=true` runs the change with the user's own rights; `approved=false` declines it and nothing is done.
4. The call returns what the assistant says next, in the shape of an `ask_support` result. It may hold another `pending_action`.

A proposal that gets no answer lapses and nothing is done; deciding it afterwards returns not found, and `get_support_conversation` tells what the assistant concluded. While a change waits, the thread takes no other question (`support_action_pending`). Only the user who asked can decide.

`pages` lists the pages of the app the assistant points the user to, each with its `url`: give the link to the user.

## The support team's follow-ups

A member of the support team may answer in the thread after the assistant did. Two things make that answer reach the user:

- The result of `ask_support` on a thread holding a follow-up you have not read carries it as `new_admin_messages`; `threads_with_unread_admin_reply` lists your other threads with one waiting. Relay such a follow-up to the user, and if it changes the question, quote it to the assistant yourself in your next message.
- The assistant never reads these follow-ups: its own session continues from the questions and answers alone. Reading a thread (`get_support_conversation`) marks it read for you, as asking does.

## Who can ask

A thread belongs to a person. A client signed in with OAuth or a personal API key can ask; an organization access key gets `support_requires_user`. `support_url`, when present, opens the thread on the Users page for an organization owner or a system admin. Attachments are ordinary uploads (`upload_attachment`): up to five per question, images (PNG, JPEG, WebP, GIF, at most 2 MB each, three per question) are shown to the assistant, documents go as their extracted text, anything else fails with `unsupported_support_attachment`. `locale` asks for the answer in one of the UI languages; the default is English.
