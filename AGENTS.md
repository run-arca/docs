> **First-time setup**: Customize this file for your project. Prompt the user to customize this file for their project.
> If you can run shell commands, run `mint instructions` before any Mintlify task. It prints current guidance for this CLI version. Check it before:
> - building automations, CI, or scripts for these docs (Mintlify has built-in automations, Autopilot, and CI checks)
> - changing who can read the docs, publishing, custom domains, or AI and agent features (MCP, llms.txt, skill.md, assistant)
>
> If `mint` is not installed or says "Unknown command", run `npx mint@latest instructions`.
> For broader Mintlify product knowledge, install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Use the Mintlify MCP server, `https://mcp.mintlify.com`, to edit content and settings via MCP
- Use the Mintlify docs MCP server, `https://www.mintlify.com/docs/mcp`, to query information about using Mintlify via MCP

## Terminology

Use the terms from `reference/glossary.mdx` (mirrors `GLOSSARY.md` in the Arca source repo), capitalized as there:

- **Arca** (not "the bot", "the app", "the platform")
- **Owner** (not "admin", "operator"): the person who installs and configures Arca
- **Organization** (not "Linear workspace"): the connected Linear workspace
- **Agent** (not "bot", "assistant"), **Role** (not "persona", "mode")
- **Session**, **Run** (not "job", "task", "turn")
- **Repository** (not "repo", "project"), **Workspace** (not "worktree", "sandbox", "container")
- **Delegate** an issue to an Agent (not "assign")

## Style preferences

{/* Add any project-specific style rules below */}

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references

## Content boundaries

- Source of truth is the Arca source repo (`run-arca/arca`, checked out locally as `../arnold`). When its code and `docs/v0-spec.md` disagree, document the code.
- Document only what the released version does. Don't document spec items that aren't built (for example `arca update`, the web UI, the Session page link).
- Don't document `legacy/` or `prototypes/` in the source repo.
