An intelligent job portal for college students should primarily rely on a hybrid, content driven recommender with modern text embeddings (e.g., BERT/SBERT) stored in pgvector, complemented with lightweight collaborative signals as usage grows. Below is a full SRS and technical blueprint that an AI coding agent can implement end to end.
________________________________________
1. Literature backed matching logic (cold start focus)
1.1 Domain characteristics (college students)
•	Students have sparse or no past job application history, so interaction data for collaborative filtering is limited at launch.
•	Their key signal is content: resumes, project descriptions, declared skills, coursework, and preferred industries/locations.
•	Jobs are text heavy items (titles, descriptions, required skills, responsibilities, qualifications) that map well to NLP embeddings and similarity search.
1.2 Content based filtering
•	Uses profile text (skills, education, projects, interests) and compares it directly to job descriptions via TF IDF or embeddings and a similarity metric like cosine similarity.
•	Strengths in this context: works from day one without needing other users’ behavior, supports explainable “Match Score” via skill overlaps and text similarity, and handles new users and new jobs naturally.
•	Limitations: can be narrow and overfit to current profile; struggles to “serendipitously” recommend adjacent roles students have not expressed.
1.3 Collaborative filtering
•	Uses behavioral signals (views, saves, applications, clicks) to find similar users and recommend jobs liked by similar users.
•	Strengths: captures latent interests not explicitly stated in resumes; tends to improve as the platform grows.
•	Weaknesses for cold start: requires historical interactions, suffers when both users and items are new, and brings privacy/interpretability issues for small student cohorts.
1.4 BERT based hybrid approach
•	BERT style sentence embeddings (e.g., Sentence BERT) provide contextual vectors for resumes and job descriptions, improving over TF IDF for semantic similarity.
•	Hybrid design for this portal:
•	Primary: content based matching using BERT/SBERT embeddings with cosine similarity in pgvector for cold start robustness.
•	Secondary: as interaction data grows, augment scores with collaborative features such as popularity, cluster based preferences, or graph based similarity.
•	Research on academic/HR recommendation shows hybrid models with BERT embeddings and clustering (e.g., Affinity Propagation, GNN based models) achieve higher relevance and handle cold start better than pure CF.
Conclusion for your use case: Start with a BERT embedding content based core (resume ↔ job text, cosine similarity), then layer in simple collaborative signals once enough student behavior is logged. This directly addresses students’ cold start while keeping the architecture future proof.
________________________________________
2. Tech stack
2.1 Frontend
•	Framework: Next.js 14 (App Router) with TypeScript for SSR/ISR and good developer experience.
•	UI: Tailwind CSS (or shadcn/ui on top) and Radix UI for accessible components.
•	Auth: NextAuth.js (or custom JWT with Cognito/Auth0) integrated with backend auth API.
2.2 Backend (core APIs)
•	API framework: FastAPI (Python) for all backend services (REST/JSON, OpenAPI spec).
•	Services decomposition:
•	Auth & User Service.
•	Student Profile & Resume Service.
•	Job & Recruiter Service.
•	Matching Service (ML inference + scoring).
•	Analytics/Event Service.
2.3 Machine Learning / NLP
•	Language: Python 3.x.
•	Libraries:
•	spaCy for deterministic NER and rule based parsing of education, skills, organizations.
•	Transformers (Hugging Face) for BERT/Sentence BERT embeddings.
•	scikit learn for auxiliary models and evaluation.
•	Optional: FastText or KeyBERT for keyword extraction.
•	Model serving:
•	A dedicated “ML Service” process (FastAPI app) hosting the embedding model and parsing logic.
•	Battched inference or caching for frequently used job postings.
2.4 Data and search
•	Primary DB: PostgreSQL (>= 15).
•	Vector search: pgvector extension to store embeddings and perform ANN queries with cosine distance.
•	Caching: Redis for session tokens, feature flags, “recent jobs” carousels, and rate limiting.
•	Storage:
•	Object storage (AWS S3) for raw resumes and job attachments.
•	PostgreSQL for parsed structured data and embeddings.
2.5 Infrastructure
•	Hosting:
•	Frontend on Vercel (Next.js).
•	Backend and ML services on AWS (ECS Fargate or EKS, or AWS App Runner for simplicity).
•	CI/CD: GitHub Actions (lint, test, build, deploy).
•	Observability:
•	Logging with structured logs (JSON) to CloudWatch or ELK.
•	Metrics: Prometheus/Grafana or AWS CloudWatch dashboards.
________________________________________
3. High level architecture and flow
3.1 Component overview
•	Next.js frontend (Student and Recruiter dashboards).
•	API Gateway / Load Balancer (routes to services).
•	Auth & User Service.
•	Student Service (profiles, resumes, skills).
•	Job Service (job postings, required skills, company data).
•	ML Service:
•	Resume parser (spaCy + custom rules).
•	Embedding generator (BERT/SBERT).
•	Matching engine (vector similarity + business rules).
•	PostgreSQL + pgvector for relational + vector storage.
•	S3 for file storage.
3.2 Flow: Resume upload to dashboard
1.	Resume upload
•	Student uploads PDF/DOCX through Next.js UI.
•	File goes to S3; metadata record created in PostgreSQL.
2.	NLP parsing (spaCy/LLM)
•	Backend calls ML Service with S3 file URL.
•	ML Service extracts raw text (e.g., pdfplumber) and runs spaCy NER and rule based patterns to detect:
•	Education (degrees, institutions, dates).
•	Skills (technical, soft skills).
•	Projects and experiences (titles, descriptions, technologies used).
•	Optionally, a small LLM (via API) refines project summaries or normalizes skills to a canonical ontology.
3.	Vector embedding
•	ML Service builds a “profile document” string concatenating key fields (skills, education summary, top projects, preferred roles/locations).
•	It passes this to SBERT/BERT model to get an embedding vector.
•	Embedding returned to backend and stored in student_embeddings (pgvector column) linked to student ID.
4.	Matching engine
•	When a student views job listings, backend queries job_embeddings and uses pgvector to compute cosine distances between student embedding and jobs.
•	Business rules adjust ranking based on location, job type, application deadline, and recency.
5.	Dashboard & analytics
•	Student dashboard shows job list with Match Score for each job, skill gap analysis per job, and AI resume suggestions.
•	Recruiter dashboard shows ranked candidate lists per job, with “Ideal Candidate Persona” generated from top applicants and job description.
________________________________________
4. Database schema (normalized SQL)
Below is a concise relational schema; an AI agent can turn this into full DDL.
4.1 Core entities
students
•	id (PK, UUID)
•	user_id (FK → users.id)
•	first_name
•	last_name
•	email
•	phone
•	university
•	degree_level (e.g., BSc, MSc)
•	major
•	graduation_year
•	created_at
•	updated_at
recruiters
•	id (PK, UUID)
•	user_id (FK → users.id)
•	company_name
•	contact_name
•	contact_email
•	created_at
•	updated_at
users
•	id (PK, UUID)
•	role (enum: STUDENT, RECRUITER, ADMIN)
•	hashed_password
•	last_login_at
•	created_at
•	updated_at
jobs
•	id (PK, UUID)
•	recruiter_id (FK → recruiters.id)
•	title
•	company_name
•	location
•	job_type (enum: INTERNSHIP, FULL_TIME, PART_TIME, REMOTE, etc.)
•	description (TEXT)
•	requirements (TEXT)
•	min_experience_years (INT, often 0 for students)
•	salary_range_min (NUMERIC, nullable)
•	salary_range_max (NUMERIC, nullable)
•	is_active (BOOLEAN)
•	posted_at
•	expires_at
4.2 Skills and many to many relations
skills
•	id (PK, UUID)
•	name (VARCHAR, unique, normalized e.g., “Python”, “React”)
•	category (e.g., LANGUAGE, FRAMEWORK, TOOL, SOFT_SKILL)
student_skills
•	id (PK, UUID)
•	student_id (FK → students.id)
•	skill_id (FK → skills.id)
•	proficiency_level (enum: BEGINNER, INTERMEDIATE, ADVANCED)
•	years_experience (INT, nullable)
job_skills
•	id (PK, UUID)
•	job_id (FK → jobs.id)
•	skill_id (FK → skills.id)
•	is_required (BOOLEAN)
•	importance_weight (NUMERIC, default 1.0)
4.3 Applications and interactions
applications
•	id (PK, UUID)
•	student_id (FK → students.id)
•	job_id (FK → jobs.id)
•	status (enum: APPLIED, UNDER_REVIEW, INTERVIEW, OFFERED, REJECTED, WITHDRAWN)
•	applied_at
•	updated_at
•	match_score_at_apply (NUMERIC, snapshot)
job_views
•	id (PK, UUID)
•	student_id (FK → students.id)
•	job_id (FK → jobs.id)
•	viewed_at
job_saves
•	id (PK, UUID)
•	student_id (FK → students.id)
•	job_id (FK → jobs.id)
•	saved_at
These tables support eventual collaborative features (e.g., co viewed jobs, similar applicants).
4.4 Education, projects, resumes
student_educations
•	id (PK, UUID)
•	student_id (FK → students.id)
•	institution_name
•	degree
•	field_of_study
•	start_date
•	end_date
•	grade (nullable)
student_projects
•	id (PK, UUID)
•	student_id (FK → students.id)
•	title
•	description (TEXT)
•	technologies (TEXT or link to project_skills)
•	start_date (nullable)
•	end_date (nullable)
•	url (nullable, GitHub/portfolio)
resumes
•	id (PK, UUID)
•	student_id (FK → students.id)
•	file_url (S3 path)
•	file_type (PDF, DOCX)
•	uploaded_at
•	parsed (BOOLEAN)
•	parsed_at (nullable)
4.5 Embeddings (pgvector)
Assuming pgvector is enabled and dimension DIM.
student_embeddings
•	student_id (PK, FK → students.id)
•	profile_embedding (VECTOR(DIM))
•	model_name (VARCHAR)
•	updated_at
job_embeddings
•	job_id (PK, FK → jobs.id)
•	job_embedding (VECTOR(DIM))
•	model_name (VARCHAR)
•	updated_at
Indexes:
•	CREATE INDEX idx_student_embedding_cosine ON student_embeddings USING ivfflat (profile_embedding vector_cosine_ops);
•	CREATE INDEX idx_job_embedding_cosine ON job_embeddings USING ivfflat (job_embedding vector_cosine_ops);
________________________________________
5. Machine learning pipeline
5.1 Resume parser
Steps:
1.	Ingestion
•	Input: S3 URL and file type.
•	Convert PDF/DOCX to raw text (e.g., pdfplumber, python docx).
2.	Preprocessing
•	Normalize whitespace, remove headers/footers and page numbers.
•	Sentence segmentation and tokenization (spaCy).
3.	Information extraction
•	Education: use spaCy NER plus regex to detect “BSc in Computer Science”, institution names, date ranges.
•	Skills: use
•	A curated skill dictionary (e.g., from existing tech skill taxonomies) matched against tokens and noun phrases.
•	spaCy custom NER model or pattern based matchers for technologies (Python, Django, React, Figma).
•	Projects and experience:
•	Title detection via bullet patterns and heading patterns.
•	Extract paragraphs between headings into project descriptions, and then run keyword extraction for technologies.
4.	Normalization
•	Map raw skill mentions to canonical skill IDs in skills (e.g., “PyTorch” → “pytorch”).
•	Deduplicate education entries and ensure consistent formats.
5.	Persistence
•	Upsert student_educations, student_skills, student_projects.
•	Update resumes.parsed = true and parsed_at.
6.	Profile document generation
•	Build a text block:
•	“Student major: X, interests: Y. Skills: [list]. Top projects: [short summaries]. Desired roles: [internships, job types].”
•	This serves as input to the embedding model.
5.2 Job text pipeline
•	On job creation/update:
•	Concatenate title, description, requirements, required skills into a job “document”.
•	Generate embedding with the same model and store in job_embeddings.
5.3 Matching and scoring algorithm
Let uu be student embedding and vv a job embedding. Cosine similarity is:
cosine_sim(u,v)=u⋅v∥u∥∥v∥cosine_sim(u,v)=∥u∥∥v∥u⋅v
•	In pgvector this is implemented via <=> operator (or a cosine distance function), where smaller distance implies higher similarity.
Base similarity:
•	sim_text = cosine_similarity(student_profile_embedding, job_embedding)
Skill overlap component:
•	Compute:
•	required_skills = {skills in job_skills where is_required=true}
•	student_skills = {skills from student_skills}
•	overlap_ratio = |required_skills ∩ student_skills| / |required_skills|
Skill gap analysis:
•	missing_skills = required_skills - student_skills
•	For each job, expose missing_skills and overlap_ratio as explanations.
Final Match Score (0–100):
•	Example formulation:
•	score = 100 * (α * sim_text + β * overlap_ratio + γ * location_match + δ * recency_boost)
•	location_match = 1 if preferred location matches, else 0 or 0.5 for remote.
•	recency_boost decays as posting ages (e.g., exponential decay).
•	Tune α, β, γ, δ empirically using validation feedback.
Distance choice:
•	For high dimensional semantic embeddings, cosine similarity is standard due to focusing on direction instead of magnitude, which aligns with semantic similarity tasks. Euclidean distance is possible but tends to be less stable for text embeddings and is less supported in HR/job matching literature.
________________________________________
6. Feature set
6.1 Student facing features
•	Onboarding & profile
•	Guided onboarding questionnaire (interests, preferred roles, locations, skills self assessment).
•	Upload resume and link to GitHub/portfolio.
•	AI resume builder
•	Template builder with sections: education, skills, projects, experience.
•	Suggest bullet points for projects based on project description (LLM powered), then user edits.
•	Grammar and clarity suggestions.
•	Match Score for every job
•	Display “Match Score: 78/100” with tooltip explanation:
•	“Text similarity: high; Skill match: 80%; Location: match; Posting recency: high.”
•	Filter/sort jobs by Match Score.
•	Skill gap analysis
•	For each job, show missing skills and recommended learning resources (e.g., show “Missing: Docker, Kubernetes; consider learning these to improve fit.”).
•	Aggregate across top desired roles to show “Top 5 in demand skills you’re missing” on a dashboard.
•	Recommendations and alerts
•	“Recommended jobs for you” list.
•	Email/notification alerts for new high match jobs.
6.2 Recruiter facing features
•	Job posting management
•	Create/edit/deactivate jobs.
•	Preview auto parsed required skills extracted from job text.
•	Automated candidate ranking
•	For a job, list all applicants sorted by Match Score (same scoring engine).
•	Filters: degree, graduation year, specific skills, location.
•	Quick profile summary: top skills, top projects, and explanation of why the candidate is recommended.
•	“Ideal Candidate” persona generator
•	Take job description + top K successful applicants (by match score or recruiter feedback).
•	Build a structured persona:
•	“Ideal skills”, “Nice to have”, “Typical projects”, “Education profile”.
•	Use this persona to refine job description wording and to recommend similar candidates (query vector built from persona embedding).
•	Analytics
•	View application funnel: views → saves → applies.
•	See which skills are common/rare among applicants for a job (skill distribution).
________________________________________
7. Implementation roadmap (prompt style sequence for an AI coding agent)
Below is a step wise plan you can convert into prompts. Maintain a shared “system context” that carries schema, stack, and conventions across steps.
7.1 Phase 1 – Backend foundations (Auth, Users, Core Models)
1.	Setup project
•	“Create a FastAPI project with Poetry/uv, add PostgreSQL SQLAlchemy models, set up Alembic migrations, integrate pgvector, and configure Docker Compose with Postgres + pgvector.”
2.	Auth & User Service
•	“Implement user registration and login endpoints with JWT auth (roles: STUDENT, RECRUITER, ADMIN), password hashing, refresh tokens, and role based access dependencies.”
3.	Core models and migrations
•	“Create SQLAlchemy models and Alembic migrations for users, students, recruiters, jobs, skills, student_skills, job_skills, applications, job_views, job_saves, student_educations, student_projects, resumes, student_embeddings, job_embeddings as per this schema [paste schema].”
4.	CRUD APIs
•	“Implement REST endpoints for managing student profiles, recruiter profiles, jobs, and skills with validation using Pydantic models.”
7.2 Phase 2 – ML Service and Resume Pipeline
5.	ML Service skeleton
•	“Create a separate FastAPI service called ml_service with endpoints: /parse_resume, /embed_student_profile, /embed_job, /match_jobs_for_student, /match_candidates_for_job.”
6.	Resume parsing
•	“Implement /parse_resume to accept S3 URL, fetch the file, extract text using pdfplumber or python docx, run spaCy to extract education, skills, and projects following these rules [paste extraction logic], and return normalized JSON.”
7.	Integration with main backend
•	“In the main backend, create a background task endpoint /students/{id}/upload_resume that stores the file in S3, creates a resumes record, calls ml_service /parse_resume, then upserts student_educations, student_skills, student_projects, and marks resume as parsed.”
8.	Embeddings
•	“In ml_service, load a Sentence BERT model using Hugging Face Transformers, expose /embed_student_profile and /embed_job that receive text and return float arrays. Use the same embedding dimension across both.”
9.	Store embeddings
•	“In the main backend, after successful parsing or job creation, call ml_service to get embeddings and store them in student_embeddings.profile_embedding and job_embeddings.job_embedding respectively.”
7.3 Phase 3 – Matching Engine and Scoring
10.	pgvector queries
•	“Implement repository functions that, given a student_id, query job_embeddings with pgvector cosine similarity to return top N jobs and join with jobs table for details. Use the vector_cosine_ops index.”
11.	Scoring function
•	“Implement a scoring function that combines cosine similarity, skill overlap ratio, location match, and recency to produce a 0–100 Match Score using parameters α, β, γ, δ. Provide both raw score and explanation payload.”
12.	Matching endpoints
•	“Create endpoints /students/{id}/recommended_jobs and /jobs/{id}/recommended_candidates that call the scoring function and return sorted lists plus explanations.”
13.	Skill gap analysis
•	“Extend the matching result to compute missing skills per job (required skills not in student skills) and return them as part of the job recommendation response.”
7.4 Phase 4 – Frontend (Next.js 14)
14.	Frontend setup
•	“Initialize a Next.js 14 (App Router) app with TypeScript, Tailwind CSS, and environment based API URLs.”
15.	Auth integration
•	“Implement authentication pages and logic using NextAuth or custom JWT calls to the backend, storing tokens securely, and adding middleware to protect student and recruiter routes.”
16.	Student dashboard
•	“Create pages for student profile editing, resume upload (calling backend endpoint), and a ‘Recommended Jobs’ page that displays job cards with Match Score, explanation tooltip, and skill gap tags.”
17.	AI resume builder UI
•	“Implement a resume builder UI with editable sections and a ‘Generate suggestions’ button that calls a backend endpoint using an LLM to propose bullet points based on project description and skills.”
18.	Recruiter dashboard
•	“Build recruiter pages for job creation/editing and job candidate lists showing ranked candidates with Match Score, short summary, and filters. Add a view to show the ‘Ideal Candidate Persona’ for each job.”
7.5 Phase 5 – Collaborative and analytics extensions
19.	Interaction logging
•	“Instrument API and frontend to record job_views and job_saves per student and expose analytics endpoints for recruiters.”
20.	Simple collaborative features
•	“Implement a basic ‘popular among similar students’ signal using co applied or co saved jobs, and add it as a small boost term to the Match Score.”
21.	Evaluation & tuning
•	“Add offline evaluation scripts (scikit learn) to compute ranking metrics on historical data, and tune scoring weights α, β, γ, δ accordingly.”
________________________________________
8. Comparison table of approaches for this student job portal

| Aspect                          | Content‑based (TF‑IDF/embeddings)                   | Collaborative filtering                                        | Hybrid BERT‑based embeddings                                        |
| ------------------------------- | --------------------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------- |
| Cold‑start for new students     | Strong: uses resume/profile only.pmc.ncbi.nlm.nih+1 | Weak: needs interactions.pmc.ncbi.nlm.nih+1                    | Strong: semantic match from text plus future behavior.arxiv+1       |
| Data needed                     | Resume, skills, job text.pmc.ncbi.nlm.nih+1         | View/click/apply logs across many users.pmc.ncbi.nlm.nih+1     | Same as content‑based, plus interaction logs later.arxiv+1          |
| Semantic understanding          | High with BERT, moderate with TF‑IDF.arxiv​         | Low; based on co‑occurrence patterns.pmc.ncbi.nlm.nih+1        | Highest: contextual embeddings + behavior.arxiv+1                   |
| Complexity                      | Moderate (parsing + embeddings).pmc.ncbi.nlm.nih+1  | Higher (matrix factorization, graph models).pmc.ncbi.nlm.nih+1 | Higher but scalable with modular services.arxiv+1                   |
| Suitability for college portals | Very suitable, immediate value at launch.bit.kuas+1 | Useful only after scale is reached.acm​                        | Best long‑term choice, start content‑heavy then grow hybrid.arxiv+1 |