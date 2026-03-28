---
name: codex-zh-site
description: Build and maintain a Chinese reading version of the Codex documentation site. Use when working in this repository on doc crawling, extraction, translation, glossary enforcement, incremental sync, or static-site generation for the Codex Chinese site.
---

# Codex Zh Site

This repository exists to build a Chinese reading experience for the Codex docs while keeping tight links back to the official source pages.

## Project goal

- Crawl selected Codex documentation pages from `https://developers.openai.com/codex`
- Normalize the source content into maintainable Markdown or MDX
- Translate the content into Chinese with stable terminology rules
- Preserve code blocks, commands, links, and source attribution
- Generate a browsable Chinese documentation site for private or internal use

## Working rules

- Treat the official English docs as the source of truth
- Keep `source_url`, update time, and source revision metadata when available
- Do not translate code, CLI commands, environment variables, API field names, or URLs
- Translate by section or paragraph, not by full page in one pass
- Prefer incremental updates over full-site regeneration
- Flag legal or redistribution concerns before proposing public mirroring

## Default workflow

1. Discover the target pages and build a page manifest
2. Fetch and extract the main article content
3. Convert the content into clean Markdown or MDX
4. Apply glossary rules before and during translation
5. Translate into Chinese while preserving technical fidelity
6. Validate links, code fences, tables, and frontmatter
7. Build or refresh the local static documentation site

## Repository guidance

- Put crawler and transform scripts under `scripts/`
- Put terminology and translation policies under `references/`
- Put site templates or theme assets under `assets/`
- Keep the output deterministic enough for incremental sync and diffs

## When using this skill

- Read [AGENTS.md](../../../AGENTS.md) first for repository-level constraints
- If the task is about official OpenAI documentation details, also use the preinstalled `openai-docs` skill for source verification
- If a page cannot be safely mirrored, prefer summary, excerpting, or internal-only output
