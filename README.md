# OpenRouter Uptime

An independent, git-timestamped uptime registry for **every model on
[OpenRouter](https://openrouter.ai)** and each of its inference providers.

Two independent collectors poll OpenRouter's public API every 15 minutes --
a Railway cron as the primary and a GitHub Action as the fallback, each
standing down when the other has polled recently. Every run saves the raw
responses, records the status of every routing endpoint (~1,150 across ~400
catalog models) plus provider metadata, and commits the result. Every poll is
a timestamped snapshot in `raw/` and `derived/`, so any endpoint's
availability can be reconstructed over time from the files themselves.
Measured sampling characteristics -- duty cycle, gaps, per-hour density --
are published in [`status/coverage.json`](status/coverage.json).

No API key required. Everything comes from OpenRouter's public endpoints.

**Mirrors:** this repo is the source of truth; a tidy Parquet copy is refreshed
daily on
[HuggingFace](https://huggingface.co/datasets/venvoo/openrouter-uptime) and
[Kaggle](https://www.kaggle.com/datasets/spicycorn/openrouter-uptime).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="status/strip-dark.svg">
  <img alt="Per-provider availability over the last 14 days; the bottom strip marks every actual poll" src="status/strip-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="status/providers-dark.svg">
  <img alt="Per-provider 14-day availability trend from up1d" src="status/providers-light.svg" width="100%">
</picture>

## What's in here

Three committed folders: `raw/` (verbatim archives), `derived/` (tidy CSVs),
`status/` (current snapshots and change logs).

| path | contents |
|---|---|
| `raw/YYYY-MM-DD/HHMMSS.json.gz` | ground truth: the verbatim `/models`, `/providers` (formerly `/all-providers`), and every `/endpoints` API response for that run. Everything below is derived from these and can be rebuilt with `scripts/reparse.py`. |
| `derived/YYYY-MM-DD.csv` | one row per endpoint per poll: `ts, model, provider, endpoint_tag, endpoint_id, identity_ambiguous, state, status, up5m, up30m, up1d`. Endpoint identity is `(model, endpoint_id)` — provider name alone is not unique, since one provider can serve several endpoints for the same model. `endpoint_id` is the tag when it is unique; duplicate tags carry a `#fingerprint` of their descriptive fields, and endpoints indistinguishable even by that carry a further `#N` in array order (Baseten has published such pairs since 2026-09-01). Rows with `identity_ambiguous=true` are real readings but not a longitudinal series: the suffix is not stable across polls, and `incidents.jsonl` skips them. `state` is `unknown` when the endpoint fetch itself failed. |
| `status/latest.json` | most recent full endpoint snapshot |
| `status/incidents.jsonl` | append-only outage log; each line is an endpoint transition that touches `down` (note `recovered` can mean down→degraded, not necessarily full health — check `to`). Carries `previous_ts`, `observation_gap` and `minutes_since_last_seen`, so transitions bridged across sampling gaps are marked rather than silent. Rebuilt verbatim from `raw/` by `scripts/rebuild_history.py`; `scripts/audit.py` fails if the two ever differ |
| `status/models.json` | live model catalog, refreshed every run (on catalog-fetch failure the last good snapshot is reused and uptime readings continue) |
| `status/model_changes.jsonl` | append-only log of models added to or removed from OpenRouter, plus catalog fetch outages |
| `status/providers.json` | each provider's metadata (HQ, ToS/privacy/status-page URLs). Until 2026-07-15 it also carried OpenRouter's reported data policy (training, prompt retention, moderation); upstream stopped publishing it, so `data_policy` is null after that date (last-known values remain in `raw/`) |
| `status/provider_changes.jsonl` | append-only log of providers added/removed, data-policy edits (pre-2026-07-15), ToS/privacy/status-page URL edits, and fetch outages (the providers surface is best-effort; uptime readings continue through its failures) |

The README's **Systemic events** section (below) is regenerated every run by
`scripts/readme_events.py`: it surfaces only fleet-level signals from those
logs — batch catalog changes (>=3 models in one poll), provider exits, fetch
outages, and upstream schema breaks — and skips per-model churn.

**State** comes from OpenRouter's 30-minute uptime figure:
`up` (>=98%), `degraded` (50 to 98%), `down` (<50% or non-OK status),
`idle` (no recent traffic, not a fault).

## Why raw is kept

The derived CSV/JSON reflect one interpretation of the API. If that parsing is
ever wrong, or we later want a field we didn't extract, `raw/` holds the
complete original response for every run, so nothing is lost to a parser bug.
`python3 scripts/reparse.py raw/.../HHMMSS.json.gz` regenerates the derived rows
from any archive.

## Use the data

```bash
grep anthropic/claude-sonnet derived/$(date -u +%F).csv   # one model, today
jq 'select(.event=="down")' status/incidents.jsonl        # every outage start
python3 scripts/reparse.py raw/2026-07-04/140117.json.gz  # rebuild from raw
ls raw/                                                   # one folder per day
```

## Notes

- Keyless: `poll.py` uses only OpenRouter's public API.
- Schedulers are best-effort; the `ts` column records the true poll time, and
  `status/coverage.json` records what was actually achieved. Until 2026-08-06
  the collector ran hourly at best (21.6% duty cycle for the 30-minute
  window); judge the early series by the coverage file, not the schedule.
- Raw archives are ~160 KB gzipped per run (~15 MB/day at the 15-min cadence).
- OpenRouter's uptime figures are its own measurements of its routing layer.
- Built to study AI-infrastructure dependence; contributions welcome.

<!-- AUTOGEN:STATUS -->

## Current status (2026-12-07T14:45:45+00:00 UTC)

464 models polled, 1388 inference endpoints:
up 964, degraded 70, down 26, idle 328.

Currently down (26):

| model | endpoint | provider | 30m uptime | 5m uptime |
|---|---|---|---|---|
| `amazon/nova-premier-v1` | `amazon-bedrock` | Amazon Bedrock | n/a | n/a |
| `deepseek/deepseek-v4-flash-0731` | `baidu/fp8` | Baidu | 0% | 0% |
| `deepseek/deepseek-v4.1-flash-1017` | `sail-research/fp4/us` | Sail Research | 0% | n/a |
| `deepseek/deepseek-v4.1-flash-1017` | `sail-research/fp4` | Sail Research | n/a | n/a |
| `google/gemini-3-pro-image` | `google-ai-studio/global` | Google AI Studio | 0% | 0% |
| `google/gemini-3-pro-image-preview` | `google-ai-studio/global` | Google AI Studio | 43% | 80% |
| `google/gemini-3.7-flash` | `google-ai-studio/flex` | Google AI Studio | 20% | 20% |
| `google/gemini-3.7-flash` | `google-ai-studio` | Google AI Studio | 17% | 0% |
| `google/gemini-3.8-flash` | `google-ai-studio/flex` | Google AI Studio | 20% | 20% |
| `google/gemini-3.8-flash` | `google-vertex/global/flex` | Google | 37% | 20% |
| `google/gemini-3.8-flash` | `google-ai-studio` | Google AI Studio | 17% | 0% |
| `google/gemini-3.8-flash` | `google-ai-studio/priority` | Google AI Studio | 11% | n/a |
| `google/gemini-4-carbon` | `google-vertex/global/priority` | Google | 0% | n/a |
| `google/gemini-4-hydrogen` | `google-ai-studio` | Google AI Studio | 23% | 40% |
| `google/gemini-4-hydrogen` | `google-ai-studio/priority` | Google AI Studio | 67% | n/a |
| plus 11 more | | | | |

Full snapshot: [`status/latest.json`](status/latest.json). Outage log: [`status/incidents.jsonl`](status/incidents.jsonl).

<!-- AUTOGEN:EVENTS:BEGIN -->

### Systemic events
_Fleet-level changes extracted from the change logs every run; per-model churn is omitted._

- **2026-11-24 16:18** — **3 models removed from the catalog in one poll**: `dots-studio/dots-3-note-preview:free`, `mistralai/mistral-medium-3`, `mistralai/mistral-medium-3.1`.
- **2026-11-25 17:15** — **3 models removed from the catalog in one poll**: `unbiased/pareto-26.10`, `unbiased/pareto-26.10-preview`, `unbiased/pareto-26.9`.
- **2026-11-25 20:45** — **4 models added to the catalog in one poll**: `mistralai/codestral-2508:batch`, `mistralai/ministral-8b-2512:batch`, `mistralai/mistral-large-2512:batch`, `mistralai/mistral-small-2603:batch`.
- **2026-11-30 15:17** — **3 models removed from the catalog in one poll**: `nex-agi/nex-n2.5-mini`, `nex-agi/nex-n2.5-pro`, `nex-agi/nex-n2.6`.
- **2026-12-01 13:16** — **4 models removed from the catalog in one poll**: `google/gemini-2.5-flash`, `google/gemini-2.5-pro`, `openai/gpt-5-image-mini`, `sao10k/l3.1-euryale-70b`.
- **2026-12-02 08:16** — **3 models removed from the catalog in one poll**: `openai/gpt-4-turbo:batch`, `openai/gpt-4.1-nano:batch`, `openai/o4-mini:batch`.
- **2026-12-03 00:45** — **3 models added to the catalog in one poll**: `~deepseek/deepseek-flash-latest:tee`, `~recursive/flint-latest:free`, `~z-ai/glm-flash-latest:tee`.
- **2026-12-03 23:16** — provider `celeris` changed its status page.
- **2026-12-04 20:01** — provider `cohere` changed its terms of service url.
- **2026-12-05 00:31** — **3 models removed from the catalog in one poll**: `anthracite-org/magnum-v4-72b`, `mancer/weaver`, `undi95/remm-slerp-l2-13b`.
- **2026-12-05 19:00** — **3 models removed from the catalog in one poll**: `openai/gpt-3.5-turbo-0613`, `openai/gpt-3.5-turbo-16k`, `openai/gpt-4`.
- **2026-12-05 19:16** — **5 models removed from the catalog in one poll**: `mistralai/devstral-2512`, `mistralai/mistral-large`, `mistralai/mistral-large-2407`, `mistralai/mistral-saba`, `mistralai/mixtral-8x22b-instruct`.

Full logs: [`status/model_changes.jsonl`](status/model_changes.jsonl), [`status/provider_changes.jsonl`](status/provider_changes.jsonl).

<!-- AUTOGEN:EVENTS:END -->

