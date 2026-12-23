---
name: ai-visibility
description: Use when the user asks how often AI assistants (ChatGPT, Gemini, Google AI Overviews, Perplexity, Microsoft Copilot) mention a brand or website, how it ranks against competitors in AI answers, or how to improve that. Covers reading AI Visibility (AEO) reports for a Duda site or any domain, running a one-time report for a prospect or competitor, starting, pausing, resuming or refreshing ongoing tracking, adding or archiving tracked prompts, adding, renaming or removing competitors, and changing the tracked AI engines, countries and cities.
---

# AI Visibility

AI Visibility (also called AEO, answer engine optimization) measures how often AI answer engines mention a brand when people ask them questions, and where the brand ranks against its competitors. Call it "AI Visibility" with the user.

## When to use

- "How visible is [site] in ChatGPT?" / "Does AI recommend my client?"
- "How does [client] compare to their competitors in AI answers?"
- "Run an AI Visibility report on [prospect.com]" (sales audit for a site that isn't on Duda)
- "Give me a monthly AI Visibility summary for [site]"
- "Start tracking AI Visibility for [site]" / "Pause tracking" / "Refresh the data"
- "Which questions should we track?" / "Add [competitor] to the comparison"
- "Stop tracking that prompt" / "Remove [competitor]"
- "Also track Perplexity" / "Add Canada" / "Track Round Rock too"
- "How do we show up more in AI answers?"

## Tools

`get_aeo_report` · `create_aeo` · `manage_aeo_project` · `get_aeo_prompts` · `update_aeo_prompts` · `archive_aeo_prompts` · `restore_aeo_prompts` · `get_aeo_competitors` · `update_aeo_competitors` · `edit_aeo_competitors` · `remove_aeo_competitors` · `get_aeo_settings` · `add_aeo_settings` · `remove_aeo_settings`

## Plan and usage

- The account needs an AI Visibility plan. Without one, every tool fails with `AeoPlanNotFound`. Tell the user and don't retry.
- **Tracking** a Duda site (a project) uses 1 site slot. Pausing frees the slot and keeps the data.
- A **one-time report** uses 1 report from the plan. It works for any domain, on Duda or not.
- Each added or restored **prompt** uses 1 prompt slot. Archiving a prompt frees its slot. A project tracks at most 10 **competitors**.
- Each added **AI engine** (model) or **extra country** (geo) uses a plan slot. A project tracks at most 5 **cities**.
- A manual **refresh** uses 1 of the site's refreshes for this billing cycle. The account's refreshes are shared by all its sites. Talk about refreshes only, never chats.
- `get_aeo_report` with `sections: ['usage']` shows how many manual refreshes are left and the prompt, engine and country slots used. Read it before you add prompts, engines or countries, so you can say what is left.
- On a plan-limit error (`AeoSitesLimitExceeded`, `AeoReportsLimitExceeded`, `AeoModelsLimitExceeded`, `AeoPromptsLimitExceeded`), tell the user the plan has none left. Don't retry.

## Vocabulary

- **Prompt**: a question people ask AI assistants, such as "best dentist in Austin". A project tracks a set of prompts.
- **Visibility**: the share of answers that mention the brand, as a percentage (0 to 100). Show it as "42%".
- **Position**: the brand's average rank in AI answers. Lower is better: 1.8 is just below second place.

## Instructions

### Pick the target

- A domain or URL goes in `domain`. The tool finds the Duda site for it and returns its `site_name`; reuse that `site_name` in later calls.
- A known site alias goes in `site_name`.
- A one-time report id (it starts with `or_`) goes in `report_id`. Call `get_aeo_report` with no target to list the account's one-time reports.

### Read: summary first

1. Start every AI Visibility question with `get_aeo_report`. By default it returns a 30-day summary: the brand's visibility, its rank against up to 4 competitors, the top competitor, and up to 3 prompts at the highest score.
2. Answer from the summary. Ask for more only when the question needs it:
   - More brands side by side: `detail: 'brands'`, or raise `brands`.
   - Per AI engine, or the sources the answers cite: `detail: 'full'`.
   - What to improve: `sections: ['recommendations']`.
   - What an engine actually said for one prompt: `get_aeo_prompts` with `view: 'answers'` and that `prompt_id`. Its `page_stats` cover only the answers in that page, not the whole period; say so when you quote them. Add `detail: 'full'` for the answers, or `include_answer_text: true` for their full text.
   - Another period: `from_date` and `to_date` (`YYYY-MM-DD`). Month over month takes two calls, one per month. A one-time report is read over the last 366 days by default, so an older report still loads.
3. Lead the answer with one sentence (visibility, rank, top competitor), then up to three short points: what is strong, what is weak, one next step.
4. Say "the prompts with the highest score" and "the prompts with the lowest score", not "best" and "worst". A score alone doesn't say that.
5. If the result has `filters_not_applied`, don't present those sections as filtered. If it has `top_only: true`, say the prompt figures cover the top prompts only.

### When there is no data

The result carries a `status` and a `next` hint. Follow the hint:

- `site_in_account: false` (or `duda_site: false`, its old name): the domain isn't a site of this account. Offer a one-time report.
- `NOT_STARTED`: the site has no AI Visibility yet. Ask the user to choose ongoing tracking (1 site slot) or a one-time report (1 report).
- `ACTIVATION_STARTED`: setup takes about 3 to 4 minutes. Tell the user and check again in a later turn with `sections: ['status']`, not in a loop.
- `ACTIVATION_COMPLETED` with no data: the first data run hasn't finished, the dates are before tracking started, or the filters match nothing.
- `DEACTIVATED`: tracking is paused and the data is kept. Offer to resume.
- `ACTIVATION_STALLED`: stop checking and tell the user setup did not finish.
- `UNKNOWN`: the status could not be read. Try again later.
- A one-time report with `ready: false` has no data yet. Tell the user and check again in a later turn.
- A one-time report with `missing_models` is ready. Show it, and say once, briefly, that a few answers from those engines are still coming in. Don't call the report incomplete.

### When to ask first

- **Always ask first** for changes that spend something the user can't get back: starting tracking or a one-time report (`create_aeo`) and a manual refresh. Also ask first for any change you suggest yourself.
- **Always ask first** before removing a country (geo). It deletes that country's prompts for good.
- **Act directly** on a reversible change the user explicitly asked for: adding, archiving or restoring the prompts they named, adding, renaming or removing the competitors they named, adding or removing AI engines and cities, adding a country, pausing tracking, or resuming it. A clear request is the yes.
- If a write result has `not_applied` (or `failed` and `not_applied_settings`), tell the user which changes did not apply. Don't report them as done.

### Start tracking or run a one-time report

1. Call `create_aeo` **without** `create` first. It is a preview and creates nothing. It returns `would_create` and what it uses. If `would_create` is `null`, the site is already tracked or paused; tell the user the `reason` and follow `next`.
2. Tell the user what will be created and what it uses, and ask. Call `create_aeo` again with `create: 'project'` or `create: 'one_time_report'` only after a clear yes.
3. A project needs `country_code`, the site's main market. Ask if you don't know it. `brand_name`, `cities` and `competitors` (up to 5, each with its domain) work for a project too. `models` works for a one-time report only.
4. For a one-time report, the preview may ask for a brand name, a city, the audience country and 2 to 3 competitors with their websites. Ask the user once, say why each helps, and skip what they already gave. If they say to just run it, run it with what you have.
5. If the user asks for a one-time report, make a one-time report, even for a site that is already tracked. A one-time report by `site_name` needs a site with a custom domain; if it has none, ask the user for the domain to analyse.

### Change tracking

Read the status first with `get_aeo_report` `sections: ['status']`.

- **Pause** (`manage_aeo_project`, `action: 'pause'`): stops tracking, keeps the data, frees the site slot.
- **Resume** (`action: 'resume'`): uses 1 site slot.
- **Refresh** (`action: 'refresh'`): read `get_aeo_report` `sections: ['usage']` first, tell the user how many refreshes are left, then ask.
- A change on a paused project is saved but takes effect only after tracking resumes. The result has `tracking: 'paused'`. Tell the user, and offer to resume.
- **Never refresh after a brand name change.** A new brand name re-scores the data already collected, so the numbers update without a refresh.
- **Never suggest changing the brand name**, with a tool or in the AI Visibility dashboard. If mentions look missing because AI answers spell the brand differently, tell the user what the answers say. Don't propose a rename.

### Prompts and competitors

- To see what is tracked: `get_aeo_prompts` (`view: 'list'`) and `get_aeo_competitors`.
- To suggest new prompts: `get_aeo_prompts` with `view: 'suggestions'`, then let the user pick.
- To add prompts: `update_aeo_prompts` with `prompts`. Each one uses a prompt slot. `country_code` is optional; the default is the project's main market. Add the prompts the user named directly; confirm a list you suggested first.
- To stop tracking prompts: `archive_aeo_prompts` with `prompt_ids` (up to 25). The data is kept and the slots are freed.
- To track archived prompts again: `restore_aeo_prompts` with `prompt_ids`. Find archived ids with `get_aeo_prompts` `view: 'list'` and `archived: true`. Each restored prompt uses a prompt slot.
- To add a competitor: `update_aeo_competitors` with the brand `name` and its `competitor_domain`. Ask for a missing domain; don't guess it. At 10 competitors, ask the user which one to remove first.
- To rename a competitor or change its domain: `edit_aeo_competitors` with its `brand_id` from `get_aeo_competitors`, and `name`, `competitor_domain` or both.
- To stop comparing against a competitor: `remove_aeo_competitors` with its `brand_id`. Its past data is kept. Content suggestions need at least one competitor with a domain, so say so before you remove the last one.
- The site's own brand cannot be changed or removed with these tools.
- A changed competitor returns a 409 error for about a minute. Wait, then try again in a later turn.

### AI engines, countries and cities

- To see them: `get_aeo_settings`. It returns `models` (AI engines), `geos` (extra countries) and `cities`.
- To change them: `add_aeo_settings` or `remove_aeo_settings` with `models`, `geos` or `cities`, each a list such as `['PERPLEXITY']`. Values you don't list stay as they are. To swap an engine, remove the old one first, then add the new one, so the plan's engine limit is not hit. If it is the only engine, add the new one first.
- AI engines: `CHAT_GPT`, `GEMINI`, `GOOGLE_AI_OVERVIEW`, `GOOGLE_AI_MODE`, `PERPLEXITY`, `MICROSOFT_COPILOT`. At least one must stay tracked. A new engine uses a plan slot and answers every tracked prompt.
- Countries are 2-letter ISO codes, such as `CA`. A new country uses a plan slot and copies the prompts of the main market. Removing a country deletes its prompts for good, so ask first.
- At most 5 cities. To add more, remove some first.
- The tools apply countries last. If a later change fails after an earlier one was saved, the result names it in `failed` and lists the settings it did not change in `not_applied_settings`.

### Improve visibility

1. Read `sections: ['recommendations']`. On-site recommendations need the site's content-suggestions permission and at least one competitor with a domain; if `on_site_unavailable` is set, say what is missing.
2. Show up to 3 recommendations, the most specific first.
3. For a change to the site's own content, offer to make it with the page or blog tools, and ask before you edit.

### Common flows

- **Monthly client report:** `get_aeo_report` for last month and the month before (two calls with `from_date` and `to_date`), then compare visibility, rank and the top competitor. For next steps, make a separate call with `sections: ['recommendations']`. Adding it to a summary call replaces the summary.
- **Prospect audit:** `create_aeo` preview for the prospect's domain, collect the report inputs once, create the one-time report after a yes, then read it with `get_aeo_report` and its `report_id` when it is ready.
