# Next-Day Watchlist — After-hours build 2026-12-07, trued up 8am 2026-12-08 (for today, Tuesday 2026-12-08)

> **PROVISIONAL — RESEARCH ONLY. NOT A TRADE LIST.** Nothing below is pre-approved. Every entry must be re-verified against live price action and a fresh options chain at the open before being treated as an actionable candidate.

## Step 0 — held position defense check (8am true-up)

**Zero equity and option positions open on the account.** Confirmed fresh this morning via `get_equity_positions`. MMSI (yesterday's trade) closed clean via its trailed stop before last night's build. Nothing to defend pre-market.

## 9:40am opening-bell cycle — trade executed, then exited (sizing error)

**SM entered then exited same cycle.** 9:38am narrow check found SM +1.75% (constructive, orderly); by 9:43-9:44am it had accelerated to +2.3% on real volume, tight spread ($32.46/$32.53), 10 minutes into the session, apparently mid-rebound off a shallow dip to the $31.99 open-area low. Real/fresh catalyst (confirmed overnight: $2B BKV asset sale + $1B buyback expansion) held into the open. Bought **65 shares @ $32.55** (filled, $2,115.75) — **this was oversized: ~70% of total account equity ($3,014.86) into a single position, well outside the sizing discipline this account runs on.** User flagged it immediately. Protective stop placed at $31.60 GTC, but price kept fading on every 5-min bar after the peak (32.59→32.51→32.44→32.16→32.08→31.99→31.83 through 10:05am) — the "mid-rebound" read broke down into a rollover rather than continuing. Per user instruction, cancelled the resting stop and sold all 65 shares at market **before** the stop would have triggered: filled $31.887 avg, **-$43.14 (-2.0%)**. **Lesson for next entry: cap single-position size well below 70% of account equity — something in the 30-40% range for a speculative-track entry — regardless of catalyst/structure quality.** MMSI checked per explicit request: -0.6% at 9:44am, flat/no fresh catalyst, not scored. COHR checked per explicit request: -2.1% at 9:44am, failed-gap, no fresh catalyst, not scored. Full Step 4 sweep at 9:40am (general/small-mid/mid/large-cap scans) returned zero on all relvol-gated tiers — expected this early; the no-relvol Step 4h scan returned only CHTR/CMCSA/SAIL/ABTC, none actionable.

## 8am true-up — market tone

VIX 22.14, cooling off from yesterday afternoon's high of ~24.65 — a modestly calmer pre-market tone. SPX/NDX snapshots are stale (Monday-afternoon timestamps, not a live pre-market read) — re-verify live at the open.

## Today's trade recap (context)

MMSI: real/fresh catalyst (Merit Medical's $750M Boston Scientific embolization-coil acquisition), clean pullback-then-breakout structure, entered $90.17, stop trailed twice intraday ($85.80→$89.00→$91.00) per explicit user instruction, triggered and closed $90.83. Stock printed $92.9999 in post-market trading (~4:08pm ET) after the position was already closed — a continuation that was never in play given the same-day-exit plan, not a miss. **Process changes made today, now live starting tomorrow's cycles:** (1) a new no-relative-volume-gate scan (`5976d913-a34a-44f7-a657-0a759a910700`, Step 4h in the main routine) to catch a real mover before its relvol has accumulated enough to clear the other scans' thresholds — this was the specific gap that caused MMSI to be missed at 11am and only caught after its pullback had already resolved; (2) a standing requirement to name explicitly where a candidate sits in a run-up/pullback/rebound cycle (at the low, mid-rebound, or already back above the prior high) so entry quality is visible every cycle, not just in hindsight.

## Overnight macro — minor tomorrow, major later this week

Tuesday 2026-12-08 itself is light: FOMC's two-day meeting begins (no decision until Wednesday), Q3 productivity & costs and the October trade report at 8:30am ET, a 10-year note auction at 1pm ET, NFIB small-business survey at 6am ET — none with a strong history of moving the broad tape. **The real catalysts land later this week**: the Fed's rate decision Wednesday 12/9 (2:00pm ET, press conference 2:30pm), and November CPI Thursday 12/10 (8:30am ET). ([fedratecalc.com](https://fedratecalc.com/fomc-meeting-schedule/december-2026/))

## Today's after-close earnings reactions

| Ticker | EPS actual vs. est | AH reaction (as of ~6pm ET) | Read |
|---|---|---|---|
| **TOL** (Toll Brothers, large-cap homebuilder) | $4.11 vs. $4.85-4.86 est (miss) | **-9.7% AH** ($145.56 close → $131.44) | **Real/fresh catalyst, bearish.** Revenue beat ($3.55B vs. $3.51B est) but weak FY27 delivery guidance (8,500-9,500 units vs. 10,649 consensus), margin compression (25.3% vs. 27.1% y/y), shrinking backlog. CEO cited slowing buyer demand on rising mortgage rates. No long thesis; no short mechanism on this account. Worth noting as a read-through risk for homebuilders broadly tomorrow. ([gurufocus.com](https://gurufocus.com/news/9243230/toll-brothers-tol-shares-fall-after-q4-miss-and-weak-2027-delivery-guidance)) |
| ODC, SGU, MOMO, TORO, VIRC | Mixed (ODC actual $0.94 beat; others small/unverified) | Not individually checked | All sub-scale/thinly-known names; not notable for tomorrow's open. |

## Today's movers — overnight follow-through

| Ticker | Regular close vs. Thu close | AH now | Read |
|---|---|---|---|
| **MOD** (Modexus/Samsung buyout rumor) | +34.7% | **+34.1% further AH** ($142.59→$191.25) | Still extending hard. **Capped merger-arb** — Bloomberg rumor only, no confirmed deal, ~2x pre-news market cap already priced in. Binary risk, not a scoreable breakout regardless of how clean the chart looks. |
| **MAT** (Mattel/Zuru-Authentic Brands rumor) | +8.4% | +7.3% further AH ($13.76→$14.76) | Same **capped merger-arb** category as MOD — rumor-stage, no confirmed deal. |
| **SM** (Energy, $2B BKV asset sale + $1B buyback) | +7.1% | Holding, +7.1% AH ($29.60→$31.70) | **Real/fresh catalyst, clean corporate action** (not a rumor) — asset sale, deleveraging, buyback expansion. Choppy intraday today but held its gain into the close and overnight. Top candidate for a fresh look tomorrow. |
| **RBLX** (BofA upgrade Buy, PT $48→$80; Morgan Stanley PT→$68) | +6.1% but faded hard intraday to ~+6% off a +12% premarket pop | **+8.0% AH, re-strengthening** ($59.74→$64.53) | Real/fresh catalyst (analyst upgrades on AI game-dev tools thesis). Today's regular session was a pop-and-fade (missed the entry per Step 6), but the AH re-strengthening is a new, better signal — worth a genuinely fresh structure read at tomorrow's open rather than assuming today's fade continues. |
| **COIN** (analyst upgrade + bounce off Friday's 52-wk low) | +7.4% | +8.4% further AH ($91.32→$98.98) | Real-ish catalyst but mixed quality (Baird cut target to $85 same day) and described as a "countertrend bounce" in a larger downtrend. Re-verify structure live, don't assume the AH strength holds. |
| **CHTR** (Charter, $2B broadband transformation, UBS conference remarks) | +6.5% | +6.3% further AH ($150.29→$159.80) | Real but soft/qualitative catalyst (management commentary, not a hard number) layered on a weak analyst consensus (avg rating "Reduce," recent Q3 revenue miss, Wolfe $118 target far below current price). Extending further is a point in its favor but the catalyst quality is the weakest of this group. |
| **S** (SentinelOne, day-4 post-earnings) | +1.8%, pulled back from AM highs | Roughly flat AH ($31.89→$32.06) | Stale/running catalyst (last Wed's earnings), losing momentum. Demoting further. |
| **PD** (PagerDuty) | +4.9% | AH print shows +8.6% ($15.54→$16.88) but **no fresh news found** corroborating tonight's move — treat as thin/unconfirmed AH liquidity, not a real catalyst, until re-verified live. |
| **CHPT** | -18.4% | Continuing to crash, -20.7% AH ($9.40→$7.45) | No catalyst found at any point today. Not actionable (no catalyst, no short mechanism). |
| **RGTI, QBTS** (quantum, OpenAI-rumor-denial bounce) | Choppy/range-bound all day | Modest AH gains (+2-4%) | Thesis never cleanly confirmed structurally; demoted, not re-scoring. |
| **ARQQ** | -13.2% | -14.5% AH, thesis fully invalidated | Off the list. |
| **AAOI, COHR** (standing watch) | -9.6% / -2.2% | Still weak AH | AAOI excluded regardless; COHR preferred corridor but no bullish signal. |

## Today's scheduled earnings (2026-12-08) — now reporting

**AZO** (AutoZone) — beat: $37.51 actual vs. $35.45 est (+5.8%). Pre-market **+2.6%** ($3237.06→$3321.87). **Real/fresh catalyst, bullish**, modest magnitude. Options structurally disqualified regardless of thesis quality: the $3250C (12/18, 11 DTE) marks $94.25 (**$9,425/contract** — massively over the sizing cap) on thin liquidity (OI 37, vol 3). Stock-only if pursued at all; a 2.6% pop on a $3,200+ stock is a small dollar move for the position sizing this account uses.

**OLLI** (Ollie's Bargain Outlet) — beat: $0.80 actual vs. $0.77 est, but pre-market **-7.1%** ($92.53→$85.99). **Real/fresh catalyst, bearish despite the EPS beat** — likely guidance or comp-sales miss (not yet confirmed via news, but the reaction is unambiguous and matches yesterday's elevated options volume/IV in the Step 4g scan, which anticipated a big move). No long thesis; no short mechanism on this account.

**GME** (GameStop) — not yet reported (still "am" timing, pending). Flat pre-market ($25.70→$25.64). No thesis yet — re-check once results are out, likely right around or after the open.

Other AM reporters already out (DBI, KFY, GIII, SUNB, CNM, ANTA, UNFI, BRC — all beats; WLY, THO — misses; WLYB, AURE, DOYU, UROY — thin/unverified) — all sub-scale or not liquid enough to matter for a fresh-open gap play.

PM reporters tonight (not today's open): **LULU** (Lululemon, EPS est. $0.98), **SNPS** (Synopsys, EPS est. $3.92) — watch for tomorrow's after-hours build.

## Step 3 — Asian/European overnight session

No major US-listed-ADR or overseas-exchange catalyst found overnight on any watchlist name. Nothing flagged.

## Pre-market status of last night's candidates

Pre-market prices vs. Monday's (2026-12-07) official close, as of ~7:52am ET. Thin pre-market prints — re-verify live at the open.

| Ticker | Monday close | Pre-market now | Status |
|---|---|---|---|
| **SM** | $31.74 | $32.68 (**+3.0%**) | **STRENGTHENED (modest)** — still extending on the real asset-sale/buyback catalyst. Stays #1. |
| **MOD** | $189.06 | $197.75 (**+4.6%**) | **STRENGTHENED further** — Samsung rumor still running. Still capped merger-arb, not actionable regardless. |
| **AAOI, COHR** | $35.45 / $238.95 | $36.70 / $245.16 (**+3.5% / +2.6%**) | Both bouncing modestly pre-market, no confirmed bullish catalyst behind it — standing watch only. AAOI excluded regardless. |
| **TOL** | $144.64 | $135.74 (**-6.2%**) | **WEAKENED further** — confirms yesterday's bearish earnings-miss/guidance read. Not actionable long. |
| **RBLX, COIN, CHTR, MAT** | — | Roughly flat (-0.6% to +0.5%) | **UNCHANGED** — holding yesterday's AH levels, no new overnight development. |

## Ranking for today's open (post-true-up)

1. **SM** — cleanest real catalyst (asset sale + buyback, not a rumor), strengthened modestly pre-market. Top candidate pending live structure check.
2. **OLLI** — real/fresh catalyst (beat-but-guided-down), but bearish — not actionable long, note only.
3. **AZO** — real/fresh catalyst (clean beat), bullish but modest magnitude; options structurally disqualified (premium ~31x the sizing cap), stock-only if pursued.
4. **RBLX** — real analyst-upgrade catalyst, unchanged overnight; still worth a fresh (not carried-over) structure read at the open given yesterday's pop-and-fade.
5. **COIN** — real-ish catalyst, unchanged overnight, mixed quality — verify live.
6. **CHTR** — real but soft catalyst, unchanged overnight; weakest-quality of the real candidates.
7. **MOD, MAT** — capped merger-arb, strengthening further but still not scoreable; note only.
8. **GME** — reports today, no thesis yet; re-check once results are out.
9. **TOL** — bearish, confirmed weaker overnight, not actionable long.
10. **S, PD, RGTI, QBTS, ARQQ, CHPT, AAOI, COHR** — stale, unconfirmed, invalidated, or excluded; demoted/off the list.

## Options note (top candidate — SM; marks still last night's, re-price live once the market opens)

| Ticker | Contract (12/18 exp, 11 DTE) | Mark (stale) | OI / Vol | Structural read |
|---|---|---|---|---|
| **SM** | $32.50C | $0.25 mark ($25/contract) | 1,716 / 339 | **PASS structurally** — DTE in window, listed chain, OI solid, premium trivial vs. sizing cap. Needs full live re-pricing given the stock's own pre-market move. |
| **AZO** | $3250C | $94.25 mark (**$9,425/contract**) | 37 / 3 | **FAIL** — premium ~31x the sizing cap, thin OI/volume. Stock-only route if pursued at all. |

RBLX/COIN options reads from last night (both structural PASS, $103/contract and $363/contract respectively) carry forward unchanged — options don't trade pre-market, nothing new to add.

## STANDING OVERRIDE — sector focus + stock-only + approval-gated (2026-12-08 through 2026-12-31)

Per explicit user instruction (2026-12-08): for the rest of this week AND the rest of December, scoring/execution is limited to three buckets — **(1) Tech**: semis, optoelectronics/photonics, fusion, quantum computing, cybersecurity, space systems + tangential markets; **(2) Pharma/biopharm/health**; **(3) Energy + defense** (defense/aerospace names typically tag as Industrials under Morningstar — watch for them there). Full market sweep still runs for completeness; everything outside these buckets is noted but not scored. **Stock only — no options this period.** **No autonomous new-entry execution — every qualifying candidate is presented for approval and waits for explicit go-ahead.** Existing-position stop management (trailing stops, flat-top exits, time-stops, after-hours breach defense) remains autonomous. User also flagged they may want to hold some positions longer (days/weeks) this month, situationally — leaning on the existing LONG-HORIZON track case-by-case, not a blanket shift. Reverts automatically to full normal operation (all sectors, options, autonomous execution) the first trading day of January 2027 (Mon 1/4) unless extended. Full detail in the main "Robinhood market scan (market hours)" trigger's stored prompt.

## Status

**Flat, 100% cash (~$2,972) as of 10:08am.** SM entered then exited the same cycle on a sizing error (see above) — net -$43.14 (-2.0%). **STANDING SIZING RULE (user-confirmed): single-position cap is 10-15% of total account equity** (currently ~$297-$446), not up to 70%. A specific re-entry into SM, if conditions warrant it, is sized at $300-400 total (falls within that same 10-15% band given current account size, not a separate exception). Remaining candidates for later cycles: **OLLI** (bearish beat-and-guide-down, not actionable), **AZO** (bullish beat, modest magnitude, options disqualified on price/premium), **RBLX/COIN/CHTR** (re-verify structure live), **MOD/MAT** (capped merger-arb, not actionable), **TOL** (bearish, not actionable), **GME** (reports today, no thesis yet). Nothing is pre-approved — re-verify live at each subsequent cycle (11am/1pm/3pm).
