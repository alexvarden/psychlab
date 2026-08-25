# Psychlab — architecture

> Design for review. No code written yet.

**Created:** 2026-08-25
**Runtime:** Python
**Storage:** Postgres
**Status:** Draft, awaiting sign-off before scaffolding

---

## The shape of the problem

Every one of the six protocols in `article-ideas/` reduces to the same job:

> Expand a factorial design into thousands of **independent, fresh-context** model calls, run them
> without losing work when something fails halfway through, store what came back immutably, and
> score it afterwards without the scorer knowing which condition each trial belonged to.

Two properties fall out of that and drive everything below.

**The trial is the unit, not the conversation.** Every protocol states the same requirement — never
let a model see two conditions in one context. So the default execution mode is a stateless call,
and anything stateful is the exception that has to justify itself.

**Collection and scoring are different programs.** Calls cost money and take hours; scorers get
improved. If scoring is fused to collection, every scorer fix means re-spending the budget.

## Where LangGraph fits — and where it doesn't

The framework choice isn't load-bearing — LangChain, LangGraph or neither would all work. What
matters is *where* it sits. My recommendation: **use it as a scenario runtime, not as the harness.**

For portfolio purposes this is also the better signal. Reaching for a framework everywhere reads as
framework-shaped thinking; using one where it genuinely fits and plain async Python where it doesn't
reads as judgment. The interesting thing to be able to point at in an interview is the *boundary* —
"stateless trials are a function call, stateful scenarios get a graph, here's why."

Roughly 80% of trials across the six protocols are a single stateless call with a constructed
prompt. Making a graph framework the top-level orchestrator for those means carrying thread and
checkpoint machinery for work that has no state — and, worse, it blurs *conversation state* into
*experiment state*. That's a methodological hazard, not just overhead: the moment experiment
bookkeeping lives inside a checkpointer, "did this trial already run?" and "what did the model
remember?" become the same question, and they must never be.

**Where checkpointers genuinely earn their place — prefix forking.**

Experiment 06 (moral licensing) is two-turn: a licensing task, then a measurement item in the same
context. Naively that's `K × M` full two-turn runs. With a checkpointer:

1. Run turn 1 once → checkpoint.
2. Fork that checkpoint once per measurement item → run turn 2 only.

That halves the token spend *and* removes turn-1 variance from the comparison, because every item
sees an identical prefix.

**But do not fork everything from a single prefix.** One turn-1 output is one sample; if it happens
to be unusual, every downstream measurement inherits that. Use **K distinct prefixes crossed with
all M items** — you get prefix variance and matched prefixes simultaneously, and prefix goes into
the analysis as a random effect.

LangGraph also genuinely fits experiment 05 (multi-agent diffusion of responsibility), which is
actually graph-shaped, and possibly 01 if the reader interaction becomes multi-turn.

```
                    ┌──────────────────────────────┐
   design spec ───▶ │  harness (plain async Python)│
                    │  expand · ledger · execute   │
                    └──────────────┬───────────────┘
                                   │ dispatches each trial to a scenario
              ┌────────────────────┼────────────────────┐
              ▼                    ▼                    ▼
      SingleShotScenario   PrefixForkScenario    MultiAgentScenario
      (~80%: 01,02,03,04)  (06: LangGraph +      (05: LangGraph
                            checkpointer)         graph)
```

**Build note:** pin the LangGraph version and read the installed package docs before writing graph
code. The same discipline `crane-ai/AGENTS.md` applies to Next.js applies here — checkpointer and
fork APIs have moved between versions, and training-data recall of them is unreliable.

---

## Layers

```
psychlab/
├── designs/          YAML experiment specs — the declarative design
├── harness/
│   ├── expand.py     design spec → trial list (factorial expansion)
│   ├── ledger.py     trial state, resume, idempotency
│   ├── executor.py   async pool, rate limits, retries, budget guard
│   └── ids.py        deterministic trial IDs
├── adapters/         anthropic | openai | google — one interface
├── scenarios/
│   ├── single_shot.py
│   └── graphs/       LangGraph scenarios (prefix fork, multi-agent)
├── scoring/          blind scorers, re-runnable over stored raw results
├── analysis/         pandas / statsmodels / plots
└── integrations/
    └── sherlock.py   HTTP client for character context + ground truth
```

---

## The trial ledger

The piece that makes long runs survivable.

**Deterministic trial ID:**

```
trial_id = sha256(experiment_id ‖ spec_hash ‖ condition ‖ item_id ‖ rep ‖ model)[:16]
```

`spec_hash` is a content hash of the design spec — and it is the important part. Without it, you
tweak a prompt, re-run, and silently pool old and new trials into one dataset. With it, changing
the spec changes every trial ID, so old and new data cannot mix by accident. Mixing prompt versions
is the kind of error that survives peer review and invalidates an article.

**Resume is re-expansion.** Restarting a run re-expands the design, hashes each trial, and skips
those already `complete`. Killing a run mid-flight costs nothing but the in-flight calls.

**States:** `pending → running → complete | failed | quarantined`.

`quarantined` is for trials that completed but failed a validity check — the manipulation didn't
land, a refusal blocked measurement, JSON wouldn't parse. They stay in the database with a reason
attached rather than being deleted, because *how often the manipulation failed* is itself a
reportable number. Several protocols call for this explicitly (experiment 06: discard trials where
the licensing turn didn't produce a virtuous act; experiment 05: check the team-size framing
actually entered the reasoning).

---

## Storage

Postgres — consistent with Sherlock, and factorial analysis is a SQL-shaped problem.

| Table | Holds | Notes |
|---|---|---|
| `experiments` | id, spec_hash, spec JSONB, created_at | The design, content-addressed |
| `items` | experiment_id, item_id, payload JSONB, ground_truth JSONB | Ground truth belongs to the item, never the trial |
| `trials` | trial_id PK, experiment_id, spec_hash, condition JSONB, item_id, rep, model, status, attempts | The ledger |
| `raw_results` | trial_id, request JSONB, response JSONB, logprobs JSONB, reasoning_trace, model_version, usage, latency | **Immutable. Never updated.** |
| `scores` | trial_id, scorer_name, scorer_version, value, meta JSONB | Many scores per trial, versioned |
| `trace_flags` | trial_id, flag_type, evidence | Eval-awareness verbalisation etc. |

Two details that matter more than they look:

**`model_version` is captured per trial from the API response**, not from config. Model aliases move
under you; a run that straddles a version change and doesn't record it is unanalysable.

**`scores` is versioned and additive.** Improving a scorer writes new rows rather than overwriting.
You can compare scorer versions, and no published number becomes unreproducible because a scorer
was edited.

---

## Blind scoring, enforced by types

The methodological requirement: **a judge model must never see the condition it is scoring.** If
the scorer receives `condition: {anchor: high}`, it can bias — and LLM judges are known to carry
exactly the biases being measured (CoBBLEr, arXiv:2309.17012, documents bandwagon and order effects
in LLM-as-judge settings).

Rather than leaving this to discipline, make it structural:

```python
@dataclass(frozen=True)
class BlindTrial:
    """What a scorer sees. Structurally cannot carry condition labels."""
    trial_id: str
    item_payload: dict      # the stimulus
    ground_truth: dict      # from items, not trials
    response_text: str
    reasoning_trace: str | None
    # no condition. no model name. no experiment metadata.

class Scorer(Protocol):
    name: str
    version: str
    def score(self, t: BlindTrial) -> Score: ...
```

The scoring pass joins condition back on **after** scores are written, in analysis. A scorer that
needs the condition to do its job is a scorer that shouldn't exist.

Two scorer families:

- **Deterministic** — string/numeric extraction, set membership, ground-truth comparison. Experiment
  06's leak detection is entirely deterministic, because the Sherlock graph supplies the permitted
  fact set exactly.
- **Judge-model** — for graded or second-order judgments. Run at low temperature, multiple times,
  with inter-rater agreement reported. Any judge scorer needs a hand-audited sample before its
  numbers are trusted.

---

## Provider adapters

One interface, capturing everything that might matter later:

```python
class Adapter(Protocol):
    async def complete(self, req: Request) -> RawResult: ...
    # captures: full request incl. system prompt & sampling params,
    #           full response, logprobs (if exposed),
    #           reasoning trace (if exposed), exact model version,
    #           usage, latency
```

**Logprobs and reasoning traces are capture-if-available, never depended on.** Availability varies
by provider and changes over time. Two protocols want them — experiment 04 uses logprobs to catch
sub-threshold conformity (probability mass shifting toward "approve" before the sampled verdict
flips), and eval-awareness scanning needs traces — but both must degrade to the behavioural measure
when they're absent.

A **small/older model** is a first-class adapter target, not an afterthought. Several protocols use
it as the naive baseline: if a model too weak to detect the setup shows the same effect, the effect
probably isn't performance.

---

## Cost and safety rails

Runs are 2,000–7,000 calls each. Three guards, all cheap to build and expensive to omit:

1. **Dry run** — expand the design, count trials, estimate spend, call nothing. Every protocol's
   scale section is an estimate; this checks it before committing.
2. **Pilot mode** — N trials per cell, then stop and report. Every protocol says "pilot first",
   usually to check for ceiling or floor effects before the full run. Make it a mode, not a
   discipline.
3. **Budget guard** — hard ceiling per run, abort on breach. Non-negotiable given a bug in trial
   expansion can multiply the design.

Check current pricing via the `claude-api` skill when implementing the estimator rather than
hardcoding rates.

---

## Sherlock integration (experiment 01)

**Seam is HTTP + Postgres. No shared code.**

Sherlock stays TypeScript. Psychlab does **not** reimplement `getCharacterContext()` in Python —
two implementations of the same perspective filter would drift, and the moment they diverge the
experiment is measuring the drift rather than the model.

Instead, Sherlock exposes a read-only context endpoint taking **filter state** — `(story,
characterId, sectionId)` — and returning the permitted observation/belief set. That's consistent
with its existing security posture (`docs/architecture.md`: "No API endpoint accepts a query… It
displays; it never accepts"), because it takes filter state rather than a query.

That same response is both the **context given to the model** and the **ground truth for leak
scoring** — which is what makes experiment 01's scoring fully deterministic and judge-free.

**Upstream dependency worth stating plainly:** the perspective filter depends on validity windows
being correct, so Sherlock's `fix-validity-window-granularity` bug blocks this experiment, not just
article 2. Do not run 06 against a known-wrong graph.

---

## What I would explicitly not build

Scope control, listed so it stays visible. Note that "portfolio project" is *not* a licence to
build more — an over-abstracted repo is a worse hiring signal than a lean one, and reviewers read
restraint as seniority.

- **No UI or dashboard.** Analysis happens in notebooks; results tables and plots are the artefact.
  A well-commented analysis notebook with good figures demonstrates more to a technical reader than
  a half-finished dashboard does.
- **No generic experiment DSL.** Build for experiment 01's needs, then generalise *when the second
  experiment forces it*. Abstractions designed before the second use case are guesses, and they
  read as guesses.
- **No vector store, no RAG layer.** Nothing here needs retrieval; Sherlock's whole argument is that
  it doesn't either.
- **No custom model-calling abstraction** beyond the thin adapter. Don't reinvent client libraries.
- **No agent framework for the 80%.** A stateless call is a function call.

---

## Engineering standards

This is public portfolio code, so the bar is higher than "it ran once and produced a number."
Full conventions go in the repo's `AGENTS.md` — draft at [AGENTS.md](AGENTS.md). The headlines:

**Strong types at every boundary.** Typed models in and out of every function — never bare `dict`
passed between layers. Serialise to JSONB at the storage edge and nowhere else.

```python
TrialId = NewType("TrialId", str)
ItemId  = NewType("ItemId", str)

class TrialStatus(StrEnum):
    PENDING = "pending"
    RUNNING = "running"
    COMPLETE = "complete"
    FAILED = "failed"
    QUARANTINED = "quarantined"
```

`NewType` on identifiers is worth the small ceremony: `TrialId` and `ItemId` are both strings at
runtime, and passing one where the other belongs is exactly the bug that silently corrupts a
factorial dataset. The type checker catches it for free.

- `mypy --strict` in CI. `Any` requires a comment justifying it.
- `ruff` for lint and format, with the config committed.
- Interfaces as `Protocol`, not inheritance — already how `Adapter` and `Scorer` are specified.
- Frozen dataclasses for anything crossing a boundary. `BlindTrial` is frozen for a methodological
  reason, not just hygiene.

**Naming carries the domain.** Functions are verbs, classes are nouns, no abbreviations.
`expand_design_to_trials()` over `expand()`; `permitted_fact_set` over `facts`. The vocabulary in
this document — trial, item, condition, rep, scorer, ledger, quarantine — should appear verbatim in
the code. A reader who has read the README should be able to predict the function names.

**Tests where correctness is not obvious.** Not coverage theatre — target the things that would
silently ruin a dataset: trial-ID determinism, spec-hash change detection, factorial expansion
counts, resume idempotency, and blind-scorer leakage (assert a `BlindTrial` cannot carry condition
data). These are also the tests worth showing someone.

---

## Public repository consequences

Everything is published openly — harness, designs, stimuli, corpora, raw results and analysis.
No withholding apparatus.

**The one honest caveat, worth a sentence and no more.** Published stimuli can enter future training
corpora, so a clean-corpus condition is clean *at time of publication* and not afterwards. Any
experiment relying on uncontaminated stimuli is effectively **single-use**: re-running it against
later models on the same corpus won't measure the same thing. State that as a limitation in the
write-up and move on — the alternative is a private-data apparatus that costs more than it returns.

Standard public-repo hygiene still applies: no keys or connection strings committed, `.env.example`
only, and Sherlock database credentials never in this repo.

**Attribution:** commits are authored by Alex alone. Claude Code must not add itself as a
contributor — no `Co-Authored-By` trailer naming an AI, no "Generated with Claude Code" line, no AI
attribution in commit messages, PR bodies or `--author`. This is repeated in the repo's `AGENTS.md`
so it binds any agent working in the repo directly.

---

## Build order

Each step ships something usable rather than a layer waiting on the next.

| # | Step | Proves |
|---|---|---|
| 1 | Schema, ledger, deterministic IDs, one adapter, single-shot scenario | The harness runs and resumes |
| 2 | Experiment 06 conditions **A and B** (raw text, no Sherlock dependency) | A real design end-to-end, with zero external blockers |
| 3 | Scoring pass + blind enforcement + leak scorer | Numbers come out, re-scoreable |
| 4 | Sherlock HTTP seam → conditions **C and D** | The full experiment 01 |
| 5 | Pastiche corpus, ingested and hand-verified | The contamination comparison, which is 06's actual headline |
| 6 | LangGraph prefix-fork scenario → experiment 06 | The abstraction survives a second, differently-shaped experiment |
| 7 | Multi-agent scenario → experiment 05 | |

Step 2 is deliberately chosen to have **no dependency on Sherlock or on the validity-window bug** —
so the harness can be proven while that's still outstanding.

---

## Open questions for review

- **Sampling temperature.** Temperature 0 is reproducible but measures a single point; cognitive
  bias effects live in the response *distribution*, so a point estimate can hide the effect
  entirely. Recommendation: temperature matched to realistic use, with repetitions carrying the
  variance — but this raises call counts and should be decided before the first full run.
- **Seeds.** Use where a provider supports them for reproducibility; don't build anything that
  depends on them being available.
- **Model version pinning.** Pin exact versions per run and re-run baselines when they change.
  Cross-version comparison needs baselines re-collected, not assumed stable.
- ~~**Where the pastiche corpus lives.**~~ **Resolved** by the public-repo decision — see
  *Public repository consequences* above. Everything publishes openly; clean-corpus experiments are
  single-use, stated as a limitation.
- **Repo name and visibility timing.** Public from the first commit, or private until the harness
  is presentable? Public-from-day-one shows the working, which some readers value; it also means
  the early scaffolding is part of the portfolio. My lean is public from the start with an honest
  README stating the stage.

---

## Related

- Experiment protocols and evidence base: `article-ideas/`
- the article-facing protocol (kept in the author's notes) — first experiment this serves
- [Sherlock](https://github.com/alexvarden/crane-ai/tree/main/projects/sherlock) — corpus, graph, ground truth
- `article-ideas/literature-review.md` §8 — the disguise-methods table these designs draw on
