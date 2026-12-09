# H05-Continuous-Improvement

## Purpose

H05-Continuous-Improvement is AI Media Holding's real home for "sürekli
iyileştirme" (continuous improvement / learning loop) — the layer that
records what was tried, what the Founder decided, what the real
resulting outcome was, and feeds that back into future recommendations
across H02/H02FIN/H02C/H03/H04.

**2026-09-24 correction (Founder decision):** two earlier holding-wide
inventory documents mislabeled H05 as "Skill-Registry" (a reusable-skill
support layer) — `07_OPEN_DECISIONS_BACKLOG.md` and
`20_HOLDING_WIDE_GITHUB_SKILLS_AND_TOOLS_PREINSTALLATION_AUDIT_2026-08-02.md`,
both under `H00-AI-Media-Holding/`. Those records are historical and are
NOT corrected in place (append-only discipline) — this file is the
current, authoritative statement of what H05 actually is.

H05 does **not** own or duplicate the real mechanisms below — it
indexes them, in their own real locations, so "sürekli iyileştirme" has
one findable home instead of being scattered with no cross-reference.
See `docs/active/H05_CONTINUOUS_IMPROVEMENT_MECHANISM_MAP_v001.md`
(K04-prepared) for the full, current map.

## Real mechanisms indexed here (not moved, not forked)

1. **H02 Performance Intelligence Learning Loop** — real, tested code.
   `H00-AI-Media-Holding/installation/unified-agent-installation/67_h02_performance_intelligence_learning_loop/2026-08-19_RC1/60_learning_loop`
2. **PRG&BPR lesson-feedback queue** — armed, real daily Telegram
   reminder for unresolved lesson suggestions.
   `PRG-BPR-Personal-Agent/tools/lesson_feedback/`
3. **cmo_strategy** — H04's real recommendation/decision engine, its own
   armed daily cron (fixed 2026-09-24).
   `H04-Social-Media-Operations/cmo_strategy/`
4. **H00 Revenue, Growth & Continuous Improvement Loop** — 2026-09-07
   design document, DESIGN ONLY, not yet built.
   `H00-AI-Media-Holding/prgbpr_fork/K01_bpr/H00_REVENUE_GROWTH_CONTINUOUS_IMPROVEMENT_LOOP_D1_v001.md`
5. **Improvement Proposal Ledger** — real, tested code (2026-09-28,
   H11 operating-rhythm loop K01 Aşama 2). Deliberately placed under H07
   (Measurement System), not here, so H05's own "index-only, does not
   own a mechanism" rule (above) stays intact — Founder decision,
   2026-09-28, AskUserQuestion.
   `H07-Measurement-System/prgbpr_fork/K03_controlled_delivery/improvement_proposal_ledger.py`

## PRG&BPR Reference (same model as H11/H12, Founder decision 2026-08-18)

K00–K08 role/gate/SDLC-evidence model — see PRG&BPR Standard v1.0
(`~/Desktop/PRG-BPR-Personal-Agent/00_STANDARD/CANONICAL_STANDARD_v1.0.md`,
pinned to v1.0, not PRG&BPR's live/current state). **Reference-only —
zero copy, zero authority transfer.** No K00-K08 file is copied into
this repo; this repo's own governance chain is unaffected.

**Fork location:** `prgbpr_fork/` — scaffold only (K00/K06/K07
mandatory-trio placeholders, K01-K05 `NOT_ACTIVATED`).

## Directory Structure

```
H05-Continuous-Improvement/
├── docs/active/   # The living mechanism map (K04-prepared) + AS-IS records
├── docs/reference # Superseded/historical inventory pointers
├── prompts/       # Continuous-improvement prompts, review prompts
├── assets/        # Diagrams, references, and visual support
├── exports/       # Finalized continuous-improvement outputs
└── archive/       # Old or superseded versions
```

## Rules for Claude

- Do not move, fork, or duplicate the 4 real mechanisms listed above —
  index them in place. Moving a working, armed mechanism risks breaking
  it; this folder is a map, not a new home.
- Do not redesign AI Media Holding.
- Do not create files outside this folder (except updating the real
  mechanisms' own files when actually fixing them, same as any other
  unit).
- Final-form documentation here is prepared by K04 (project convention,
  PRG&BPR CLAUDE.md's own documentation methodology principle), not
  written ad hoc.

## Holding Context

| Unit | Role |
|------|------|
| H02  | Active execution priority, first income engine |
| H04  | Social media + cmo_strategy (feeds H05) |
| H05  | Continuous improvement / learning loop layer (this folder) |
| H07  | Measurement system (feeds H05's KPI/evidence side) |
