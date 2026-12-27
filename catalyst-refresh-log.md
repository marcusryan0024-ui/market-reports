# Catalyst Calendar Refresh — 2026-12-27

Sunday Catalyst Calendar Refresh scheduled run. Searched the full universe: 42 tickers in `universe.user_list` + 11 in `universe.mag11_baseline` (TSLA and MU overlap both lists), 51 unique tickers in total. Research window: **2026-12-27 through 2027-03-27** (next 90 days from today).

**Important gap found first:** `coverage.checked_through` was `2026-10-13` and the newest dated event already on file was CSCO's 2026-11-12 earnings. That means there was roughly a 2.5-month sweep gap (mid-Oct to Dec 27) that this run did not attempt to backfill — it only covers forward from today. Flagging this so it isn't mistaken for continuous coverage.

## New entries added (15)

1. **NVDA** — GTC 2027, San Jose, ~March 15, 2027 (NVIDIA's own pages disagree by a day — home page says 3/15-18, FAQ says 3/14-18). Verified via nvidia.com. Flagship AI/GPU roadmap event; cleared the bar on event-type signal alone.
2. **INTC** — CES 2027 Global Flagship Event, Jan 5, 2027, 5:00-7:30pm CT. Verified via Intel's own newsroom media alert. Intel has used this exact slot for major architecture reveals (e.g. Panther Lake/18A at CES 2026).
3. **JPM** — 2027 Investor Day, Feb 22, 2027, NYC. Verified via JPM's own press release. Investor day = highest-signal event type for a bank.
4. **HOOD** — Weekend/24-hour trading launch, undated (targeted January 2027, pending regulatory approval). A real new revenue line for a brokerage; added undated per house rule rather than guessing a date.
5. **HOOD** — December 2026 monthly operating data, undated window ~Jan 8-15, 2027. Pattern-based (Nov 2026 data was released Dec 10, 2026); these releases have moved HOOD on volume/crypto metrics before.
6. **C** — Banamex deconsolidation, undated (Q1 2027 per CEO guidance). ~$9B accounting loss expected, ahead of a planned Banamex IPO. Balance-sheet event of real size on a major bank — cleared the bar despite no firm date.
7. **WULF** — CB-5 168MW capacity delivery at Lake Mariner, undated (by end of Q1 2027, company-guided). Lifts contracted annualized lease revenue toward ~$700M — a real catalyst for a small-cap, high-beta name.
8. **TSLA** — Q4 2026 deliveries, undated window Jan 2-6, 2027. Recurring flagged_huge item; no 2027-specific date confirmed by Tesla yet.
9. **RIVN** — Q4 2026 deliveries, undated window Jan 2-8, 2027. Same treatment, flagged_huge.
10. **GM** — Q4/FY2026 US sales, undated window Jan 4-6, 2027. flagged_huge.
11. **F** — December/Q4 2026 US sales, undated window Jan 4-7, 2027. flagged_huge.
12. **COST** — December 2026 sales results, tentatively Jan 6, 2027. Weakly sourced (a Kalshi prediction-market contract + a paywalled article, not Costco IR) — flagged verified:false with an explicit instruction to confirm at investor.costco.com before relying on it.
13. **LCID** — Q4/full-year 2026 deliveries, undated window Jan 4-7, 2027. Lucid's delivery cadence has been consistent and delivery surprises have moved the stock meaningfully before.
14. **HL** — 2027 Investor Day + full-year guidance, undated (late January 2027, pattern-based — 2026's was Jan 26). Hecla pairs guidance resets with its investor day every year; none announced yet for 2027.
15. **TSM** — December 2026 monthly revenue, undated window Jan 8-12, 2027. TSMC's monthly revenue is the market's closest real-time AI/semiconductor demand read; cadence repeats through the window (~Feb 10, ~Mar 10) but I only added the nearest instance to avoid padding.

## Tickers where I found NOTHING in the window

SNDK, AVAV, CAVA, SLB, SPOT, MU, VRT, GLW, HSY, ARM, GNRC, DKNG, BAC, LUMN, FDX, DDOG, SBUX, ONDS, HD, GEV, CVS, MRNA, XYZ, CAT, AA, HPE, AFRM, AAPL, MSFT, GOOGL, AMZN, META, AVGO

That's 33 of 51 tickers with no qualifying catalyst found in the next 90 days. Several of these (CVS, CAT, XYZ, HPE, AFRM, VRT, BAC, GLW, HSY, HD, GEV) typically announce investor/analyst days only a few months ahead, so a 2027 event may simply not be public yet — that's a coverage gap, not proof nothing will happen. Worth a re-check closer to each company's usual announcement window.

## Found, but deliberately rejected as below the bar

- **QCOM** — CES 2027 "Foundry" keynote (Amon fireside chat with Bloomberg, Jan 6, 2027). Confirmed as a general AI/tech panel discussion on CTA's cross-industry track, not Qualcomm's own product/financial event. No guidance, no product launch → rejected as a conference appearance.
- **SLB** — CERAWeek 2027 (~March 8-12, Houston). SLB's CEO has historically keynoted but no 2027 speaking slot or content confirmed; even if confirmed, this is a sector conference, not an SLB-specific catalyst → rejected.
- **MU** — CES 2027 presence. No specific confirmed product/roadmap content found → rejected (undated speculation only).
- **AMD** — A CES 2027 "launch event" (Jan 5, 10am PT) appeared only in secondary tech press (Guru3D, tbreak), not on AMD's own newsroom/IR site, and that same coverage explicitly notes it "makes no mention of graphics cards or GPU launch." Unverified source + weak content signal → rejected rather than added as tentative.
- **CRM** — TrailblazerDX 2027 (March 10-11, San Francisco). A developer conference, smaller and less market-moving than Dreamforce, no bundled investor session found → rejected.
- **ADBE** — Adobe Summit 2027 (~March 22-25, Las Vegas). Dates came only from search snippets of regional event pages — direct fetch of adobe.com/businesswire.com was blocked in the research sandbox, so sourcing wasn't solid enough to trust. No 2027 investor session (the piece that actually carries guidance) has been announced. Rejected on both weak sourcing and event type.
- **GNRC** — Belvidere, IL facility ("begin operations in Q1 2027," part of a $4B data-center capacity plan). Real signal but no specific date beyond "Q1," and an operational ramp-up isn't a single-day catalyst the way a delivery report or investor day is. Rejected as too imprecise to add cleanly.
- **VRT** — Ironton, OH manufacturing expansion. Confirmed and real, but the operational date is "Q2 2027," which falls after this window's March 27 cutoff. Rejected for being out of window, not for quality.
- **AA** — Alcoa/South32 bauxite-alumina-aluminum deal close, guided "H1 2027." Too coarse a window (could land either side of March 27) to place with any confidence — rejected rather than guessed.
- **ONDS** — Two sizable defense contract wins (BIRD Aerosystems ~$60M, DZYNE/Army counter-UAS IDIQ up to $500M) were both announced Dec 23-24, 2026, i.e. just before this window opened — not forward catalysts, excluded.

## Honesty note on gaps

This was a 90-day forward sweep done in one pass via parallel web research, not 51 individually verified IR pages re-checked line by line. Several "undated" entries above rest on historical cadence rather than a confirmed 2027 announcement (TSLA/RIVN/GM/F/COST/LCID/HL/TSM/HOOD monthly data) — all are marked `verified:false` for exactly that reason and should be upgraded with real dates as each company actually announces them, typically just days ahead. The Oct 13 - Dec 27, 2026 sweep gap mentioned above was not addressed in this run.
