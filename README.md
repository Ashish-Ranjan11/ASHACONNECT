<div align="center">

# ASHACONNECT

### Voice-first healthcare operations for India's frontline health workers.

**ASHA Workflow Automation & Management System (AWAMS)**

[![Gemini Live](https://img.shields.io/badge/Gemini_Live-Native_Audio-4285F4?style=flat-square&logo=google&logoColor=white)](voice-service/app/agent/live_router.py)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=flat-square&logo=fastapi&logoColor=white)](backend/)
[![React](https://img.shields.io/badge/React-Frontend-20232A?style=flat-square&logo=react&logoColor=61DAFB)](frontend-redesigned/)
[![Python](https://img.shields.io/badge/Python-Voice_%26_Automation-3776AB?style=flat-square&logo=python&logoColor=white)](voice-service/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-Data_Layer-BB0000?style=flat-square)](backend/app/models.py)

[Explore ASHA AI](#asha-ai--the-live-voice-agent) · [Core modules](#one-platform-connected-care) · [Architecture](#system-architecture) · [Run locally](#run-locally)

<img src="frontend-redesigned/public/images/asha-community-voice.jpg" alt="Community health worker outreach — platform design imagery" width="680"/>

*Less time on registers. More time for people.*

</div>

---

## The problem we're solving

Accredited Social Health Activists (ASHAs) form a vital link between communities and India's public healthcare system. Their work includes household visits, maternal care, immunization follow-ups, health awareness and reporting to Primary Health Centres (PHCs).

Fragmented registers, repetitive data entry and missed follow-ups make these everyday workflows harder than they need to be. ASHACONNECT brings them together in a responsive, role-based workspace — and adds a conversational AI layer that lets workers carry out supported operations using natural speech rather than navigating multiple forms.

> **An operational voice agent, not just a healthcare chatbot.** ASHA AI connects natural-language requests to authenticated backend actions and returns results from the application's records.

## ASHA AI — the live voice agent

The central technical contribution is an independent Python voice service integrating **Google Gemini Live**, bidirectional WebSocket streaming and backend function calling.

<details open>
<summary><b>What the agent can do</b></summary>

| Workflow | Supported voice actions |
|:--|:--|
| **Beneficiary management** | Search by spoken name, fetch verified profiles, list, register, update and delete beneficiaries |
| **Appointments** | Retrieve schedules and create appointments |
| **Maternal care** | Retrieve and create pregnancy records |
| **Immunization** | Retrieve vaccine records and create new immunization entries |
| **Reporting** | Generate individual, family and PHC summary reports; retrieve report history |
| **Care automation** | Check reminder status, trigger scans, view queued messages and mark messages as sent |

The live service exposes a restricted set of tool declarations. Operations outside that set are not presented as available voice capabilities.

</details>

### From speech to a real healthcare action

```mermaid
flowchart LR
    A["ASHA worker<br/>Microphone"] <-->|"PCM audio / transcripts"| B["React voice dock"]
    B <-->|"Authenticated WebSocket"| C["FastAPI voice service"]
    C <-->|"Native audio / function calls"| D["Gemini Live"]
    C --> E["Allow-listed action gateway"]
    E -->|"Resolve names / call API"| F["AWAMS backend"]
    F <--> G[("Healthcare records")]
    F -->|"Verified result"| E
    E -->|"Tool response"| C
```

- **Real-time native audio:** microphone input is converted to 16 kHz PCM and streamed to Gemini Live; audio responses and transcripts return over the same connection.
- **Multilingual interaction:** the agent is instructed to adapt to Hindi, Hinglish, English and Nepali.
- **Database grounding:** the tool layer resolves spoken beneficiary names using normalized matching and requests clarification when a match is ambiguous.
- **Context-aware conversation:** agent instructions preserve the most recently resolved beneficiary across follow-up requests and avoid asking workers for internal database IDs.
- **Authenticated execution:** the voice connection validates the staff token against the backend, and subsequent actions use that authorization.
- **Operation feedback:** the interface shows transcripts, voice session state and operation receipts. Instructions require confirmation for destructive actions and prohibit claiming success before a tool succeeds.

### Example interaction

> Illustrative conversation using fictional data, not a recorded evaluation.

| Worker | ASHA AI |
|:--|:--|
| “Kal ke appointments batao.” | Retrieves the appointment schedule from the backend. |
| “Sita Devi ka profile dikhao.” | Resolves the name and retrieves the matching record within the worker's access scope. |
| “Unka routine check-up kal 10 baje schedule karo.” | Uses the resolved beneficiary, asks for any missing required detail, and creates the appointment if successful. |
| “Unka health report bhi banao.” | Requests an individual PDF report through the care automation API. |

**Implementation:** [Live WebSocket router](voice-service/app/agent/live_router.py) · [Action gateway & name resolution](voice-service/app/agent/tools/asha.py) · [Voice interface](frontend-redesigned/src/components/VoiceAgent.jsx)

## One platform. Connected care.

| Care workflow | What ASHACONNECT provides |
|:--|:--|
| Beneficiary & household portfolios | Register beneficiaries; organize individual and family records; track assigned populations |
| Maternal & child health | Pregnancy registration, ANC tracking, expected delivery dates, risk flags and immunization records |
| Scheduling & follow-ups | Appointments, care events, vaccine due dates, task tracking and follow-up queues |
| Field operations | Community events, notices, outreach activities, emergency SOS and location recording |
| Monitoring | Dashboard indicators, high-risk case visibility, missed immunization tracking and workload views |
| Care automation | Individual and family PDFs, PHC-level summaries, reports history, reminder scans and outbound message management |
| Access management | Staff authentication, role-based access controls, worker administration and audit records |

## Role-based workspaces

| ASHA worker | PHC administrator | Supervisor |
|:--|:--|:--|
| Assigned beneficiary records | PHC-level worker management | Village-wise field monitoring |
| Daily care and appointment queue | PHC risk summary and SOS activity | ASHA worker performance |
| Voice-assisted operations | Worker and audit-log views | Supervision alerts and PHC-scoped risk visibility |

The backend also contains a family/beneficiary authentication and portfolio layer. The current visible frontend focuses on staff operations rather than exposing a separate family portal.

[Role workspace source](frontend-redesigned/src/role-workspace.jsx) · [Access controls](backend/app/deps.py) · [Security administration](backend/app/routers/security_admin.py)

## Care automation

Care Automation turns recurring administrative work into a focused workflow with four sections:

| Generate Reports | Send Reminders | Message Queue | Report History |
|:--|:--|:--|:--|
| Individual, household and PHC summaries | Scan upcoming and due care records | Review prepared messages and update delivery status | Retrieve generated PDFs |

```mermaid
flowchart TB
    A["Appointments"] --> D["Reminder scanner"]
    B["Immunization schedules"] --> D
    C["Pregnancy follow-ups / care events"] --> D
    T["Scheduled scan or manual trigger"] --> D
    D --> E["Duplicate prevention"]
    E --> F["Outbound message queue"]
    F --> G["WhatsApp-ready link / staff action"]
    H["Beneficiary + family records"] --> I["ReportLab PDF generation"]
    I --> J["Report history"]
    I --> F
```

The FastAPI application includes an in-process scheduler, enabled by default and configured to run every 3,600 seconds. It scans care records and creates reminder events while preventing duplicates through stored event records.

**Delivery distinction:** WhatsApp-ready messages are prepared in an outbound queue. Direct WhatsApp Cloud API, SMS or other provider-based automated delivery is not presented as an implemented integration.

[Care automation API](backend/app/routers/care_automation.py) · [Reminder engine](backend/app/services/reminder_engine.py) · [Automation workspace](frontend-redesigned/src/care-automation.jsx)

## System architecture

ASHACONNECT uses three independently runnable application layers, keeping real-time AI interactions separate from the core healthcare API.

```mermaid
flowchart TB
    subgraph UI["Presentation"]
        R["React + Vite<br/>Staff workspace & voice dock"]
    end
    subgraph SERVICES["Application services"]
        V["Voice service<br/>FastAPI / Gemini Live"]
        A["AWAMS API<br/>FastAPI / JWT / RBAC"]
        M["Care automation<br/>Scheduler / PDF reports"]
    end
    subgraph DATA["Persistence"]
        DB[("SQLAlchemy<br/>SQLite by default")]
        PDF["Generated PDF files"]
    end
    G["Google Gemini Live API"]
    R <-->|"HTTP REST"| A
    R <-->|"WebSocket"| V
    V <--> G
    V -->|"Authorized tool calls"| A
    A <--> DB
    A <--> M
    M --> DB
    M --> PDF
```

### Technology stack

| Layer | Technologies |
|:--|:--|
| Conversational AI | Gemini Live native audio, Google Gen AI SDK, function calling, name resolution |
| Voice transport | WebSocket, Web Audio API, PCM audio, live transcription |
| Frontend | React 18, Vite, JavaScript, responsive CSS |
| Backend | Python, FastAPI, Pydantic, HTTPX, Uvicorn |
| Data | SQLAlchemy ORM, SQLite default, configurable database URL |
| Security | JWT, password hashing, role-based dependencies, audit logging |
| Automation | Python reminder scheduler, ReportLab PDF generation, outbound message queue |

The codebase includes additional Indic speech-recognition and TTS components from earlier voice iterations; the active voice interface uses Gemini Live streaming rather than the disabled legacy transcription/audio endpoints.

## Repository tour

```text
ASHACONNECT/
├── backend/
│   ├── app/
│   │   ├── main.py                  # Core FastAPI application
│   │   ├── models.py                # Healthcare data models
│   │   ├── deps.py                  # Authentication & role/access scope
│   │   ├── routers/                 # Clinical, operational & admin APIs
│   │   │   └── care_automation.py    # Reports, reminders & message queue
│   │   ├── services/
│   │   │   └── reminder_engine.py
│   │   └── seed.py                  # Local demo database creation
│   └── requirements.txt
├── frontend-redesigned/
│   ├── src/
│   │   ├── components/VoiceAgent.jsx # Real-time voice dock
│   │   ├── role-workspace.jsx       # Staff workspaces
│   │   ├── care-automation.jsx      # Reports & reminder UI
│   │   └── operations-hub.jsx       # Operational workspace
│   └── package.json
├── voice-service/
│   ├── app/
│   │   ├── main.py                  # Voice service entry point
│   │   └── agent/
│   │       ├── live_router.py       # Gemini Live streaming
│   │       └── tools/asha.py        # Database-backed action gateway
│   └── requirements.txt
├── docs/                            # Engineering build log
└── architecture.pdf
```

## Run locally

Install Git, Python and Node.js (20 recommended by the repository workflow). Run the three services in separate terminals.

```bash
git clone https://github.com/Ashish-Ranjan11/ASHACONNECT.git
cd ASHACONNECT
```

### 1. Healthcare backend — port 8000

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

Set a unique `SECRET_KEY` in `backend/.env` and use a local database for development.

```bash
# Optional: initialize a disposable local demo database.
# WARNING: seed.py drops and recreates tables; never run against a real database.
python -m app.seed
python -m uvicorn app.main:app --reload --port 8000
```

Interactive API docs: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

### 2. Gemini voice service — port 8010

From the repository root, in a second terminal:

```bash
cd voice-service
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt

export GEMINI_API_KEY="your-own-api-key"
export ASHA_BACKEND_URL="http://127.0.0.1:8000"
export FRONTEND_ORIGIN="http://localhost:5173"
python -m uvicorn app.main:app --port 8010
```

Set `GEMINI_LIVE_MODEL` if you need to select a different compatible Live model available to your Google Gen AI account. Do not commit API keys.

### 3. Staff workspace — port 5173

From the repository root, in a third terminal:

```bash
cd frontend-redesigned
npm install
```

Create `frontend-redesigned/.env.local`:

```dotenv
VITE_API_URL=http://127.0.0.1:8000
VITE_VOICE_API_URL=http://127.0.0.1:8010
```

```bash
npm run dev
```

Open [http://localhost:5173/ASHACONNECT/](http://localhost:5173/ASHACONNECT/). For local test credentials, see [the demo seed script](backend/app/seed.py). Use a seeded staff account and grant microphone access to try ASHA AI.

<details>
<summary><b>Configuration reference</b></summary>

| Variable | Service | Purpose |
|:--|:--|:--|
| `DATABASE_URL` | Backend | Database connection; defaults to local SQLite |
| `SECRET_KEY` | Backend | JWT signing |
| `FRONTEND_ORIGIN` | Backend / voice | Allowed frontend origin |
| `GEMINI_API_KEY` | Voice | Server-side Gemini API authentication |
| `GEMINI_LIVE_MODEL` | Voice | Compatible native-audio Live model |
| `ASHA_BACKEND_URL` | Voice | AWAMS API origin |
| `VITE_API_URL` | Frontend | Healthcare backend origin |
| `VITE_VOICE_API_URL` | Frontend | Voice service origin |
| `ASHACONNECT_REMINDER_SCHEDULER` | Backend | Enable/disable scheduler (default: 1) |
| `ASHACONNECT_REMINDER_INTERVAL_SECONDS` | Backend | Reminder scan interval (default: 3600) |

</details>

## Documentation and project status

- [Architecture document](architecture.pdf)
- [Role dashboard and automation build log](docs/ROLE_DASHBOARD_BUILD_LOG.md)
- [Healthcare API entry point](backend/app/main.py)
- [Voice API entry point](voice-service/app/main.py)

This is an engineering project and demonstration platform. It is not a validated clinical diagnostic system. Live voice functionality depends on a compatible Gemini model, credentials and connectivity. The local scheduler, database and messaging approach would require production hardening, privacy review and testing before handling real patient information.

### Next steps

- Provider-backed WhatsApp/SMS delivery with delivery receipts.
- Production-grade background scheduling and database migration.
- Expanded end-to-end tests and evaluation of multilingual voice action accuracy.
- Greater support for intermittent connectivity and accessible field workflows.
- Clinical governance, privacy protections and security review before real-world rollout.

---

<div align="center">

**Developed by Ashish Ranjan and team**

Sikkim Manipal Institute of Technology · ASHA Workflow Automation & Management System

*Building technology around the people delivering care.*

</div>
