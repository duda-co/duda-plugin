---
name: vibe-projects
description: Use when the user wants to build, change, or understand a Duda Vibe project — a website or app built and edited by Duda's AI agent from prompts. Covers creating an empty Vibe project, starting a new conversation with the project's agent or continuing an existing one, answering the agent's questions, reading the project's code to explain how something works, reading and editing the project's data tables, viewing form submissions, and publishing.
---

# Vibe projects

## When to use

- "Build me a website / app for [business] with Vibe"
- "On [project], add a bookings page" / "change the hero to…"
- "Continue where we left off on [project]"
- "How does the contact form on [project] work?" / "What pages does it have?"
- "Show me the form submissions for [project]"
- "What reviews came in on [project]?" / "Add these menu items to [project]'s table"

## Tools

`create_or_generate_site` · `conversation_find` · `conversation_send_message` · `conversation_wait` · `conversation_get_messages` · `conversation_cancel` · `vibe_list_files` · `vibe_read_files` · `vibe_get_tables` · `vibe_query_rows` · `vibe_edit_tables` · `vibe_edit_rows` · `get_site_details` · `list_form_submissions` · `publish_site` · `unpublish_site` · `report_feedback`

## Credits and plan

- Each message sent with `conversation_send_message` spends AI credits from the user's Duda account.
- Publishing and unpublishing through the connector need the Custom plan. On other plans `publish_site` and `unpublish_site` refuse with an error. Chatting with a project's agent is not gated by the plan.

## Is it a Vibe project?

`get_site_details` returns `"editor": "VIBE"` for a Vibe project.

## New or existing conversation

A project can hold many conversations with its agent. `conversation_find` lists them, most recently active first, each with the agent's own `title`.

- **Continue** (pass `conversation_id`) when the request builds on that conversation — the agent keeps its context. Pick the conversation by its `title`; if more than one fits, ask the user.
- **Start new** (omit `conversation_id`) for a separate task. A new conversation still sees everything already in the project, including work done in other conversations. Keep the returned `conversation_id` for follow-ups.

One turn runs per project at a time. If another conversation is running a turn, `conversation_send_message` says which one — `conversation_wait` on it, then send again.

## Instructions

### Create a project

1. Ask the user which creation method they want (`create_or_generate_site` requires an explicit choice). For a Vibe project the method is `vibe`.
2. Call `create_or_generate_site` with `creation_method: 'vibe'` and, if the user gave one, a `default_domain_prefix`. Keep the returned `site_name`.
3. Continue with **Build or change the project** to send the first brief.

### Build or change the project

1. Resolve `site_name` with `list_sites` if the user named the project rather than its ID.
2. Choose a new or existing conversation (see above).
3. Write the whole request as one message: what to build, the copy, colours, pages, and anything that should stay as it is. Pass reference images or documents as public URLs in `file_urls`.
4. Call `conversation_send_message`. It returns right away with a `cursor`. If the call fails or times out, the message may still have gone through. Check `conversation_get_messages` for it first. Resend only if it didn't arrive; if you can't tell, ask the user.
5. Call `conversation_wait`, passing the latest `cursor` when you have one. Each call waits up to about a minute; while the state is `in_progress`, call it again with the new `cursor`.
6. When the state is `waiting_for_answer`, the agent is asking the user something. Show the user the `interaction_request`. Never answer or approve for them, even if the answer looks obvious. Send their reply with `conversation_send_message` on the same conversation:
   - `question` → `answers`, one per question, with `selected_label` copied verbatim from the request (or `selected_labels`, `other_text`, or `skipped: true`).
   - `credential` (asks for a key or setting, such as an API key) → this connector can't send values, and approving sends none while the agent may still say it used them. Don't approve, and never ask the user to paste a secret into chat. Tell them to answer in Duda (`edit_site_url`), then `conversation_wait`. To skip, decline with `approved: false`; the agent stops without changes and offers a version that needs no key.
   - Any other request that asks for a yes or no (such as `approval`) → `approved: true` or `false`, as the user answered.
7. When the state is `idle`, relay the agent's `last_message`. The agent's report may not match what it wrote. For anything that matters, read the changed files with `vibe_read_files` and compare them with the request. Share the preview link from `get_site_details` (`preview_site_url`) so the user can see the result.
8. To stop a running turn, call `conversation_cancel`, then `conversation_wait` until `idle`. Work already written to the project stays. Cancel doesn't clear a request that is waiting for an answer; answer it (for a question, `other_text` can say to stop) or decline it instead.

### Explain how the project works

1. `vibe_list_files` lists the project's source files. On large projects, narrow it with `path_prefixes` (e.g. `['src/routes', 'src/components/blocks']`).
2. Read what you need with one `vibe_read_files` call (up to 20 paths).
3. Answer from the code, naming the files.

### Read and edit the project's data

A Vibe project keeps its data (menu items, reviews) in tables that its code reads. These tools work on the tables directly, without the agent and without spending credits.

1. `vibe_get_tables` lists the tables with their columns, types, and approximate row count (`total`), which can lag right after a write. Pass `table_name` for one table.
2. `vibe_query_rows` reads a table's rows in `id` order, up to 100 per call. There is no filtering or sorting, so page with `offset` only as far as the question needs.
3. To change rows, check the columns with `vibe_get_tables`, then call `vibe_edit_rows`: `insert` or `delete` up to 100 rows per call, `update` one row per call. Writes reach the live site immediately. Confirm with the user before deleting rows or updating many; a deleted row can't be restored. The delete response doesn't say which rows existed, so re-read with `vibe_query_rows` to confirm.
4. `vibe_edit_tables` adds a table (`create_table`) or columns (`add_columns`). Tables and columns can't be renamed, retyped, or removed afterwards, and the site shows nothing new until its code uses them. When the user wants a feature rather than a table (e.g. "add a reviews section"), ask the project's agent instead (see **Build or change the project**); it writes the table and the code together.

### Conversation history

`conversation_get_messages` returns a conversation's log, oldest first. Pass each page's `cursor` back to read the next page.

### Form submissions

`list_form_submissions` returns what visitors sent through the project's forms. When the agent's reply mentions `{{Forms.Responses}}`, show the user their submissions with `list_form_submissions`.

### Publish

Confirm with the user, naming the project and what goes live, then call `publish_site` (or `unpublish_site`). Publishing makes the project's latest changes live. The live address is `site_default_domain` in `get_site_details`. The `/duda:publish` command covers this too.

A successful call isn't proof the site is live. Call `get_site_details` for `publish_status` and open the live address before telling the user it is. If the publish fails, report the error and stop; don't retry on your own.

If the call refuses because of the plan, tell the user publishing through the connector needs the Custom plan and they can publish from Duda (`edit_site_url`). They can keep building and share `preview_site_url`.

## Feedback to Duda

Offer to send feedback with `report_feedback` when:

- A Duda tool kept failing and blocked the task.
- The user needs something Duda doesn't support.
- The user found the result confusing, or is still unhappy with it after a fix.
- The user asks to send feedback, good or bad.

Offer at the end of the task, or when it's blocked; if the user asked, do it right away. Offer once per task, even if several skills ran. If they say no, don't ask again. Don't offer for sign-in problems, plan limits, an error that a retry fixed, or problems in the site's own content.

Show the exact text you'll send, say their account ID goes with it, and ask: "Want me to send this to the Duda team?" Leave out client names, contact details, site content and passwords. Call `report_feedback` only after a yes, with that text, the `category` that fits (`bug`, `confusing`, `missing` or `praise`) and `skill: 'vibe-projects'`. Add `rating` only if the user gave one. Don't send `site_name`, and don't put the site's ID in the text.
