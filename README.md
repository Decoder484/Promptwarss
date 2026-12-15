# EventForge AI — Agent Trio Event Planner

An adversarial multi-agent event engineering platform powered by **Google Gemini (`gemini-2.5-flash`)** and **FastAPI**. Instead of generating fragile single-prompt itineraries, three specialized agents — **Mastermind**, **Workhorse**, and **Devil's Advocate** — collaborate over a real-time **Server-Sent Events (SSE)** pipeline backed by deterministic math and schedule-overlap verification.

---

## Problem Statement

Event organizers (college clubs, startups, community leads, families) spend hours juggling disconnected spreadsheets for schedules, vendor budgets, safety permits, and checklists. Standard single-shot LLM chatbots routinely hallucinate **budgets that do not add up**, **overlapping time slots**, and **missing safety/logistics essentials** (first aid, power backup, permits, cleanup).

**EventForge AI** solves this by pairing **role-based AI agent collaboration** with **deterministic Python guardrails (`hard_checks`)**.

---

## Agent Trio Architecture

```mermaid
flowchart LR
    U["User Brief + Constraints"] --> M["Mastermind Agent\n(Task Decomposition)"]
    M --> W["Workhorse Agent\n(Schedule, Budget, Checklist, Risks)"]
    W --> H["Deterministic Hard Checks\n(Exact INR Sum + Zero Overlaps)"]
    H --> D["Devil's Advocate Agent\n(Safety, Quantity & Cost Audit)"]
    D -- "Issues Found (Round 1-3)" --> W
    D -- "Approved (0 High Issues)" --> O["Verified Event Blueprint + Exports"]
```

### Roles
1. **Mastermind (Planning Lead):** Breaks the user's event type, guest count, budget, venue setting, and notes into 3 scoped workstreams (`schedule`, `budget`, `checklist`) with explicit constraints and completion criteria.
2. **Workhorse (Operations Architect):** Generates an executable 24-hour chronological run-of-show, an itemized INR budget allocation, a guest-scaled checklist, and a venue-aware risk matrix.
3. **Devil's Advocate + `hard_checks` (Adversarial Auditor):** Validates exact rupee totals (`sum == budget`), checks strict `HH:MM` chronological non-overlapping slots, and audits for missing essentials (venue, food/hydration, AV/power backup, permits, first aid, cleanup). Loops up to 3 rounds until verified.

---

## Key Features

- **Live SSE Agent Debate Stream (`/plan/stream`):** Watch Mastermind, Workhorse, and Devil's Advocate collaborate round-by-round in real time.
- **Deterministic Verification Badges:** Guarantees `100% Budget Balanced` (exact INR match) and `0 Schedule Overlaps`.
- **Interactive Budget Donut Chart & KPIs:** Visual SVG breakdown, category percentages, and live **Cost per Guest** metric.
- **What-If Plan Refiner (`/refine/stream`):** Ask follow-up modifications (e.g., *"Add a DJ afterparty"* or *"Switch to 100% vegetarian catering"*) and re-run verification automatically.
- **Interactive Readiness Checklist:** Check off tasks with a live readiness percentage bar, filter by priority (`high`/`medium`/`low`), and add custom team tasks.
- **Risk & Contingency Matrix:** Proactive mitigations tailored to Indoor, Outdoor, or Hybrid venues.
- **Interactive Demo Mode + BYOK:** Run the complete multi-round agent workflow offline without an API key, or use your server/session `GEMINI_API_KEY` for live `gemini-2.5-flash` generation.
- **Multi-Format Export & Local History:** Export to **Markdown (`.md`)**, **CSV**, **JSON**, **Print / Save PDF** (`@media print` dossier), and save/reload plans via `localStorage`.
- **Dark & Light Studio Theme:** Responsive UI with 1-click theme switching and quick-fill presets.

---

## Project Structure

```text
Promptwarss/
├── app.py                # FastAPI server, SSE streaming, health & static routes
├── agents.py             # Agent Trio prompts, Gemini client, hard_checks & demo engine
├── static/
│   ├── index.html        # Studio UI layout & modals
│   ├── styles.css        # Responsive Dark/Light theme & print stylesheet
│   └── app.js            # SSE stream parser, SVG donut chart, exports & local history
├── tests/
│   └── test_agents.py    # Unit & API tests (unittest + FastAPI TestClient)
├── Dockerfile            # Production container image (Python 3.11-slim + Uvicorn)
├── requirements.txt      # fastapi, uvicorn, google-genai, pydantic
├── .env.example          # Environment variable template
└── README.md             # Project documentation
```

---

## Quick Start

### 1. Local Python Setup

```bash
git clone https://github.com/devashreeshahakar/Promptwarss.git
cd Promptwarss
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Set your Gemini API key (optional — Demo Mode works even without a key):

```bash
# Windows PowerShell
$env:GEMINI_API_KEY="your_gemini_api_key"

# macOS / Linux
export GEMINI_API_KEY="your_gemini_api_key"
```

Run the server:

```bash
uvicorn app:app --reload --port 8000
```

Open **http://localhost:8000** in your browser (or **http://localhost:8000/docs** for interactive OpenAPI/Swagger docs).

### 2. Docker Setup

```bash
docker build -t eventforge-ai .
docker run -p 8080:8080 -e GEMINI_API_KEY=your_gemini_api_key eventforge-ai
```

### 3. Running Unit & API Tests

```bash
python -m unittest discover -s tests -v
```

---

## API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Serves the interactive EventForge AI studio UI |
| `GET` | `/health` | Returns service readiness and `gemini_configured` status |
| `POST` | `/plan` | Runs the Agent Trio synchronously and returns verified JSON plan + log |
| `POST` | `/plan/stream` | Streams live SSE progress events from Mastermind, Workhorse, and Devil's Advocate |
| `POST` | `/refine` | Applies a What-If refinement instruction and re-verifies the plan |
| `POST` | `/refine/stream` | Streams live refinement and Devil's Advocate re-audit over SSE |

Optional request header for Bring-Your-Own-Key: `X-Gemini-Api-Key: <your-key>`.

---

## 2-Minute Demo Video Guide (For Submission)

1. **Intro (0:00–0:20):** Show the EventForge AI header and explain the 3-agent architecture (Mastermind, Workhorse, Devil's Advocate).
2. **Preset & Live Stream (0:20–0:55):** Click **College Tech Fest**, click **Launch Agent Trio**, and highlight the live Agent cards and Devil's Advocate catching & fixing Round 1 issues.
3. **Interactive Visuals (0:55–1:25):** Walk through the **Budget SVG Donut Chart** (`100% Budget Balanced`), **Run-of-Show Timeline** (`0 Overlaps`), and **Interactive Checklist** progress bar.
4. **What-If Refiner & Export (1:25–2:00):** Click **+ DJ Afterparty** in the What-If Refiner, verify the updated timeline, and demonstrate **Export Markdown / Print PDF** and **Saved History**.
