# Hotfix notes: gpt-4o-mini -> gpt-6-luna (2026-11)

OpenAI shuts down `gpt-4o`, `gpt-4o-mini`, `gpt-4.1` and `gpt-4.1-mini` on 2027-01-14. Its listed
replacement is `gpt-6-luna`. This file lists where the code no longer matches the Section 5.8 videos.

## What changed

| File | Video shows | Code does now |
|---|---|---|
| `app/config.py` (V1) | `primary_model = "gpt-4o-mini"`, `fallback_model = "gpt-4o-mini"` | `primary_model = "gpt-6-luna"`, `fallback_model = "gpt-6-sol"`. In the video both were the same model, so the fallback retried the same model. Now a failure on the primary really switches to a different (larger) model. |
| `app/agent.py` (V4) | `ChatOpenAI(model=..., temperature=0, ...)` | Same, plus `reasoning_effort="none"` on both LLMs. `gpt-6-luna` and `gpt-6-sol` are reasoning models: without it they return a 400 for `temperature=0` and for tool calling. |
| `render.yml` (V7) | `PRIMARY_MODEL` / `FALLBACK_MODEL` = `gpt-4o-mini` | `gpt-6-luna` / `gpt-6-sol`. If you already deployed, change these two env vars in the Render dashboard too: env vars there override the code defaults. |
| `Dockerfile` (V6) | `HEALTHCHECK ... CMD curl -f http://localhost:8000/health` | `CMD python -c "import urllib.request; urllib.request.urlopen(...)"`. `python:3.12-slim` doesn't include `curl`, so the old check always failed and Docker marked the container `unhealthy`. Same endpoint, same interval. |

## Why the fallback isn't Claude

The app only builds `ChatOpenAI` clients and reads one key (`OPENAI_API_KEY`), so the fallback stays
on OpenAI. A cross-provider fallback (for example `claude-sonnet-5-5`) is stronger, because it
survives an OpenAI outage, but it needs an Anthropic client and key in `app/agent.py`. That's a
code change, not a config change.

## Check your own deploy

- Local: set `PRIMARY_MODEL` / `FALLBACK_MODEL` in `.env` only if you want to override the defaults.
- Your `.env` still saying `gpt-4o-mini` will keep working until 2027-01-14, then every request
  falls through to the error handler. Update it.

## Checked

- `pytest`: 20/20 pass.
- Local `uvicorn` smoke: `/health` returns `healthy`. The new healthcheck command passes while
  the server is up and fails when it's down.
