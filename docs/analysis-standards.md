# Analysis standards for LLM behavioural experiments

> Best-practice evidence base for analysing results across all psychlab experiments. Every entry
> notes what it actually changes in our design — this is a working standard, not a reading list.

**Created:** 2026-08-25
**Applies to:** all experiments in `article-ideas/`, [experiment 01 methodology](experiments/01-false-belief-methodology.md) first
**Verification:** all citations confirmed by search on 2026-08-25. Several are 2026 preprints —
recheck versions before publishing.

---

## 1. The single most applicable paper

**Miller, E. "Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations."**
Anthropic, Nov 2024. arXiv:2411.00640.

Written for exactly our situation: treating eval questions as a sample from a super-population so
uncertainty can be quantified. Five recommendations, four of which bind on us.

### 1.1 Cluster standard errors when questions share a source — **this one is critical for us**

Benchmarks routinely contain grouped questions (several items drawn from one passage), which
correlate and violate independence. Miller reports that **cluster adjustments can increase standard
errors by up to 3×** versus naïve computation — meaning reported differences frequently fall
*inside* the true margin of error.

**What it changes:** experiment 01 has ~120 items nested in ~16 stories — multiple questions per
story is precisely the clustering case. A naïve per-item analysis could overstate precision
threefold. Our `(1 | story)` random effect handles it, but this must be stated as a deliberate
choice with the magnitude noted, and **story-level clustering must never be dropped for
convergence** without reporting it.

### 1.2 Paired difference tests when comparing conditions on the same items

Comparing two models (or conditions) via overall means throws away the pairing. Question-level
differences exploit the positive correlation between responses to identical questions and
**reduce estimator variance by roughly one third**.

**What it changes:** scaffold conditions A/B/C/D run on identical items, so every condition contrast
is naturally paired. Analyse as within-item differences, not as independent group means.

### 1.3 Next-token probabilities beat sampling — but only for forced choice

For classification and multiple-choice, reading model probabilities directly *eliminates* sampling
variance rather than averaging it away.

**What it changes:** our primary DV is free-text, so this doesn't apply directly. But it argues for
**adding a forced-choice probe alongside the free-text answer** on a subset of items ("Does Watson
know where the letter is: yes / no / not yet"). Where logprobs are available, that subset gives a
variance-free measurement to validate the noisy free-text one. Cheap, and a strong robustness check.

### 1.4 Repeated sampling per question

Multiple answers per question, averaged, reduces variance for stochastic generation.

**What it changes:** confirms the 5 repetitions per cell. Reps are a variance-reduction device, not
decoration.

### 1.5 Power analysis before choosing N

Miller gives formulas for how many questions are needed to detect a given difference.

**What it changes:** use as a sanity check against our simulation-based power (§4 below). Closed-form
won't handle our nesting, but it bounds the item count.

---

## 2. Random effects structure

**Clark, H. "The language-as-fixed-effect fallacy."** (1973) — the foundational result: treating
stimulus items as fixed inflates false positives, because effects driven by uncontrolled item
variation get read as experimental effects.

**Barr, Levy, Scheepers & Tily. "Random effects structure for confirmatory hypothesis testing: Keep
it maximal."** *Journal of Memory and Language* 68:255–278 (2013). Argues via simulation that models
generalise best with the **maximal random effects structure justified by the design** — random
slopes, not just intercepts.

**Counterpoint, and it matters:** **Matuschek et al., "Balancing Type I Error and Power in Linear
Mixed Models"** (arXiv:1511.01864) shows maximal structures can cost substantial power. See also
*Mixed Effects Models are Sometimes Terrible* (arXiv:1701.04858) as a caution against reflexive
LMEM use.

**Meteyard & Davies, "Best practice guidance for linear mixed-effects models in psychological
science."** *JML* (2020) — practical guidance on convergence and simplification.

**What it changes:** specify the maximal justified structure *first*, and pre-commit a documented
reduction path for non-convergence (drop correlations → drop slopes least justified by design →
intercepts only), reporting whichever was used. Deciding the reduction after seeing results is a
researcher degree of freedom, which is the thing preregistration exists to close.

---

## 3. Temperature and reproducibility — this resolves our open question

**"Necessary but Not Sufficient: Temperature Control and Reproducibility in LLM-as-Judge Safety
Evaluations."** arXiv:2606.26185 (2026).

Findings that bear directly on the temperature decision left open in the psychlab README:

- **Temperature 0 does not deliver determinism.** Even at temperature 0, some borderline items
  remained non-reproducible across 690 API calls spanning two providers, three model tiers and five
  sampling configurations.
- Harnesses that don't explicitly set temperature or seed **default to 1.0**, with per-item
  pass/fail disagreement up to **~50% over 20 runs**.
- Single-run verdicts reported without variance or grader-disagreement metrics **present noise as a
  safety property**.

**What it changes — decision made.** Temperature 0 was only ever attractive for reproducibility, and
it doesn't buy it. So: use a **realistic-use temperature, set explicitly (never left to default),
with repetitions carrying the variance and variance always reported**. This was the leaning in the
methodology; it is now evidence-backed rather than a preference. Record temperature and seed per
trial in `raw_results`.

---

## 4. Preregistration, adapted for AI

**Vaccaro, M. "Preregistration for Experiments with AI Agents."** arXiv:2606.11217 (2026).

Argues AI agent research faces the same forking-paths and p-hacking problems as human behavioural
research, with additional AI-specific instability: model drift over time, prompt sensitivity, and
temperature-driven output variability. These make preregistration *more* valuable here, not less.

Context: **"Perspectives on Machine Learning from Psychology's Reproducibility Crisis"**
(arXiv:2104.08878) notes ML embraces an extreme level of researcher degrees of freedom with
essentially no preregistration norm — so doing it is a genuine differentiator.

**What it changes:** validates §11 of the methodology. Preregister hypotheses, design, analysis plan,
primary vs secondary outcomes, exclusion rules and stopping rules — and specifically record **model
versions and prompt texts**, which is the AI-specific addition human templates omit.

---

## 5. Validity threats framework

**König, Pawelczyk, von Luxburg & Bordt. "Validity Threats for Foundation Model Research."**
arXiv:2606.05029 (2026).

Adapts social-science validity theory (Shadish et al.) to foundation model research. Formalises
numbered **estimands (1–8)** within a causal inference framework, covering contamination/data
leakage, model version drift, multiple comparisons and effect-size reporting.

**What it changes:** use its taxonomy to structure the threats table in each methodology, and be
explicit about **what the estimand actually is** — for experiment 01, "the effect of scaffold
condition on perspective discrimination, for this population of stories and characters." Naming the
estimand prevents the common slide from a narrow result to a broad claim.

---

## 6. Contamination and memorisation measurement

Directly relevant to experiment 01's Stage 0 probe, and to experiment 02 generally.

**Survey:** *A Survey on Data Contamination for Large Language Models*, arXiv:2502.14425.

**Logprob-based detection methods:**
- **Min-K% Prob** — averages log-probabilities of the K% hardest-to-predict tokens; memorised
  sequences show anomalously high values.
- **Min-K%++** (Zhang et al., 2025) — per-token calibrated, divergence-based refinement.
- **Gap-K%** — top-1 prediction gap, arXiv:2601.19936.
- **PaCoST** — Paired Confidence Significance Testing, arXiv:2406.18326.

**Benchmarks:** WikiMIA; **BookMIA** — book data specifically, the closest analogue to a Doyle
corpus.

**Effect quantification:** *Quantifying the Effect of Test Set Contamination on Generative
Evaluations*, arXiv:2601.04301.

**What it changes:** our Stage 0 probe is *behavioural* (cued continuation, plot questions), which is
the right primary choice because **logprob access is unavailable or inconsistent for many models
through OpenRouter** — a logprob-only method would silently exclude half the roster and confound
availability with model family.

But: **where logprobs are available, run Min-K%++ alongside the behavioural probe and report the
correlation.** If the two agree, the behavioural score is validated as a memorisation proxy across
the whole roster. That converts a practical compromise into a measured claim, and it is the single
cheapest credibility upgrade available to experiment 01.

---

## 7. Judge-model scoring, where it's unavoidable

**Lee, Zeng, Jeong, Sohn & Lee. "How to Correctly Report LLM-as-a-Judge Evaluations."**
arXiv:2511.21140.

Recommends: confidence intervals on judge accuracy rather than point estimates; inter-judge
agreement reported; measuring judge **sensitivity and specificity**; and applying bias-correction
methods from the measurement-error and epidemiology literature to recover true accuracy from biased
observations; plus explicit sample-size planning for comparative claims.

Related bias evidence already in our review: **CoBBLEr** (arXiv:2309.17012) documents bandwagon,
order, egocentric and verbosity biases in LLM-as-judge settings.

**What it changes:** experiment 01's leak scoring is deterministic and judge-free for most item
types — a genuine advantage worth stating loudly. But **second-order items need judgment**, so those
require judge sensitivity/specificity measured against a hand-labelled subset, agreement reported,
and bias correction applied. Do not report raw judge accuracy as truth.

---

## 8. Multiple comparisons and reporting

Researcher degrees of freedom — flexible exclusion rules, stopping decisions, outcome definitions
and model specifications — can manufacture significance from weak evidence. The psychology
replication benchmark is sobering: the Open Science Collaboration (2015) found 97% of original
studies reported significant results, but only 36% of replications did, with replication effects
about **half** the original magnitude.

**What it changes:**
- Pre-specify the hypothesis set (experiment 01 has five). Report Holm-adjusted alongside unadjusted
  p-values.
- **Lead with effect sizes and confidence intervals, not significance.** Given the replication base
  rate, an unreplicated significant result deserves hedged language.
- Label every post-hoc analysis exploratory, in the write-up, without exception.
- Pre-commit exclusion and stopping rules — both already specified in experiment 01 §8.

---

## 9. Signal detection theory — the d′ correction, named

Our primary DV is d′ with criterion c. Extreme rates (0 or 1) make z-scores diverge, so a
correction is required.

**Use the log-linear correction (Hautus, 1995):** add 0.5 to each response cell and 1 to each trial
total before computing rates.

```
hit_rate_corrected = (hits + 0.5) / (signal_trials + 1)
fa_rate_corrected  = (false_alarms + 0.5) / (noise_trials + 1)
```

Two properties worth knowing: it **converges on true d′ from below**, so it yields a conservative
lower-bound estimate — which is the right direction to err for a claim like ours. And unlike the
1/(2N) rule it is applied uniformly to the whole contingency table, so all data are treated
identically rather than only the extreme cells.

**What it changes:** experiment 01 §7 said "apply a standard correction and state which". It is now
named, justified, and its conservative bias documented.

---

## 10. Standing checklist

Apply to every psychlab experiment before publishing numbers.

- [ ] Estimand named explicitly; claims stay inside it
- [ ] Items are random effects; **item clusters (story/source) are random effects too**
- [ ] Maximal justified random structure, with pre-committed reduction path
- [ ] Within-item paired contrasts, not independent group means
- [ ] Temperature and seed set explicitly and recorded per trial
- [ ] Repetitions per cell; variance reported, never a single-run number
- [ ] Model version captured per trial from the response
- [ ] Contamination measured, not assumed; logprob cross-check where available
- [ ] Judge scorers: sensitivity/specificity vs hand labels, agreement, bias correction
- [ ] d′ with log-linear correction; report c alongside
- [ ] Effect sizes and CIs lead; adjusted and unadjusted p-values both shown
- [ ] Exploratory analyses labelled as such
- [ ] Preregistration committed and hash recorded before collection

---

## Sources

- Miller, *Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations*, arXiv:[2411.00640](https://arxiv.org/abs/2411.00640)
- Barr, Levy, Scheepers & Tily, *Random effects structure for confirmatory hypothesis testing: Keep it maximal*, [JML 68:255–278 (2013)](https://www.sciencedirect.com/science/article/abs/pii/S0749596X12001180)
- Matuschek et al., *Balancing Type I Error and Power in Linear Mixed Models*, arXiv:[1511.01864](https://arxiv.org/pdf/1511.01864)
- Meteyard & Davies, *Best practice guidance for linear mixed-effects models in psychological science*, [JML (2020)](https://sciencedirect.com/science/article/pii/S0749596X20300061)
- *Necessary but Not Sufficient: Temperature Control and Reproducibility in LLM-as-Judge Safety Evaluations*, arXiv:[2606.26185](https://arxiv.org/abs/2606.26185)
- Vaccaro, *Preregistration for Experiments with AI Agents*, arXiv:[2606.11217](https://arxiv.org/pdf/2606.11217)
- König, Pawelczyk, von Luxburg & Bordt, *Validity Threats for Foundation Model Research*, arXiv:[2606.05029](https://arxiv.org/pdf/2606.05029)
- *A Survey on Data Contamination for Large Language Models*, arXiv:[2502.14425](https://arxiv.org/html/2502.14425v2)
- *Gap-K%: Measuring Top-1 Prediction Gap for Detecting Pretraining Data*, arXiv:[2601.19936](https://arxiv.org/pdf/2601.19936)
- *PaCoST: Paired Confidence Significance Testing for Benchmark Contamination Detection*, arXiv:[2406.18326](https://arxiv.org/pdf/2406.18326)
- *Quantifying the Effect of Test Set Contamination on Generative Evaluations*, arXiv:[2601.04301](https://arxiv.org/pdf/2601.04301)
- Lee, Zeng, Jeong, Sohn & Lee, *How to Correctly Report LLM-as-a-Judge Evaluations*, arXiv:[2511.21140](https://arxiv.org/pdf/2511.21140)
- Koo et al., *Benchmarking Cognitive Biases in LLMs as Evaluators* (CoBBLEr), arXiv:[2309.17012](https://arxiv.org/abs/2309.17012)
- *Perspectives on Machine Learning from Psychology's Reproducibility Crisis*, arXiv:[2104.08878](https://arxiv.org/pdf/2104.08878)
- Hautus (1995), log-linear correction for extreme proportions in d′ — [overview](https://www.researchgate.net/publication/251102295_Corrections_for_extreme_proportions_and_their_biasing_effects_on_estimated_values_of_d_')
