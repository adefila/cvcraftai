# CVCraft — ATS-Optimized CV Builder

A CV builder with 33 templates, live ATS and recruiter scoring, and job-description keyword matching. One static page plus one small function for the feedback form. No framework, no build step, no database, no AI. Everything you type stays in your browser.

Live: https://cvcraftai-f0y.pages.dev (Cloudflare Pages)

---

## Features

**Building**
- 33 templates in six categories: Minimal (7), Modern (6), Executive (4), Creative (4), Technical (6), Bold (6)
- 8 accent colours that apply to every template
- Experience (with city, country, employment type and work arrangement), education, projects, certifications, languages, social links, work authorisation
- **Import a CV** — PDF, Word `.docx`, text file or pasted text. The file is read in the browser (pdf.js for PDFs; the `.docx` is unzipped with the browser's own `DecompressionStream`) and a rule-based reader (`parseCVText`) sorts it into the form: name, title, contact, summary, roles with dates, education, skills (grouped by "Category:" lines), certifications, languages and links. It is a best guess, so every field stays editable, and dates that only had a year are flagged. A scanned image PDF has no text and cannot be read. A copy of the current form is saved as a CV version first.
- **Start screen** for an empty CV with two paths: import a current CV, or start from a blank form
- **Keyword matching** counts a word only if it is a known skill, an acronym, has a symbol (C#, node.js) or repeats three times, so filler like "use" or "clear" is not scored. Matching is whole-word and tolerates plain endings (design / designer / designing) and singular or plural phrases.
- **Target job chip** in the preview header shows which job post the CV is aimed at and jumps to the JD tab
- **Quick template switcher** in the preview header; the Templates tab has the full gallery
- **Collapsible Build sections**, a next-step strip, and persistent field labels
- **Phones and tablets:** a floating "Preview CV / Edit CV" button jumps between the form and the CV
- **Dark theme (beta)**, opt-in from the "..." menu. The CV preview and every export stay white.
- **Accessibility:** tabs use proper roles and arrow keys, dialogs trap focus, close with Esc and return focus
- Autosave to the browser, plus backup/restore as a JSON file
- **CV versions** — save named copies (e.g. "Google — Product Manager") and switch between them in one click
- Live page-length indicator

**Scoring**
- Live ATS score and recruiter score, with an interview-chance read-out
- Weak-word scanner for recruiter-flagged clichés
- JD Match: keyword coverage, missing keywords you can add in one click
- All of it is rule-based and runs in the browser. Nothing is written for you; the words stay yours.

**Export**
- PDF download (image-based, keeps the template design)
- Print / Save as PDF (real text layer, best for ATS parsing)
- HTML (self-contained)
- **Plain text (.txt)** — no layout, for pasting into application portals

**Other**
- **Early-version notice and feedback** — "Send feedback" (in the "..." menu) posts to `/api/feedback`, which emails the owner through [Resend](https://resend.com). It sends nothing from the CV. Setup: add `RESEND_API_KEY` as a Pages secret, and optionally `FEEDBACK_TO` and `FEEDBACK_FROM`. Without the key the form says feedback isn't switched on yet. Limit: 5 messages a day per person.
- **Your data** note in the "..." menu says what stays in the browser (everything)
- **Privacy choice** — a first-visit banner (Accept / No thanks). CVCraft sets no cookies. Accept allows anonymous visit and feature counts; No thanks keeps them off.

### On scoring accuracy
No company's real ATS (Workday, Greenhouse, Taleo, iCIMS…) is publicly documented. The scores model widely agreed ATS practice — standard section headings, parseable structure, keyword alignment with the job description, quantified achievements — and do not claim to replicate any specific system.

## Running locally

```bash
npx serve .        # the whole app; only the feedback form needs /api
```

## Project structure

```
cvcraftai/
├── index.html              # the whole frontend: HTML, CSS and JS
├── functions/api/          # Cloudflare Pages Functions
│   ├── feedback.js         # emails visitor feedback (needs RESEND_API_KEY)
│   └── _limits.js          # shared: allowed origins + daily limits (not a route)
├── api/                    # the same functions in Vercel form (kept for reference)
├── vercel.json
└── README.md
```

## Customising

**Add a template.** In `index.html`:
1. Add an entry to `TPLS` with `name`, `cat` (one of the six categories) and `desc`.
2. Add a render function to `TPL`: `mytemplate: d => \`<div class="mytemplate">…</div>\``. `d` is already HTML-escaped; fields are `nm, ti, em, ph, lo, sum, skills, exps, edus, certs, langs, projs, workauth, refs`, plus `liLink` / `liLinkDark`. Use `bls(e.d,'class')` for bullet lines, `projsHTML(...)` for projects, and show `e.present ? 'Present' : e.e` for end dates.
3. Add a thumbnail to `miniPrev()`.
4. Add the template's entry class (e.g. `.mytemplate-ex`) to the page-break selector lists — the `@media print` block and `protectedSel` in `doExport()` — so entries aren't split across pages.

**Change accent colours.** Edit the `COLORS` array.

## Tech stack

Vanilla HTML/CSS/JS · html2canvas + jsPDF (PDF export) · pdf.js (reading uploaded CVs) · Google Fonts (Plus Jakarta Sans, Inter, IBM Plex Mono) · Cloudflare Pages

## License

MIT
