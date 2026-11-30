<div align="center">

# 🚀 Base AI Server

**Production-Ready Async AI Backend Scaffold**  
*Multi-LLM Streaming · DDD Domain Modules · End-to-End OpenTelemetry · SaaS Auth & Billing*

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776ab?style=for-the-badge&logo=python&logoColor=white)](#quick-start)
[![FastAPI](https://img.shields.io/badge/FastAPI-Async%20SSE-009688?style=for-the-badge&logo=fastapi&logoColor=white)](#architecture)
[![Data](https://img.shields.io/badge/PostgreSQL%2016%20%2B%20Redis%207-Async%20Pools-336791?style=for-the-badge&logo=postgresql&logoColor=white)](#quick-start)
[![Observability](https://img.shields.io/badge/OpenTelemetry-Jaeger%20%2B%20Loguru-f5a800?style=for-the-badge&logo=opentelemetry&logoColor=white)](#architecture)
[![Taskiq](https://img.shields.io/badge/Taskiq-Distributed%20Queue-6f42c1?style=for-the-badge)](#architecture)

[Core Capabilities](#core-capabilities) · [Architecture](#architecture) · [Domain Services](#domain-services) · [Quick Start](#quick-start) · [Extensibility](#extensibility)

</div>

---

## 🎯 Overview

**Base AI Server** is a modular, production-grade backend foundation for building commercial LLM & Agentic applications. Designed with **Domain-Driven Design (DDD)**, it ships out of the box with multi-provider LLM streaming, SaaS authentication & subscription gating, Redis write-behind session buffering, distributed Taskiq background workers, and full cross-process OpenTelemetry observability.

---

## ✨ Core Capabilities

- **Multi-Provider LLM & Tool Engine**: Unified SSE streaming protocol and Function Calling registry across **OpenAI**, **Google Gemini**, and **Qwen** with pooled async clients.
- **SaaS-Ready Auth & Monetization**: Complete JWT dual-token authentication, Redis-backed rate limiting, and a centralized **Subscription Service** governing commercial tiers, quotas, token pricing, and tool whitelists.
- **Ultra-Low-Latency Session Buffering**: Serves conversation context from **Redis** with lock-protected PostgreSQL fallback, and offloads persistence via a write-behind buffer dispatched to **Taskiq** workers after streaming completes.
- **Cross-Process Distributed Tracing**: Automatic **OpenTelemetry** (`OTLP gRPC` → Jaeger) instrumentation + **Loguru** structured JSON logging with live `trace_id` injection — seamlessly propagated from FastAPI HTTP requests into background Taskiq workers.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    C["Client / Web App"] -->|"HTTPS / SSE"| API

    subgraph API["FastAPI Gateway (app/api/v1)"]
        direction TB
        MW["OTel Trace + Loguru Patcher<br/>JWT Auth & Rate Limiter"]
        DI["IoC Dependency Hub<br/>(app/dependencies.py)"]
        MW --> DI
    end

    subgraph DDD["Domain Services"]
        direction TB
        SS["SessionService<br/>Context & YAML Prompts"]
        SUB["SubscriptionService<br/>Plans · Quotas · Pricing"]
        CS["ChatService<br/>OpenAI · Gemini · Qwen · Tools"]
        SS --> SUB --> CS
    end

    subgraph INFRA["Data · Queue · Observability"]
        direction TB
        RD[("Redis 7<br/>Hot Cache & Write Buffer")]
        TQ["Taskiq Worker<br/>OTel Trace-Propagated Tasks"]
        PG[("PostgreSQL 16<br/>Async SQLAlchemy")]
        JG["Jaeger UI<br/>Distributed Traces"]
        RD -->|"Buffer Flush (.kiq)"| TQ --> PG
    end

    API --> DDD
    CS -.->|"Low-Latency SSE Stream"| C
    SS <--> RD
    API -.->|"OTLP gRPC"| JG
    TQ -.->|"Same trace_id"| JG
```

---

## 🧩 Domain Services

Each domain module is self-contained with its own repository, tasks, tests, and documentation:

| Service | Responsibility | Docs |
| :--- | :--- | :---: |
| **Auth Service** | Registration, email verification, JWT dual-token issuance/refresh, password reset, and API rate limiting. | [README](./app/auth_service/README.md) |
| **Chat Service** | Multi-LLM client pools (OpenAI, Gemini, Qwen), unified SSE streaming protocol, and local Function Calling tools. | [README](./app/chat_service/README.md) |
| **Subscription Service** | Single source of truth for LLM unit pricing, commercial tiers (Free / Pro), quotas, discounts, and model/tool access control. | [README](./app/subscription_service/README.md) |
| **Session Service** | Chat history orchestration with Redis write-behind buffering, Taskiq async DB flush, and YAML/Markdown system prompt loading. | [README](./app/session_service/README.md) |

---

## 🚀 Quick Start

### 1. Configure Environment & Start Infrastructure

```bash
cp .env.example .env
docker compose up -d
```

> Starts **PostgreSQL 16** (`:5432`), **Redis 7** (`:6379`), and **Jaeger All-in-One** (`http://localhost:16686`).

### 2. Install Dependencies & Launch Services

```bash
# Install dependencies via uv
uv sync --extra dev

# Start FastAPI server
uv run uvicorn app.main:app --reload

# Start Taskiq async worker (in a separate terminal)
uv run taskiq worker app.taskiq:broker
```

### 3. Run Test Suite

```bash
# Unit & Testcontainers integration tests
uv run pytest
```

---

## 📂 Repository Structure

```text
├── app/
│   ├── api/v1/                 # Versioned HTTP & SSE API routers
│   ├── core/                   # Config, Lifespan, OTel Tracing, Loguru, PG/Redis Pools, Taskiq Middleware
│   ├── auth_service/           # JWT auth, verification, rate limiting
│   ├── chat_service/           # Multi-LLM providers, streaming, Function Calling
│   ├── session_service/        # Redis-buffered sessions & YAML/MD personas
│   ├── subscription_service/   # Commercial tiers, quotas & token billing registry
│   ├── dependencies.py         # FastAPI IoC dependency injection hub
│   ├── main.py                 # FastAPI application entrypoint
│   └── taskiq.py               # Distributed Taskiq broker & OTel middleware
├── test/                       # Unit & Testcontainers integration tests
├── docker-compose.yaml         # Local PostgreSQL 16 + Redis 7 + Jaeger stack
└── pyproject.toml              # Project metadata & uv dependencies
```

---

## 🔌 Extensibility

- **Add a New LLM Provider**: Subclass the provider interface in `app/chat_service/` and register its pricing in `MODEL_REGISTRY` inside `app/subscription_service/`.
- **Add Async Background Jobs**: Decorate any coroutine with `@broker.task` and dispatch via `.kiq()` — distributed execution and `trace_id` propagation work automatically.
- **Hot-Add Agent Personas**: Drop a YAML-frontmatter Markdown prompt file into `app/session_service/` to register a new specialized persona on startup.
