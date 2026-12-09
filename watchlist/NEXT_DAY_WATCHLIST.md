# Next-Day Watchlist — After-hours build 2026-12-08, trued up 8am 2026-12-09 (for today, Wednesday 2026-12-09)

> **PROVISIONAL — RESEARCH ONLY. NOT A TRADE LIST.** Nothing below is pre-approved. Every entry must be re-verified against live price action before being treated as an actionable candidate.

## Step 0 — held position defense check (8am true-up)

**Zero equity and option positions open on the account.** Confirmed fresh this morning via `get_equity_positions`. Nothing to defend pre-market.

## Mid-morning update — funds transfer, reduced account size (2026-12-09)

Per explicit user instruction: a transfer out of the account landed, bringing total value from ~$2,972 to **$2,000.72**. Confirmed via `get_portfolio`. User's words: "we'll keep adapting and improving thru Dec with a reduced total... so deals will be limited to 10-15% of the reduced total. and need approval." No rule change needed — the existing STOCK TRADES sizing formula (10% normal / 15% exceptional of current balance) already recalculates dynamically, now yielding **~$200 normal / ~$300 exceptional** per position. Approval-gated execution (standing override) continues unchanged. Also per explicit user instruction this session: before 2pm ET today's FOMC decision, stay cautious but not closed to a genuinely clean entry — size and stop a bit more conservatively than usual if one goes through pre-decision, given the added event risk. Watching with particular interest today: **SNPS, AVAV, PLAB, COHR, MPLX, RGEN, IONQ.**

## 9:49am — five-name entry, explicit user instruction

Per explicit user instruction ("lets take $100-$150 position in SNPS, AVAV, IONQ, MU and COHR... stops should be -5% for today"), entered all five at ~9:49am ET:

| Ticker | Qty | Fill | Cost | Stop | Note |
|---|---|---|---|---|---|
| SNPS | 0.284236 | $439.775 | $125.00 | **None possible** (fractional — Robinhood requires whole shares for stop orders) | Manual monitoring every 30 min |
| MU | 0.176740 | $707.250 | $125.00 | **None possible** (fractional) | Manual monitoring every 30 min |
| AVAV | 1 | $131.380 | $131.38 | $124.81 (-5%), resting GTC | — |
| IONQ | 4 | $31.6981 | $126.79 | $30.11 (-5%), resting GTC | — |
| COHR | 1 | $234.330 | $234.33 | $222.61 (-5%), resting GTC | User overrode $100-150 cap to get a whole share + real stop |

**Total deployed: $742.50** of ~$2,000.72. SNPS/MU have NO automatic stop (fractional-share constraint) — protected only by the 30-minute manual check cadence below, not a resting order. Monitoring schedule set via `send_later`: 10:00am, 10:30am, 11:30am, 12:00pm, 12:30pm, 1:30pm, then a dedicated **1:45pm pre-FOMC stop-tightening check** (tighten AVAV/IONQ/COHR stops, decide whether to trim/close SNPS/MU given they carry zero protection into the 2pm decision). The 11am/1pm main cycles also cover position management in their normal flow. Plan per user: "we will see how market trends at 11 and 1. then tighten up before fed announcement since expecting reaction up or down at 2."

## 8am true-up — market tone

VIX 22.26 (from 21.68 at yesterday's 3pm close) — modestly elevated, consistent with pre-FOMC caution. **Today is the Fed's rate decision — 2:00pm ET, press conference 2:30pm ET.** Expect elevated volatility across the board from midday on, independent of any individual candidate's own catalyst.

## Standing watch — optoelectronic sector (AAOI/COHR)

**AAOI**: $34.92 pre-market vs. $35.225 close (-0.9%) — holding its recent range, no notable move. Excluded from new-entry scoring regardless (standing user preference, dilution/contrarian history).
**COHR**: $224.98 pre-market vs. $230.50 close (-2.4%) — continuing to fade, same weak pattern as the last several days. No fresh catalyst found. Not actionable.

## STANDING OVERRIDE — sector focus + stock-only + approval-gated (2026-12-08 through 2026-12-31)

Still in effect. Scoring/execution limited to three buckets this month: **(1) Tech** — semis, optoelectronics/photonics, fusion, quantum computing, cybersecurity, space systems + tangential markets; **(2) Pharma/biopharm/health**; **(3) Energy + defense** (defense/aerospace names typically tag as Industrials under Morningstar). Full sweep still runs for completeness; out-of-bucket names are noted but not scored. **Stock only — no options.** **No autonomous new-entry execution — every qualifying candidate is presented for approval.** A clean, steady structural climb with NO confirmed catalyst (the RGEN case, 2026-12-08) is now actively surfaced too, not just tolerated — labeled "STRUCTURAL MOMENTUM, NO CONFIRMED CATALYST" with a tighter-than-normal suggested stop. Existing-position stop management remains autonomous. Reverts automatically the first trading day of January 2027 (Mon 1/4) unless extended. Full detail in the main "Robinhood market scan (market hours)" trigger's stored prompt.

## Step 0 — held position defense check

**Zero equity and option positions open on the account.** Confirmed via `get_equity_positions`/`get_equity_orders`. SM (today's trade) was entered and exited same-cycle this morning (sizing error, corrected). Nothing to defend after-hours.

## Overnight macro — tomorrow is the big one

**Wednesday 12/9 is the main event this week: the Fed's rate decision at 2:00pm ET, press conference 2:30pm.** Thursday 12/10 brings November CPI at 8:30am ET. Both carry real move-the-tape risk — size and stop discipline should account for added volatility around 2pm ET tomorrow regardless of any individual candidate's own catalyst.

## Yesterday's after-close earnings reactions — true-up

| Ticker | EPS actual vs. est | Last night's AH | Pre-market now (~7:52am ET) | Status / Read |
|---|---|---|---|---|
| **SNPS** (Synopsys — Tech/semis: EDA chip-design software) | $4.42 vs. $3.92 est (beat) | +11.1% AH ($444.35) | **$437.10, +4.1% vs. yesterday's $419.81 close** | **STRENGTHENED/HOLDING.** Pulled back modestly from the initial AH spike but stabilizing and still well bid pre-market (bid/ask $438.00/$439.90, tight and consistent). Real/fresh catalyst, confirmed via earnings calendar (report.verified=true, eps.actual populated). Still no independent news article found with the specific numbers — re-check once the market's been open a bit. **Top candidate for today.** |
| **AVAV** (AeroVironment — Energy+Defense: UAS/drone systems) | $0.89 vs. $0.43 est (beat, >2x) | +21.2% AH ($120.70) | **$118.91, +13.6% vs. yesterday's $104.64 close** | **STRENGTHENED/HOLDING.** Same pattern as SNPS — pulled back slightly from the AH peak but still holding most of the gain, bid/ask $118.79/$119.80 tight and consistent. Real/fresh catalyst, earnings-calendar confirmed. **Second candidate for today.** |
| **LULU** (outside sector focus) | Beat | -7.7% AH | Not re-checked | Outside this month's focus — not scored regardless. |

## Today's scheduled earnings (2026-12-09) — now reporting / pending

**PLAB** (Photon Dynamics — Tech/semis test equipment) — beat: $0.55 actual vs. $0.48 est, but pre-market **-15.4%** ($25.30 close → $21.40-21.59). **Real/fresh catalyst, bearish despite the beat** — likely guidance/outlook concern (not yet confirmed via independent news, but the reaction is large and unambiguous). In this month's Tech/semis bucket by sector, but no long thesis and no short mechanism on this account. Not actionable.

**JILL, CPB, CHWY, CGNT** — all beat, all outside this month's three focus buckets (apparel, consumer staples, pet retail, misc small-cap). Not scored regardless.

**AVGO** (Broadcom — Tech/semis, mega-cap) — reports **after today's close** (pm timing), estimate $3.75. Not yet reported — the single biggest in-bucket catalyst risk/opportunity this week. Will cover in tonight's 6pm build.

**ADBE** also reports pm today — outside sector focus, not scored regardless.

Everything else on today's calendar (CULP, MEI, SPWH, PPIH, SKIL, ASYS, DLHC, DAKT, DVLT, FEIM, MTN, OXM, JACK, KEQU, ALOT, REVG, and unverified/thin names) — sub-scale or outside this period's three buckets.

## Step 3 — Asian/European overnight session

No major US-listed-ADR or overseas-exchange catalyst found overnight on SNPS, AVAV, AAOI, or COHR specifically, or on any other watchlist name. Nothing flagged.

## Step 3b — pre-market small-cap-tech shortlist

Technology sector scan (scan_id `4ab9bad9...`) returned **zero matches** this morning. Nothing to add.

## Ranking for today's open (post-true-up)

1. **SNPS** — real/fresh confirmed earnings beat, holding ~+4.1% pre-market after fading modestly off last night's AH spike. Squarely in this month's Tech/semis bucket. Needs live Step 6 structure check at the open (where it sits vs. 90-day/1-year high — an already-large AH pop plus further gains raises re-chase risk) before being treated as a fresh entry.
2. **AVAV** — real/fresh confirmed earnings beat (>2x), holding ~+13.6% pre-market. Squarely in this month's Energy+defense bucket. Same caveats as SNPS — verify structure and 90-day/1-year high context live; a move this size needs a genuinely clean entry, not a cold chase.
3. **PLAB** — real/fresh catalyst but bearish (beat-but-sold-off, -15.4% pre-market); in-bucket by sector but no actionable long or short thesis. Note only.
4. **AAOI, COHR** — standing watch, no bullish signal (AAOI flat, COHR continuing to fade). AAOI excluded regardless.
5. Everything else (LULU, JILL, CPB, CHWY, CGNT, ADBE, AVGO-pending) — outside this period's focus or not yet reported.

## Options note

**N/A — options suspended under the standing override below.** Will resume automatically once the override lifts (2027-01-04).

## Status

Flat, 100% cash (~$2,972) heading into today. SNPS and AVAV remain the two standout in-bucket candidates, both holding most of their after-hours gains into the pre-market. **Today is the FOMC rate decision (2:00pm ET, press conference 2:30pm)** — expect elevated volatility from midday on, independent of any individual name's catalyst; size and stop discipline should account for that. Nothing here is pre-approved — all re-verified live at the 9:40am opening-bell cycle.
