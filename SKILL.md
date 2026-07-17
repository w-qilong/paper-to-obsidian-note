---
name: paper-to-obsidian-note
description: Deeply analyze a research paper and turn it into a reviewable Obsidian Flavored Markdown note. Use when a user provides a paper PDF, DOI, paper URL, or manuscript and wants a Chinese or bilingual Obsidian note with a rendered preview, a technical account of any deep-learning model, equations, experiments, and a mandatory approval gate before creating the .md file.
---

# Paper To Obsidian Note

## Overview

Produce source-grounded, connected Obsidian notes for research papers. Use the installed `obsidian-markdown` skill for Obsidian syntax and the applicable artifact skill (for example `pdf`) to read the source.

## Required workflow

1. **Check Obsidian support first.** Look for a locally installed Obsidian Markdown skill. If it is unavailable, tell the user that it is missing, offer installation from [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills), and wait for consent. Do not write the note before this is resolved.
2. **Read deeply.** Extract the full paper and inspect figures, tables, appendices, and supplementary material when available. Distinguish paper evidence from interpretation; never invent architectural or training details missing from the source.
3. **Show the core work first.** Before drafting the note, present a concise Chinese overview covering the problem, central idea, contributions, evidence, and limitations.
4. **Prepare a complete note.** Include bibliographic metadata, clear sections, relevant Obsidian wikilinks, callouts, equations, results, limitations, and source links. Link only to notes likely to exist in the user's vault; use normal Markdown links for external sources.
5. **Render the preview.** Show the complete proposed note as rendered Markdown in the conversation. Do not place it in a fenced code block and do not describe it merely as raw file contents. Ensure headings, tables, callouts, LaTex math, and Mermaid diagrams visibly render.
6. **Obtain explicit approval.** Ask the user to confirm or request edits. Do not create, overwrite, or save any `.md` note until the user explicitly confirms the preview.
7. **Write and verify.** After approval, save the note to the requested Obsidian vault path. Verify frontmatter, links, callouts, math delimiters, and Mermaid syntax. Report the resulting path.

> [!warning] Approval gate
> The preview is a review artifact, not a saved file. Only an explicit user confirmation authorizes note creation.

## Deep-learning model coverage

For every paper that proposes or modifies a deep-learning model, include all source-supported items below:

- **Depth-first method explanation:** Prioritize completeness over brevity. Explain the complete forward path in execution order, including every named stage, branch, feature fusion, normalization, residual path, sampling operation, prediction head, and post-processing step. For each nontrivial operation, give its inputs, outputs, tensor shapes, equation or pseudocode when available, design motivation, and relation to adjacent stages. Do not replace the method section with a high-level summary when the paper provides finer detail.
- **Architecture overview:** trace input, token/feature transforms, backbone, fusion, heads, and outputs. Use a compact Mermaid flowchart only when it clarifies the flow.
- **Tensor-level description:** give shapes and symbols for input, intermediate features, and output. Define notation before using it, for example $x\in\mathbb{R}^{B\times C\times H\times W}$.
- **Core modules:** explain purpose, mechanism, equations, and how each module differs from a baseline.
- **Objective:** state the full loss and every available component, weighting coefficient, supervision target, and any uncertainty or regularization term. Mark unavailable details as “not specified in the provided source.”
- **Training and inference:** report data, sampling, preprocessing, augmentation, optimizer, scheduler, batch size, iterations/epochs, hardware, and post-processing when the paper provides them.
- **Evidence:** summarize quantitative results with units, benchmark protocol, metric direction, and ablations. Do not collapse results that use different test-time assumptions.

## Obsidian note conventions

- Place valid YAML frontmatter first: `title`, `authors`, `year`, `venue`, `doi` or `url`, `tags`, and `status` where known.
- Use `> [!abstract]`, `> [!important]`, `> [!tip]`, or `> [!warning]` only when they improve scanning.
- Use display math blocks for non-trivial equations and `$...$` for short inline notation.
- Use `[[...]]` only for internal-vault concepts; do not create placeholder links merely for decoration.
- Cite the source paper and supplementary/code/documentation with direct external links.
- Keep a clear boundary between paper-reported claims and the note author's interpretation.

## Quality checks

Before saving, check: no unsupported claims; every formula delimiter closes; every table has headers; tags are valid; no external URL is a wikilink; and the preview was rendered rather than fenced.
