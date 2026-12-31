# NOVA Group HRMS — Standalone Website

A real, standalone website version of Ahlam's **NOVA Group Enterprise HRMS**
training system, ready to publish on **GitHub Pages**. No build step, no
server, no database: one `index.html` file.

> 🏢 **Fictional training company.** All 500 employees, salaries, cases and
> figures are invented and generated in the browser. GOSI / WPS (Mudad) /
> Qiwa / Nitaqat figures are **labelled simulations only** — there is no real
> connection to any government system. Do not enter real personal data.

## What's inside

- **31 modules in 8 groups** — grouped sidebar with search, ★ favorites,
  recent chips, badges, collapsible groups, mobile drawer.
- **Light calm blue/sky professional theme**, Arabic/English toggle with
  full RTL/LTR, GSAP animations (CDN) respecting `prefers-reduced-motion`.
- **Seeded fictional data**: 500 employees (deterministic seed, ~63%
  Saudization), 8 departments, 35 job titles, leaves, tasks, candidates,
  tickets, documents.
- **Working interactions, saved in your browser (localStorage)**:
  HR Work Inbox (add/complete tasks), employee search/filter/add + CSV
  export, leave approve/reject (deducts annual balance), attendance
  marking, recruitment pipeline advance (hiring creates the employee),
  payroll run simulation, service-desk resolve, AI summary → task,
  simulation event → tasks, automation rules → deduplicated tasks,
  EOSB training calculator, role switcher with salary masking, audit log
  in Privacy Center, data reset in Settings.
- **Charts**: department headcount bars, Saudization donut, 12-month
  headcount line, salary distribution, Nine-Box grid — values labelled,
  not colour-only.

## Honest simplifications vs the Muse version

The Muse Space remains the full system (server RBAC, 80 actions, deep
workflow/payroll/GOSI rules engine, portfolio documents generated from live
data, executive report publishing). This site version keeps every module
visible and the core daily interactions genuinely working, but some modules
(workflow, GOSI rules, finance journals, portfolio documents, ER cases) are
faithful summary views rather than full editors. Data lives only in the
visitor's browser — each visitor gets their own copy; nothing is shared or
sent anywhere.

## Run locally

```bash
cd nova-hrms-site
python3 -m http.server 8000
# open http://localhost:8000
```

(Opening `index.html` directly also works; GSAP loads from CDN, and the
site still works without it.)

## Deploy to GitHub Pages

1. Create a new **public** repository on GitHub, e.g. `nova-hrms`.
2. Upload `index.html` and this `README.md` to the repository root
   (GitHub web UI: **Add file → Upload files**, or `git push`).
3. In the repo: **Settings → Pages → Build and deployment**:
   Source = **Deploy from a branch**, Branch = `main`, Folder = `/ (root)`.
4. Wait ~1 minute. Your site is live at
   `https://<your-username>.github.io/nova-hrms/`
5. Share that link anywhere — it works on phones and desktops, in Arabic
   and English.

To update later, replace `index.html` in the repo; Pages redeploys
automatically.

## Privacy note

Because the data is fictional and stored only in each visitor's browser,
publishing is safe. Never replace the seed data with real employee records
on a public page.
