# evals/

The builder's own eval suite, testing `inq-skill-builder` itself across four scenarios (greenfield chat, repo artifact scan with PII redaction trap, thin one-line fast lane, and mid-session formalization) plus a 20-query trigger set (`trigger-set.json`).

**Schema note:** `evals.json` follows the format in `skill/references/schemas.md`, except `evals/` sits beside `skill/` rather than inside it so test fixtures are excluded from the distributable package. Fixture paths in `evals.json` are therefore relative to the **repository root** (e.g. `evals/fixtures/eval-2-research-ops/...`).

## Grading notes

- **Delivered artifact:** A versioned package exists in the run outputs and, for plain-chat scenarios, the transcript does not ask the user to run terminal commands.
- **Playback gate:** The transcript contains a plain-language summary of the frame followed by a user turn engaging with it before the skill is written.
- **Question budget:** Count interrogative sentences directed at the user per assistant turn.
