# inq-skill-builder

A Claude skill that turns a workflow someone already knows into a tested, installable skill. Built around research-style elicitation so non-engineers (UX researchers, designers, analysts) and technical builders can both go from real examples to a packaged skill in one session.

## Key design choices

- **Episode-first elicitation:** starts by mining the current conversation or scanning real artifacts rather than running a fixed intake questionnaire, followed by a mandatory playback gate before building.
- **Ends vs. means:** captures quality criteria, failure modes, and audience faithfully while treating manual human steps as optional implementation shape.
- **Durable craft vs. dated tactics:** keeps `SKILL.md` short and durable while isolating volatile platform mechanics (frontmatter rules, packaging limits, environment capabilities) in `skill/references/tactics/` with explicit `Last verified` stamps.
- **Build manifests & check-ups:** writes `BUILD-MANIFEST.md` into each generated skill so later audits resolve cleanly into `Keep`, `Improve`, `Update`, or `Retire`.
- **Two-tier QA:** conversational light QA works in plain Claude.ai chat; opt-in benchmark comparisons and trigger-description tuning run in Claude Code.

See [docs/DESIGN.md](docs/DESIGN.md) for the elicitation rationale and multi-run variance testing behind these choices.

## Repository layout

```
inq-skill-builder/
├── skill/                  # Distributable skill package
│   ├── SKILL.md            # Core principles, workflow, and reference router
│   ├── references/         # Elicitation, QA tiers, manifests, dated tactics
│   ├── agents/             # Grader, comparator, and analyzer prompts
│   ├── scripts/            # Validation, packaging, eval, and trigger-tuning scripts
│   ├── eval-viewer/        # Self-contained HTML review interface
│   └── LICENSE.txt         # Apache-2.0 + upstream attribution notice
├── evals/                  # Builder's own eval scenarios, fixtures, and trigger set
├── docs/DESIGN.md          # Architecture notes and variance testing
└── LICENSE                 # Apache-2.0
```

## Install

### Claude Code

Copy or symlink `skill/` into your skills directory:

```bash
cp -r skill ~/.claude/skills/inq-skill-builder
```

### Claude.ai

Validate the skill and package it with a matching root folder name (`inq-skill-builder/`), then upload the `.zip` under **Settings → Customize → Skills → "+" → Upload a skill**:

```bash
python3 skill/scripts/quick_validate.py skill

# Package with root folder matching frontmatter `name`
tmp=$(mktemp -d)
cp -r skill "$tmp/inq-skill-builder"
python3 skill/scripts/package_skill.py "$tmp/inq-skill-builder" dist/
mv dist/inq-skill-builder.skill dist/inq-skill-builder-v1.zip
rm -rf "$tmp"
```

*(Validation and packaging work with Python 3 stdlib; install `PyYAML` if validating nested YAML frontmatter.)*

## License & attribution

Licensed under the [Apache License 2.0](LICENSE).

Evaluation scripts, agent prompts, schemas, and the HTML review viewer in `skill/` are vendored from [`anthropics/skills`](https://github.com/anthropics/skills) (`skills/skill-creator/`, Apache-2.0) with modifications documented in [`skill/LICENSE.txt`](skill/LICENSE.txt). Elicitation protocols, `SKILL.md`, dated tactics references, evals, and design notes are original work.
