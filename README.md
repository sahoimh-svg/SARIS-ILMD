# SARIS INTEGRATED LABORATORY MANAGEMENT DASHBOARD (SARIS-ILMD)

**Subtitle:** An Integrated Digital Platform for Pesticide Laboratory Operations, Analytical Testing, Quality Assurance and Regulatory Reporting.

- **Institution:** Somali Agricultural Regulatory and Inspection Service (SARIS)
- **Country:** Federal Republic of Somalia
- **Responsible Laboratory:** Analytical Chemistry Laboratory – Pesticides and Fertilizers
- **Initial Scope:** Pesticide Analytical Laboratory

> **ISO/IEC 17025:2017 & GLP Compliance Note:** SARIS-ILMD provides tools, workflows, audit trails, and traceable records that support ISO/IEC 17025:2017 quality management practices and Good Laboratory Practice (GLP) principles. The software itself does not constitute accreditation or certification.
>
> **Demonstration Data Notice:** All seeded records in the prototype database are clearly labelled as **DEMO DATA** and do not represent real SARIS laboratory findings.

---

## Architecture & Technology Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, Recharts, TanStack Table (`@tanstack/react-table`), Lucide Icons
- **Backend:** Node.js, Express.js, TypeScript, JWT Authentication, `bcryptjs`, `multer`, `xlsx`, `pdfkit`
- **Database:** SQLite (`dev.db`) via Prisma ORM (normalized schema designed for straightforward migration to PostgreSQL)

---

## Quick Start & Installation

### 1. Environment Configuration
Copy `.env.example` to `.env` (and configure `backend/.env` and `frontend/.env` as needed):
```bash
cp .env.example backend/.env
```
Ensure `JWT_SECRET` is replaced with a strong random secret in any non-development deployment.

### 2. Install Dependencies
```bash
npm run install:all
```
*(On Windows PowerShell with restricted script policies, use `npm.cmd` instead of `npm`.)*

### 3. Database Migration & Seed (DEMO DATA)
```bash
cd backend
npx prisma generate
npx prisma db push
npx tsx prisma/seed.ts
```
This creates `backend/dev.db` and seeds:
- 5 RBAC demo accounts + 12 laboratory staff members & training records
- 152 demonstration samples (`SARIS-2026-0001` to `SARIS-2026-0152`)
- 20 pesticide active ingredients with Codex MRL references
- 8 laboratory instruments with calibration, maintenance, and daily check logs
- QA/QC records, configurable acceptance criteria, 12 SOPs, chemical reagents, safety records, non-conformities (CAPA), and audit logs

### 4. Run in Development
Start the backend and frontend in separate terminals:
```bash
# Terminal 1 (Backend on http://localhost:4000)
npm run dev:backend

# Terminal 2 (Frontend on http://localhost:5173)
npm run dev:frontend
```

---

## Demo Accounts (Password: `SarisDemo@2026`)

| Role | Username | Email | Access Scope |
| :--- | :--- | :--- | :--- |
| **Director General** | `director.general` | `dg@saris.gov.so` | Executive overview, read-only institutional KPIs & reports |
| **Laboratory Manager** | `lab.manager` | `lab.manager@saris.gov.so` | Full lab management, approvals, amendments, user management |
| **Quality Officer** | `quality.officer` | `quality@saris.gov.so` | QA/QC criteria, calibrations, SOPs, CAPA closure, approvals |
| **Laboratory Analyst** | `analyst1` | `analyst1@saris.gov.so` | Sample registration, analytical results, chromatograms, QC logs |
| **Regulatory Officer** | `regulatory.officer` | `regulatory@saris.gov.so` | Read-only regulatory monitoring, MRL compliance & approved reports |

---

## The 10 Integrated Modules

1. **Module 01 – Sample Management:** Auto ID (`SARIS-2026-XXXX`), lifecycle status, accept/reject workflow, chain of custody, bulk CSV/Excel import.
2. **Module 02 – Pesticide Analysis Results:** Auto MRL compliance calculation, Pesticide & MRL Reference DB, chromatogram upload, approved result lock & authorized amendment workflow.
3. **Module 03 – Equipment Management:** Instruments, calibration due-within-30-day (amber) / overdue (red) alerts, maintenance & daily checks.
4. **Module 04 – QA/QC Performance:** Levey-Jennings recovery control chart, calibration curves, blanks, spikes, PT, configurable acceptance criteria.
5. **Module 05 – Methods & SOPs:** Controlled document register, revision history, approval workflow, validation status.
6. **Module 06 – Chemical Reagents & Consumables:** Reference standards, CRMs, solvents, QuEChERS, low-stock & expiry alerts.
7. **Module 07 – Staff & Laboratory Workload:** Personnel profiles, competencies, training records, analyst workload distribution.
8. **Module 08 – Laboratory Safety & Emergency Response:** Safety inspections, incidents, near misses, fire extinguishers, PPE checks.
9. **Module 09 – Non-Conformity & CAPA:** Root cause analysis, corrective action, verification, effectiveness review, closure approval.
10. **Module 10 – Reporting, Analytics & Management Dashboard:** PDF, Excel, CSV exports, print-ready reports, Director General oversight, and System Audit Trail.

---

## Verification & Automated Tests

With the backend running on `http://localhost:4000`:
```bash
# Run full backend + frontend production build
npm run build

# Run compliance logic & database seed verification
cd backend && npx tsx tests/smoke.ts

# Run RBAC, locked-result protection & PDF/Excel export integration tests
cd backend && npx tsx tests/rbac-integration.ts
```

---

## Production & PostgreSQL Migration Guidance

1. Update `backend/prisma/schema.prisma` `datasource db` `provider` from `"sqlite"` to `"postgresql"`.
2. Set `DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/saris_ilmd?schema=public"` in `backend/.env`.
3. Run `npx prisma migrate deploy` and `npx tsx prisma/seed.ts` (or omit seed for clean production).
4. Build both apps with `npm run build` and serve `frontend/dist` behind Nginx/Caddy proxying `/api` and `/uploads` to `node backend/dist/server.js`.
