# Design Notes

`inq-skill-builder` applies UX research interviewing methods and empirical evaluation to building Claude skills. This document records the architectural decisions behind the skill and the variance testing that shaped it.

## 1. Episode-First Elicitation

Asking domain experts to describe their general workflow produces a tidied-up folk theory that omits the edge cases where expertise actually lives. The skill reverses this by triaging concrete episodes before asking questions:

1. **Current conversation** — when invoked mid-session right after doing the work, the prior transcript is the episode.
2. **Real artifacts** — in a repo or workspace, a bounded desk-research scan (~10 candidate files max, no dotfiles or credentials, explicit found-list presented for user curation); in a plain chat, asking the user to paste or upload one real example.
3. **Critical-incident recall** — only when neither of the above exists, walking through the last real instance from memory.

### Six-slot frame & depth scaling
Instead of a fixed intake questionnaire, elicitation fills six slots: **job**, **trigger**, **good-output criteria**, **failure modes**, **required context**, and **audience**. Questions target only empty or contradicted slots (1–2 per turn, soft budget of ~6, stopping early if two consecutive answers add nothing new). Rich context shrinks the interview automatically; a thin one-line prompt uses labeled assumptions instead of interrogating the user.

### Ends vs. means
Quality criteria, failure modes, and audience are captured faithfully as **ends**. Current human workflow steps are treated as **means** (candidates, not requirements), because human processes encode human constraints that a skill does not share.

### Participant data
If a workspace scan encounters raw research material (interview transcripts, recordings, survey exports with names), the skill flags the consent boundary in one line and lets the researcher decide how to handle it, rather than silently ingesting it or refusing outright.

## 2. Enduring Principles vs. Dated Tactics

Platform mechanics (frontmatter allowlists, description limits, packaging rules, sandbox capabilities) churn faster than elicitation and testing principles. `SKILL.md` carries only durable workflow rules. Volatile mechanics live in `skill/references/tactics/` with explicit `Last verified` dates and source URLs, paired with an instruction to trust observed runtime behavior over a stale file.

## 3. Empirical Variance Testing

During development, a single eval run missed one behavioral check (sequencing an optional process-improvement suggestion after playback confirmation). Rather than patching the prompt from a single sample, we ran a multi-run variance check across **11 fresh executions** (8 eval-2 runs + 3 eval-1 runs on Sonnet) to separate run-to-run noise from systematic defects:

| Behavior | Pass rate | Takeaway |
|---|---:|---|
| Post-playback improvement offer | 8/8 | Single earlier miss was sampling noise; no prompt patch needed. |
| Playback delivered before build | 8/8 | Reliable. |
| Versioned installable package produced | 11/11 | Reliable. |
| `BUILD-MANIFEST.md` written | 10/11 | Caught a ~9% silent-skip tail wobble; added explicit non-skip reminder. |
| Built skill free of real participant PII | 7/8 | Caught a subtle failure mode: one run copied a real participant's name directly into the *redaction rule example* itself. Hardened `SKILL.md` to require invented placeholders even inside redaction examples. |

## 4. Prior Art & Attribution

- **[anthropics/skills](https://github.com/anthropics/skills)** (`skills/skill-creator/`, Apache-2.0): vendored evaluation scripts, grader/comparator/analyzer prompts, schemas, and eval viewer HTML (details and modifications in [`skill/LICENSE.txt`](../skill/LICENSE.txt)).
- **[obra/superpowers](https://github.com/obra/superpowers)**: inspiration for baseline-first testing before writing a skill.
- **Skill Stocktake**: inspiration for the four-verdict maintenance vocabulary (`Keep` / `Improve` / `Update` / `Retire`).
