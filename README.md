# Winnow Institute

*An AI research institute that takes nobody's word for it.*

Winnow Institute is an open, field-agnostic engine for **multi-agent scientific
discovery**: a team
of AI agents that generates research hypotheses, red-teams them against the
literature, independently verifies their claims against primary sources,
ranks them by expected value, and
drafts testable protocols — with a human reviewer holding every gate.

It was built by Jonathan Copeland, a computer scientist, as a general
scientific-discovery engine; its first field pack targets **cancer drug
repurposing**, because that is where the need — and the potential good — is
most urgent. A second pack covers **cyber-defense technology scouting**.

## Quick start

1. **Get Muse.** Download the Muse app on your phone, or open
   [muse.ai](https://muse.ai) in a browser — the web version is what most
   researchers will use. There is no manual upload for skills in the app or
   on the web; installation is agent-mediated — your Muse does it for you.
2. **Paste this prompt into your Muse:**

   ```
   Please install the Winnow Institute discovery-agents skill from https://github.com/Compguy321/Winnow-Institute — fetch the skills/discovery-agents/ folder from that repository, place it in my workspace's skills folder, and confirm when it's installed. Then run the discovery-agents pipeline for me: either start a discovery cycle in a research area I name, or take an idea I give you and evaluate it claim by claim — red-team it, verify its claims against primary sources with citations, and rank it by expected value with the arithmetic shown. Keep me as the human gate throughout: stop at each gate for my approval, and never publish, send, or hand anything off on my behalf without my explicit say-so.
   ```

3. **Run it.** Ask Muse to start a discovery cycle in your research area,
   or to score an idea of yours. You hold every gate — nothing is published
   or sent without your approval.

Not on Muse? The same install prompt also works on **ChatGPT** — tested in
December 2026 on Tern, in the ChatGPT app, where the install prompt worked.
It should work on other agentic AI platforms too, as long as the agent has
a workspace, file access, and the ability to spawn sub-agents — those are
the three things the engine needs. Other routes (any capable agent, or the
engine as a design reference) are covered under **How to use it**, below.

## How it works

Twelve roles, one append-only blackboard, strict role separation (each agent works
from its brief and the record sections its job needs), and four human gates:

| Stage | Role | Job |
|---|---|---|
| Intake | Idea structuring | Turns a plain-language hypothesis into a structured, scorable proposal (score-my-idea mode) |
| Scout | Literature scout | Builds the dossier the pipeline reasons from |
| Generator | Hypothesis generator | Proposes testable hypotheses from the dossier |
| Screener | Safety + knockout screen | Kills unsafe or clearly-dead ideas cheaply |
| Critic | Red team | Attacks each hypothesis with cited evidence |
| Verifier | Independent fact-checker | Checks every atomic claim against primary sources, with cited provenance for every verdict |
| Ranker | Scorer | Knockout gates, then net expected value — estimated in field-native units, ranked in QALY-equivalents |
| Protocol Writer | Experimentalist | Turns survivors into falsifiable protocols |
| Funding Finder | Funding mapper | Maps funding sources for an approved proposal — pilot and full-trial tiers separately, with honest fit and misfit, deadlines, and a draft LOI skeleton for the best fit |
| Application Drafter | Grant draft preparer | Prepares a full application draft for a funder the human selects, in the funder's format — and never submits, uploads, or contacts the funder |
| Liaison | Delivery | Digests and handoff packets |
| Coordinator | Orchestrator | Runs the pipeline, enforces contracts, brings human gates |

Surviving hypotheses are scored by **net expected value**:

```
Net EV = P(success) × Value(good) − P(harm) × Severity(harm) − program cost
```

denominated in QALY-equivalents, where `P(success) = P(mechanism real) ×
P(decisive test)`. Every protocol carries **pre-registered falsification
criteria**: the exact result that would kill the hypothesis.

Safety is two-tier: categorical exclusions (WMD enablement, information
hazards, non-consensual human experiments, uncontained self-replicating
agents) close a proposal immediately; negative net EV is an automatic nogo.

## What's new in v1.1.0 (December 2026)

Two new roles close the gap between an approved protocol and a funded trial —
funding was the binding constraint in our first live runs:

- **Funding Finder** (new stage, after Gate 2): for an approved proposal, maps
  funding sources for the pilot and full-trial tiers separately, with honest
  fit *and* misfit, deadlines checked against live primary sources, and the
  institutional-PI problem stated outright. It also drafts an LOI skeleton for
  the best-fit funder. It maps money; it does not create it, and it never
  contacts a funder.
- **Application Drafter** (new stage, after the Funding Finder): prepares a
  complete application draft — letter of intent or full application — for any
  funder the human selects, in that funder's required format, with every figure
  traced to the approved record and everything only a PI and institution can
  supply flagged, never invented. It prepares; it never applies. Nothing it
  produces leaves the workspace without the human's Gate 4 approval.

The pipeline is now 15 stages with 12 roles. Both roles were exercised on a
real approved proposal (a COPD trial) before release.

## Backtest-01 (first validation)

To test whether the engine can find anything real, it was run with knowledge
cut off at December 31, 2009, against two held-out targets from the
pre-2010 literature: aspirin's colorectal-cancer prevention benefit and
itraconazole's anticancer activity. Of 10 generated hypotheses, an independent
verifier checked 44 atomic claims (43 supported, 1 contradicted, 0 untested).
Aspirin was rediscovered at **rank #1** (net EV 297,400 QALY-equivalents);
itraconazole was a partial hit at rank #8 with the wrong mechanism. One cycle,
two targets — encouraging, not conclusive.

## Honesty box

This is a **research prototype**, not a validated platform:
- One backtest cycle and one live run; the probabilities are **uncalibrated**.
- Every hypothesis the engine produces is **untested** — it needs real-world
  experimental verification by real laboratories. The engine is the brain;
  it has no hands.
- Treat scores as decision-support, not verdicts. The human reviewer is the
  decision-maker at every gate, by design.

## How to use it

**Option A — with the Muse skill (recommended).** Ask your Muse:
*"Install the discovery-agents skill from this repository."* There is no
manual upload in the Muse app or on muse.ai — installation is
agent-mediated: your Muse places the `skills/discovery-agents/` folder
into your workspace's skills folder for you. Then ask Muse to run a
discovery cycle or score your idea. The skill carries the full engine.
(The copy-paste prompt in **Quick start** at the top of this README does
exactly this.)

**Option B — with any capable agent.** Hand this repository to an AI agent
that can spawn subagents, browse the literature, and write files. The
install prompt in **Quick start** has been tested on ChatGPT (Tern, in the
ChatGPT app, December 2026) and worked there; other agentic platforms with
a workspace, file access, and sub-agents should work the same way. Start it at
`engine/pipeline.md` for batch discovery or
`engine/pipeline-score-my-idea.md` to score a single hypothesis, then follow
the role briefs in `engine/roles/`. The blackboard schema is in
`engine/blackboard-schema.md`.

**Option C — as a design reference.** Use the ideas: independent verification
with mandatory provenance,
pre-registered falsification, EV ranking, human gates. They port to any
serious research-evaluation workflow.

Field packs live in `packs/`; the engine itself (`engine/`) is field-agnostic.
`packs/cancer-repurposing/` defines the scout sources, evidence standards, and
protocol templates for repurposing approved drugs against cancer;
`packs/cyber-defense/` does the same for defensive cybersecurity technologies,
with a hard defensive-only safety boundary. Write your own pack for your field.

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, improve it. If you build on
this, a citation or a note back would be appreciated but is not required.

## Support

This project is free and open because the mission — curing cancer and
advancing science — matters more than commercial potential. If it helped you
and you'd like to show appreciation, donations are welcome via PayPal to
**jonathan.l.copeland@gmail.com**. Every contribution goes toward continuing
this work.
