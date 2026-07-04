# AIEG.py — Technical Overview & Feature Index

Authoritative map of `AIEG.py`. Everything lives in one standard-library-only Python file
(~4,000 lines). This document indexes the architecture, the reusable engines, the engineering
toolkit, and all 69 roadmap capabilities with **what each one actually computes**.

For a user-facing intro and quick start, see [`README.md`](README.md). For the original vision
and the numbered 1–69 roadmap, see [`Projectgoal.md`](Projectgoal.md).

---

## Table of contents

1. [Architecture at a glance](#1-architecture-at-a-glance)
2. [Section map (where things live)](#2-section-map)
3. [Core numeric primitives](#3-core-numeric-primitives)
4. [Circuit simulators](#4-circuit-simulators)
5. [The engineering toolkit (`EEToolkit`)](#5-the-engineering-toolkit-eetoolkit)
6. [Natural-language router](#6-natural-language-router)
7. [Substrate engines (for the 69 capabilities)](#7-substrate-engines)
8. [The Symphony layer](#8-the-symphony-layer)
9. [The 69 roadmap capabilities](#9-the-69-roadmap-capabilities)
10. [Command-line & interactive interface](#10-command-line--interactive-interface)
11. [Self-test coverage](#11-self-test-coverage)
12. [Design invariants](#12-design-invariants)

---

## 1. Architecture at a glance

```
                      ┌────────────────────────────────────────────┐
   natural language → │  Router  →  EEToolkit  →  Deliverable       │  real EE work
   / menu / CLI       │                 │                           │
                      │        Circuit / ComplexCircuit /           │  3 real solvers
                      │        TransientCircuit (MNA, AC, TRAN)     │
                      ├────────────────────────────────────────────┤
                      │  RoadmapEngine.cap01..cap69                 │  all 69 roadmap
                      │        built on substrate engines           │  items, executable
                      ├────────────────────────────────────────────┤
                      │  Symphony (Void→Φ→Ω) + GeometricSymphony    │  framing layer
                      └────────────────────────────────────────────┘
```

Two layers, one file. The **engineering engine** does real physics; the **Symphony layer** is the
conceptual spine; the **69 capabilities** are the roadmap made executable, each returning the same
structured `Deliverable` object the toolkit uses.

---

## 2. Section map

| Section | Contents |
|---|---|
| 0 | Unit parsing (`parse_value`, `find_quantities`, `fmt_eng`) — "4.7k", "100nF", "20mA", "30 meters" |
| 1 | E12/E24/E96 standard component values + nearest-standard / window optimizers (LRU-cached grid) |
| 2 | Linear algebra — `_gaussian_eliminate` core, `solve_linear` (real), `solve_linear_c` (complex) |
| 3 | `Circuit` — DC Modified Nodal Analysis + SPICE netlist export |
| 4 | `Deliverable` — structured result container + renderer |
| 5 | `EEToolkit` — all closed-form + design-synthesis engineering methods |
| 6 | `Symphony`, `GeometricSymphony` — philosophy/framing layer |
| 6.5 | Substrate engines: `ComplexCircuit`, `TransientCircuit`, `TFIDFCorpus`, `KnowledgeGraph`, `GeneticOptimizer`, `ReliabilityEngine`, `MonteCarlo`, `ProvenanceChain`, `HypergraphRewriter`, `PhiIIT`, `gale_shapley`, `ElementaryCA`, `rule90_closed_form`, `LamportOTS` |
| 6.6 | `RoadmapEngine` — the 69 `capNN_*` capability methods |
| 6.7 | Registry & runner (`ROADMAP_METHODS`, `run_capability`, `list_roadmap`, `capabilities_selftest`) |
| 7 | `Router` — natural language → toolkit call |
| 8 | `AI_EE_Agent` — request processing + project log |
| 9 | `selftest()` — 33 engineering-math assertions |
| 10 | `demo()` |
| 11 | Interactive console (16 menu options) |
| 12 | Entry point / CLI dispatch |

---

## 3. Core numeric primitives

- **Unit parser** — SI prefixes (T…p), the electronics `M`=mega/`m`=milli convention, `meg`, and
  length words ("meters"), with category inference (V, I, R, C, L, freq, power, dB, length).
- **Engineering formatter** — numbers back to `4.7 kΩ`, `159.2 Hz`, `100 mW`.
- **E-series** — full E12/E24/E96 decade grids (memoized), nearest-standard snapping (nearest/up/down)
  and multiplicative search windows for real component optimization.
- **Linear solvers** — one Gaussian-elimination core with partial pivoting, shared by the real- and
  complex-valued solvers.

---

## 4. Circuit simulators

| Class | Domain | Method | Validation |
|---|---|---|---|
| `Circuit` | DC operating point | Modified Nodal Analysis; `.solve()`, `.spice_netlist()` | divider/ladder nodes vs hand calc |
| `ComplexCircuit` | AC steady state | phasor MNA; `.solve(f)`, `.bode(f0,f1,node)` | −3 dB & −45° at fc |
| `TransientCircuit` | Time domain | Backward-Euler companion models; R/C/L, `fn(t)` sources; `.simulate(tstop,dt)` | RC & RL step to <0.05 % at 1τ; RLC ringing |

The transient solver stamps a conductance-plus-history-current companion for each reactive element
every timestep (`C→g=C/dt`, `L→g=dt/L`) and re-solves — the same numerical-integration approach
SPICE uses for `.TRAN`.

---

## 5. The engineering toolkit (`EEToolkit`)

Each method returns a `Deliverable` (given values, the real equations, results, BOM, SPICE netlist,
warnings). All component values snap to E-series.

**Fundamentals:** `ohms_law`, `resistors_series`, `resistors_parallel`, `reactance`, `decibels`,
`wavelength`, `capacitor_energy`, `inductor_energy`, `awg_wire`.

**Passive design & analysis:** `voltage_divider`, `design_divider` (design → E-series optimize →
nodal-analysis verify), `led_resistor`, `rc_filter`, `rl_filter`, `rlc_resonance`, `rc_step_response`.

**Active & power design:** `opamp_noninverting`, `opamp_inverting`, `timer_555_astable`,
`timer_555_monostable`, `buck_converter`, `boost_converter`, `sallen_key_lowpass`, `bjt_bias`,
`zener_regulator`.

**Physical design:** `pcb_trace_width` (IPC-2221), `thermal_design` (heatsink Rθsa), `battery_life`.

**Simulation wrappers:** `transient_sim` (numerical RC with closed-form cross-check),
`ac_bode` (ASCII Bode magnitude plot with the −3 dB point marked).

---

## 6. Natural-language router

`Router.handle(text)` maps free English to the right toolkit call by extracting quantities and
keyword-matching. It recognizes converters, active/passive filters, transistor bias, zener
regulators, PCB traces, thermal, battery, transient/Bode simulators, dividers, LEDs, 555s, op-amps,
resonance, reactance, energy, wavelength, AWG wire, and an Ohm's-law fallback.

> Ordering note: the buck/boost rule is checked **before** the divider rule, because "converter"
> contains "convert" (which the divider fallback also matches).

---

## 7. Substrate engines

Small, real, dependency-free algorithms the 69 capabilities are built from:

| Engine | What it is |
|---|---|
| `TFIDFCorpus` | Term-frequency/inverse-document-frequency index with cosine-similarity retrieval |
| `KnowledgeGraph` | Directed labelled graph with real BFS path traversal (components → equivalents → failure modes → standards) |
| `GeneticOptimizer` | Real generational GA: tournament selection, blend crossover, Gaussian mutation, elitism |
| `ReliabilityEngine` | Arrhenius acceleration factor, MTBF, Weibull reliability/hazard |
| `MonteCarlo` | Deterministic-seeded tolerance/risk sampler with percentile stats |
| `ProvenanceChain` | SHA-256 hash-linked (Merkle-style) provenance ledger with tamper verification |
| `HypergraphRewriter` | Netlist-as-hypergraph with real series/parallel rewrite rules and boundary-node protection |
| `PhiIIT` | IIT-style integrated-information proxy via conditional per-state divergence at the minimum-information partition |
| `gale_shapley` | Classic deferred-acceptance stable matching |
| `ElementaryCA` + `rule90_closed_form` | Wolfram elementary cellular automata + the exact Lucas'-theorem Rule-90 closed form |
| `LamportOTS` | Hash-based one-time signatures (quantum-resistant) |

---

## 8. The Symphony layer

- `Symphony` — `Void → Distinction → Φ recursion`. `phi()` grows a self-referential structure over
  a bounded frontier (strictly increasing, safe for unlimited iterations); `run_iterations()` shows
  the growth counter; a dictionary defines the Symphony language terms.
- `GeometricSymphony` — 0-D focal points → π-circles → higher-dimensional cross-sections → fractal
  zoom.

Several roadmap capabilities (47, 51, 57) use the Symphony recursion directly as their computational
substrate (branch management, capability-explosion monitoring, Aitken convergence extrapolation).

---

## 9. The 69 roadmap capabilities

Every item from `Projectgoal.md`, implemented in `RoadmapEngine`. **What each actually computes:**

| # | Item | Real technique used |
|---|---|---|
| 1 | Data & Knowledge Foundation | TF-IDF retrieval + knowledge-graph BFS |
| 2 | AI/ML Architecture & Training | logistic neuron trained by gradient descent on a logic gate |
| 3 | Software & Simulation Tools | complex-MNA `.AC` sweep of an RC (SPICE-equivalent) |
| 4 | Hardware & Physical Capabilities | thermal network solved as a real circuit (T↔V, heat↔I) |
| 5 | Infrastructure, Safety & Ops | process Cpk, MTBF, HMAC-SHA256 integrity token |
| 6 | Advanced Optimization | multi-objective genetic algorithm (error + power) |
| 7 | Manufacturing & QC | sample mean/σ, Cp/Cpk process capability |
| 8 | Supply Chain & Economics | landed-cost + lead-time vendor scoring |
| 9 | Interpretability & Trust | Monte-Carlo tolerance stack-up + confidence interval |
| 10 | Advanced Domains (RF) | wavelength, half-wave dipole & quarter-wave monopole |
| 11 | Security, Privacy & Ethics | HMAC firmware authentication + constant-time compare |
| 12 | Evaluation & Benchmarking | wall-clock timing vs human baseline (speed-up factor) |
| 13 | Physical AI / Embodiment | 2-link arm forward kinematics |
| 14 | Deployment & Lifecycle | SPC z-score drift detection over telemetry |
| 15 | Safety & Certification | FMEA — RPN = severity × occurrence × detection |
| 16 | Ecosystem Integration | PLM/ERP schema field-mapping validation |
| 17 | Human/Org & Strategic | weighted KPI scorecard |
| 18 | Niche Technical | Johnson-Nyquist thermal noise floor |
| 19 | Long-Term Archival | SHA-256 hash-chained provenance ledger + verify |
| 20 | Quantum & Post-Quantum | Lamport hash-based signature (sign/verify/reject) |
| 21 | Sustainability | cradle-to-gate CO₂e LCA + circularity score |
| 22 | Psychological/Socio-Technical | over-/under-reliance trust-calibration metrics |
| 23 | Meta-Level Self-Improvement | TF-IDF coverage-gap analysis → research priorities |
| 24 | Geopolitical/Macro Risk | Monte-Carlo weighted supply-chain risk index |
| 25 | AI Self-Hosting Substrate | energy-per-MAC power comparison across substrates |
| 26 | Generative IP & Novelty | prior-art TF-IDF novelty score |
| 27 | Existential & Alignment | exhaustive corrigibility (honors-shutdown) proof |
| 28 | Psychometric/Human Perf. | NASA-TLX workload → autonomy handoff level |
| 29 | Standards Engagement | IEC 60664 creepage/clearance pre-audit |
| 30 | Temporal/Multi-Gen Design | logic-level bridging ratios across generations |
| 31 | Ethical Sourcing | multi-criteria weighted sourcing score |
| 32 | Space & Extreme Env. | orbital velocity/period + CTE-mismatch stress |
| 33 | Meta-Learning Curriculum | weakness-priority knapsack under a time budget |
| 34 | Legal Personhood/Liability | actuarial expected-liability + insurance reserve |
| 35 | Talent Marketplace | Gale-Shapley stable task↔expert matching |
| 36 | Cross-Pollination | biology→EE analogy knowledge-graph traversal |
| 37 | Crisis & Resilience | grid-loss circuit re-solve + backup runtime |
| 38 | Cultural/Regional Adaptation | mains/plug/certification localization table |
| 39 | Self-Repair Hardware | redundant-path fault injection, Vout deviation |
| 40 | Multi-Gen Knowledge | hash-chained design-rationale lineage |
| 41 | Bio-Inspired Scaling | ant-colony optimization (real stigmergic update) |
| 42 | Cosmic-Scale | lunar solar power budget + night battery sizing |
| 43 | Temporal Economics | NPV + straight-line depreciation schedule |
| 44 | Narrative & Storytelling | prose generation from a structured Deliverable |
| 45 | Metacognitive Self-Awareness | IIT-Φ integration proxy over a gate network |
| 46 | Dream State / Incubation | GA + design-freedom sweep surfacing equivalents |
| 47 | Multi-Verse Branching | spawn/prune design branches under constraints |
| 48 | Transcendental Measurement | IIT-Φ on a denser 4-node feedback network |
| 49 | Archetypal Pattern Recognition | archetype-library TF-IDF retrieval |
| 50 | Zero-Point / Vacuum Energy | **Casimir force** (real physics) + validation gate |
| 51 | Singularity Preparedness | Symphony growth-ratio acceleration monitor |
| 52 | Akashic Record | content-addressable nearest-neighbor design memory |
| 53 | Time Crystal | driven subharmonic (period-doubling) signature |
| 54 | Collective Unconscious | hypergraph motif rewriting |
| 55 | Panpsychist Modeling | sandboxed IIT-Φ (labelled: integration ≠ sentience) |
| 56 | Retrocausal Design | future-spec-first backward solving (C from target fc) |
| 57 | Omega Point Alignment | Aitken Δ² convergence extrapolation |
| 58 | Holographic Principle | **Bekenstein bound** information ceiling |
| 59 | Simulation-Hypothesis Debugging | chi-square randomness/artifact test |
| 60 | Mathematical Universe | Gödel prime-power encode/decode round-trip |
| 61 | Many-Worlds Branch Mgmt | **Born-rule** \|amplitude\|² branch weights |
| 62 | String-Theory Interconnects | complex-MNA of a 3D compact via (parasitic L/C) |
| 63 | Gödelian Incompleteness | Turing diagonal — oracle provably wrong at its own index |
| 64 | Dark Matter/Energy Sensing | cryogenic noise-floor SNR budget |
| 65 | Boltzmann-Brain Mitigation | observer-selection z-score sanity check |
| 66 | Eternal Inflation Adaptation | **Friedmann** matter vs de Sitter scale factors |
| 67 | Ruliad Exploration | exhaustive 256-rule elementary-CA complexity search |
| 68 | Hypergraph Rewriting | netlist series/parallel reduction (boundary-safe) |
| 69 | Computational Irreducibility | Rule-90 closed form verified vs sim across the light-cone (256/256), Rule-30 chaos |

Speculative items (50, 55, 58, 61, 66, …) are **grounded sandboxed models** — real, textbook
math/physics behind explicit validation-gate warnings — never claims of literal exotic hardware.

---

## 10. Command-line & interactive interface

```
python3 AIEG.py                    interactive console
python3 AIEG.py --selftest         33 math checks + all 69 capabilities (100/100)
python3 AIEG.py --demo             example deliverables (incl. buck, Sallen-Key, transient, Bode)
python3 AIEG.py --roadmap          list all 69 capabilities
python3 AIEG.py --capability N     run capability N (1-69)
python3 AIEG.py --capabilities     run all 69
python3 AIEG.py "<request>"        one-shot natural-language request
python3 AIEG.py --help             usage
```

Interactive menu: options **1–9** engineering, **15** power/analog design, **16** simulators,
**10–13** Symphony, **14** roadmap browser, **0** exit.

---

## 11. Self-test coverage

`--selftest` runs two suites, both required to pass:

- **33 engineering-math checks** — unit parsing, E-series snapping, Ohm's law, series/parallel,
  divider math + simulator-verified design, LED resistor, RC/RLC/reactance, 555, op-amp, the DC
  MNA solver (2- and 3-node), the transient RC & RL step (vs analytic) and Bode fc, buck & boost
  duty, Sallen-Key fc, zener Rs, thermal Rθsa, PCB trace width, battery runtime, the IIT-Φ proxy
  (integrated > 0, modular == 0), and an end-to-end router request.
- **69 capability checks** — every `capNN_*` runs without error and renders real content.

Result: **100/100**, exit code 0.

---

## 12. Design invariants

- **Single file, standard-library only.** No pip, no numpy — `python3 AIEG.py` runs anywhere.
  Complex linear algebra, FFT-free DSP, retrieval, and crypto are all hand-rolled in pure Python.
- **Introspective registry.** `ROADMAP_METHODS` is discovered by regex over method names, so it can
  never drift from what's implemented (asserted == 69 at import).
- **Grounded outputs.** Every number is computed; the self-test asserts them. Output-quality
  invariants are guarded (e.g. the IIT-Φ proxy must read >0 for integrated networks and 0 for
  modular ones; the Gödel capability must exhibit the guaranteed diagonal contradiction).
- **`ReferenceCode/` is reference only** — surveyed for patterns, never imported.
