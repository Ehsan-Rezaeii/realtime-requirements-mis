# Real-Time Requirements Consistency Checking and MIS Extraction

[![Python tests](https://github.com/Ehsan-Rezaeii/realtime-requirements-mis/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Ehsan-Rezaeii/realtime-requirements-mis/actions/workflows/tests.yml)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ehsan-Rezaeii/realtime-requirements-mis/blob/main/notebooks/FINAL_COLAB.ipynb)

**A reproducible formal methods prototype for detecting conflicting temporal requirements and explaining their inconsistency using Python and the Z3 SMT solver.** It encodes five temporal patterns over bounded, discrete Boolean traces, compares fresh-solver and incremental consistency checking, and implements four methods for extracting a Minimal Inconsistent Subset (MIS).

**Research question:** Can incremental SMT solving and unsatisfiable-core-guided conflict extraction reduce the cost of requirements analysis while preserving the correctness and minimality of the reported conflicts?

**Main finding:** On the recorded study, incremental checking achieved **1.70–3.17× median paired speedups** over fresh-solver checking on successfully paired cases in the synthetic mixed-pattern scaling family. Core-guided extraction returned a valid MIS in **8 of 10 runs with 5,000 requirements**, while the other three extraction methods timed out in all ten runs at that size. All **744 returned MIS candidates** passed minimality validation. These are descriptive results for the evaluated bounded models, not evidence of universal or industrial superiority.

## Study at a glance

| Property | Recorded design or evidence |
|---|---|
| Temporal requirement language | 5 patterns over Boolean signals |
| Consistency checking | Fresh Z3 solver vs. assumption-based incremental solver |
| MIS extraction | Non-incremental deletion, incremental deletion, core-guided deletion, QuickXplain |
| Benchmark cases | **58** distinct cases, including 28 scenario–horizon combinations |
| Experimental scale | **12–5,000 requirements**, injected conflicts of size 2–4 |
| Main experiment | **2,360 runs**; 2,250 successful, 110 timeouts |
| Correctness evidence | **744 validated MIS runs**, 329 successful independent logical checks, 0 disagreements |
| Software verification | **25 passing tests** in the recorded local run; Python 3.12 CI workflow |

The repository preserves raw results, configurations, input hashes, failure logs, analysis scripts, and generated figures. The prototype runs on CPU and requires neither an LLM nor a paid API.

## Measured results

### Consistency checking and scalability (RQ1, RQ5)

Incremental SMT reuses the encoded requirements across subset queries. The benefit is particularly relevant when checking several related subsets, rather than a single isolated satisfiability query.

![Measured paired speedup of incremental consistency checking](results/final/figures/rq1_speedup.png)

At 5,000 requirements, the incremental consistency checker completed **6/10** attempts, compared with **0/10** for the fresh-solver baseline. For MIS extraction on the same mixed-pattern scaling family, the core-guided and QuickXplain methods both completed all ten attempts at 2,000 requirements; only the core-guided method completed any at 5,000.

![Measured MIS extraction scalability](results/final/figures/rq5_scalability.png)

[Consistency timings](results/final/summary/rq1_timing.csv) · [Paired speedups](results/final/summary/paired_speedups.csv) · [Scalability data](results/final/summary/rq5_scalability.csv) · [Timeout and success-rate figure](results/final/figures/rq5_status.png)

### MIS extraction performance and correctness (RQ2, RQ3)

For the 60-requirement mixed-pattern case (`N=5`, planted MIS size 3), all four methods completed all ten attempts. The following are measured medians; extraction wall time includes construction and solving, but excludes separately timed MIS validation.

| Method | Median extraction time | Median solver calls | Valid MIS runs (all UNSAT cases) | Exact injection recovery (per injected run) |
|---|---:|---:|---:|---:|
| Non-incremental deletion | 670.0 ms | 61 | 156/210 | 106/160 (66.25%) |
| Incremental deletion | 51.6 ms | 61 | 180/210 | 130/160 (81.25%) |
| **Core-guided deletion** | **34.7 ms** | **4** | **208/210** | **158/160 (98.75%)** |
| QuickXplain | 41.8 ms | 27 | 200/210 | 150/160 (93.75%) |

The first two numeric columns describe the single 60-requirement case; the last two summarize the entire MIS experiment. All four methods returned a three-member MIS on every successful run of that case.

Across the full study, all 744 returned MIS candidates were valid and inclusion-minimal. This is **100% validity among returned candidates**, not 100% success across all scheduled UNSAT attempts (744/840). The core-guided method recovered the exact planted conflict at least once in **16/16 distinct injected cases**. Repeated recovery of the same conflict is counted separately at run level.

[Extraction timings and MIS sizes](results/final/summary/rq2_mis_timing_and_size.csv) · [Correctness and injection recall](results/final/summary/rq3_correctness.csv) · [All run statuses](results/final/summary/run_status.csv)

### Effect of the time horizon (RQ4)

| Scenario | `N=2` | `N=3` | `N=4` and larger tested bounds |
|---|---|---|---|
| Late conflict | SAT | UNSAT | UNSAT |
| Boundary delay | UNSAT | UNSAT | SAT |

A conflict becomes visible when a fixed observation at step 3 enters the trace. Conversely, extending the horizon can make a previously impossible delayed response feasible. These examples demonstrate why bounded satisfiability must be interpreted using the specified finite-trace semantics.

[Horizon status data](results/final/summary/rq4_status.csv) · [Horizon-effect figure](results/final/figures/rq4_status.png)

## How the checker works

```mermaid
flowchart LR
    A[JSON requirements] --> B[Bounded Boolean encoding]
    B --> C[Z3 consistency check]
    C -->|SAT| D[Consistent within horizon]
    C -->|UNSAT| E[MIS extraction]
    E --> F[Validate inconsistency and minimality]
    F --> G[Conflicting requirement IDs]
    C -->|UNKNOWN / timeout| H[Inconclusive result]
```

### Temporal model

Time is represented by integer sample indices `0, …, N` (a trace of length `N+1`). The checker converts temporal conditions into finite conjunctions, disjunctions and implications over time-indexed Boolean variables.

| Pattern | Meaning |
|---|---|
| `invariant` | A signal must be true at every step. |
| `absence` | A signal must be false at every step. |
| `response` | Whenever a trigger is true, the target must occur within its deadline. |
| `recurrence` | A signal must occur at least once in every complete window of the specified length. |
| `bounded_delay` | A triggered response must occur between its minimum and maximum delays. |

Observations are fixed background constraints, not removable requirements. A triggered response must fit inside the finite horizon, and an inactive trigger can satisfy a response vacuously. See the [formal pattern semantics](docs/TEMPORAL_PATTERNS.md) for precise boundary behavior.

### Conflict extraction

An **unsat core** is a sufficient explanation of unsatisfiability, but it need not be minimal. An **MIS** (also called a Minimal Unsatisfiable Subset, or MUS) is inconsistent, while removing any one member makes it satisfiable under the same observations.

The default `core` method obtains a Z3 unsat core and removes redundant requirements through repeated subset checks using activation literals. The other paths provide fresh-solver deletion, incremental deletion without a core, and recursive QuickXplain. Every reported MIS is checked with a fresh solver for membership, inconsistency, and satisfiability after each single deletion. A separate direct Python trace evaluator provides additional logical checks without using the Z3 solving API.

The tool extracts **one inclusion-minimal conflict**, not necessarily a minimum-cardinality conflict or every conflict in the input.

## Install and try the checker

**Requirements:** Python 3.12 recommended (the recorded test environment), Git, and CPU only. The experiment dependencies are pinned in [`requirements.txt`](requirements.txt), including `z3-solver==4.15.4.0`.

```bash
git clone https://github.com/Ehsan-Rezaeii/realtime-requirements-mis.git
cd realtime-requirements-mis
python3 -m venv .venv
source .venv/bin/activate
bash setup.sh
bash scripts/run_project.sh demo
bash scripts/run_project.sh test
```

On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1`, install with `python -m pip install -r requirements.txt`, and run tests using `$env:PYTHONPATH="src"` followed by `python -m unittest discover -s tests -v`. The full study's Linux resource limits do not apply identically on Windows.

### Example: explain conflicting requirements

The committed [manual example](benchmarks/manual/custom_mis3_conflict.json) models an overheating signal that must recur, a cooler that must respond within one step, and a requirement forbidding the cooler from ever turning on. The file also contains three unrelated, compatible requirements.

```bash
python run.py check --input benchmarks/manual/custom_mis3_conflict.json --method core
```

Expected logical output (illustrative, not a new benchmark measurement):

```text
Case: custom_mis3_conflict
Rules: 6 N: 5 Consistency: unsat
MIS: ['R1', 'R2', 'R3']
MIS size: 3
MIS valid: True
```

Generate a seeded synthetic dataset or check a satisfiable example:

```bash
python run.py generate --size 60 --mis-size 4 --N 5 --seed 17 --variant varied --output benchmarks/generated/sample.json
python run.py check --input benchmarks/generated/sample.json --method quickxplain
python run.py check --input benchmarks/manual/custom_sat_all_patterns.json
```

The CLI also supports `--sat` for generation, `--style simple` for single-signal background rules, and `--timeout-ms` for the per-query checking budget.

## Reproduce and verify the study

The [experimental protocol](docs/EXPERIMENT_GUIDE.md) defines the same inputs and budgets for compared methods: **10 repeats**, solver seed 17, **700 ms per query**, **3 s per isolated operation**, and a **768 MiB Linux address-space limit**. RQ1 uses identical subset-query batches for both checkers; RQ2–RQ5 examine extraction, correctness, horizon effects and scale. The full configuration is in [`experiments/final.json`](experiments/final.json).

Run from the repository root, using fresh destinations to preserve the committed evidence:

```bash
bash scripts/run_project.sh pilot results/my-pilot
bash scripts/run_project.sh full results/my-final
```

These commands execute the study, run independent validation and generate CSV summaries and figures. The runner writes atomic per-run records and supports resuming with the same destination, inputs, configuration and compatible environment. Use a new destination when the environment changes.

To regenerate analysis from the published results or validate them separately:

```bash
python analysis/analyze_results.py --study results/final
python scripts/validate_study.py --study results/final --output results/my-validation.csv
```

The first command regenerates the committed study's analysis outputs. The saved [environment manifest](results/final/environment.json) records the configuration, tool versions, execution environment, source revision and hashes. The study's timeouts remain in the raw data; timing summaries and paired speedups use successful runs, with completion rates reported separately.

**Google Colab:** The [notebook](notebooks/FINAL_COLAB.ipynb) provides installation, demo, tests, pilot analysis and an optional full study (`RUN_FULL = True`). It supports a Git revision or an extracted project ZIP. Set `SAVE_TO_DRIVE = True` before running the pilot if persistent storage is needed. Its cells were verified in local Jupyter on Linux; execution on hosted Colab and Drive integration have not been independently verified in the recorded evidence.

The [GitHub Actions workflow](.github/workflows/tests.yml) is configured to install dependencies, run unit tests and execute the demo on Python 3.12; it does not rerun the full scientific study. See the [recorded test log](results/validation/test_log.txt) and [validation report](docs/VALIDATION_REPORT.md).

## Evidence and repository guide

| Resource | Contents |
|---|---|
| [Source code](src/team3fm/) | Temporal encoding, solver interfaces, MIS algorithms, generator and CLI |
| [Benchmark manifest](benchmarks/manifest.csv) | Manual, synthetic and public-subset input provenance |
| [Experiment configuration](experiments/) | Pilot and final study settings |
| [Raw measurements](results/final/raw/) · [Failure log](results/final/logs/failures.csv) | Per-run outcomes, times, conflict IDs and failures |
| [Summary tables](results/final/summary/) · [Figures](results/final/figures/) | Measured results for RQ1–RQ5 |
| [Independent validation](results/validation/independent_validation.csv) · [Tests](tests/) | Logical checks and unit/integration test suite |
| [Reproducibility guide](docs/REPRODUCIBILITY.md) | Environment capture, resume behavior and execution instructions |
| [External baseline verification](docs/BASELINE_VERIFICATION.md) | FRET and Hanfor checks, semantic differences and unavailable comparisons |
| [Technical report (Persian, PDF)](reports/FINAL_REPORT_FA.pdf) · [Source](reports/FINAL_REPORT_FA.md) | Full methodology, findings and discussion |
| [Final handoff](FINAL_HANDOFF.md) | Delivered evidence and remaining academic requirements |

## Limitations and interpretation

- **Bounded semantics:** only five global temporal patterns, Boolean signals and discrete finite traces are modeled. SAT is not a guarantee of unbounded realizability or correctness of an implemented system. Vacuity and end-of-horizon effects are possible.
- **Benchmark representativeness:** synthetic cases mostly have separable components and planted conflicts; the public data consists of two small adapted subsets (four representative requirements), not an industrial-scale corpus.
- **Timing and inference:** ten timing repeats do not create ten independent benchmark cases. The exploratory Wilcoxon comparisons on five 30-requirement synthetic cases had Holm-adjusted `p=0.25`; no general statistical superiority is established. Failed attempts are retained rather than hidden.
- **External tools:** FRET translation and two small Hanfor checks were performed, but their semantics are not interchangeable with this model. A like-for-like external timing comparison and Ultimate ReqAnalyzer execution remain unavailable. MARCO enumeration is outside the implemented scope.
- **Validation scope:** the independent evaluator uses bounded enumeration of free Boolean variables per component and can return `not_checked` when its search limit is exceeded. The saved study contains 329 successful logical checks and no such undecided checks; this is evidence for these cases, not a proof of the implementation for arbitrary inputs.

## References and portfolio context

Developed collaboratively as a **Formal Methods course project (Team 3)**, this prototype extends the portfolio's focus on reproducible computational experiments into SMT-based requirements analysis and logical conflict diagnosis.

Relevant tools and methodological references:

- [Z3 theorem prover](https://github.com/Z3Prover/z3) — SMT solving, assumptions and unsatisfiable cores.
- Junker (2004), *QuickXplain: Preferred Explanations and Relaxations for Over-Constrained Problems* — recursive conflict extraction.
- [NASA FRET](https://github.com/NASA-SW-VnV/fret) and [Hanfor](https://github.com/ultimate-pa/hanfor) — related formal requirements analysis tools and sources of adapted examples.
- [Project references](docs/REFERENCES.md) and [dataset provenance guide](docs/DATASET_GUIDE.md).

Related portfolio work: [Search-Based Test Generation](https://github.com/Ehsan-Rezaeii/search-based-test-generation) explores execution-based software testing; [Metaheuristics Lab](https://github.com/Ehsan-Rezaeii/metaheuristics-lab) provides reusable optimization algorithms. This project is a separate SMT-based study and does not depend on the optimizer library.
