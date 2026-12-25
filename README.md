# AI Call Center Training Voice Agent

A backend-first, real-time voice training platform that simulates customer-service calls using an AI-powered customer. A trainee speaks with the simulated customer, while the system manages the training scenario, conversation state, session lifecycle, and event history.

> **Project status:** In active development. The backend foundation, scenario and conversation-state components, LiveKit agent integration, and session-event recording are being built incrementally. Recording finalization, transcript finalization, and automated post-call evaluation are planned follow-up workflows and should not be considered complete yet.

---

## Table of Contents

- [Overview](#overview)
- [The Problem](#the-problem)
- [How It Works](#how-it-works)
- [Architecture](#architecture)
- [Core Components](#core-components)
- [Technology Stack](#technology-stack)
- [Current Implementation Status](#current-implementation-status)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Using the API](#using-the-api)
- [Running the LiveKit Agent](#running-the-livekit-agent)
- [Testing](#testing)
- [Project Structure](#project-structure)
- [Development Notes](#development-notes)
- [Roadmap](#roadmap)

---

## Overview

The AI Call Center Training Voice Agent is designed to help call-center representatives practise customer interactions in a realistic, repeatable environment.

Instead of interacting with a generic voice assistant, the trainee speaks with an AI customer whose behaviour is driven by a selected training scenario. A scenario can describe the customer's persona, situation, mood, objectives, and behavioural rules. During the conversation, the application maintains a separate conversation state so that the customer's behaviour can respond to how the trainee handles the situation.

The backend is the control plane for the application. It manages trainees, scenarios, training sessions, and session data. LiveKit provides the real-time room and voice-agent infrastructure. This separation keeps business and scenario logic independent from the real-time media layer.

The initial development focus is the backend and agent workflow. A dedicated frontend is intentionally deferred until the underlying services are stable.

## The Problem

Call-center representatives need opportunities to practise difficult customer interactions, including complaints, refunds, identity verification, and escalations. Repeated practice with human trainers can be difficult to schedule and standardize.

This project aims to provide a consistent simulation environment in which:

- Each practice call is based on a defined scenario.
- The AI behaves like a customer with a particular persona and situation.
- The customer's mood and conversation state can change during the interaction.
- The trainee can practise listening, empathy, clarification, problem-solving, and resolution.
- Session activity can be inspected later through structured event records.

## How It Works

A typical training session follows this flow:

1. An API client requests a training call using a trainee, an active scenario, and a phone number.
2. The backend validates the request and creates a training-session record in PostgreSQL.
3. The backend dispatches a LiveKit agent job with the required session metadata.
4. The agent worker loads the training session and its scenario from the database.
5. The worker builds the scenario-specific customer agent and starts a LiveKit session.
6. The trainee joins the LiveKit room or connects through the configured telephony/SIP path.
7. The voice pipeline processes the trainee's speech, generates a scenario-aware customer response, and returns audio to the trainee.
8. The conversation-state engine tracks relevant state changes and completed objectives. The agent can also invoke supported tools when the scenario requires them.
9. The application records useful session events, such as participant joins, speech transcripts, state changes, tool execution, interruptions, and call closure.
10. The session lifecycle is updated as the call progresses or fails.

The planned post-call flow will finalize recordings and transcripts, then use the scenario's evaluation criteria and the conversation evidence to generate a structured training assessment. Those post-call workflows are not yet represented as completed functionality.

## Architecture

```mermaid
flowchart TD
    Client[Admin or API Client] --> API[FastAPI Control Plane]
    API --> DB[(PostgreSQL)]
    API --> Dispatch[LiveKit Agent Dispatch]
    Dispatch --> Worker[LiveKit Agent Worker]
    Worker --> Room[LiveKit Room / SIP]
    Trainee[Trainee] <--> Room
    Room <--> Voice[STT / LLM / TTS Voice Pipeline]
    Worker --> Scenario[Scenario Loader and Customer Persona]
    Scenario --> State[Conversation State Engine]
    State --> Worker
    Worker --> Events[Session Event Recorder]
    Events --> DB
    DB -. planned post-call data .-> Storage[Object Storage]
    Storage -. planned transcript / recording artifacts .-> Evaluation[Evaluation Workflow]
    Evaluation -. planned results .-> DB
```

### Architectural principles

- **FastAPI is the application control plane.** It manages API requests and application workflows.
- **LiveKit handles real-time voice infrastructure.** The project integrates with its rooms, agent jobs, participant events, and media pipeline rather than reimplementing them.
- **Scenario logic is separate from LiveKit transport.** Customer behaviour and conversation-state rules should remain independently testable.
- **PostgreSQL stores application data.** This includes trainees, scenarios, sessions, and structured session events.
- **Repositories and services have separate responsibilities.** Repositories handle persistence; services coordinate application use cases.
- **Post-call processing is separate from the real-time agent.** Recording, transcript finalization, and evaluation can be added without making the live conversation responsible for the entire workflow.

## Core Components

### 1. FastAPI Backend

The backend exposes versioned REST endpoints under `/api/v1`. It coordinates trainee and scenario data, call creation, session lifecycle changes, and LiveKit agent dispatch.

### 2. Scenario Engine

A scenario defines the context for a simulated customer interaction. The scenario data is loaded and validated before the agent starts. It provides information such as:

- Customer persona and situation.
- Scenario difficulty.
- Customer objectives and behavioural rules.
- Evaluation criteria for the future post-call assessment.

### 3. Conversation State Engine

The state engine models the evolving interaction independently of LiveKit. The current design includes concepts such as customer mood and patience, identity verification, problem understanding, empathy, resolution, escalation, completed objectives, and conversation turn count.

State transitions are deterministic and testable. For example, an appropriate empathetic response can calm a frustrated customer, while ignoring the customer's problem can increase frustration.

### 4. LiveKit Agent Worker

The agent worker receives a dispatched job, validates its metadata, loads the corresponding training session and scenario, creates the training customer, and starts the LiveKit agent session.

LiveKit is responsible for real-time voice transport and the configured STT, LLM, and TTS integrations. The application supplies the customer persona, scenario context, state, and tool behaviour.

### 5. Session Lifecycle and Event System

Training sessions have persisted lifecycle states. The session-event system creates a structured history for debugging and understanding what happened during a call.

Each stored event includes:

- The associated training-session ID.
- An event type.
- A timezone-aware event timestamp.
- A structured JSON payload.
- A database creation timestamp.

The current event integration covers session creation and agent dispatch at the service level, plus call initiation, participant joins, conversation start, user and agent speech, tool execution, state changes, interruptions, call closure, and supported failure paths in the agent workflow. Event persistence is exposed through create/read repository operations.

### 6. Tools

The agent can be extended with controlled, typed tools for scenario-specific actions. Tool execution is recorded separately from ordinary conversational turns so it can be inspected and debugged.

### 7. Planned Post-Call Processing

Object storage, recording and transcript finalization, and structured evaluation are part of the target architecture. The related completion workflows are still under development. The current repository should not be treated as producing a finalized recording, transcript artifact, or completed trainee score unless those capabilities are added and verified.

## Technology Stack

| Area | Technology |
|---|---|
| Language | Python 3.12 |
| Package and environment management | `uv` |
| Backend API | FastAPI, Uvicorn |
| Validation and configuration | Pydantic, Pydantic Settings |
| Database | PostgreSQL |
| ORM and async database access | SQLAlchemy (async), asyncpg |
| Database migrations | Alembic |
| Real-time voice infrastructure | LiveKit Agents, LiveKit API, LiveKit SIP (when configured) |
| AI voice pipeline | Configurable STT, LLM, and TTS providers |
| Testing | pytest, pytest-asyncio, FastAPI test client |
| Containerization | Docker, Docker Compose |
| Logging | Structured application logging |

---

## Current Implementation Status

The project is being developed in small, testable components. The following reflects the implementation discussed and verified during development; it is not a claim that the full production call-center workflow is complete.

### Implemented foundations

- FastAPI application foundation and versioned API structure.
- PostgreSQL integration using async SQLAlchemy.
- Alembic migration workflow.
- Database models and repository layers for core entities, including trainees/users, scenarios, training sessions, session events, and evaluations.
- Scenario validation and scenario service operations.
- Deterministic conversation-state engine and layered agent prompt construction.
- Call creation service and API validation, including trainee and active-scenario checks.
- LiveKit dispatch integration and an agent worker that loads session/scenario context.
- LiveKit session event handlers for relevant voice/conversation events.
- Session-event model, repository, and asynchronous recorder.
- Structured lifecycle and event tests.
- Docker Compose development setup for PostgreSQL and the backend API.

### Still in development / not yet complete

- End-to-end production telephony/SIP setup and provider-specific configuration.
- A complete recording lifecycle and `RECORDING_COMPLETED` workflow.
- A finalized transcript artifact and `TRANSCRIPT_COMPLETED` workflow.
- Automated post-call evaluation orchestration and `EVALUATION_STARTED` / `EVALUATION_COMPLETED` workflows.
- Storage integration for finalized audio/transcript artifacts.
- A frontend for trainees, trainers, or administrators.
- Production deployment, secrets management, and operational hardening.

Some configuration fields and database structures exist ahead of the workflows that will use them. Their presence alone does not mean the corresponding feature is complete.

---

## Getting Started

### Prerequisites

For local development, install:

- Python 3.12.
- [`uv`](https://docs.astral.sh/uv/).
- Docker Desktop with Docker Compose.
- Git.
- A LiveKit project and configured AI provider credentials for running the real-time agent.
- SIP trunk/provider details if you intend to place real phone calls rather than test through a LiveKit room.

### 1. Clone the repository

```bash
git clone https://github.com/aniket2040/AI-Call-Center-Training-Voice-Agent.git
cd AI-Call-Center-Training-Voice-Agent
```

### 2. Create the environment file

Create a `.env` file in the repository root. Use the [Configuration](#configuration) section as a reference. Do not commit this file or put real credentials in source control.

### 3. Start PostgreSQL and the API with Docker Compose

The current Compose development setup defines PostgreSQL and the FastAPI backend:

```bash
docker compose up --build -d
```

Check the services:

```bash
docker compose ps
```

The PostgreSQL service uses a persistent Docker volume for its development data. The Compose configuration maps the backend to port `8000` and PostgreSQL to port `5432` by default.

### 4. Apply database migrations

Run migrations from the backend container:

```bash
docker compose exec backend alembic upgrade head
```

### 5. Check the API

```bash
curl http://localhost:8000/api/v1/health
curl http://localhost:8000/api/v1/ready
```

The health endpoint reports whether the API process is responding. The readiness endpoint checks the database connection and reports the readiness state.

Interactive API documentation is available at:

```text
http://localhost:8000/docs
```

> **Note:** Starting Docker Compose brings up the backend API and PostgreSQL. The LiveKit agent worker is a separate process and must be started separately when testing agent dispatch and voice sessions.

---

## Configuration

The application loads environment variables from `.env` using Pydantic Settings. `DATABASE_URL` is required by the current settings class. Provider-specific values depend on the LiveKit plugins and external services selected for your environment.

### Application and database

```dotenv
APP_NAME="AI Call Center Training Agent"
APP_ENV=development
DEBUG=true
LOG_LEVEL=INFO

# Local PostgreSQL connection (when running the API outside Docker)
DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5432/ai_call_center
```

When the API runs inside Docker Compose, the database hostname is the Compose service name `postgres`, not `localhost`. The Compose file already supplies an internal database URL for the backend container.

### LiveKit

```dotenv
LIVEKIT_URL=wss://your-livekit-project-url
LIVEKIT_API_KEY=your-livekit-api-key
LIVEKIT_API_SECRET=your-livekit-api-secret
```

### LLM provider

```dotenv
LLM_PROVIDER=your-provider
LLM_MODEL=your-model
LLM_API_KEY=your-api-key
LLM_TEMPERATURE=0.7
LLM_MAX_TOKENS=500
LLM_TIMEOUT=30.0
```

### Speech-to-text (STT)

```dotenv
STT_PROVIDER=your-provider
STT_MODEL=your-model
STT_LANGUAGE=en
STT_API_KEY=your-api-key
```

### Text-to-speech (TTS)

```dotenv
TTS_PROVIDER=your-provider
TTS_MODEL=your-model
TTS_VOICE=your-voice
TTS_LANGUAGE=en
TTS_OUTPUT_FORMAT=pcm
TTS_API_KEY=your-api-key
```

### Turn detection and interruptions

```dotenv
TURN_MIN_ENDPOINTING_DELAY=0.5
TURN_MAX_ENDPOINTING_DELAY=3.0
TURN_INTERRUPTION_ENABLED=true
```

### Object storage (for workflows that use it)

```dotenv
STORAGE_PROVIDER=
STORAGE_BUCKET=
STORAGE_REGION=
STORAGE_ACCESS_KEY=
STORAGE_SECRET_KEY=
```

### Telephony / SIP (for phone-call routing)

```dotenv
SIP_PROVIDER=
SIP_USERNAME=
SIP_PASSWORD=
SIP_HOST=
SIP_OUTBOUND_CALLER_ID=
```

Do not use the development database credentials from the Compose file in production. Use strong credentials, protected secret storage, and provider-specific configuration in deployed environments.

---

## Running the Application

### Run the API locally

After installing the project dependencies and configuring `.env`, the FastAPI application can be run directly with Uvicorn:

```bash
uv run uvicorn backend.app.main:app --reload
```

The API will be available at `http://localhost:8000` unless the host or port is changed.

### Run the agent worker

With the API, database, and LiveKit/provider configuration available, start the LiveKit agent worker in a separate terminal:

```bash
uv run python -m backend.app.agent_worker dev
```

The LiveKit Agents CLI uses the `dev` mode for local development. The worker must be connected to the same LiveKit project configured in the backend. Confirm the command and any provider plugin requirements against the current dependency/configuration in the repository if the worker launch interface changes.

### Run dependencies locally with `uv`

If you prefer not to run the backend container, create a virtual environment and install the pinned requirements:

```bash
uv venv
uv pip install -r requirements.txt
```

On Windows PowerShell, activate it with:

```powershell
.\.venv\Scripts\Activate.ps1
```

Then use the local API and worker commands above. Make sure PostgreSQL is running and that `DATABASE_URL` points to the correct database host.

---

## Using the API

The main call-creation endpoint is:

```http
POST /api/v1/calls
Content-Type: application/json
```

It expects an existing trainee, an active scenario, and a valid phone number. A basic request has this shape:

```json
{
  "trainee_id": "<trainee-id>",
  "scenario_id": "<scenario-id>",
  "phone_number": "+<country-code><phone-number>"
}
```

Example using `curl`:

```bash
curl -X POST "http://localhost:8000/api/v1/calls" \
  -H "Content-Type: application/json" \
  -d '{
    "trainee_id": "<trainee-id>",
    "scenario_id": "<scenario-id>",
    "phone_number": "+10000000000"
  }'
```

Replace the example values with IDs and phone numbers from your own development database. The API validates the trainee and scenario before initiating the call workflow. A real outbound call additionally depends on correctly configured LiveKit and SIP routing.

The current health/readiness endpoints are:

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/v1/health` | API health check |
| `GET` | `/api/v1/ready` | Readiness check, including database connectivity |
| `POST` | `/api/v1/calls` | Validate and create a training-call/session workflow |

Use the interactive API documentation at `/docs` to inspect the routes and request/response schemas exposed by the running application. Do not assume every endpoint in the long-term plan is already available.

---

## Testing

Run the test suite from the repository root:

```bash
uv run pytest
```

For more detailed output:

```bash
uv run pytest -v
```

The tests cover areas such as:

- Conversation-state transitions and serialization.
- Agent prompt construction.
- Scenario validation and service behaviour.
- Database models and repository operations.
- Session lifecycle transitions.
- Call service and API validation.
- Session-event recording and agent event handlers.

The tests do not replace an end-to-end verification of a real phone call. LiveKit credentials, provider availability, SIP routing, and the relevant external services are required for that.

---

## Project Structure

The codebase is organized around the backend application and its tests. The following is a guide to the key areas rather than an exhaustive listing of every file:

```text
.
├── backend/
│   └── app/
│       ├── agents/
│       │   ├── state/              # Conversation state and event definitions
│       │   ├── session_event_recorder.py
│       │   ├── session_loader.py   # Load and validate session/scenario context
│       │   └── training_customer.py# LiveKit customer agent and event handlers
│       ├── db/                     # Async SQLAlchemy engine and sessions
│       ├── models/                 # SQLAlchemy database models
│       ├── repositories/           # Persistence operations
│       ├── services/               # Application use cases and LiveKit dispatch
│       ├── schemas/                # Request/response validation
│       ├── config.py               # Environment-based settings
│       ├── main.py                 # FastAPI application
│       └── agent_worker.py         # LiveKit agent worker entry point
├── alembic/                        # Database migrations
├── tests/                          # Unit, API, repository and agent tests
├── docker-compose.yml              # Local PostgreSQL and API services
├── requirements.txt
├── pyproject.toml
└── README.md
```

Some directories and files may evolve as the implementation progresses. Consult the repository itself for the authoritative current tree.

---

## Development Notes

- Keep scenario and state-engine logic independent of LiveKit-specific classes wherever possible.
- Keep database operations in repositories and application coordination in services.
- Keep external provider credentials in environment variables; never commit `.env`.
- Add tests for new lifecycle transitions and event handlers.
- Persist only events that correspond to actual application or LiveKit activity. Do not create completion events for workflows that do not exist yet.
- The session event repository currently exposes create/read operations. The event recorder is intended to provide a useful debugging trail for each training session.
- Do not store audio binaries directly in PostgreSQL; the target design uses object storage for audio and other larger artifacts.

## Roadmap

The planned direction includes:

1. Complete the real-time training-call experience and provider/SIP setup.
2. Finalize call recording and artifact storage.
3. Finalize and expose session transcripts.
4. Implement post-call evaluation using scenario criteria and transcript evidence.
5. Expose completed session results and evaluation feedback through APIs.
6. Add a trainer/administrator interface after the backend workflow is stable.
7. Harden deployment, monitoring, security, and operational reliability.

---

## License

No license information has been specified in this README yet. Add a `LICENSE` file before describing the repository as open source or granting reuse permissions.
