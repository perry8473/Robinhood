# Next-Day Watchlist — After-hours build 2026-12-04, trued up 8am 2026-12-07 (for today, Monday 2026-12-07)

> **PROVISIONAL — RESEARCH ONLY. NOT A TRADE LIST.** Nothing below is pre-approved. Every entry must be re-verified against live price action and a fresh options chain at the open before being treated as an actionable candidate.

## Step 0 — held position defense check (8am true-up)

**Zero equity and option positions open on the account.** Confirmed via `get_equity_positions`. Nothing to defend pre-market this morning.

## 8am true-up — overnight/pre-market summary

Broad tape: SPX/NDX roughly flat vs. Friday's close as of this read (stale index snapshot); **VIX 22.67**, up from Friday's 21.67 — modestly more elevated. Futures mixed/soft: Dow flat-to-up, S&P/Nasdaq futures down ~0.2-0.8% depending on the snapshot, with two separate headwinds cited — markets pricing a high probability (~95% per one source, though this conflicts with last night's "no hike expected" read — treat as unsettled going into Wednesday's FOMC) of a quarter-point Fed move Dec 9, and a fresh Nvidia-specific DOJ-investigation headline weighing on chip-adjacent sentiment this morning. ([finance.yahoo.com](https://finance.yahoo.com/markets/live/stock-market-today-monday-december-7-dow-sp-500-nasdaq-092820982.html), [investing.com](https://www.investing.com/news/stock-market-news/premarket-movers-tesla-drops-nvidia-anthropic-slides-5070738))

No fresh AM high-market-cap earnings today (MOMO reported this morning but isn't high-market-cap-flagged; TOL still reports **PM** today as expected — a Tuesday pre-market catalyst, not today's). Pre-market small-cap-tech shortlist scan (Step 3b, scan_id `4ab9bad9...`): **0 results** — nothing qualifies this morning.

## Market context — today (Friday 2026-12-04)

A difficult, risk-off session. The November jobs report shocked to the downside (payrolls **-6,000** vs. +90,000 expected, unemployment rate ticked down to 4.0% only because of workforce exits), which pulled forward rate-cut odds and rallied Treasuries — but equities sold off anyway as a separate, dominant catalyst (a weak OpenAI revenue update) deepened an AI-sector selloff that started overnight. **Close: Dow -0.8% (50,760), S&P 500 -1.5% (7,297), Nasdaq Composite -2.4% (24,186). VIX 21.67**, up from ~19.9 this morning — elevated but not panic-level. ([kiplinger.com](https://www.kiplinger.com/investing/stocks/nasdaq-drops-586-points-as-openai-sinks-tech-stocks-stock-market-today), [cnbc.com](https://cnbc.com/2026/12/04/jobs-report-november-2026-.html))

User called a **stand-down on new entries for the rest of today** (tough market, Friday) — honored; this file is research-only regardless and carries forward into Monday's live cycles under normal authorization.

## Step 1 — today's full-day earnings follow-through (continuing last night's AH beats)

S, PD, and CHPT all reported beats AH Wednesday 12/2 and gapped up at Thursday's open; today (Friday) is their first full regular session and the quality of the follow-through diverged sharply:

| Ticker | Today's close vs. Thu close | Intraday pattern | Read |
|---|---|---|---|
| **S** (SentinelOne) | $26.58 → **$31.89 (+20.0%)** | Opened +10-14%, then **extended higher through the session**, closing near its highs. | **Strongest quality signal on the board.** Q3 beat (EPS $0.11 vs $0.09 est, revenue +22% to $314.7M), raised FY guidance ($1.209B revenue, $0.34 EPS), new $300M buyback. Multiple fresh price-target hikes today: JPMorgan $33 (from $26), Jefferies $35 (from $30), Piper Sandler $30 (from $20). Genuine follow-through against a broad market headwind is the signal that matters most. Caution: already up ~20% in one session — not a chase at Monday's open; want to see a controlled pullback/consolidation, not a gap-and-extend, before treating as actionable. ([investing.com](https://www.investing.com/news/stock-market-news/why-is-sentinelone-stock-surging-today-93CH-5066603), [marketbeat.com](https://www.marketbeat.com/instant-alerts/price-sentinelone-nyse-s-stock-jumps-144-on-earnings-beat-2026-12-04/)) |
| **PD** (PagerDuty) | $14.69 → **$15.55 (+5.9%)** | Opened strong (+17.8%, ~$17.30 by 10am), then **faded hard all session**, closing well off the highs. | **Distribution pattern — demoted.** Beat on EPS ($0.42 vs $0.36) and raised FY27 revenue guidance, but revenue growth itself was thin (+1.2%), and the day's price action shows the initial pop was sold into, not bought. This matches the morning's live read (base broke down ~11:30am-12:15pm). Not a long candidate for Monday unless a fresh base forms; treat as a cautionary, not bullish, example of this pattern. ([gurufocus.com](https://www.gurufocus.com/news/9240216/pagerduty-pd-stock-is-up-178-today-q3-earnings-beat-estimates), [tickeron.com](https://tickeron.com/blogs/why-is-pagerduty-inc-pd-stock-up-9-46-today-53797/)) |
| **CHPT** (ChargePoint) | $8.44 → **$9.41 (+11.5%)** | Reports varied widely through the day (one source saw +51.8% near 10am at ~$12.81), then **faded sharply** to close well under half that gain. | **Same distribution pattern as PD, more extreme — demoted.** First-ever positive adjusted EBITDA and a revenue beat are real, but GAAP loss remains ($25.2M), software sales slowed, and analyst sentiment stayed mostly cautious (7 Hold / 3 Sell despite several target hikes). The magnitude of today's fade from intraday highs is a red flag for Monday; do not treat the AH/early pop level as a reference point. ([gurufocus.com](https://www.gurufocus.com/news/9240212/why-is-chargepoint-chpt-stock-soaring-today-q3-beat-first-positive-ebitda), [247wallst.com](https://247wallst.com/investing/2026/12/04/chargepoint-stock-soars-15-after-its-first-ever-positive-adjusted-ebitda/)) |

**Tonight's own AH earnings slate (for tomorrow's would-be reactions):** checked `get_earnings_calendar` for today, 2026-12-04 — only thin/micro-cap/unverified names reported (NTIOF, JFIN, CMCM, GWHTQ, KPTIQ, DRCT, RBNE, ITP, VMAR, MPU, WYHG, TOUR). **No fresh, notable AH catalyst tonight.**

## Step 2 — Monday 2026-12-07's scheduled earnings

Checked both unfiltered and `filter=high_market_cap`. Unfiltered Monday slate: ODC, SGU, **TOL** (Toll Brothers), PRPH (x2 dup), SGMOQ, CBAT, MOMO. High-market-cap filter returns only **TOL** — reports **PM** (after Monday's close), EPS est. $4.87, not yet reported. **No AM high-market-cap earnings catalyst for Monday's open.** TOL's report is a Tuesday pre-market catalyst, not a Monday one — flag for the after-hours build Monday night, not for Monday's open.

## Step 3 — scheduled macro events, Monday 2026-12-07

Monday itself carries only minor, low-impact data: a 10:00am ET employment trends index, 11:00am NY Fed inflation-expectations survey, a $58B 3-year note auction at 1:00pm, and October consumer credit at 3:00pm — none with a history of moving the broad tape materially. **The week's real catalysts land later**: FOMC rate decision Wednesday 12/9 (2:00pm ET decision, 2:30pm press conference, current fed funds range 3.75-4.00%, no hike expected per most sources despite one outlier framing), and November CPI Thursday 12/10. Monday will most likely trade on carryover sentiment from today's AI-selloff and whether dip-buying shows up, not on its own scheduled data. ([fedratecalc.com](https://fedratecalc.com/fomc-meeting-schedule/), [jorgai.com](https://jorgai.com/blog/stock-market-week-december-7-2026))

## Step 4 — overnight/today's-movers follow-through, other baskets

- **Quantum computing basket** (RGTI, QBTS, ARQQ) — **no bounce; weakened further.** RGTI $12.03 → $10.68 (-11.2%), QBTS $10.64 → $9.51 (-10.6%), ARQQ $26.05 → $23.97 (-8.0%). The broad AI/tech selloff dominated the full session with zero relief. Off the active list for Monday absent a fresh reversal signal at the open.
- **Optoelectronics/photonics watch — AAOI / COHR** — **confirmed, worsening sector-wide weakness.** AAOI $43.73 → $39.26 (-10.2%), COHR $270.04 → $244.32 (-9.5%). Same Marvell-read-through/sector-wide drag flagged this morning, now confirmed through the full session with no stabilization. AAOI remains excluded from new-entry candidacy regardless per the standing rule. Standing watch only, not actionable.
- **Crypto basket** — not re-checked in this pass; bitcoin was already pressured this week on the cryptography-security headline; broad risk-off today is a further headwind. No long thesis, no short mechanism on this account.

## 8am true-up — pre-market status of Friday night's candidates

Pre-market prices below vs. Friday's (2026-12-04) official close, as of ~7:52am ET. Thin pre-market prints — re-verify live at the open.

| Ticker | Friday's close | Pre-market now | Status |
|---|---|---|---|
| **S** | $31.89 | $32.20-32.40 (**+1.0%**) | **STRENGTHENED (modest)** — holding and slightly extending its Friday gain despite a soft/mixed futures tape. Still the cleanest signal on the board; this is a small extension, not a fresh pop — continues to argue for a patient pullback entry rather than a chase. |
| **PD** | $15.55 | $15.40-16.99 bid/ask, last $15.61 (**+0.4%**, wide spread) | **UNCHANGED** — flat pre-market, no new information. Still needs a fresh base before reconsidering as a long per Friday's distribution read. |
| **CHPT** | $9.41 | $9.13-9.27 (**-1.4%**) | **WEAKENED (further)** — confirms Friday's distribution/fade pattern; no pre-market bounce. |
| **RGTI, QBTS, ARQQ** (quantum basket) | $10.68 / $9.51 / $23.97 | $11.10 / $9.96 / $24.78 (**+4.0% / +4.7% / +3.6%**) | **Tentative bounce** — first relief after three straight down days, but pre-market volume is thin and this could easily be noise. Needs live confirmation at the open before treating as a real reversal; Technology-sector slot remains open (zero current tech positions) if it clears live. |
| **AAOI, COHR** | $39.25 / $244.30 | $37.10-37.20 / $228.00-228.60 (**-5.3% / -6.5%**) | **WEAKENED (further)** — continuing sector-wide optoelectronics weakness, worse than Friday's close. Standing watch only, not actionable; AAOI excluded regardless. |

## Ranking for today's open (post-true-up)

1. **S** (SentinelOne) — top watch, **strengthened modestly**, still the cleanest signal: genuine Friday follow-through plus a small pre-market extension against a soft tape, raised guidance, new buyback, three analyst price-target hikes. **Not a chase** — want a controlled pullback/consolidation entry, verified live, not a gap-and-extend.
2. **PD, CHPT** — remain watch-only. PD flat, CHPT weakened further pre-market; Friday's distribution read stands. Re-verify fresh at the open.
3. **Quantum basket (RGTI, QBTS, ARQQ)** — demoted but showing an early pre-market bounce; unconfirmed, thin volume. Re-verify live before any Step 6 structure call.
4. **AAOI/COHR** — standing watch, bearish move continuing to worsen, not actionable; AAOI excluded regardless.
5. No other names clear this pass — no AM earnings catalyst today, pre-market small-cap-tech scan returned zero results.

## Options note (top candidate only — S)

Per the standing OPTIONS CONSIDERATION rule, only the #1 ranked name is refreshed here. Marks below are still Friday's regular-close (options don't trade pre-market) — **PRELIMINARY**, re-price live once the market opens.

| Ticker | Contract (12/18 exp, 11 DTE) | Mark (Friday close, stale) | OI / Vol | Structural read |
|---|---|---|---|---|
| **S** | $32C | $1.65 mark ($165/contract), delta 0.52 (ATM) | 408 / 612 | **PASS structurally** — DTE in window (11), listed chain confirmed, OI/volume solid, premium well under the sizing cap. Bullish (call). Will need live re-pricing once the market opens given S's own modest pre-market extension. |
| *(alt)* **S** | $33C | $1.25 mark ($125/contract), delta 0.43 (slightly OTM) | 361 / 199 | Also structurally passes but thinner liquidity and further OTM than the $32C — $32C remains the primary read. |

## Status

File trued up for today, Monday 2026-12-07. Top candidate unchanged: **S (SentinelOne)** — modestly strengthened pre-market, still watching for a pullback entry rather than a chase. **PD** flat/unchanged, **CHPT** weakened further — both remain watch-only. Quantum basket (RGTI/QBTS/ARQQ) showing a tentative, unconfirmed pre-market bounce. AAOI/COHR standing watch continues to worsen, not actionable. No new overnight-catalyst names surfaced; pre-market small-cap-tech shortlist is empty.
