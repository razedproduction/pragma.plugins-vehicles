<p align="center">
<img width="160" height="160" alt="Kairos_Какой_то_тамAsset-14@4 167x" src="https://github.com/user-attachments/assets/3d1b6597-95a2-48ab-a2ea-26039fab8638" />
</p>

# Kinesis

![License](https://img.shields.io/badge/license-Apache--2.0-blue)

**Kinesis** (repository `pragma.plugins-vehicles`) is a pure-Rust vehicles plugin for the pragma
engine, built on **Kinetic Drive**: every vehicle is composed from real parts on one physically
consistent model, from arcade feel to a full simulator. It works in a pair with Physis (physics)
and the other pragma components.
It simulates suspension, engine, wheels, tyres and transmission plausibly, **with a choice**: each
vehicle picks its components and models, from pleasant semi-arcade handling to a full driving
simulator, on one API and the same outputs for audio and gameplay.

## Place in the pragma ecosystem

This plugin is part of the **pragma engine**, not an extension of a single component. It works in a
pair with Physis, the physics engine, and alongside the other pragma components. It uses their
public APIs and owns the domain logic that belongs to none of them; none of them depends on it.
Every integration point is agreed with that component's own design. Physics needs are requested
from Physis as generic services ([plugin services](https://github.com/razedproduction/pragma.component-physics/blob/master/docs/plugin-services.md), PS-*). It adds no physics solver of its
own (Physis DECISIONS #53). Other needs go to the component concerned. Plugin support (finding,
loading, versions, enabling per project) belongs to the pragma asset component.

| Component | What the plugin uses it for |
|---|---|
| [Physis — pragma.component-physics](https://github.com/razedproduction/pragma.component-physics) | Physics: chassis and wheel bodies, contacts, batch casts, the in-step stage for tyres and driveline, fields for aero and water (services PS-*, §11) |
| [pragma.core](https://github.com/razedproduction/pragma.core) | Runs as tasks of the core's pool and frame graph; no own threads |
| [pragma.component-ecs](https://github.com/razedproduction/pragma.component-ecs) | A vehicle is an entity; wheels, engine, gearbox, differentials and assists are its components (§1) |
| [pragma.component-assets](https://github.com/razedproduction/pragma.component-assets) | Plugin loading; `VehicleProfile` and `VehiclePreset` assets with validation and hot reload |
| [pragma.component-input](https://github.com/razedproduction/pragma.component-input) | Driver inputs (throttle, brake, steering, clutch, gear) and force-feedback output to steering wheels |
| [pragma.component-audio](https://github.com/razedproduction/pragma.component-audio) | Engine rpm and load, turbo, gear shifts, tyre slip per surface, suspension and impacts (§5) |
| [pragma.component-renderer](https://github.com/razedproduction/pragma.component-renderer) | Wheel, suspension and steering visuals; visual tyre deformation (§1.1); debug drawing |
| [pragma.component-runtime](https://github.com/razedproduction/pragma.component-runtime) | Transform hierarchy: wheel and suspension visuals under the chassis |
| [pragma.component-animation](https://github.com/razedproduction/pragma.component-animation) | Driver and rider animation (hands on the wheel, leaning on a motorcycle) |
| [pragma.component-ai](https://github.com/razedproduction/pragma.component-ai) | AI drivers (paths, targets); distant AI vehicles on kinematic paths (§6) |
| [pragma.component-editor](https://github.com/razedproduction/pragma.component-editor) | Preset editing, handling-target tuning, test tracks (§7) |
| [pragma.component-ui](https://github.com/razedproduction/pragma.component-ui) | HUD and telemetry graphs (§5) |
| [**Soma** — pragma.plugins-characters](https://github.com/razedproduction/pragma.plugins-characters) | Occupants and riders; ejection hands an occupant to the active ragdoll |
| [pragma.component-math](https://github.com/razedproduction/pragma.component-math) | Public math types |

Full details: [design](docs/design.md), section "Working with the pragma components".

## Status

**0.0.1 — M0, design.** The design was written in Physis and moved here on 2026-12-09
(Physis DECISIONS #51); there is no code yet. Implementation starts when Physis ships the
services listed in the [roadmap](docs/roadmap.md): the in-step stage (PS-1) arrives with
Physis 1.1.0.

## Design at a glance

**Kinetic Drive** (from Greek κίνησις, "motion"; DECISIONS #13) is the name of the approach: one
physically consistent model under every vehicle, fidelity chosen per vehicle and per component,
and handling feel tuned by assists on top rather than by fake physics. A vehicle is **composed per entity**: the developer picks each component and its model. Components
include wheels with their own contact, suspension and tyre models, engine, clutch, gearbox, transfer
case, differentials, brakes, steering, aero, damage and each assist. Models are built in or the
game's own.

- **Range of models.** From a ray-cast wheel and a grip curve up to linkage suspensions, Magic Formula
  tyres and a full driveline: torque converter, dual clutch, limited-slip and Torsen differentials,
  ABS, TCS and ESC. The driveline is solved implicitly inside the physics step.
- **Deformable tyres** with soft-body physics: visual only, a flexible-ring model, or a full soft
  body that wraps around obstacles, runs flat and bursts.
- **Semi-arcade feel** comes from tunable **assists** on top of a consistent model, not from fake
  physics. Presets (Arcade, Semi-arcade, Sim-lite, Simulation) are optional, editable templates.
- **Simulator-grade components**, all optional: tyre data fitting, track surface data, aero maps,
  chassis flex, thermal models, a 1 kHz loop for direct-drive wheels, telemetry export.
- **Vehicle types:** cars, trucks, trailers, motorcycles, tracked and off-road vehicles, rail, boats
  and aircraft, all on the same engine and driveline.

## What it asks from Physis (physics)

- An in-step stage with substeps, so tyre and driveline forces act in the same step.
- Body state and forces at points.
- Batch rays and shape casts for wheel contact.
- Contacts, multibodies for linkage suspensions, compliant and breakable joints.
- Materials with tyre data per surface, fields (wind, water, terrain), points of interest for LOD.
- Soft-body extensions for full soft-body tyres.

The full list is in [design §11](docs/design.md).

Crate: `pragma_vehicles`. 

## Reliability

The rules of pragma.core and Physis apply:
- **Deterministic (tier A).** The plugin's results are the same on any number of workers, in replays
  and on every peer of a networked game.
- **No panics.** Failures are typed errors or reported recoveries.
- **Fault isolation.** A fault in one item is contained by Physis's extension isolation: the step
  is rolled back, the item is disabled and reported, and the plugin's own fallback runs.
- **Fault injection.** Every milestone includes fault-injection tests.

## Documentation

- [Design](docs/design.md)
- [Roadmap](docs/roadmap.md)
- [Decision log](DECISIONS.md)
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)

## License

[Apache-2.0](LICENSE) © 2026 razed.production.
