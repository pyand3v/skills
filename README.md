# Skills

My collection of codex-first skills.

## Install

Install selected skills with the Skills CLI. Pick your poison:

```bash
# pnpm
pnpm dlx skills@latest add pyand3v/skills

# Bun
bunx skills@latest add pyand3v/skills

# npm
npx skills@latest add pyand3v/skills
```

## Usage

Use `/ask` (or `$ask`, depending on your client) as the single learning entry point. It routes to specialist skills when useful, keeps implementation with the learner, and includes relevant references. Use `/search` (or `$search`) independently to discover sources with concise, page-grounded summaries. Install the relevant specialist skills alongside `ask` for full workflow support; direct invocation remains available, and missing specialists fall back to lightweight guidance.

## Included skills

| Skill                                                                    | Purpose                                                                                        |
| ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| [`versioning`](skills/engineering/versioning/SKILL.md)                   | Inspect Git safely and only stage or commit when explicitly asked.                             |
| [`codebase-onboarding`](skills/engineering/codebase-onboarding/SKILL.md) | Map an unfamiliar codebase through architecture and feature notes.                             |
| [`tdd`](skills/engineering/tdd/SKILL.md)                                 | Build software through focused test-driven, red-green-refactor cycles.                         |
| [`grill-me`](skills/productivity/grill-me/SKILL.md)                      | Stress-test a plan or decision through question rounds.                                        |
| [`ask`](skills/learning/ask/SKILL.md) | General learning entry point with automatic routing, hints, and references. |
| [`teach`](skills/learning/teach/SKILL.md)                                | Generic skill made for learning through stateful lessons, practice, and evidence.              |
| [`teach-dev`](skills/learning/teach-dev/SKILL.md)                        | Specialized overlay of the `teach` skill made for learning software engineering topics.        |
| [`teach-math`](skills/learning/teach-math/SKILL.md)                      | Specialized overlay of the `teach` skill made for learning mathematical and logical reasoning. |
| [`learn-from-docs`](skills/learning/learn-from-docs/SKILL.md)            | Study supplied sources through guided notes and practice.                                      |
| [`socratic-tutor`](skills/learning/socratic-tutor/SKILL.md)              | Learn through adaptive, question-led dialogue and demonstrated insight.                       |
| [`explain-back`](skills/learning/explain-back/SKILL.md)                  | Test understanding through learner explanations and feedback.                                  |
| [`practice-recall`](skills/learning/practice-recall/SKILL.md)            | Strengthen learning through short retrieval-practice rounds.                                   |
| [`learn-by-building`](skills/learning/learn-by-building/SKILL.md)        | Learn through small project increments with observable verification.                           |
| [`search`](skills/productivity/search/SKILL.md) | Ranked source discovery with linked titles and page-grounded summaries. |
| [`to-questionnaire`](skills/productivity/to-questionnaire/SKILL.md)      | Turn unanswered decisions into a questionnaire for the person who holds the needed context.    |

## Contributing

Refer to [CONTRIBUTING.md](CONTRIBUTING.md)

## Thanks

Thanks to [Matt Pocock](https://github.com/mattpocock) for inspiration and the productivity skills included in this collection.
