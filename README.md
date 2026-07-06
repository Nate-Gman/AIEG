# AIEG — Symphony AI Engineering Generator

A single, self-contained Python program (`AIEG.py`, ~11,200 lines, **standard library only —
no pip installs, no numpy**) that pairs a real multi-discipline engineering compute engine with the
"Symphony" philosophical framing (Void → Distinction → Φ recursion → Ω), and implements **all
69 numbered items** from the project roadmap in [`Projectgoal.md`](Projectgoal.md) as real,
runnable capabilities.

Nothing in the engineering half is faked: every number is derived from a closed-form equation or
solved from a circuit matrix, and `--selftest` verifies the results against known-good values.

> See [`Overview.md`](Overview.md) for the full technical feature index.

---

## Quick start

No installation. Requires **Python 3.8+** only.

```bash
python3 AIEG.py                       # interactive console (menu-driven)
python3 AIEG.py --selftest            # verify all math + all 69 capabilities (138/138 + 69/69)
python3 AIEG.py --demo                # print example engineering deliverables
python3 AIEG.py --roadmap             # list all 69 roadmap capabilities
python3 AIEG.py --capability 6        # run one roadmap capability by number (1-69)
python3 AIEG.py --capabilities        # run and print all 69
python3 AIEG.py "design a 12V to 5V divider"   # one-shot natural-language request
```

---

## What it can do

### 1. Real multi-discipline engineering compute engine

**Three real circuit simulators** (all pure-Python, all validated in the self-test):

| Solver | What it does |
|---|---|
| `Circuit` | DC operating point via **Modified Nodal Analysis** — the same math SPICE uses. Emits real SPICE netlists. |
| `ComplexCircuit` | **AC / phasor** steady-state analysis with a `.bode()` logarithmic frequency sweep (R→1/R, C→jωC, L→1/jωL). |
| `TransientCircuit` | **Time-domain `.TRAN`** using Backward-Euler companion models. Matches closed-form RC/RL step responses to <0.05 % at one time constant. |

**144 engineering methods** across 15+ disciplines, each returning a structured `Deliverable`
with given values, the actual equations used, results, a bill of materials, a SPICE netlist,
and engineering warnings:

- **Electronics fundamentals** — Ohm's law / power, series & parallel resistance, reactance, dB,
  wavelength, capacitor / inductor stored energy, AWG copper-wire resistance & ampacity.
- **Passive design** — voltage divider (design → E-series optimize → simulate → verify), LED
  current-limiting resistor, RC / RL / RLC filters & resonance (Q, bandwidth), RC step response.
- **Active & power design** — non-/inverting op-amp gain, 555 astable & monostable timers,
  **buck** and **boost** switching converters, **Sallen-Key** 2nd-order active filters,
  **BJT** voltage-divider bias, **zener** shunt regulators, **flyback** (isolated DCM SMPS),
  **LDO** regulators, **transformer** design, **MOSFET** switch loss, **charge pump** (Dickson),
  **rectifier** (bridge + filter cap), **crystal oscillator** (load cap), **RC snubber**,
  **EMI filter** (CM choke + X/Y caps), **TVS protection**, **controlled impedance** (microstrip/
  stripline), **power sequencing** (RC-delayed enable chain).
- **Analog design** — **differential amplifier** (BJT long-tailed pair, CMRR), **current mirror**,
  **window comparator** (threshold resistor chain), **precision rectifier** (op-amp full-wave),
  **instrumentation amplifier** (3-op-amp, R_gain), **level shifter** (BSS138 MOSFET),
  **Bode plot analysis**, **lead-lag compensator**, **PID controller**, **second-order system**.
- **Physical design** — **PCB trace width** (IPC-2221), **heatsink / thermal** sizing (junction
  temperature, required Rθsa), **battery runtime**, **battery bank sizing** (off-grid).
- **Simulation** — numerical RC **transient** (with closed-form cross-check) and **AC Bode** sweep
  rendered as an ASCII magnitude plot with the −3 dB cutoff marked.
- **Mechanical** — beam bending (cantilever/simply-supported), gear train, bearing life (L10),
  spring design (Wahl factor), shaft torsion, vibration analysis (SDOF), belt drive, column
  buckling (Euler), stress-strain, thermal expansion, bolted joint, weld design, fatigue S-N,
  fracture mechanics (K_I), wave deformation (elastic foundation).
- **Aerospace** — wing aerodynamics (lift/drag), rocket engine (Isp), orbital mechanics (Kepler),
  Hohmann transfer, propeller design.
- **Thermodynamics** — Carnot cycle, Rankine cycle, Otto cycle, Brayton cycle, refrigeration
  cycle, heat exchanger (LMTD), heat conduction (Fourier).
- **Fluid dynamics** — pipe flow (Darcy-Weisbach), pump power, open channel, orifice flow
  (Bernoulli), hydrostatic pressure, Darcy groundwater flow, pipeline flow (Weymouth).
- **Chemical** — CSTR reactor, PFR reactor, distillation (McCabe-Thiele), nuclear reactor
  criticality, mass transfer (Fick's law).
- **Civil/structural** — seismic response (ASCE 7), tunnel support, crane load, railway curve
  (cant), fire load, explosion venting (NFPA 68), wind load (ASCE 7).
- **Environmental** — air dispersion (Gaussian plume), water treatment, mine ventilation,
  irrigation design.
- **Renewable energy** — solar panel sizing, wind turbine, hydroelectric power, geothermal power,
  fuel cell, wave energy, thermoelectric generator.
- **Biomedical** — biomedical filter (ECG), drug dosing (pharmacokinetics), blood flow
  (Poiseuille).
- **Optics** — thin lens, fiber optic loss, diffraction grating, laser beam (Gaussian).
- **Acoustics** — sound power level, reverberation time (Sabine).
- **Manufacturing** — CNC milling (cutting parameters), packaging drop test.
- **Marine** — ship stability (metacentric height), mooring design (chain catenary).
- **Automotive** — vehicle braking distance.
- **HVAC** — psychrometrics, cooling load (RTSM), HVAC duct sizing.
- **Petroleum** — well inflow performance (IPR).
- **Food engineering** — thermal sterilization (D-value, F-value).
- **Materials** — laminate composite (CLT ABD matrix), rock mechanics (Hoek-Brown).
- **Robotics** — 2-link planar arm kinematics.
- **Textile** — yarn count (tex/denier/Ne).
- **EM/EMC** — EM shielding effectiveness (Schelkunoff).
- **Suspension** — suspension design (spring-damper).

Everything snaps to real **E12 / E24 / E96** standard component values where applicable.

### 2. The Symphony layer

The philosophical framing kept intact from the project's origin: `Void → Distinction → Φ
recursion → Ω (Symphony)`, a growth-counter demonstration of self-referential recursion, a
geometric layer (0-D focal points → π-circles → higher-D cross-sections → fractal zoom), and a
dictionary of the Symphony language. It's the conceptual spine the 69 capabilities hang from.

### 3. All 69 roadmap capabilities

Every numbered item in `Projectgoal.md` — from the practical (data foundation, ML architecture,
manufacturing QC, supply chain, safety certification, sustainability) through the speculative
outer layers (quantum, cosmology, integrated-information/consciousness proxies, ruliad,
Gödelian incompleteness, hypergraph rewriting, computational irreducibility) — is a real,
executable `RoadmapEngine.capNN_*` method backed by a **genuine algorithm or textbook formula**,
not templated text.

The speculative items are implemented as explicitly-labelled, sandboxed models built on real,
grounded math/physics — e.g. the Casimir force (item 50), the Bekenstein bound (58), Born-rule
branch weights (61), the Friedmann scale factor (66), Lucas'-theorem cellular automata (67, 69),
and an IIT-style integrated-information proxy (45, 48, 55) — each behind a validation-gate note.

Browse them with `--roadmap`, run one with `--capability N`, or use menu option 14.

---

## Interactive menu

```
ENGINEERING (real physics, real simulator)
  1. Natural-language request        2. Ohm's law / power solver
  3. Design a voltage divider        4. LED resistor
  5. RC / RL / RLC filter & resonance  6. 555 timer
  7. Op-amp gain                     8. Build & solve a custom circuit (nodal analysis)
  9. More tools (reactance, energy, dB, wire, wavelength)
 15. Power/analog design (buck, boost, Sallen-Key, BJT, zener, PCB trace, thermal, battery,
     flyback, LDO, rectifier, transformer, MOSFET, impedance, crystal, snubber, current source,
     EMI filter, diff amp, charge pump, TVS, window comparator, precision rectifier, in-amp,
     level shifter, power sequencing)
 16. Simulators (transient .TRAN + AC Bode sweep)
 17. Advanced design (90+ cross-discipline tools: mechanical, aerospace, thermo, fluid,
     chemical, civil, environmental, renewable, biomedical, optics, acoustics, manufacturing,
     marine, automotive, HVAC, petroleum, food, materials, robotics, textile, and more)
SYMPHONY
 10. Run Φ iterations   11. Geometry   12. Dictionary   13. List deliverables
ROADMAP
 14. Browse / run any of the 69 capabilities            0. Exit
```

---

## Example

```
$ python3 AIEG.py "buck converter 12V to 5V 2A"

  ENGINEERING DELIVERABLE — Buck Converter (step-down) — design
  GIVEN
    • Vin 12 V   • Vout 5 V   • Iout 2 A   • fsw 500 kHz   • ripple 30% of Iout
  ANALYSIS (real physics)
    D = Vout/(Vin·η);  L = (Vin−Vout)·D/(fsw·ΔIL);  Cout = ΔIL/(8·fsw·ΔVout)
  RESULTS
    ► Duty cycle D        46.3 %
    ► Inductor L          11 µH (calc 10.8 µH)
    ► Peak inductor curr  2.3 A
    ► Output cap Cout     3 µF (calc 3 µF)
  BILL OF MATERIALS
    L1   Inductor  11 µH  Isat ≥ 3 A
    Cout Capacitor 3 µF   low-ESR, V-rating ≥ 2×Vout
```

```
$ python3 AIEG.py "otto cycle 10"

  ENGINEERING DELIVERABLE — Otto Cycle — Air-Standard
  GIVEN
    • Compression ratio r  10   • γ  1.40
  RESULTS
    ► Thermal efficiency  60.2 %
    ► MEP                 1.21 MPa
```

---

## Verification

```bash
python3 AIEG.py --selftest
```

Runs **138 engineering-math checks** (unit parsing, Ohm's law, dividers, filters, 555, op-amps,
the DC/AC/transient simulators, buck/boost, Sallen-Key, zener, thermal, PCB trace, battery,
flyback, LDO, rectifier, transformer, MOSFET, microstrip, crystal, snubber, current mirror,
EMI filter, diff amp, charge pump, TVS, window comparator, precision rectifier, in-amp, level
shifter, power sequencing, beam bending, gear train, bearing life, pipe flow, pump, Carnot,
column buckling, wing aerodynamics, rocket engine, orbital mechanics, PID, stress-strain,
thermal expansion, CSTR, LMTD, algorithm complexity, ECG, drug dosing, open channel, nuclear
reactor, thin lens, fiber optic, acoustics, solar, wind turbine, shaft torsion, vibration, belt
drive, drag force, hydrostatic pressure, orifice flow, Otto cycle, Brayton cycle, heat
conduction, bolted joint, weld, Hohmann transfer, fatigue, fracture, distillation, PFR, blood
flow, radiation shielding, diffraction grating, laser beam, reverberation, hydroelectric, fuel
cell, geothermal, Darcy flow, air dispersion, CNC, fire load, explosion venting, irrigation,
railway curve, textile, ship stability, vehicle braking, psychrometrics, cooling load, water
treatment, rock mechanics, well inflow, food sterilization, laminate composite, robotic
kinematics, seismic response, lighting, conveyor, elevator, plumbing, tunnel, crane, mooring,
wave energy, battery sizing, HVAC duct, EM shielding, packaging drop, mass transfer, mine
ventilation, pipeline, suspension, heat pipe, thermoelectric, wind load, and the IIT-Φ
integration proxy) **plus all 69 roadmap capabilities** — a total of **138/138 + 69/69** must
pass for exit code 0.

---

## Design principles

- **One file, zero dependencies.** Everything is pure Python standard library so `python3 AIEG.py`
  works anywhere with no setup.
- **Grounded, not theatrical.** Every printed number comes from executing a real equation or
  algorithm; the self-test asserts them against known-good values.
- **Honest about the speculative.** The far-out roadmap items are real math/physics models inside
  labelled sandboxes with validation-gate warnings — never claims of literal exotic hardware.

## Repository layout

| Path | What it is |
|---|---|
| `AIEG.py` | The entire program (~11,200 lines: engine + Symphony + 69 capabilities + 144 engineering methods + CLI + self-test). |
| `Projectgoal.md` | The original vision & the numbered 1–69 roadmap the capabilities implement. |
| `Overview.md` | Authoritative technical feature index (this repo's map). |
| `README.md` | This file. |
| `ReferenceCode/` | Large unrelated monolith scripts surveyed for patterns; **not imported** (AIEG stays stdlib-only). |
