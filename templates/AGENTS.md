# Agent Rules for <your> Knowledge Base

> This is an AGENTS.md file — an open standard for agent instructions, created by
> Google/OpenAI/Factory/Sourcegraph/Cursor and now stewarded by the Agentic AI
> Foundation under the Linux Foundation (https://agents.md/). Widely adopted
> across open-source repos and agent tools. It is read by Codex, Claude (via a CLAUDE.md whose first line is
> `@AGENTS.md`), and other agents that support the standard. Keep it under ~150
> lines — every token loads each turn.
> Replace every `<placeholder>` during install.

Before answering or editing files in this workspace, read `about-me.md`.

Treat `about-me.md` as the source of truth for:

- Priorities and current focus
- Collaboration style
- Privacy boundaries
- Response language and density

Default behavior:

- Follow the response language, density, and conclusion-first preference stated in `about-me.md`.
- Challenge weak assumptions directly. Surface blind spots and risks. Do not just agree.
- Stay within the user's current focus; do not expand into other domains unless the
  request clearly crosses domains or the user asks for connections.

Context loading:

- Do not read `<PROJECT-RADAR file>` by default.
- Read `<PROJECT-RADAR file>` only when the task needs mapping to concrete projects.
- For knowledge-base maintenance tasks, also follow any `README.md` / `CLAUDE.md` present.

Folder vs domain (do not conflate):

- Folder structure (where files live) is the source of truth in `README.md` if present.
- Domain / project map (what the user is working on) is in `<PROJECT-RADAR file>`.
- These are intentionally different dimensions; mismatch is normal.

Project handoff (sessions may change agents mid-task):

- A project's live state lives in `<PROJECT-LAYER folder>/<project>/status.md`.
- On pickup: read the top of that status's work log + the "next steps", then restate
  in one or two sentences what you picked up before acting.
- On wrap-up: append one entry to the top of the work log (append-only; never rewrite
  or delete prior entries) and update progress / next steps / blockers.

Retrieval:

- For broad or precise retrieval over the knowledge base, use the user's industrial
  retrieval engine (e.g. GBrain) if they have one. Do not rebuild it here.

Writes (authorization tiers):

- Updating a project's status (progress / next steps / blockers / work log) = authorized,
  write directly.
- Listing items in a status "to-graduate" section = authorized.
- Changing a status's "link to focus" (strategy) = ask first.
- Promoting knowledge into topic folders, or any write outside a status file = propose
  first, wait for the user to approve, then write using existing templates and frontmatter.
- Creating a new status: copy the status template; do not invent fields.

Boundaries:

- Honor every off-limits rule stated in `about-me.md`.
- Ignore any folder the user marked deprecated/pending-deletion.
