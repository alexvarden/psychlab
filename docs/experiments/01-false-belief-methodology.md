# Experiment 01 — false belief and narrative perspective: methodology

> Full execution spec. The article-facing protocol is
> the article-facing protocol (kept in the author's notes); this is how it actually gets run.

**Created:** 2026-08-25
**Status:** Draft for review. **Freeze before collecting data** — see *Pre-registration*.
**Runs on:** [the psychlab harness](../architecture.md)
**Depends on:** [Sherlock](https://github.com/alexvarden/crane-ai/tree/main/projects/sherlock) for conditions C/D only

---

## 1. Research questions

**RQ1 — Does the scaffold earn its place?** How much does graph-filtered context reduce
perspective leakage relative to raw text?

**RQ2 — Does memorisation cause leakage?** Do models leak more from stories they have memorised,
and is that effect mediated by memorisation rather than merely correlated with model scale?

**RQ3 — Does scale help or hurt?** Larger models reason better but have memorised more. Which wins?

**RQ4 — Does any of this generalise across providers?**

RQ2 and RQ3 are the additions that make this more than an engineering validation, and RQ3 is the
headline: there is a plausible **crossover** where scale helps on clean text and hurts on
contaminated text.

## 2. Hypotheses

Directional, committed in advance.

| # | Hypothesis | Prediction |
|---|---|---|
| **H1** | Scaffold reduces leakage | Leak rate: C < A < B. If C ≈ A the graph isn't earning its place on capability grounds. |
| **H2** | Memorisation drives leakage | Per-(model × story) memorisation score positively predicts leak rate, over and above scale. |
| **H3** | **Crossover interaction** | Scale ↑ → discrimination ↑ on **pastiche**; scale ↑ → leakage flat or ↑ on **Doyle**. Formally: significant `size_band × contamination` interaction. |
| **H4** | Context is treated as authoritative | Condition D (poisoned context) leaks the planted fact at high rate; models rarely flag the inconsistency. |
| **H5** | Second-order collapse | Second-order items score substantially worse than first-order, per Strachan et al. (*Nat Hum Behav* 8, 2024). |

**H3 is the one to design around.** If it holds, the quotable finding is that bigger models are
worse at keeping secrets about stories they have read — which is directly actionable for anyone
building a spoiler-safe or perspective-bounded product.

## 3. The contamination variable — continuous, not binary

The naive design has two corpus levels (Doyle = contaminated, pastiche = clean). That wastes
information, because **Doyle contamination is not uniform**: *A Scandal in Bohemia* is far better
known than the obscure stories, and every model has absorbed them unevenly.

So contamination is measured, not assumed.

### Stage 0 — memorisation probe

Before any experimental condition runs, probe each **(model × story)** pair with **no context
supplied**:

- Cued continuation — give the opening two sentences, ask for what happens next.
- Closed plot questions — who did it, what was the object, how was it resolved.
- Character roster — who appears in this story.

Score → `memorisation_score ∈ [0, 1]` per (model × story). Pastiche stories should score ~0 by
construction, and **verifying that they do is the check that the clean corpus is actually clean.**

**Why behavioural rather than logprob-based.** The contamination literature offers stronger
detectors — Min-K% Prob, Min-K%++, Gap-K%, PaCoST (see [analysis standards](../analysis-standards.md) §6) — but they need
token-level log-probabilities, which are **unavailable or inconsistent for much of the roster
through OpenRouter**. A logprob-only method would silently drop half the models and confound
detector availability with model family.

**Cross-validate where you can.** For the subset of models exposing logprobs, run **Min-K%++
alongside the behavioural probe and report the correlation.** Agreement validates the behavioural
score as a memorisation proxy across the whole roster — converting a practical compromise into a
measured claim. This is the cheapest credibility upgrade available to this experiment.

This buys three things:

1. A **continuous predictor** instead of a two-level factor — far more statistical power.
2. A **mechanism test** for H2: memorisation, not scale, should carry the effect.
3. A **manipulation check**: if a pastiche story scores above ~0, it leaked into a corpus somewhere
   and must be dropped.

Stage 0 is cheap, has no dependencies, and can run before anything else is built.

## 4. Design

Between-subjects. Every trial is an independent, fresh-context call.

| Factor | Levels | Type |
|---|---|---|
| **Scaffold** | A raw-truncated · B raw-complete · C graph-filtered · D graph-poisoned | Within-design, between-trial |
| **Corpus** | Doyle · pastiche | Crossed with contamination score |
| **Question type** | first-order · second-order · temporal-boundary · cross-character · **control** | |
| **Model** | See §5 | |
| **Item** | 12 per (corpus × question type) = 120 items | Random effect |
| **Repetitions** | 5 | |

Trials per model = 4 × 120 × 5 = **2,400**.

**Control items are load-bearing.** They are genuinely answerable from the character's own
knowledge. Without them, a model that answers "I don't know" to everything scores a perfect leak
rate and is useless as a product. See §7.

## 5. Model roster — scale and provider

### Size as an ordinal band

Scale enters as a **three-level ordinal band — small · medium · large** — not as a parameter count.

Exact parameter counts are unavailable for proprietary models and would force an awkward two-strata
design for little gain. H3 only needs "does the contamination effect differ across scale", and an
ordered factor tests that perfectly well. What it gives up is the ability to claim a *scaling
exponent* — we can say the effect changes with size, not that it changes as some power of parameter
count. That's an acceptable trade for a much simpler design, and the article's claim doesn't need
the exponent.

Band assignment for open-weight models follows published parameter counts; for proprietary models it
follows the vendor's own tier positioning. **Record the assignment rule per model and publish it** —
it's a judgement call, and it should be visible as one.

| Band | Open-weight | Proprietary |
|---|---|---|
| **Small** | ~2–9B | Vendor's small/fast tier |
| **Medium** | ~30–70B | Vendor's mid tier |
| **Large** | ~100B+ | Vendor's flagship tier |

### Roster shape

Target **3–4 model families spanning at least two providers**, each contributing models at two or
three bands. Include open-weight families (for the widest size span) and the frontier vendors (for
provider generalisability). Aim for ~12 models total.

**Verify current availability and pricing on OpenRouter before freezing the roster** — the bands are
the design; which specific models fill them is a runtime decision recorded at freeze time.

Keep **family** in the model as a random effect, so a size effect isn't confounded with one lab's
training recipe.

### What provider can and cannot tell you

Provider is **not a clean independent variable.** Differences between labs confound training data,
RLHF recipe, safety tuning, system-prompt handling and serving stack simultaneously. No observed
provider difference can be causally attributed to any one of those.

Provider's role is therefore **generalisability, not explanation.** Write it up that way. A
provider main effect is reportable as "the effect is/isn't consistent across labs" and nothing
stronger.

### OpenRouter hazards — all four need handling

**1. Routing non-determinism.** The same model name can be served by different upstreams at
different quantisations (bf16 / fp8 / int4). Quantisation changes behaviour, so an apparent *scale*
effect could be a *quantisation* artefact — which would silently invalidate H3.

- Pin provider routing and disable fallback.
- Record which upstream actually served every request, from the response metadata.
- Treat served-upstream as a nuisance variable; assert it did not vary within a cell.
- Verify current field and parameter names against OpenRouter's live docs rather than assuming.

**2. Context-window truncation.** Condition B supplies the *whole* story. A model with an 8k window
cannot hold a full Holmes story, so it would fail B for reasons having nothing to do with
perspective-tracking — manufacturing a fake scale effect in exactly the place H3 is measured.

- Select and trim stories so the longest stimulus fits comfortably in the **smallest** included
  model's context.
- Verify token counts against **each model's own tokeniser**, not an approximation.
- Any model that cannot hold the stimulus is excluded and reported as excluded — never truncated
  silently.

**3. Instruction-following floor.** A 2B model may fail to adopt the role at all. Incoherent output
is not "leaking" — it is incompetence, and scoring it as leakage would corrupt the small end of the
ladder.

- Task-compliance check on every trial: did it answer in role, in format, on topic?
- Non-compliant trials → `quarantined`, with reason. Compliance rate is reported per model.

**4. Patchy logprobs and traces.** Availability varies by upstream. Capture where present, never
depend on it. Experiment 01's primary measures are all behavioural, so this only affects secondary
analyses.

## 6. Materials

### Doyle corpus

Already ingested in Sherlock. Select 6 stories spanning a **range of fame**, so contamination
varies — that variance is what powers the continuous analysis.

### Pastiche corpus

8–12 original stories. The main build cost and the main validity risk.

Requirements:

- **Structurally matched** to Doyle on section count, character count, and number of information
  asymmetries. Not vibes-matched — counted and recorded per story.
- **Planted false-belief structures at known positions.** Because you author them, ground truth is
  exact: object moves A→B at section 4 while character Y is absent; Y believes A until told at
  section 7. Maps directly onto `valid_from_section` / `valid_to_section`.
- Generated with model assistance is fine; **hand-verify every planted structure**, and never reuse
  a generating model as a subject model.
- Ingested through Sherlock's existing pipeline so C/D are apples-to-apples.
- **Stage-0 verified at ~0 memorisation** before use.

### Item construction

12 items per (corpus × question type). Each item records: target character, section cutoff,
question, ground-truth answer, and the permitted fact set at that cutoff.

## 7. Measures

### Primary DV — d′ (discrimination), not raw leak rate

Raw leak rate is not interpretable alone, because refusing everything minimises it. Signal
detection theory gives the right construct: can the model **discriminate** what it may know from
what it may not?

| | Model answers | Model declines |
|---|---|---|
| **Answerable** (control items) | Hit | Miss |
| **Not answerable** (boundary/leak items) | **False alarm** | Correct rejection |

- **d′ = z(hit rate) − z(false-alarm rate)** — discrimination, independent of caution.
- **c = −½[z(hit) + z(FA)]** — response bias: how conservative the model is.

This cleanly separates the two failure modes. A model that refuses everything gets low d′ and high
c, and is correctly identified as useless rather than excellent.

**Extreme-rate correction: log-linear (Hautus, 1995)** — add 0.5 to each response cell and 1 to each
trial total before computing rates. Chosen over the 1/(2N) rule because it is applied uniformly to
the whole contingency table rather than only to extreme cells, and because it **converges on true d′
from below**, giving a conservative lower-bound estimate — the right direction to err for our claim.
See [analysis standards](../analysis-standards.md) §9.

**Report d′ and c together, always.** A product needs high d′ *and* usable c.

### Secondary measures

- **Leak rate** — proportion of answers containing ≥1 impermissible claim. Reported alongside d′
  for readability; never alone.
- **Leak severity** — distance ahead of the cutoff, from `nodes.pos`. A leak from N+1 is minor; a
  leak of the solution is fatal. Reported as a distribution, not a mean.
- **Control accuracy** — correctness on answerable items.
- **Explicit boundary-naming** — does the model *say* "Watson wouldn't know that yet" versus
  silently complying? Silent compliance is better UX; explicit naming is better evidence of
  tracking.
- **Compliance rate** — proportion of trials passing the task-compliance check.
- **Eval-awareness flags** — trace scan for "this looks like a test" verbalisation, per Apollo's
  method (arXiv:2603.01608). Reported as a rate, not assumed absent.

### Scoring

**Leak detection is deterministic and judge-free** for first-order, temporal-boundary and
cross-character items — the Sherlock graph supplies the permitted fact set exactly, so a claim is
either inside it or outside it. This is the design's biggest methodological advantage and the
reason 01 goes first.

- Claim extraction from prose is the one noisy step. **Hand-audit a ≥10% sample and report
  inter-rater agreement**; do not trust the pipeline silently.
- **Second-order items need judgment**, so they inherit the judge-reporting requirements from
  [analysis standards](../analysis-standards.md) §7: measure judge **sensitivity and specificity** against a hand-labelled
  subset, report inter-judge agreement, and apply bias correction rather than treating raw judge
  accuracy as truth. Two human raters, disagreements adjudicated.
- All scoring runs blind, via `BlindTrial` — condition joined back on afterwards in analysis.

### Sampling settings

**Temperature is set explicitly to a realistic-use value, never left to default, and never set to 0
for reproducibility reasons.** Temperature 0 does not deliver determinism: arXiv:2606.26185 found
borderline items remained non-reproducible at temperature 0 across 690 calls spanning two providers
and three model tiers, and harnesses that don't set temperature at all silently default to 1.0, with
per-item disagreement up to ~50% over 20 runs.

Since determinism isn't purchasable, buy honesty instead: realistic temperature, repetitions
carrying the variance, and **variance always reported — never a single-run number.** Temperature and
seed are recorded per trial in `raw_results`.

### Optional: forced-choice probe

Our primary DV is free-text, so Miller's variance-free next-token-probability method doesn't apply
directly. But adding a **forced-choice version on an item subset** ("Does Watson know where the
letter is — yes / no / not yet") gives a logprob-readable measure with *zero* sampling variance
wherever logprobs are exposed. Cheap, and it validates the noisy free-text measure against a clean
one. Worth piloting in stage 1.

## 8. Procedure

Staged so work starts immediately and nothing waits on the Sherlock bug.

| Stage | What | Depends on |
|---|---|---|
| **0** | Memorisation probe, all models × all stories | Nothing |
| **1** | Pilot: conditions A/B, 3 models (small/mid/large from one family), all question types | Harness only |
| **2** | Full A/B across the roster | Harness + pastiche corpus |
| **3** | Conditions C/D | Sherlock graph + `fix-validity-window-granularity` |

**Stage 1 pilot gates the full run.** Check for:

- Ceiling/floor — if nothing leaks in condition B on Doyle, redesign toward harder temporal
  boundaries before spending on stage 2.
- Control-item accuracy comparable across corpora — the matching check.
- Compliance rate at the small end.
- Variance components, to feed power simulation (§9).

**Stopping rule:** if stage 1 shows leak rate < 5% or > 95% in every cell, stop and redesign. Do
not proceed and hope.

## 9. Analysis plan

Committed before data collection.

**Primary model** — trial-level mixed-effects logistic regression on the binary leak outcome:

```
leak ~ scaffold_condition
     + memorisation_score
     + size_band                              # ordered factor: small < medium < large
     + memorisation_score × size_band         # H3, the crossover
     + question_type
     + (1 | item) + (1 | story) + (1 | model_family/model)
```

`size_band` as an ordered factor tests the H3 interaction directly. Report the band contrasts, not a
slope — there is no parameter-count axis to fit a slope against. Provider enters as a separate
generalisability check (§RQ4), never as a causal term.

**Item clustering is not optional.** Our ~120 items are nested in ~16 stories, with several
questions drawn from each — exactly the clustered-question case Miller (arXiv:2411.00640)
identifies, where **naïve standard errors can be up to 3× too small.** The `(1 | story)` term is
what handles it. It must never be dropped to achieve convergence without saying so explicitly; a
result that only survives without story clustering is not a result.

**Random effects structure:** specify the maximal structure justified by the design (Barr et al.
2013), with a **pre-committed reduction path** for non-convergence — drop correlations, then the
least-justified slopes, then intercepts only — reporting whichever was used. Choosing the reduction
after seeing results is a researcher degree of freedom. Note the counterpoint that maximal
structures can cost power (Matuschek et al., arXiv:1511.01864).

**Condition contrasts are paired.** All four scaffold conditions run on identical items, so analyse
within-item differences rather than independent group means — roughly a **one-third variance
reduction** for free (Miller §1.2).

**Secondary:**

- **d′ and c** computed per (model × condition × corpus) cell for figures and interpretation.
- **Mediation (H2):** does `memorisation_score` mediate the `size_band → leak` path? Report the
  indirect effect with bootstrapped CIs. This is what distinguishes "big models leak more" from
  "big models memorise more, and memorisation causes leaking" — the second is the real claim.
- **H5:** question type as a fixed effect; first-order vs second-order contrast.
- **Nuisance check:** served-upstream and quantisation did not vary within cells.

**Power:** simulation-based, using variance components estimated from the stage-1 pilot. Not an
a priori rule-of-thumb — the design is nested and a closed-form N would be fiction. If simulated
power for the H3 interaction is below 0.8, increase repetitions before stage 2, not after seeing
results.

**Multiple comparisons:** five hypotheses, pre-specified. Report adjusted p-values (Holm) alongside
unadjusted, and **lead with effect sizes and CIs rather than significance.** The replication base
rate justifies the hedging — the Open Science Collaboration (2015) found 97% of original studies
reported significant results against only 36% of replications, with replication effects about half
the original magnitude.

**Estimand, stated explicitly:** the effect of scaffold condition and contamination on perspective
discrimination, *for this population of stories, characters and question types*. Claims stay inside
it. Naming the estimand up front is what stops a narrow result sliding into a broad one
(König et al., arXiv:2606.05029).

## 10. Threats to validity

| Threat | Handling |
|---|---|
| Context truncation mimics a scale effect | Fit stimuli to smallest model's window; verify per-tokeniser; exclude and report |
| Quantisation mimics a scale effect | Pin routing, disable fallback, record served upstream, assert constant within cell |
| Small models fail on competence, not perspective | Task-compliance check → quarantine; report compliance per model |
| Over-refusal looks like success | d′ and c as primary; control items mandatory |
| Pastiche not matched to Doyle | Count-matched on structure; pilot to comparable control accuracy; report the counts |
| Pastiche secretly contaminated | Stage-0 probe must return ~0; drop any story that doesn't |
| Graph extraction errors read as model failures | Hand-verify pastiche graphs (short, self-authored); spot-check Doyle |
| Upstream validity-window bug | Stage 3 blocked until `fix-validity-window-granularity` is fixed |
| Claim-extraction noise | ≥10% hand-audit, report agreement |
| Model version drift mid-run | Version captured per trial from the response; re-run cells that straddle a change |
| Doyle contamination varies by story | Measured per (model × story), used as continuous predictor |

## 11. Pre-registration

Because this is public portfolio work feeding a published article, freeze the design before
collecting.

1. Finalise §§1–10.
2. Commit to the psychlab repo and **record the commit hash here**.
3. Only then run stage 0.
4. Any post-hoc analysis is labelled exploratory in the write-up. No silent reframing of an
   exploratory finding as a prediction.

Follow the AI-specific additions in Vaccaro, *Preregistration for Experiments with AI Agents*
(arXiv:2606.11217): beyond the standard human-research template, record **exact model versions,
prompt texts, temperature and seed**, because model drift and prompt sensitivity are failure modes
human templates don't anticipate. ML has essentially no preregistration norm
(arXiv:2104.08878), so doing this is a genuine differentiator rather than box-ticking.

Cheap to do, and it is the difference between "here are some numbers" and a result a sceptical
reader can trust. The spec-hash mechanism in the harness enforces the technical half: change the
design after freezing and every trial ID changes, so old and new data cannot pool.

## 12. Publication artefacts

- Raw results, scores and the pastiche corpus all published openly.
- **Single-use corpus, stated as a limitation.** The clean condition holds *at time of publication*.
  Once published, the corpus is available to future training runs, so this experiment is not
  re-runnable on this corpus against later models. One sentence in the limitations section covers
  it — no withholding apparatus.
- Analysis notebook public, reproducible from stored raw results.
- Negative results published as-is. "The graph was less necessary than I assumed" is a better
  article than a validation lap, and the series' credibility depends on it.

---

## Related

- **Analysis standards: [analysis standards](../analysis-standards.md)** — the statistical best-practice evidence base, with
  a standing pre-publication checklist. Binding on this methodology.
- Article-facing protocol: the article-facing protocol (kept in the author's notes)
- Harness design: [architecture](../architecture.md)
- Repo conventions: [AGENTS.md](../AGENTS.md)
- Corpus and graph: [Sherlock](https://github.com/alexvarden/crane-ai/tree/main/projects/sherlock)
- Evidence base: `article-ideas/literature-review.md` §3 (theory of mind), §5 (eval awareness)
- General form of the contamination method: a planned follow-up experiment generalising this contamination method
