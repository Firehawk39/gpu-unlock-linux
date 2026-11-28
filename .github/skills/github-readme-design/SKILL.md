---
name: github-readme-design
description: Design and audit polished GitHub README.md files with accurate technical content, clear visual hierarchy, and verified onboarding instructions.
---

# GitHub README Design Skill

Use this skill when creating, rewriting, or auditing a repository README.

## Workflow

1. Inspect the repository tree, source, manifests, docs, CI, license, and release state before writing.
2. Identify the actual project type and audience. Separate implemented features, author-reported results, assumptions, and untested plans.
3. Lead with a clear title, one-sentence purpose, and honest status. Add only meaningful badges with real targets.
4. Add a short contents list for long READMEs. Explain scope, architecture, prerequisites, setup, verification, limitations, attribution, and licensing as appropriate.
5. Use GitHub-native Markdown, restrained HTML, tables, syntax-highlighted code fences, Mermaid diagrams, and collapsible details only where they improve scanning.
6. Verify every command against the repository or exact upstream revision. Never invent scripts, releases, compatibility, benchmark results, badges, or install steps.
7. Keep internal task lists and incomplete project-management checklists out of public landing pages.
8. Audit links, heading anchors, placeholders, stale names, unsupported claims, private information, and proprietary assets before committing.

## Design rules

- Strong hierarchy, short paragraphs, consistent headings, and deliberate whitespace.
- Prefer a compact visual identity over giant decorative banners.
- Use 3–6 high-signal badges at most; omit badges when no real status endpoint exists.
- Use Mermaid only when it explains a real flow or architecture.
- Keep critical warnings visible; do not hide them in details sections.
- Mark hardware-specific observations as author-reported unless independently reproduced.
- Do not describe documentation-only repositories as installable software.
- Distinguish upstream code, local integration, generated assets, and proprietary dependencies.
- Do not claim an upstream fork or endorsement without evidence.

## Recommended structure

1. Project title and concise pitch
2. Status and scope
3. Contents
4. Overview and boundaries
5. Architecture
6. Tested environment
7. Setup/integration instructions
8. Verification and results
9. Limitations and recovery
10. Attribution and licensing

Adapt this structure; do not add empty sections just to match it.

## Acceptance checks

- A visitor understands the project's purpose quickly.
- Commands are real, safe, and version-aware.
- Evidence and limitations appear next to the claims they qualify.
- Links and anchors work.
- No private deployment details, secrets, proprietary binaries, or internal TODO lists are exposed.
- The rendered page is scannable on desktop and mobile.

## Reference

Original workflow written for this repository, informed by the public create-readme skill:
https://github.com/nawawwow/skills/tree/main/skills/create-readme
