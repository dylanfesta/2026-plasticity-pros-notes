---
name: image-attachments
description: Add figures or supporting documents to the 2026 Biophysical Plasticity Quarto notes using timestamped filenames and ordinary Git storage.
metadata:
  author: Dylan Festa
  version: "1.2"
license: MIT
---

# Attachments for 2026 Biophysical Plasticity

## Workflow

1. Identify the requested source file, usually in `temp/`. If the intended file is ambiguous, ask which one to use.
2. Copy it into `Attachments/` using `YYYYMMDD-HHMMSS-original-filename.ext` with the current local date and time. Preserve the original filename, avoid collisions, and leave the source unchanged.
3. Store the attachment as an ordinary Git file. Do not initialize Git LFS or add LFS filters.
4. Add it to the relevant page: `report.qmd` for the overview or `full-analysis.qmd` for detailed research notes. The shared Quarto configuration enables the image lightbox.
5. Run `quarto render` from the repository root and verify the attachment and link in the rendered page under `_site/`.

## Figures

Use a caption, a unique label, and meaningful alt text:

```markdown
![Figure caption](Attachments/YYYYMMDD-HHMMSS-original-filename.png){#fig-example fig-alt="Description of the figure."}
```

Refer to figures with `@fig-example`. Replace example filenames and labels with actual ones.

## Supporting documents

```markdown
[Supporting document](Attachments/YYYYMMDD-HHMMSS-original-filename.pdf)
```

Keep destination files inside this repository.
