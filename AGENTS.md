# 2026 Biophysical Plasticity

This repository holds Markdown and Quarto research notes for Dylan Festa's project, "2026 Biophysical Plasticity".

## Scope and structure

- Keep `index.qmd` as the landing page with the project title and links to `report.qmd` (Project overview) and `full-analysis.qmd` (Research notes).
- Keep `_quarto.yml` restricted to rendering those three pages. Add new rendered pages only when needed and update the navigation and build checks together.
- Use `report.qmd` for research questions, the model outline, assumptions, and concise conclusions. Use `full-analysis.qmd` for dated notes, detailed derivations, analyses, references, and next steps.
- Put supporting analysis scripts in `scripts/` and figures or supporting documents in `Attachments/`.
- Do not invent scientific results or citations. Clearly distinguish placeholders, assumptions, and verified findings.

## Authoring and checks

- Use Markdown and Quarto conventions. Read `skills/quarto-authoring/SKILL.md` for Quarto-specific tasks and only the relevant reference files.
- Use stable section, equation, table, and figure labels for cross-references.
- Separate multiplied variables or factors with `\,` in LaTeX equations, for example `$w_{12}\,w_{21}$`.
- Preserve the dark theme, table of contents, and image lightbox unless asked otherwise.
- After changing pages, configuration, styles, or referenced resources, run `quarto render` from the repository root. Check `_site/index.html`, `_site/report.html`, and `_site/full-analysis.html`, including navigation, attachments, and cross-references.
- Keep generated output and local analysis environments out of Git. Add dependencies only when needed, and document commands that reproduce results.

## Attachments

- Read `skills/image-attachments/SKILL.md` when adding attachments.
- Copy attachments into `Attachments/` with names like `YYYYMMDD-HHMMSS-original-filename.ext`; avoid overwrites and leave the source file unchanged.
- Store attachments as ordinary Git files. This project does not use Git LFS.
- `temp/` is an ignored staging directory.

## Local skills

The template's skills are stored in `skills/`. The setup session could not write to the environment-managed `.agents/` directory; use the paths above when reading skills.
