# pragma.plugins-vehicles

![License](https://img.shields.io/badge/license-Apache--2.0-blue)

**pragma.plugins-vehicles** is a pure-Rust vehicles plugin for Continuum, the pragma physics engine.
It simulates suspension, engine, wheels, tyres and transmission plausibly, **with a choice**: each
vehicle picks its components and models, from pleasant semi-arcade handling to a full driving
simulator, on one API and the same outputs for audio and gameplay.

## Place in the pragma ecosystem

This repository is a **plugin** of [Continuum](https://github.com/razedproduction/pragma.component-physics), the physics engine of the pragma ecosystem.
Plugin support (finding, loading, versions, enabling per project) belongs to the pragma asset
component. The plugin uses **only Continuum's public API**: its
[physics services](https://github.com/razedproduction/pragma.component-physics/blob/master/docs/plugin-services.md) and extension points. It adds no physics
solver of its own, since every solver lives in the engine (Continuum DECISIONS #53). What it needs
and does not find there is requested from Continuum as a generic service.

| Component | What it is |
|---|---|
| [pragma.core](https://github.com/razedproduction/pragma.core) | Threads, jobs, the frame graph, async tasks |
| [Continuum — pragma.component-physics](https://github.com/razedproduction/pragma.component-physics) | The physics engine; provides the services this plugin uses |
| [pragma.component-assets](https://github.com/razedproduction/pragma.component-assets) | Assets; hosts plugin support (loading, versions) |
| [pragma.plugins-vehicles](https://github.com/razedproduction/pragma.plugins-vehicles) | Vehicles plugin |
| [pragma.plugins-characters](https://github.com/razedproduction/pragma.plugins-characters) | Active characters plugin |

## Status

**0.0.1 — M0, design.** The design was written in Continuum and moved here on 2026-12-09
(Continuum DECISIONS #51); there is no code yet. Implementation starts when Continuum ships the
services listed in the [roadmap](docs/roadmap.md): the in-step stage (PS-1) arrives with
Continuum 1.1.0.

## Design at a glance

A vehicle is **composed per entity**: the developer picks each component and its model. Components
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

## What it asks from Continuum

- An in-step stage with substeps, so tyre and driveline forces act in the same step.
- Body state and forces at points.
- Batch rays and shape casts for wheel contact.
- Contacts, multibodies for linkage suspensions, compliant and breakable joints.
- Materials with tyre data per surface, fields (wind, water, terrain), points of interest for LOD.
- Soft-body extensions for full soft-body tyres.

The full list is in [design §11](docs/design.md).

Crate: `pragma_vehicles`. 

## Reliability

The rules of pragma.core and Continuum apply:
- **Deterministic (tier A).** The plugin's results are the same on any number of workers, in replays
  and on every peer of a networked game.
- **No panics.** Failures are typed errors or reported recoveries.
- **Fault isolation.** A fault in one item is contained by Continuum's extension isolation: the step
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
