# System Requirements Specification – Intelligent Job Portal for College Students

## 1. Purpose
Build a web application that matches college students to jobs and internships using ML-based semantic similarity between student profiles and job descriptions.

## 2. Users & Roles
- STUDENT
- RECRUITER
- ADMIN (basic admin console in v1, can be minimal).

## 3. Functional Requirements

### 3.1 Auth & User Management
- Email/password registration and login.
- Roles: STUDENT, RECRUITER, ADMIN.
- JWT-based session management.

### 3.2 Student Features
- Onboarding (degree, major, graduation year, interests, preferred locations).
- Resume upload (PDF/DOCX).
- Automatic profile enrichment from resume:
  - Education entries
  - Skills (normalized against skills table)
  - Projects
- View and edit:
  - education, skills, projects, preferences.
- AI resume builder:
  - Template sections
  - Suggested bullet points for projects/experience
  - User can edit and export PDF.
- Job discovery:
  - Browse jobs list.
  - For each job: Match Score (0–100) + short explanation.
  - Skill gap analysis per job (missing skills list).
  - Filters (location, job type, remote, Match Score threshold).
- Interaction features:
  - Save job, view job, apply to job.
  - Application history page with status and snapshot Match Score.

### 3.3 Recruiter Features
- Create/edit/deactivate job postings.
- Auto-extracted required skills from job description with manual override.
- View applicants for a job:
  - Ranked by Match Score.
  - Filter by degree, graduation year, skills, location.
- “Ideal Candidate Persona”:
  - Generated from job description + top K candidates.
  - Shows ideal skills, typical projects, education profile.

### 3.4 Admin Features (MVP)
- View basic stats:
  - Number of users (by role).
  - Number of jobs, applications.
- Optionally: deactivate abusive users/jobs.

## 4. Non-Functional Requirements
- Reliability: backend and ML services must return within typical SaaS latency for small datasets.
- Scalability: design for later scaling (separate ML service, DB indexing).
- Security: hashed passwords, JWTs, role-based access, S3 signed URLs for resume download.
- Observability: basic structured logging and health-check endpoints.
- Maintainability: monorepo layout with clear app boundaries.

## 5. Data Model (Overview)
Reference `docs/data-model.md` for full diagrams and field lists, aligned with the SQL schema.

## 6. Matching Requirements
- Use BERT-style embeddings for:
  - Student profile documents.
  - Job documents.
- Use pgvector for storing and querying embeddings.
- Compute Match Score as a combination of:
  - text similarity (cosine),
  - skill overlap ratio,
  - location and job type preference,
  - posting recency.
- Provide explanations and skill gaps for UI.

