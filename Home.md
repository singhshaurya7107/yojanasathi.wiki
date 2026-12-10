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
1. System Architecture
YojanaSathi runs on a 100% free-tier cloud stack designed for low latency on mobile networks and zero manual server maintenance:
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
Repository Layout
Directory	Responsibility
`frontend/`	Mobile-first bilingual citizen web app with bottom nav (`Home`, `Explore`, `Saved`, `Helper`), voice search/readout (`en-IN` / `hi-IN`), document checklists, and 1-tap WhatsApp sharing.
`admin-portal/`	Authenticated admin dashboard to approve/edit schemes, manage 60+ tracked portals, and trigger live AI scraping for any pasted URL.
`core-engine/`	Express REST API, Prisma 7 PostgreSQL layer, 60-second in-memory pre-indexed cache, 4-layer persona sorting engine, and 7-tier AI failover router.
`data-collection/`	Universal Python scraper (`scraper.py`) with 73+ verified baseline entries, dynamic source syncing, RSS/Atom parsing, and AI-assisted HTML extraction.
`.github/workflows/`	Automated weekly scraper (`weekly-scraper.yml`) that wakes Render and ingests fresh listings every Sunday.
---
2. 4-Layer Precision Persona Sorting
Generic portals dump unrelated schemes into one long feed. YojanaSathi isolates results using a 4-layer precision filter backed by a 60-second pre-indexed cache:
Strict Persona Isolation: Selecting a persona (`Farmer`, `Engineering`, `NEET / Medical`, `School`, `Teacher / Tech Faculty`, `Senior Citizen`, `Job Seeker`, `Business / Startup`, `Women / PwD`) surfaces only domain-verified offers for that group—e.g., Farmers see PM-KISAN, KCC, and crop insurance; NEET students see medical scholarships and ICMR fellowships; Teachers see NPTEL/SWAYAM/UGC FDPs.
Intent-First Query Filtering: Searching a specific opportunity type (such as `"hackathons"`, `"internships"`, or `"scholarships"`) locks results to that `opportunityType` first.
Sub-Track Refinement: One-tap sub-tracks split broad roles cleanly (`Student` → Engineering / NEET / School; `Teacher` → Tech Faculty / School Teacher).
Separate "Suggested & Also Eligible" Shelf: Cross-category opportunities the user may still qualify for are shown in a dedicated secondary section below the primary results so the top feed stays noise-free.
---
3. 7-Tier Free LLM Failover Engine
The built-in conversational Helper (`POST /api/chat`) avoids single-provider rate limits by routing requests sequentially through 7 free LLM tiers with automatic cooldown circuit breakers:
Tier	Provider	Model
1	Groq	`openai/gpt-oss-120b`
2	Google Gemini	`gemini-3.6-flash` (+ `gemini-embedding-001`)
3	Groq	`openai/gpt-oss-20b`
4	Google Gemini	`gemini-3.5-flash-lite`
5	Cerebras	`gpt-oss-120b`
6	OpenRouter	`openrouter/free`
7	Mistral	`mistral-small-latest`
8 (Fallback)	Local Engine	Deterministic Local Guide (zero-API offline fallback)
If any provider returns `429` (rate limit), `5xx`, or times out, it enters a temporary cooldown window and traffic immediately fails over to the next healthy tier.
---
4. Dynamic Scraper & Weekly Automation
Master Verified Catalog: `data-collection/scraper.py` ships with 73+ verified baseline entries tagged by `opportunityType`, multi-role `eligibleRoles`, and `domainTags`.
Dynamic Source Sync: On each run, the scraper fetches the latest tracked portal list from `GET /api/scraper/sources`, ensuring sources added via the Admin Portal are automatically included.
Admin 1-Click Scrape: Admins can paste any official `.gov.in`, `.ac.in`, or corporate opportunity URL in the Admin Portal (`POST /api/admin/scrape-url-now`) to extract structured title, deadline, eligibility, and required documents using the AI router.
Weekly GitHub Actions Cron: `.github/workflows/weekly-scraper.yml` runs every Sunday at `30 2 * * 0` UTC (`08:00 AM IST`), wakes the Render API via `curl`, and executes:
```bash
  python data-collection/scraper.py --auto-approve --api-base https://yojanasathi-qid8.onrender.com --pages 4 --max-ai-sites 15
  ```
---
5. Key API Endpoints
Method	Endpoint	Purpose
`GET`	`/api/health`	Service health check and DB connectivity status
`GET`	`/api/stats`	Live scheme counts grouped by category and persona
`GET`	`/api/schemes`	Paginated, persona-filtered scheme search (`role`, `subTrack`, `q`, `type`, `page`, `limit`)
`POST`	`/api/chat`	Bilingual Helper query powered by the 7-tier AI failover router
`GET`	`/api/scraper/sources`	Active portal source list consumed by `scraper.py`
`POST`	`/api/admin/scrape-url-now`	JWT-protected 1-click AI extraction for a single URL
---
6. Deployment Notes
Platform	Component	Key Configuration
Neon.tech	PostgreSQL DB	Enable SSL (`DATABASE_SSL=true`); Prisma 7 uses `prisma.config.ts` with `dotenv/config`.
Render.com	`core-engine/`	Set `DATABASE_URL`, `JWT_SECRET`, `ADMIN_PASSWORD`, and free LLM API keys in Environment Variables.
Cloudflare Workers	`frontend/` & `admin-portal/`	Set `VITE_API_URL=https://yojanasathi-qid8.onrender.com` in `.env.production` / build variables. Do not include a `public/_redirects` SPA catch-all file (Cloudflare Workers Static Assets rejects `/* /index.html 200` with `code: 100324`).
GitHub Actions	Weekly Scraper	Configure repository secrets for the scraper workflow if admin/API tokens are enabled.
---
Author
Designed, architected, and built solo by Shaurya Singh (@singhshaurya7107).