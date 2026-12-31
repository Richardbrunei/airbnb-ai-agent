---
name: airbnb-market-monitor
description: Deploy, configure, and operate the Airbnb competitor market monitor (airbnb-ai-agent repo) — set up GitHub Actions scraping for any property, configure real or hypothetical anchors, sync data to a local machine, and read or regenerate the trend report and map. Use when asked to set up or check Airbnb market monitoring, change the tracked property, inspect competitor scores or price recommendations, or port the monitor to another machine or OpenClaw install.
---

# Airbnb Market Monitor

The monitor lives in an ordinary git repo; GitHub Actions is the sole
writer of data, every local clone is a read-only consumer. The repo's
`coding/airbnb-ai-agent/README.md` is the full reference — this skill is
the operating procedure.

## 1. Locate or set up the repo

Default location in this workspace: `coding/airbnb-ai-agent`. For a new
user/machine: clone or fork `github.com/Richardbrunei/airbnb-ai-agent`
into `~/.openclaw/workspace/coding/airbnb-ai-agent` (see
`coding/airbnb-ai-agent/README.md` → "Porting to another OpenClaw
install"). Verify it exists and is current:
`git pull -q --ff-only origin main` succeeds.

**Path convention:** every path below is workspace-relative (under
`coding/airbnb-ai-agent/`) and resolves from the workspace root —
NOT from this skill's folder (the skill ships no companion files). On
another machine, substitute your clone's location.

## 2. Configure the tracked property

Edit `coding/airbnb-ai-agent/config/areas.json` → `search_areas[0]`
(primary anchor; since 2026-11-08 extra entries with a
`property_profile` are scored too — currently the mirror "South Dallas
House" and "Downtown Dallas House" (2BR, $300), all imaginary):

- `property_profile`: lat/lng, bedrooms, price, property_type.
  Real property → omit `"hypothetical"` (report shows neutral anchor
  wording). Demo/analysis-only → set `"hypothetical": true` (amber
  disclaimers render everywhere — never present demo numbers without
  them).
- Optional `rating` / `is_guest_favorite` / `is_superhost` unlock the
  quality multiplier in price recommendations (otherwise ×1.00).
- Tune `radius_km`, `competitor_filters`, `max_competitor_distance_km`.

**Test before committing** (search + filter only, stores nothing; run
from the repo root, i.e. `cd coding/airbnb-ai-agent` first):

```python
import asyncio
from market_agent.scraper import AirbnbScraper
print(len(asyncio.run(AirbnbScraper().search_competitors())), "competitors")
```

⚠️ Never run `coding/airbnb-ai-agent/main.py`,
`coding/airbnb-ai-agent/run_daily.sh`, or
`coding/airbnb-ai-agent/run_if_missed.py` on the production clone —
local DB writes break the sole-writer architecture.

## 3. Automation

`coding/airbnb-ai-agent/.github/workflows/daily-scrape.yml` scrapes
2×/day (8:17 AM + 12:17 PM CDT), regenerates the trend report, and
bot-commits results to `main`. No secrets or API keys — the built-in
GITHUB_TOKEN does everything. On forks: Actions tab → enable "Daily
Airbnb scrape". Empty scrapes auto-retry once (30 s) since 2026-11-28;
a second empty result finishes the run with the ⚠ zero-listing warning
in the report and waits for the next scheduled run (11-11..17 saw a
silent zero-scrape week).

Check health without credentials (public repos; swap owner/repo on
forks):

```bash
curl -s "https://api.github.com/repos/Richardbrunei/airbnb-ai-agent/actions/runs?per_page=3"
```

All runs should be `completed/success`. A failed run = check its logs
in the Actions tab before touching anything local.

## 4. Keep local in sync

`git pull --ff-only origin main` (optional cron every 20 min; harmless
when the machine sleeps — it catches up awake). If ff-only fails,
something diverged: investigate, never merge blindly and never force-push
over bot commits.

## 5. Read the results

- `coding/airbnb-ai-agent/reports/market_trend_report.html` —
  self-contained: per-day trend market-direction verdict (best-fit
  trend + day-over-day), per-day trend table + sparklines, comp-set
  churn, price movers, recommendation history, scoring + pricing
  methodology, changelog, embedded map.
- `coding/airbnb-ai-agent/reports/market_trend_map.html` — price·score
  chips, anchor pin, former/returning competitor pins with full price
  histories.
- Ghost pins carry probe verdicts: 🟡 likely booked (page still live)
  vs 🔴 removed — daily URL probes, `listing_probes` table, max 10/run
  (`coding/airbnb-ai-agent/market_agent/ghost_prober.py`). Grey =
  unprobed.
- `coding/airbnb-ai-agent/reports/text_reports/<date>/ai_analysis_*.txt`
  — automated z.ai anomaly read per scrape (NOTHING_UNUSUAL + one-liner
  when calm; ANOMALY + analysis when the rubric trips). Since
  2026-10-11 the analyst can call read-only tools to verify anomalies
  — day_diff(date) decomposes a median move into composition vs
  repricing in one call, comp_set(date) lists a day's members (both
  since 10-25; plus sql_query / db_schema / read_file); the file header
  records the tool-call count. Needs the `ZAI_API_KEY` repo secret;
  check the latest file first when asked "anything unusual?".
- Quick numbers from SQLite (read-only; copy
  `coding/airbnb-ai-agent/data/market.db` out first if tooling blocks
  the state dir): `listings` (raw comps per day) ⨝ `competitor_scores`
  (scores); discounts = `discount_pct > 0` (NOT original_price
  presence).

Remember when interpreting: individual-listing absence is usually
availability churn (booked/hidden from search), not market exit —
median and discount-share are the trustworthy signals.

## 6. Change discipline

- Any change to scoring, filters, config, or cadence → add a dated
  entry to `coding/airbnb-ai-agent/CHANGELOG.md` (the report renders
  it; trend boundaries need the context).
- Changing the anchor property → reset
  `coding/airbnb-ai-agent/data/market.db` per
  `coding/airbnb-ai-agent/README.md` → "Tracking Your Own Property"
  (stored scores are anchor-relative). Adding a NEW anchor needs no
  reset — its rows simply start that day (competitor_scores.anchor;
  pre-2026-11-08 rows backfill to the primary). Never remove the
  primary anchor without a DB reset.
- Local analysis or report regeneration → scratch clone with venv, not
  the production clone.
