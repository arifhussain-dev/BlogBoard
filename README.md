# BlogBoard

A multi-agent blog generation pipeline built with **LangGraph** — autonomous tutorial writing, live AI-news research, and a strict validator quality gate, publishing straight to Cloudflare R2.

One command goes from "nothing" to a published, SEO-packaged article: an agent picks what to write about, researches or drafts it, an editorial critic reviews it, and approved posts ship to your blog's static frontend.

## How It Works

BlogBoard is modelled as a single LangGraph state machine with two generation tracks that funnel into one shared quality gate:

```
                         ┌──────────────────┐
                    ┌───▶│  Tutorial Agent  │──── (ml · dl · nlp · cv · genai ...)
                    │    └────────┬─────────┘
 START ──▶ [ Router ]─┤            ▼
                    │    ┌──────────────────┐  reject + feedback   ┌────────────┐
                    ├───▶│    News Agent    │─────────────────────▶│  Validator │
                    │    └────────┬─────────┘        (≤3 loops)   │   Agent    │
                    │             │                               └─────┬──────┘
                    │             └─────────────────────────────────────┤ approve
                    │                                                   ▼
                    └────────────────────────────────────────── publish to Cloudflare R2
                                                        (markdown + articles.json registry)
```

- **Tutorial Agent** — autonomously selects the *least-recently-updated* domain, reads recent publishing history so it never repeats itself, then picks a topic + subtopics and writes an in-depth tutorial.
- **News Agent** — runs a ReAct research agent armed with **Tavily** and **The Guardian** search tools, pulls the top stories of the past week with citations, and synthesizes them into a factual news roundup.
- **Validator Agent** — a strict editorial reviewer and SEO specialist. It scores the draft against content standards; rejections carry actionable feedback routed back to the originating agent (bounded at 3 revision loops). On approval it generates the title, meta description, URL slug, and read time, then publishes.

## Features

- **Dual generation tracks** — evergreen tutorials on a rotation across six ML domains, plus weekly AI-news roundups grounded in live web search.
- **Quality gate with bounded autonomy** — every draft must clear the validator; a hard revision budget guarantees the pipeline always terminates.
- **Feedback-driven revisions** — rejected drafts loop back to their generator with the validator's specific critique folded into the prompt.
- **Idempotent publishing** — deterministic registry upserts mean re-running never duplicates articles.
- **Prompt management via Opik** — prompts are versioned remotely in Opik when configured, with local fallbacks baked into the code.
- **Observability built in** — Sentry error tracking (optional) and per-stage console tracing.
- **Dry-run mode** — exercise the full graph routing without spending tokens or touching storage.
- **Static frontend included** — a zero-build HTML/CSS/JS site under `blogboard/web/` renders the published markdown straight from your R2 public bucket.

## Project Structure

```
blogboard/
├── run.py                  # CLI entry point (--date, --dry-run, --ainews)
├── agents/
│   ├── tutorial_agent/     # Topic selection + long-form tutorial drafting
│   ├── news_agent/         # Live research (Tavily/Guardian) + news synthesis
│   └── validator_agent/    # Editorial gate, SEO metadata, R2 publishing
├── config/settings.py      # Pydantic settings (env-nested: llm__, r2__, content__)
├── graph/
│   ├── state.py            # Shared BlogState TypedDict
│   └── graph.py            # LangGraph wiring: router → agents → validator → END
├── services/
│   ├── llm.py              # Groq client + ReAct agent factory
│   ├── storage.py          # Cloudflare R2 (S3 API): objects + article registries
│   └── prompt_manager.py   # Opik-backed prompt fetching with local fallbacks
├── tools/                  # BaseTool wrappers for Tavily & Guardian APIs
├── data/                   # Local planning files (not part of the pipeline)
└── web/                    # Static frontend: fetches markdown + JSON from R2
```

## Getting Started

### Prerequisites

- Python 3.13+ and [uv](https://docs.astral.sh/uv/)
- A [Groq](https://console.groq.com/) API key (default model: `llama-3.3-70b-versatile`)
- A [Cloudflare R2](https://developers.cloudflare.com/r2/) bucket with API credentials
- [Tavily](https://tavily.com/) and [The Guardian](https://open-platform.theguardian.com/) API keys (for news research)

Optional: [Opik](https://www.comet.com/opik) for remote prompt management, [Sentry](https://sentry.io) for error tracking.

### Install

```bash
git clone https://github.com/arifhussain-dev/BlogBoard.git
cd BlogBoard
uv sync
```

### Configure

```bash
cp .env.example .env
```

Fill in `.env`:

```ini
# LLM Settings
llm__api_key="your-groq-api-key"

# Cloudflare R2 Settings
r2__account_id=""
r2__access_key_id=""
r2__secret_access_key=""
r2__bucket_name=""

# Content API Settings
content__tavily_api_key=""
content__guardian_api_key=""
content__unsplash_api_key=""

# Optional — Opik prompt management
OPIK_API_KEY=""

# Optional — Sentry error tracking
SENTRY_DSN=""
```

For the bundled frontend, copy `blogboard/web/js/config.js.example` to `config.js` and set your R2 public bucket URL (`*.r2.dev`). The real `config.js` is git-ignored.

### Run

```bash
# Generate today's tutorial (agent picks the domain + topic)
python blogboard/run.py

# Generate this week's AI-news roundup instead
python blogboard/run.py --ainews

# Target a specific date
python blogboard/run.py --date 2026-03-07

# Preview the routing without LLM calls or writes
python blogboard/run.py --dry-run
```

Approved articles land in your bucket as:

- `blogs/<domain>/<slug>.md` — the full article
- `blogs/<domain>/articles.json` — the ordered post registry the frontend reads

## Tech Stack

| Layer | Choice |
|---|---|
| Orchestration | LangGraph state machine with conditional edges |
| LLM | Groq (`llama-3.3-70b-versatile`) |
| Research tools | Tavily News API, The Guardian Open Platform |
| Storage | Cloudflare R2 via boto3 (S3-compatible) |
| Prompts | Opik with local fallbacks |
| Monitoring | Sentry |
| Config | pydantic-settings (nested env vars) |
| Frontend | Vanilla HTML/CSS/JS + marked.js |

## Author

Built by [Arif Hussain](https://github.com/arifhussain-dev).
