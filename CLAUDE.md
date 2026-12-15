# CLAUDE.md

## Project Overview

Automated Hong Kong news digest generator. Fetches articles from HK news RSS feeds, uses Google Gemini to identify topics, summarize, and sub-edit, then publishes a weekly newsletter to Substack via the `python-substack` API.

The output language is **Traditional Chinese** (繁體中文). All Gemini prompts enforce this.

## Architecture

The pipeline runs in `main.py` and follows this flow:

1. **Article Loading** — `load_articles()` reads accumulated articles from `data/articles.jsonl` (built by daily fetches); falls back to fresh RSS fetch if no JSONL exists
2. **Topic Generation** — `gemini.generate_topics()` identifies top N topics from headlines/summaries
3. **Article Grouping** — `gemini.generate_articles_list_by_topic()` assigns articles to topics by UUID
4. **Per-Topic Summary** — `gemini.topic_summary()` writes a 250–600 character Chinese summary per topic
5. **Sub-editing** — `gemini.subedit_summary()` enforces style consistency (titles, dates, character set)
6. **Best-of-N Evaluation** — `gemini.evaluate_output()` scores multiple runs and picks the best
7. **Publish** — `substack_api.publish_substack_post()` creates a draft, then publishes it and emails subscribers via the `python-substack` REST API

## Key Files

| File | Purpose |
|---|---|
| `main.py` | Pipeline orchestrator |
| `fetch_articles.py` | Daily RSS accumulator — deduplicates by URL, appends to JSONL, prunes >10 days |
| `gemini.py` | Gemini API client, all LLM prompts, retry logic (tenacity) |
| `utils.py` | RSS parsing, HTML→Markdown, article text/link formatting, JSON extraction |
| `response_model.py` | Pydantic models for structured Gemini output validation |
| `substack_api.py` | Substack post publishing via `python-substack` REST API (cookie or email/password auth) |
| `tests/verify_draft.py` | Dev-only Playwright script to verify drafts exist on Substack dashboard |
| `tests/rss_feed_test.py` | Standalone utility to test RSS feed URL validity |
| `deepseek_client.py` | Minimal DeepSeek API snippet (unused) |

## Environment Variables

Required in `.env`:
- `GEMINI_API_KEY` — Google Gemini API key
- `SUBSTACK_EMAIL` — Substack login email
- `SUBSTACK_PASSWORD` — Substack login password
- `SUBSTACK_URL` — Substack publication base URL (e.g. `https://hknewsdigest.substack.com`)

Optional:
- `SUBSTACK_SID` — Substack cookies as a JSON object string (preferred over email/password auth)
- `HEADLESS` — Playwright headless mode for `verify_draft.py` (`true`/`false`, default: `true`)

## Tech Stack

- **uv** — package manager (`uv run`, `uv add`, `uv sync`)
- **Python** — managed via `pyproject.toml` + `uv.lock`
- **Google Gemini** (`google-genai` SDK) — model: `gemini-3.5-flash` (set by `MODEL` in `gemini.py`)
- **python-substack** — Substack REST API client (draft creation, publishing, auth)
- **Playwright** + `playwright-stealth` — dev dependency only, used by `tests/verify_draft.py`
- **feedparser** — RSS feed parsing
- **pandas** — article data handling (CSV intermediate storage)
- **Pydantic** — structured LLM response validation
- **tenacity** — retry with exponential backoff on Gemini and Substack API calls
- **Docker** — slim `python:3.12-slim` image with `uv`

## Conventions

- Accumulated articles are stored in `data/articles.jsonl` (one JSON object per line, gitignored, persisted between CI runs via `actions/cache`)
- Intermediate outputs are saved as numbered JSON files in `temp/` (01-topics.json, 02-articles_by_topic.json, etc.)
- All Gemini responses that need structure are validated against Pydantic models in `response_model.py`
- Gemini responses are expected inside markdown ```json code blocks; `utils.extract_json_to_dict()` handles extraction
- RSS feed sources are defined as a dict in `main.py` (`rss_feeds`)
- The newsletter covers the **past 7 days** of articles

## Running

```bash
# Install dependencies
uv sync

# Fetch and accumulate today's articles
uv run python fetch_articles.py

# Run the pipeline
uv run python main.py

# Republish only the English edition, reusing the Chinese digest in temp/
# (use when the English half failed after the Chinese had already published)
uv run python main.py --english-only

# Run draft verification (dev only, requires Playwright)
uv run --dev python tests/verify_draft.py --title "February 25, 2026 香港每週新聞摘要"

# Run via Docker
docker build -t news-summary .
docker run --env-file .env news-summary
```

## Scheduling

Two workflows handle the weekly digest:

### Daily Article Fetch (Sun–Fri)

RSS feeds only retain ~1–2 days of articles. A daily fetch job accumulates articles throughout the week so Saturday's digest has full 7-day coverage.

- **Workflow file:** `.github/workflows/daily-fetch.yml`
- **Runner:** `ubuntu-latest` (GitHub-hosted — no secrets needed, only public RSS feeds)
- **Trigger:** `cron: "0 1 * * 0-5"` (Sun–Fri 01:00 UTC / 09:00 HKT) + manual `workflow_dispatch`
- **Storage:** `data/articles.jsonl` persisted between runs via `actions/cache` (shared across workflows on the same branch)

### Weekly Digest (Saturday)

- **Workflow file:** `.github/workflows/weekly-digest.yml`
- **Runner:** `self-hosted` (macOS, residential IP — required because Substack's Cloudflare bot protection blocks GitHub datacenter IPs)
- **Trigger:** `cron: "48 22 * * 5"` (Fri 22:48 UTC) + manual `workflow_dispatch`
- **Flow:** Restores cached articles → runs a final fetch → runs the full pipeline
- **Manual run:** Go to **Actions** tab → **Weekly News Digest** → **Run workflow**
- **Sleep/wake:** No scheduled `pmset` wake is needed. The self-hosted runner holds a persistent connection and wake-on-network (`pmset womp 1`, on AC) brings the Mac out of sleep so jobs get picked up without a scheduled wake — though pickup is not always immediate: run `31848809059` sat 12 min until the Mac's own `rtc/Maintenance` DarkWake, which is how it ended up starting *inside* a DarkWake window.
- **Sleep lock covers the whole job.** The first step backgrounds `caffeinate -s -t 5400` (PreventSystemSleep) and records its PID in `$GITHUB_ENV`; a final `if: always()` step kills it after spawning a 120 s grace lock (`caffeinate -s -t 120`) — the automatic Post-step cleanup and the runner's final result upload run *after* the release step, and auth-check run `38759250425` passed every step but lost communication when the Mac re-slept during post cleanup. Every step must be covered, not just the pipeline: `caffeinate -s` was originally on the `Run pipeline` step alone, and run `31848809059` was killed 20 s into the *article fetch* — macOS entered forced "Maintenance Sleep", the network stack suspended (surfacing as bogus Yahoo read-timeouts), and GitHub cancelled the job with *"self-hosted runner lost communication with the server"*. `caffeinate -i` (idle-only) does **not** override Maintenance Sleep. The `-t 5400` timeout is a backstop so the lock self-expires if the job dies before the release step. A previous `scripts/update-pmset.sh` LaunchDaemon that set a Tue/Fri wake was removed as redundant.

### Runner Health Alarm (daily)

The runner listener exits **permanently** on non-retriable broker errors (e.g. `TaskAgentSessionExpiredException` / "runner registration has been deleted" after a long sleep) — it exits with code 0, so without `KeepAlive` launchd never restarts it. This failed silently for 3 weeks in Nov–Dec 2026, losing the Nov 28 and Dec 5 digests to GitHub's 24h queue auto-cancel. Note: the "registration deleted" message can be spurious — if the runner still shows in `gh api repos/{owner}/{repo}/actions/runners`, a plain kickstart reconnects without re-configuring.

Two defenses:

- **`KeepAlive` in the runner plist** (`~/Library/LaunchAgents/actions.runner.*.plist`, with `ThrottleInterval` 60) — launchd restarts the listener whenever it dies. `./svc.sh stop` still works (it unloads the job). Note: `./svc.sh install` regenerates the plist, so re-add `KeepAlive` after any reinstall.
- **`.github/workflows/runner-health.yml`** — GitHub-hosted daily check (03:00 UTC) that fails loudly (→ Actions failure email) if any run has sat queued >2h. Catches every cause, including the Mac being off. The failure's job summary contains the recovery steps.

### Self-Hosted Runner Setup

The runner lives at `~/runners/news_summary` (all self-hosted runners on this Mac sit under `~/runners/`, one subfolder per product, with each product's `.env` flat in `~/runners/`).

1. Go to repo **Settings > Actions > Runners > New self-hosted runner**
2. Select **macOS / ARM64**, follow the download & config instructions (install into `~/runners/news_summary`)
3. Install as a persistent service: `./svc.sh install && ./svc.sh start` — then re-add `KeepAlive` to the plist (see Runner Health Alarm)
4. The runner auto-starts on login/wake via `launchd`

**Moving the runner directory:** `./svc.sh stop && ./svc.sh uninstall` first, move, then reinstall — the plist, `.service` and `runsvc.sh` bake in absolute paths. Gotcha: the runner's self-update replaces `bin` and `externals` with *absolute* symlinks to versioned dirs (`bin.N.N.N`), so after a move `./svc.sh install` fails with the misleading *"Must run from runner root or install is corrupt"* — repoint them (`ln -sfn bin.N.N.N bin`, relative, matching the version present). The registration (`.runner`, `.credentials`) is path-independent; no re-registration or new token needed.

#### Substack `.env` for the Runner

Substack auth env vars (`SUBSTACK_SID`, `SUBSTACK_URL`, `SUBSTACK_EN_URL`, etc.) are loaded from a local `.env` on the runner Mac, not from GitHub secrets.

- **Source of truth:** `~/runners/news_summary.env` (kept outside `~/Documents/` to avoid macOS TCC file-access blocks on the runner service)
- **Repo `.env`** is a symlink → `~/runners/news_summary.env` so the dev workflow uses the same file
- **Runner workspace `.env`** at `~/runners/news_summary/_work/news_summary/news_summary/.env` is also a symlink → `~/runners/news_summary.env`. Both workflows use `actions/checkout@v4` with `clean: false` so the symlink survives across runs.
- **Cookie rotation:** edit `~/runners/news_summary.env` (or the repo `.env` symlink — same file). No commit, no GitHub secret update needed.

One-time runner-host setup:
```bash
mv /path/to/repo/.env ~/runners/news_summary.env
ln -s ~/runners/news_summary.env /path/to/repo/.env
ln -s ~/runners/news_summary.env ~/runners/news_summary/_work/news_summary/news_summary/.env
```

### GitHub Repository Secrets

None required. Both `GEMINI_API_KEY` and Substack auth live in the runner-local `.env` (see above), loaded by `dotenv.load_dotenv()`. The runner is self-hosted on a Mac, so it has direct access to that file.

## Auth Resilience

The `SUBSTACK_SID` session cookie expires after ~90 days. There is no reliable way to auto-refresh it (Substack deploys CAPTCHA on datacenter IPs).

- **Preflight check** — `main.py` calls `substack_api.verify_auth()` before any Gemini API calls. If auth fails, the pipeline exits immediately with code 2 and a clear error message, avoiding wasted Gemini quota.
- **`SubstackAuthError`** — Custom exception in `substack_api.py`, raised when both cookie and email/password auth fail.
- **Mid-week auth check** — `.github/workflows/check-substack-auth.yml` runs Thursday (`cron: "48 10 * * 4"`, 10:48 UTC), ~36h before the Saturday digest, to verify the cookie is still valid. On failure, GitHub sends an email notification and writes to the job summary. To rotate the cookie, edit `~/runners/news_summary.env` on the runner.
- **Failure alerts** — Both the digest and auth-check workflows write actionable messages to `$GITHUB_STEP_SUMMARY` on failure. Ensure **Settings > Notifications > Actions** is enabled in the GitHub repo to receive email alerts.

## Common Pitfalls

- Gemini may return invalid UUIDs when grouping articles; `generate_articles_list_by_topic()` has a retry loop for this
- Safety settings are set to OFF for the four *configurable* Gemini categories, but `PROHIBITED_CONTENT` is **non-configurable** and cannot be disabled — it blocks the *prompt* before generation, returning zero candidates and a `None` finish reason. `generate_response()` reads `response.prompt_feedback` and raises `ProhibitedContentError`; tenacity is configured **not** to retry it, because an identical prompt always blocks again (measured 14/14 on 2026-09-19). The filter is deterministic for any given *arrangement* but disagrees between arrangements, so `translate_digest_to_english()` escalates: reorder the grounding text (loses nothing), then drop one topic's grounding, then all grounding, then the offending topic — returning the surviving topic indices so links stay aligned. Measured 2026-09-19: the original order blocked 14/14, while 3 of 5 positions for the offending article passed 3/3 each, so a reshuffle usually clears it at no cost to content. The English path is the usual casualty because it is the only one that feeds verbatim source articles to Gemini
- The Chinese and English editions publish from one process, Chinese first. If English fails the Chinese has already gone out, so rerun with `--english-only` rather than the full pipeline, which would re-email subscribers
- The `temp/` directory is auto-created and gitignored
- Substack may require CAPTCHA on email/password login; use cookie-based auth (`SUBSTACK_SID`) to avoid this — extract cookies manually from a browser session
- `python-substack`'s `from_markdown()` handles standard Markdown (headings, bold, links, bullets); complex elements may not render perfectly — use `tests/verify_draft.py` to check
