# Personal academic site — design

Date: 2026-12-22 · Owner: Marco Calamo (GitHub `IlKaiser`) · Target URL: https://ilkaiser.github.io

## Intent

A personal academic website for a third-year PhD candidate (Sapienza, Engineering in Computer Science; LLMs × software architecture / conceptual modeling / Industry 4.0–5.0). Readers: hiring committees and postdoc PIs, collaborators, students of his courses, conference organizers. The site should let them, within one visit, (a) understand who he is and what he works on, (b) find and access every publication, (c) see research projects, industry experience and teaching.

Inspiration: https://iaiamomo.github.io/ (Flavia Monti, same lab). Borrow its information architecture — a top nav with separate pages, profile links row, quiet single-column text-led layout — but not its look.

## Goals

- Multi-page site: **About (home), Publications, Projects, Experience, Teaching**.
- Full publication list (15 papers, from the CV, cross-checked with dblp), not just links out.
- Content lives in `_data/*.yml`; adding a paper/project/course = editing YAML, no HTML.
- Include the **Smart4Gen** industry experience (Jul–Dec 2025), sourced from Gmail.
- Approved palette A ("Sapienza blueprint") used exactly.
- Builds natively on GitHub Pages (no Actions, no plugins outside the Pages whitelist).

## Non-goals

- No blog, no dark mode (v1), no analytics, no comments, no contact form.
- No auto-sync from Google Scholar (Scholar has no API; manual YAML is the source of truth).
- No CMS / no JS framework.

## Anti-goals (failure even if it works)

- Looking like an al-folio/academicpages clone or a generic AI template (cream bg + terracotta, card grids with shadows, ALL-CAPS eyebrows, `→` on every link).
- Publishing anything private from Gmail: compensation, contract type details, invoices, internal disputes, colleagues' emails, credentials.
- Overclaiming: no metrics or roles not supported by CV/emails.

## Constraints

- GitHub Pages user site: repo `IlKaiser/IlKaiser.github.io`, branch `main`, root. Jekyll as built by the `github-pages` gem.
- Must be accessible: WCAG AA contrast (palette already verified), keyboard focus visible, `prefers-reduced-motion` respected, responsive to 360 px.
- Repo will be public → no secrets, no personal phone/address. Email shown: institutional `calamo@diag.uniroma1.it` (from CV/signature), lightly obfuscated is not needed.

## Approaches considered

1. **Jekyll, no theme, YAML data files** — chosen. Native Pages build, data-driven lists, full control of design. Cost: local preview needs Ruby.
2. Plain HTML/CSS — zero deps but manual duplication of header/footer and hand-edited publication HTML; drifts over time.
3. al-folio / academic theme — features for free but heavy and templated; fighting its styles to apply the palette; works against a distinctive identity.

User picked 1.

## Decided by the user

- Palette A, exact values:
  | Token | Hex | Use |
  |---|---|---|
  | `--travertine` | `#F1F3F2` | page background |
  | `--ink` | `#18212E` | body text |
  | `--amaranth` | `#822433` | single accent: venue labels, own name in author lists, "new" badge, active nav |
  | `--blueprint` | `#2C5A8C` | links |
  | `--graphite` | `#5B6470` | secondary text |
  | `--rule` | `#CDD3D6` | dividers/borders |
- Stack: Jekyll + `_data` YAML.
- Page set modeled on the inspiration site, with a full publication list.

## Design direction (builder's starting point)

- Type: **Fraunces** (display, name + page titles, 600) + **IBM Plex Sans** (body/UI, 400/500), self-host or Google Fonts with `display=swap`. Body 17–18 px, line length ≤ 75ch.
- Layout: left-aligned single column, max ~760 px content; header = name left, nav right; hairline `--rule` dividers between entries (not cards, no shadows).
- The one memorable element: the home hero — large Fraunces name with a thin "blueprint" construction-line motif (a faint grid / dimension-line drawn in `--rule` + `--blueprint`, SVG, static) that nods to software architecture diagrams. Everything else stays quiet.
- Publications: grouped by year (desc). Each entry: venue short label in amaranth (left column), title, authors with "M. Calamo" highlighted, and links (Paper / Code / BibTeX where available). Type filter chips (Journal · Conference · Workshop · Book chapter) are optional, JS-light.
- Footer: profile links (Email, Google Scholar, ORCID, dblp, GitHub, LinkedIn) + © year.

## Content map

- **About**: photo, name, "PhD candidate in Engineering in Computer Science, Sapienza University of Rome", short bio from CV research-interests paragraph, research topics, news list (e.g., CAiSE 2026 LLM-SOA keynote, MODELS 2026 submission, IEEE Software 2026 paper, Adjunct Professor at San Raffaele 2025/26), contacts.
- **Publications**: 15 entries from CV (2023–2026). Links: DOI/publisher where findable, code links for text2uml, ArchiLLM, ARTHUR, Cicero.
- **Projects**: Ongoing — GAINAfrica (Jan 2026–). ARTHUR is a research paper (arXiv:2609.35281), listed under Publications, not Projects. Past — MICS Spoke 8 (Nov 2024–Jun 2026), Electrospindle 4.0 (Oct 2022–Mar 2026), TopKontrol (2019–2026), Giustizia Agile (Nov 2022–Oct 2023), AI for HVAC design (Smart4Gen). Fields: role, period, funding/partner, short description, link.
- **Experience**: reverse chronological —
  - Smart4Gen, Rome — AI research collaborator, Jul 2025 – Dec 2025. Applied research collaboration with Sapienza DIAG on AI-assisted HVAC design (hydraulic flow algorithm, simulation and validation service). Partner names, internal codenames and infrastructure deliberately omitted.
  - KU Leuven (LIRIS, Prof. Monique Snoeck) — Voluntary Research Fellow Jan 2025–Dec 2026; visits Jan–Apr 2025 and Jan–Apr 2026.
  - Sapienza — PhD (Nov 2023–Jan 2027); research scholarship Giustizia Agile (2022–23); research contract TopKontrol (2020–21).
  - Education: MSc Eng. CS 110 cum laude (2020–22, thesis on Industry 4.0 smart die-cutters), BSc 110/110 (2017–20).
  - Talks: Keynote "Design of Microservice-based Systems with LLMs", LLM-SOA @ CAiSE 2026, Verona (with M. Mecella, F. Monti).
- **Teaching**: by academic year (desc) — 2025/26 Adjunct Professor, *Intelligenza Artificiale per la Ricerca Scientifica*, Università San Raffaele; 2025/26 seminars *Progettazione del Software* (Sapienza); 2024/25 seminars *Basi di Dati* (Sapienza); 2023/24 seminars *Laboratory of Advanced Programming* (Sapienza); 2023/24 Contract professor, OOP, ITS Lazio Digital.

## File structure

```
_config.yml           # title, url, author links, exclude: [docs, README.md, Gemfile*]
Gemfile               # github-pages gem (local preview only)
_layouts/default.html
_includes/{head,header,footer,pub-entry}.html
_data/{profile,publications,projects,experience,teaching,news}.yml
assets/css/main.css   # palette tokens as CSS custom properties
assets/img/profile.jpg
assets/img/favicon.svg
index.md  publications.md  projects.md  experience.md  teaching.md
404.html
```

## Left to the builder

- Exact type scale, spacing, the SVG hero motif, favicon.
- Resolving DOIs/links for each paper (dblp/publisher); omit a link rather than guess.
- BibTeX: generate per-entry in YAML or link to dblp's BibTeX.
- Whether to include the optional publication type filter.

## Pending from user (blocking only the affected fields)

- Google Scholar profile URL; confirm ORCID `0009-0006-2602-9604`; LinkedIn URL; profile photo.
- Official Smart4Gen job title (default: "AI Research Collaborator").
- Permission to create the public repo `IlKaiser/IlKaiser.github.io` and push.

## Decisions made after the builder check (2026-12-22)

- Smart4Gen described generically (no partner, codename, release or infrastructure names) in case of confidentiality obligations.
- Publications: 16, not 15. Crossref surfaced a 2026 *Software and Systems Modeling* article (Calamo, Mecella, Snoeck) missing from the CV. Only published work is listed; the MODELS 2026 ARTHUR submission is not claimed as accepted and has no news item.
- No downloadable CV link until a redacted academic CV exists (the Europass PDF contains personal data).
- Local preview runs in Docker (`ruby:3.3` + `github-pages` gem); the system Ruby 2.6 is too old.
- MODELS 2026 rejected ARTHUR; the arXiv preprint is listed as a preprint, counted separately from peer-reviewed work.
- Colour roles inverted on request: red (amaranth, deep #6A1E30) carries the bands, blue is the accent.
- Redesign (2026-12-22): blueprint theme (grid bands, dimension line, crop marks) replaced by a minimal layout modelled on the Shah Studios portfolio (Awwwards nominee): travertine paper with grain, oversized uppercase name with the portrait set into the line, micro-caps metadata row (coordinates, live Rome clock), label/content rows on hairlines, large footer email. Same palette; colour now limited to dots (journal amaranth, conference blueprint, outlined for workshop/chapter/preprint) and the author highlight. Fonts: Inter Tight + Instrument Serif italic.
