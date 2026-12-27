# cv

LaTeX source and PDF for my resume. One general version, plus tailored versions by company and role.

```
general/
  TusharKhanna_Resume.tex
  TusharKhanna_Resume.pdf
companies/
  <company>/
    <role>/
      TusharKhanna_Resume.tex
      TusharKhanna_Resume.pdf
      job-description.md
```

- `general/` is the base. Every tailored version starts from it.
- Folder names are lowercase with hyphens, for example `companies/acme/backend-engineer/`.
- `job-description.md` holds the posting link, the date and the key requirements in short, not a full copy of the posting.

Build with pdfLaTeX:

```bash
cd general && pdflatex TusharKhanna_Resume.tex
```

Google Drive: https://drive.google.com/file/d/13JBjZ1LEUUA8TBFKQ_rrJKzQm2-5M9gp/view

Overleaf Project: https://www.overleaf.com/project/6a18505fe21d62b643f80e9e
