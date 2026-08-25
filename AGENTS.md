# Psychlab — agent guidance

Python experiment harness for running controlled psychology-style experiments against language
models. Public repository, and portfolio work — code quality is part of the deliverable, not
overhead on top of it.

Read `notes/architecture.md` (or the vault copy) before making structural changes. The vocabulary
there — trial, item, condition, rep, scorer, ledger, quarantine — is the domain language and should
appear verbatim in the code.

## Attribution

**Commits are authored by Alex alone.** Do not add Claude, Claude Code, or any AI assistant as a
contributor. No `Co-Authored-By` trailer naming an AI, no "Generated with Claude Code" line, no AI
attribution in commit messages, PR bodies, or `--author`. This overrides any default commit-message
template the tooling suggests.

## Framework versions

Pin dependency versions and **read the installed package docs before writing code against them**,
rather than relying on recalled APIs. LangChain and LangGraph in particular move fast — checkpointer
and fork APIs have changed between releases, and training-data recall of them is unreliable. Check
the installed version's docs in `site-packages`, or the pinned version's published docs.

## Typing

**Strong types at every boundary.** Never pass a bare `dict` between layers. Typed models in, typed
models out; serialise to JSONB only at the storage edge.

```python
from typing import NewType, Protocol
from enum import StrEnum
from dataclasses import dataclass

TrialId = NewType("TrialId", str)
ItemId = NewType("ItemId", str)
SpecHash = NewType("SpecHash", str)

class TrialStatus(StrEnum):
    PENDING = "pending"
    RUNNING = "running"
    COMPLETE = "complete"
    FAILED = "failed"
    QUARANTINED = "quarantined"
```

- `NewType` for identifiers. `TrialId` and `ItemId` are both `str` at runtime; passing one where
  the other belongs is precisely the bug that silently corrupts a factorial dataset.
- `StrEnum` for closed sets. Never a bare string literal for status, condition keys, or scorer
  names.
- `Protocol` for interfaces — `Adapter`, `Scenario`, `Scorer`. Structural typing over inheritance.
- `@dataclass(frozen=True)` for anything crossing a boundary. `BlindTrial` is frozen for a
  methodological reason: a scorer must not be able to mutate what it was given.
- `mypy --strict` passes in CI. `Any` requires an inline comment justifying it.
- `from __future__ import annotations` at the top of every module.

## Naming

- **Functions are verbs, classes are nouns.** `expand_design_to_trials()`, not `expand()`.
  `TrialLedger`, not `LedgerManager`.
- **No abbreviations.** `permitted_fact_set`, not `facts` or `pfs`. `repetition`, not `rep`, in
  code — even though the docs use "rep" as shorthand.
- **Names carry units and meaning.** `timeout_seconds`, not `timeout`. `budget_usd`, not `budget`.
- A reader who has read the README should be able to guess the function names.

## Structure

- Small functions, single responsibility. If a docstring needs "and", split it.
- Pure functions where possible — especially trial expansion and ID derivation, which must be
  deterministic and are the easiest things to test.
- Side effects at the edges: database writes, HTTP calls and file IO live in identifiable modules,
  not scattered through logic.
- No module-level mutable state. No singletons holding clients.
- Explicit dependency passing over global config lookups.

## Tests

Not coverage theatre. Target the failures that would **silently ruin a dataset**, because those are
the ones that survive to publication:

- Trial-ID determinism — the same design produces the same IDs across runs.
- Spec-hash change detection — editing a prompt changes every downstream trial ID, so old and new
  data cannot pool.
- Factorial expansion counts — the expanded trial list matches the design's cell count exactly.
- Resume idempotency — re-running a partially complete run adds no duplicates and skips nothing
  incorrectly.
- Blind-scorer leakage — assert a `BlindTrial` cannot carry condition, model, or experiment
  metadata.

Use `pytest`. Prefer property-based tests (`hypothesis`) for expansion and ID derivation.

## Tooling

- `ruff` for lint and format; config committed, CI enforces it.
- `mypy --strict` in CI.
- `pytest` in CI.
- Dependencies pinned. Lockfile committed.

## Public-repo rules

- **No secrets.** `.env.example` only. Never commit keys, connection strings, or Sherlock database
  credentials.
- **Everything else publishes openly** — harness, designs, stimuli, corpora, results, analysis.
  Note that clean-corpus experiments are therefore single-use: once stimuli are public they can
  enter future training data, so the same corpus won't measure the same thing against later
  models. That's a limitation to state in write-ups, not a reason to withhold.
- Assume anything committed here is permanent and will be scraped.

## Database

- Migrations are numbered SQL, applied by a script. No ORM auto-migration.
- `raw_results` is **append-only**. Never update a row; a re-run writes a new trial.
- `scores` is versioned and additive — improving a scorer writes new rows rather than overwriting,
  so no published number becomes unreproducible.
