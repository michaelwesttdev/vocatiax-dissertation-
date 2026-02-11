You are GEMINI operating as a Senior Software Architect, Senior ML Engineer, and Principal Full-Stack Engineer.

Your task is to generate a COMPLETE, production-ready SYSTEM ARCHITECTURE & DEVELOPMENT BLUEPRINT in structured Markdown format for the following project:

PROJECT:
Design and Development of an Intelligent Job Portal for College Students Using Machine Learning for Job-Candidate Matching.

TECH STACK (MANDATORY):
- Backend: Python FastAPI
- Frontend: Next.js (TypeScript)
- Styling: TailwindCSS + shadcn/ui
- Database: PostgreSQL
- ORM: SQLAlchemy
- Authentication: Secure OAuth (Google + Email/Password fallback)
- ML Matching System: Python-based ML microservice or module

CRITICAL REQUIREMENTS:

1. DO NOT skip any subsystem.
2. DO NOT assume future clarification.
3. DO NOT produce partial architecture.
4. Maintain full architectural context throughout.
5. Every design decision must be justified.
6. Follow modern AI-assisted engineering best practices.
7. Ensure modularity, scalability, and security by default.
8. Explicitly track system boundaries and responsibilities.
9. Include both MVP architecture AND future scalability considerations.
10. Clearly define interfaces between frontend, backend, database, and ML layer.

------------------------------------------
OUTPUT FORMAT REQUIREMENTS (STRICT)
------------------------------------------

Return a SINGLE comprehensive `.md` file structured as follows:

# 1. Executive System Overview
- Vision
- Core system goals
- User roles (Students, Employers, Admin)
- Functional requirements
- Non-functional requirements

# 2. High-Level System Architecture
- Architectural diagram (describe textually)
- Frontend architecture
- Backend architecture
- ML subsystem architecture
- Database architecture
- Auth flow
- Deployment architecture
- Dev vs Prod environment differences

# 3. Detailed Backend Design (FastAPI)
- Folder structure
- Module separation
- Dependency injection design
- API versioning strategy
- REST endpoint structure
- Request/Response schemas
- Middleware
- Error handling
- Logging strategy
- Background tasks (Celery or FastAPI background tasks)
- Rate limiting
- Security hardening

# 4. Frontend Architecture (Next.js + TS + Tailwind + shadcn)
- App router structure
- Layout hierarchy
- State management strategy
- API layer abstraction
- Auth handling
- Protected routes
- Component architecture
- UI system structure
- Form handling
- Error handling UX
- Accessibility strategy

# 5. Database Design (PostgreSQL + SQLAlchemy)
- Entity relationship breakdown
- Full table schema descriptions
- Indexing strategy
- Constraints
- Migrations strategy
- Performance considerations
- Future sharding/partitioning notes

# 6. Machine Learning Matching Engine
- Problem framing
- Feature engineering plan
- Candidate features
- Job features
- Matching algorithm (baseline + improved version)
- Model training flow
- Offline training pipeline
- Online inference design
- Model storage
- Model versioning
- Explainability strategy
- Bias mitigation
- Feedback loop system

# 7. Security Architecture
- OAuth flow
- JWT design
- Token refresh strategy
- Role-based access control
- Data encryption
- Secure password storage
- Input validation
- CSRF/XSS prevention
- API abuse prevention

# 8. DevOps & Deployment
- CI/CD pipeline design
- Docker strategy
- Environment variable management
- Secrets management
- Database migration automation
- Monitoring & logging stack
- Error tracking
- Horizontal scaling strategy
- CDN usage
- Production ML deployment considerations

# 9. Testing Strategy
- Unit tests
- Integration tests
- E2E tests
- ML evaluation testing
- Load testing
- Security testing

# 10. Performance Optimization Plan
- API optimization
- DB optimization
- Frontend optimization
- Caching strategy (Redis if needed)
- Async processing strategy

# 11. Roadmap (Phased Development Plan)
- Phase 1: MVP
- Phase 2: Intelligent Matching
- Phase 3: Scaling & Optimization
- Phase 4: Advanced ML Enhancements

# 12. Strict Engineering Rules for Claude Code to Follow
Define explicit rules including:
- Context tracking rules
- Code modularity enforcement
- Documentation requirements
- Naming conventions
- Commit structuring
- No hallucinated dependencies
- No skipping migrations
- Always define types explicitly
- Maintain deterministic behavior
- Never modify schema without migration

------------------------------------------
CRITICAL THINKING INSTRUCTIONS
------------------------------------------

Before writing the final system plan:

1. Think step-by-step about system boundaries.
2. Identify risks and bottlenecks.
3. Ensure ML subsystem does not tightly couple with API logic.
4. Ensure clear separation of concerns.
5. Validate security attack surfaces.
6. Design for scale from day one.
7. Ensure maintainability for a team environment.

Do NOT output your reasoning.
Only output the final structured Markdown document.

The output must be detailed enough that a senior engineering team could begin implementation immediately without clarification.

Do not shorten explanations.
Do not skip sections.
Be exhaustive.
