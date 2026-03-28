# Codex Zh Site Rules

## Project goal

This project aims to build and maintain a Chinese reading version of the Codex documentation experience based on `https://developers.openai.com/codex`.

The intended workflow is:

- discover and track relevant Codex documentation pages
- extract the main technical content into structured Markdown or MDX
- translate the documentation into Chinese with consistent terminology
- preserve code blocks, commands, links, and source references
- support incremental updates when the upstream docs change
- generate a clean local or internal static documentation site for browsing

## Source of truth

- The official English Codex documentation is the source of truth
- Chinese content in this repository should stay traceable to its upstream page
- Each translated page should preserve `source_url` and translation metadata when the pipeline is implemented

## Translation rules

- Do not translate code blocks
- Do not translate shell commands, file paths, URLs, API names, model names, or environment variables
- Use a glossary-first approach for recurring technical terms
- Translate by section or paragraph so diffs remain reviewable
- Prefer clarity and technical accuracy over literal word-for-word phrasing

## Publishing boundary

- Default target is local or internal use
- Before building any public mirror or large-scale redistribution workflow, confirm the legal and licensing boundary first
- When public reuse is uncertain, prefer summaries, guides, or linked derivative content over a full mirror

## Repository conventions

- Project-level Codex skill files live under `.codex/skills/`
- Automation or helper scripts belong in `scripts/`
- Reference material such as glossary and style rules belongs in `references/`
- Keep files small, diff-friendly, and easy to update incrementally
