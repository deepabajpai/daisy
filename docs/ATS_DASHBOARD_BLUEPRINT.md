# ATS + Dashboard Blueprint

## 1) Product Goal
Build a staffing control center for:
- Allied roles
- Nursing roles
- Locum roles

with job management, sourcing integrations, pipeline tracking, analytics, and document handling.

---

## 2) Core Modules

### A. Job Management
- Create jobs with standardized fields:
  - Job title
  - Specialty / Department
  - Location (onsite/remote/hybrid)
  - Shift details
  - Start date and assignment duration
  - Pay range / billing range
  - Credential requirements (license, certifications)
  - Notes for recruiter
- Save job as draft/published/closed.
- Duplicate existing job for fast reposting.

### B. Candidate CRM + ATS Pipeline
- Candidate profile with:
  - Contact details
  - Skills and specialties
  - Experience summary
  - License and credential tracker
  - Communication history
  - Resume versions
- Pipeline stages:
  - Sourced
  - Contacted
  - Screened
  - Submitted
  - Interview
  - Offer
  - Placed
  - Rejected/On hold

### C. Sourcing Integrations
Design connector-based integrations so you can add tools over time.

**Initial connectors to support:**
- LinkedIn (manual import + API-based sync where permitted)
- SingleHire
- Free/open-source sources (job boards/communities where allowed)

Each connector should support:
- Auth token/key configuration
- Import candidate leads
- Tag source channel
- De-duplication by email/phone/profile URL

### D. Resume Processing (Bulk Upload)
- Accept file formats:
  - PDF
  - DOC
  - DOCX
- Single and bulk upload.
- Parse key fields:
  - Name
  - Contact
  - Skills
  - Experience
  - Education
  - Certifications
- Auto-assign confidence score and flag low-confidence records for review.

### E. Import / Export
- **Import:** CSV/XLSX for jobs, candidates, and activity logs.
- **Export:** CSV/XLSX/JSON for reporting and backups.
- Scheduled weekly backup export.
- Include audit metadata (exported by, timestamp, filters used).

### F. Dashboard + Analytics
- Open jobs by category (allied / nursing / locum)
- Candidate funnel conversion
- Time-to-submit and time-to-fill
- Recruiter productivity metrics
- Source effectiveness (LinkedIn vs others)

---

## 3) Suggested Data Model (High Level)

- `users`
- `roles`
- `jobs`
- `candidates`
- `applications`
- `pipeline_events`
- `integrations`
- `import_jobs`
- `export_jobs`
- `documents`
- `audit_logs`

---

## 4) Workflow Design

### Job-to-Placement Flow
1. Create job.
2. Publish internally and push to sourcing connectors.
3. Pull candidates from LinkedIn/SingleHire/other approved sources.
4. Parse resumes and auto-map to candidate profile.
5. Move candidates through ATS stages.
6. Track submission/interview/offer outcomes.
7. Export final reports.

### Bulk Resume Flow
1. Upload multiple PDF/DOC/DOCX files.
2. Queue parser jobs.
3. Extract structured profile data.
4. De-duplicate.
5. Route uncertain parses to review queue.
6. Add accepted profiles to sourcing pool.

---

## 5) Open-Source Tooling Suggestions

Use only in compliance with source terms and privacy laws.

- Parsing/OCR: Apache Tika, Tesseract
- NLP extraction: spaCy
- Data quality: Great Expectations
- Workflow orchestration: n8n
- ETL: Airbyte (for supported connectors)
- Search + ranking: OpenSearch / Elasticsearch OSS
- BI dashboards: Metabase / Superset

---

## 6) Security and Compliance

- Role-based access control (Admin, Recruiter, Sourcer, Viewer).
- Encrypt PII in transit and at rest.
- Maintain audit trails for profile views, exports, and edits.
- Allow data retention and delete workflows.
- Consent and legal basis tracking for candidate data.

---

## 7) API Design (Starter Endpoints)

### Jobs
- `POST /api/jobs`
- `GET /api/jobs`
- `GET /api/jobs/{id}`
- `PATCH /api/jobs/{id}`

### Candidates
- `POST /api/candidates`
- `GET /api/candidates`
- `GET /api/candidates/{id}`
- `POST /api/candidates/bulk-upload`

### Integrations
- `GET /api/integrations`
- `POST /api/integrations/{provider}/connect`
- `POST /api/integrations/{provider}/sync`

### Import/Export
- `POST /api/import/{entity}`
- `POST /api/export/{entity}`
- `GET /api/export/{job_id}/download`

---

## 8) MVP Milestones

### Phase 1 (2–4 weeks)
- Job CRUD
- Candidate CRUD
- Pipeline stages
- Resume upload + parsing (basic)

### Phase 2 (3–5 weeks)
- LinkedIn + SingleHire connector foundation
- Import/export module
- Dashboard KPIs

### Phase 3 (4–6 weeks)
- Advanced ranking/matching
- Automation workflows (n8n)
- Compliance and audit hardening

