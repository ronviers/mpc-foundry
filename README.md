# MPC Foundry

**A thermodynamic control overlay for industrial digital twins, built on Metastable Propositional Calculus.**

[![Status](https://img.shields.io/badge/status-bootstrap-orange)]()
[![Standards](https://img.shields.io/badge/standards-RFC--005%20·%20RFC--006%20·%20RFC--007%20·%20RFC--008%20·%20RFC--009-green)]()
[![Physics](https://img.shields.io/badge/physics-vendored%20from%20Session%20A-blueviolet)]()
[![Python](https://img.shields.io/badge/python-3.12%2B-blue)]()
[![Twin](https://img.shields.io/badge/primary--substrate-Isaac%20Sim%205.x-76b900)]()

---

## What this is

MPC Foundry is a control-and-observability overlay for industrial digital
twins. It does not replace the twin. It does not add another physics engine.
It reads the twin's telemetry, classifies the **regime** (committed,
suspended, conflict, reset) of every operating proposition using the
validated correlation-spectrum primitives from the dynamical-track Session A
work, runs an explicit **flux ledger** over power and bookkeeping costs, and
emits advisory operations from the MPC Computer instruction set (PROBE,
ALIGN, DECOUPLE, SPARSIFY, …) back to the twin or to a human operator.

The thesis is one sentence:

> Existing twins show you what is happening. Foundry tells you which regime
> you are in, what it is costing to stay there, and what the cheapest
> intervention to change it is.

That single move — turning a passive mirror into a thermodynamically literate
controller — is what the underlying MPC framework was designed for. Nobody has
done it before because nobody had the bookkeeping system. We do.

---

## Sibling projects

Foundry is one of four siblings in the MPC project family. They share a
validated **physics layer** (the Session A primitives) and nothing else;
each project picks abstractions native to its own problem.

```
                    ┌──────────────────────────┐
                    │   physics primitives     │
                    │   (Session A validated)  │
                    │                          │
                    │   autocorr_fft           │
                    │   tau_integral           │
                    │   correlation_time       │
                    │   survival_margin        │
                    │   cross_dissipation      │
                    │   measure_fdr            │
                    │   classify_phase_dynam.  │
                    └──────────────────────────┘
                       ▲       ▲       ▲       ▲
                       │       │       │       │
              ┌────────┴┐  ┌───┴───┐  ┌┴───────┴┐  ┌──────────┐
              │ mpc-sat │  │ mpc-  │  │  mpc-   │  │ mpc-     │
              │         │  │ brain │  │ foundry │  │ profiles │
              │ (proves │  │ (cog. │  │ (twin   │  │ (κ-      │
              │ capacity│  │ arch. │  │  overlay│  │  profile │
              │ bound)  │  │  R&D) │  │  )      │  │  library)│
              └─────────┘  └───────┘  └────┬────┘  └─────┬────┘
                                           │             │
                                           │  consumes   │
                                           └─────────────┘
                                                         │
                                       ┌─────────────────┘
                                       ▼
                              ┌──────────────────────┐
                              │   substrate vendors  │
                              │   OEM datasheets,    │
                              │   NIST AMRF,         │
                              │   university labs,   │
                              │   open-hardware      │
                              └──────────────────────┘
```

The current physical home of the primitives is
`H:\mpc-brain\mpc_packs\physics_primitives\pack.py`. Foundry **vendors** them
under `mpc_foundry_kernel/physics/` with a hash pin (see
[Vendoring policy](#vendoring-policy) below). When `mpc-physics` is carved
out as its own package — coordinated with mpc-sat and mpc-brain — the swap is
a one-day change: replace the vendored module with a `pip install mpc-physics`
dep, re-run the four-scenario validation, done. No foundry code outside
`mpc_foundry_kernel/physics/__init__.py` cares.

`mpc-profiles` plays the same role for foundry that an IES profile library
plays for a renderer: foundry provides the *slot*, profiles provide the
substrate-specific calibrated constants (κ, α, the four classifier
thresholds, validation provenance). Foundry does not calibrate; it consumes.
See [Profile dependency](#profile-dependency) below.

This is a deliberate clean break from architectural reuse. The brain's
`Substrate`/`Engine`/`Cluster`/`Network` abstractions were designed for
energy-landscape exploration on synthetic problems; foundry's problem is
twin-overlay against real telemetry. Different domains, different native
shapes. What survives across all four is the physics — and only the
physics — because that's what the v4 paper actually validates.

---

## What this is not

- **Not a digital twin.** Foundry consumes a twin; it does not produce one.
  Bring your own (Isaac Sim recommended; OpenTwins, Omniverse DSX, custom
  OPC-UA endpoints all supported via the socket pack family).
- **Not a SCADA replacement.** Foundry sits one layer above SCADA. It reads
  the same data your SCADA reads and produces a regime-aware advisory stream.
  Closing the loop onto a real factory is gated behind explicit operator
  acknowledgement (RFC-009 §4).
- **Not a forecasting model.** The four regimes are *observed*, not
  predicted. Foundry tells you you are in the suspended regime *right now*,
  and what it is costing to stay there. Whether you collapse to committed or
  decay to reset depends on your future actions, not a learned model output.
- **Not a kernel reuse from `mpc-brain`.** The brain's higher-level
  abstractions are not imported. Only the validated physics primitives are.
- **Not a port of the MPC Computer ISA from `mpc_computer.md` verbatim.**
  RFC-008 supersedes that document. The ISA shape is preserved; the semantics
  are tightened against the Session A signatures (|γ| magnitude, FDR slope)
  rather than the paper's Table 1 sign conventions, which only hold on
  non-Markovian substrates.

---

## The four layers

```
┌─────────────────────────────────────────────────────────────────┐
│                         EXPERIMENTS                             │
│   hello_factory · warehouse_chokepoint · thermal_envelope       │
│   frustrated_kpi · ai_factory_dsx (stretch)                     │
├─────────────────────────────────────────────────────────────────┤
│                            PACKS                                │
│   isaac_socket · opcua_socket · mtconnect_socket · replay_socket│
│   topology_mapper · policy_arbiter_anthropic                    │
│   policy_arbiter_ollama · foundry_dashboard · debt_monitor      │
├─────────────────────────────────────────────────────────────────┤
│                      FOUNDRY KERNEL                             │
│   TwinSocket · HypothesisGraph · TrailWindow · FluxLedger       │
│   RegimeClassifier · InstructionSet · AdvisoryArbiter · Bus     │
│                                                                 │
│   physics/  (vendored from mpc-brain Session A — hash-pinned)   │
├─────────────────────────────────────────────────────────────────┤
│                          SUBSTRATE                              │
│        digital twin (Isaac Sim · DSX · OpenTwins · custom)      │
└─────────────────────────────────────────────────────────────────┘
```

The kernel is the smallest set of foundry-native abstractions. Packs
implement the open protocols (`TwinSocket`, `AdvisoryArbiter`,
`EventSubscriber`). Experiments compose packs against a substrate and
produce a report.

---

## The foundry kernel

Eight types. They are the frozen interfaces foundry commits to.

| Type | Role |
|---|---|
| `TwinSocket` | Protocol. Read state from a twin (Isaac/DSX/OPC-UA/MTConnect/replay). Optionally write back. |
| `HypothesisGraph` | The factory as a hypothesis graph. Nodes = active propositions ("AGV-7 has clear path", "cell-3 is in spec"). Edges = coupling γ_ij from observed shear. Compiled by a `topology_mapper` pack from the substrate's scene description (USD/URDF/glTF/custom). |
| `TrailWindow` | Per-hypothesis rolling buffer of trail-vector samples and the matched bath samples needed by `survival_margin`. The shape `physics_primitives` already wants. |
| `FluxLedger` | Real-time accounting of Φ\*, Φ_book, Φ_base, Φ_free against the twin's actual power/thermal telemetry. Loads κ and other substrate constants from an `mpc-profiles` profile (verified by `physics_pin` against vendored primitives). Falls back to `mode: uncalibrated` if no matching profile is available. |
| `RegimeClassifier` | Calls `correlation_time`, `survival_margin`, `cross_dissipation`, `measure_fdr` on each `TrailWindow`; emits c/s/k/r per hypothesis using `classify_phase_dynamical`. |
| `InstructionSet` | The MPC ISA from RFC-008. Each operation has a dry-run mode (advice only) and a closed-loop mode (twin-write, gated by per-experiment operator acknowledgement). |
| `AdvisoryArbiter` | Protocol. Given a regime + ledger snapshot, select the cheapest ISA operation that resolves the highest-cost imbalance. LLM-backed by default; a deterministic-policy backend exists for CI reproducibility. |
| `TraceBus` | Typed event stream. `RegimeTransitionEvent`, `LedgerSnapshotEvent`, `AdvisoryEmittedEvent`, `ClosedLoopWriteEvent`, `MeasurementUnresolvedEvent`. RFC-003 wire format inherited unchanged. |

The classifier is honest about the Markovian sign caveat surfaced by Session A:
the primary discriminator is **|γ| magnitude + FDR slope shape**, not the
paper's Table 1 γ-sign conventions. The sign-based path exists behind a
substrate-compliance flag for future non-Markovian-substrate work, but the
default classifier and every shipped experiment use the magnitude+slope path.

---

## Vendoring policy

`mpc_foundry_kernel/physics/` is a verbatim copy of
`mpc-brain/mpc_packs/physics_primitives/pack.py` plus
`mpc-brain/mpc_kernel/rfc001/phase.py` (the four-value `Phase` enum it
imports). The policy is:

1. **Pinned by SHA.** `physics/VENDORED.md` records the source commit hash,
   the file paths, the SHA-256 of each vendored file, and the Session A
   validation status. The bootstrap script verifies the hashes on install.
2. **Do not edit.** This is the policy from Session A inherited unchanged.
   The numerical routines are load-bearing. Any change requires re-running
   the four-scenario validation in `mpc_lattice.py` upstream and bumping the
   pin in `VENDORED.md`.
3. **Re-validated in CI.** A trimmed port of `mpc_lattice.py` runs against
   the vendored primitives in CI, producing the four-figure atlas as a
   regression artefact. If the FDR shapes drift, foundry CI fails before any
   downstream pack tests run.
4. **Carve-out plan.** When `mpc-physics` is published (as a coordinated
   move with mpc-sat and mpc-brain), the swap is mechanical: delete
   `mpc_foundry_kernel/physics/`, add `mpc-physics` as a dep in
   `pyproject.toml`, re-point `mpc_foundry_kernel.physics` to a re-export
   shim during the transition. RFC-005 §10 sketches the migration; it is a
   one-day operation.

This policy is the same shape mpc-sat is presumably using or should adopt.
Cross-project alignment on it is a precondition for the eventual carve-out.

---

## Profile dependency

Foundry does not calibrate κ. It does not fit substrate constants. It
consumes **profiles** from the [`mpc-profiles`](../mpc-profiles) registry,
which is the IES-library-equivalent for MPC: a separate repo of measured,
peer-reviewed, hash-pinned substrate characterizations contributed by
metrologists, OEMs, and university labs.

A profile is a small JSON document (~2 KB typical) declaring:

- `profile_id` — hierarchical path, e.g. `agv/otto_100/v1.2.0`
- `substrate` — vendor, model, firmware range, operating envelope
- `physics_pin` — SHA-256 of the physics primitives the profile was fit against
- `constants` — κ, α, `tau_conflict_floor`, `gamma_A_reset_band`,
  `gamma_ij_k_floor`, `markovian_compliant`, each with value + uncertainty
- `validation` — protocol (e.g. `PROT-001-AGV-IEC-62840`), accredited lab,
  operator, date, four-scenario regression table, residuals

The full schema and validation protocol are normative in
`mpc-profiles/RFC-MPC-PROFILE-001`.

### Consumption model

```python
from mpc_foundry_kernel import FluxLedger
from mpc_profiles import load_profile

profile = load_profile("agv/otto_100/v1.2.0")
ledger  = FluxLedger.from_profile(profile)   # verifies physics_pin against
                                             # vendored primitives' SHA before
                                             # accepting the profile
```

The verification step is a hard fault. If `profile.physics_pin` does not
match the SHA recorded in `mpc_foundry_kernel/physics/VENDORED.md`, the
ledger refuses to load. There is no "almost compatible" fallback: an
unmatched physics pin means the profile's constants were calibrated against
a different numerical implementation of the primitives, and those constants
are not portable. The user is directed to either (a) re-pin foundry's
physics to the version the profile was fit against, or (b) request a
re-validation from the profile's lab against foundry's current pin.

If no profile exists for a substrate, the ledger initializes in
`mode: uncalibrated` and emits a `MeasurementUnresolvedEvent`. It does not
guess. Operators see the regime classifier output but the Φ-accounting
pane shows "no profile loaded" and the capacity bound `N_max` is not
computed. This is the right failure mode: a wrong κ is worse than no κ.

### Why it's a separate repo

Three reasons:

1. **Cadence.** Profile data revs independently of foundry code. A new κ
   measurement for the OTTO 100 should be a profile bump, not a foundry
   release.
2. **Contributor pool.** Profile contributors are metrologists and OEMs,
   not Python developers. A focused repo with a focused README is more
   inviting and easier to govern.
3. **Confidentiality.** Some OEMs will not want substrate characteristics
   public. A separate repo cleanly accommodates a public registry plus a
   `private_profiles/` convention where customers ship locally-pinned
   profiles their auditors have signed off on. IES already handles this
   the same way.

### Bootstrap implication

`mpc-profiles` repo bootstrap is a Session 0 prerequisite for foundry, not
a downstream concern. The Day-Zero sprint assumes at least the
`reference/four_scenario_genesis/v0.1.0` profile (the canonical Session A
scenarios) and one placeholder `agv/isaac_sim_warehouse_default/v0.1.0`
profile (filled in during Hours 4–5 of the sprint) are available.

---

## Document map

The project is specified across a small set of new RFCs that extend the
existing MPC family. Read the foundational documents first
(`v4-MPC-Dynamical-Semantics.md`, `SESSION_A_STATE.md`, and
`RFC-004-MPC-DYNAMICAL.md` from mpc-brain). Then:

| Document | What it is |
|---|---|
| `RFC-005-MPC-FOUNDRY.md` | The architectural protocol. Four-layer stack, the kernel-type contract, regime↔factory-state mapping, the advisory-loop model, the Markovian-vs-non-Markovian classifier policy, and the `mpc-physics` migration sketch. |
| `RFC-006-TWIN-BRIDGE.md` | `TwinSocket` protocol. Scene → `HypothesisGraph` compiler. ROS2 / OPC-UA / MTConnect socket interfaces. Round-trip semantics. Replay format for CI fixtures. |
| `RFC-007-FLUX-LEDGER.md` | The thermodynamic accounting layer. Profile consumption model, physics-pin verification, behavior under `mode: uncalibrated`, live-ledger trace format. The κ-calibration *protocol* lives upstream in `mpc-profiles/RFC-MPC-PROFILE-001`; foundry's RFC-007 specifies only how foundry consumes a calibrated profile. |
| `RFC-008-FOUNDRY-ISA.md` | The MPC Computer instruction set realised as advisory operations. PROBE, ALIGN, DECOUPLE, SPARSIFY, SPREAD, COLLAPSE, PMP, DRN, WEIGHT, POLICY, CGR, DCP, ACT. Each operation has an emit-only mode (advice) and a closed-loop mode (twin reconfiguration). Supersedes `mpc_computer.md`. |
| `RFC-009-ADVISORY-LOOP.md` | The `AdvisoryArbiter` protocol. LLM-as-meta-compiler details (Anthropic + Ollama backends). Context window as level-1 ledger (Compression Axiom). Operator-acknowledgement gate for closed-loop mode. |

`mpc_computer.md` is **input material** to RFC-008, not normative. RFC-008
supersedes it.

Session reports (`SESSION-N-REPORT.md`) document specific implementation
rounds and stand as historical record. They are not normative.

---

## Directory layout

```
mpc-foundry/
├── README.md                              # this file
├── pyproject.toml                         # editable install
├── .gitignore
├── .gitattributes
├── docs/
│   ├── RFC-005-MPC-FOUNDRY.md
│   ├── RFC-006-TWIN-BRIDGE.md
│   ├── RFC-007-FLUX-LEDGER.md
│   ├── RFC-008-FOUNDRY-ISA.md
│   ├── RFC-009-ADVISORY-LOOP.md
│   ├── MPC-FOUNDRY-ANATOMY-001.svg        # poster-sized visual reference
│   ├── factory_state_atlas.md             # regime↔state mapping with examples
│   └── source-material/
│       ├── mpc_computer.md                # input to RFC-008, non-normative
│       ├── v4-MPC-Dynamical-Semantics.md  # foundational paper
│       └── SESSION_A_STATE.md             # validation provenance for physics/
│
├── mpc_foundry_kernel/                    # foundry-native, frozen interfaces
│   ├── __init__.py
│   ├── physics/                           # VENDORED — hash-pinned
│   │   ├── __init__.py                    # re-exports primitives + Phase
│   │   ├── primitives.py                  # = mpc-brain physics_primitives.pack.py
│   │   ├── phase.py                       # = mpc-brain mpc_kernel.rfc001.phase
│   │   └── VENDORED.md                    # source SHA, hash table, policy
│   ├── twin_socket.py                     # Protocol
│   ├── hypothesis_graph.py                # data type + methods
│   ├── trail_window.py                    # data type + methods
│   ├── flux_ledger.py                     # core ledger
│   ├── regime_classifier.py               # wraps physics/
│   ├── instruction_set.py                 # ISA dispatch + dry-run/closed-loop modes
│   ├── advisory_arbiter.py                # Protocol
│   ├── trace_bus.py                       # event types + bus
│   └── events.py                          # RegimeTransitionEvent, LedgerSnapshotEvent, …
│
├── mpc_foundry_packs/                     # capability modules
│   ├── isaac_socket/                      # impl of TwinSocket — Isaac Sim ROS2 bridge
│   ├── opcua_socket/                      # impl of TwinSocket — OPC-UA UA-client
│   ├── mtconnect_socket/                  # impl of TwinSocket — MTConnect agent
│   ├── replay_socket/                     # impl of TwinSocket — recorded-trace replay
│   ├── topology_mapper/                   # USD / URDF / glTF → HypothesisGraph
│   ├── policy_arbiter_anthropic/          # impl of AdvisoryArbiter — Anthropic API
│   ├── policy_arbiter_ollama/             # impl of AdvisoryArbiter — local Qwen3-Agent
│   ├── debt_monitor/                      # observer — epistemic-debt tracking
│   └── foundry_dashboard/                 # observer — Streamlit / Gradio operator UI
│
├── experiments/
│   ├── hello_factory/                     # kernel + replay smoke test
│   ├── warehouse_chokepoint/              # k-regime AGV intersection demo
│   ├── thermal_envelope/                  # c→s slip detection (pre-cognitive)
│   ├── frustrated_kpi/                    # global k under local c
│   └── ai_factory_dsx/                    # stretch: Omniverse DSX wrapper
│
├── scripts/
│   ├── bootstrap_isaac_sim.sh             # one-shot WSL setup
│   ├── verify_vendored_physics.py         # SHA check against VENDORED.md
│   ├── revalidate_physics.py              # trimmed mpc_lattice four-scenario run
│   ├── verify_profile.py                  # check profile pin matches physics, list constants
│   └── record_demo.py                     # screen-capture + log harness
│
└── tests/
    ├── conftest.py                        # replay-socket fixtures
    ├── fixtures/
    │   └── warehouse_baseline.json        # recorded Isaac Sim trace
    ├── test_physics_revalidation.py       # the four-figure atlas regression
    ├── test_kernel_smoke.py               # protocol conformance
    └── test_foundry_smoke.py              # end-to-end: replay → ledger → advice
```

Every pack directory contains at minimum `pack.py`, `config.py`,
`test_pack.py`, and `README.md`. Every experiment directory contains at
minimum `manifest.py`, `run.py`, and `report.md`. The pack discipline from
mpc-brain RFC-002 §6 is inherited unchanged; foundry adds one rule on top:
any pack implementing `TwinSocket` or any pack consuming the closed-loop
mode of an ISA operation must declare `closed_loop: bool` in its config and
default it to `False`. Closed-loop mode requires per-experiment explicit
acknowledgement in the manifest. RFC-009 §4 is normative.

---

## The core unlock

A factory twin is already a hypothesis graph; the operators just have not
been told that's what it is. Each machine, each route, each schedule slot is
a proposition that someone is paying — in real watts and real attention — to
keep true. The four regimes from MPC map directly onto factory states, with
the empirical signatures that Session A's lattice rig validated:

| MPC regime | Factory state | Empirical signature (Session A) |
|---|---|---|
| **c (committed)** | Stable production. Self-reinforcing. Deep basin. | Line at takt time. τ_A short (pinned), \|γ_ij\| low, FDR parametric plot collapsed to a narrow vertical locus — slope ≪ 1. |
| **s (suspended)** | Metastable. Holds only because management is actively pumping flux. | Production hell. τ_A finite and resolvable. FDR shows a clean *aging curve* — follows the FDT diagonal then bends away and plateaus. |
| **k (conflict)** | Frustrated cycle. Locally committed pieces form a globally unresolvable loop. | Schedule ↔ quality ↔ rework. τ_A pinned at noise floor *and* FDR late-slope flat or transiently negative. |
| **r (reset)** | Decay. No structure, no maintenance cost. | Downtime, line stopped, equipment cold. τ_A ≈ τ_env, FDR slope ≈ 1 (FDT holds). |

Every existing twin shows you what is happening. None of them tell you which
regime you are in. That is the unique-value-unlock for Foundry, and it is
why this work beats yet-another-dashboard.

A fuller catalogue of regime↔state correspondences, with photographic
examples and recorded incidents (Tesla Model 3 ramp 2018, Boeing 737 MAX
assembly, NVIDIA H100 cooling-envelope events), is in
`docs/factory_state_atlas.md` (TBD, Session 1 deliverable).

---

## The advisory loop

Foundry runs a five-stage cycle once per substrate tick (typical 10–50 Hz):

```
SENSE  →  COUPLE  →  REGIME  →  ARBITER  →  ADVISE  →  (loop)
```

- **SENSE.** A `TwinSocket` ingests state. ROS2 topics, OPC-UA tags, or
  MTConnect streams are normalised into trail-vector inputs and fed into
  per-hypothesis `TrailWindow` buffers.
- **COUPLE.** A `topology_mapper` pack updates the `HypothesisGraph` view of
  the scene. Coupling-edge weights γ are recomputed from observed shear via
  `cross_dissipation` over windows that include both hypotheses.
- **REGIME.** The `RegimeClassifier` calls
  `survival_margin`, `cross_dissipation`, and `measure_fdr` per
  `TrailWindow`; `classify_phase_dynamical` emits c/s/k/r per hypothesis,
  using \|γ\| magnitude + FDR slope as the primary discriminator and
  raising `MeasurementUnresolvedEvent` when observables collapse to noise
  floor.
- **ARBITER.** The `FluxLedger` totals Φ_required against Φ\*. The
  `AdvisoryArbiter` selects from the ISA the cheapest intervention that
  resolves the highest-cost regime imbalance. If LLM-backed, it produces a
  natural-language explanation alongside the formal operation.
- **ADVISE.** The `InstructionSet` dispatches the chosen operation as either:
  (a) a recommendation to the operator dashboard, or
  (b) a closed-loop reconfiguration command back to the twin, if RFC-009 §4
      operator acknowledgement is on file for this experiment and operation.

Every regime transition, every ledger event, every advisory operation is a
typed event on the `TraceBus`. The loop is observable end-to-end through the
RFC-003 trace format.

---

## The instruction set

Foundry implements the MPC Computer ISA, formalised in RFC-008:

| Class | Operations | Semantics |
|---|---|---|
| **Structural** | CMT · PRUNE | Create joint hypothesis (CMT keeps parents); directed starvation (PRUNE). |
| **Diagnostic** | PROBE · CHK | Measure shear and regime. Both incur explicit Φ_book cost; PROBE is the lighter perturbation. |
| **Suspension** | SUS | Attempt to hold both. No fault on insufficient flux — forced relaxation per RFC-005 §7. |
| **Conflict** | ALIGN · DECOUPLE · SPARSIFY | Reduce shear by rotation; sever a coupling; bulk-prune to top-k edges. |
| **Variance** | SPREAD · COLLAPSE | Increase / project local covariance Σ_H. |
| **Flux** | PMP · DRN · WEIGHT · POLICY | Direct flux allocation, priority, and global mode. |
| **Coarse-grain** | CGR · DCP | Form / decompress clusters with explicit epistemic debt. |
| **Actuation** | ACT · ACT MODE | Read for action; mode-gated by regime. |

Every operation has a **dry-run** (advisory) and **closed-loop** (twin-write)
mode. Closed-loop mode for any operation is gated per-experiment behind an
explicit operator acknowledgement, recorded in the experiment manifest.
There is no hidden write path. RFC-009 §4 is normative.

---

## Substrate selection

The four-layer stack runs against any twin that exposes:

1. A scene description that can be walked into a hypothesis graph (USD,
   URDF, glTF, custom JSON).
2. A real-time telemetry stream (ROS2, OPC-UA, MTConnect, MQTT, custom).
3. (Optional) A reconfiguration channel for closed-loop operation.

Three substrates are first-class:

| Substrate | License | Why first-class | Status |
|---|---|---|---|
| **NVIDIA Isaac Sim 5.x** + Mega blueprint | Apache-2.0 | Free, GPU-friendly, ROS2 bridge built-in, multi-robot Mega blueprint ships ready to wrap. The path of least resistance to a working demo. | primary |
| **NVIDIA Omniverse DSX** | Commercial (build.nvidia.com) | AI-factory-specific. Power, cooling, networking unified in the model. Φ\* is literally measured in MW. The poetic perfect substrate; uniquely heavy to stand up. | stretch |
| **OpenTwins** (Kafka-ML) | Open source | Fully open. Cleanest hooks for custom semantics. Smallest footprint for academic / replication work. | secondary |

`opcua_socket` and `mtconnect_socket` are present so a real factory can be
attached without an intermediate twin, but the recommended development order
is `replay_socket → isaac_socket → opcua_socket`. Burn the bugs out on
recorded fixtures, then in simulation, then on hardware. CI uses replay
exclusively.

---

## Adding a pack

The promotion rules from mpc-brain RFC-002 §5 apply unchanged:

1. Sketch the module under `mpc_foundry_packs/<n>/` with `pack.py`,
   `config.py`, `test_pack.py`, `README.md`.
2. Conform to one of the foundry kernel's open protocols
   (`TwinSocket`, `AdvisoryArbiter`, `EventSubscriber`) — or to the standard
   plug points for observer-only packs.
3. Declare cross-pack dependencies explicitly in the config dataclass.
4. Real tests. No mocks of physics. Tests run against recorded twin traces
   shipped under `tests/fixtures/`. Adding a new fixture is a documented
   side-effect of any session that records one.
5. Ship a README. Two paragraphs minimum: what the pack does, why it
   exists, which RFC-008 operations it consumes or emits (where applicable),
   and — for `TwinSocket` and ISA-consuming packs — the closed-loop policy
   default.

---

## Theoretical basis

The framework is the v4 paper, *Metastable Propositional Calculus: A
Dynamical Semantics for Resource-Bounded Inference*. The empirical
foundation is Session A: the four-scenario Langevin validation that
produced the regime signatures the foundry classifier consumes.

The two predictions that matter operationally for foundry:

1. **Metabolic scaling with topology.** In a densely coupled hypothesis
   graph, energy to maintain N propositions scales as 𝒪(N·d_avg), not
   𝒪(N). The factory equivalent is direct: dense interlocks, shared
   resources, and tightly-coupled supply chains hit the square-root capacity
   bound long before nominal capacity is reached.
2. **The conflict signature.** k-regime produces a transient *negative*
   fluctuation–dissipation ratio. Session A reproduced this on the lattice
   rig. It is the empirical handle that lets foundry distinguish "everything
   looks fine but nothing is working" from "everything is fine". Existing
   dashboards cannot make this distinction; the FDR signature does.

The dense capacity bound transfers directly:

```
N_max  =  √( 2·Φ* / (κ · α · γ_min · d_avg) )
```

where Φ\* is the floor's electrical/thermal budget,
κ is loaded from the `mpc-profiles` profile pinned in the experiment
manifest, and γ_min, d_avg come from the live coupling map. Operators get
a real, falsifiable bound on how many operating propositions the floor can
sustain at current configuration. This is the single most actionable number
foundry produces — and it is computed only when a verified profile is
loaded, never from a stub.

The Markovian sign caveat from Session A applies in foundry too: real
factory telemetry is strongly Markovian-overdamped, so the classifier ships
with |γ| magnitude + FDR slope as the primary discriminator, not the
paper's Table 1 sign conventions. The sign-based path exists behind a
substrate-compliance flag for future non-Markovian-substrate work.

---

## Environment

### Host split

| Side | Role | Why |
|---|---|---|
| **Windows 11 (host)** | Editor, browser visualizer, dashboard, light Python work | IDE, PyTorch already installed, Ollama models. |
| **WSL2 / Ubuntu** | Isaac Sim, ROS2, JAX-GPU, regime classifier, kernel | Isaac Sim is Linux-first. JAX GPU backend is in WSL. ROS2 is cleanest under Linux. |

Source lives on the Windows side at `H:\mpc-foundry\` and is reached from
WSL as `/mnt/h/mpc-foundry`. The kernel and packs are pure Python; substrate
adapters are split.

### Required

| Variable | Required for | Description |
|---|---|---|
| `ANTHROPIC_API_KEY` | `policy_arbiter_anthropic` (default) | LLM-as-meta-compiler. Already provisioned in the dev profile. |
| `MPC_FOUNDRY_TWIN` | always | One of `isaac`, `dsx`, `opentwins`, `opcua`, `mtconnect`, `replay`. `replay` reads a recorded trace from `tests/fixtures/` and is the default for CI. |
| `ISAAC_SIM_PATH` | `isaac_socket` only | Path to the Isaac Sim install in WSL. |

### Optional

| Variable | Pack | Description |
|---|---|---|
| `OPENAI_API_KEY` | `policy_arbiter_anthropic` (alt backend) | Alternative LLM backend. |
| `OLLAMA_HOST` | `policy_arbiter_ollama` | Default `http://localhost:11434`. Local-only mode uses `qwen3-agent` or `Agent-Qwen2.5-Coder` from the dev profile. |
| `OPCUA_ENDPOINT` | `opcua_socket` | UA-server endpoint. |
| `MTCONNECT_AGENT` | `mtconnect_socket` | MTConnect agent URL. |
| `MPC_PROFILES_PATH` | `FluxLedger` | Path to local clone of `mpc-profiles`. Default: `H:\mpc-profiles\` on Windows, `/mnt/h/mpc-profiles/` from WSL. Profile loading falls through to `MPC_PROFILES_REGISTRY_URL` if local path misses. |
| `MPC_PROFILES_REGISTRY_URL` | `FluxLedger` | HTTPS endpoint for the public profile CDN once published. Unused during bootstrap (local repo only). |

The default manifest in `experiments/hello_factory/` runs against a
recorded trace via `replay_socket` and requires only `ANTHROPIC_API_KEY` (or
a configured Ollama).

---

## Status

Bootstrap. Repo skeleton only at the time of this README. First green
target is `experiments/hello_factory/` at the end of Session 1, running
against the replay socket, using the vendored physics primitives directly.

| Session | Scope | Status |
|---|---|---|
| 0 | Repo bootstrap. Directory skeleton, `pyproject.toml`, vendored physics import, `VENDORED.md` with SHA pin, `scripts/verify_vendored_physics.py` and `scripts/revalidate_physics.py` operational. RFC stubs created. mpc-profiles repo bootstrap also lands (sibling repo, includes `reference/four_scenario_genesis/v0.1.0`). Smoke test: `from mpc_foundry_kernel.physics import classify_phase_dynamical` and the four-scenario regression passes; `mpc_profiles.load_profile("reference/four_scenario_genesis/v0.1.0")` returns and verifies. | this README |
| 1 | RFC-005 first draft. RFC-006 first draft. `replay_socket` + `isaac_socket` packs. Spin up Isaac Sim warehouse Mega blueprint in WSL. Record one ROS2 trace into `tests/fixtures/warehouse_baseline.json`. `hello_factory` smoke test passes against `replay_socket`. | next |
| 2 | RFC-006 finalised. `topology_mapper` pack. USD scene → `HypothesisGraph` compiler. Round-trip: scene change → graph update on the bus. `factory_state_atlas.md` first draft. | planned |
| 3 | RFC-007 + `FluxLedger` impl. Load profile from `mpc-profiles` registry, verify `physics_pin`, map Isaac Sim power telemetry to Φ\*. First live ledger readout against a verified profile. `MeasurementUnresolvedEvent` test path: load with no profile, confirm graceful uncalibrated mode. | planned |
| 4 | `RegimeClassifier` impl. Calls `survival_margin`, `cross_dissipation`, `measure_fdr` directly on `TrailWindow` buffers from the AGV trail vectors. First c-regime detection on a stable AGV route. First `MeasurementUnresolvedEvent` when an AGV stalls. | planned |
| 5 | RFC-008 + `InstructionSet` impl. Full ISA in advisory mode. PROBE/ALIGN/DECOUPLE/SPARSIFY emit recommendations only. `hello_factory` becomes `warehouse_chokepoint`. | planned |
| 6 | RFC-009 + `policy_arbiter_anthropic` and `policy_arbiter_ollama` packs. LLM context window as level-1 ledger. Operator-ack gate for closed-loop mode. | planned |
| 7 | `warehouse_chokepoint` experiment, end-to-end. The first demonstrable "MPC told us something the dashboard could not" demo. Writes a SESSION-7-REPORT. | planned |
| 8 | `thermal_envelope` experiment. c→s slip detection. Pre-cognitive failure demo. Twin scenario: cooling-envelope drift in a server cell. The Tesla-2018 demonstration in miniature. | planned |
| 9 | `frustrated_kpi` experiment. Global k under local c. `debt_monitor` pack with epistemic-debt readout. The Boeing-MAX demonstration in miniature. | planned |
| 10 | `foundry_dashboard` polish. Streamlit / Gradio overlay. Two-pane: vanilla twin / MPC overlay. Recorded demo, public release candidate. | planned |
| 11 | Stretch: `ai_factory_dsx` experiment. Omniverse DSX wrapper. The headline demo for sponsor / partner audiences. | stretch |
| 12 | Stretch: `opcua_socket` against a real CNC fixture. Sim-to-real transfer on a single machine tool. | stretch |
| —  | Cross-project: coordinate `mpc-physics` carve-out with mpc-brain and mpc-sat. One-day swap when scheduled. | parked |

The cleanest stopping condition: if Sessions 7–9 show regime transitions
that correspond to operator-recognisable failure modes, with FDR-derived
early warning preceding the dashboard alarm, the framework is doing real
industrial work and there is something publishable. If they do not, the
specific mechanisms to fix are localised to packs, not to the kernel —
which is exactly what the four-layer split is for.

---

## Day-Zero sprint plan

The "compress the ramp-up to today" framing yields a tighter ordering for
the first eight hours of Session 1. This is the same-day deployment plan;
it is not the canonical roadmap (above) but a parallel acceleration target
for a single focused day after Session 0 lands.

| Hour | Action | Output |
|---|---|---|
| 0–1 | Spin up Isaac Sim 5.x in WSL with the Mega warehouse blueprint. Bring up ROS2 bridge. Pick three topics: `/agv_pose`, `/agv_battery`, `/cell_power_draw`. | Isaac running, ROS2 topics live. |
| 1–2 | Write `isaac_socket` pack as a `TwinSocket` over `rclpy`. Record a 10-minute trace into `tests/fixtures/warehouse_baseline.json`. | First recorded trace. CI-replayable. |
| 2–3 | Skeleton `topology_mapper`: AGV poses → trail-vector samples in per-AGV `TrailWindow`s, route segments → coupling edges. No dynamics yet. | Live `HypothesisGraph` on the bus. |
| 3–4 | Wire the vendored `survival_margin`, `cross_dissipation`, and `measure_fdr` directly to the `TrailWindow`s. Call `classify_phase_dynamical` on the windowed observables. | First c/s/k/r label on a real moving AGV. |
| 4–5 | `FluxLedger` v0: load `agv/isaac_sim_warehouse_default/v0.1.0` from `mpc-profiles` (provisional profile, fit upstream during mpc-profiles bootstrap), verify physics_pin, map `cell_power_draw` to Φ\*, render Φ_required vs Φ\* on a console plot. | Live ledger trace, profile-loaded. |
| 5–6 | `InstructionSet` minimal: PROBE, ALIGN, DECOUPLE, SPARSIFY in advisory-only mode. Inject a scripted chokepoint scenario (two AGVs converging). | First k-regime detected and recommended ALIGN. |
| 6–7 | `policy_arbiter_anthropic` v0 against the Anthropic API. Two-line prompt: "Given this regime + ledger snapshot, which ISA operation costs least? Reply with the operation and a one-sentence justification." | First LLM-mediated advisory. |
| 7–8 | `foundry_dashboard` v0 (Gradio). Side-by-side: AGV scene snapshot / regime label / ledger / arbiter advice. Record demo. | Shareable artefact. |

Risks are well understood: profile availability for the Isaac Sim
warehouse default needs to be coordinated with mpc-profiles bootstrap
(provisional `v0.1.0` is acceptable for Day Zero), ROS2 round-trip caps
the classifier rate at ~10–20 Hz (not a problem for the regimes we want
to detect), and the closed-loop story is demonstrated on the simulator
only — pushing onto a real factory is an explicit Session 12 question,
not a Day-Zero one.

---

## Performance notes

- **Vendored physics is NumPy/SciPy.** The Session A primitives are
  small-vector FFT plus `numerical_grad`. Per-tick cost is dominated by FFT
  size (typically 4096 samples = ~0.5 ms on the dev box). The classifier is
  not the bottleneck.
- **ROS2 bridge round-trip** caps the regime classifier at ~10–20 Hz.
  PhysX in Isaac Sim runs at 240 Hz internally; we down-sample at the bridge.
- **LLM round-trip** for `policy_arbiter_anthropic` is the dominant
  latency, typically 300–800 ms against the Anthropic API. The arbiter is
  invoked only on regime transitions, not per tick. Local Ollama
  (`qwen3-agent` or `Agent-Qwen2.5-Coder` from the dev profile) reduces this
  to ~80–150 ms at the cost of advisory quality; both paths are first-class.

---

## Contributing

This project follows mpc-brain's development culture: physical invariants
(the v4 paper's RFC-001 §3 equivalents) are not amendable. RFC-005 onward
follow the promotion rules in mpc-brain RFC-002 §5. Sessions are dated,
numbered, and produce a report.

Comments and objections are invited in the spirit stated in the foundational
paper: as tests, not obstacles.

Three project-specific rules:

1. **No silent closed-loop writes.** Every pack that can issue a command
   back to a twin must default `closed_loop=False` in its config and require
   an explicit per-experiment manifest opt-in. This is the hardest invariant
   in the project and the one most likely to be tempted away from once the
   demos start working. Don't.
2. **No stub κ.** A `FluxLedger` without a verified profile is not a flux
   ledger — it is a UI element. Every published demo or report must include
   the profile reference, the lab provenance, and the four-scenario
   regression status of the loaded profile.
3. **Profile pin is non-negotiable.** A `physics_pin` mismatch between the
   loaded profile and `mpc_foundry_kernel/physics/VENDORED.md` is a hard
   fault. Foundry does not ship a `--force` flag for this. If the pins do
   not match, either the foundry physics needs to be re-pinned, or the
   profile needs re-validation against the current foundry physics.

Developed collaboratively with Claude, Gemini, Kimi and ChatGPT.
April 2026.
