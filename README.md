# Psychlab

An experiment harness for running controlled psychology-style experiments against language models.

Classic paradigms from psychology — false belief, conformity, anchoring, diffusion of responsibility
— adapted into properly controlled experiments on LLMs, with the statistical machinery to make the
results mean something. This repository is the harness, the pre-registered designs, and the analysis.

**Stage:** design frozen for experiment 01. No collection yet.

## Why this exists

Most published "we ran a psychology experiment on an LLM" work shares a few avoidable weaknesses:
canonical textbook prompts a model can recognise from its training data, single-run numbers reported
without variance, item clustering ignored, and no check on whether the model simply memorised the
stimulus. This project tries to do it properly and to show its working.

## Method

- **Between-subjects by default.** Every trial is an independent, fresh-context call. A model never
  sees two conditions in one context.
- **Contamination is measured, not assumed.** Memorisation is probed per model × stimulus before
  any condition runs, and used as a continuous predictor.
- **Blind scoring.** Scorers receive a `BlindTrial` that structurally cannot carry condition labels;
  condition is joined back on afterwards, in analysis.
- **Immutable raw results.** Collection and scoring are separate programs, so scorers can be
  improved and re-run without re-spending on model calls.
- **Pre-registration.** Designs are frozen by pull request before any data is collected. Post-hoc
  analyses are labelled exploratory.

## Documentation

| Document | What it is |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | Harness design — layers, trial ledger, storage schema, blind scoring, where a graph framework does and doesn't belong |
| [`docs/analysis-standards.md`](docs/analysis-standards.md) | Statistical best-practice evidence base, with a standing pre-publication checklist. Binding on every experiment. |
| [`docs/experiments/`](docs/experiments/) | One methodology per experiment. Frozen before collection. |
| [`AGENTS.md`](AGENTS.md) | Conventions for anyone — human or agent — writing code here |

## Experiments

| # | Question | Status |
|---|---|---|
| [01](docs/experiments/01-false-belief-methodology.md) | Can a model track what a character knows, or is it recalling a story it memorised? | Design frozen |

Experiment 01 runs against a [theory-of-mind knowledge graph over the Sherlock Holmes
canon](https://github.com/alexvarden/crane-ai), which supplies ground truth for free: the graph
knows exactly which facts a character is entitled to at a given point in a story, so leak detection
is deterministic rather than judged.

## A note on published stimuli

Everything here is public, including stimuli and corpora. That makes any experiment relying on
uncontaminated stimuli **single-use** — once published, the material can enter future training data,
so re-running the same corpus against later models will not measure the same thing. This is stated
as a limitation in each write-up rather than worked around.

## Status

Design-stage. The harness is not built yet; the documents are the current artefact. Follow the
experiment table above for progress.

## Licence

MIT — see [`LICENSE`](LICENSE).
