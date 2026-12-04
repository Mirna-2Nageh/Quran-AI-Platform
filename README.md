# Tasbeeh — Quran AI Platform

An AI-powered Quran learning platform that integrates speech recognition, recitation alignment, memorization workflows, and educational management into a full-stack software system.

- **Architecture:** Modular Monolith
- **Project status:** Active Development
- **License:** Apache 2.0

## Overview

Tasbeeh combines applied artificial intelligence with software engineering to support Quran reading, recitation practice, memorization, and structured educational workflows.

The platform integrates a React frontend, a modular FastAPI backend, MongoDB persistence, and an ONNX-based speech recognition pipeline.

The engineering focus is on maintainable architecture, reliable AI integration, secure access control, and testable application workflows.

## Implemented Capabilities

| Module | Capabilities |
|---|---|
| Quran Reading | Quran reading interfaces and reading-related application services |
| Recitation Practice | Audio recording, upload, transcription, and recitation analysis |
| AI Speech Processing | Quran ASR using sherpa-onnx, word-level alignment, and timing |
| Memorization | Memorization workflows, progress management, and correction feedback |
| Live Recitation | Live audio processing, recitation sessions, and correction services |
| Educational Management | Halaqat management and teacher-student workflows |
| User Management | Authentication, protected endpoints, user roles, and administrative operations |
| Recitation History | User-specific session history and persistent learning records |

## System Architecture

```mermaid
flowchart TD
    U[Student / Teacher / Admin] --> F[React + TypeScript Frontend]
    F --> A[FastAPI Application]

    A --> S[Authentication and Authorization]
    A --> B[Application Services]
    A --> V[Audio and Recitation Services]

    B --> Q[Quran Reading]
    B --> M[Memorization]
    B --> H[Halaqat Management]

    V --> W[ASR Worker Manager]
    W --> O[sherpa-onnx Speech Recognition]
    O --> L[Word Alignment and Timing]
    L --> C[Structured Correction Feedback]

    B --> R[Repository Layer]
    V --> R
    S --> R
    R --> D[(MongoDB)]
```

The architecture separates API endpoints, application services, AI processing, security, and persistence.

Docker Compose provides the local application infrastructure, while GitHub Actions supports automated quality checks.

## AI and Speech Processing

The recitation pipeline combines speech recognition with reference-based text alignment.

```mermaid
flowchart LR
    A[Audio Input] --> B[Audio Processing]
    B --> C[ASR Inference]
    C --> D[Recognized Words]
    D --> E[Reference Alignment]
    F[Target Quran Verses] --> E
    E --> G[Structured Feedback]
```

Core engineering components include:

- Quran-specific speech recognition using sherpa-onnx.
- ASR worker lifecycle management.
- Word-level recitation alignment and timing.
- Audio analysis and live recitation processing.
- Structured correction and memorization feedback.
- Integration of AI processing with application services.

Word-level alignment is not equivalent to phoneme-level pronunciation assessment or comprehensive Tajweed evaluation.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite, React Router |
| Backend | Python, FastAPI, Uvicorn |
| AI and Speech | sherpa-onnx, ONNX, word-level alignment |
| Database | MongoDB, Beanie, PyMongo |
| Configuration | Pydantic Settings |
| Security | Argon2, session management, authorization, CSRF configuration, rate limiting |
| Infrastructure | Docker, Docker Compose |
| Backend Testing | pytest, pytest-asyncio, HTTPX |
| Browser Testing | Playwright |
| Code Quality | Ruff, Black, ESLint |
| Continuous Integration | GitHub Actions |

## Repository Structure

```text
Quran-AI-Platform/
├── frontend/
│   └── src/
├── backend/
│   ├── app/
│   │   ├── ai/
│   │   ├── api/v1/
│   │   ├── models/
│   │   ├── repositories/
│   │   ├── schemas/
│   │   ├── security/
│   │   ├── services/
│   │   ├── config.py
│   │   ├── database.py
│   │   └── main.py
│   ├── docker/
│   ├── scripts/
│   ├── tests/
│   └── Dockerfile
├── docs/
├── .github/workflows/
├── .env.example
├── compose.yaml
├── pyproject.toml
└── README.md
```

## Engineering and Security

The backend follows a modular structure with explicit separation between API contracts, business logic, persistence, and AI processing.

Security-related components include:

- Authentication and protected API endpoints.
- Role-based authorization for educational workflows.
- Argon2-based password handling.
- Session management and rate limiting.
- CSRF configuration.
- Environment-based application configuration.
- MongoDB authentication and replica-set configuration.

These controls are part of the application implementation and do not constitute an independent security certification.

## Getting Started

### Prerequisites

- Git
- Python 3.10 or later, below Python 3.14
- Node.js and npm compatible with the frontend dependencies
- Docker and Docker Compose for containerized development
- Compatible Quran ASR model assets for speech recognition

### Clone the repository

```bash
git clone https://github.com/Mirna-2Nageh/Quran-AI-Platform.git
cd Quran-AI-Platform
```

### Application configuration

Review the environment templates before starting the application:

- `.env.example`
- `frontend/.env.example`

The Docker Compose configuration requires:

- `MONGO_ROOT_PASSWORD`
- `MONGO_APP_PASSWORD`
- `QURAN_AI_CSRF_SECRET`
- A MongoDB replica-set keyfile at `.mongo-secrets/keyfile`

Configure the required secrets, database initialization, and ASR model assets according to the project documentation.

Never commit local credentials, secret files, or private user data.

### Containerized development

The Compose configuration defines three services:

| Service | Purpose |
|---|---|
| mongo | MongoDB persistence |
| backend | FastAPI application |
| frontend | Web application |

After completing the required configuration and initialization:

```bash
docker compose up --build -d
docker compose ps
```

The containerized frontend is exposed at:

http://127.0.0.1:8080

MongoDB is bound to the local host on port `27018`.

For local development, model configuration, and implementation-specific setup, see:

[Current Implementation](docs/current-implementation.md)

## Testing and Quality Assurance

The repository contains automated backend tests and browser-testing infrastructure.

The backend test suite is organized around application behavior, API contracts, security, persistence, and AI-related processing.

### Python quality checks

```bash
python -m pip install -e ".[dev]"

python -m ruff check .
python -m black --check backend/app backend/tests
python -m pytest -v
```

The default pytest configuration excludes tests marked `real_asr`, which require local ASR model assets and MongoDB.

### Frontend quality checks

```bash
cd frontend

npm ci
npm run lint
npm run build
```

Playwright is included for browser-level testing. Review the project test configuration before executing end-to-end scenarios.

## Continuous Integration

GitHub Actions supports automated quality checks across the project.

The development workflow emphasizes:

- Focused feature branches.
- Automated testing.
- Linting and formatting.
- Build validation.
- Explicit configuration management.
- Documentation updates alongside implementation changes.

## Scope and Limitations

- Speech recognition quality depends on the selected model, audio conditions, and evaluation data.
- Word-level correction does not provide comprehensive Tajweed assessment.
- Real ASR tests require additional model assets and infrastructure.
- Local container configuration is not a complete production deployment specification.
- Retrieval-augmented knowledge assistance and additional voice integrations remain potential future extensions.

## License and Data Sources

The repository is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.

Third-party datasets, Quran text, tafsir resources, and model assets remain subject to their respective licenses and usage conditions.

Quranic text and religious knowledge must be grounded in appropriate authoritative sources.

---

**Educational disclaimer:** This platform is an educational tool. AI-generated recitation feedback should not replace qualified scholarly guidance or a qualified Quran teacher.
