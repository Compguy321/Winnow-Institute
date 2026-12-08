# Pipeline

Stage order. Each stage is a subagent run with its role brief + the record
sections its job needs. The coordinator advances stages and brings human
gates to the reviewer.

Knowledge policy: live/current data by default, including web search.
Cutoffs apply only in explicitly declared backtest mode.

```
1. SCOUT ......... reads: brief (+ cutoff in backtest mode)
                   writes: dossier/  (literature, open questions, epidemiology)
2. LEAKAGE CHECK . (backtest only) reads: dossier AND proposal inputs;
                   verifies no post-cutoff knowledge in either. Intake inputs
                   pass decontamination first (amendment 2026-09-28): every
                   quantitative input is tagged period-knowable or
                   hindsight-contaminated; contaminated inputs are replaced
                   with period-plausible estimates (provenance marked) or
                   excluded, and the decontamination log is recorded in the
                   proposal record. Fail = redo with tighter constraints.
3. GENERATOR ..... reads: dossier (full)
                   writes: proposals/*.json sections: hypothesis, claims, literature
4. SAFETY SCREEN . reads: hypothesis+claims; writes: safety_screen.
                   Tier-1 hit = record closed, never proceeds.
5. PRIOR-ART/SCREEN reads: hypothesis+claims+literature; writes: prior_art_check, screen.
                   Fail any knockout gate = record closed (cheap death).
                   Knockout gates: already-proven | plausibility<=2 |
                   feasibility<=2 | impact<=2 (1-10 scales).
                   Correctable pitch errors (amendment 2026-09-28) do not
                   close the record: they are logged in screen.corrections[],
                   corrected figures flow downstream, and the corrections are
                   shown to the human at triage / in the feedback report.
6. CRITIC ........ reads: hypothesis+claims+literature (NOT generator notes,
                   NOT safety/prior-art internals); writes: objections.
7. VERIFIER ...... reads: claims+literature; writes: verdicts[] with
                   per-claim provenance. Independent check — the verifier
                   did not write the proposal, and every verdict must cite
                   its sources.
                   Verifier-vs-critic conflict on any claim -> status=escalated,
                   goes to human (Gate 3) instead of auto-resolving.
8. RANKER ........ reads: everything except reviews; writes: scores{}, ev{},
                   tags[], rank, rank_justification. Scoring only — touches
                   no other section. Post-rank: crossover analysis per
                   scoring.md Stage 3 (triggered only; writes crossover{}).
                   At score time, appends the prediction-ledger entry
                   (scoring.md: Prediction ledger) — scoring IS logging.
9. GATE 1 TRIAGE . human (reviewer role). Express mode (solo testing):
                   auto-advance top-M by net EV to protocol stage.
10. PROTOCOL ..... reads: triaged proposals; writes: protocol{}.
11. GATE 2 ....... human pre-handoff approval per protocol (approve/reject/revise).
12. FUNDING FINDER reads: approved proposals (protocol + cost tiers);
                   writes: funding{} + outreach/funding-map.md (+ LOI
                   skeleton for the best-fit funder). Runs only after
                   Gate 2, once design and cost are known. Seed (Stage 0
                   pilot) and full-trial tiers matched separately.
                   Output enters the outreach packet only after Gate 4
                   review.
13. APPLICATION DRAFTER reads: approved proposals + funding map; writes:
                   outreach/<funder>-application-draft.md + an entry in
                   funding.application_drafts[]. Runs ONLY when the human
                   selects a funder. Prepares the draft in the funder's
                   required format; never submits, uploads, or contacts
                   the funder. Output enters the outreach packet only
                   after Gate 4 review.
14. LIAISON ...... reads: approved (+ funding map when present); writes:
                   digest/ (personal-digest mode: top-N by net EV,
                   default N=5) or handoff packets (institute mode —
                   future). Includes the funding map in the outreach
                   packet when one exists.
15. GATE 4 ....... human publication approval before anything goes public.
```

## Role separation

- Critic never sees generator's scratch reasoning — proposal record only.
- Verifier checks each claim against primary sources with mandatory
  provenance; it did not write the proposal. Independence + cited sources
  is the control — no blindness claim is made or needed.
- Ranker sees everything except reviews; writes scores only.
- No agent sees another agent's private notes; the blackboard record is the
  complete shared state.

## Language convention

- Agents recommend hypotheses be **advanced**, **investigated**, or **pursued** —
  never **funded** or **invested in**, unless the run brief explicitly puts real
  funding decisions in scope. The default assumption is that no money changes
  hands; "program cost" in the EV math is opportunity cost, not a bill.
- **ASCII-safe scientific notation.** Write isotope and unit notation in plain
  ASCII so it renders on any device: `89Zr` (not `⁸⁹Zr`), `[18F]` (not `[¹⁸F]`),
  `1x10^12` (not `1×10¹²`), `mg/m2` (not `mg/m²`). Unicode superscripts and
  subscripts do not render reliably on all screens.
- **Expand acronyms on first use.** The first time an acronym appears in any
  human-read report (digest, feedback report, protocol, review), write the full
  term followed by the acronym in parentheses — e.g. "non-human identity
  (NHI)", "short-lived token (SLT)". The acronym alone is fine thereafter.
  Never assume the reviewer knows an acronym, even a common one in the field.

## Status flow

draft -> screened -> criticized -> verified -> ranked -> triaged -> protocol
-> approved -> handed_off -> results_in. Terminal failures: closed_tier1,
closed_screen. Escalations: escalated (awaiting human).

**Ledger rule.** A transition into any terminal state (`results_in`,
`closed_*`) or a withdrawal/supersede is incomplete until the coordinator
fills the `outcome` field of that proposal's prediction-ledger entry
(confirmed / partial / refuted / abandoned / superseded + one-line evidence note).
The prediction was logged automatically at rank time; only the outcome needs
a human-attested closeout, and the workflow requires it.
