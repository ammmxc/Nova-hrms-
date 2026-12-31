# NOVA Group HRMS

**Enterprise Human Resources Management System for NOVA Group** — daily HR
operations, approvals, payroll, recruitment, attendance, leave, performance
and analytics in one system, in Arabic and English.

> **بيانات افتراضية للتدريب والمحاكاة / Fictional training & simulation
> data:** NOVA Group, its employees and all figures are fictional. The site
> keeps a full operational HR workflow for practice and portfolio use; it is
> not a real company's system and must not hold real employee records.

> **Integration status:** the system is not connected to GOSI / WPS (Mudad) /
> Qiwa / Nitaqat. Figures related to those services are internal estimates
> only and must be verified in the official portals.

## What's inside

- **31 modules in 8 groups** — grouped sidebar with search, ★ favorites,
  recent chips, badges, collapsible groups, mobile drawer.
- **Light calm blue/sky professional theme**, Arabic/English toggle with
  full RTL/LTR, GSAP animations respecting `prefers-reduced-motion`.
- **Company structure**: 500 employees, ~63% Saudization (internal
  estimate), 8 departments, 35 job titles, leaves, tasks, candidates,
  tickets, documents.
- **Daily operations**: HR Work Inbox (add/complete tasks), employee
  search/filter/add + CSV export, leave approve/reject (deducts annual
  balance), attendance marking, recruitment pipeline (hiring creates the
  employee record), payroll runs, service-desk resolution, AI summaries
  with sources, scenario planning, automation rules, end-of-service
  calculator (Labor Law Arts. 84–88), role-based salary masking, audit
  log in the Privacy Center.
- **Charts**: department headcount, Saudization, 12-month headcount,
  salary distribution, Nine-Box grid — values labelled, not colour-only.

## Run locally

```bash
cd nova-hrms-site
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a new **public** repository on GitHub, e.g. `nova-hrms`.
2. Upload `index.html` and this `README.md` to the repository root.
3. **Settings → Pages**: Source = Deploy from a branch, Branch = `main`,
   Folder = `/ (root)`.
4. The site goes live at `https://<your-username>.github.io/nova-hrms/`

To update later, replace `index.html` in the repo; Pages redeploys
automatically.

## Privacy

Fictional training & simulation data is stored in the browser on the user's
device. Do not enter or publish real employee personal, salary or case
records on this public page; the role switcher is a practice control, not
authenticated access control.
