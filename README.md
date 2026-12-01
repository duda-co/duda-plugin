# duda

Create Duda Editor websites and Vibe projects (sites and apps), manage blogs, ecommerce, bookings and collections, run marketing automation and AI search visibility (AEO), and handle client accounts and site access. Connects Claude to the Duda Partner API via the [Duda MCP server](https://developer.duda.co/docs/dudas-mcp).

## Install

- `/plugin marketplace add duda-co/duda-plugin`
- `/plugin install duda@duda`

Or, once listed in the community directory:

- `/plugin install duda@claude-plugins-community`

## What's inside

### Skills
Loaded automatically when relevant to the conversation.

- **`setup`** — connects the Duda connector if it isn't already authorized, and helps locate account/site identifiers.
- **`manage-collections`** — view, create, and update dynamic content collections (Team Members, Menu Items, Service Listings, etc.).
- **`bulk-collections-import`** — load a spreadsheet, CSV, or list of repeated entries into a collection without duplicating rows on a re-run.
- **`content-library`** — update shared/global site content (business info, hours, contact details) from client notes.
- **`blog-workflow`** — draft, edit, publish, unpublish, and delete blog posts; enable a blog on a new site.
- **`client-accounts`** — agency operations: create client accounts, grant/revoke site access, manage permissions, generate SSO/reset links.
- **`qa-editor-site`** — preview, editor and live links for an Editor site, and a QA pass: widths, content, links, forms, accessibility, and search and sharing basics.
- **`migrate-to-vibe`** — move an existing website to a Vibe project: map the pages, rebuild them one at a time, check them against the original, and keep search ranking with a redirect list.
- **`qa-vibe-project`** — preview and editor links and a QA pass for a Vibe project: pages found from the project's route files, checks including speed, and fixes sent to the project's agent in one message.
- **`vibe-projects`** — build and change Vibe projects (websites and apps) with Duda's AI agent: start a new conversation or continue an existing one, answer the agent's questions, read the project's code, read and edit its data tables, view form submissions, and publish.

### Commands
Explicit, user-invoked shortcuts.

- **`/duda:publish`** — publish or unpublish a site.
- **`/duda:update-collection`** — add/update/review collection rows.
- **`/duda:blog`** — draft or publish a blog post.
- **`/duda:vibe-build`** — build a new Vibe project (website or app) from a description.
- **`/duda:vibe-iterate`** — send a change to a Vibe project's agent, in a new or existing conversation, and share the result.

### MCP server
Configured in `.mcp.json`:

- **`duda`** — Streamable HTTP, OAuth 2.0. The URL comes from the plugin's **Duda region** option:
  - `https://mcp.duda.co/mcp` — US (default)
  - `https://mcp.eu.duda.co/mcp` — EU

Pick the region of your Duda account when you install the plugin. Change it later with `/plugin configure duda@duda` (`duda@claude-plugins-community` if you installed from the community directory) or in `/config`, then restart Claude Code and sign in again with `/mcp`. Needs Claude Code v2.1.271 or later.

To use another Duda environment (staging, test), add that environment's MCP server URL as an extra connector, or replace the URL in your project's `.mcp.json`. Site names and IDs are specific to each environment.

## Credits & publishing

- **Credits** — each message sent to a Vibe project's agent (`conversation_send_message`, used by `/duda:vibe-build` and `/duda:vibe-iterate`) spends AI credits from your Duda account.
- **Publishing** — `publish_site` makes the latest changes live to visitors.
- **Plan** — publishing and unpublishing projects through the connector need the Custom plan. On other plans, publish from the Duda platform.

## Fast-follow skills

- `ecommerce` — products, orders, tax/shipping.
- `site-audit` — activity log and stats reporting.

## Releases

Versioning and the changelog are automated with
[release-please](https://github.com/googleapis/release-please). Commit messages
must follow [Conventional Commits](https://www.conventionalcommits.org/)
(`type(scope)?: short description`) — the type decides the bump:

| Commit | Bump |
|---|---|
| `fix: ...` | patch (0.1.0 → 0.1.1) |
| `feat: ...` | minor (0.1.0 → 0.2.0) |
| `feat!: ...` or `BREAKING CHANGE:` in the body | major (0.1.0 → 1.0.0) |
| `docs:` / `refactor:` / `build:` / `revert:` | no bump; listed in the changelog |
| `style:` / `test:` | no bump; hidden from the changelog |

Pushing to `main` opens or updates a **release PR** that accumulates the pending
changes. Nothing ships until that PR is merged — merging it bumps the version in
`.claude-plugin/plugin.json` and `version.txt`, writes `CHANGELOG.md`, tags the
commit, and publishes a GitHub Release.
