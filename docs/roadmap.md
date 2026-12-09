# Vehicles plugin roadmap

A vehicle is composed per entity from optional components with interchangeable models; presets
are optional, editable templates ([design](design.md)).

Legend: ✅ done · 🚧 in progress · 📋 planned

The plugin has its own versions (DECISIONS #9, #11): V1–V3 are 0.1–0.3, 1.0.0 follows V3, V4 is 1.1.0. Every milestone lists the Continuum services
([plugin services](https://github.com/razedproduction/pragma.component-physics/blob/master/docs/plugin-services.md))
it needs and the Continuum milestone that ships them; work on a milestone starts when they are
released. Each milestone ends with reference scenes, golden hashes (tier A), a bench and a
fault-injection run.

## M0 — Design (0.0.1)

- [x] Design moved from Continuum ([design](design.md), DECISIONS #1–#7)
- [x] Services this plugin needs listed (design §11)
- [ ] Workspace skeleton: `pragma_vehicles`, toolchain, lints, `deny.toml`, CI against Continuum
- [ ] Reference scenes and acceptance metrics written as specs (acceleration, top speed, braking,
      skid pad, lane change, jump landing, rollover threshold)

## V1 — Semi-arcade and arcade (0.1.0)

Continuum prerequisites: PS-1 in-step stages (Continuum M8, 1.1.0); PS-2, PS-5, PS-11, PS-15,
PS-16 (M3); PS-4 batch queries (M4); PS-10 filtering (exists).

- [ ] `pragma_vehicles` plugin: registration with its services, in-step stage, `PhysicsFrame` section,
      checkpoint state, asset validators; component model with model traits, driveline graph assembled and validated from the
      present components, run-time swaps; `VehicleProfile` and editable `VehiclePreset` assets with validation;
      in-step stage with substeps; the simplest models rewritten from the behaviour and tests of Continuum's `DynamicRayCastVehicleController` (`342bec4`), no code copied (DECISIONS #10)
- [ ] Wheel contact (ray, sphere/cylinder casts in batches); spring-damper suspension, bump stops, anti-roll bars
- [ ] Slip-based tyres with friction ellipse and load sensitivity; surfaces per `MaterialId`
- [ ] Engine torque curve, rev limiter, engine braking; automatic gearbox; open/locked/simple LSD diffs; brakes with bias, handbrake
- [ ] Implicit driveline solve
- [ ] Assists (§2) as components; built-in Arcade and Semi-arcade templates
- [ ] Reference scenes and metrics (acceleration, top speed, braking, skid pad, lane change, jump); bench: 200 vehicles ≤ 1 ms; fault injection

## V2 — Sim-lite and simulation (0.2.0)

Continuum prerequisites: PS-7 motors changed every step (M2); PS-8 compliance (M6).

- [ ] Brush model with relaxation, Magic Formula with combined slip; camber thrust; self-aligning torque, force feedback
- [ ] Engine inertia, losses, idle, stall, turbo; clutch with slip, torque converter, manual/sequential/automatic/DCT
- [ ] Clutch-pack LSD, viscous, Torsen, centre diffs, AWD; ABS/TCS/ESC as controllers
- [ ] Kinematic suspension geometry (camber/toe curves, roll centres)
- [ ] Tyre pressure as a state at every level; **Visual** tyre deformation; **flexible-ring** deformable tyres (punctures, run-flat, obstacles)
- [ ] Motorcycles and bicycles (balance assist), trailers; telemetry; audio outputs (engine, tyres, suspension)

## V3 — Full range (0.3.0)

Continuum prerequisites: PS-6 multibodies with Jacobians, PS-12 takeover (M6); PS-9 breakable joints
(M3); PS-14 fields with S4 aero and S7 hydro (M8); PS-13 soft-body extensions (scheduled by Continuum
when this milestone starts).

- [ ] Suspension linkages as multibodies (double wishbone, MacPherson, multi-link, solid axle)
- [ ] Tracked vehicles, off-road (low range, winches), rail
- [ ] Boats (S7) and aircraft/helicopters (S4) on the same engine and driveline
- [ ] Damage (breakable wheels/suspension, alignment), LOD down to kinematic paths
- [ ] Handling-target tuning tool, test-track example; 2D vehicles
- [ ] Tyre temperature and wear (optional)
- [ ] **Full soft-body tyres** (bursts, rolling off the rim), on Continuum's PS-13 (gas-pressure law with leak
      for closed soft bodies, soft-body solve in a moving frame, attachments to fast-rotating bodies)

## 1.0.0 — API review (after V3)

- [ ] API review, complete rustdoc, versioning policy, the supported Continuum range, publication

## V4 — Simulator-grade components (1.1.0)

Continuum prerequisites: PS-8 chassis flex (M6); S3 dense wind for wakes (M15).

- [ ] Tyre data fitting tool (Magic Formula, flexible ring)
- [ ] Track surface data: bumps along the track, grip areas, rubber, wetness, temperature
- [ ] Aero maps (ride height, pitch, roll, yaw), wake through S3
- [ ] Chassis flex; thermal models (engine, brakes, tyres); fuel mass
- [ ] 360–1000 Hz loop for tyres, driveline, steering; force feedback at that rate; telemetry export
