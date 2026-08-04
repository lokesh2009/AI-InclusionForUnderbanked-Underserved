# RupeeRadar - Personal Finance Assistant

RupeeRadar is a privacy-first, visually stunning personal finance dashboard designed to parse, clean, and categorize bank statements. Featuring advanced recurring payment detection, metric visualizations, credibility scoring, and natural language analytics, RupeeRadar helps you immediately identify where your money is going.

---

## 1. Project Directory Structure

```
Rupee_Radar/
├── docs/                      # Project context and architectural design
│   ├── problemStatement.txt
│   ├── context.md
│   ├── architecture.md
│   ├── implementation-plan.md
│   └── edge-cases.md
├── Data/
│   └── sample_bank_statement.csv   # Sample statement for testing the upload flow
├── db/
│   └── rupeeradar.db          # SQLite database (encrypted PII, WAL mode)
├── backend/                    # Python FastAPI backend server
│   ├── app/
│   │   ├── main.py             # API endpoints, session lifecycle, statement parsing
│   │   ├── models.py           # SQLAlchemy ORM models (7 tables, encrypted fields)
│   │   ├── database.py         # SQLite engine/session setup (WAL mode)
│   │   ├── encryption.py       # Fernet field-level encryption helpers
│   │   ├── security.py         # Rate limiting, input sanitization, request guards
│   │   └── pipeline/           # Ingestion, cleaning, categorization, analytics
│   │       ├── cleaner.py      # Strips UPI/POS/IMPS boilerplate from descriptions
│   │       ├── categorizer.py  # Regex-rule transaction categorization
│   │       ├── recurring.py    # Recurring payment / subscription detection
│   │       ├── metrics.py      # Aggregate income/spend/category metrics
│   │       ├── insights.py     # Template + optional Groq LLM-generated insights
│   │       ├── scoring.py      # Credibility score & loan eligibility
│   │       ├── runway.py       # Financial runway ("money days left") calculation
│   │       └── nudges.py       # Spending nudge generation
│   ├── tests/                  # Pytest suite (auth, upload, scoring, chat, security, session expiry...)
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/                   # Client-side single-page dashboard app (no build step)
│   ├── index.html              # Dashboard structure and containers
│   ├── styles.css              # Dark glassmorphic design system + toast notifications
│   ├── app.js                  # Routing, dual-mode API sync, session idle-timeout, dashboard rendering
│   ├── onboarding.js           # Conversational onboarding flow (language → OTP → profile chat)
│   ├── onboarding_rag.js       # RAG pipeline that adapts onboarding questions to the user's profile
│   ├── groq.js                 # Groq LLM API client (browser-only, key stays in localStorage)
│   ├── i18n.js                 # English/Hindi/Gujarati/Telugu translations
│   ├── indian_data.js          # States/cities/banks reference data for onboarding dropdowns
│   ├── rewards.js              # Gamified rewards/streaks engine
│   ├── compliance.js           # DPDP-style privacy disclaimer
│   └── demo_data.js            # Realistic messy bank statements (CSV/TXT) for demoing
├── docker-compose.yml
└── README.md
```

---

## 2. Technical Design & Integration Mode

RupeeRadar is designed in **Dual Mode**:
1. **Server Mode (Default)**: Connects to the FastAPI backend API at `http://localhost:8000`. Ingestion, cleaning, categorization overrides, encrypted storage, and metrics logic run via Python backend endpoints.
2. **Offline Client Mode (Fallback)**: If the backend server is unreachable, the frontend automatically switches to local client-side processing in the browser, ensuring zero server reliance and absolute privacy.

**Privacy & security**: all PII fields are Fernet-encrypted at rest in SQLite (`encryption.py`), the Groq API key for the AI Assistant chat never leaves the browser (stored in `localStorage`, sent only to Groq's own endpoint), and the backend applies rate limiting, input sanitization, and SQL-injection pattern checks (`security.py`).

**Sessions expire automatically** after 10 minutes of inactivity (sliding idle timeout, enforced both server-side via `Session.expires_at` and client-side via an activity timer) — the app cleanly returns you to onboarding with a toast notification rather than silently failing.

---

## 3. How to Start Locally

### Option A: Run with Docker (Recommended)
Launch the complete stack (FastAPI server + static frontend) with one command:
```bash
docker compose up --build
```
Once started, visit **`http://localhost:8000`** in your browser.

### Option B: Run without Docker
1. **Start Backend Server**:
   ```bash
   cd backend
   pip install -r requirements.txt
   uvicorn app.main:app --reload --port 8000
   ```
2. **Access App**:
   Visit **`http://localhost:8000`** (the FastAPI server auto-serves the static frontend files located in the `/frontend` directory).
3. **Try it**: complete the onboarding flow (demo OTP is `123456`), then upload `Data/sample_bank_statement.csv` from the dashboard to see categorized transactions, charts, recurring payments, credibility score, and spending nudges.

### Running the test suite
```bash
cd backend
pytest
```

---

## 4. How to Use This App

Once the server is running and you've opened **`http://localhost:8000`**:

### Step 1 — Onboarding
1. **Choose your language** (English, Hindi, Gujarati, or Telugu).
2. **Enter a mobile number** and request an OTP. This is a demo flow — no real SMS is sent; enter **`123456`** as the OTP to verify.
3. **Answer the profile chatbot's questions** (name, profession, income, PAN, address, house/vehicle ownership, credit card, bank details, monthly expenses). Some questions adapt to your answers — for example, if your income is low enough, the PAN question may be skipped automatically (see the Adaptive Onboarding feature below).
4. At the end of the form, either **upload a bank statement** or **load demo data** to continue to the dashboard.

### Step 2 — Upload a statement
- Click **Upload Statement** (or the drag-and-drop zone on the Transactions tab) and select a `.csv`, `.txt`, `.xlsx`, or `.xls` file — max 10MB.
- To try it immediately without your own data, upload the sample file at **`Data/sample_bank_statement.csv`**.
- You'll see a success toast once it's processed, and the dashboard populates automatically.

### Step 3 — Explore the dashboard
The sidebar has four sections:
- **Dashboard** — income/spend/savings metrics, a category breakdown chart, an income-vs-spend flow chart, credibility score, loan eligibility, financial runway ("money left at this rate"), and spending nudges.
- **Transactions** — the full, searchable and filterable transaction table (by category, type, or keyword); you can manually re-categorize any transaction, and corrections are remembered for future uploads.
- **Subscriptions & EMIs** — recurring payments RupeeRadar automatically detected (subscriptions, EMIs, rent, etc.), grouped with frequency and average amount.
- **AI Assistant** — a chat where you can ask questions about your finances in plain language (e.g. "How much did I spend on food?", "What's my biggest expense?"). Works out of the box with canned rule-based answers; add a **Groq API key** (via the settings/gear icon) for full conversational AI answers — the key is stored only in your browser and is never sent anywhere except Groq's API.

### Step 4 — Sessions expire after inactivity
If you leave the app idle for 10 minutes, your session automatically expires for privacy/safety — you'll see a toast notification and be returned to the onboarding screen. Simply re-upload your statement (or complete onboarding again) to continue.

---

## 5. Key Features
- **CSV/Excel/Text Ingestion**: Auto-detects header row, delimiter, and column layout (Amount+Type or Debit+Credit) across CSV, XLSX/XLS, and free-text statements.
- **Messy UPI/Card Cleaning**: Strips transaction reference numbers and bank codes to extract clean merchant titles.
- **Rule-Based Categorization**: Classifies transactions into Salary, Rent, Investments, EMI, Subscriptions, Food, Travel, Shopping, Bills, and Other, with user override support.
- **Subscriptions & EMIs Tracker**: Clusters debit events to identify recurring weekly, monthly, or quarterly payment commitments.
- **Credibility Score & Loan Eligibility**: Computes a credibility score and estimated loan eligibility from spending/income patterns.
- **Financial Runway & Spending Nudges**: Estimates how long current savings will last and surfaces actionable spending nudges.
- **Adaptive Onboarding (RAG pipeline)**: A lightweight, client-side retrieval-augmented-generation pipeline decides whether certain onboarding questions (e.g. PAN number) are actually relevant to the user — retrieving eligibility rules (e.g. income-tax thresholds) and asking Groq to decide, rather than always asking every question. Fails open (asks anyway) if no Groq key is configured.
- **Session Idle-Timeout**: Sessions automatically expire after 10 minutes of inactivity, both enforced server-side and detected client-side, with a clean recovery flow back to onboarding.
- **Groq LLM Diagnostics**: Connecting a Groq API Key enables conversational analytics with the **Radar AI chatbot** and fetches Generative Financial Advice summaries on the dashboard; falls back to rule-based answers when no key is set.
- **Encrypted, Rate-Limited Backend**: All PII encrypted at rest, request rate limiting, and input sanitization guard the FastAPI API.
