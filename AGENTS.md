# AGENTS.md — gabrieldinizgradus.github.io

Rules for any AI agent (Claude or otherwise) working in this folder. This folder becomes
Gabriel Diniz's public personal website on GitHub Pages: everything committed here is
public, indexed and cached, even if it is deleted later. When in doubt, ask first.

- **Owner:** Gabriel Alves da Silva Diniz
- **GitHub:** [GabrielDinizGradus](https://github.com/GabrielDinizGradus) → site at `https://gabrieldinizgradus.github.io`
- **LinkedIn:** [linkedin.com/in/gasdiniz](https://www.linkedin.com/in/gasdiniz/)
- **Source of truth for content:** `Resume_GASD_v7.pdf` (local only, see below)
- **Approved photo:** `FotoPerfil.jpg` (Gabriel asked for it on the site on 2026-11-04;
  checked: no EXIF/GPS metadata). The page uses `FotoPerfil-site.jpg`, the same photo
  with 20px of the wall background repeated above the head so the round crop leaves a
  small gap over the hair. Strip metadata from any new image before adding it.
- **Gabriel's updates beyond the CV (2026-11-04):** Spanish is *Advanced* and listed
  before German; the whisky collection is *45 bottles*. These override the PDF.
- **Typo fixed (2026-11-04, Gabriel approved):** TU Darmstadt GPA scale now reads
  "2.60-3.59 = satisfactory" (v7 PDF said "2.60-2.59"). Fixed in `Resume_GASD_v8` too.

---

## 1. Never publish

These never go into any committed file (HTML, Markdown, JSON, metadata, alt text,
comments, commit messages), even if Gabriel's CV contains them:

1. **Home address.** No street, apartment, building or ZIP. City and country only
   (e.g. "New York, USA", "São Paulo, Brazil").
2. **Phone numbers.** None, Brazilian or US.
3. **The CV PDF itself** (`Resume_*.pdf`). It contains the address and phone number.
   It is kept out of git by `.gitignore`. Publish a CV download only if Gabriel asks
   for one and supplies a redacted version.
4. **Client names that the CV does not name.** Gradus and IBM projects are described
   anonymously ("a major sanitation company"). Never add or hint at the real client
   names, and never add figures that are not already in the CV.
5. **Confidential Gradus material:** internal methodologies, templates, tools,
   proposals, deliverables, client data, or anything from a Gradus project folder.
6. **The Gradus logo or anything that looks like an official Gradus page.** The
   site uses the Gradus *colour palette and typography* as a style, nothing else:
   no logo, no "Gradus" branding in the header, no Gradus domain or e-mail.
7. **Secrets:** API keys, tokens, `.env` files, passwords, or anything from the
   job-board / cv-matcher tooling in the parent folder.
8. **Other people's data:** names, CVs or contact details of classmates, colleagues,
   interviewers or anyone else (the `Downloads` folder has other people's CVs; never
   use them).
9. **Invented content.** No made-up titles, metrics, testimonials, links or
   achievements. Every fact on the site must be traceable to the CV or to something
   Gabriel said in chat.

## 2. Ask Gabriel first

Ask in chat and wait for a clear yes before:

- **Any `git push`**, creating the GitHub repository, enabling or changing GitHub
  Pages, or changing any repository setting. *Nothing is pushed until Gabriel says so.*
- Making a git commit (local commits included), unless he asked for it in that request.
- Adding **any new personal information** not already on the site: personal e-mail
  changes, photos, date of birth, nationality / visa status, salary, a CV download.
- Adding **third-party code or services**: analytics, trackers, cookies, comment
  widgets, forms that send data anywhere, embeds, CDNs other than Google Fonts.
- Changing the **section order** (it mirrors the CV) or removing CV content.
- Changing facts or wording from the CV beyond formatting, including fixing what
  looks like a typo in it: flag the typo to Gabriel, don't silently change it.
- Deleting or overwriting any file in this folder.

Doesn't need asking: layout and style tweaks inside these rules, accessibility and
performance fixes, and local previews in the browser.

## 3. Style

**Visual identity: dark navy, Gradus blues, understated.** Gabriel asked (2026-11-04)
for a darker, smarter look with no orange and a less rounded font.

| Token | Hex | Use |
|---|---|---|
| Page background | `#060D1A` | Default (dark) theme |
| Surfaces | `#0C1829` / `#112038` | Cards / inner cards |
| Navy (Gradus dk1) | `#002060` | Light-mode headings, top bar in light mode |
| Brand blue (Gradus) | `#296DB7` | Primary button, accents |
| Light blue | `#6AA5EC` | Links, active nav, small highlights on dark |
| Grey-blue (Gradus lt2) | `#9DB1CF` | Muted text, hairlines |

- **No orange/amber.** Accents are blue only.
- **Fonts:** *Source Serif 4* (600) for the name, section and card titles; *Inter* for
  body and UI. Never Nunito or other rounded fonts.
- **Default theme is dark**, with a light-mode toggle (navy/blue, still no orange).
- **Cards:** dark surface, 1px hairline border, faint blue top hairline, soft shadow.
  Hairlines and whitespace over heavy fills.
- **No stat/KPI tiles in the hero** (Gabriel removed them).
- **Tone:** professional, concise, English, third-person-free (no "Gabriel is a
  passionate…" copy). Numbers in the CV's format (`BRL 360 MM/year`).
- **Structure:** *Professional Experience → Education → Additional Information*
  (Gabriel moved Experience first on 2026-11-04; the PDF has Education first).
- **Pages:** `index.html` (profile) and `portfolio.html` (added 2026-11-27 at Gabriel's
  request). Both share `assets/site.css`; page-only styles stay in that page's `<style>`.
  The top menu has four items: the three profile sections plus *Portfolio*.
- **Portfolio content:** one card per project in the CV, using only what the CV says,
  split into Context / Approach / Results / My role / Tools. Clients stay anonymous
  exactly as the CV words them; no new numbers (not even derived ones like % of
  baseline); a *Tools* row only when the CV names the tool. Each card has an `id` that
  works as a deep link (`portfolio.html#rail-zbb`). Navigation is a sticky top bar with scroll-spy plus
  quick-jump tiles; it must work with the keyboard and on a phone (no horizontal page
  scroll, 16px side gutter).
- **Light and dark mode:** colours are CSS variables on `:root` (dark) with a light set
  under `[data-theme="light"]`, switched by the toggle.
- **Tech:** plain static HTML + CSS + a little vanilla JS. No frameworks, no build
  step, no external scripts. Must open straight from disk and on GitHub Pages.
- **Accessibility:** semantic landmarks, one `h1`, visible focus states, alt text,
  WCAG AA contrast in both themes, `prefers-reduced-motion` respected.
