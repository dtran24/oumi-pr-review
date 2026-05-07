# oumi-pr-review

A Claude Code skill that pre-empts the most-repeated maintainer feedback on PRs to [`oumi-ai/oumi`](https://github.com/oumi-ai/oumi).

## Why this exists

oumi has a small set of maintainers (`wizeng23`, `oelachqar`, `kaisopos`, `nikg7`, `taenin`, `jgreer013`) who together author roughly 90% of the substantive review feedback. A lot of that feedback is **mechanical and repeated**: same docstring style note, same exception-taxonomy suggestion, same "don't reference your fork" callout, same "use `pytest.raises`" reminder. CI and `github-code-quality[bot]` already catch lint and formatting; humans burn cycles re-typing the rest.

This skill encodes those repeated comments as a checklist an AI reviewer runs before a human does. The goal is not to replace human review — it's to make sure the human review starts from a clean baseline.

## How the skill was built

1. **Sampled review history.** Pulled the last 120 merged PRs plus the all-time top-comment-count PRs from `oumi-ai/oumi` via `gh`. Selected 40 PRs with the heaviest substantive review activity, spanning PR numbers 42 → 2421.
2. **Fetched comments.** For each sampled PR: inline review comments (`/pulls/N/comments`), top-level reviews (`/pulls/N/reviews`), and issue-style comments (`/issues/N/comments`), all paginated.
3. **Filtered noise.** Excluded bot output (`sentry`, `Copilot`, `github-actions`, `dependabot`, `github-code-quality`) and PR-author replies — left ~580 substantive reviewer comments.
4. **Categorized themes.** Keyword passes plus manual sampling of the residual bucket produced ranked feedback patterns. Themes were ordered by `(% of PRs hit) × (cost-per-catch)` — frequency alone isn't enough; rare-but-expensive items like missing Apache 2.0 attribution belong in the skill too.
5. **Distinguished human-vs-CI work.** Anything that ruff/black, import-sort, or `github-code-quality[bot]` already flag was dropped from the skill. The remaining items are the **semantic, taxonomic, and stylistic** issues humans repeatedly catch by hand.
6. **Wrote the skill.** Top-level workflow plus 17 prioritized checks (C1–C17) live in `oumi-pr-review/SKILL.md`. Deep-dive convention notes live in `references/conventions.md`. Verbatim maintainer quotes — for the moments when an author pushes back and you need to show the convention is real, not invented — live in `references/examples.md`.

## What the skill catches

The 17 checks, ranked by leverage:

- **C1** Personal-fork URLs in configs / docs / examples
- **C2** Google-style docstrings with descriptive verbs ("Gets…" not "Get…")
- **C3** `logger.warning()` instead of `warnings.warn()` / `print()`
- **C4** Reuse the typed `OumiConfigError` hierarchy; don't proliferate exception classes
- **C5** Magic literals → module constants or config params
- **C6** Return types + dataclass / pydantic over `dict[str, Any]` for known schemas
- **C7** Long `if` blocks → invert / early-return
- **C8** Helper extraction (long inline comments, 30+ line blocks, helper-class pile-up)
- **C9** Dead / commented-out code
- **C10** Tiny dataset slices (`[10:20]`, `[:5]`) in user-facing example configs
- **C11** Tokenizer / chat-template overrides on model families with built-in templates
- **C12** HuggingFace / TRL / vLLM code paste without Apache 2.0 attribution
- **C13** Test discipline — mock heavy deps, `pytest.raises`, shared fixtures, no lone test files
- **C14** Concept renames must sweep `docs/`, `configs/`, `recipes/`, `notebooks/`
- **C15** Mutating an input arg as a side effect
- **C16** Repo-aware naming (file naming, vocabulary, descriptive verbs)
- **C17** Actionable error messages and louder warnings

## How to use it

Install by copying `oumi-pr-review/` into your Claude Code skills directory (typically `~/.claude/skills/`). Then trigger via any of:

- a PR URL on `oumi-ai/oumi`
- "review my changes" while working in a clone of `oumi-ai/oumi`
- "self-review before pushing"
- "what would maintainers say"
- "oumi review"

The skill walks the diff, runs the 17 checks, and produces a report with **Blocking / Recommended / Nits / Verified clean** sections. Every finding cites `file:line` and the check ID (C1–C17) so the author can look up the convention.

## Repository layout

```
oumi-pr-review/
├── README.md                    (this file)
└── oumi-pr-review/              (the skill itself)
    ├── SKILL.md                 (workflow + the 17 checks)
    └── references/
        ├── conventions.md       (deep-dive cheat sheet)
        └── examples.md          (verbatim maintainer quotes per check)
```

## Maintenance

The skill reflects review patterns as of the sampling date. As maintainer preferences evolve — new conventions, retired ones, new typed exceptions, etc. — re-run the analysis on a fresh batch of recent PRs and update the affected check(s) and quotes. The methodology in [How the skill was built](#how-the-skill-was-built) is reproducible end-to-end with `gh` and a few greps.
