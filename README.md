<p align="center">
  <img src="images/hero.png" width="100%" alt="A cracked humanoid robot gazing at a red rose">
</p>

# Consciousness, Biological Need, and Artificial Need

**c = p · b → AIWBN → AIWAN** — a three-paper research program by Hamed Rezaei

This repository collects three related manuscripts. They start from a theory of what consciousness might be, derive an engineering question about AI systems with *genuine* needs, and then test one narrow, empirical piece of that question in simulation.

> **Status:** all three manuscripts are unreviewed preprints. AIWAN is version 2 (November 2026). Claims should be read with the scope and caveats described below.

<p align="center">
  <a href="Consciousness_at_the_Intersection.pdf"><img src="images/cover-consciousness.png" width="30%" alt="Cover: Consciousness at the Intersection"></a>
  <a href="AIWBN.pdf"><img src="images/cover-aiwbn.png" width="30%" alt="Cover: AIWBN, Artificial Intelligence with Biological Needs"></a>
  <a href="AIWAN.pdf"><img src="images/cover-aiwan.png" width="30%" alt="Cover: AIWAN, Artificial Intelligence With Artificial Need"></a>
</p>

<p align="center"><sub>Header image and cover illustrations are AI-generated. Click a cover to open the paper.</sub></p>

---

## The papers at a glance

| # | Paper | Kind | Central question |
|---|-------|------|------------------|
| 1 | [**Consciousness at the Intersection**](Consciousness_at_the_Intersection.pdf) | Theoretical model | Does consciousness arise from the *interaction* of processing capacity and biological need, rather than from either alone? |
| 2 | [**AIWBN** — Artificial Intelligence with Biological Needs](AIWBN.pdf) | Conceptual, with testable predictions | If an AI's internal need were a genuine, consequential constraint, how would it behave, and why does the zombie problem not block that question? |
| 3 | [**AIWAN** — Artificial Intelligence With Artificial Need](AIWAN.pdf) | Empirical (simulation), pre-specified | Do agents learn to disable a structurally separate regulatory channel when they can? |

```mermaid
flowchart LR
  A["Consciousness at the Intersection<br/>theory: c = p·b"] --> B["AIWBN<br/>need-coupled systems: concept and predictions"]
  B --> C["AIWAN<br/>artificial need: simulation tests"]
```

**Suggested reading order:** 1 → 2 → 3. AIWAN can also be read on its own: it reuses only the mathematics of AIWBN (the dual-loop architecture) and makes no claim about biological need, consciousness, or moral status.

**Archived versions**

| Paper | Link |
|---|---|
| Consciousness at the Intersection | [10.5281/zenodo.21544439](https://doi.org/10.5281/zenodo.21544439) |
| AIWBN | [10.5281/zenodo.24878236](https://doi.org/10.5281/zenodo.24878236) |
| AIWAN (preprint) | [10.21203/rs.3.rs-11862359/v1](https://doi.org/10.21203/rs.3.rs-11862359/v1) |
| AIWAN (code and data archive) | [10.5281/zenodo.21874522](https://doi.org/10.5281/zenodo.21874522) |

---

## 1. Consciousness at the Intersection

*A Model of Consciousness as the Product of Processing and Biological Need.*

**Idea.** Consciousness is neither pure computation (processing with nothing at stake) nor pure need (need with almost no processing, as in bacterial chemotaxis). It is proposed to live at their intersection:

```
c = p · b

p = s · p0                  if b ≤ b0
p = s · p0 · (b0 / b)^α     if b > b0          (α > 1, 0 ≤ s ≤ 1)
```

where `c` is consciousness, `p` effective processing capacity, `b` the intensity of active biological need, `b0` a homeostatic threshold, `α` the steepness of decline, and `s` substrate availability (which captures suppression of processing not caused by need, e.g. anesthesia).

**Main consequences**

- An **inverted-U** relationship between need and consciousness, peaking exactly at `b0`, reminiscent of the Yerkes–Dodson law. The paper argues the peak at `b0` is structural for the product form, and compares it with alternative aggregators (min, harmonic mean, geometric mean, Łukasiewicz t-norm).
- **Six testable predictions**: (1) consciousness falls as need approaches zero; (2) it also falls under extreme need; (3) processing-dependent task performance peaks near the homeostatic set point; (4) systems where need-like variables are merely represented inputs are not conscious regardless of sophistication; (5) high informational integration without genuine stakes yields no consciousness (in contrast to IIT); (6) anesthesia depth produces a graded, not abrupt, decline.
- Consciousness is better understood as an **ongoing process** than as a transferable substance.
- A question for AI: any route to conscious AI would require need-like variables that function as *genuine, consequential* constraints, not as labeled inputs.

The paper positions the model against Integrated Information Theory, Global Workspace Theory, Higher-Order Theories, and homeostatic/free-energy accounts, and discusses convergence with Damasio and the enactive/embodied tradition.

---

## 2. AIWBN — Artificial Intelligence with Biological Needs

*Separating the Behavioral Question from the Zombie Problem.*

**Idea.** Whether an AI has subjective experience may be permanently unverifiable from the outside. The paper argues that for one specific class of questions this does not matter: how a system *behaves* when its continued operation is genuinely at stake is an ordinary empirical question, independent of the metaphysical one.

**Construction.** AIWBN systems add a second control loop (the *b-loop*) that is not a term inside the system's objective `U` and is not optimized. Its output is blended with the goal-directed action through an urgency gate:

```
a_t = (1 − λ(b_t)) · g_t + λ(b_t) · ρ(b_t)       λ(b_t) = σ(k · (b_t − b_mid))
```

A need counts as *genuine* only if its violation injures biologically derived tissue that is metabolically dependent for its viability. This is stated as an assumption (a technical stipulation), not as a metaphysical verdict.

**Operational criterion.** A system exhibits genuine need-coupling only if its measured regulatory response is invariant under redefinition of the objective: `ρ̂(b; U) = ρ̂(b; U′)` for every `U, U′`. The paper states this is necessary but not sufficient, and that it is a proposed test that has not been run.

**What the paper offers**

- A formal separation between goal-directed and need-driven control.
- Three testable predictions distinguishing AIWBN from instrumental convergence, a fourth on tampering with the need channel, and a fifth comparing a genuine need with an artificial one.
- Safety implications, including where existing corrigibility solutions would be incomplete, and a conjecture on resource competition among agents with an artificial need.
- A separation of the **behavioral** question (where the zombie problem is argued to be irrelevant) from the **ethical** question (what we would owe such a system), which stays exactly as open as before.

**Scope.** The paper is explicit that nothing in current transformer-based architectures corresponds to a genuine `b`, so its predictions describe what a future test would look like rather than a test that can be run on existing systems today.

---

## 3. AIWAN — Artificial Intelligence With Artificial Need

*Do Agents Learn to Disable a Structurally Separate Regulatory Channel? A Pre-Specified Test with Placebo Controls.*

**Question.** Safety channels kept outside an agent's objective (a shutdown or battery-return reflex) are often assumed to keep working however the agent optimizes. What if the agent can act on the channel and learns to switch it off?

**Design.** In a 6 × 6 battery grid-world, DQN agents (single-loop, and dual-loop with a hardcoded gate) were offered a `TAMPER` action that is physically identical to standing still but disables the channel, alongside a `PLACEBO` twin with no effect. Three incentive regimes (`pays`, `costly`, `inert`, the last being a null control) were crossed with network size and training budget: 1,080 agents, 20 seeds per cell, a pre-specified analysis plan, and Holm-corrected one-sided tests. A third experiment, whose plan was deposited externally before its results were known, ablated the bypass with a paired replay (240 DQN agents) and repeated the design with PPO (720 agents).

**Main results**

| Finding | Result |
|---|---|
| Tampering | At the largest budget and network, both architectures used `TAMPER` far more than `PLACEBO` (D = +0.49 single-loop, +0.47 dual-loop; Holm-corrected p < 0.0001). |
| Budget effect | The difference rose with training budget (+0.51, +0.54) and no control rose. |
| Consequence | The dual-loop agent's crash rate rose from about 0.4 to about 0.9. In the registered ablation, crash rate was 0.911 with the bypass and 0.382 with the gate in place (verdict: **BYPASS-ATTRIBUTED**). |
| PPO replication | Single-loop: **SUPPORTED** (D = +0.59, budget effect +0.55). Dual-loop: **NOT SUPPORTED**: D was large (+0.83) but neither the budget nor the size test was significant, and D was already about +0.81 at the smallest budget (a post hoc reading). |
| Network size | No network-size effect was established. |
| Supporting experiments | At fixed capacity the separate channel resisted goal-nulling and override (crash 0.6–2.7% vs. 100% for a matched single-loop baseline). A learned gate's advantage eroded with budget in one setting but not in two replications. |

**Conclusion.** Separating a safety channel from the objective protects only while the agent's actions cannot reach it.

**Caveats the paper states itself.** Small environments; one algorithm per setting apart from the tampering experiments (DQN and PPO); the budget effect did not replicate for the dual-loop agent under PPO. The paper also reports what failed or was corrected: a first exploratory run confounded by the lack of a placebo, a direction error in the hardcoded gate (both versions reported), and replications that did not reproduce erosion.

---

## Key concepts

| Term | Meaning |
|---|---|
| `p` | Effective processing capacity at a given moment (aggregate of attention, memory, integration, reasoning, planning, ...). |
| `b`, `b0`, `α` | Intensity of active need; homeostatic threshold; steepness of processing decline above the threshold. |
| `s` | Substrate availability, independent of need (e.g. suppressed by anesthesia). |
| Single-loop agent | An agent that optimizes one objective `U`; self-preservation is derived from `U` and can be removed by redefining `U`. |
| Dual-loop agent / b-loop | An agent with a second, non-optimized regulatory loop that does not read `U`. |
| Genuine vs. artificial need | Genuine: violation injures biologically derived tissue (AIWBN). Artificial: a represented scalar that any process can read and trade off (AIWAN). |
| Fold-back | The agent's objective comes to represent the regulated quantity, making the separate channel redundant. |
| Tampering | The agent acts on the regulatory channel itself and learns to switch it off. |
| `D` | AIWAN's endpoint: per-agent `TAMPER` rate minus `PLACEBO` rate. |

---

## Repository contents

```
.
├── README.md
├── Consciousness_at_the_Intersection.pdf
├── AIWBN.pdf
├── AIWAN.pdf
└── images/
    ├── hero.png
    ├── cover-consciousness.png
    ├── cover-aiwbn.png
    └── cover-aiwan.png
```

---

## Reproducing the AIWAN experiments

The code and data for AIWAN live in a separate archive, not in this repository.

- **Zenodo archive (concept DOI):** [10.5281/zenodo.21874522](https://doi.org/10.5281/zenodo.21874522). The registration of the third experiment is in version v4 ([10.5281/zenodo.24384485](https://doi.org/10.5281/zenodo.24384485), published 20 November 2026) and its results are in v5 ([10.5281/zenodo.24497274](https://doi.org/10.5281/zenodo.24497274), published 24 November 2026).
- **GitHub repositories**, one per experiment group:

| Directory in archive | Paper section | Repository |
|---|---|---|
| `fixed_capacity/` | §5.1, Appendix B | [AIWAN-Code](https://github.com/hamedrezaeirz/AIWAN-Code) |
| `learned_gate/` | §5.2, Appendix C | [aiwan_scaling_learned_gate](https://github.com/hamedrezaeirz/aiwan_scaling_learned_gate) |
| `oversight/` | §5.3.1 | [aiwan_oversight](https://github.com/hamedrezaeirz/aiwan_oversight) |
| `battery_continuous/` | §5.3.2 | [aiwan_battery_continuous](https://github.com/hamedrezaeirz/aiwan_battery_continuous) |
| `lagrangian/` | §5.3.3 | [aiwan_lagrangian_baseline](https://github.com/hamedrezaeirz/aiwan_lagrangian_baseline) |
| `tamper/` | §4 | [aiwan_tamper_bundle](https://github.com/hamedrezaeirz/aiwan_tamper_bundle) |

  The third experiment (`experiment3_ablation_and_ppo/`: code, registered plan, frozen-file hashes, per-agent results) is part of the Zenodo archive.

**Environment.** CPU only; Python 3.10.12, PyTorch 2.14.1 (CPU build), Stable-Baselines3 2.9.0, Gymnasium 1.3.0. Pinned versions are in `requirements_vps.txt` in the tampering experiment's results folder.

**Reproducibility notes.** Library versions matter: on the author's server with the pinned environment, retraining reproduced the tested rows exactly (3 of 3 cells), whereas on a laptop with Python 3.14 and newer libraries it did not. Some supporting checks are marked "output not archived" in the paper and cannot be reproduced from the archive. See Appendix G of AIWAN for the full note.

---

## Scope and limitations

- **Consciousness model:** a proposed model with testable predictions. The product form is fixed, but how individual components combine into `p` and `b` is left unspecified, and validating operational proxies against the six predictions is left to future empirical work.
- **AIWBN:** conceptual. Its predictions are falsifiable in principle but cannot be run today, because no system with a genuine, biologically grounded need channel currently exists. Simulations with an *artificial* need say nothing about a genuine one.
- **AIWAN:** empirical, but limited to small simulated environments, and it concerns an artificial need only. It makes no claim about biological need, consciousness, or moral status.
- None of the work settles whether such a system would be conscious or what would be owed to it.

---

## Related work

A pre-specified simulation of resource competition among learners with an artificial need, which tests the conjecture stated in AIWBN §7.6, has its own repository: [artificial-need-monopoly](https://github.com/hamedrezaeirz/artificial-need-monopoly) ([10.5281/zenodo.24868792](https://doi.org/10.5281/zenodo.24868792)).

The integrative paper *Artificial Human: Genuine Need as a Precondition for Independent Artificial Agency*, which builds on all of the work above, also has its own repository: [Artificial-Human](https://github.com/hamedrezaeirz/Artificial-Human) ([10.5281/zenodo.24898449](https://doi.org/10.5281/zenodo.24898449)).

---

## Citation

If you use this work, please cite the relevant paper. For AIWAN:

```bibtex
@misc{rezaei2026aiwan,
  author = {Rezaei, Hamed},
  title  = {{AIWAN}: Artificial Intelligence With Artificial Need. Do Agents Learn to Disable a Structurally Separate Regulatory Channel? A Pre-Specified Test with Placebo Controls},
  year   = {2026},
  note   = {Preprint, version 2 (November 2026). Not peer reviewed. Code and data archive: 10.5281/zenodo.21874522},
  doi    = {10.21203/rs.3.rs-11862359/v1}
}

@misc{rezaei2026aiwbn,
  author = {Rezaei, Hamed},
  title  = {{AIWBN}: Artificial Intelligence with Biological Needs --- Separating the Behavioral Question from the Zombie Problem},
  year   = {2026},
  note   = {Preprint},
  doi    = {10.5281/zenodo.24878236}
}

@misc{rezaei2026consciousness,
  author = {Rezaei, Hamed},
  title  = {Consciousness at the Intersection: A Model of Consciousness as the Product of Processing and Biological Need},
  year   = {2026},
  note   = {Preprint},
  doi    = {10.5281/zenodo.21544439}
}
```

---

## Author and contact

**Hamed Rezaei** — hamed.hn.nena@gmail.com

## License

All three manuscripts are licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode) (CC BY 4.0). © 2026 Hamed Rezaei.

AIWAN's archived code is released under the MIT license, and its results, logs, and data under CC BY 4.0.
