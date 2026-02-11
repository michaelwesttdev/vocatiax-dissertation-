# Data Model – Tables and Relations

## Core

users
- id (UUID, PK)
- email (unique)
- hashed_password
- role (STUDENT | RECRUITER | ADMIN)
- created_at
- updated_at
- last_login_at (nullable)

students
- id (UUID, PK)
- user_id (FK -> users.id, unique)
- first_name
- last_name
- phone (nullable)
- university
- degree_level
- major
- graduation_year (int)
- preferred_locations (text or JSONB)
- preferred_job_types (text or JSONB)
- created_at
- updated_at

recruiters
- id (UUID, PK)
- user_id (FK -> users.id, unique)
- company_name
- contact_name
- contact_email
- created_at
- updated_at

jobs
- id (UUID, PK)
- recruiter_id (FK -> recruiters.id)
- title
- company_name
- location
- job_type (INTERNSHIP, FULL_TIME, PART_TIME, REMOTE, etc.)
- description (TEXT)
- requirements (TEXT)
- min_experience_years (INT, default 0)
- salary_range_min (NUMERIC, nullable)
- salary_range_max (NUMERIC, nullable)
- is_active (BOOLEAN)
- posted_at
- expires_at (nullable)
- created_at
- updated_at

## Skills

skills
- id (UUID, PK)
- name (VARCHAR unique)
- category (e.g., LANGUAGE, FRAMEWORK, TOOL, SOFT_SKILL)

student_skills
- id (UUID, PK)
- student_id (FK -> students.id)
- skill_id (FK -> skills.id)
- proficiency_level (BEGINNER | INTERMEDIATE | ADVANCED)
- years_experience (INT, nullable)

job_skills
- id (UUID, PK)
- job_id (FK -> jobs.id)
- skill_id (FK -> skills.id)
- is_required (BOOLEAN)
- importance_weight (NUMERIC, default 1.0)

## Education & Projects

student_educations
- id (UUID, PK)
- student_id (FK -> students.id)
- institution_name
- degree
- field_of_study
- start_date
- end_date (nullable)
- grade (nullable)

student_projects
- id (UUID, PK)
- student_id (FK -> students.id)
- title
- description (TEXT)
- technologies (TEXT or JSONB)
- start_date (nullable)
- end_date (nullable)
- url (nullable)

## Resumes & Interactions

resumes
- id (UUID, PK)
- student_id (FK -> students.id)
- file_url
- file_type (PDF, DOCX)
- uploaded_at
- parsed (BOOLEAN)
- parsed_at (nullable)

applications
- id (UUID, PK)
- student_id (FK -> students.id)
- job_id (FK -> jobs.id)
- status (APPLIED, UNDER_REVIEW, INTERVIEW, OFFERED, REJECTED, WITHDRAWN)
- applied_at
- updated_at
- match_score_at_apply (NUMERIC)

job_views
- id (UUID, PK)
- student_id (FK -> students.id)
- job_id (FK -> jobs.id)
- viewed_at

job_saves
- id (UUID, PK)
- student_id (FK -> students.id)
- job_id (FK -> jobs.id)
- saved_at

## Embeddings (pgvector)

student_embeddings
- student_id (PK, FK -> students.id)
- profile_embedding (VECTOR(DIM))
- model_name (VARCHAR)
- updated_at

job_embeddings
- job_id (PK, FK -> jobs.id)
- job_embedding (VECTOR(DIM))
- model_name (VARCHAR)
- updated_at

Indexes (pgvector):
- idx_student_embedding_cosine ON student_embeddings USING ivfflat (profile_embedding vector_cosine_ops)
- idx_job_embedding_cosine ON job_embeddings USING ivfflat (job_embedding vector_cosine_ops)

