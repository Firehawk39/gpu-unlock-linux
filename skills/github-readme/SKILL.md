---
name: github-readme
description: Create, redesign, improve, or audit GitHub repository README.md files. Use when a user asks for a GitHub README, README styling, structure, clarity, examples, badges, or documentation quality. Do not use for full documentation sites or broad code refactoring unrelated to README content.
license: MIT
---

# GitHub README design skill

This skill is adapted from the open-source **good-readme** skill by [adewale/good-readme](https://github.com/adewale/good-readme), licensed under the MIT License. The adaptation is tailored for GitHub repositories and source-grounded technical documentation.

## Objective

Design a README that lets a first-time visitor understand the project, judge whether it is relevant, and find a safe path to try or contribute to it. Prioritize accuracy and scanability over decoration.

## Workflow

### 1. Inspect before writing

- Read the existing README completely.
- Inspect the repository tree, source files, manifests, build configuration, tests, and existing documentation.
- Identify the project type, audience, supported platforms, prerequisites, real entry points, and actual commands.
- Verify every command, configuration key, path, API, and compatibility statement against repository evidence.
- Separate facts verified from source, user-reported observations, assumptions, and work not yet tested.
- Never invent features, badges, versions, downloads, CI status, compatibility, performance results, or license claims.

### 2. Design the first screen

The first screen should contain:

1. A concise project title.
2. A specific one-sentence description.
3. A short statement of the problem solved or use case.
4. A small set of factual status indicators only when useful.

Do not add a logo, screenshot, animated demo, or badge merely for decoration. Only reference assets that exist and render correctly. Do not use a table of contents for a short README.

### 3. Choose sections for the actual project

Use only relevant sections. A technical project may need:

- Overview / purpose
- Key capabilities or design constraints
- Requirements
- Installation or setup
- Quick start / usage
- Configuration
- Verification / expected output
- Troubleshooting
- Limitations and compatibility
- Security and data handling
- Contributing
- License and attribution
- Links to deeper documentation

Put the most useful path before background detail. Link to files under `docs/` rather than duplicating long explanations.

### 4. Make examples trustworthy

- Prefer complete, copy-pasteable examples.
- Use fenced code blocks with language identifiers.
- Mark placeholders clearly and explain what must be replaced.
- Never present pseudocode as a tested command.
- Explain required privileges and destructive effects.
- For system-level changes, document backups, rollback, and recovery access.
- If an example cannot be executed or verified, label it as untested or illustrative.

### 5. Format for GitHub

- Use a single H1 title and logically nested headings.
- Keep paragraphs short and use tables only when they improve comparison or scanning.
- Use relative links for repository files.
- Use GitHub-flavored Markdown supported by the renderer.
- Keep badges minimal and only include objective, currently valid facts.
- Do not use emoji-heavy headings, decorative badge walls, centered HTML layouts, or marketing filler.
- Check heading anchors, relative links, image paths, code fences, and table rendering.

### 6. Audit claims and risks

For each important claim, classify it as one of:

- **Verified:** confirmed from source, tests, logs, or repeatable execution.
- **Reported:** supplied by the project owner but not independently reproduced.
- **Experimental:** known to be incomplete or limited.
- **Unsupported:** lacks evidence; remove it or qualify it.

For hardware, kernel, firmware, driver, or security-sensitive projects, make limitations prominent. Never convert a single successful setup into a universal compatibility claim.

### 7. Final quality check

Before committing:

- Confirm all repository links point to real files.
- Search for stale names, obsolete paths, TODOs, private notes, and internal project checklists.
- Check commands for shell quoting and escaping errors.
- Confirm the README does not expose secrets, local machine paths, private logs, or proprietary binaries.
- Ensure no unsupported badges or license claims were added.
- Summarize what changed and disclose anything that could not be verified.

## Style rules

Write for engineers who want precise instructions. Use direct language, concrete nouns, and explicit caveats. Avoid phrases such as "revolutionary", "seamless", "cutting-edge", "powerful", and "production-ready" unless objectively justified.

A README is public project documentation, not an internal sprint board. Keep unfinished tasks, personal notes, and private validation checklists out of it. If a roadmap is genuinely useful, create a separate `docs/roadmap.md` and link it.

## Source

Adapted from:
- [adewale/good-readme](https://github.com/adewale/good-readme) — MIT License, version 0.1.1.
- [GitHub Flavored Markdown specification](https://github.github.com/gfm/).

This file is a project-local agent skill. It does not install itself into any editor or AI assistant; compatible tools must be configured to load skills from this repository.
