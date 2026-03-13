# ATS + Staffing Dashboard Starter (Allied, Nursing, and Locum)

This repository provides a **structured blueprint** for building an ATS-cum-dashboard for staffing operations.

It is designed for your workflow as a staffing operator:
- Create and manage jobs with complete job details.
- Source candidates across LinkedIn and other tools.
- Support allied health, nursing, and locum pipelines.
- Import/export data.
- Bulk upload resumes in PDF/DOC/DOCX.

## Quick Start

1. Open `docs/ATS_DASHBOARD_BLUEPRINT.md` for complete architecture and workflows.
2. Fill your tool credentials in `config/integrations.example.yaml`.
3. Use `templates/job-posting-template.json` to standardize job creation.
4. Use `templates/candidate-profile-template.json` for candidate records.
5. Follow `docs/IMPLEMENTATION_ROADMAP.md` to build in phases.

## Suggested Core Stack (open-source friendly)

- **Frontend:** Next.js + Tailwind
- **Backend API:** FastAPI (Python)
- **Database:** PostgreSQL
- **Search:** OpenSearch or PostgreSQL full-text search
- **Queue/Workers:** Redis + Celery/RQ
- **File Storage:** S3-compatible object storage (MinIO or cloud bucket)
- **Resume Parsing:** Apache Tika + spaCy pipelines
- **Scraping (ethical/legal only):** Playwright/Scrapy for approved sources

## Initial Folder Layout

```text
config/
docs/
templates/
```

You can later extend with:

```text
backend/
frontend/
workers/
infra/
```
