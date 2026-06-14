# Assignment 2 — Multi-Platform Coding Profile Scraper & Ranking Tool

**Level:** 2nd / 3rd Year
**Estimated effort:** 15–25 hours
**Submission:** Git repository (GitHub/GitLab) link + sample output

---

## 1. Objective

Build a tool that **collects public profile data** for a set of users across multiple competitive-programming / developer platforms (e.g., **GitHub**, **CodeChef**, **Codeforces**, **LeetCode**, **HackerRank**), **normalises** the data, computes a **combined ranking**, and presents the results.

This assignment teaches you HTTP requests, working with APIs **and** HTML scraping, data cleaning, and turning raw data into a meaningful comparison.

---

## 2. What You Will Build

A program that, given a **list of usernames** (and which platform each belongs to), will:

1. **Fetch** each user's public stats from each platform.
2. **Normalise** the different metrics into a common structure.
3. **Score & rank** the users.
4. **Output** a ranked leaderboard (table/CSV/JSON, or a small web page).

---

## 3. Platforms & Data to Collect (Minimum: 2 platforms)

Pick **at least two** of the following. More platforms = more credit.

| Platform | Suggested Metrics | How to Get Data |
|----------|-------------------|-----------------|
| **GitHub** | public repos, followers, total stars, contributions | **Official REST/GraphQL API** (preferred) |
| **Codeforces** | rating, max rating, rank, problems solved | **Official public API** (`codeforces.com/api`) |
| **CodeChef** | rating, stars, global/country rank | HTML scraping (no official API) |
| **LeetCode** | problems solved, contest rating, ranking | GraphQL endpoint / scraping |
| **HackerRank** | badges, points, rank | HTML scraping |

> **Rule of thumb:** *Prefer an official API whenever one exists.* Only scrape HTML when no API is available.

---

## 4. Functional Requirements (Mandatory)

- [ ] Accept a **configurable input** of users + platform handles (e.g., a `users.json` or CSV file).
- [ ] Fetch data for **each user on each configured platform**.
- [ ] **Normalise** results into a common schema, for example:
  ```json
  {
    "username": "alice",
    "platform": "codeforces",
    "rating": 1654,
    "problems_solved": 312,
    "rank": "Expert",
    "raw": { "...": "original payload" }
  }
  ```
- [ ] Handle **errors gracefully**: user not found, network timeout, profile private, rate-limited. The program must **not crash** — log and continue.
- [ ] Compute a **combined / cross-platform ranking** and explain your scoring formula in the README.
- [ ] Output the leaderboard in a readable format (console table **and** one of: CSV / JSON / HTML page).

---

## 5. Ranking Logic (Design Decision — document it!)

Because each platform measures different things, you must define **how you combine them fairly**. Examples of approaches (pick one and justify it):

- **Normalised score:** scale each metric to 0–100 per platform, then average.
- **Weighted score:** assign weights (e.g., Codeforces rating 40%, problems solved 30%, GitHub stars 30%).
- **Percentile-based:** rank within each platform, then combine ranks.

> There is **no single correct answer** — you are graded on whether your method is **reasonable, documented, and consistently applied.**

---

## 6. Technical Requirements

- **Language:** Your choice (Python recommended — `requests` + `BeautifulSoup` / `httpx`; Node.js with `axios` + `cheerio` also fine).
- **Respect the platforms:**
  - [ ] Read and obey each site's **`robots.txt`** and **Terms of Service**.
  - [ ] Add **rate limiting / delays** between requests; don't hammer servers.
  - [ ] Set a proper **User-Agent**.
  - [ ] **Cache** responses locally during development so you don't re-hit servers on every run.
- **Config & secrets:** Store API tokens (e.g., GitHub PAT) in environment variables, **never** hardcoded.
- **Version control:** Git with meaningful commits.

---

## 7. Deliverables

1. **Source code** in a Git repository.
2. **`README.md`** with:
   - What platforms you support and how data is fetched (API vs scraping).
   - Setup & run instructions.
   - Your **ranking formula**, clearly explained.
   - Known limitations (e.g., "CodeChef scraping breaks if the page layout changes").
3. **Sample input file** (`users.json` / `users.csv`) and a **sample output** (committed CSV/JSON or screenshot).
4. **`.env.example`** listing required tokens (with placeholder values).

---

## 8. Bonus / Stretch Goals (Optional — extra credit)

- [ ] Add a **3rd, 4th, or 5th platform**.
- [ ] Build a small **web UI** (Flask/FastAPI/Express + a leaderboard page).
- [ ] **Caching layer** with expiry (e.g., re-fetch only if data is >1 hour old).
- [ ] **Async / concurrent** fetching to speed up many users.
- [ ] **Visualisation** — charts comparing users (matplotlib, Chart.js).
- [ ] **Automated tests** with mocked HTTP responses.
- [ ] **Scheduled runs** (cron) that track ranking changes over time.

---

## 9. Grading Rubric (100 points)

| Criteria | Points |
|----------|--------|
| Successfully fetches data from ≥2 platforms | 25 |
| Correct use of official APIs where available | 10 |
| Data normalisation into a common schema | 15 |
| Robust error handling (no crashes on bad/missing data) | 15 |
| Combined ranking — reasonable & well-documented | 15 |
| Output is clear and usable | 10 |
| Code quality & README | 10 |
| **Bonus features** | up to +15 |

**Passing mark:** 50/100.

---

## 10. Expectations & Rules

- ✅ Scrape **only public data**. Never attempt logins, paywalled, or private data.
- ✅ Be a **good citizen**: rate-limit, cache, respect `robots.txt` and ToS.
- ✅ You may use AI assistants as a learning aid, but must **explain your code** in a demo.
- ❌ Do **not** commit API tokens or personal credentials.
- ❌ Do **not** run aggressive/parallel scraping that could be seen as abuse.
- ⚠️ **Note:** Scrapers break when websites change. If a platform's HTML changes before grading, your README's documented behaviour and graceful error handling will be considered.
- 📅 Late submissions lose 10% per day.

---

## 11. Submission Checklist

- [ ] Repo is public (or instructor added as collaborator).
- [ ] `README.md` explains data sources **and** the ranking formula.
- [ ] Sample input + sample output committed.
- [ ] No secrets in the repo; `.env.example` provided.
- [ ] Tool runs on a clean machine following the README.
- [ ] At least 2 platforms working end-to-end.
- [ ] Repo link submitted on the portal.

---

*Tip: Get one platform working fully (fetch → normalise → output) before adding the second. Start with platforms that have official APIs (GitHub, Codeforces) — they're far easier than scraping.*
