<p align="center">
<img src="https://github.com/singhshaurya7107/yojanasathi/blob/main/frontend/public/logo.png" alt="YojanaSathi Logo" width="76" />
</p>

<h1 align="center">YojanaSathi Wiki</h1>

<p align="center">
Technical documentation for <strong>YojanaSathi</strong> — a mobile-first, bilingual (English / हिंदी) citizen portal for verified Indian government schemes, scholarships, hackathons, fellowships, and faculty programs.
</p>

<p align="center">
<a href="https://yojanasathi.ssingh7.workers.dev/"><strong>Live Website ↗</strong></a> ·
<a href="https://www.google.com/search?q=https://yojanasathi-qid8.onrender.com/api/health">API Health</a> ·
<a href="https://www.google.com/search?q=https://yojanasathi-qid8.onrender.com/api/stats">Live Stats</a> ·
<a href="https://www.google.com/search?q=https://github.com/singhshaurya7107/yojanasathi">Repository</a>
</p>
---
## 1. System Architecture

YojanaSathi runs on a **100% free-tier cloud stack** designed for low latency on mobile networks and zero manual server maintenance:

```text
[Citizen Frontend (React + Vite)] ── Cloudflare Workers Static Assets
        │
        ▼  HTTPS REST (VITE_API_URL)
[Core API Engine (Node.js + Express + Prisma 7)] ── Render.com
        ├──► [PostgreSQL Database] ── Neon.tech (Scheme, Feedback, IngestionLog, AdminUser)
        ├──► [7-Tier Free LLM Failover Router] ── Groq / Gemini / Cerebras / OpenRouter / Mistral
        └──► [Admin Portal (React + Vite)] ── 1-Click Dynamic URL Scraper & Source Manager
                    ▲
                    │  Weekly Cron (Sundays 08:00 AM IST)
[GitHub Actions + Python Scraper (scraper.py)] ── RSS/Atom + Internshala + AI HTML Extractor
```

### Repository Layout

| Directory | Responsibility |
| :--- | :--- |
| `frontend/` | Mobile-first bilingual citizen web app with bottom nav (`Home`, `Explore`, `Saved`, `Helper`), voice search/readout (`en-IN` / `hi-IN`), document checklists, and 1-tap WhatsApp sharing. |
| `admin-portal/` | Authenticated admin dashboard to approve/edit schemes, manage 60+ tracked portals, and trigger live AI scraping for any pasted URL. |
| `core-engine/` | Express REST API, Prisma 7 PostgreSQL layer, 60-second in-memory pre-indexed cache, 4-layer persona sorting engine, and 7-tier AI failover router. |
| `data-collection/` | Universal Python scraper (`scraper.py`) with 73+ verified baseline entries, dynamic source syncing, RSS/Atom parsing, and AI-assisted HTML extraction. |
| `.github/workflows/` | Automated weekly scraper (`weekly-scraper.yml`) that wakes Render and ingests fresh listings every Sunday. |

---

## 2. 4-Layer Precision Persona Sorting

Generic portals dump unrelated schemes into one long feed. YojanaSathi isolates results using a **4-layer precision filter** backed by a 60-second pre-indexed cache:

1. **Strict Persona Isolation:** Selecting a persona (`Farmer`, `Engineering`, `NEET / Medical`, `School`, `Teacher / Tech Faculty`, `Senior Citizen`, `Job Seeker`, `Business / Startup`, `Women / PwD`) surfaces only domain-verified offers for that group—e.g., Farmers see PM-KISAN, KCC, and crop insurance; NEET students see medical scholarships and ICMR fellowships; Teachers see NPTEL/SWAYAM/UGC FDPs.
2. **Intent-First Query Filtering:** Searching a specific opportunity type (such as `"hackathons"`, `"internships"`, or `"scholarships"`) locks results to that `opportunityType` first.
3. **Sub-Track Refinement:** One-tap sub-tracks split broad roles cleanly (`Student` → Engineering / NEET / School; `Teacher` → Tech Faculty / School Teacher).
4. **Separate "Suggested & Also Eligible" Shelf:** Cross-category opportunities the user may still qualify for are shown in a dedicated secondary section below the primary results so the top feed stays noise-free.

---

## 3. 7-Tier Free LLM Failover Engine

The built-in conversational Helper (`POST /api/chat`) avoids single-provider rate limits by routing requests sequentially through **7 free LLM tiers** with automatic cooldown circuit breakers:

| Tier | Provider | Model |
| :--- | :--- | :--- |
| **1** | Groq | `openai/gpt-oss-120b` |
| **2** | Google Gemini | `gemini-3.6-flash` (+ `gemini-embedding-001`) |
| **3** | Groq | `openai/gpt-oss-20b` |
| **4** | Google Gemini | `gemini-3.5-flash-lite` |
| **5** | Cerebras | `gpt-oss-120b` |
| **6** | OpenRouter | `openrouter/free` |
| **7** | Mistral | `mistral-small-latest` |
| **8 (Fallback)** | Local Engine | Deterministic Local Guide (zero-API offline fallback) |

If any provider returns `429` (rate limit), `5xx`, or times out, it enters a temporary cooldown window and traffic immediately fails over to the next healthy tier.

---

## 4. Dynamic Scraper & Weekly Automation

- **Master Verified Catalog:** `data-collection/scraper.py` ships with 73+ verified baseline entries tagged by `opportunityType`, multi-role `eligibleRoles`, and `domainTags`.
- **Dynamic Source Sync:** On each run, the scraper fetches the latest tracked portal list from `GET /api/scraper/sources`, ensuring sources added via the Admin Portal are automatically included.
- **Admin 1-Click Scrape:** Admins can paste any official `.gov.in`, `.ac.in`, or corporate opportunity URL in the Admin Portal (`POST /api/admin/scrape-url-now`) to extract structured title, deadline, eligibility, and required documents using the AI router.
- **Weekly GitHub Actions Cron:** `.github/workflows/weekly-scraper.yml` runs every Sunday at `30 2 * * 0` UTC (`08:00 AM IST`), wakes the Render API via `curl`, and executes:

```bash
python data-collection/scraper.py --auto-approve --api-base [https://yojanasathi-qid8.onrender.com](https://yojanasathi-qid8.onrender.com) --pages 4 --max-ai-sites 15
```

---

## 5. Key API Endpoints

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Service health check and DB connectivity status |
| `GET` | `/api/stats` | Live scheme counts grouped by category and persona |
| `GET` | `/api/schemes` | Paginated, persona-filtered scheme search (`role`, `subTrack`, `q`, `type`, `page`, `limit`) |
| `POST` | `/api/chat` | Bilingual Helper query powered by the 7-tier AI failover router |
| `GET` | `/api/scraper/sources` | Active portal source list consumed by `scraper.py` |
| `POST` | `/api/admin/scrape-url-now` | JWT-protected 1-click AI extraction for a single URL |

---

## 6. Deployment Notes

| Platform | Component | Key Configuration |
| :--- | :--- | :--- |
| **Neon.tech** | PostgreSQL DB | Enable SSL (`DATABASE_SSL=true`); Prisma 7 uses `prisma.config.ts` with `dotenv/config`. |
| **Render.com** | `core-engine/` | Set `DATABASE_URL`, `JWT_SECRET`, `ADMIN_PASSWORD`, and free LLM API keys in Environment Variables. |
| **Cloudflare Workers** | `frontend/` & `admin-portal/` | Set `VITE_API_URL=https://yojanasathi-qid8.onrender.com` in `.env.production` / build variables. Do **not** include a `public/_redirects` SPA catch-all file (Cloudflare Workers Static Assets rejects `/* /index.html 200` with `code: 100324`). |
| **GitHub Actions** | Weekly Scraper | Configure repository secrets for the scraper workflow if admin/API tokens are enabled. |

---

## Author

Designed, architected, and built solo by **Shaurya Singh** ([@singhshaurya7107](https://github.com/singhshaurya7107)).
2. Fixed Raw README.md (so the logo & hero banner render)
Markdown
<p align="center">
  <img src="frontend/public/logo.png" alt="YojanaSathi Logo" width="84" />
</p>

<h1 align="center">YojanaSathi</h1>

<p align="center">
  <strong>Verified Government Schemes, Scholarships, Hackathons, Courses & Opportunities — All in One Place.</strong>
</p>

<p align="center">
  <a href="https://yojanasathi.ssingh7.workers.dev/"><strong>Live Website ↗</strong></a> ·
  <a href="https://yojanasathi-qid8.onrender.com/api/health">API Health</a> ·
  <a href="#tech-stack">Tech Stack</a> ·
  <a href="#local-setup">Run Locally</a>
</p>

<p align="center">
  <img src="frontend/public/hero-banner.png" alt="YojanaSathi for Farmers, Students, Teachers, Doctors, and Senior Citizens" width="680" />
</p>

---

## Why YojanaSathi?

Across India, welfare schemes, scholarships, research internships (IITs/NITs/ISRO/ICMR), teacher FDPs (NPTEL/UGC/DIKSHA), and private programs (AWS, Google, Meta) are scattered across dozens of disconnected portals. Generic AI chats hallucinate broken links, miss deadlines, and don't track your documents.

**YojanaSathi** solves this in one mobile-first, bilingual platform built for everyone—from a farmer or senior citizen to an engineering or NEET student:

- **Verified Portals Only:** Tracks **60+ official public & private sources** with direct `.gov.in`, `.ac.in`, and corporate links.
- **4-Layer Precision Persona Sorting:** Strictly isolates results by persona and intent—searching `"hackathons"` returns only hackathons; selecting **Farmer** shows only agriculture schemes; **NEET / Medical** shows medical study & fellowships; **Teacher** surfaces NPTEL/SWAYAM/UGC FDPs—with a separate **"Suggested & Also Eligible"** section below.
- **Voice-First Bilingual UX (EN / हिंदी):** Native `en-IN` and `hi-IN` speech-to-text microphone search, voice readout on every card, daylight/dark mode, and a native-style mobile bottom navigation bar.
- **Interactive Document Checklist & WhatsApp Share:** Tick off required documents (`Aadhaar`, `Income Certificate`, `Bonafide`) per scheme, bookmark favorites locally, and share full scheme summaries to WhatsApp in one tap.
- **7-Tier Free LLM Failover Helper:** Conversational guide that routes automatically across **Groq, Google Gemini, Cerebras, OpenRouter, and Mistral** with cooldown circuit breakers and a deterministic local fallback—zero downtime from single-API rate limits.
- **Admin-Managed Dynamic Scraper + Weekly Automation:** Admins can paste any new webpage URL in the Admin Portal and trigger 1-click AI extraction, while a **GitHub Actions workflow** automatically wakes the API and scrapes fresh listings every week.

---

## Architecture

```text
yojanasathi/
├── frontend/                  # React + Vite mobile-first citizen app (Cloudflare Workers)
├── admin-portal/              # React + Vite Admin Control & Dynamic Scraper UI
├── core-engine/               # Node.js + Express + Prisma 7 API + 7-tier AI Router (Render)
│   └── prisma/schema.prisma   # PostgreSQL schema (Neon.tech)
├── data-collection/           # Python multi-source + AI HTML/RSS scraper (scraper.py)
└── .github/workflows/         # Weekly GitHub Actions auto-scraper
```

---

## Tech Stack

| Layer | Technologies | Hosting (Free Tier) |
| :--- | :--- | :--- |
| **Frontend & Admin** | React 19, Vite, Web Speech API (STT/TTS), CSS Variables | Cloudflare Workers Static Assets |
| **Backend API** | Node.js, Express, Prisma 7, JWT Auth, Native Fetch | Render.com |
| **Database** | PostgreSQL (`Scheme`, `Feedback`, `IngestionLog`, `AdminUser`) | Neon.tech |
| **AI & Matching** | Gemini Embeddings + 7-Tier Free LLM Failover (Groq, Gemini, Cerebras, OpenRouter, Mistral) | Free-tier APIs |
| **Data Pipeline** | Python 3, `requests`, `BeautifulSoup4`, RSS/Atom + AI HTML Extractor | GitHub Actions (Weekly Cron) |

---

## Local Setup

### 1. Clone & Configure Backend
```bash
git clone [https://github.com/singhshaurya7107/yojanasathi.git](https://github.com/singhshaurya7107/yojanasathi.git)
cd yojanasathi/core-engine
npm install
cp .env.example .env   # Add DATABASE_URL, JWT_SECRET, ADMIN_PASSWORD & free AI keys
npx prisma db push
node server.js
```

### 2. Run Frontend & Admin Portal
```bash
# Citizen Frontend
cd ../frontend && npm install && npm run dev

# Admin Portal (in a new terminal)
cd ../admin-portal && npm install && npm run dev
```

### 3. Populate Verified Catalog & Live Scrapes
```bash
cd ../data-collection
pip install requests beautifulsoup4
python scraper.py --mode all --auto-approve
```

---

## Author

([@singhshaurya7107](https://github.com/singhshaurya7107)) — end-to-end across frontend, mobile UX, backend API, PostgreSQL schema, multi-LLM failover routing, and automated web scraping.