# AId-UVO-RT


After nearly three years of exploration, research, and the testing of dozens of technical approaches, I have finally developed a universal RTL verification solution for VLSIs, based on AI/ML/RL (Reinforcement Learning) and ANNs (Artificial Neural Networks). This solution holds the potential to significantly accelerate the VLSI RTL verification process, expedite the overall design cycle, and reduce design costs. It is estimated that this technology could speed up RTL verification by a factor of 2 to 10; however, the actual impact will depend on various factors and can only be determined through real-world application.

The current technology is still in its nascent stage, with dozens of new techniques yet to be integrated into the model—there is still a long road ahead.

Furthermore, this approach can be extended to other phases of VLSI verification, including formal verification, verification planning, the verification of architecture and specifications, and physical verification. It could also be applied to the design process itself, and potentially even to VLSI manufacturing.

In theory, the underlying logic of this model could be extended to fields well beyond VLSI design—though that lies far outside the scope of my own capabilities.

Below is an overview of the model. 



**AI-Driven Universal Verification Optimization — Runtime / Instantaneous**

A project-agnostic, coverage-driven verification acceleration framework for RTL.
It observes a running simulation, learns which stimulus decisions actually close
coverage, and steers the verification environment — **without reading, editing or
regenerating a single line of RTL, testbench, UVM or coverage-model source.**

Target platform for this release: **Siemens QuestaSim on Windows**,
**SystemVerilog / UVM**, **Python RL/ANN engine running entirely locally**
(numpy only — no external model APIs).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  baseline (no AI)          blackbox (AI, logs only)      runtime (AI, live)  │
│  ─────────────────         ───────────────────────       ──────────────────  │
│  seed sweep                seed + plusarg profiles       everything above   │
│  no adaptation             run length, early abort       + mid-run steering  │
│                            transcript + UCDB            through SRIE        │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 1. What it does

Functional coverage closes slowly because uniform constrained-random stimulus
keeps re-hitting the same easy bins while the corners stay dark. An engineer
fixes this by hand: read the coverage report, guess a constraint, re-run, repeat.

AId-UVO-RT automates that loop with a local reinforcement-learning agent that is
allowed to touch exactly one thing: **the simulator's control surface**. Three
interfaces, in increasing order of power:

| Mode | What the AI can do | What it can see |
|---|---|---|
| **baseline** | nothing — sequential seeds (control group) | nothing |
| **blackbox** | pick the seed, the plusarg profile, the run length, abort a useless run | transcript + coverage database, after or during the run |
| **runtime** | everything above **plus** drive discovered input ports, install value-change triggers, and decide how far to run — *inside* the simulation | live hierarchy, live signal values, live coverage, live events |

All three modes share one reward function, one coverage model, one budget
accounting and one reporting path, so the comparison between them is
apples-to-apples. That is the point of the project.

---

## 2. The non-intrusiveness promise (and how it is enforced)

The optimizer is a **blackbox with respect to source** and a **whitebox with
respect to the simulator**. It never:

* opens, parses, greps, rewrites or generates `.sv`, `.svh`, `.v`, `.vhd`, UVM
  packages, or coverage-model code;
* imports an HDL parser or elaborator;
* calls an external AI/model API;
* needs a single project-specific name in its own code.

It only uses what the simulator exposes at run time:

| Need | Mechanism | Touches source? |
|---|---|---|
| hierarchy | `describe` / `find` (Tcl) or FLI | no |
| signal values | `examine` (Tcl) or FLI | no |
| stimulus control | `force` / `release` on existing ports | no |
| events | `when` triggers pushing JSON over the channel | no |
| run control | `run` / `stop` / `run -all` | no |
| coverage | `coverage report -xml` / `vcover report -xml` (UCIS) | no |
| instrumentation | simulator switches (`vopt +cover=...`) | no |

This is checked mechanically, not just claimed:

```bat
python -m aiduvo lint
```

`aiduvo/lint/nonintrusive.py` walks the framework packages and fails on HDL file
extension literals, HDL-parser imports, example-design references, run-time HDL
file access, network / hosted-AI client imports, and any attempt to execute a
compiler from the framework. It runs in `05_selftest.bat` and in CI.




## 3. How it works (short version)

```
   ┌───────────────┐   observe (coverage, signals, events)   ┌──────────────────┐
   │  Simulator    │ ──────────────────────────────────────► │                  │
   │  QuestaSim    │                                         │   RL / ANN       │
   │  (vsim)       │ ◄────────────────────────────────────── │   engine         │
   └───────────────┘   act (force, run quantum, seed, knobs) └──────────────────┘
              ▲                                                       │
              │            ┌───────────────────────────┐              │
              └────────────┤  SRIE  (Tcl / VPI / FLI)  │◄─────────────┘
                           └───────────────────────────┘
```

* **Outer loop (inter-run)** — after each run: which seed strategy, which
  coverage group to focus on, which knob profile. A contextual bandit is the
  right tool here: only a handful of decisions per campaign.
* **Inner loop (intra-run)** — inside a live simulation, every
  `quantum_cycles`: read the coverage snapshot, sample signals, pick a stimulus
  bias (`hold / low / high / toggle / random_walk / release`) and a run quantum.
  PPO or DQN fits this better because there are many decisions per run.



## 4. Results and methodology

The framework's job is to *produce* the comparison, on *your* design. The
deliverable therefore ships:

* the measurement machinery (`python -m aiduvo compare`, `sweep`, report generator);
* the exact methodology, including which numbers mean what and how to avoid
  kidding yourself ([docs/09-results-and-methodology.md](docs/09-results-and-methodology.md));
* a results template whose tables `03_compare.bat` fills in
  ([results/](results/)).

Reported metrics per campaign: final closure, closure at the baseline's cycle
budget, cycles-to-target, simulated cycles, simulated time, wall time, per-group
closure, and the remaining hard bins.

> **On the synthetic backend.** `--mock` runs a fake simulator that speaks the
> real protocol and writes real UCIS XML. It proves the pipeline learns and that
> all three modes are measured identically. It is *not* a QuestaSim measurement
> and no speedup number from it should be quoted for any real design. Real
> numbers require `01_compile.bat` plus a `questa` backend.

---


## 5. Constraints and honest limitations

* **QuestaSim + SystemVerilog/UVM is the only validated target.** The
  architecture is simulator-agnostic (everything goes through a transport and a
  command vocabulary), but VCS/Xcelium/Riviera and VHDL backends are future work,
  not shipped.
* **The Tcl command surface varies between QuestaSim releases.** Every capability
  is probed at session start (`aiduvo srie probe`) and the framework degrades
  gracefully. If `describe` is unhelpful on your release, the fallback is
  `find`, then a hierarchy dump you provide.
* **Forcing input ports changes stimulus, not the checker.** It cannot create
  coverage that requires internal state the DUT never reaches on its own.
* **A knob inventory is user data.** The framework cannot invent plusargs — they
  live inside your testbench, which it is not allowed to read. You provide
  `config/knobs.json` (or run `aiduvo knobs` for a template) and the optimizer
  explores the profiles you declare.
* **The FLI shim is a reference implementation.** It compiles against the Questa
  FLI headers and follows the documented `mti` API, but it has not been validated
  on every release. The Tcl transports are the supported path.

---
