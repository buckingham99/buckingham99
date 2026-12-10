# Tripwire Fire Log — Signal Scoring Ledger (v1.6.6)

**Status:** **v1.6.6 — IN FORCE 2026-12-07.** This is the full version that absorbs and closes patches FL-P4 (2026-10-26), FL-P5 (2026-11-18) and FL-P6 (2026-12-06, as updated 2026-12-07). It also adopts F.1.12-A1.

Absorbed at author instruction 2026-12-07: "fold into" (DR-2026-12-07-REC D3). Applies:
- DR-2026-10-26-RISK-D / -E (FL-P4);
- DR-2026-11-18-G2 D3 (FL-P5);
- DR-2026-12-06-TRIGA, -AUTH, -CAUSE, -CF, -CF-B, -HYG (FL-P6);
- DR-2026-12-07-FL;
- DR-2026-12-07-REC D2.

No threshold changed. F.1.7 not triggered. No sizing (F.1.3). **NO TRADE.**

**v1.6.6 changes vs v1.6.3 (patch form v1.6.4 → v1.6.6):**
1. **FL-P4:** F.8 PF-2026-10-26-01 tallied (9 → 10). F.4 PROPOSED list gains CONCURRENT-FIRE-01, CAPEX-DEBT-01, AI-PAUSE-01 and PS1-A2, with their status as of 12-07 in brackets. F.6 lines for 2026-10-26.
2. **FL-P5:** near-miss NM-2026-11-18-01 (TW-VF-GUARANTEE-01 B1 at 95% of the $10B line) added to F.4.1.
3. **FL-P6 §P6.1:** FIRE-2026-09-04-01 T0+60 **FINAL LEAD °** (DR-2026-12-06-TRIGA). R6 is not operating as stated and counts as evidence against H5. The falsifier was not triggered.
4. **FL-P6 §P6.2:** FIRE-2026-11-12-01 (TW-CRACK-COMPRESSION L2, spot) entered.
   - **T0 of record 2026-11-13; the ID keeps its minted date** (DR-2026-12-07-FL D1).
   - Horizons 12-14 / 2027-02-11.
   - Cause of record (2), supply restoration.
   - H-block VOID; PF-2026-11-20-01 tallied.
   - The F-Q1 wording was corrected (LE-2026-12-07-02 W-1).
5. **FL-P6 §P6.2:** FIRE-2026-11-20-02 (HY-CREDIT-01 FIRE, BROAD) entered. H-block VOID, no fault (DR-2026-12-07-FL D5). Horizons 12-21 / 2027-02-19.
6. **FL-P6 §P6.5:** FIRE-2026-11-20-01 (CONCURRENT-FIRE-01) entered. No common cause; review closed.
7. **FL-P6 §P6.8:** F.1.10 overlay list gains HY-CREDIT-01. F.7 gains the HYG row (DR-2026-12-06-HYG).
8. **Exhibit F-1:** crack row and new HY-CREDIT-01 ° row; RATE-REGIME notes (FL-P6 §P6.3). NM-2026-10-20-01 shown CLOSED on its own futures series (FL-P6 §P6.4; DR-2026-10-29-SPOT).
9. **F.8:** PF-2026-10-26-01 and PF-2026-11-20-01 added. **Tally 11.**
10. **F.1.12-A1 ADOPTED** (DR-2026-12-07-REC D2; drafted in LE-2026-12-07-02 §4). Intake provisional-fire line. Executor: INTAKE-RULE C36w.
11. Fire B T0+60 (12-08) executor named: the horizon sweep (DR-2026-12-01-GAPS D1).
12. F.6 lines from FL-P4, FL-P5 and FL-P6, plus 2026-12-07.

**Patches absorbed and closed:** FL-P4 (1Tw1A1DXoQvOay61Zlo9AqljugHPzJsLk), FL-P5 (1wN7G8kJzSnTmDF93kxTd6PDcxWXB5jWZ), FL-P6 (1UCqmhh39JAfOgpsAKKUgNJc8ycuvAssr). They are kept unchanged as provenance and **do not govern** after this version. Readers, including the horizon sweep, use this file.

**v1.6.3 status:** IN FORCE 2026-10-25, superseded 2026-12-07 by v1.6.6 (it had run in patch form as v1.6.4 → v1.6.5 → v1.6.6 via FL-P4 → FL-P6). Applies author decisions DR-2026-10-25-DIAG-C (D3, D4). No threshold changed; no fire, grade or state changed; F.1.7 not implicated.

**v1.6.3 changes vs v1.6.2:**
1. **DIAG-C D4:** PF-2026-10-25-01 and PF-2026-10-25-02 tallied. F.8 tally 7 → **9**.
2. **DIAG-C D3:** `PROPOSAL — FRED log updates 2026-10-24` ACCEPTED in full. P-1 was already absorbed by v1.6 (FIRE-2026-09-14-01 ratified under B-18; H-block valid under F.1.2, so the proposal's suggested PF-2026-09-16-01 does not arise). P-2 to P-7 are annotations filed in LE-2026-10-25-09; nothing in this ledger changes for them.

**v1.6.2 status:** IN FORCE 2026-10-25, superseded 2026-10-25 by v1.6.3. Applies author decisions DR-2026-10-25 (PL1-O1-D1, PL1-O1-D2; STIR-REFORM-01 D6 and D7). No threshold changed; F.1.7 not implicated.

**v1.6.2 changes vs v1.6.1:**
1. **PL1-O1-D1:** State B entry restated **2026-02-04 → 2026-02-18** (correction of a ratified date, not a retune). Written convention: a state entry is dated **the session after the 10-session gate is met**. Both A dates already comply.
2. **PL1-O1-D2:** H4 uses three labels — **ARMED** (dd_YTD above −20% since the last fire, or no fire this year; a fall to −30% fires), **FIRED / RE-ARMING** (fired, not yet back above −20%), **NEAR** (armed and dd_YTD at −24% or deeper). The 09-04 "disarmed" reading is relabelled ARMED; 10-23 reads ARMED.
3. **STIR-REFORM-01 D6:** PF-2026-10-23-01 and PF-2026-10-23-02 tallied. F.8 tally 5 → **7**.
4. **STIR-REFORM-01 D7:** close-capture rule adopted as a TW-CRACK-COMPRESSION D2 amendment (Yahoo D1 closes count only when pulled after 18:00 ET on the trade date; earlier pulls are INTRADAY and not scored).

**v1.6.1 status:** IN FORCE 2026-10-24, superseded 2026-10-25 by v1.6.2. Applies author decisions DR-2026-10-24-FL (D1–D3) to v1.6 (ratified the same day). No threshold changed; F.1.7 not implicated.

**v1.6.1 changes vs v1.6:**
1. **D1 — FL-B-PF: no fault.** The late FIRE-2026-09-14-01 T0+20 grade is not tallied (the fire was provisional, not Tier-1 confirmed, at its horizon). F.8 tally stays 5.
2. **D2 — NM-2026-10-20-01 logged** (TW-CRACK-COMPRESSION, L2 limb, ≥80% of threshold under F.1.4). Exhibit F-1 near-misses 0 → 1.
3. **D3 — F.1.12 ADOPTED as written**, effective 2026-10-24, prospective only.
4. Data-gate notes: FL-B-Q1 (Fire B mechanism differential) and the STIR-03 buyback pull both BLOCKED in this session (sources unreachable); see the fire record and the RF1.2 candidate line.

**v1.6 status (as ratified):** **RATIFIED 2026-10-24 by the author.** Supersedes v1.5.
- **Author decision 2026-10-24 (in session):** accept the Tier-2 TLT/SPY closes, corroborated to the cent across four independent vendors (Tiingo, FMP, Twelve Data, Alpha Vantage), as the price record; ratify v1.6. This discharges the 2026-10-24 condition "ratify after Tier-1 prices". Exchange-official closes were not obtainable (exchange hosts blocked by the data environment's network policy).
- **B-18 discharged:** FIRE-2026-09-14-01 is ratified with this version (Tier-1 confirmation of the trigger series, FRED DGS30, 2026-10-24).
- **Dated patches absorbed and closed:** FL-P1 (2026-09-15), FL-P2 (SO-R1, 2026-10-02), FL-P3 (FG1, 2026-10-13). Also absorbed: DR-2026-10-13 FG1-D1 (overlay grading rule) and RF1.2-Q1, and the 2026-10-24 Tier-1 confirmation (`PROPOSAL — FRED log updates 2026-10-24`, P-1).
- Draft history: r1 and r2 (2026-10-24) are archived. r2 carried "suggested" grades and a horizon-recount flag that the record had already resolved (FL-P2 CAL1, FL-P3 FG1); this version replaces them with the record.
- Provenance files retained unchanged: F1-R1, C1, D1, B1, RF1/RF1.1-C/RF1-RAT v2, O1/O1-RAT, RS1, RS2, PG1, S1-DR, H1-RAT-HZ1-4, FL-P1, SO-R1, FG1, DR-2026-10-13, S2-G v2, PROPOSAL — FRED log updates 2026-10-24.
- **Still open:** FL-B-Q1 (blocked), and the "Not merged" list below. *(F.1.12, the CRACK F.1.4 question and FL-B-PF were decided in DR-2026-10-24-FL — v1.6.1; PL1-O1-Q1/Q2 in DR-2026-10-25 — v1.6.2.)*

**v1.6 changes vs v1.5:**
1. **Second FIRE entered.** FIRE-2026-09-14-01, TW-RATE-REGIME v2 Trigger B (FL-P1 P1.1).
   - Tier-1 confirmation via FRED DGS30, retrieved 2026-10-24: all five closes 09-08 → 09-14 confirmed and never revised.
   - T0 stays 2026-09-14. T1c = 2026-09-15.
   - Ratified 2026-10-24 under B-18 (pre-authorized on Tier-1 confirmation, S1-RAT-B), with this version.
   - H-block valid under F.1.2: pre-committed 2026-09-15 ~19:30 MST, inside 24h of T1c.
   - Horizons 2026-10-12 / 2026-12-08 (CAL1; FL-P1 text said 12-09).
2. **NM-2026-09-03-01 converted** to FIRE-2026-09-14-01 (FL-P1 P1.2). Near-miss row kept as denominator history.
3. **FIRE-2026-09-04-01 completed from the record:**
   - F8 gains the GT1-R1 global-common annotation (FL-P1 P1.3).
   - RS2-1 prices (T0, T1c, SPY) entered at Tier-2; **RS2-1 CLOSED** at T2, four-vendor corroborated (author, 2026-10-24).
   - Horizons CAL1-corrected to **10-05 / 12-01** (FL-P2, SO-R1 §5).
   - **T0+20 graded LEAD °** (grade of record FG1, 2026-10-13; FL-P3); interim mechanism NOT OPERATING AS STATED (belly-led); falsifier not triggered.
4. **RS2-5 closed (Tier-1):** DGS30 09-08 = 5.25 and 09-09 = 5.28, matching the Tier-2 values.
5. Exhibit F-1 TW-RATE-REGIME v2 row updated (FL-P1 P1.4 plus confirmation).
6. F.6 gains the FL-P1 lines and the 2026-10-24 confirmation line. F.8 gains a no-fault note and a wording correction to FL-P1 P1.6.
7. No thresholds changed; F.1.7 not implicated.
8. **F.1.10 gains the majority-after operational rule** (DR-2026-10-13 FG1-D1; a clarification, F.1.7 not triggered).
9. **Horizons on the NYSE calendar (CAL1).** Labor Day 09-07 and Thanksgiving 11-26 closed:

   | Fire | Horizon | Prior text | Governing date | Authority |
   |---|---|---|---|---|
   | A | T0+20 | 10-02 | **10-05** | FL-P2 (SO-R1 CAL1) |
   | A | T0+60 | 11-30 | **12-01** | FL-P2 (SO-R1 CAL1) |
   | B | T0+20 | 10-12 | 10-12 (agrees) | — |
   | B | T0+60 | 12-09 | **12-08** | CAL1 applied at ratification, same method as FL-P2 |

   **FIRE-2026-09-14-01 T0+20 graded LEAD °** under the FG1-D1 rule (filed 2026-10-24, after the 10-12 horizon; see F.8).
   **TW-HORMUZ-THROUGHPUT STATE-2026-Q3 = STATE-CONFIRMED** entered (FL-P2; late, PF-2026-10-02-01). Exhibit F-1 Hormuz row updated for H1-RAT-HZ1-4.
   **F.8 tally 2 → 5:** PF-2026-10-02-01 (FL-P2), PF-2026-10-13-01 (FL-P3), PF-2026-10-13-02 (S2-G v2).
   **RF1.2** scored 2026-10-02, a/b/c NOT MET; RF1.2-Q1 closed (long-end program only).
10. **PL1-O1 merged** (S1-RAT-B B-7 / §3):
    - exposure-state entries A 2025-11-18, B 2026-02-04 (restated to 02-18 in v1.6.2), A 2026-03-19 (F.3.2);
    - PL1-F1 (restated) and PL1-F3 into a new falsifier register (F.9);
    - standing log fields with a 2026-10-23 reading;
    - one QC flag on the state-date convention.
11. **TW-CRACK-COMPRESSION row updated** to the ratified v1 state (DR-2026-10-21-CRACK; latest grade LE-2026-10-23-08), with an F.1.4 near-miss question for the author.
12. **F.1.12 confirmation-pull rule** carried as PROPOSED at v1.6; **adopted in v1.6.1** (DR-2026-10-24-FL D3).

**v1.5 changes vs v1.4:**
1. **First FIRE entered** — FIRE-2026-09-04-01, TW-RATE-REGIME v2 Trigger A (RS2, ratified A-8). H-block VOID under F.1.2 (A-9). Horizons 2026-10-02 / 2026-11-30.
2. **F.1.2 clock fixed to T1c** (A-10 ii).
3. **Boundary wording resolved:** Triggers A/B read "at or above" per canonical §2 (A-10 i). NM-03 open question closed.
4. Near-miss register gains NM-2026-08-31-01 and NM-2026-09-03-01 (RS1, RS2 — Tier-1 finalized).
5. **F.8 Process-fault tally** opened (PG1-5, via A-11) — two entries.
6. F.6 gains the RS1-4 reconciliation line for 08-21.
7. Exhibit F-1 TW-RATE-REGIME v2 row updated.

No thresholds changed; F.1.7 not implicated.

**v1.4 changes vs v1.3.1:**
- Four O1 tripwires enter Exhibit F-1 (TW-OPT-COHR-BAND, TW-OPT-LITE-SCR, TW-OPT-AAOI-SCR, TW-OPT-VECO-SAMR — all v1, zero lines).
- F.7 gains four optical rows.
- Candidates list gains Buyback escalation watch (RF1.2).
- F.6 entries added.

**v1.3.1 changes vs v1.3:** NM-2026-08-19-03 finalized on official FRED DGS30/DGS10 prints; TW-RATE-REGIME v2 row updated; Trigger B boundary wording flagged (now resolved, v1.5).

**v1.3 changes vs v1.2:** TW-C1 v2 row opened (D1.2; v1 closed UNSPECIFIED); **TW-C2 RETIRED** (D1.1); F.7 gains TW-C1 → FXI (inverse).

**Stated function (per G1 discipline):** measure the realized hit rate of the tripwire layer against its narrative reputation. Direct response to the R5 audit finding that the tripwire layer has never caused a decision — this ledger determines whether it *should*. Every entry feeds exactly one output: Exhibit F-1.

**Relationship to canonical:** this file scores signals; it does not arm, amend, retire, or re-classify anything. Definitions, state changes, and diffs remain governed by canonical §8. Nothing here is a position record — §16 Books remain the sole ledger of actual holdings.

**Not a duplicate monitor (per §8):** canonical records *that* a tripwire fired and what the playbook says; this ledger records whether the fire was *correct* at fixed horizons against benchmarks.

**Pending canonical consolidation (batch per §8 tooling convention):** the next full canonical merge should absorb C1, D1, the §8 cross-reference to this ledger, the "at or above" resolution (v1.5), RF1.2/RF1.3/RF1.1-C (RF1-RAT v2), O1 (O1-RAT), the RS2 fire and its state change, the F.1.2 T1c clock, the F.8 tally, **and the Trigger B fire with its state change (v1.6)**. Until then the dated patch files and ratification records govern their subjects.

**Not merged in v1.6 (left for the author's next canonical touch; listed so nothing is silently dropped):**
- CD1-A1 reword and the B-17 counting rule as a §retire-guard note.
- The TW-C1 trigger-1 summit reading (S1-DR Part D gap).
- The three-fire escalation reading after the 09-16 FOMC hike (R3; TODO §3A).

These items live in their own dated records; this version neither confirms nor contradicts them.

---

## F.1 Binding rules of this ledger

**F.1.1 — Score the signal, not the trade.** Every fire logs two prices: T0 (fire time) and T1c (Tier-1 confirmation). The T0→T1c gap is the verification lag cost, tracked per tripwire. A tripwire can be epistemically correct and untradeable; this ledger must be able to say which.

**F.1.2 — Pre-commitment.** The Hypothetical Action block (F.3, H1–H5) MUST be completed within 24h of **T1c (Tier-1 confirmation, per F.1.1)**, before outcome is knowable.
- *(v1.5, A-10 ii: the clock runs from T1c, not T0. A window that opens before the fire is verifiable at Tier-1 is unmeetable by design. T0 remains the price/grading anchor.)*
- Backdated or absent H-block = VOID: a process failure, excluded from hit rate, tallied in F.8.

**F.1.3 — No sizing (§16.B carve-out).** Fixed normalized notional of 1.0 unit per fire. No dollars, no portfolio percentages, no linkage to Book 1/Book 2.

**F.1.4 — Near-misses are mandatory.** Any reading ≥80% of a trigger threshold without firing is logged NEAR-MISS (data-gate row, no H-block). Near-misses are the false-positive denominator.

**F.1.5 — Counterfactual benchmark.** Every scored fire is measured against 1.0 unit in SPY plus the F.7 sector benchmark over the same window. Beat zero but lost to benchmark = MISS-RELATIVE.

**F.1.6 — Fixed horizons.** T0+20 and T0+60 trading days. No early or extended grading. Playbook stops/rolls noted in Resolution but graded at horizon anyway.

**F.1.7 — Threshold changes reset the record.** Any retune closes the scorecard line (RETUNED, record preserved) and opens a new line at zero. No blending across definitions.
- *Applied:* TW-RATE-REGIME v1 and TW-FED-HIKE v1 closed per R3; TW-C1 v1 closed UNSPECIFIED per D1.
- *Not applied:* the v1.5 "at or above" resolution and T1c clock are clarifications of original intent, confirmed against canonical §2 — no line reset.

**F.1.8 — No retroactive entries.** Ledger opened 2026-08-19. Prior fires grandfathered UNSCORED.

**F.1.9 — Mechanism vs. luck.** Direction and mechanism graded separately. Money made while the stated transmission chain did not operate = LUCKY-HIT, evidence *against* the tripwire's model.

**F.1.10 — Overlay proxy rule.** TW-RATE-REGIME, TW-YEN-FUNDING and **HY-CREDIT-01** *(v1.6.6; DR-2026-12-06-HYG)* are canonical overlays that do not generate positions.
- Their fires are scored through pre-assigned proxies (TLT, FXY, **HYG** — inverse reads) strictly as signal-timeliness rulers.
- Overlay grades: LEAD / COINCIDENT / LAG, flagged °, never aggregated with position-relevant rows.
- **Operational rule (v1.6; DR-2026-10-13 FG1-D1, majority-after):** over the window T0−20 → T0+20, **LEAD** = most of the proxy's signal-direction move lands after T0; **LAG** = most lands before T0; **COINCIDENT** = roughly split. Applies to all overlays (TW-RATE-REGIME, TW-YEN-FUNDING, HY-CREDIT-01). Clarification of intent, not a retune (F.1.7 not triggered).

**F.1.11 — Boundary reading (v1.5).** Where canonical §2 states a close threshold, the reading is **at or above** (≥).
- Confirmed for TW-RATE-REGIME v2 Triggers A and B against canonical R3 text (RS2.1).
- Three exact-boundary prints (08-14, 08-31, 09-03) are counted under this rule.
- *(v1.6: a fourth, 09-08 DGS30 = 5.25, Tier-1 confirmed 2026-10-24, is the first close of the FIRE-2026-09-14-01 streak.)*

**F.1.12 — Confirmation pull (ADOPTED 2026-10-24, DR-2026-10-24-FL D3; in force from v1.6.1).**
- Once a fire is logged provisional, its Tier-1 series is checked at every session open until confirmed.
- T1c is recorded within 2 sessions of the Tier-1 vintage date.
- A miss is a process fault (F.8). It does not void the fire or a valid H-block.
- The pending pull carries a STIR row until T1c is recorded.
- *Motivation:* FIRE-2026-09-14-01's Tier-1 data was on FRED from 2026-09-15 but entered the record on 2026-10-24, after the T0+20 horizon (see F.8 observation).
- *Not retroactive:* applies to fires logged provisional on or after 2026-10-24 (F.1.8 logic). No provisional fire is pending as of adoption, so no STIR row is opened now.

**F.1.12-A1 — Intake provisional-fire line.** ADOPTED 2026-12-07 (DR-2026-12-07-REC D2, on DR-2026-12-07-FL D4). In force from Daily Intake Run 1, 2026-12-08. Executor: INTAKE-RULE C36w.
- When a Daily Intake run's TRIPWIRE-CHECK records the fire condition of a **RATIFIED** tripwire or overlay as **MET** on Tier-1 data, the same run does three things:
  1. It writes one line in its Priority section: "PROVISIONAL FIRE — <tripwire> <limb> — condition met on <date of the completing print> — T1c <run date>".
  2. That line is the provisional fire-log entry for F.1.12. The confirmation-pull row (STIR rule (g)) opens that day, and the F.1.2 24-hour H-block clock is visible from T1c.
  3. It does **not** assign a FIRE ID, write this ledger or decide state. The ID, the entry and the state are the author's.
- An author hold (e.g. a source-outage hold) is recorded against the provisional line. It stops the F.1.2 clock only from the hold's date.
- A PROPOSED or ADOPTED (not ratified) construct does not trigger this rule (DR-2026-12-07-FL D5).
- *Motivation:* PF-2026-11-20-01. The crack 5-of-5 count sat as "AUTHOR CHECK REQUIRED" from Intake 11-19 with no provisional line, so F.1.12 never engaged.
- Clarification of process, not a retune (F.1.7 not triggered). Prospective only.

---

## F.2 Grade vocabulary

| Grade | Meaning |
|---|---|
| HIT | Direction correct at horizon AND beat both benchmarks AND mechanism operated |
| LUCKY-HIT | Direction/benchmarks won, mechanism did not operate |
| MISS-RELATIVE | Direction correct, underperformed SPY or sector |
| MISS | Direction wrong at horizon |
| VOID | H-block absent/late (F.1.2) — process failure, tallied in F.8 |
| NEAR-MISS | ≥80% of threshold, no fire — denominator only |
| FIRED-SEASONAL | Fire fully explained by seasonal pattern per the tripwire's red-team rule — zero thesis weight |
| LEAD / COINCIDENT / LAG ° | Overlay timeliness grades per F.1.10 |
| STATE-CONFIRMED / STATE-BROKEN | Quarterly STATE-CHECK grades per F.3-S |
| UNSCORED / UNSPECIFIED | Pre-ledger events / pre-spec eras — permanently ungradeable |

---

## F.3 Fire entry template (event tripwires)

```
### FIRE-YYYY-MM-DD-NN — [TRIPWIRE-ID]

FIRE RECORD
 F1. Tripwire / trigger clause fired:
 F2. Fire timestamp (MST):
 F3. Trigger datapoint + value:
 F4. Provenance tier of trigger datapoint:
 F5. Full fire or near-miss (% of threshold):
 F6. T1c — date/time Tier-1 confirmation achieved:
 F7. Playbook action per canonical (verbatim):
 F8. Cause decomposition (where the spec requires it, e.g. C1.3):

HYPOTHETICAL ACTION — complete within 24h of F6 (F.1.2)
 H1. Instrument (default per F.7; override requires stated reason):
 H2. Direction:
 H3. Price at T0 (timestamp):
 H4. Price at T1c:
 H5. Predicted mechanism (one sentence):

BENCHMARK SNAPSHOT AT T0
 B1. SPY:
 B2. Sector ETF (name + price):

RESOLUTION — T0+20 (date: ___)
 R1. Instrument price / % move:
 R2. SPY % / sector % over window:
 R3. Interim grade:

RESOLUTION — T0+60 (date: ___)
 R4. Instrument price / % move:
 R5. SPY % / sector % over window:
 R6. Mechanism check — did H5 operate? (2 lines max):
 R7. FINAL GRADE:
 R8. Lag cost — % move forfeited T0→T1c:
 R9. Lesson (one line):
```

## F.3-S STATE-CHECK template (state/regime tripwires)

Currently applies to TW-HORMUZ-THROUGHPUT. Graded quarterly and once at retirement.

```
### STATE-YYYY-QN — [TRIPWIRE-ID]

 S1. State as classified at quarter start (verbatim from canonical):
 S2. Did the regime persist as classified? (evidence):
 S3. Mapped exposure (F.7) total return vs sector benchmark over quarter:
 S4. Any canonical state change this quarter (date):
 S5. Quarter grade: STATE-CONFIRMED / STATE-BROKEN
 S6. Lesson (one line):

At retirement, additionally:
 S7. Was the retire condition's thesis judgment correct in hindsight? (HIT/MISS on the exit call only)
```

First STATE-CHECK: **STATE-2026-Q3 — STATE-CONFIRMED** (due 09-30, filed 10-02 late; F.3.1). Next: **2026-12-31** (Q4; STIR-05).

---

## F.3.1 Fire records

**Price source note (v1.6):**
- TLT and SPY closes below are **Tier-2**, given as unadjusted close / dividend-adjusted close.
- On 2026-10-24 they were checked against four independent vendors: Tiingo EOD, FMP EOD, Twelve Data and Alpha Vantage TIME_SERIES_DAILY.
- **All four agree to the cent on every date used here:** TLT and SPY on 09-04, 09-08, 09-14, 09-15, 10-02, 10-05 and 10-12. Twelve Data and Alpha Vantage volumes also match each other (consolidated tape).
- **Exchange-official (Tier-1) closes were NOT obtained.** api.nasdaq.com, nyse.com and cboe.com are blocked by the session's network policy (proxy CONNECT 403).
- **Author decision 2026-10-24: Tier-2, four-vendor corroborated, ACCEPTED as the price record. RS2-1 and RS2-1b CLOSED at T2.** If exchange-official closes are later obtained and differ on any date used here, re-check the affected R-lines (no re-grade unless a grade boundary moves).
- TLT pays monthly distributions. Use the adjusted series for total-return grading.

### FIRE-2026-09-04-01 — TW-RATE-REGIME v2 ° (Trigger A) — **RATIFIED 2026-09-15 (S1-DR A-8)**

FIRE RECORD
- **F1.** TW-RATE-REGIME v2, **Trigger A — front/belly:** 10Y UST closes at or above 4.75% for five consecutive sessions. (Intraday ≥5.00% limb not met; peak ~4.83 by 09-09.)
- **F2.** Fire timestamp: **T0 = 2026-09-04 close (~14:00 MST)** — fifth qualifying close.
- **F3.** Official FRED DGS10 closes: 08-31 **4.75** · 09-01 4.79 · 09-02 4.79 · 09-03 4.77 · 09-04 **4.78** → 5 consecutive at/above 4.75 (F.1.11).
  - Continuation: 09-08 4.80 · 09-09 4.83 · 09-10 4.95.
  - *(v1.6: 09-08 and 09-09 now Tier-1, FRED DGS10, retrieved 2026-10-24.)*
- **F4.** Tier-1 (FRED H.15) for 08-31→09-10. *(v1.6: the 09-08/09-09 Tier-2 provisional marks are lifted; RS2-5 closed.)*
- **F5.** **FULL FIRE.** Triggers B and C NOT fired at T0 (see NM-2026-09-03-01; Trigger B fired separately on 09-14, FIRE-2026-09-14-01).
- **F6.** **T1c = 2026-09-08 15:16 CDT (14:16 MST)** — FRED DGS10 09-04 print posted. Verification lag T0→T1c: 2 sessions.
- **F7.** Canonical action if fired: *"re-run financing-cost stress on capex-heavy holdings and graduation candidates, discounting long-lived assets off the 30Y."*
  - **Discharged by ST1** (2026-08-21; scenario band 10Y 4.75–5.25 / 30Y 5.25–5.75 already covers this world) **plus the RS2-6 watch-series refresh** (Cheniere issue spreads vs May marks; MU/SNDK memory-leg pulls). The refresh was outstanding as of v1.5 and its status is not updated here.
  - R3 interaction rule: TW-FED-HIKE silent → **base case under Warsh, deliberate transmission through the curve**; do not infer disorderly market.
  - 09-15/16 FOMC = TW-FED-HIKE checkpoint; a hike there = "both fire" → escalate.
- **F8.** Cause decomposition (five-cause, subordinate to GT1 — **GT1-1 differential NOT landed; attribution PROVISIONAL**):
  - Candidate ordering per RS1.5/RS2.6:
    - (i) fiscal supply and (v) buildout-issuance supply co-dominant (Sosnick T3; PG1 Alphabet ~$25B print as-of 08-06/07, Tier-1 pending PG1-1);
    - (ii) inflation expectations contributory (Brent >$90, Iran);
    - (iv) official suppression discounted ($6B first op vs $58B coupon supply that week);
    - (iii) demand-flight not evidenced.
  - Curve bear-flattened throughout (59 → 45bp): belly-led, not term-premium-led — recorded against the H5 mechanism claim below.
  - **GT1-R1 annotation (FL-P1 P1.3, 2026-09-15):**
    - US 30Y differential vs median(DE, UK, JP) = +3bp over 08-19→09-15 → window GLOBAL-COMMON.
    - Causes (i)/(v) UNPROVEN FOR THE WINDOW. Attribution remains provisional pending GT1 ratification (GT1-2 open).
    - The pre-registered T0+60 falsifier (suppression-effective) gains a first observation: the 09-10 op accepted $5.187B ≥ $4B while the 10Y rose through it — NOT triggered on first observation (STIR-03).

HYPOTHETICAL ACTION — **VOID (F.1.2; S1-DR A-9)**
- Pre-committed content retained for the record, not graded:
  - H1 TLT (inverse read, F.1.10).
  - H2 short TLT, 1.0 unit.
  - H3/H4 *(v1.6, recorded data only; the block stays VOID)*: TLT T0 09-04 **82.21 / adj 81.8817**; T1c 09-08 **82.20 / adj 81.8717** (Tiingo, T2).
  - H5 fiscal supply + buildout issuance (causes i + v) → term premium → long-end yields higher.
- Void reason: RS2 filed 2026-09-09 21:21Z; T1c 2026-09-08 20:16Z; 24h window closed 2026-09-09 20:16Z — block ~65 min late on the T1c clock (and 5 sessions late on the T0 clock). Tallied as **PF-2026-09-09-01** (F.8).
- **The fire itself remains scoreable on direction and mechanism at horizon** via the F.7 proxy; only the H-block is void.

BENCHMARK SNAPSHOT AT T0
- **B1.** SPY 09-04 close: **770.19 / adj 768.2848** (Tiingo, T2) *(v1.6; RS2-1)*.
- **B2.** Sector: none (overlay — SPY only).

RESOLUTION — T0+20 (date: **2026-10-05**; CAL1-corrected from 10-02 by FL-P2 / SO-R1) — **GRADE OF RECORD FG1 (2026-10-13, filed late, PF-2026-10-13-01)**
- **R1.** TLT 10-05 close **77.11**: **−6.20%** price (82.21 → 77.11). Inverse read +6.20%. (Adjusted for TLT's early-October distribution the decline is ~0.3–0.4 pt smaller; grade unaffected.)
- **R2.** SPY 10-05 close 774.83: **+0.60%**. Sector: none. Inverse read beat SPY by ~5.6 pts.
- *(Reference only: 10-02 = T0+19, TLT 77.48 −5.75%, SPY 769.64 −0.07%.)*
- **R3.** **LEAD °** (FG1; rule ratified by DR-2026-10-13 FG1-D1, F.1.10). TLT 08-07 → 09-04: 82.76 → 82.21 = −0.66% before T0, vs −6.20% after.
- **Interim mechanism (FG1; final at T0+60): NOT OPERATING AS STATED.**
  - T0 → T0+20 (bp): 2Y +47 · 5Y +52 · 7Y +54 · 10Y +53 · 30Y +42. 10s30s 46 → 35 (−11); 2s10s +6.
  - Belly- and front-led bear move with the long end lagging; a large share is policy-path repricing, not causes (i)/(v). Direction right, transmission not as claimed.
  - If this holds at T0+60, the position-equivalent reading is LUCKY-HIT; overlays are not graded on that scale, so it is recorded as evidence against the H5 model.
  - Context (v1.6, FRED, T1): THREEFYTP10 0.889 → 1.085 over 09-04 → 10-02. GT1-R1 classifies the window GLOBAL-COMMON.
- **Falsifier (RS2.3.H): NOT TRIGGERED through T0+20** — TLT fell while ≥$4B ops ran 09-10 ($5.187B), 09-24 ($4.078B), 10-01 ($6.000B) (SO-R1 §5).
- *Post-horizon context (not graded, F.1.6):* TLT 81.34 on 10-23 (−1.06% vs T0); most of the post-fire move has retraced. Read again at T0+60.

RESOLUTION — T0+60 (date: **2026-12-01**; CAL1) — **GRADE OF RECORD DR-2026-12-06-TRIGA (2026-12-06)**. Data: LE-2026-12-02-04 (executor proposal, filed 12-02 ~16:55 Phoenix, one session after the horizon; on time under F.1.6).
- **R4.** TLT 12-01 close **79.88**: **−2.83%** price (82.21 → 79.88); total return **−1.64%** (81.2086 → 79.88, 12-02 adjustment basis; 12-01 ex-distribution $0.325283). Inverse read +2.83% / +1.64%. Tiingo, FMP, Twelve Data agree to the cent (T2, three vendors).
- **R5.** SPY 12-01 close 739.05: **−4.04%** price (−3.81% adjusted). Sector: none (overlay). Inverse read beat SPY by +6.88 pts (price) / +5.44 pts (TR).
- **R6.** **NOT OPERATING AS STATED — recorded as evidence against the H5 model** (the T0+20 commitment in this record). Curve T0 → T0+60 (FRED, T1): 2Y +47 · 5Y +35 · 7Y +31 · 10Y +28 · 30Y +17 bp; 2s10s −19, 10s30s −11: front-led bear flattening. THREEFYTP10 0.889 (09-04) → 1.097 (10-05) → 0.873 (11-27): term-premium rise fully reversed. The H-block stays VOID; this is a mechanism record on the fire, not a graded H-block.
- **R7.** **FINAL GRADE: LEAD °** (F.1.10 majority-after, window T0−20 → T0+20: −0.66% before T0 vs −6.20% after = 90% after). Unchanged from FG1. Not aggregated with position rows.
- **R8.** Lag cost −0.01% (TLT 82.21 → 82.20 T0 → T1c). Already in the record.
- **R9.** *Lesson:* the belly limb fired on a policy-path repricing; the long-end term-premium story never showed up in the curve, and about half the proxy move gave back by T0+60.
- **Falsifier (RS2.3.H): NOT TRIGGERED** on the T0 → horizon window (TLT down). Seven ≥$4B long-end ops ran in the window (09-10 → 11-04; fiscaldata, T1). The 10-05 → 12-01 rebound (TLT +3.59% while five ≥$4B ops ran 10-08 → 11-04) is **not** a falsifier read: no sub-window was pre-registered (F.1.6). Recorded as context; candidate amendment for future fires only (DR-2026-12-06-TRIGA A3).
- *Post-horizon:* closed. STIR-03's "until FRED posts 12-01" hold is answered (DGS10 12-01 = 5.06, T1).

Red-team carried from RS2.7:
- Threshold artifact: it fired on persistence at 0–4bp over the line, not on magnitude.
- It coincided with the first upsized buyback. A pullback below 4.75 in the following week grades LAG/MISS and points to FX1's "stress migrates to the currency" setup.
- The belly limb fired with the 30Y limb silent — the less damaging configuration for buildout FIDs.

### FIRE-2026-09-14-01 — TW-RATE-REGIME v2 ° (Trigger B — long end) — **RATIFIED 2026-10-24 (B-18, author; Tier-1 confirmed 2026-10-24)**

*Source: FL-P1 P1.1 (2026-09-15) merged; v1.6 confirmation from FRED/ALFRED, retrieved 2026-10-24.*

FIRE RECORD
- **F1.** TW-RATE-REGIME v2, **Trigger B — 30Y UST closes at or above 5.25% for five consecutive sessions** (F.1.11). Intraday ≥5.50 limb not met (peak ~5.37 close 09-10).
- **F2.** Fire timestamp: **T0 = 2026-09-14 close (~14:00 MST)** — fifth qualifying close.
- **F3.** **Official FRED DGS30 closes (Tier-1, retrieved 2026-10-24; each value has a single vintage, never revised):**

| Obs date | DGS30 | First published on FRED (vintage date) |
|---|---|---|
| 09-04 | 5.24 | 09-08 (breaks NM-2026-09-03-01) |
| 09-08 | **5.25** | 09-09 — exact boundary (4th occurrence) |
| 09-09 | 5.28 | 09-10 |
| 09-10 | 5.37 | 09-11 |
| 09-11 | 5.35 | 09-14 |
| 09-14 | **5.34** | **09-15** — fifth consecutive |
| 09-15 | 5.36 | 09-16 (continuation, sixth) |

  - FL-P1's Tier-2 (FMP) values match FRED exactly on every date.
  - The FL-P1 red-team (b) risk — FRED printing 09-08 at 5.24 and moving T0 to 09-15 — **did not materialize**.
- **F4.** **Tier-1 (FRED H.15) for all five closes** *(v1.6; FL-P1 had Tier-2 provisional for 09-08, 09-09, 09-11, 09-14 and Tier-1 for 09-10)*. Evidentiary basis (C-5 column, pending): "evaluated on: T1 on five of five closes."
- **F5.** **FULL FIRE.** Converts NM-2026-09-03-01 (restart 3-of-5 → 5-of-5). Trigger C (45bp) not fired.
- **F6.** **T1c = 2026-09-15** (date of the FRED DGS30 vintage carrying the 09-14 close).
  - The time of day is not recoverable from ALFRED (vintage routing is date-based; Registry v1.0 INTRADAY LIMITATION).
  - For reference only: FIRE-09-04-01's H.15 post was 15:16 CDT.
  - Verification lag T0→T1c: **1 session**.
- **F7.** Canonical action if fired: re-run financing-cost stress on capex-heavy holdings and graduation candidates, discounting long-lived assets off the 30Y.
  - **Discharged by ST1 band (30Y 5.25–5.75 covers 5.36) + RS2-6 refresh (status not updated here).**
  - Interaction: Trigger A already FIRED (09-04). TW-FED-HIKE checkpoint 09-16 — a hike = "all three fire" escalation. *(The 09-16 hike, 25bp to 3.75–4.00%, is recorded in TODO v2026-09-18 §0; the escalation reading is not merged here.)*
- **F8.** Cause decomposition — **subordinate to GT1; GT1-1 LANDED (GT1-R1): window 08-19→09-15 is GLOBAL-COMMON (US differential +3bp).**
  - Domestic causes (i)/(v) recorded as UNPROVEN FOR THE WINDOW.
  - Curve: 30Y−10Y 36bp (09-15) vs 44bp (08-19) — still bear-flattening; belly-led.
  - Global co-move over the same window: DE 30Y +13bp, UK 30Y ~+15bp (T2), JP 30Y −9bp (09-01→09-14, T1).
  - Context annotation (DR-2026-10-20-BIZSAV-C D8, context only, no scoring input): measured 2026:Q1 federal saving includes the one-off tariff-refund capital transfer.

HYPOTHETICAL ACTION — **PRE-COMMITTED 2026-09-15 ~19:30 MST (FL-P1). VALID under F.1.2:** filed on the T1c date, inside 24h of T1c. *(v1.6 wording correction: FL-P1 described the block as "before T1c". With T1c = 2026-09-15, and the H.15 post normally mid-afternoon Central, the block was most likely filed a few hours after T1c. Either way it is inside the window, so validity is unaffected.)*
- **H1.** TLT (F.7 default, inverse read, overlay °).
- **H2.** Short TLT, 1.0 unit (F.1.3).
- **H3.** Price at T0 (TLT 09-14 close): **80.93 / adj 80.6068** (Tiingo, T2) *(v1.6; RS2-1b)*.
- **H4.** Price at T1c (TLT 09-15 close): **80.71 / adj 80.3877** (Tiingo, T2) *(v1.6)*.
- **H5.** Predicted mechanism: **long-end limb reflects a global term-premium regime (GT1 global-common), not US-specific supply; TLT continues lower while DE/UK/JP long ends rise in step; US differential stays inside ±25bp.**
  - Falsifier for grading (F.1.9): US differential widens ≥25bp during the horizon → mechanism was US-specific after all.
  - A HIT on direction with that widening grades LUCKY-HIT against this H5.

BENCHMARK SNAPSHOT AT T0
- **B1.** SPY 09-14 close: **760.88 / adj 758.9978** (Tiingo, T2) *(v1.6; RS2-1b)*.
- **B2.** Sector: none (overlay).

RESOLUTION — T0+20 (date: **2026-10-12**; Columbus Day — bond market closed, TLT/SPY traded) — **GRADE OF RECORD, filed 2026-10-24 (after the horizon; see F.8)**
- **R1.** TLT 10-12 close **78.05**: **−3.56%** price (80.93 → 78.05); **−3.17%** adjusted (80.6068 → 78.05). Inverse read +3.56%.
- **R2.** SPY 10-12 close 778.10: **+2.26%** price (760.88 → 778.10). Sector: none. Inverse read beat SPY by ~1.3 pts.
- **R3.** **LEAD °** under the F.1.10 majority-after rule (FG1-D1):
  - TLT 20 sessions before T0 (08-14 → 09-14): 82.04 → 80.93 = **−1.35%**.
  - After T0 (09-14 → 10-12): **−3.56%** — about 72% of the combined move landed after T0.
  - Weaker than FIRE-09-04-01, and part of the pre-T0 move overlaps Fire A's window (F.5 item 7).
- *Interim mechanism (not graded; final R6 at T0+60):* 30Y 5.34 (09-14) → 5.56 (10-13; no 10-12 print) = +22bp. The H5 test needs the US-vs-median(DE, UK, JP) 30Y differential over 09-14 → 10-12 (GT1 sourcing). **Not computed — FL-B-Q1 BLOCKED 2026-10-24:** no Tier-1/Tier-2 daily DE/UK/JP 30Y series reachable from the data environment (Bundesbank, BoE, MOF Japan, ECB hosts refused by the network policy; FRED carries only monthly 10Y for these countries; FMP/Twelve Data/Alpha Vantage have no foreign govvies). Needed before the T0+60 R6 grade (12-08).
- *Post-horizon context (not graded):* TLT 81.34 on 10-23 is **+0.51% above T0**; the post-fire move has fully retraced. A close above 80.93 at T0+60 would be a direction MISS on the inverse read.

RESOLUTION — T0+60 (date: **2026-12-08**; CAL1 count on the NYSE calendar — the FL-P1 text said 12-09)
- R4–R7, R9: open. *(v1.6.6)* Executor: the fire-log horizon grade sweep trig_01PGH8nJZC4PDQPXhFZHTeKk (DR-2026-12-01-GAPS D1). A check task, trig_01Vh2d1K4Uujc4Gi5ZGKirib, reads its output on 12-09. STIR-03 carries the date. The H5 differential is computed on the basis fixed in STIR-03 (FL-B-Q1). A leg that cannot be reached = R6 NOT ASSESSED.
- **R8** lag cost: TLT T0→T1c 80.93 → 80.71 = **−0.27%**. About a quarter point of the inverse-read move occurred before Tier-1 confirmation.

Red-team (FL-P1):
- **(a)** It fired on persistence at 0–12bp over the line inside a global selloff. The mechanism grade, not the direction grade, is the informative one.
- **(b)** ~~T1c may reveal an FMP/FRED mismatch on 09-08~~ — **CLOSED 2026-10-24: no mismatch; 09-08 = 5.25 at Tier-1.**
- **(c)** Two fires from one tripwire inside 10 sessions are not independent evidence (F.5 item 5 logic).

### FIRE-2026-11-12-01 — TW-CRACK-COMPRESSION v1 (spot series) — L2 level limb — **ENTERED 2026-12-06 (DR-2026-12-06-AUTH D4)**

FIRE RECORD
- **F1.** TW-CRACK-COMPRESSION v1 (RATIFIED 2026-10-21; series moved to EIA spot by DR-2026-10-29-SPOT D4), **L2 — spot 3-2-1 crack below $40 for 5 consecutive sessions.** (L2 −33% limb NOT LIVE: 60-session high $81.86 on 09-25 is outside the 20-session window, D9/C29. L3 below $30 × 10 NOT MET: 0 closes; low $31.41 on 11-25.)
- **F2.** **T0 = 2026-11-13** (fifth consecutive eligible spot print below $40; DR-2026-12-07-FL D1). The 11-11 print (identical to 11-10 in all three legs) is treated as missing (PENDING, no count, no reset; DR-2026-10-29-SPOT D2). **The ID keeps its minted date (11-12); T0 of record is 11-13.**
- **F3.** EIA spot 3-2-1 = [(2 × NYH gasoline + NYH ULSD) × 42 − 3 × WTI] ÷ 3:
  - 11-05 $42.80 (above; streak start after) · **11-06 $39.93 · 11-09 $37.24 · 11-10 $36.86 · [11-11 $36.86 carry-forward, treated as missing] · 11-12 $37.13 · 11-13 $36.57** → 5 of 5.
  - Continuation: 11-16 $33.34 · 11-17 $32.96 · 11-18 $32.74 · 11-19 $35.34 · 11-20 $33.62 · 11-23 $33.46 · 11-24 $33.50 · 11-25 $31.41 · 11-27 $33.03 · 11-30 $31.54 · 12-01 $32.53 (17 consecutive below $40 through 12-01).
  - 11-12 components: gasoline 2.462, ULSD 4.321 $/gal, WTI 92.30 $/bbl.
  - Computed 2026-12-06 from the FRED mirrors DGASNYH, DDFUELNYH, DCOILWTICO (T1 mirror of EIA; D8 fallback/check path). Matches the record values 10-27 $41.18, 11-11 $36.86, 11-17 $32.96, 11-25 $31.41, 12-01 $32.53.
- **F4.** Tier-1 (EIA spot via FRED mirror). L2 QC under D4 (EIA vs FRED agreement): the FRED mirror agrees with every EIA crack value quoted in the intake record checked; a direct EIA API re-pull was not made in this session (no key in the shell).
- **F5.** **FULL FIRE** (L2 level limb). Not a near-miss.
- **F6.** **T1c: no later than the Intake 2026-11-19 run** (first record showing the 5-of-5 count, as "below $40 for 8 consecutive", data through 11-17, P1 AUTHOR CHECK REQUIRED). The 11-12 print was not yet posted at Intake 11-15 (EIA through 11-11) and EIA was "5 sessions stale" at DIAG-2026-11-18-01. Exact EIA post time not recorded.
- **F7.** Canonical action (C1 spec): an L2 fire requires the C1.3 cause decomposition. Cause (1) demand destruction would route to XOM PRODUCER-REDUCE via PS1 Limb C plus the consumer-control and TW-FED-HIKE read-throughs; causes (2) and (3) do not. Not triggered: cause of record is (2) (DR-2026-12-06-CF-B D2).
- **F8.** Cause decomposition (C1.3): **cause (2) supply restoration (DR-2026-12-06-CF-B D1)**, in substance via US refinery run rates (utilization 96.6% vs 91.5% YoY; product stocks building; gasoline demand +0.9%, distillate +3.9% YoY, so not cause (1); LE-2026-12-06-07). Weight: margin normalization only, without demand damage (D2). Cause (3) crude-led squeeze, first decided in DR-2026-12-06-AUTH D4, was **WITHDRAWN** the same day (DR-2026-12-06-CAUSE D1). No weight is assigned until the cause is decided (D3). Basis for withdrawal: over the streak, crude fell and products fell more in $/bbl (10-29 → 11-12: WTI −$13.21, gasoline −$21.04, ULSD −$14.87). That is the C1.3 cause (1) or (2) price pattern, not (3). The two-day move first cited here (11-10 → 11-12: WTI +3.0%, ULSD +2.8%, gasoline +1.9%) is not representative of the streak. The withdrawn (3) reading came from LE-2026-10-21-02 (October, futures). **No XOM PRODUCER-REDUCE, consumer-control or TW-FED-HIKE read-through yet**: they bind only if the cause is decided as (1).

HYPOTHETICAL ACTION — **VOID (F.1.2)**
- No H-block was filed within 24h of T1c. The fire was flagged for the author from 11-19 and held, first for the EIA gap and then under DR-2026-12-02-AUTH D7 (oil hold, released 12-06 by DR-2026-12-06-AUTH D2). It was entered on 2026-12-06.
- Recorded data only (not graded): H1 CRAK (inverse; F.7), 1.0 unit (F.1.3). H3 CRAK 11-13 close **58.22** (Twelve Data, T2, one vendor; 11-12 close 57.86 kept as history).
- **F.8: TALLIED as PF-2026-11-20-01** (DR-2026-12-07-FL D3; see F.8).
- The fire stays scoreable on direction and mechanism at horizon (same principle as FIRE-2026-09-04-01).

BENCHMARK SNAPSHOT AT T0 (Twelve Data, T2, one vendor; cross-check owed at T0+20)
- **B1.** SPY 11-13 close **754.37**.
- **B2.** XLE 11-13 close **64.96**.
- (History, superseded T0 11-12: CRAK 57.86 · SPY 757.12 · XLE 64.33.)

RESOLUTION — T0+20 (date: **2026-12-14**; NYSE calendar, Thanksgiving 11-26 closed; DR-2026-12-07-FL D2)
- R1–R3: open. Executor: the fire-log horizon grade sweep task (DR-2026-12-01-GAPS D1).

RESOLUTION — T0+60 (date: **2027-02-11**; NYSE calendar, 12-25, 01-01, 01-18 MLK closed)
- R4–R9: open.
- Grading note: the thesis weight of a direction read on CRAK depends on the cause of record, (2): it bears on refining-margin normalization only, not on consumer demand.

Red-team:
- Spot crack fell from $41.18 (10-27) to the low $30s with crude **falling** and products falling faster (product-led compression). The first cause reading (3) was wrong on this series and was withdrawn (DR-2026-12-06-CAUSE).
- The 11-11 print is identical to 11-10 in all three legs (likely a Veterans Day carry-forward in the source). The fire stands either way (11-13 completes 5 of 5 without 11-11); only T0 and the horizons move by one session.

**Open questions on this record (author):**
- **F-Q1 — DECIDED 2026-12-07: T0 = 11-13 (DR-2026-12-07-FL D1).** Was: keep 11-12 (EIA prints 11-11 as a value; the source of record counts it) or move to 11-13 (exclude the suspected carry-forward). The patch first used 11-12; superseded by D1 (T0 11-13).
- **F-Q2 — DECIDED 2026-12-07: TALLIED, PF-2026-11-20-01 (DR-2026-12-07-FL D3).** Was: tally a process fault for the VOID H-block, or no fault, as with the FL-B-PF precedent (DR-2026-10-24-FL D1)? Against a fault: the fire was held by an author hold during a source outage. For a fault: F.1.12 (adopted 10-24) applies to fires on or after that date, and the count was flagged from 11-19.
- **F-Q3 — CONCURRENT-FIRE-01 (see FIRE-2026-11-20-01 below).**

### FIRE-2026-11-20-02 — HY-CREDIT-01 v0.4 (overlay) — FIRE limb — **ENTERED 2026-12-06 (DR-2026-11-28-HY D1; ratified DR-2026-12-06-C9 D1; ID reserved DR-2026-12-06-CF D3)**

*Entry note: HY-CREDIT-01 was PROPOSED when it fired, and the author ratified it on 2026-12-06. F.1.8 ("no retroactive entries") is about fires before the ledger opened (08-19), so it does not apply. This fire is entered as the construct's first fire record, with its late entry flagged. The state of record has been FIRE since the 11-28 author decision.*

FIRE RECORD
- **F1.** HY-CREDIT-01 v0.4 **F — FIRE (alert):** single-B OAS closes **> 3.77%** for **2 consecutive sessions** (HY-D2; 3.77 = 52-week high 2026-03-30, T1, fixed as filed).
- **F2.** **T0 = 2026-11-20 close** (the second qualifying close).
- **F3.** FRED BAMLH0A2HYB (single-B): 11-18 3.73 · **11-19 3.80** · **11-20 4.08** → 2 of 2 above 3.77.
  - Continuation: 11-23 3.93 · 11-24 4.05 · 11-25 4.13 (peak) · 11-26 4.13 · 11-27 4.04 · 11-30 3.95 · 12-01 3.86 · 12-02 3.81.
  - Breadth (BAMLH0A1HYBB) 11-20 **2.29 > 2.22 → BROAD** (DR-2026-11-28-HY D1).
  - Context: CCC 13.14 (11-12) → 14.02 (11-20) → 14.17 (11-25); HY Master II 3.20 → 3.76 → 3.77; IG 0.98 C-WATCH (CAPEX-DEBT-01 Limb C) (LE-2026-12-06-07).
- **F4.** Tier-1 (FRED, ICE BofA).
- **F5.** **FULL FIRE.**
- **F6.** **T1c ≈ 2026-11-23** (FRED posts ICE data the next business morning, §2; 11-20 is a Friday). First record: LE-2026-11-24-01 (filed 11-24, daily task, FRED API keyed). State of record WATCH → FIRE decided by the author 11-28 (DR-2026-11-28-HY).
- **F7.** Canonical action (§5, alert-only), opened as DR-2026-11-28-HY D3 and still **PENDING**:
  - re-underwrite T-NC / T-PL buyer demand (VF-GUARANTEE-01 §3) and flag the VF-GUARANTEE-01 Limb B review;
  - annotate AI-CAPEX-CASH-01 and ENERGIZED-COMPUTE-01;
  - retail note separating IG hyperscaler funding from leveraged neocloud and lab funding.
- **F8.** Cause (no spec-mandated decomposition; context from the CONCURRENT-FIRE-01 review, DR-2026-12-06-CF-B D4):
  - **low-quality / AI-credit stress (cause v)**, CCC-led;
  - CoreWeave 2032 bonds above 16% and 5-year CDS above 1,289 bp from 11-06 (T3);
  - not linked to the crack fire.
  - SPY fell −3.64% on 11-20 itself (715.87 → 689.81; Twelve Data, T2), so the credit fire coincided with an equity drawdown day.

HYPOTHETICAL ACTION — **VOID (F.1.2)**
- No H-block was filed within 24h of T1c. The construct was PROPOSED and had no H-block procedure until ratification (12-06).
- F.8: **NO FAULT** (DR-2026-12-07-FL D5; construct PROPOSED at T1c).
- Recorded data only, not graded:
  - H1 **HYG** (inverse, timeliness °; F.7 row adopted by DR-2026-12-06-HYG);
  - HYG 11-20 close **76.33** (11-19 76.53; 11-23 76.52; Twelve Data, T2, one vendor).

BENCHMARK SNAPSHOT AT T0 (Twelve Data, T2, one vendor; cross-check owed at T0+20)
- **B1.** SPY 11-20 close **689.81**.
- **B2.** Sector: none (overlay).

RESOLUTION — T0+20 (date: **2026-12-21**; NYSE calendar, Thanksgiving 11-26 closed)
- R1–R3: open. Gradeable: overlay timeliness ° on HYG (inverse) vs SPY, majority-after over T0−20 → T0+20 (DR-2026-12-06-HYG). Executor: the fire-log horizon grade sweep task (DR-2026-12-01-GAPS D1).

RESOLUTION — T0+60 (date: **2027-02-19**; 12-25, 01-01, 01-18, 02-15 closed)
- R4–R9: open.
- Construct falsifier (§6, carried): two fires in the monitor window with no movement in any VENDOR-FINANCING-01 / VF-GUARANTEE-01 / AI-CAPEX-CASH-01 limb within two subsequent quarters → demote. **This is fire 1 of 2.** Sunset review 2027-01-16.
- Re-arm (§3): single-B at or below 3.50 for 10 consecutive sessions. **Not met** (3.81 on 12-02; 0 sessions).

Red-team:
- 3.77 was a 52-week high set in a tight-spread year. A fire at 4.08 is a regime-relative signal, not a default-cycle level (K2, kill log).
- Peak to 12-02, single-B gave back 32 of the 64 bp it gained over 3.77 within 8 sessions.
- The first fire came inside CONCURRENT-FIRE-01's window with the crack L2 fire. The review found no common cause (DR-2026-12-06-CF-B).

**Open questions on this record (author):**
- **HY-FL-Q1 — DECIDED 2026-12-06 (DR-2026-12-06-HYG): adopted as proposed (see F.1.10 and F.7).** Was: F.1.10 lists only RATE-REGIME and YEN-FUNDING as overlays, so HY-CREDIT-01 has no proxy or benchmark of record. Proposal: **HYG, inverse read, overlay timeliness ° (LEAD / COINCIDENT / LAG, majority-after over T0−20 → T0+20), benchmark SPY**, with F.1.10 extended to name HY-CREDIT-01. That is a ledger-rule amendment, so author only. Needed before the 12-21 grade.
- **HY-FL-Q2 — DECIDED 2026-12-07: NO FAULT (DR-2026-12-07-FL D5).** Was: tally the VOID H-block as a process fault, or not? Against: the construct was unratified at T1c.

### FIRE-2026-11-20-01 — CONCURRENT-FIRE-01 (§3 FIRE, alert-only)
- **Events:** FIRE-2026-11-12-01 (TW-CRACK-COMPRESSION L2, T0 11-13, pillar 2 provisional) + HY-CREDIT-01 FIRE (11-20 close, DR-2026-11-28-HY D1; FIRE-2026-11-20-02; pillar 1 per HY-CREDIT-01 v0.4 header, provisional — corrected from X). 5 trading days apart (T0 11-13).
- **T0:** 2026-11-20 (the condition completed). Entered 2026-12-06.
- **Flags:** both constructs were ratified 12-06, after both T0s (counted by author decision); pillars provisional (CF-D5 column never added); crack cause re-decided to (2) (DR-2026-12-06-CF-B).
- **§4 review:** LE-2026-12-06-06 (filed 12-06; due by the 12-11 close). Data LE-2026-12-06-07. **NO COMMON CAUSE (DR-2026-12-06-CF-B D4); review CLOSED 12-06.** Crack = supply-led margin normalization; HY = low-quality / AI-credit stress.
- No child actions aggregated (§4.3). No grade (meta-tripwire, alert-only).
- HY-CREDIT-01's own fire record: **FIRE-2026-11-20-02** (F.3.1, above). The pillar correction X → 1 still gives 2 pillars (2 and 1), so the CF count is unchanged.
- *(v1.6.6)* The §4 review is CLOSED (DR-2026-12-06-CF-B). No grade (meta-tripwire).

### STATE-2026-Q3 — TW-HORMUZ-THROUGHPUT — **STATE-CONFIRMED** (FL-P2; SO-R1 §4)

*Due 2026-09-30; populated 2026-10-02 — late (PF-2026-10-02-01). Operative ladder: H1 + H1-R2 + H1-A1, RATIFIED 2026-09-26 (H1-RAT-HZ1-4).*
- **S1.** State at quarter start (07-01): LIVE / CONFIRMED.
- **S2.** Regime persisted.
  - R-A (HZ1-4A, UKMTO/JMIC only, baseline ~138/day; 40% ≈ 55/day): current same-series reading **UNAVAILABLE**.
  - HZ1-4B corroborators (logged, never mixed into R-A): Windward 119 transits 23–30 Sep (~37% dark); Windward AIS-visible 55 transits 16–23 Sep; PortWatch 1 transit on 09-27 vs 85/day (T3 relay). All far below 40%.
  - R-B (D3 both-series rule): weekly EIA SA+IQ+KU 4-wk avg 252 kb/d vs 490 baseline = 51.4% (provisional); monthly PG crude Jun 113 vs 525 = 21.5% — **not MET**. *(10-13, STIR-05: weekly fell to 42.9%.)*
  - R-C: NOT ASSESSED (SO-R1-Q1).
  - Kinetic: UKMTO 142-26 (09-23); three tankers struck 09-29/30 (T2 relay). Re-arm (ii) evidence active.
- **S3.** XLE 53.11 → 61.50 = **+15.8%** vs SPY 746.77 → 762.63 = **+2.1%** (06-30 → 09-30, Alpha Vantage, T2, price return). XLE peaked 65.93 (09-15), −6.7% into quarter-end.
- **S4.** No canonical state change this quarter (the 09-26 ratification of the demotion ladder is not a state change).
- **S5. STATE-CONFIRMED.**
- **S6.** The strait stayed priced and behaved as LIVE all quarter; the late-September recovery shows only in corroborators and a lagging origin series. R-A has no current reading, so demotion is presently unobservable on its own limb (named data-gate item SO-R1-Q2).

## F.3.2 Exposure-state records — PL1-O1

**Authority:** S1-RAT-B B-7 (2026-09-17) issued `PL1-O1` and retired `TW-PLTR-FACTOR` (never in force; one archival line). Specification: PL1-A1 §PL1-A1.3 (redacted 2026-10-13). This ledger records states and standing logs only.
- **No forecast** (PL1-A1 K3: next-day agreement 0.52–0.58).
- **No H-block, no hit rate, no sizing** (F.1.3).
- **No reference to any owner position** (PERSONAL-DATA-EXCLUSION-01).

**Definition (PL1-A1.3):**
- Inputs: 20-session rolling OLS of PLTR daily returns on [IGV, ITA] with a constant. The three-factor [IGV, ITA, QQQ] β_IGV is logged as the QQQ-controlled check.
- **State A (SOFTWARE-EXPOSED):** β_IGV > β_ITA for ≥10 consecutive sessions.
- **State B (DEFENSE-EXPOSED):** β_ITA > β_IGV for ≥10 consecutive sessions.
- Series of record: FMP EOD (PL1-R1).

**State entries (ratified, S1-RAT-B; S2 restated DR-2026-10-25):** dated the session after the 10-session gate is met (PL1-O1-D1).

| Entry | State | From | Note |
|---|---|---|---|
| PL1-O1-S1 | A | 2025-11-18 | first entry in the Aug-2025-extended window (PL1-A1 K1) |
| PL1-O1-S2 | B | **2026-02-18** *(restated from 02-04, DR-2026-10-25 PL1-O1-D1)* | defense excursion; reference case for State B |
| PL1-O1-S3 | A | 2026-03-19 | re-entry; continuous to date |

**Standing log (each canonical touch):**

| As of | β_IGV 2f | β_IGV 3f | β_ITA | RS20 | dd_YTD | H4 | Source |
|---|---|---|---|---|---|---|---|
| 2026-09-04 (documented) | 1.30 | 0.93 | 0.63 | −0.5% | −6.5% | ARMED *(recorded "disarmed"; relabelled PL1-O1-D2)* | PL1-A1 addendum |
| **2026-10-23** | **1.25** | **0.88** | **−0.12** | **−0.6%** | **−5.9%** | **ARMED** | FMP EOD, computed 2026-10-24 |

**Notes and checks, 2026-10-23:**
- **State A holds:** 21 consecutive sessions of β_IGV > β_ITA through 10-23.
  - One sub-gate excursion: β_ITA > β_IGV on 5 sessions, 09-18 → 09-24. That is below the 10-session gate, so no State B entry.
- **PL1-F1** (State B while IGV is below its trailing-252 high): not met. No State B.
- **PL1-F3** (three-factor β_IGV < 0.5 for ≥20 sessions while two-factor > 1.0): not met. 0 qualifying sessions since 09-04.
- **H4** (YTD-high lookback, fire at −30%, re-arm at −20%): one fire in 2026 (06-22); dd_YTD back above −20% since the recovery → **ARMED**. Labels per PL1-O1-D2: ARMED / FIRED–RE-ARMING / NEAR (armed and ≤ −24%).
- **PL1-O1-Q1 resolved (DR-2026-10-25 PL1-O1-D1):** recomputation from FMP closes showed the ratified A dates followed "gate met + 1 session" while B followed "first session of the run + 1". B restated to **2026-02-18** (gate met 02-17); B lasted 21 sessions (through 03-18), not 30. PL1-F1 is read as applying from PL1-O1's issue date (2026-09-17), so the February episode does not trigger it.

| State | Entry date (of record) | First session of the 10-session run | Gate met |
|---|---|---|---|
| A | 2025-11-18 | 2025-11-04 | 2025-11-17 |
| B | 2026-02-18 | 2026-02-03 | 2026-02-17 |
| A | 2026-03-19 | 2026-03-05 | 2026-03-18 |

  - Method check: the same computation reproduces PL1-R1's snapshot exactly (β_IGV 1.20, β_ITA 0.45 on the window through 09-03). PL1-A1's "2026-09-04: 1.30 / 0.93 / 0.63" equals its 2026-09 monthly-table row, a different aggregation. The 10-23 row above uses the PL1-R1 method.
- PL1-6 (H2 Q3 out-of-sample: RS20 at T−5, +10% threshold, recorded before the print) stays open. The Q3 print date remains Tier-3 until an 8-K or company notice lands.

---

## F.4 Exhibit F-1 — Tripwire Scorecard (running tally)

| Tripwire | Fires | HIT | LUCKY | MISS-REL | MISS | Near-misses | Avg lag cost | Definition version / status |
|---|---|---|---|---|---|---|---|---|
| TW-HORMUZ-THROUGHPUT | 0 | — | — | — | — | 0 | — | v1; STATE-type; LIVE / CONFIRMED; pre-ledger UNSCORED. **STATE-2026-Q3 = STATE-CONFIRMED** (late, PF-2026-10-02-01); next 12-31. Demotion ladder RATIFIED 2026-09-26 (H1-RAT-HZ1-4); R-A baseline UKMTO/JMIC ~138/day; R-B baselines landed 2026-10-02 (SO-R1: weekly SA+IQ+KU 490 kb/d / monthly PG crude 525 kb/d) |
| TW-CRACK-COMPRESSION | **1** (FIRE-2026-11-12-01, L2, cause (2), H-block VOID) | — | — | — | — | 1 (NM-2026-10-20-01, futures series, CLOSED) | open | v1 RATIFIED 10-21; spot series from 10-29 (DR-2026-10-29-SPOT D4). See notes |
| TW-C1 | 0 | — | — | — | — | 0 | — | v2 (D1, ratified 08-19) — Trade-Truce Integrity; trigger 1 anchored to Sept 2026 summit — **summit reading NOT LOGGED (S1-DR Part D gap)**; OW1 amendment PROPOSED |
| ~~TW-C2~~ | — | — | — | — | — | — | — | RETIRED 08-19 (D1 diff) |
| TW-NAND-LTA | 0 | — | — | — | — | 0 | — | v1 (08-14) |
| TW-RATE-REGIME v1 | 0 | — | — | — | — | 1 (NM-01) | — | CLOSED — retired by R3 |
| **TW-RATE-REGIME v2 °** | **2** | — | — | — | — | **3** (NM-03, NM-08-31-01, NM-09-03-01 → converted) | A: 2 sessions · B: 1 session (T0→T1c) | See notes below |
| TW-FED-HIKE v1 | 0 | — | — | — | — | 0 | — | CLOSED — demoted by R3 |
| TW-FED-HIKE v2 | — | — | — | — | — | — | — | CORROBORATOR — EXCLUDED FROM HIT RATE; checkpoint **2026-09-15/16 FOMC** (hike = "both fire" escalation with the Trigger A fire above) |
| TW-YEN-FUNDING ° | 0 | — | — | — | — | 1 (NM-02) | — | v1 (08-16); overlay, proxy FXY |
| **HY-CREDIT-01 °** *(v1.6.6; overlay, proxy HYG, DR-2026-12-06-HYG)* | **1** (FIRE-2026-11-20-02, BROAD, H-block VOID) | — | — | — | — | 0 (none recorded; the construct was PROPOSED during WATCH) | ~1 session (T0 11-20 → T1c ≈ 11-23) | v0.4 RATIFIED 2026-12-06 (DR-2026-12-06-C9); re-arm not met; sunset review 2027-01-16 |
| TW-VF-GUARANTEE-01 | 0 | — | — | — | — | **1** (NM-2026-11-18-01, B1, OPEN) | — | v2.4 RATIFIED (B8 added DR-2026-12-05-VFA3); row opened v1.6.6 for the FL-P5 near-miss |
| TW-AI-CAPEX-CASH | 0 | — | — | — | — | 0 | — | v1 (08-16) |
| TW-ENERGIZED-COMPUTE | 0 | — | — | — | — | 0 | — | v1 (08-17) |
| TW-OPT-COHR-BAND | 0 | — | — | — | — | 0 | — | v1 (O1, 08-21); band levels pending O1.9-2 |
| TW-OPT-LITE-SCR | 0 | — | — | — | — | 0 | — | v1 (O1, 08-21) |
| TW-OPT-AAOI-SCR | 0 | — | — | — | — | 0 | — | v1 (O1, 08-21); ungraduated; O1.9-4 |
| TW-OPT-VECO-SAMR | 0 | — | — | — | — | 0 | — | v1 (O1, 08-21); SAMR outside date 2026-09-30 auto-extendable; TW-C1 cross-link |

**TW-RATE-REGIME v2 ° — definition version / status:**
- **Trigger A FIRED** — T0 09-04 / T1c 09-08 — FIRE-2026-09-04-01. H-block VOID. Horizons **10-05 / 12-01** (CAL1). **T0+20 graded LEAD ° (FG1)**; interim mechanism not as stated (belly-led).
- **Trigger B FIRED** — T0 09-14 / T1c 09-15 — FIRE-2026-09-14-01, **ratified 10-24 (B-18)**. H-block valid. Horizons **10-12 / 12-08** (CAL1). **T0+20 graded LEAD °** (filed 10-24); mechanism differential open (FL-B-Q1).
- *(v1.6.6)* **Trigger A T0+60 FINAL LEAD °** (DR-2026-12-06-TRIGA); R6 not operating as stated, evidence against H5; falsifier not triggered. Trigger B T0+60 due **12-08**.
- Trigger C not fired.
- Both windows GLOBAL-COMMON per GT1-R1. Overlay, proxy TLT.
- Amendment candidates PROPOSED: RR1 (co-trigger), SDL1 (composition diagnostic), CD1-A1/S1 (retire guard).

**TW-CRACK-COMPRESSION — definition version / status:**
- *(v1.6.6; FL-P6 §P6.3)* **Spot L1 WATCH of record** (DR-2026-12-06-AUTH D3; below $50 on every eligible print from 10-29). **L2 FIRED, T0 11-13** (FIRE-2026-11-12-01; DR-2026-12-07-FL). Cause (2) supply restoration, margin-only ((3) withdrawn, DR-2026-12-06-CAUSE; (2) of record, DR-2026-12-06-CF-B). L3 not met. §C1.5 whipsaw clock on the spot series from 10-29: 1 L1 entry. The futures-era lines below are history.
- **v1 RATIFIED 2026-10-21** (DR-2026-10-21-CRACK D1; C1 spec as written).
  - Row opened at 0 fires / 0 near-misses (§C1.7). The pre-spec era stays unscoreable.
  - The v1.5 row text ("C1, ratified 08-19; ARMED at $59.06; L1 ~$57.78") described the pre-ratification era and is superseded.
- **L1 WATCH, entry #1:** first scored state = 10-20 settle grade (LE-2026-10-21-02). Still holding at the 10-23 close (LE-2026-10-23-08).
  - Futures 3-2-1 $51.39, −31.8% vs the 60-session high of $75.31.
  - L2 −33% line ≈ $50.46, NOT met (~$0.93 above). L3 not met.
- §C1.5 whipsaw clock: 1 of 3 L1 entries in 90 sessions.
- Series of record: Yahoo CL=F / RB=F / HO=F front-month closes, Tier-2 (D2). **Close-capture rule (D2 amendment, DR-2026-10-25 / STIR-REFORM-01 D7):** a Yahoo D1 close counts only when pulled after 18:00 ET on the trade date; earlier pulls are labelled INTRADAY and not scored (origin: LE-2026-10-23-07). The NYMEX settle QC (QC-a) is required before any L2. EIA spot is the Tier-1 QC series and never drives the fire clock.
- H1 proxy CRAK (inverse), fallback VLO (§C1.7).
- RE1-Q1 / E3-NS-1 observation rows: carried from v1.5, status not re-checked here.
- **F.1.4 resolved (DR-2026-10-24-FL D2):** the L1 WATCH run is also an L2 near-miss — **NM-2026-10-20-01** (F.4.1). LE-2026-10-23-08's "0 near-misses at L2 basis" is superseded by this entry; the LE itself is unchanged (append-only).

° = overlay; timeliness grades only, never aggregated with position-relevant rows.

**Exposure-state monitors (not tripwires, no hit rate, never aggregated with Exhibit F-1 rows):**

| Monitor | Type | State history (ratified dates) | Current state | Falsifiers | Status |
|---|---|---|---|---|---|
| PL1-O1 (PLTR exposure state) | Exposure-state monitor, no TW- prefix (S1-RAT-B B-7) | A from 2025-11-18 · B from 2026-02-18 · A from 2026-03-19 | A (2026-10-23) | PL1-F1, PL1-F3 (F.9) | ISSUED 2026-09-17; record in F.3.2 |

**Candidates (enter on formalization):**
- Buyback escalation watch (RF1.2 — ratified candidate). **Scored 2026-10-02 (SO-R1 §5): a/b/c NOT MET** — max long-end op $6.000B (10-01); no off-schedule op; no FIMA change at the 09-16 FOMC. **RF1.2-Q1 closed** (DR-2026-10-13): limb (a) covers the long-end liquidity-support program only; the 09-03/09-09 $12.5B cash-management ops are out of scope. Ops after 10-01 not yet re-pulled (STIR-03) — **BLOCKED 2026-10-24:** api.fiscaldata.treasury.gov, treasurydirect.gov and the NY Fed hosts were refused by the data environment's network policy (the 10-02 pull worked from a session that reached fiscaldata). Next checkpoint 11-04 refunding.
- TW-BLOCKADE-INTEGRITY, TW-YMTC-ESSD, RATE-01, TW-REAL-WAGE, TW-AI-BLOC (resurrection path), TW-PHYSAI-RETROFIT (monitor-only).

**PROPOSED 2026-10-26 (FL-P4 §P4.2; not armed, no Exhibit F-1 row until ratified):**
- CONCURRENT-FIRE-01 v0.2 (meta, alert-only; FIRE and CF-WATCH tiers). *[12-07: RATIFIED 12-06 (DR-2026-12-06-C9); first fire FIRE-2026-11-20-01, F.3.1.]*
- CAPEX-DEBT-01 v0.2 (Limbs A, C). *[12-07: Limb C armed by CAPEX-DEBT-01-A1, DR-2026-11-20-IGC.]*
- AI-PAUSE-01 v0.2 (held; sunset 2027-01-24). *[12-07: LAPSED (DR-2026-12-06-C9).]*
- PS1-A2 v0.3 (amendment to PS1; STEP-UP band ×1.80 $119.95, exit < $99.96; Limb E official statements).
- **Procedure note:** each fire-log write evaluates CONCURRENT-FIRE-01 §3 / §3a (CF-D2). This has been live since ratification on 12-06. The retro-run on this ledger through 10-23 found no FIRE and no CF-WATCH (LE-2026-10-26-02 v2).

**Named-not-proposed (pipeline runs):**
- TW-SLOT-CONVERSION, TW-BTM-SUBSTITUTION, TW-DPA-ELECTRICAL (EL1).
- TW-ABF-SECOND-SOURCE (PK1).
- TW-CDS (CD1, reserved, deferred).
- PS1 sleeve rule (no TW- per S1-DR B-3 pending).

**Non-TW monitors/observables in the queue:** VF1, RC1-ROIC, DL1, CW1, EW-CORRIDOR (adopted, input-only).

**F.4 notes on dependent-object interactions** (recorded, not ratified as rules until parent blocks ratify):
- **(a) HZ1** — TW-HORMUZ-THROUGHPUT would have two opposite-signed dependents (tanker sleeve short-throughput; Beazley long-throughput). One reading must not corroborate both.
- **(b) EL1 / RF1.3** — the same phenomenon viewed from the physical-object side and the issuance side; not mutual corroboration.
- **(c) RR1 / FX1** — the same DXY/gold pair read for different purposes; no cross-corroboration. *(v1.6: FX1's gold series is now FMP:XAUUSD per Registry Amendment A1; FRED GOLDAMGBD228NLBM no longer exists.)*
- **(d) GT1 / RF1.3** — the same yield series, opposite identifying assumptions.

## F.4.1 Near-miss register

**NM-2026-08-19-01 — TW-RATE-REGIME v1, Trigger A.**
- 10Y 4.75% touched intraday (week of 08-10); max close 4.68% (08-14); ~98.5% of level.
- Wrong-tenor defect R3 fixed. Filed against the closed v1 line.

**NM-2026-08-19-02 — TW-YEN-FUNDING, L1.** USD/JPY 159.304 (2026-08-16 19:00 UTC) vs 160 — 99.6%. Standing near-miss.

**NM-2026-08-19-03 — TW-RATE-REGIME v2, Trigger B. FINALIZED 2026-08-21 (Tier-1).**
- DGS30 08-13 5.21 · 08-14 **5.25** · 08-17 **5.31** · 08-18 **5.28** · 08-19 5.19.
- Streak at/above 5.25 = **3** (F.1.11), terminated 08-19 (−9bp, buyback-announcement effect per RF1.1-C). Intraday 96.9%. NOT FIRED.
- Trigger C 59/57bp — not fired.
- *Boundary-wording question CLOSED (v1.5, A-10 i).*
- Sub-event: 08-21 close **5.27** = single-session streak of 1, broken 08-24 (5.23) — see F.6 2026-09-15 reconciliation line (RS1-4).

**NM-2026-08-31-01 — TW-RATE-REGIME v2, Trigger B. FINALIZED (Tier-1 via RS2.2 FRED table).**
- DGS30 08-27 5.19 · 08-28 5.22 · 08-31 **5.25** (exact boundary, second occurrence) → streak 1.
- Intraday 5.267 vs 5.50 = 95.8%. NOT FIRED.
- Trigger C 50bp / 75 = 66.7% — below near-miss line.
- Composition: curve bear-flattened (59→50bp); 2Y +14bp on 08-28 — front-end repricing, not term-premium-led.
- Trigger A: the 08-31 close of 4.75 = streak 1 (became FIRE-2026-09-04-01).

**NM-2026-09-03-01 — TW-RATE-REGIME v2, Trigger B. FINALIZED (Tier-1 FRED, RS2.4). CONVERTED → FIRE-2026-09-14-01 (FL-P1 P1.2; Tier-1 confirmed 2026-10-24).**
- DGS30 08-31 **5.25** · 09-01 5.27 · 09-02 5.27 · 09-03 **5.25** → **streak 4-of-5**; 09-04 **5.24** → broken by 1bp.
- 80% of persistence condition; level 100% of close threshold; intraday peak ~5.28 vs 5.50 = 96%. NOT FIRED — NEAR-MISS.
- Restart: 09-08 **5.25** · 09-09 5.28 · 09-10 **5.37** · 09-11 5.35 · 09-14 5.34 = **5-of-5, all Tier-1** → fire.
- Row retained as denominator history; no longer open.
- RS2-5 and LQ1-3 closed.

**NM-2026-10-20-01 — TW-CRACK-COMPRESSION, L2 limb (−33% vs 60-session high). CLOSED on its own futures series (DR-2026-10-29-SPOT; FL-P6 §P6.4).** The spot L2 fire FIRE-2026-11-12-01 is a separate record on a separate series.
- Window opens with the L1 WATCH entry on the 10-20 settle grade (LE-2026-10-21-02); latest reading 10-23: futures 3-2-1 **$51.39 = −31.8%** vs the 60-session high $75.31 (08-28) → **96% of the L2 threshold** (LE-2026-10-23-08). L2 line ≈ $50.46. NOT FIRED.
- Tier: **Tier-2** (Yahoo CL=F / RB=F / HO=F front-month closes, series of record per D2). NYMEX settle QC (QC-a) still open; if QC-a moves any reading across the L2 line, the entry converts to a fire determination instead.
- Stays open while readings remain ≥80% of the L2 threshold; closes with the last such session recorded. Peak to be finalized at close.
- Not a fire: no H-block (F.1.4).

**NM-2026-11-18-01 — TW-VF-GUARANTEE-01, Limb B1 (WATCH: new T-PL/T-NC guarantee ≥ $10B, or PORTS option exercise). OPEN (FL-P5; DR-2026-11-18-G2 D3).**
- Reading: new "power and systems credit support" guarantees, max gross exposure **$9.5B** at 2026-10-25 = **95.0%** of the $10B line.
- Source: NVIDIA CFO commentary, 8-K acc. 0001045810-26-000088 (2026-11-17), T1.
- Qualification caveat: counterparty and tier (T-PL / T-NC / other) **not disclosed**. A near-miss on amount only. If the 10-Q shows a non-lab, non-neocloud counterparty, mark this NM **N/A (out of scope)**, not closed.
- Related: B2 PENDING on the same counterparty question (DR-2026-11-18-G2 D2); LE-2026-11-17-07 G2 FAIL.
- Closes at the FQ3-27 10-Q read: tier determined and no further B1-scope guarantee added. *(v1.6.6: the 10-Q was not yet filed at 12-07 (NT 10-Q 12-04). The executor is the B8 QC-5 weekday task trig_01Naem8aW9WZJaJoxw87HH8d.)*
- Not a fire: no H-block (F.1.4).

---

## F.5 Standing red-team on this ledger itself

1. **Sample-size honesty.** <12 scored events likely in year one. No statistical-confidence claims; the function is protection against narrative drift. No weighting promotion on <5 scored fires. *(n = 2 fires as of v1.6, both from one overlay tripwire; both graded LEAD ° at T0+20, neither final. One STATE-CHECK graded (STATE-CONFIRMED). PL1-O1 state entries are not fires and do not count toward n.)* *(v1.6.6: fire records = 5. These are RATE-REGIME A and B, crack L2, HY-CREDIT-01 FIRE and the CONCURRENT-FIRE-01 meta-fire, which is not graded. Three H-blocks are VOID. No final grade outside Trigger A's overlay LEAD °. Still far below any weighting threshold.)*
2. **Regime overfit.** All armed tripwires were authored in the 2025–26 energy/rates stress regime. Mark the Scorecard when the regime turns; read pre/post rates separately.
3. **Instrument-choice contamination.** Default to F.7; overrides require stated reason.
4. **Ledger falsifier:** after 10 scored fires, if HIT ≤2 and avg lag cost exceeds half the median 20-day move, the tripwire layer is epistemic, not a trading instrument — retire this file with a diff.
5. **(v1.4, O1.8-5)** Optical-sleeve catalyst clustering: four prints in the 11-04→11-10 window can fire correlated. Grade each on its own mechanism (F.1.9); simultaneous fires are not independent confirmation.
6. **(v1.5)** First fire is a persistence fire at 0–4bp over the line, coincident with the first upsized buyback and inside a bear-flattening. The ledger's first datapoint is the weakest configuration the tripwire can produce; do not let it anchor the layer's reputation either way.
7. **(v1.6)** Both fires are one overlay tripwire, ten sessions apart, in a window GT1-R1 classifies as GLOBAL-COMMON. They are not two independent tests of the tripwire's model. Grade mechanism on each, and count them as one regime observation when judging the layer.

---

## F.7 Default H1 / benchmark map

| Tripwire | H1 default | Read | Sector benchmark |
|---|---|---|---|
| TW-HORMUZ-THROUGHPUT | XLE | direct | XLE |
| TW-CRACK-COMPRESSION | CRAK (fallback VLO) | inverse (falsification tripwire) | XLE |
| TW-C1 | FXI | inverse | SPY only |
| TW-NAND-LTA | SMH | inverse | SMH |
| TW-AI-CAPEX-CASH | SMH | inverse | SMH |
| TW-ENERGIZED-COMPUTE | XLU | inverse at L2+, direct on de-escalation confirm | XLU |
| TW-RATE-REGIME v2 ° | TLT | inverse, timeliness only | — |
| TW-YEN-FUNDING ° | FXY | inverse, timeliness only | — |
| HY-CREDIT-01 ° *(v1.6.6; DR-2026-12-06-HYG)* | HYG | inverse, timeliness only (total-return series; HYG pays monthly) | — |
| TW-OPT-COHR-BAND | COHR | direct, band-conditioned | SMH |
| TW-OPT-LITE-SCR | LITE | inverse on fire | SMH |
| TW-OPT-AAOI-SCR | AAOI | direct on graduation / inverse on failure trigger | SMH |
| TW-OPT-VECO-SAMR | VECO/ACLS spread @ 0.3575 | event object; blocked-branch geopolitics scores at TW-C1 only | SMH |
| *PS1 sleeve (pending)* | *XLE* | *direct; STATE-CHECK grading* | *XLE* |

---

## F.8 Process-fault tally (v1.5 — PG1-5, ratified A-11)

Faults of the ledger's own process, counted separately from tripwire scorecards. A fault is a failure to do what the rules require on time; it says nothing about whether the tripwire was right.

| ID | Date | Fault | Rule | Consequence | Fix |
|---|---|---|---|---|---|
| PF-2026-09-09-01 | 2026-09-09 | H-block for FIRE-2026-09-04-01 written outside the 24h window (T1c clock: ~65 min late; T0 clock: 5 sessions late) | F.1.2 | H-block VOID; fire still scoreable on direction/mechanism | F.1.2 clock fixed to T1c (A-10 ii) |
| PF-2026-09-13-01 | 2026-09-13 (event as-of 2026-08-06/07) | Named standing-instruction item (hyperscaler AI-capex issuance, cause v) not under active watch; Alphabet ~$25B print surfaced five weeks late as a backfill | Standing instruction (buildout-issuance watch); PG1.2 root cause | Attribution in RS1.5/RS2.6 ran on Tier-3 commentary when a Tier-1-capable datapoint was public; no fire determination affected | STIR + session-open audit + STALE footer (PG1, ratified A-11); `standing-tracked-items.md` opened 2026-09-15 |
| PF-2026-10-02-01 | 2026-10-02 | First TW-HORMUZ STATE-CHECK (due 09-30) populated 10-02; no STIR row carried the STATE-CHECK date | F.3-S cadence; PG1 | None on state (LIVE either way); 2 days late | STIR-05 carries quarterly STATE-CHECK dates (next 12-31) — FL-P2 |
| PF-2026-10-13-01 | 2026-10-13 | T0+20 grade for FIRE-2026-09-04-01 filed 6 trading days after the 10-05 horizon; STIR not worked 10-02 → 10-13 | F.1.6; PG1.4 | None on the grade (10-05 closes only) | STIR v1.7 carries the T0+60 date (12-01); session-open pass resumed 10-13 — FL-P3 |
| PF-2026-10-13-02 | 2026-10-13 | MRVL investor-day grading event (10-06) graded 10-13 | STIR-07 one-shot; PG1.4 | Grade of record S2-G v2; label provisional pending the G1 re-score | Logged per DR-2026-10-13 SO-1013-D1 |
| PF-2026-10-23-01 | 2026-10-23 | STIR-07 retirement and the MRVL re-score row, directed by S2-G v2 for STIR v1.8, not applied across STIR v1.8–v1.11 | PG1.3; STIR-REFORM-01 §5A | STIR carried a stale MRVL status for four versions; no grade affected | STIR-REFORM-01 §1.3 disposition check-in (ratified DR-2026-10-25); applied in STIR v1.12 |
| PF-2026-10-23-02 | 2026-10-23 | STIR-09 one-shot grade (due 10-22) filed 10-23 | PG1.4; STIR-REFORM-01 §5B | One day late; grade uses closes as of the window end | STIR-REFORM-01 §1.4 due-date surfacing (ratified DR-2026-10-25) |
| PF-2026-10-25-01 | 2026-10-25 | HY-CREDIT-01 STIR row directed by DR-2026-10-18-HY HY-D3 not entered: the v1.11 cut gave STIR-12 to the Anthropic S-1 row, and the omission carried through v1.12; found by DIAG-2026-10-25-01 | PG1.3(d); STIR-REFORM-01 §1.3 | No HY reading missed (daily task ran from 10-24); STIR carried no row 10-18 → 10-25 | STIR-15 added in STIR v1.13 (DR-2026-10-25-DIAG D2) |
| PF-2026-10-25-02 | 2026-10-25 | STIR-06 → Dormant, directed by SUM1-R2 v1 (filed 04:10Z), not applied by STIR v1.13; a second SUM1-R2 was then filed without sight of v1 (duplicate ID) | PG1.3(d); STIR-REFORM-01 §1.3; R-6 | None on the TW-C1 read (both copies reached NOT MET); duplicate ID | Merged into SUM1-R2 v2, both earlier copies ARCHIVE; demotion applied in STIR v1.14 |
| PF-2026-10-26-01 | 2026-10-26 | (a) Four PROPOSED blocks (CONCURRENT-FIRE-01, CAPEX-DEBT-01, PS1-A2, AI-PAUSE-01) filed without a by-variable DUP-CHECK line; (b) the intake ledger entry LE-2026-10-26-01 filed without a by-source check, duplicating the accepted LE-2026-10-25-04 (same Axios column) | REGISTRY-INTEGRITY-01 R-6 | One duplicate limb (CAPEX-DEBT-01 Limb B = AI-CAPEX-CASH-01 L1/L2), one overlapping limb (PS1-A2 Limb E vs EW-CORRIDOR-01), one duplicate intake, and a PS1-A2 band set below the current Brent level (the prior entry's Brent closes were not read). No fire, grade or ratified state affected; all found and corrected in the same session | LE-2026-10-26-03 (by-variable re-run); DR-2026-10-26-RISK-D (Limb B dropped, Limb E narrowed, cross-link); DR-2026-10-26-RISK-E (band re-anchored, LE-2026-10-26-01 kept as filing record only); v0.2/v0.3 blocks carry DUP-CHECK lines |
| PF-2026-11-20-01 | ~2026-11-20 | H-block for FIRE-2026-11-12-01 (TW-CRACK-COMPRESSION L2, spot) not written within 24h of T1c. The 5-of-5 count was first on record at Intake 2026-11-19 (P1 "AUTHOR CHECK REQUIRED"); no fire was logged provisional, so F.1.12 never engaged; no hold until DR-2026-12-02-AUTH D7 (12-02) | F.1.2; F.1.12 | H-block VOID; fire still scoreable on direction and mechanism at horizon | F.1.12-A1 ADOPTED 2026-12-07 (DR-2026-12-07-REC D2; executor INTAKE-RULE C36w) |

Tally: **11** (v1.6.6). PF-2026-10-26-01 was tallied per DR-2026-10-26-RISK-D, with scope widened by -RISK-E E3 (FL-P4; tally 10 at v1.6.4). PF-2026-11-20-01 was tallied per DR-2026-12-07-FL D3. Prior: 9 (v1.6.3).
- FIRE-2026-11-20-02 (HY-CREDIT-01) VOID H-block: **no fault** (DR-2026-12-07-FL D5). The construct was PROPOSED at T1c and had no fire-log procedure until it was ratified on 12-06.
- Other proposed faults filed in STIR change logs await an author decision and are **not** tallied: PF-2026-12-01-01 … -04 (STIR v1.35 / v1.36). The STIR-log proposals PF-2026-10-25-01 / -02 are distinct from the like-numbered rows above, which were tallied by DR-2026-10-25-DIAG-C. *(See DR-2026-12-07-FL "Not changed".)*

*v1.6.3 tally line, kept as history:* Tally: **9** (v1.6.3; PF-2026-10-25-01 and -02 tallied per DR-2026-10-25-DIAG-C D4). Prior: 7 (v1.6.2; PF-2026-10-23-01 and -02 per DR-2026-10-25, STIR-REFORM-01 D6).

**v1.6 check — FIRE-2026-09-14-01:**
- No fault. The H-block was filed 2026-09-15 ~19:30 MST, on the T1c date and inside 24h of T1c (FL-P1 P1.6).
- FL-P1's phrase "pre-committed before T1c" is corrected to "within 24h of T1c" (see the fire record). This is a wording correction only, not a fault.
- *Observation (not tallied):* Tier-1 confirmation was available on FRED from 2026-09-15 but was not pulled into the record until 2026-10-24, 27 sessions later and after the T0+20 horizon. F.1.2 governs the H-block clock, not the confirmation pull (see F.1.12 — adopted in v1.6.1).
- **FL-B-PF — decided: NO FAULT (DR-2026-10-24-FL D1).** The FIRE-2026-09-14-01 T0+20 grade was filed 2026-10-24, 9 trading days after its 10-12 horizon, using 10-12 closes only. The fire was provisional (not Tier-1 confirmed or ratified) at the horizon and had no STIR row; the cause is the confirmation-pull gap, now addressed by F.1.12. Not tallied.

Next entries open automatically for:
- any STALE STIR row neither checked nor deferred at session open (PG1.4);
- any H-block outside the T1c window.

---

## F.6 Monitoring log

| Date | Entry |
|---|---|
| 2026-08-19 | v1.0 created, PROPOSED. |
| 2026-08-19 | F1-R1 retrospective: 0 scoreable pre-ledger fires; seeds + 4 amendments proposed. |
| 2026-08-19 | C1 ratified (TW-CRACK-COMPRESSION spec); ledger ratified v1.1. |
| 2026-08-19 | F1-R1 ratified; v1.2: STATE-CHECK, F.1.10, FED-HIKE exclusion, NM seeds, version lines, F.7 map. |
| 2026-08-19 | **D1 ratified; v1.3 in force.** TW-C1 v2 opened; TW-C2 RETIRED with diff. |
| 2026-08-21 | **v1.3.1 — NM-03 finalized on official FRED prints (Tier-1).** |
| 2026-08-21 | **RF1 CLOSED (RF1-RAT v2).** |
| 2026-08-21 | **O1 ratified (O1-RAT); v1.4 in force.** Four TW-OPT rows opened; F.7 optical rows; F.5 item 5. |
| 2026-08-21 (entered 2026-09-15, RS1-4) | Reconciliation: the 08-21 DGS30 official close of 5.27 (≥5.25) = a single-session Trigger B streak of 1, broken 08-24 at 5.23. Exhibit F-1's "streak = 0" in v1.3.1/v1.4 was correct as of writing time (intraday 08-21), not as of close. No version reset. Recorded as a sub-event of NM-03. |
| 2026-08-25 (entered 2026-09-15) | H1-R2 §7 evidence: UKMTO 120-26 engine-room strike inside the southern corridor 20:57Z 08-24 — H1 re-arm (ii) would have fired had the demotion side been in force. TW-HORMUZ LIVE, unchanged. No fire, no near-miss. |
| 2026-08-31 | RS1 filed: NM-2026-08-31-01 (provisional); boundary wording escalated to BLOCKING. |
| 2026-09-04 | **T0 — TW-RATE-REGIME v2 Trigger A: fifth consecutive close ≥4.75.** |
| 2026-09-08 | T1c — FRED DGS10 09-04 posted 15:16 CDT. |
| 2026-09-09 | RS2 filed: fire determination, NM-2026-09-03-01, buyback baseline resolved ($4B floor / $6B first op, 10–20Y bucket), Sosnick attribution logged T3. H-block late (PF-2026-09-09-01). |
| 2026-09-13 | PG1 filed: coverage miss on Alphabet ~$25B AI-capex bond (as-of 08-06/07). PF-2026-09-13-01. |
| 2026-09-14 | **T0 — TW-RATE-REGIME v2 Trigger B: fifth consecutive 30Y close ≥5.25** (T2 provisional at the time; Tier-1 confirmed 2026-10-24). |
| 2026-09-15 | **S1-DR Part A ratified by author (A-1…A-11); v1.5 in force.** FIRE-2026-09-04-01 entered (first fire since the ledger opened); H-block VOID; F.1.2 clock → T1c; F.1.11 "at or above"; NM-08-31-01 and NM-09-03-01 finalized; F.8 tally opened (2 faults); STIR opened. Open at this version: RS2-1 (T0 TLT/SPY closes), RS2-4 (09-10 op result), RS2-5 (FRED 09-08/09-09), RS2-6 (ST1 refresh), LQ1-3 (09-10 30Y scoring — Trigger B 3-of-5 provisional), GT1-1 (attribution remains provisional). Active watch: **09-15/16 FOMC (TW-FED-HIKE; both-fire escalation)**, 09-30 Hormuz STATE-CHECK + VECO outside date, 10-02 RS2 T0+20, 10-06 MRVL, 11-04 refunding, 11-11 optical review, 11-30 RS2 T0+60. |
| 2026-09-15 | T1c — FRED DGS30 vintage carrying the 09-14 close (date per ALFRED; time unresolved). |
| 2026-09-15 | FL-P1 filed: FIRE-2026-09-14-01 provisional; H-block pre-committed ~19:30 MST; NM-09-03-01 converted; GT1-R1 global-common annotation on both fires; STIR-03 first observation on the 09-04 falsifier. Active: 09-16 FOMC (three-fire escalation test), RS2-1/RS2-1b/RS2-5 T1 pulls, 10-02 A T0+20, 10-12 B T0+20. |
| 2026-09-26 | H1 + H1-R2 + H1-A1 RATIFIED (H1-RAT-HZ1-4); R-A source of record UKMTO/JMIC only (HZ1-4A). Recorded here at v1.6 (the v1.5 row still read PROPOSED — SO-E1). |
| 2026-10-02 | **SO-R1 / FL-P2:** TW-HORMUZ STATE-2026-Q3 STATE-CONFIRMED (late, PF-2026-10-02-01); R-B baselines landed; RF1.2 a/b/c NOT MET; TLT falsifier not triggered; FIRE-2026-09-04-01 horizons CAL1-corrected to 10-05 / 12-01; RS2-1 recorded at T2. |
| 2026-10-05 | T0+20 — FIRE-2026-09-04-01 (CAL1). |
| 2026-10-12 | T0+20 — FIRE-2026-09-14-01 (then provisional; not graded at the horizon). |
| 2026-10-13 | **FG1 / FL-P3:** FIRE-2026-09-04-01 T0+20 graded LEAD ° (late, PF-2026-10-13-01); interim mechanism belly-led, not as stated. **DR-2026-10-13:** FG1-D1 majority-after rule ADOPTED; RF1.2-Q1 long-end only. **S2-G v2:** MRVL grade filed late (PF-2026-10-13-02). |
| 2026-10-24 | **FRED/ALFRED Tier-1 pull (data session):** DGS30 09-08→09-14 confirmed 5.25 / 5.28 / 5.37 / 5.35 / 5.34, never revised. T0 stays 09-14; T1c = 09-15; B-18 condition MET (ratification = author). RS2-5 closed. RS2-1 / RS2-1b prices entered at T2 (Tiingo). T0+20 readings entered for both fires: A −5.75% TLT vs SPY −0.07%; B −3.56% TLT vs SPY +2.26%. Grades left to the author. Draft v1.6 prepared; v1.5 + FL-P1 govern until ratified. Source: `PROPOSAL — FRED log updates 2026-10-24`, `09_Data/FRED/FRED_data_note_2026-10-24.md`. |
| 2026-10-24 | Drafts v1.6 r1 / r2 prepared (archived). Exchange-official TLT/SPY closes not obtainable (hosts blocked); four vendors agree to the cent on all dates used. |
| 2026-10-24 | **v1.6 RATIFIED by the author.** Tier-2 four-vendor closes accepted (RS2-1 / RS2-1b closed). FIRE-2026-09-14-01 ratified (B-18). FL-P1, FL-P2, FL-P3 absorbed and closed; FG1-D1 written into F.1.10. FIRE-2026-09-14-01 T0+20 graded LEAD ° (filed late; FL-B-PF open); its T0+60 = 12-08 (CAL1). STATE-2026-Q3 entered. F.8 tally 5. PL1-O1 merged (F.3.2; PL1-O1-Q1/Q2 open); F.9 opened; TW-CRACK-COMPRESSION row updated (F.1.4 question open). F.1.12 remains PROPOSED. |
| 2026-10-24 | **DR-2026-10-24-FL → v1.6.1 in force.** D1 FL-B-PF no fault (tally stays 5). D2 NM-2026-10-20-01 opened (CRACK L2, 96%; Exhibit near-misses 0 → 1). D3 F.1.12 adopted (prospective). FL-B-Q1 and STIR-03 buyback pull BLOCKED (sources unreachable). |
| 2026-10-25 | **DR-2026-10-25 → v1.6.2 in force.** PL1-O1 State B restated 02-04 → 02-18 (gate + 1 convention); H4 labels ARMED / FIRED–RE-ARMING / NEAR (09-04 and 10-23 ARMED). STIR-REFORM-01 ratified: D6 tallies PF-2026-10-23-01/-02 (F.8 = 7); D7 close-capture rule added to TW-CRACK-COMPRESSION D2. |
| 2026-10-25 | **DR-2026-10-25-DIAG-C → v1.6.3 in force.** F.8 tally 7 → 9 (PF-2026-10-25-01 HY-CREDIT-01 STIR row; PF-2026-10-25-02 SUM1-R2 v1 disposition missed). PROPOSAL — FRED log updates 2026-10-24 accepted (P-1 already in v1.6; P-2…P-7 annotations in LE-2026-10-25-09). |
| 2026-10-26 | Axios VandeHei column re-intaken (LE-2026-10-26-01, duplicate of LE-2026-10-25-04; kept as filing record). Four PROPOSED blocks filed and revised to v0.2 (PS1-A2 to v0.3). Decisions DR-2026-10-26-RISK, -B, -C, -D, -E. |
| 2026-10-26 | CF-QC-1 retro-run (LE-2026-10-26-02 v2): strict spec silent over 08-19 → 10-23 (RATE-REGIME A+B = one event, one pillar); v1's shadow CF-WATCH result corrected. CF-QC-2 (LE-2026-10-26-03): no pillar of record; Registry Pillar column due 11-11 (CF-D5). |
| 2026-10-26 | **FL-P4 → v1.6.4 (patch form).** PF-2026-10-26-01 tallied; F.8 = 10. |
| 2026-11-18 | **FL-P5 → v1.6.5 (patch form).** NM-2026-11-18-01 (TW-VF-GUARANTEE-01 B1, $9.5B = 95% of $10B; tier undisclosed). |
| 2026-12-02 | LE-2026-12-02-04 (horizon sweep executor): FIRE-2026-09-04-01 T0+60 PROPOSED LEAD °; R6 NOT ASSESSED. |
| 2026-12-06 | **FL-P6 → v1.6.6 (patch form).** FIRE-2026-09-04-01 FINAL LEAD °, R6 evidence against H5, falsifier not triggered (DR-2026-12-06-TRIGA). **FIRE-2026-11-12-01 entered** (TW-CRACK-COMPRESSION L2, spot; H-block VOID; DR-2026-12-06-AUTH D4). Spot L1 WATCH of record. CONCURRENT-FIRE-01 strict match (crack L2 + HY FIRE) **counted by the author: FIRE-2026-11-20-01** (DR-2026-12-06-CF); §4 review LE-2026-12-06-06 filed; crack cause (3) **withdrawn** on the spot legs (DR-2026-12-06-CAUSE); EIA weekly reads LE-2026-12-06-07; crack cause of record (2), no common cause, review closed (DR-2026-12-06-CF-B). **FIRE-2026-11-20-02 entered** (HY-CREDIT-01 FIRE 11-20, BROAD; H-block VOID; pillar 1, corrected from X in the CF entry). HY-CREDIT-01 graded as overlay on HYG (inverse) vs SPY: F.1.10 extended, F.7 row added (DR-2026-12-06-HYG). |
| 2026-12-07 | **DR-2026-12-07-FL:** crack T0 of record 11-13 (11-11 carry-forward treated as missing; ID kept); horizons 12-14 / 2027-02-11; PF-2026-11-20-01 tallied (F.8 10 → 11); HY H-block no fault. CONCURRENT-FIRE-01 unaffected (5 trading days). |
| 2026-12-07 | **v1.6.6 full version in force** (DR-2026-12-07-REC D3, author "fold into"). FL-P4, FL-P5, FL-P6 absorbed and closed. F.1.12-A1 adopted (D2; INTAKE-RULE C36w, live Run 1 12-08). Open horizons: Fire B T0+60 **12-08**; crack T0+20 **12-14**; HY T0+20 **12-21**; crack T0+60 2027-02-11; HY T0+60 2027-02-19. Executor for all: horizon sweep trig_01PGH8nJZC4PDQPXhFZHTeKk. |

---

## F.9 Falsifier register (v1.6)

Retirement conditions for non-tripwire monitors carried in this ledger. Checked at each canonical touch; a met falsifier retires the monitor with a diff (author act).

| ID | Monitor | Condition | Source | Status 2026-10-23 |
|---|---|---|---|---|
| PL1-F1 (restated) | PL1-O1 | State B entered while IGV is below its trailing-252-session high → monitor retired | PL1-A1.3 (as restated, S1-RAT-B) | NOT MET — State A, 21-session run; no State B since 2026-03-19 |
| PL1-F3 | PL1-O1 | Three-factor β_IGV < 0.5 for ≥20 sessions while two-factor β_IGV > 1.0 → monitor retired | PL1-A1.3 | NOT MET — 0 qualifying sessions since 09-04 (3f 0.88 on 10-23) |
