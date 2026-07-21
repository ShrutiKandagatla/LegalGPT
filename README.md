# ⚖️ LawGPT — Indian Law RAG Chatbot

> An AI-powered legal question-answering system grounded exclusively in Indian law documents, featuring a web frontend, mobile app, and a production-ready backend.

[![FastAPI](https://img.shields.io/badge/FastAPI-0.109-009688?logo=fastapi)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)](https://react.dev)
[![React Native](https://img.shields.io/badge/React_Native-Expo-000020?logo=expo)](https://expo.dev)
[![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python)](https://python.org)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)](https://docker.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-336791?logo=postgresql)](https://postgresql.org)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
  - [Backend](#backend)
  - [Frontend (Web)](#frontend-web)
  - [Mobile App](#mobile-app)
  - [Infrastructure & DevOps](#infrastructure--devops)
- [How RAG Works (Core Concept)](#-how-rag-works-core-concept)
- [Project Structure](#-project-structure)
- [API Endpoints](#-api-endpoints)
- [Security Features](#-security-features)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Deployment](#-deployment)
- [Interview Q&A Cheatsheet](#-interview-qa-cheatsheet)

---

## 🧠 Overview

LawGPT answers questions about Indian law by **only** using content from authentic legal documents — it never hallucinates. The system:

- 🔍 **Retrieves** relevant sections from Indian legal documents (IPC, CrPC, CPC, Constitution, etc.)
- 🤖 **Generates** answers strictly from the retrieved context using an LLM
- 📝 **Cites** every answer with the exact legal section reference
- 💬 **Remembers** conversation context across a session
- 🔒 **Never** makes up laws that don't exist in the source documents

**Data Sources Covered:**

| Document | Description |
|---|---|
| Indian Penal Code (IPC) | Criminal offences and punishments |
| Code of Criminal Procedure (CrPC) | Criminal process and procedure |
| Code of Civil Procedure (CPC) | Civil litigation procedure |
| Constitution of India | Fundamental rights and duties |
| Various Indian Acts | Other statutory legislation |

---

## 🏗️ Architecture

```
┌────────────────────────────────────────────────────────┐
│                     CLIENTS                            │
│  ┌──────────────────┐      ┌──────────────────────┐   │
│  │  Web (React/Vite)│      │ Mobile (React Native) │   │
│  │  Nginx (port 80) │      │    Expo Framework     │   │
│  └────────┬─────────┘      └──────────┬───────────┘   │
└───────────┼────────────────────────────┼───────────────┘
            │ HTTP/REST                  │ HTTP/REST
            ▼                           ▼
┌──────────────────────────────────────────────────────┐
│               BACKEND (FastAPI — port 8000)           │
│                                                       │
│  ┌─────────┐  ┌──────────┐  ┌──────────┐  ┌───────┐ │
│  │  Auth   │  │   Chat   │  │ Retrieval│  │Upload │ │
│  │  (JWT + │  │  Route   │  │  Route   │  │ Route │ │
│  │  OAuth) │  │          │  │          │  │       │ │
│  └────┬────┘  └────┬─────┘  └────┬─────┘  └───┬───┘ │
│       │            │              │              │     │
│       ▼            ▼              ▼              │     │
│  ┌────────────────────────────────────────┐     │     │
│  │           RAG Pipeline                 │     │     │
│  │  1. Embed question (sentence-tfm)      │     │     │
│  │  2. FAISS vector similarity search     │     │     │
│  │  3. Retrieve top-K legal chunks        │     │     │
│  │  4. Augment prompt with context        │     │     │
│  │  5. LLM generates grounded answer      │     │     │
│  └────────────┬───────────────────────────┘     │     │
│               │                                  │     │
│       ┌───────▼────────┐  ┌─────────────────┐   │     │
│       │ LLM Providers  │  │   Vector Store   │   │     │
│       │ - Groq (Llama) │  │ - FAISS (local)  │◄──┘     │
│       │ - Gemini       │  │ - pgvector (DB)  │         │
│       │ - OpenAI       │  └──────────────────┘         │
│       │ - OpenRouter   │                               │
│       └────────────────┘                               │
└────────────────────────┬───────────────────────────────┘
                         │
           ┌─────────────┴──────────────┐
           ▼                            ▼
   ┌───────────────┐           ┌────────────────┐
   │  PostgreSQL   │           │     Redis       │
   │  (User data,  │           │  (Rate limiting,│
   │  chat history)│           │   auth codes)   │
   └───────────────┘           └────────────────┘
```

---

## 🛠️ Tech Stack

### Backend

| Technology | Version | Purpose |
|---|---|---|
| **Python** | 3.10 | Primary backend language |
| **FastAPI** | 0.109 | ASGI web framework — REST API |
| **Uvicorn** | 0.27 | ASGI server to run FastAPI |
| **Pydantic v2** | 2.5 | Data validation and settings management |
| **LangChain** | 0.1 | LLM orchestration framework for RAG pipeline |
| **LangChain-Groq** | 0.0.1 | Groq LLM integration |
| **LangChain-Gemini** | 0.0.6 | Google Gemini integration |
| **LangChain-OpenAI** | 0.0.2 | OpenAI GPT integration |
| **Sentence-Transformers** | 2.3.1 | Local embedding model (all-MiniLM-L6-v2) |
| **FAISS** | >=1.7.4 | Facebook AI Similarity Search — vector DB |
| **pgvector** | >=0.2.4 | PostgreSQL vector extension |
| **SQLAlchemy** | 2.0 | ORM for database interaction |
| **Alembic** | >=1.13 | Database migrations |
| **PostgreSQL** | — | Primary relational database |
| **Redis** | 5.0 | Caching, session storage, rate limiting |
| **PyMuPDF** | >=1.23 | PDF document parsing |
| **python-docx** | 1.1 | Word document parsing |
| **PyJWT** | >=2.8 | JWT token generation/verification |
| **bcrypt** | >=4.1 | Password hashing |
| **deep-translator** | 1.11.4 | Multi-language query translation |
| **Torch** | 2.1 | PyTorch — powers sentence-transformers |
| **Transformers** | 4.36 | Hugging Face model hub |

### Frontend (Web)

| Technology | Version | Purpose |
|---|---|---|
| **React** | 19 | UI component framework |
| **Vite** | 7 | Build tool and dev server (lightning fast) |
| **React Router DOM** | 7 | Client-side routing (SPA navigation) |
| **Lucide React** | 0.562 | Icon library |
| **Nginx** | — | Serves the built React app + reverse proxy to API |

### Mobile App

| Technology | Version | Purpose |
|---|---|---|
| **React Native** | 0.81 | Cross-platform mobile framework |
| **Expo** | 54 | React Native toolchain and runtime |
| **Expo Router** | 6 | File-based routing for React Native |
| **React Navigation** | 7 (Drawer) | Navigation and drawer menu |
| **Expo Secure Store** | 15 | Encrypted JWT token storage |
| **AsyncStorage** | 2.2 | Persistent local key-value store |
| **Expo Document Picker** | 14 | File upload from device |
| **Expo SQLite** | 16 | Local SQLite database |
| **react-native-reanimated** | 4 | Smooth animations |

### Infrastructure & DevOps

| Technology | Purpose |
|---|---|
| **Docker** | Containerisation of backend and frontend |
| **Docker Compose** | Multi-service orchestration (backend + frontend + Redis) |
| **GitHub Actions** (`.github/`) | CI/CD pipelines |
| **GitHub Container Registry** | Hosts Docker images (`ghcr.io`) |
| **Nginx** | Static file serving and API reverse proxy |
| **Alembic** | Database schema versioning and migrations |

---

## 🔄 How RAG Works (Core Concept)

**RAG = Retrieval-Augmented Generation**

```
User Question
      │
      ▼
 ┌─────────────────────────────┐
 │  1. EMBED the question      │  sentence-transformers converts the
 │     → 384-dim vector        │  text into a dense numerical vector
 └──────────────┬──────────────┘
                │
                ▼
 ┌─────────────────────────────┐
 │  2. RETRIEVE top-K chunks   │  FAISS does cosine similarity search
 │     from FAISS index        │  against 1000s of pre-indexed legal
 │                             │  document chunks and returns top 5
 └──────────────┬──────────────┘
                │
                ▼
 ┌─────────────────────────────┐
 │  3. AUGMENT the prompt      │  Retrieved legal text is injected
 │     with retrieved context  │  into a structured system prompt
 └──────────────┬──────────────┘
                │
                ▼
 ┌─────────────────────────────┐
 │  4. GENERATE the answer     │  LLM (Groq/Gemini/OpenAI) generates
 │     strictly from context   │  answer ONLY from the provided legal
 │                             │  text — no hallucinations possible
 └──────────────┬──────────────┘
                │
                ▼
         Answer + Citations
```

The FAISS index is built offline using `scripts/create_embeddings_full.py`, which:
1. Parses PDF/DOCX legal documents
2. Splits them into overlapping chunks (1500 chars, 300 overlap)
3. Embeds each chunk using `sentence-transformers/all-MiniLM-L6-v2`
4. Stores embeddings in a FAISS flat index saved to disk

---

## 📁 Project Structure

```
LegalGPT-main/
├── app/                        # Backend — FastAPI application
│   ├── main.py                 # App entry point, middleware, routes
│   ├── config.py               # Pydantic settings (env vars)
│   ├── api/
│   │   ├── dependencies.py     # JWT auth, DB session injection
│   │   └── routes/
│   │       ├── auth.py         # Register, login, Google OAuth, JWT refresh
│   │       ├── chat.py         # Main chat endpoint (calls RAG pipeline)
│   │       ├── retrieval.py    # Direct semantic search endpoint
│   │       ├── upload.py       # PDF/DOCX upload and indexing
│   │       ├── guides.py       # Legal guides static content
│   │       ├── profile.py      # User profile management
│   │       ├── admin.py        # Admin dashboard routes
│   │       ├── contact.py      # Contact / support messages
│   │       └── health.py       # Liveness and readiness probes
│   ├── core/
│   │   ├── rag_pipeline.py     # Main RAG implementation
│   │   ├── vector_store.py     # FAISS index manager
│   │   ├── pgvector_store.py   # pgvector (PostgreSQL) alternative
│   │   ├── embeddings.py       # Embedding model wrapper
│   │   ├── prompts.py          # System prompts and templates
│   │   ├── memory.py           # Conversation memory management
│   │   ├── translation.py      # Query translation (regional languages)
│   │   └── encryption.py       # Field-level encryption for PII
│   ├── db/
│   │   ├── database.py         # SQLAlchemy engine and session factory
│   │   ├── models.py           # ORM models (User, Chat, Message, etc.)
│   │   └── crud.py             # Database CRUD operations
│   ├── middleware/
│   │   └── security_headers.py # OWASP security headers, CSP
│   ├── schemas/                # Pydantic request/response schemas
│   └── utils/                  # Logging, helpers
│
├── frontend/                   # Web frontend — React + Vite
│   ├── src/
│   │   ├── App.jsx             # Root component with routing
│   │   ├── pages/              # Page-level components
│   │   ├── components/         # Reusable UI components
│   │   ├── contexts/           # React Context (auth, theme)
│   │   ├── services/           # API client (fetch wrappers)
│   │   └── utils/              # Frontend helpers
│   ├── nginx.conf              # Nginx config (SPA fallback + API proxy)
│   └── Dockerfile              # Multi-stage build → Nginx serving
│
├── mobile_app/                 # Mobile — React Native + Expo
│   ├── app/                    # Expo Router file-based routes
│   ├── components/             # Shared mobile components
│   ├── services/               # API client for mobile
│   ├── constants/              # Theme colors, font sizes
│   └── utils/                  # Mobile-specific helpers
│
├── alembic/                    # Database migration scripts
│   └── versions/               # Individual migration files
│
├── scripts/                    # Utility scripts
│   ├── create_embeddings_full.py  # Build FAISS index from documents
│   ├── load_all_datasets.py       # Bulk load legal datasets
│   ├── load_pdf_documents.py      # Parse and chunk PDF files
│   ├── evaluate_rag.py            # RAG quality evaluation
│   └── init_db.py                 # Initialize database schema
│
├── data/
│   └── faiss_index/            # FAISS vector index files (persisted)
│
├── tests/                      # Pytest test suite
├── Dockerfile                  # Backend multi-stage Docker build
├── docker-compose.yml          # Full-stack orchestration
└── requirements.txt            # Python dependencies
```

---

## 🌐 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | API info and available endpoints |
| `GET` | `/health/live` | Liveness probe |
| `GET` | `/health/ready` | Readiness probe |
| `POST` | `/api/v1/auth/register` | User registration |
| `POST` | `/api/v1/auth/login` | Email/password login → JWT |
| `POST` | `/api/v1/auth/google` | Google OAuth 2.0 login |
| `POST` | `/api/v1/auth/refresh` | Refresh JWT access token |
| `POST` | `/api/v1/chat` | Send message → RAG answer |
| `GET` | `/api/v1/chat/history` | Get conversation history |
| `POST` | `/api/v1/retrieve` | Direct semantic document search |
| `POST` | `/api/v1/upload` | Upload PDF/DOCX to knowledge base |
| `GET` | `/api/v1/guides` | Browse legal guides |
| `GET` | `/api/v1/profile` | Get user profile |
| `PUT` | `/api/v1/profile` | Update user profile |
| `GET` | `/api/v1/admin/*` | Admin management routes |
| `POST` | `/api/v1/contact` | Send support message |
| `GET` | `/docs` | Swagger UI (development only) |

---

## 🔒 Security Features

| Feature | Implementation |
|---|---|
| **JWT Authentication** | HS256-signed access (30 min) + refresh tokens (7 days) |
| **Google OAuth 2.0** | Social login via Google's OAuth flow |
| **Password Hashing** | bcrypt with salting |
| **Rate Limiting** | Redis-backed — 100 req/min per IP, burst 20 |
| **CORS** | Strict allowlist — only whitelisted origins |
| **Security Headers** | OWASP-compliant (HSTS, CSP, X-Frame-Options, etc.) |
| **Field Encryption** | AES encryption for sensitive PII fields |
| **Account Lockout** | 5 failed attempts → 15-minute lockout |
| **Non-root Docker** | Container runs as `lawgpt` non-root user |
| **Input Validation** | Pydantic v2 schema validation on all inputs |
| **Error Sanitisation** | Stack traces never leaked in production |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- Node.js 18+
- PostgreSQL (or Docker)
- Redis (or Docker)

### Backend (Local Development)

```bash
# 1. Clone and enter project
git clone <repo-url>
cd LegalGPT-main

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Create .env file
cp .env.example .env
# Edit .env with your API keys and DB credentials

# 5. Run database migrations
alembic upgrade head

# 6. Build FAISS index from legal documents
python scripts/create_embeddings_full.py

# 7. Start the backend server
python run.py
# or: uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Frontend (Local Development)

```bash
cd frontend
npm install
npm run dev
# Opens at http://localhost:5173
```

### Mobile App

```bash
cd mobile_app
npm install
npx expo start
# Scan QR with Expo Go app, or press 'a' for Android / 'i' for iOS
```

### Full Stack with Docker

```bash
# Start everything (backend + frontend + Redis)
docker compose up -d --build

# View logs
docker compose logs -f backend

# Stop
docker compose down
```

---

## 🔧 Environment Variables

Create a `.env` file in the project root:

```env
# Application
APP_ENV=development
DEBUG=true

# LLM Provider (choose one: groq, gemini, openai, openrouter)
LLM_PROVIDER=groq
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=llama-3.1-8b-instant

# Optional LLM alternatives
GOOGLE_API_KEY=your_gemini_api_key
OPENAI_API_KEY=your_openai_api_key

# Database
DATABASE_URL=postgresql://postgres:password@localhost:5432/indian_law_db
DB_PASSWORD=your_db_password

# Redis
REDIS_URL=redis://localhost:6379/0
REDIS_PASSWORD=your_redis_password

# Security (generate strong random values for production)
JWT_SECRET_KEY=your_super_secret_jwt_key
ENCRYPTION_KEY=your_32_byte_encryption_key
API_SIGNING_KEY=your_hmac_signing_key

# Google OAuth
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# Email (Brevo/Sendinblue)
BREVO_API_KEY=your_brevo_api_key
```

---

## 🐳 Deployment

The project is deployed using Docker on a cloud VM:

```bash
# Build and push images to GitHub Container Registry
docker build -t ghcr.io/<user>/legalgpt/backend:latest .
docker push ghcr.io/<user>/legalgpt/backend:latest

# On the VM
docker compose pull
docker compose up -d
```

**CI/CD** via GitHub Actions (`.github/` workflows) handles:
- Automated testing on pull requests
- Building and pushing Docker images on merge to `main`
- Deployment to the production VM

---

## 🎓 Interview Q&A Cheatsheet

### Q: What is RAG and why did you use it?
> **RAG (Retrieval-Augmented Generation)** grounds LLM answers in a specific document corpus. Instead of relying on the LLM's training data (which may be wrong or outdated), we first retrieve relevant chunks from Indian law documents, then pass those chunks as context to the LLM. This prevents hallucination — the LLM can only answer from what we provide.

### Q: What is FAISS and why not just use a regular DB query?
> **FAISS (Facebook AI Similarity Search)** is an optimized library for finding the most similar vectors from a large set. Text is converted to high-dimensional embeddings (numerical vectors), and FAISS does approximate nearest-neighbor search in milliseconds across thousands of documents. A regular SQL `LIKE` query can't understand semantic meaning — "arrest without warrant" and "custodial detention" are the same concept but different words.

### Q: What is an embedding?
> An **embedding** is a dense numerical vector representation of text. The `sentence-transformers/all-MiniLM-L6-v2` model converts text into a 384-dimensional vector where semantically similar sentences are geometrically close. FAISS compares these vectors using cosine similarity.

### Q: Why FastAPI instead of Flask/Django?
> FastAPI is **async-first** (built on ASGI/Starlette), making it better for I/O-heavy operations like LLM API calls. It has **automatic OpenAPI docs**, **Pydantic validation** built-in, and benchmarks show it's one of the fastest Python frameworks. Flask is sync by default; Django is heavier with its own ORM paradigm.

### Q: How does JWT authentication work here?
> On login, the server generates a signed **access token** (expires in 30 min) and a **refresh token** (expires in 7 days) using `PyJWT` with HS256 algorithm. Every protected API call includes `Authorization: Bearer <token>`. The server verifies the signature using the secret key without hitting the database, making auth **stateless and fast**. When the access token expires, the frontend calls `/auth/refresh` with the refresh token to get a new access token.

### Q: What is LangChain and why use it?
> **LangChain** is an orchestration framework for LLM applications. It provides standardized interfaces for different LLM providers (so you can swap Groq to Gemini to OpenAI with one config change), prompt templates, output parsers, and chain composition. It abstracts away provider-specific APIs.

### Q: How do you prevent hallucination?
> Three layers: (1) the **system prompt** explicitly instructs the LLM to only answer from the provided context, (2) the **temperature is set to 0** for deterministic, non-creative output, (3) if no relevant documents are retrieved, the system returns a **fallback response** saying it doesn't have information rather than guessing.

### Q: What is Alembic?
> **Alembic** is a database migration tool for SQLAlchemy. When the database schema changes (new table, new column), instead of manually altering the production DB, you write a migration script. Alembic tracks which migrations have been applied and runs only the new ones. `alembic upgrade head` applies all pending migrations.

### Q: Why Redis?
> Redis is used for (1) **rate limiting** — tracking request counts per IP in a sliding window, and (2) **temporary auth codes** — storing email verification tokens and password reset codes that expire after a few minutes. Redis is ideal because it's in-memory (fast), has native TTL (auto-expiry), and is atomic (no race conditions on counters).

### Q: Why Expo for mobile?
> **Expo** is a toolchain on top of React Native that handles native build configurations, over-the-air updates, and provides a library ecosystem (secure store, document picker, SQLite, etc.) without needing to manage native Xcode/Android Studio projects. **Expo Router** provides file-system-based routing (like Next.js) for React Native.

### Q: What is Docker multi-stage build?
> The `Dockerfile` uses **two stages**: Stage 1 (`builder`) installs all Python dependencies including build tools (gcc, libpq-dev). Stage 2 (`production`) copies only the compiled artifacts from stage 1 into a clean slim image. This produces a smaller final image without build tools, reducing the attack surface and image size.

### Q: Why sentence-transformers instead of an API-based embedding?
> `sentence-transformers/all-MiniLM-L6-v2` runs **completely locally** — zero cost, zero latency to an external API, and no data leaves the server. It's a 80MB model that produces high-quality 384-dim embeddings suitable for semantic search. For very large scale, API-based embeddings (OpenAI/Gemini) are configured as alternatives.

---

## 📄 License

This project is for educational purposes. All legal documents used are from public Indian government sources.

---

*Built with love for accessible Indian legal information*
