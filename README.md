# 🌾 AgriSaathi AI Pro — Punjab, Pakistan

**An AI-powered agricultural assistant and farm-management workspace designed for farmers in Punjab, Pakistan.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-Local%20Database-003B57?logo=sqlite&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Tool%20Integration-15803D)

## Overview

AgriSaathi AI Pro brings agricultural guidance, crop planning, weather information, irrigation estimates, farm records and financial reporting into one laptop-friendly application. It combines seven specialist AI agents with retrieval-augmented generation (RAG), Model Context Protocol (MCP) tools and persistent local records to deliver context-aware assistance.

The project focuses on **wheat, rice, potato and maize**, covering 15 selected locations in Punjab. Farmers can interact with the assistant in Roman Urdu, Urdu, Punjabi or English. Core farm-management features work without an AI API key.

## Problem statement

Farmers often need to combine agricultural knowledge, weather forecasts, field observations, market quotations and financial records to make everyday decisions. AgriSaathi provides a single workspace for these activities, while clearly distinguishing recorded data, estimates and AI-generated guidance.

## Key features

| Module | Capabilities |
| --- | --- |
| AI Assistant | Seven specialist agents, automatic or manual routing, multilingual chat, conversation history and execution traces |
| Knowledge retrieval (RAG) | Local TF-IDF retrieval over agricultural notes, crop guides and uploaded text or Markdown documents |
| Weather & Alerts | Weather forecasts through Open-Meteo |
| Irrigation Advisor | Crop-stage water estimates using reference evapotranspiration, crop coefficients, rainfall and field area |
| Disease Detection | Preliminary crop photograph assessment through a configured DeepSeek vision model |
| Farm Management | Farms, fields, crop stages, expenses, sales, harvests and field notes |
| Crop Planner | Monthly task scheduling, irrigation and scouting reminders recorded in the planner, and task completion |
| Market Prices | Comparison of manually recorded, dated mandi quotations and their sources |
| Reports & Analytics | Yield, recorded financial performance, charts, PDF reports and CSV exports |
| Settings & Memory | Language, crop, location, provider preferences and configurable conversation and profile context |

## System architecture

```mermaid
flowchart TD
    U[Farmer] --> F[React web interface]
    F --> B[FastAPI backend]
    B --> A[Specialist agent routing]
    A --> R[TF-IDF RAG]
    R --> K[Local agricultural knowledge]
    A --> M[MCP tools]
    M --> W[Open-Meteo weather]
    M --> I[Irrigation estimates]
    M --> Q[Recorded mandi quotations]
    A --> L[DeepSeek or Groq chat API]
    B --> V[DeepSeek image assessment]
    B --> S[(SQLite records and memory)]
    B --> P[PDF and CSV reports]
```

The backend serves the compiled React application from the same local origin. AI chat streams execution steps to the interface using NDJSON. Weather, irrigation and market tools are exposed through a FastMCP server and accessed using the MCP SDK. The MCP server also supports stdio transport.

### AI and data workflow

1. The farmer submits a question and selects a crop, location or specialist where relevant.
2. The system routes the question to an appropriate specialist.
3. Relevant local documents and permitted conversation or farm context are retrieved.
4. Relevant MCP tools provide weather information, irrigation calculations or saved mandi quotations.
5. The configured language model generates a response; execution details are available in the interface.
6. Successful conversation turns and explicitly submitted farm records are stored locally.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 18, Vite, Tailwind CSS, Lucide React, Recharts |
| Backend | Python 3.12, FastAPI, Uvicorn |
| AI providers | DeepSeek, Groq |
| Retrieval | TF-IDF, local agricultural documents |
| Tool integration | MCP SDK, FastMCP |
| Database | SQLite |
| Weather | Open-Meteo |
| Reports and images | ReportLab, Pillow |
| Testing | Python unittest, optional Playwright browser checks |

## Getting started

### Prerequisites

- Windows 11 (the provided setup scripts target Windows).
- 64-bit Python 3.12 with the Windows Python Launcher.
- Internet access for first-time dependency installation and external services.
- A DeepSeek or Groq API key for AI chat; a configured vision-capable DeepSeek model for crop photo assessment.
- Node.js 22 and npm only when editing or rebuilding the frontend. A compiled frontend is included.

### 1. Download the project

Clone the repository:

```bash
git clone https://github.com/shazaibdhillon9-crypto/agri_sathi.git
cd agri_sathi
```

Alternatively, download the [AgriSaathi project archive](AgriSaathi_AI_Pro_Punjab%20%281%29.zip) directly.

Extract the **entire** archive and open the extracted `AgriSaathi` folder. The application source is currently distributed inside this ZIP, rather than as individual files in the repository root.

### 2. Install dependencies

Confirm Python is available:

```powershell
py -3.12 --version
```

Double-click `setup_windows.bat` from the extracted project folder. It creates a local virtual environment, installs Python requirements and creates a `.env` file from the example if necessary.

### 3. Configure AI providers

Open the generated `.env` file and configure the provider you intend to use.

```dotenv
DEEPSEEK_API_KEY=
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-flash
VISION_MODEL=deepseek-flash

GROQ_API_KEY=
GROQ_MODEL=openai/gpt-oss-20b
GROQ_BASE_URL=https://api.groq.com/openai/v1
```

These are the defaults documented in the packaged project. Model availability and vision compatibility depend on the provider account and current service support. Select the chat provider in **Settings**, save preferences and restart after changing the environment file. A blank `VISION_MODEL` disables photo analysis.

Never commit real API keys or your private `.env` file to GitHub.

### 4. Launch the application

Double-click `start_windows.bat`. The launcher opens the application in your browser, normally at:

```text
http://127.0.0.1:8000
```

If port 8000 is occupied, use the alternative address printed in the console. Keep the console open while using the application and press Ctrl+C to stop it.

### Manual setup

From the extracted project root in PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env # Only if .env does not already exist
.\.venv\Scripts\python.exe launch.py
```

To rebuild the frontend after editing its source:

```bash
cd frontend
npm ci
npm run build
```

For frontend hot reload, run the FastAPI backend on port 8000 and execute `npm run dev` inside `frontend`. Vite proxies API requests to the local backend.

## Project structure

After extracting the archive:

```text
AgriSaathi/
├── backend/
│   ├── app.py             # FastAPI application and endpoints
│   ├── core.py            # Core application logic
│   ├── services.py        # AI provider and MCP integrations
│   ├── mcp_server.py      # Agricultural MCP tools
│   ├── rag.py             # TF-IDF document retrieval
│   ├── memory.py          # Persistent memory and records
│   ├── guides.json        # Crop guidance and source links
│   └── docs/              # Agricultural reference notes
├── frontend/
│   ├── src/               # React application source
│   ├── public/            # Static assets
│   ├── dist/              # Prebuilt frontend
│   └── package.json
├── tests/
│   ├── test_app.py
│   └── browser_checks.py
├── .env.example
├── requirements.txt
├── launch.py
├── setup_windows.bat
├── start_windows.bat
├── run_tests.bat
└── README.md              # Detailed packaged documentation
```

## Example usage

- **Crop advice:** “Lahore mein meri gandum ko is haftay pani dene se pehle kya check karun?”
- **Farm records:** Create a farm and field, record expenses, sales, harvest weight and harvested acres.
- **Irrigation:** Enter crop stage, reference evapotranspiration, daily rainfall and field area to estimate water requirements.
- **Market comparison:** Record dated local quotes per 40 kg with source names and compare available entries.
- **Reporting:** Export a dated farm summary as PDF or CSV.

## Testing and development

Run the included `run_tests.bat`, or execute the backend test suite from the extracted root:

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

Optional browser regression checks with the application running:

```powershell
.\.venv\Scripts\python.exe -m pip install playwright
.\.venv\Scripts\python.exe -m playwright install chromium
.\.venv\Scripts\python.exe tests\browser_checks.py --url http://127.0.0.1:8000
```

The included tests cover provider errors, chat history, tool calls, weather failures, file upload isolation, image validation, data persistence, cross-origin writes and PDF generation. Live paid AI inference requires valid provider credentials. Test execution is not implied by this README update.

## Data, privacy and limitations

- The application is designed for a personal laptop on loopback, not a hardened public multi-user deployment.
- Farm records are stored in `data/farm.sqlite3`; private uploaded notes are stored in `data/notes`. Stop the application before backing up the data directory.
- AI requests may share selected conversation history, retrieved passages, crop/location and relevant farm context with the configured external provider. Context controls are available in Settings.
- Weather forecasts require internet access. Market quotations are manually entered, not a live market-price feed.
- Irrigation calculations are simplified estimates, not measurements of actual field water requirements.
- Crop photograph analysis and AI advice are preliminary; consult local agricultural extension professionals before making treatment or pesticide decisions.

## Future improvements

Potential enhancements, not claims of currently implemented functionality:

- Verified live agricultural market feeds.
- More crops, regions and local-language accessibility options.
- Field sensor and soil-monitoring integrations.
- Expanded agricultural knowledge retrieval and evaluation.
- Secure multi-user deployment and role-based access.

## External resources

- [DeepSeek API documentation](https://api-docs.deepseek.com/)
- [Groq API documentation](https://console.groq.com/docs)
- [Open-Meteo documentation](https://open-meteo.com/en/docs)

## License and contributions

See the repository [LICENSE](LICENSE) for licensing terms. Bug reports, improvement ideas and contributions can be submitted through [GitHub Issues](https://github.com/shazaibdhillon9-crypto/agri_sathi/issues).

---

**AgriSaathi AI Pro** — Bringing agricultural knowledge, intelligent assistance and everyday farm management into one accessible workspace.
