# 2026 Biophysical Plasticity

> ## 📖 [Read the published research notes online](https://dylanfesta.github.io/2026-plasticity-pros-notes/) ↗️
>
> 🌐 The full notes are published on GitHub Pages and ready to read in your browser.

Dylan Festa's project notebook for biophysical plasticity, written in Markdown and Quarto.

## Render and preview

Install Quarto, then run from this directory:

```sh
quarto render
quarto preview
```

The starter pages contain Markdown only and need no Python, Julia, or R environment. Generated HTML is written to `_site/` and ignored by Git.

## Structure

- `index.qmd`: project home.
- `report.qmd`: research questions, model outline, assumptions, and concise conclusions.
- `full-analysis.qmd`: dated research notes, derivations, and detailed analyses.
- `meeting-reports/`: meeting reports, one page per date.
- `general-notes/papers/`: attached-paper links and a folder per paper with notes.
- `general-notes/papers/tasciotti-2026/`: concise paper notes and the detailed discussion record.
- `_quarto.yml` and `styles.css`: navigation, dark theme, table of contents, and image lightbox.
- `scripts/`: supporting analysis scripts.
- `Attachments/`: figures and supporting documents, stored as ordinary Git files.
- `temp/`: ignored staging area; recreate with `mkdir -p temp` after checkout.
- `AGENTS.md` and `CLAUDE.md`: instructions for coding agents.
- `skills/`: copied Quarto authoring skill and adapted attachment workflow.
- `.github/workflows/publish.yml`: optional GitHub Pages publishing workflow.

## Git setup

This project was copied from a template without its Git history, remote, notes, images, or Git LFS configuration. The setup environment mounts `.git/` read-only, so initialize the repository from a local terminal:

```sh
git init -b main
```

## Attachments

Copy files into `Attachments/` with names such as `YYYYMMDD-HHMMSS-original-filename.ext`, leaving the source unchanged. Use descriptive captions and alt text, and reference them with relative paths. See `skills/image-attachments/SKILL.md` for the workflow.

## Optional publishing

The included workflow renders and deploys the site to GitHub Pages. After pushing this project to its own GitHub repository, enable **GitHub Actions** under **Settings → Pages → Build and deployment**, then run the workflow manually. It does not publish automatically on push.

The template's CC0 license is retained in `LICENSE`.
