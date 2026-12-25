# Handoff

For a fresh session picking this project up. Written so nothing here has to be
re-derived.

Last updated: 2026-10-22 (dip strategy live with 8% positions; intraday strategy paper-trading)

---

## What this is

A buy-the-dip research dashboard for Indian equities, for delivery-based
long-term investing. Scans the Nifty 500 for stocks that have fallen inside an
ongoing uptrend, confirms someone is accumulating, sizes the position, and
defines the exit before entry.

**It is a research tool, not investment advice, and the owner is not a
SEBI-registered adviser.** Every verdict screen and alert carries that line.
Keep it that way.

Run it: `.venv/Scripts/python.exe -m streamlit run app.py`
Test it: on GitHub - `tests.yml` runs on every push (610 passing). Pandas is blocked locally;
see "Working without local pandas".

Windows, Python 3.12, venv at `.venv`. Machine has 7.7 GB RAM and no
dedicated GPU — **a local LLM is not viable here**, don't propose one.

---

## Decisions already made, and why

These were settled with the owner. Don't relitigate them without a reason.

| Decision | Why |
|---|---|
| Rule-based committee, no LLM | Owner chose free. Nine of 23 bots are pure arithmetic anyway; rules are backtestable and the learning loop wants determinism. A seam exists to add LLM bodies later. |
| FIFO lot accounting | Indian tax law requires it for listed equity. Not a modelling preference. |
| Transactions are the source of truth | Staged entries (3 tranches) and trims mean a position is never one price on one date. |
| Charges folded into cost basis | The sizer estimates win rate and payoff from the trade ledger; gross figures would inflate position sizes over time. |
| Streamlit Cloud + GitHub Actions + Telegram | Owner chose free hosting. Code public, data and keys private. |
| ~~Conviction drives the Kelly fraction~~ **Every BUY is 8% of capital** (since 2026-10-17) | Kelly at conviction 50-59 gave 3% positions, at most 8 under the 6% heat cap: 24% invested, ~4%/yr. The backtest that earns the strategy's return used 8% x 15. `sizing.mode: fixed_pct`; Kelly mode still exists. |
| **The committee is a gate, not a score to beat** (since 2026-10-17) | BUY unless the committee objects: forensics veto, or conviction below 50. 60 was never reached (first 29 runs: 48.8-57.2) and conviction has not been shown to predict. |
| **Delivery confirmation no longer gates** (since 2026-10-17) | First backtest with real NSE delivery (2020-26) found it removed ~70% of signals and the rest did slightly worse. Still measured, shown and in the ranking. `delivery.gate: false`. |
| **A strategy that fails its backtest is removed, not deployed** | The owner's standing rule. Swing (Nifty 50), US stocks/ETFs and the ETF relative-strength systems all failed and are off. Research code may stay. |
| **Intraday is a separate strategy, paper-traded first** | ORB + VWAP pullback on NIFTYBEES/BANKBEES, its own config, tables, jobs and Telegram label. Judged after 40 paper trades. |

## Numbers that were measured, not guessed

Don't re-estimate these; they came from real data.

- **Evidence pack**: ~3,400 tokens per stock (not the 20k first assumed).
- **API cost if ever added**: all-Opus ≈ ₹97/deep dive, all-Sonnet ≈ ₹39,
  hybrid (10 bots as rules + 13 on Haiku) ≈ ₹13. Caching saves 21%, not more —
  the pack is small enough that output tokens dominate.
- **Delivery ratio distribution** across 60 Nifty 500 stocks: p25 0.99,
  p50 1.02, p75 1.07, p90 1.11, max 1.14. The threshold is 1.05 (~p65) because
  1.10 sat at p90 and passed 3% of stocks, which after a ~5% dip screen would
  never fire.
- **Backtest**, walk-forward, no look-ahead, vs Nifty 500 buy-and-hold:

  | Window | Strategy | Index | Strategy DD | Index DD |
  |---|---|---|---|---|
  | 2020-2026 | 21.8% | 16.3% | -14.5% | -18.8% |
  | 2017-2023 | 18.4% | 14.1% | -27.8% | -38.3% |
  | 2018-2021 | 9.3% | 10.7% | -33.8% | -38.3% |

- **The trend filter is the strategy.** A/B over 2018-2021: with it +9.0% CAGR
  and -31.6% drawdown; without it **-3.6% CAGR and -50.9% drawdown**.
- **The screen score does not predict outcomes.** Bucketing 114 backtest trades
  by it gave the top bucket a 51% win rate against the bottom's 67%. It is a
  reading order, not a quality ranking. Conviction is meant to be the
  predictive number — verifying that is an open task.
- **Cold-start sizing priors**: p = 0.614, b = 1.96, from the 2017-2023 window.
  All three conviction bands share them deliberately.

## Bugs already found and fixed — don't reintroduce

- **Falling-knife leak.** The trend filter originally checked the 200 DMA slope
  only when price was *below* the average, so a crashed stock that bounced
  above its own falling average passed. The slope condition is now
  unconditional, in both `screener.evaluate_dip` and `backtest.dip_signal_at` —
  **these two must stay identical or the backtest stops testing the live rule.**
- **Benchmark misalignment.** `prices.get_index_history` always ends at today,
  so asking for "6 years" on a window closing in 2023 fetched 2020-2026 and
  sliced it, reporting a COVID-recovery CAGR as the benchmark. Now measured
  from today and discarded if it covers <90% of the window.
- **Vacuous quality-gate pass.** A delisted symbol with every metric `None`
  skipped every check and "passed". Now needs ≥3 of 5 gate metrics.
- **NSE date filters silently return empty.** `corporates-pit` ignores
  `from_date`/`to_date` and returns nothing. Fetch unfiltered, filter in pandas.
- **`enableCORS=false`** was left in the Streamlit config, accepting any
  origin. Removed.
- **The Overview presented the screen score as a verdict.** The committee was
  built but never wired into the scan, so the dashboard's most prominent number
  was `screen_score` - the one measured as *not* predicting outcomes - shown as
  "score 51/100" under a tagline reading "sized by conviction". Worse, for the
  live candidate the screen score (51) and the committee's conviction (51)
  coincided exactly. `scan.run_scan` now runs the committee on the top N
  survivors, `scan.convictions_for()` fetches the verdicts, and the Overview
  leads with stance and conviction while the screen score is demoted to a
  labelled annotation. A candidate with no verdict is shown as NOT ASSESSED
  rather than defaulting to neutral.

  **The general rule this came from:** whatever the dashboard shows largest is
  read as the recommendation, whatever the caption says. Do not display a
  number that is known not to predict in the position a verdict belongs.
- **Routine compliance filings were scored as governance crises.** The event
  taxonomy matched bare `sebi`, so "Certificate under SEBI (Depositories
  and Participants) Regulations, 2018" - filed quarterly by every listed
  company - classified as a governance event at materiality 1.0. Red-flag
  counts ran to 12-18 per stock and the news desk was dragged negative across
  the whole universe. Governance patterns now require an adverse *action*
  (order, penalty, show cause, investigation, resignation), `results` no longer
  matches a bare "quarter", and an auditor *change* is separated from an
  auditor *resignation*. After the fix: flags 12-18 → 0-4, news desk -1.30 →
  -0.57, conviction +2 to +4. Regression tests in `TestEventTaxonomy`.
- **The access gate failed open.** `is_deployed()` keyed on `DATABASE_URL`
  being set, so deploying with `DASHBOARD_PASSWORD` configured but that one
  missing served the portfolio publicly with no password - the opposite of
  what its docstring claimed. It now assumes deployed unless proven local and
  requires `ALLOW_INSECURE_LOCAL=1` for the open path.
  `dashboard_access_mode()` returns open/password/**refuse**, three states, so
  "no password configured" is distinguishable from "no password needed".
  Regression tests in `tests/test_access.py`.
- **A 404 was retried three times.** `cached_fetch` treated a missing bhavcopy
  (market holiday, or not yet published) as a transient failure: twelve wasted
  seconds and ERROR lines for something working correctly. `cache.NotFound` now
  short-circuits the retry loop.
- **pg8000 sends one round trip per row, and it looks exactly like a hang.**
  The first scheduled run was killed by the job timeout after 29 minutes
  stuck on its first step. The obvious theory - NSE blocking datacenter IPs -
  was wrong: `jobs/diagnose_network.py` showed the GitHub runner fetching the
  bhavcopy in 0.4s. The cost was the *write*. pg8000 has no fast executemany,
  so `insert(), [list of dicts]` costs a round trip per row, and the runner
  (Dulles) is ~250ms from Neon (Singapore). Writing ~3,500 delivery rows was
  fifteen minutes of silence.

  **Never pass a list of dicts to `insert()` in this codebase.** Use
  `insert().values(chunk)` so it becomes one statement. Applied in
  `nse.store_delivery_bars`, `committee.persist_report` and `scan.run_scan`.
  Delivery is also restricted to the screening universe - the bhavcopy holds
  every NSE equity and ~2,900 of them are rows nothing reads.

  `jobs/diagnose_network.py` exists for exactly this class of problem: it
  probes DNS, TCP, NSE, Yahoo and the database with hard timeouts and says
  which one is slow. Run it before theorising.
- **Streamlit Cloud defaults to Python 3.14; this project needs 3.12.**
  The first deploy crashed with a TypeError inside
  `metadata.create_all()`. Every pin here was tested on 3.12, and pg8000
  1.31.5 - the newest release - declares support only to 3.13 (SQLAlchemy
  2.0.54 does claim 3.14, so pg8000 is the suspect rather than a confirmed
  cause; the full traceback was never captured). **`runtime.txt` is ignored
  by Streamlit Cloud** (streamlit/streamlit#15326), and the Python version
  cannot be changed after deploy - the app must be deleted and recreated
  with the version set in Advanced settings. If a future redeploy breaks
  mysteriously, check the Python version first.
- **The password gate shipped with a NameError.** Rewriting `authenticated()`
  to use `dashboard_access_mode()` removed the line binding `password` but
  left `if entered == password` using it, so every login raised. Nothing
  caught it because `app.py` needs a Streamlit runtime to import, so no test
  touched it. `tests/test_access.py::TestLoginPathIsExecutable` now parses
  app.py with `ast` and checks the login path for undefined names - static,
  so it needs no runtime. The comparison also moved to
  `secrets.compare_digest`, with an explicit empty-input guard because
  `compare_digest("", "")` is True.
- **Red flags were double-counted.** The Bear Case Analyst re-emits other bots'
  flags with the source prefixed, so each arrived twice. The count feeds the
  sizing band's red-flag test, so a duplicate could shrink a position for no
  reason. `cmio._dedupe_flags` matches on the text after the source prefix.

- **An unpinned dependency of a pinned package broke every connection.**
  `scramp` 1.5.0 (released 2026-10-25 17:43 UTC) removed
  `make_channel_binding`, which pg8000 1.31.5 calls on every connection. pg8000
  was pinned but `scramp` was not, so the next run installed 1.5.0 and failed;
  every job and the next Streamlit rebuild would have followed. `scramp` and
  `asn1crypto` are now pinned beside pg8000, and `tests/test_dependencies.py`
  fails CI if the combination breaks. If a job suddenly fails in
  `pg8000/core.py`, check what `pip` installed against the last good run.

---

### Timestamps from different machines disagreed (found 2026-09-23)

`datetime.now()` gives the *machine's* local time: IST on the dev PC, UTC on
GitHub runners and Streamlit Cloud. All three write to one Neon database, so a
local test scan at 16:42 IST sorted as newer than the real 501-stock run at
13:17 UTC. The dashboard showed the stale 120-stock scan, and the job's BUY
alert step read the wrong scan. That night it cost nothing (same candidate,
INDIANB, WATCH 53 either way), but only by luck.

Two fixes, keep both:
- **"Latest" is chosen by `id`, never by a timestamp.** This covers
  `scan.latest_scan`, `scan.scan_history`, `scan.convictions_for`,
  `committee.latest_run` and `committee.recent_runs`. Postgres ids only ever
  increase, whichever machine wrote the row.
- **Every stored timestamp and every "N hours ago" goes through `db.now()`**,
  which is IST with a fixed +5:30 offset. India has no daylight saving, and
  the fixed offset avoids needing `tzdata` on Windows. Don't write
  `datetime.now()` into the database.

The four rows the runner had stamped in UTC (scans 2 and 3, committee run 3,
alert 3) were shifted +5:30 by id. `tests/test_clock.py` rebuilds the incident
with its real timestamps.

## Architecture

```
app.py                  Router + password gate (st.navigation)
views/                  overview, screener, deep_dive, committee, portfolio, backtest_page
src/
  config.py             Loads config.yaml; secrets from env, never the file
  indicators.py         RSI/ATR/DMA/drawdown/delivery — Wilder smoothing, pure functions
  screener.py           Stages 1-3
  scan.py               Runs a scan, persists it
  portfolio.py          FIFO lots, derived position state, realised gains
  charges.py            Indian delivery-equity cost model
  db.py                 SQLAlchemy Core schema
  data/                 provider.py (DataResult contract), nse.py, prices.py,
                        fundamentals.py, cache.py
  importers/groww.py    Broker file reader
  strategy/             sizing.py, exit.py, backtest.py
  agents/               The committee: schemas, base (the seam), evidence,
                        lexicon, the 5 desk files, leads, cmio, registry
  committee.py          Orchestrator: three waves, persists every verdict
  ui/theme.py           Styling + Indian number formatting
  intraday/             orb.py (rules, costs, scorecard), data.py (5-minute bars)
  us_charges.py         Groww US cost model (research)
  data/us_universe.py   S&P 500 / Nasdaq-100 lists (research)
  strategy/             also simulator.py, research.py, and the research modules
                        us_research, etf_swing, delivery_research
views/                  also learning.py and intraday.py
reports/                strategy_research, option1_research, us_research,
                        us_per_stock, etf_swing_research (Markdown only;
                        JSON is gitignored)
```

**Two contracts hold the system together:**

`DataResult` (`src/data/provider.py`) wraps every fetch so "we could not get
this" travels as data, not an exception. `status` distinguishes OK / STALE /
PARTIAL / UNAVAILABLE / NOT_APPLICABLE. The difference between "there were no
insider trades" and "NSE was down" changes a verdict, so never collapse them.

`config.yaml` holds every threshold with a comment explaining it. Change
numbers there, not in code.

## Data sources — what works and what doesn't

NSE blocks plain `requests` at the TLS layer (403). `curl_cffi` impersonating
Chrome gets through, and the session must load the homepage for cookies first.
All of this is handled in `src/data/nse.py` — use `nse.get_session()`.

Working: index constituents, bhavcopy (incl. `DELIV_QTY`/`DELIV_PER`),
`corporates-pit` (insider), shareholding pattern, corporate announcements,
bulk/block deal CSVs, F&O ban list, equity master.

**Not reachable**: NSE short-selling (503) and the ASM/GSM surveillance lists.
Bots depending on them must report `data_available: false`. Don't fake it.

Yahoo Finance supplies long price history and fundamentals.
`get_price_history_batch` is 49× faster than per-symbol — always use it for
multi-stock work (500 stocks: 45s vs 37min).

---

## State of play

**Done and tested**
- Data layer, caching, rate limiting
- Indicators (checked against Wilder's published series)
- Three-stage screener
- Position sizing: conviction-weighted fractional Kelly + ATR overlay
- Exit doctrine incl. per-lot LTCG tracking
- Walk-forward backtest with A/B on the trend filter
- Transaction ledger with FIFO, charges, Groww import
- Dashboard: five pages, dark theme, live

- **The 23-bot committee** (`src/agents/`, `src/committee.py`). Rule-based,
  runs in ~9 seconds, costs nothing. `Analyst` ABC splits `gather` (arithmetic,
  permanent) from `judge` (the seam). Adding an LLM later means subclassing one
  bot and overriding `judge` - no other file changes.

**Committee design points worth not breaking**
- A blind bot contributes **zero weight**, not a zero score. `Verdict.weight`
  returns 0 when `data_available` is False, so a desk with two working bots is
  weighted on those two rather than diluted by two neutral non-votes.
- `ctx.reachable()` gates whether a bot runs; `ctx.has()` asks whether there
  are rows. The distinction matters: "no insider disclosures were filed" is a
  finding, "NSE was unreachable" is not. Gating on `has()` silenced the insider
  bot's correct handling of an empty-but-successful fetch.
- The Research Validation Analyst is the one bot that reports at zero coverage.
  Auditing the absence of evidence is its function.
- Bull and Bear each see only evidence supporting their own side, so they
  cannot converge. A test asserts they land on opposite signs.
- The CMIO does not re-derive sizing. It hands conviction to
  `sizing.size_position` and `exit.build_doctrine`, so there is one
  implementation of how much to buy.

- **Deployment layer.** `src/alerts/telegram.py`, `jobs/daily_scan.py`,
  `jobs/keepalive.py` and the GitHub Actions workflows. Deployed and running
  since 2026-09-23 (see "Deployed and running").

**Deployment decisions already made**
- Public GitHub repo, Neon Postgres, Streamlit Community Cloud, GitHub Actions
  cron Mon-Fri, messages at 08:00 IST (see below), Telegram alerts.
- Alerts fire on committee **BUY only** (since 2026-10-17: conviction >= 50 and no veto; was 60), and
  since 2026-10-26 **only the first time a stock becomes a BUY**: a stock that stays a BUY shows
  only in the morning summary, and re-alerts after a lapse (a non-BUY verdict in between) or
  `alerts.buy_realert_days` (30). Only today's verdicts alert, never an older one. Plus every EXIT and
  TRIM on holdings, LTCG deadlines weekly, and scan failures. A WATCH does not
  alert - the committee declining to recommend should not train you to act.
- **pg8000, not psycopg2.** psycopg2's compiled extension is blocked by
  Application Control on the dev machine. pg8000 is pure Python and works in
  both places. `config.database_url()` rewrites the scheme to
  `postgresql+pg8000://` and strips libpq's `?sslmode=require`, which pg8000
  rejects; TLS is applied through `connect_args` in `db.get_engine()` instead.
  Stripping it there and not applying it here would connect in the clear.
- **Requirements are pinned**, not ranged. Streamlit Cloud resolves fresh on
  every rebuild.

**Status (2026-10-22)**
- Deployed and running: the daily scan, the Telegram inbox, the weekly
  learning loop and sector valuations, the dashboard, and the intraday paper
  job. All built items listed above are live.
- Measuring, nothing to act on yet: the learning loop (weights cannot move
  before early 2027) and the intraday 40-trade paper test.
- Off after failing their research: swing on the Nifty 50, US stocks/ETFs,
  the ETF relative-strength systems.

## Does the ranking predict returns? Measured 2026-09-23, then fixed.

**First, a correction to how this was framed.** The committee's `conviction`
contains **no price technicals whatsoever** — `cmio.decide` weighs the five
desk reports and nothing else. The `dip_conviction` figure in
`jobs/validate_conviction.py` is a proxy constructed *for the test*, not a
number the system emits. The real price-derived ranking the system uses is
`screen_score` from `screener.score_candidate`, and that is what was measured
and what was changed. Do not read the `dip_conviction` row as a verdict on the
committee.

This was the last open question of substance and it now has an answer, so do
not re-open it from scratch — reproduce it with `jobs/validate_conviction.py`.

**Method.** 4,321 point-in-time observations, 150 Nifty 500 symbols, six years,
sampled every 21 sessions and *only* on bars where the dip screen would have
looked. Every signal recomputed from bars up to the entry date. Returns are
excess over the Nifty 500.

**Result.**

| signal | 21d | 63d | 126d | verdict |
|---|---|---|---|---|
| `dip_conviction` | -0.001 | -0.013 | -0.006 | zero |
| `screen_score` | -0.010 | -0.013 | -0.022 | zero, slightly negative |
| `drawdown_pct` | +0.003 | -0.004 | -0.009 | zero |
| `rsi` | +0.013 | +0.019 | +0.010 | zero |
| `dma_slope_pct` | +0.013 | +0.007 | -0.001 | zero |
| `pct_vs_dma_long` | +0.012 | +0.005 | +0.033 | weak |
| `atr_pct` | +0.038 | +0.062 | +0.081 | see below |

The conviction quintile spread is **negative at all three horizons** (-0.07%,
-0.43%, -0.71%). The highest-conviction bucket did not beat the lowest.

**Three corrections were applied, and each one mattered.**

1. *Multiple comparisons.* Twenty-one tests at p<0.10 produce about two false
   positives on pure noise. Under Bonferroni only `atr_pct` at 63d and 126d
   survived.
2. *Cross-sectional IC.* Pooling across dates confuses "this month was good"
   with "this signal is good". Measuring within each month and averaging the
   71 monthly ICs is the honest version. It promoted `pct_vs_dma_long` (+0.085
   at 126d, t +4.38, positive in 71% of months) and left conviction at +0.012.
3. *Regime split.* `atr_pct` reads **+0.108 when the market rose and -0.053
   when it fell**. The sign flips: that is beta, not skill. The only signal
   that survived correction was measuring market exposure. Discount it.

**The one finding worth acting on.** `pct_vs_dma_long` — distance above the
200-DMA — has a genuine within-month IC of +0.085 at 126 sessions and does not
flip sign in falling markets (+0.003). Among dip candidates the *shallower*
dips outperform. `drawdown_pct` agrees by having a negative cross-sectional IC.
This is the opposite of what "buy the deeper dip" assumes, and the conviction
formula currently pushes both ways at once, which is part of why it nets to
zero.

**The worst finding.** In falling markets `dip_conviction` is *inverted* —
-0.073 at 63 sessions (p 0.004) and -0.067 at 126 (p 0.015). High conviction
picked worse stocks exactly when it mattered most.

**What this does and does not license.**

- It does **not** say the system is worthless. Conviction still gates entry
  (WATCH vs BUY) and caps size. Those are threshold decisions, not ranking
  decisions, and were not tested here.
- It **does** say that sizing *proportionally* to conviction is currently
  sizing proportionally to noise. `cold_start` already uses one prior for all
  three bands for exactly this reason; keep it that way.
- It says nothing at all about the equity, ownership and news desks, which
  carry 75% of desk weight and **cannot be backtested** — fundamentals,
  shareholding, insider filings and news are only available as they stand
  today. The live `committee_runs` ledger is the only honest route: conviction
  is recorded at every run, so check it against forward returns at the
  30/90/180-day marks as real time passes.

**scipy is unavailable on this machine.** Its compiled extensions are blocked
by the same Windows Application Control policy that blocked psycopg2. Spearman
and the p-values in `src/learning/attribution.py` are implemented directly on
numpy/pandas ranks with an erf-based normal approximation. Do not reintroduce
a scipy import.


### The fix, and how far it can be trusted

`screener.score_candidate` was rewritten on 2026-09-23. Weights still total
100. Three changes, each traceable to a measurement:

| term | before | after | why |
|---|---|---|---|
| dip depth | 25, peaking mid-band | 15, monotone (shallower better) | deeper dips measured *worse*, cross-sectional IC -0.032 at 126d |
| distance above 200-DMA | **absent** | **30** | the only signal surviving every correction: +0.085 at 126d, t +4.38, positive in 71% of months |
| RSI | 20 | 5 | IC never cleared +0.019 at any horizon |
| delivery ratio + persistence | 35 | 35, unchanged | **could not be measured** — one session of history in the DB. Unmeasured is not disproven, and this is the strategy's stated edge |
| 200-DMA slope | 15 | 10 | already an unconditional pass/fail gate in `evaluate_dip`; scoring it again part-rewards a test the candidate had to clear |
| ATR | absent | **deliberately still absent** | strongest pooled signal (+0.081) and the only Bonferroni survivor, but the regime split disqualified it: +0.108 when the market rose, -0.053 when it fell. That is beta |

**Validated out of sample.** The change was designed on Nifty 500 symbols
1–150 and tested on 151–300, which the design never touched (4,408
observations). Within-month ranking, new vs old:

| horizon | old IC | new IC | old spread | new spread |
|---|---|---|---|---|
| 21d | +0.013 | -0.029 | +0.09% | +0.82% |
| 63d | +0.022 | +0.003 | -0.61% | +3.84% |
| **126d** | **+0.008** | **+0.048** (p 0.038) | **-2.45%** | **+6.61%** |

Read this honestly:

- **126 sessions is a clear improvement** and it is the horizon that matters —
  this strategy holds for the LTCG clock, not for a month. In-sample it was
  p 0.001; out-of-sample p 0.038. Same sign, same horizon, both datasets.
- **21 and 63 sessions did not improve on rank correlation.** At 21d the new
  score's IC is actually *worse* than the old one, while its quintile spread
  is better — which means the relationship is not monotone there: the extremes
  behave and the middle does not. Neither horizon was ever significant.
- **Strictly, it narrowly fails a clean bar.** Three pre-specified comparisons
  means a Bonferroni threshold of 0.033; the holdout's 0.038 misses it. The
  case rests on in-sample and holdout agreeing, not on the holdout alone.

**The limitation that matters most.** The revised score works *in rising
markets only*:

| 126 sessions | old | new |
|---|---|---|
| market rose | -0.009 | **+0.044** (p 0.016) |
| market fell | -0.078 (p 0.003) | -0.034 (n.s.) |

The new score is better in both regimes — it repairs a significantly *harmful*
ranking during drawdowns into merely a useless one — but it is never
positive when the market falls. **Do not treat the ranking as informative
during a market drawdown.** The obvious next step, not yet built, is a
market-level regime filter; the per-stock 200-DMA gate does not supply one.

`tests/test_screen_scoring.py` pins the directional properties (monotone
depth, DMA distance outweighing depth, RSI capped, delivery's weight
preserved, ATR absent) so the weights can be tuned but not silently inverted.
That gap was real: the old weights survived a full rewrite without breaking a
single one of the 272 existing tests.

## Market regime filter — built 2026-09-23, defaults to `inform`

`src/strategy/regime.py`. The market regime is UPTREND / MIXED / DOWNTREND /
UNKNOWN, from Nifty 500 against its 200-DMA plus the 126-session slope of that
average. **The definition was fixed before any result was looked at.** Don't
tune it: there are only three downtrend phases longer than a month in twelve
years (early 2016, early 2019, post-COVID 2020), and a threshold tuned
against three episodes is fitted to those episodes.

**Why it does not block anything by default.** The earlier "ranking fails when
the market falls" finding labelled regimes by the market's *future* return,
and that can't be traded. Re-measured point-in-time, using the regime on the
entry date (14,393 dip entries, 300 symbols, 2015-26, 126-session raw return):

| regime on entry | mean | median | % up | lost >20% | ranking IC |
|---|---|---|---|---|---|
| UPTREND | +8.5% | +1.9% | 53% | 15.1% | +0.071 |
| MIXED | +12.5% | +6.8% | 61% | 10.5% | +0.052 |
| DOWNTREND | **+21.3%** | **+17.5%** | **76%** | **6.5%** | -0.006 |

Without 2020 the downtrend mean is still +13.3%. By episode: 2016 went well,
2020 went very well, and early 2019 lost money (-5.5%, 40% up). Downtrend dip
entries were the *best* in the sample, so a block would have removed the best
trades. Three episodes is also too few to justify sizing *up*. The one thing
the regime clearly changes is how far the ranking can be trusted: in a
downtrend it has no information.

**What it does.**
- `regime.downtrend_action` in config: `inform` (default, measured), `reduce`
  (scale by `reduce_factor`), `block` (BUY → WATCH, with a rejection that
  says it was measured to cut the best entries).
- UNKNOWN never triggers the brake, so an index outage can't cancel a position.
  An invalid policy value falls back to `inform` with a warning.
- The regime is recorded with every committee run, inside `sizing_json` under
  `market_regime` (no Neon migration needed). This is the data that will
  eventually test the regime on real trades.
- The CMIO summary, BUY alerts, scan summary and Overview banner all show it.
- `daily_scan` sends a `regime_change` alert only on moves into or out of
  DOWNTREND (7 in 12 years). It's stateless: yesterday and today both come
  from the same index history.
- One index read per scan (`scan._run_committee_on`), not one per stock.

**State on 2026-09-23: DOWNTREND**, marginally (0.3% below the 200-DMA, with
the average down 1.1% over six months).

Reproduce: `python jobs/validate_conviction.py --universe 300 --years 11
--every 21 --dump obs.csv`. Prices are disk-cached, so a re-run takes about a
minute.

## Recording trades by Telegram message (built 2026-09-23)

The owner messages the bot after buying on Groww, and the trade lands in the
portfolio. Code is in `src/alerts/telegram_inbox.py`; tests are in
`tests/test_telegram_inbox.py`.

| Message | Result |
|---|---|
| `INDIANB 30`, `bought INDIANB 30` | BUY 30 |
| `sold INDIANB 30` | SELL 30, FIFO |
| `30` as a reply to a BUY / EXIT / TRIM alert | that alert's stock, with the side implied |
| `... @ 842.50` | exact price instead of an estimate |
| `undo` | reverses the last Telegram trade (only trades with `source='telegram'`) |
| `holdings` | open positions |

**Nothing listens continuously.** Telegram keeps unread messages for 24
hours. `process_pending` runs from `.github/workflows/telegram-inbox.yml`
every 15 minutes, every day. It also runs when the Overview or Portfolio page
loads (at most once a minute per session, see `src/ui/inbox.py`) and in the
daily scan before the holdings check.

**Rules not to break:**
- Only `TELEGRAM_CHAT_ID` is obeyed. Other chats are logged and ignored, with
  no reply. The repo is public and anyone can message a bot.
- Each update is claimed first. `telegram_inbox.update_id` is unique, and the
  transaction's order id is `tg-<update_id>`, so racing callers can't record
  twice.
- The trade date and price come from the message's own timestamp (IST), not
  from when it was processed. `prices.price_at` uses the 1-minute bar at or
  before that minute and falls back to the live quote. If neither answers, it
  asks for the price rather than guessing.
- A new position gets an exit doctrine, plus the committee's conviction and
  stop if the stock was assessed in the last 30 days, the same as the
  dashboard's entry form.
- **The Groww import replaces Telegram estimates instead of doubling them.**
  A row matching a `source='telegram'` transaction on stock, side and
  quantity, dated within 3 days (same day preferred, each matched once), is
  amended in place by `portfolio.amend_transaction`. That keeps the position,
  its FIFO order and its conviction.
- The bot token is in every API URL, so errors are redacted before they're
  logged, in both the inbox and `telegram.send`.

**Fixed along the way:** `portfolio.delete_transaction` used to leave a
closed-trade record behind when a closing sale was removed, which is a
phantom win or loss for the learning loop. It also left an empty position
when the only buy was removed. Both are handled now, and this affects the
dashboard's "Remove a transaction" as well.

## Morning schedule (changed 2026-09-24)

The scan used to run at 19:00 IST. At the owner's request it now delivers at
**08:00 IST, Monday to Friday**, before the 09:15 open. Each run covers the
previous session, so Monday's covers Friday.

- **Why it starts at 07:17.** GitHub starts scheduled runs late, often by
  10+ minutes and worst on the hour, and the scan takes about 10 minutes. The
  job starts at 07:17 IST (`47 1 * * 1-5` UTC), and `--send-at 08:00` holds
  every message, the failure alert included, until 08:00. A run that finishes
  after 08:00 sends immediately. Manual runs never wait. `timeout-minutes` is 75.
- **"Today" has no data in the morning.** `nse.last_completed_session()` is the
  previous weekday before 19:00 IST and today after. Three places use it:
  1. the delivery store, which walks back past holidays and skips rows it
     already has;
  2. the default end of `get_delivery_history`;
  3. the scan's `trade_date`.
  Before this fix, a morning run would have stored no delivery at all, and
  every stock's history walk would have requested today's missing bhavcopy
  from NSE (404s aren't cached).
- The Telegram inbox job still runs every 15 minutes, all day, independently.

## External timer: cron-job.org (set up 2026-09-24)

GitHub's own scheduler can't be relied on for timing on this free public
repo. On 2026-09-23 the 19:00 scan started 4h24m late, and the "every 15
minutes" inbox job ran every 2-3 hours. Both workflows are therefore also
started from **cron-job.org** (the owner's account) through GitHub's
`workflow_dispatch` API. Runs started that way were measured starting within
the same second.

| cron-job.org job | Schedule (Asia/Kolkata) | Target | Body |
|---|---|---|---|
| Morning Scan | Mon-Fri 07:25 | `daily-scan.yml/dispatches` | `{"ref":"main","inputs":{"morning":"true"}}` |
| Telegram inbox | every 15 min | `telegram-inbox.yml/dispatches` | `{"ref":"main"}` |
| Dip Committee - Intraday | Mon-Fri 09:25 | `intraday.yml/dispatches` | `{"ref":"main"}` (no inputs: the workflow would answer 422) |

Both are POST requests with the headers `Accept: application/vnd.github+json`,
`Authorization: Bearer <token>`, `X-GitHub-Api-Version: 2022-11-28` and
`Content-Type: application/json`. The token is a fine-grained PAT scoped to
`dip-committee` with **Actions: Read and write** only. It lives only in
cron-job.org and has an expiry date: the current one, named `cron-job.org
dispatch`, expires on **2027-12-25**. The first token (made 2026-09-24) expired
on 2026-12-23 at about 02:20 UTC. All three jobs then answered 401, and
cron-job.org disabled Telegram inbox after 26 failures, leaving GitHub's late
backup schedules (inbox every 4-7 hours, morning scan around 13:25 IST,
intraday around 16:25 IST). It was replaced on 2026-12-25.

- **Symptom of an expired token:** cron-job.org emails a failure, and the
  morning summary arrives late or not at all, since GitHub's own schedule is
  then the only trigger. Fix: generate a new token and paste it into all
  three jobs' Authorization header.
- **A new cron-job.org job defaults to UTC**, and a Custom schedule's hour and
  minute lists allow several selections at once (a stray "1" gave 01:01
  during setup). Check that "Next execution" reads 7:25 AM (9:25 AM for
  intraday). A test run answering **401** means the Authorization header
  holds no real token; **204** is success.
- GitHub's own schedules stay on as backups. `--once-per-session` makes the
  second morning trigger exit without doing anything, and inbox duplicates are
  harmless because each message is claimed before it's acted on.

## Strategy research, labels, and the learning loop (2026-09-24)

### Swing trading: researched, rejected
Six published rules (RSI(2), cumulative RSI(2), Double 7s, IBS, TPS, Nifty
5-day losers) × nine stop/target plans, on the Nifty 50. Plans were chosen on
2014-21 and tested untouched on 2022+, on the Nifty Next 50, and as a 5-slot
₹50k portfolio. Report: `reports/strategy_research.md`. Re-run it with the
`strategy-research` workflow (it runs on GitHub, ~3 minutes, no secrets).
- The win rates were real (59-71%), but **after Groww delivery costs
  (~0.46% a trade including slippage) profit factors were 0.92-1.14**,
  against 1.38-1.46 before costs. Every portfolio fell further than holding
  the Nifty 50 (−23% to −47% against −16.5%). None passed, so
  `swing.enabled: false`. **Don't enable swing without re-running the
  research.**
- The sanity check (RSI(2) on the Nifty 50 index, before costs) came out at
  a 65% win rate and profit factor 1.64, so the simulator is fine.
- Taking the *most oversold* signal first made portfolios worse (RSI(2):
  −0.30% per portfolio trade against +0.04% across all signals).

### Long-term stop: now −25% (was 2.5×ATR)
The 2.5×ATR stop the alerts used to show had never been backtested. Tested:

| Plan | 2022+ CAGR | 2022+ worst fall | Win rate |
|---|---|---|---|
| 2.5×ATR stop (old) | 12.3% | −20.9% | 24% |
| −25% stop (chosen) | 14.6% | −13.8% | 63% |
| chandelier 3×ATR(22) | 5.1% | −27.6% | 36% |

`sizing.stop_rule: pct`, `stop_pct: 25`. The sizer sizes against the real
stop, and the −25% signal says EXIT, not REVIEW. `stop_rule: atr` restores
the old behaviour, and its tests still run.

### Simulator
`src/strategy/simulator.py` supports:
- next-open or same-close fills
- resting stops and targets (the stop is assumed first when one bar touches both)
- Groww charges on every fill, plus slippage
- scale-ins and partial exits

It is separate from `backtest.run_backtest`, which fills at the close,
charges nothing, and is still used by the dashboard's Backtest page.

### Labels and strategy on positions
- Every alert header says `LONG-TERM` or `SWING`. The Telegram parser reads
  both the new headers and the old ones.
- `positions.strategy` and `committee_runs.strategy` were added to Neon by
  the guarded migration in `db.init_db` (`COLUMN_MIGRATIONS`). NULL means
  long-term.
- One stock can only be in one strategy at a time, because FIFO would
  otherwise sell the other strategy's shares.
- `swing SBIN 10` records a swing trade. Swing positions are tracked but get
  no exit alerts, because there's no tested swing exit.
- "lt" is deliberately not a keyword: LT is a Nifty 50 symbol.

### The learning loop (`src/learning/`, weekly `learn.yml`, Saturday)
- `checkpoints`: every committee run's excess return vs the Nifty 500 at
  30/90/180/365 days.
- `scorecards`: IC per bot and desk, with a verdict (predictive / noise /
  misleading / insufficient).
- `weights`: desk weights, auto-applied, with these guardrails:
  - 30 matured runs at 90 days before anything moves
  - shrinkage 0.7 toward the current weight
  - a 20% step limit
  - the change must also improve IC on the most recent 30% of runs
  - never rescaled to the old total, since that would break the step limit
  - every version kept; rollback is on the Learning page

  `committee.run` passes the active weights into `cmio.decide`.
- `postmortem`: every closed trade (wins included) gets its captured
  fraction, its alternative exits replayed on real prices, and which desks
  were right. The result goes to `lessons` and a Telegram trade review.
- `proposals`: rule changes, never applied automatically.
  - Filed only when there are ≥8 reviewed trades and the alternative wins
    by ≥2 points on average in ≥60% of trades.
  - Approve on the Learning page. The next weekly run then opens a pull
    request editing `config.yaml`, with the comments kept by
    `proposals.set_scalar`.
  - This needs "Allow GitHub Actions to create pull requests" turned on in
    the repo settings. If it's off, the owner gets a Telegram message saying
    so.
- **Timing:** the first 30-day outcomes arrive about 22 October 2026. The
  weights can't move until about 30 runs have 90-day outcomes (early 2027).
  Until then the loop measures and reports only.
- Not built: the swing decay guard. It's only needed if swing is ever
  enabled.

### Working without local pandas
Smart App Control blocks pandas on the dev PC. So all testing happens on
GitHub:
- `tests.yml` runs on every push to every branch.
- `tests/test_views.py` renders dashboard pages headlessly.
- Build on a branch, and merge to `main` only when CI is green. The 7:25
  morning job and the 9:25 intraday job run from `main`.
- **Branch names trigger research workflows:** `research/**` starts the 2-hour
  India strategy research, `us-research/**`, `etf-swing/**`,
  `option1-research/**` and `feature/intraday-**` start theirs. Name
  integration branches to avoid them (a `research/merge-reports` push started
  the India run by accident and had to be cancelled).

## Valuation Analyst (added 2026-09-28): the committee is now 24 bots

`ValuationAnalyst` sits on the equity desk (`src/agents/equity_desk.py`). It
judges whether a stock is cheap against two things:
- **its own history:** today's multiple against its median at the last
  fiscal year-ends. That comes from `eps_history` / `bvps_history`, which
  `fundamentals.valuation_inputs` adds, and the six years of prices the
  committee already loads.
- **its sector:** the median in the `sector_valuations` table, recomputed
  weekly (Sunday) by `jobs/sector_valuations.py` across all Nifty 500
  companies. The first run took 25 minutes and produced 11 sectors.

**Lenders** (`quality_gate.debt_exempt_sectors`) are judged on P/B.
**Everyone else** is judged on P/E, plus PEG (P/E ÷ 3-year profit CAGR) and
free-cash-flow yield.

Labels: CHEAP (score ≥ 1.5), FAIR, EXPENSIVE (≤ −1.5), LOSS-MAKING. The
headline appears in the LONG-TERM BUY alert, and "looks cheap" appears
against each candidate in the summary (`scan._valuation_of`).

The Fundamental bot no longer scores P/E, since counting it twice would
double its weight. Like the rest of the committee, this can't be
backtested. The learning loop will score it once outcomes mature.

## October 2026: fixes, the live BUY rule, failed research, and intraday

### Two bugs that blocked or blinded the committee (fixed 2026-10-05 and 10-12)
- **The forensics veto fired on immaterial numbers and on lenders.** From
  29 Sep to 5 Oct it vetoed every new candidate. Nestle India was vetoed for
  receivables growing 70 points faster than sales, at 7 days of sales; Shriram
  Finance and Nuvama for cash flow below profit, which is how lending works.
  Now: the receivables test counts only at >= 30 days of sales
  (`MATERIAL_RECEIVABLE_DAYS`), debt growth is ignored below debt/equity 0.2,
  and lenders (`quality_gate.debt_exempt_sectors`) skip the cash-flow,
  receivables and debt tests (`LENDER_EXEMPT_FIELDS`), abstaining when nothing
  else is left. Real vetoes (Triveni Turbine, Emmvee) still fire.
- **Symbols containing "&" reached NSE as `symbol=J`.** J&KBANK, M&M and the
  like got empty announcements, insider trades and shareholding, silently.
  `nse._symbol_param` URL-encodes the symbol in all three requests, and the
  cache keys use the encoded form so stale empty results were dropped.
  J&KBANK went from 56 on 64% coverage to 52 on 82%.

### The live BUY rule (option 1) and its sizing (2026-10-17)
- **BUY = passed the screen, and the committee does not object** (no forensics
  veto, conviction >= 50: `committee.min_conviction_to_alert`). If sizing or
  the regime refuses a position the stance shows WATCH, so a BUY alert always
  carries a size.
- **Every buy is 8% of capital**, whole at the signal, at most 15 positions
  (`sizing.mode: fixed_pct`, `fixed_position_pct: 8`,
  `staged_entry.enabled: false`). The 6% heat cap does not apply in this mode:
  15 x 8% at a -25% stop is up to 30% of capital at risk. Sector (25%), cash
  and minimum-size limits, the veto and the conviction floor still apply.
- **Delivery no longer gates** (`delivery.gate: false`,
  `screener.apply_delivery_gate`): a failed delivery stage passes with its
  reasons kept as a note.
- Evidence: `reports/option1_research.md` (`jobs/option1_research.py`,
  workflow `option1-research.yml`). Delivery replayed point-in-time from 1,759
  NSE bhavcopies (the archive starts January 2020; 2018 and earlier 404):

  | Version, Rs 5 lakh | 2020-21 | 2022+ | 2020+ |
  |---|---|---|---|
  | Dip rules, 8% x 15 | 38.1% / -33.9% | 16.5% / -14.1% | 17.9% |
  | Dip + delivery, 8% x 15 | 29.2% / -32.5% | 14.3% / -15.6% | 15.2% |
  | Dip + delivery, 3% x 8 (old live sizing) | 6.1% / -9.3% | 3.0% / -6.1% | 4.4% |
  | Nifty 50 | 19.4% / -38.4% | 5.9% / -16.5% | 9.9% |

  Growth a year / worst fall. Expect about 115 buy calls a year (54-207), more
  after selloffs. The quality gate and the committee cannot be replayed and
  are assumed to pass.

### Research that failed, and was removed (the standing rule)
- **US stocks and ETFs** via Groww (`reports/us_research.md`,
  `reports/us_per_stock.md`; `us.enabled: false`). The live dip rules on the
  S&P 500 + Nasdaq-100 and 30 ETFs, after Groww's US costs: 15.2% vs SPY 14.8%
  in 2014-21 but 5.6% vs 12.2% from 2022. Per stock, the pre-registered group
  (the January 2014 Dow) trailed SPY over the same dates in both periods
  (-3.7 and -9.5 points). The down-day volume stand-in for delivery did not
  help. Universe from Wikipedia: the Nasdaq-100 list moved to "List of
  NASDAQ-100 companies"; parse with BeautifulSoup (pandas.read_html needs
  html5lib, not installed).
- **ETF relative-strength swing systems** (the owner's proposal: 2A
  gold/silver, 2B sector ETFs, 3 a 3-slot portfolio;
  `reports/etf_swing_research.md`). 2A: profit factor 0.33 in 2014-21 (its
  good 2022+ is the 2025-26 metals rally); 2B: 1.10 in 2014-21; the portfolio
  lagged NIFTYBEES in both periods. For anyone revisiting: equity ETFs pay STT
  0.001% on sells only, not 0.1%; Yahoo has two bad days (19-20 Dec 2019) in
  GOLDBEES and NIFTYBEES at 1/100 and 1/10 scale (`etf_swing.repair_splits`);
  Yahoo has no history for the Metal and Auto indices (`etf_swing.composite`
  builds them from the top 5 stocks). A circulated results table claiming
  +180% in 24 months for these systems was arithmetic on the worked examples,
  not a backtest.
- The simulator gained two hooks for this research: `cost_fn` (another
  market's cost schedule) and `size_fn` (e.g. a fixed rupee risk to the
  stop). Indian runs are unchanged without them.

### Intraday: ORB + VWAP/20-EMA pullback (paper since 2026-10-19)
A separate strategy (`src/intraday/`, `intraday:` in config, tables
`intraday_bars` and `intraday_trades`, label `INTRADAY · PAPER`). Nothing in
it reads or writes the screener, committee, sizing or portfolio, and the
Telegram recorder ignores replies to INTRADAY messages.
- **Instruments:** NIFTYBEES and BANKBEES. The indices carry no volume, so
  VWAP needs the ETFs; one futures lot risks more than Rs 5,000 at these stops.
- **Rules** (`orb.session_events`, one pure function over completed 5-minute
  bars, shared by the backtest, the live job and the tests):
  - opening range from the 9:15-9:25 bars; the day is skipped above a 0.85%
    (NIFTYBEES) / 1.10% (BANKBEES) range
  - arm on a close beyond the range, with the close beyond VWAP and the
    20 EMA, volume above its 10-bar average, and the EMA moving the trade's
    way and on its side of VWAP (bars starting 9:30-10:55)
  - enter on the first candle, 2nd to 6th after the breakout, that closes
    back beyond both lines after a touch within 0.15% of the EMA or VWAP, with
    lighter pullback volume and RSI(14) on the trade's side of 50; entries
    until 13:30; one trade per ETF per day
  - stop beyond the pullback's extreme or 0.10% beyond VWAP, whichever is
    further
- **Targets: half at 2R (stop to entry), the rest at 2.5R** (`partial_r`,
  `final_r`), else a 5-minute close back through the 20 EMA, else 15:10.
  Chosen 2026-10-18 by a pre-set rule (beat the document's 1.5R / 3R in both
  halves of the 60 sessions). The final target hardly mattered; selling half
  at 2R did.
- **Size:** Rs 5,000 / stop distance, capped at Rs 7.5 lakh exposure (Rs 1.5
  lakh margin x 5 MIS). Stops are about 0.25-0.5%, so the cap usually binds
  and trades risk about Rs 1,900-2,300.
- **Paper test** (`orb.PASS`): after 40 trades, profit factor >= 1.3, a
  positive average after costs, worst drawdown no deeper than 10%. Pass:
  `intraday.mode: live`. Fail: removed.
- **Backtest so far** (`jobs/intraday_research.py`, weekly on Saturdays and on
  demand): 62 sessions, 22 trades, 45% won, profit factor 1.61, +Rs 11,995.
  Shorts carried it (the period was a selloff). A first look, not a verdict.
- **Live job** (`jobs/intraday_live.py`, `intraday.yml`): one run a day,
  started at 9:25 IST by cron-job.org (the backup schedule is also 9:25 and
  usually late). It wakes 20 seconds after each candle, sends SETUP / SETUP
  OFF / BUY / SHORT / PARTIAL / EXIT, saves the trade, stores the day's bars
  and sends a 15:12 wrap-up. A second start the same day exits
  (`claim_session`). It stops by `max_job_minutes` (352) after starting: a
  9:12 start hit GitHub's 6-hour cap at 15:10 on 19 and 21 October and lost
  both wrap-ups.
- **Data delay:** Yahoo's 5-minute bars were present 20 seconds after each
  candle closed on every check (19 and 21 Oct), and the over-2-minutes
  warning never fired. Yahoo keeps only 60 sessions of 5-minute bars, which is
  why they are stored. Alternatives looked at: Groww's Trade API (live data,
  5-minute history from 2020, TOTP login without daily approval, about Rs 499
  a month plus GST, ETF coverage unconfirmed); free broker APIs (Angel One,
  Fyers, Upstox) each need an account, and Upstox needs a fresh token daily.
  The owner chose to stay on Yahoo.
- **First paper trade:** 21 Oct, BANKBEES short at 575.28, stop 577.00, half
  at 2R and the rest at 2.5R, +Rs 4,683 after costs (+2.1R). 20 Oct was a
  market holiday (Dussehra), and the job correctly stopped at 9:40.

### Public demo page (2026-10-22)
A read-only page for anyone (the owner links it from a resume):
https://neevoswal19-maker.github.io/dip-committee/. `src/public_site.py`
gathers the latest scan funnel, the committee's verdicts, BUY calls from the
last 60 days, the market trend and the intraday paper test, and renders one
static HTML file with no scripts; `jobs/public_site.py` writes it and
`public-site.yml` deploys it to GitHub Pages (enabled with build type
"workflow"). **It never reads positions, transactions, trades, sizing or
secrets** - tests plant a holding and check it, and listen on the engine to
prove no portfolio table is queried. Motion only moves content, never hides
it (animations do not run in background tabs or link previews). The
Streamlit dashboard stays private behind its password.

### Correction buying and news catalysts (researched 2026-10-30)
The owner's two ideas, each tested with rules and pass criteria fixed before
running (reports in `reports/`):

- **Corrections from the all-time high** (`correction_research.md`, 10/15/20%
  falls, 2005-2026): every "no stop" variant passed, every -25%-stop variant
  failed. But buying *every* stock in today's Nifty 500 at the same moment beat
  the index by almost as much: survivorship (only today's members are in the
  data), not skill. Not deployed.
- **Short corrections** (`short_correction_research.md`, the owner's version:
  5/7/10% below the 3/6/12-month high, sell at the stock's own high or after 6
  months; 18 variants; must also beat buying every stock): one passed,
  narrowly - **5% below the 3-month high, Nifty 100**: +4.4% a correction
  against the index's +2.3%, but only +0.4 points over buying every stock (31
  of 53). About 2.6 corrections a year.
- **News catalysts** (`news_research.md`, 386,494 filings since 2018,
  orders/acquisitions/capacity/approvals): all four failed. After each
  stock's own drift the news adds about nothing. Not built.

**Paper test of the short-correction variant (since 2026-10-31).** At the
owner's request it runs on paper in the morning job (`src/correction_paper.py`,
config `correction:`): when the Nifty 500 closes 5% below its 3-month high, a
`CORRECTION · PAPER BUY` message lists the Nifty 100 stocks that fell further
with their targets; the next mornings fill them at the open, walk them with the
backtest's own `trade()`, send `SELL` messages for targets and 6-month exits,
and score each finished basket against the index and against buying every
stock (`BASKET DONE`). Tables `correction_episodes`, `correction_trades`.
The correction already running on 31 Oct (triggered 15 Sep) was not
backfilled; the test starts with the next one. Separate from the dip
strategy; never on the public page.

## Open questions

- **Does the committee's conviction predict returns?** Still open. It cannot
  be backtested (past news, filings and fundamentals cannot be rebuilt), so
  the learning loop measures it live: first 30-day outcomes about 22 October
  2026, enough 90-day outcomes to move weights in early 2027. Until then the
  committee is used only as a gate (a veto, or net-negative below 50), never
  to size or rank.
- **Does the intraday strategy have an edge?** The 40-trade paper test
  decides; at about one trade every three sessions that is roughly six months.
- **The Groww importer is unverified against a real file.** Built against a
  synthetic one with alias matching and a manual column mapper. Ask the owner
  for an actual export.
- **Historical committee backtesting is limited.** Shareholding and insider
  data aren't available point-in-time, so a historical run can only validate
  the price/delivery/fundamental bots. Say so rather than implying full coverage.

## Working style the owner expects

- Numbers get measured, not assumed — and when an earlier estimate was wrong,
  say so plainly and correct it.
- Thresholds are calibrated against observed distributions, and the percentiles
  go in the config comment.
- Caveats are stated up front, not buried. A backtest that hides survivorship
  bias is worse than none.
- Design skills in the owner's CLAUDE.md apply to frontend work — see the table
  there for which skill covers what.
- **A strategy that fails its backtest is removed, not run anyway.** Pass
  criteria are written down before the test runs and not loosened after. When
  the owner proposes a strategy, test it first and say plainly if it fails.
- Secrets never go into chat: tokens and keys live in GitHub secrets,
  cron-job.org, `.env` and Streamlit's settings, set by the owner.


---

## Deployed and running

Live as of 2026-09-23. All of it on free tiers.

| Piece | Where |
|---|---|
| Repo | github.com/neevoswal19-maker/dip-committee (public) |
| Database | Neon Postgres, ap-southeast-1, pooled endpoint |
| Dashboard | Streamlit Community Cloud, **Python 3.12** |
| Scheduled scan | GitHub Actions, started 07:25 IST Mon-Fri by cron-job.org (07:17 schedule as backup), messages held until 08:00 |
| Alerts | Telegram @cmiostock_bot |
| Intraday paper job | GitHub Actions `intraday.yml`, started 09:25 IST Mon-Fri by cron-job.org, runs to 15:12 |
| Public demo page | https://neevoswal19-maker.github.io/dip-committee/ - GitHub Pages, rebuilt by `public-site.yml` after every morning scan and intraday run, and daily at 16:00 IST |

Verified end to end: a real Actions run scanned 120 stocks in 320s, wrote to
Neon, and delivered a Telegram summary. Exit 0.

**A full 500-stock run takes 15-20 minutes on a runner**, most of it the
20-requests-per-minute limiter in `cache.py`. The job timeout is 30 minutes,
so the headroom is thinner than it looks. If the scan ever starts timing out,
raise `timeout-minutes` before touching the rate limit - the limiter is what
keeps NSE serving us.

Secrets live in four places and must be kept in step: `.env` (local,
gitignored), `.streamlit/secrets.toml` (local, gitignored, TOML shape),
GitHub repository secrets, and Streamlit's Advanced settings.

### The original deployment sequence, for reference

1. **Push** - create a public GitHub repo, `git remote add origin ...`,
   `git push -u origin main`. One commit exists already.
2. **Neon** - create a project, copy the connection string.
3. **Backfill** - with `DATABASE_URL` set locally, run
   `python -c "from src.data import nse; print(nse.backfill_delivery_bars(90))"`
   so the first cloud scan reads delivery from the database instead of making
   sixty NSE requests.
4. **Telegram** - create a bot via @BotFather, message it, get the chat id from
   `api.telegram.org/bot<TOKEN>/getUpdates`.
5. **Secrets** - the same four in both GitHub repository secrets and Streamlit
   Advanced settings: `DATABASE_URL`, `DASHBOARD_PASSWORD`,
   `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`.
6. **Streamlit Cloud** - deploy from the repo, main file `app.py`, and
   **set Python 3.12 in Advanced settings**. The default is 3.14 and it does
   not work; the version cannot be changed later without deleting the app.
   `.streamlit/secrets.toml` is generated locally (gitignored) in the TOML
   shape Streamlit's Secrets box expects.
7. **Verify** - trigger the Daily scan workflow manually from the Actions tab,
   confirm a Telegram message arrives, open the app and check the password
   gate holds and the candidates match.

`python jobs/keepalive.py` answers "is the deployed system still working" and
names what is wrong rather than just failing.

**Still untested: Postgres.** Every test so far has run on SQLite. Run the
suite once with `DATABASE_URL` pointing at Neon before trusting the deployment
- booleans, `nulls_last()` in `scan.candidates_for` and the JSON-in-Text
columns are the things most likely to differ.