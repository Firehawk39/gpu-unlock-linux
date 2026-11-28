---
name: github-readme-design
description: Create distinctive, owner-authentic GitHub README pages. Avoid generic boilerplate; tailor voice, visuals, narrative, and technical depth to the actual repository and its maintainer.
---

# GitHub README Design Skill

## Core principle

A README is the front door to a specific project owned by a specific person or team. It should feel like it belongs to that repository. Do not default to a generic corporate template or impersonal third-person wording.

## 1. Understand the owner and project

- Inspect repository files, commit history where available, project purpose, actual implementation, and maintainer identity.
- Identify why the maintainer built it, what they personally tried, what worked, what failed, and what remains uncertain.
- Use first person when the repository is a personal engineering project and the owner has supplied first-person context.
- Never invent motivations, personal achievements, test results, collaborators, or claims of authorship.
- Clearly distinguish original work, upstream dependencies, local modifications, and observations.

## 2. Design for this repository, not a template

- Establish a visual direction that reflects the actual project: restrained color, purposeful banner/artwork, and a small number of meaningful links or badges.
- Do not add fake CI, release, coverage, license, or compatibility badges.
- Avoid generic sections such as "Features" or "Project Status" unless they genuinely help the reader.
- Use diagrams and images to explain real hardware, architecture, or outcomes—not as decoration.
- Keep the README's first screen specific and memorable.

## 3. Write with an authentic voice

- Prefer concrete first-person explanations for personal projects: why I built it, what I changed, what I observed, what I learned.
- Avoid repetitive phrases such as "this repository provides", "the author reports", "experimental hardware-specific documentation", and "not independently reproduced" when a natural, precise sentence works better.
- Be candid about uncertainty without making the entire document sound like a legal disclaimer.
- Do not over-market or turn a technical experiment into a product pitch.
- Preserve technical precision and put caveats next to the claims they qualify.

## 4. Structure and presentation

- Lead with project name, a specific one-line description, and owner identity.
- Use a concise motivation/story section before implementation detail.
- Put the real hardware or data at the centre when that is what makes the project distinctive.
- Use tables for compact specifications, code blocks for exact configuration, collapsible details for long logs, and Mermaid only for meaningful flows.
- Keep the top-level README focused; move deep implementation notes into docs.
- Include installation instructions only when the project actually supports them.
- Make all links and heading anchors valid.

## 5. Technical integrity

- Verify commands against real files or exact upstream revisions.
- Separate tested behavior, inferred behavior, and future work.
- Do not claim reproducibility, compatibility, performance, or safety without evidence.
- Do not expose internal task trackers, secrets, private deployment information, or proprietary binaries.
- Never call a documentation-only repository an installable product.
- Do not imply upstream endorsement or a license grant without evidence.

## 6. Final audit

- Does this sound like the actual maintainer wrote it?
- Could this README be pasted into 100 unrelated repositories unchanged? If yes, it is too generic.
- Can a visitor understand the project's motivation and distinctive result in 10 seconds?
- Are visual elements specific and useful?
- Are technical claims and limitations honest?
- Do all commands, links, badges, and diagrams work?
