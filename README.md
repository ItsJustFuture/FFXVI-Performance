# FFXVIPerformanceFix - Project Mission

## Overview

This project is based on FFXVIFix and aims to evolve from a graphics/gameplay fix mod into a performance-oriented optimization framework for Final Fantasy XVI.

The primary goal is to reduce CPU bottlenecks and improve frame pacing while maintaining gameplay stability and visual quality.

This is NOT intended to be a cheat, gameplay modification, or graphics overhaul.

---

## Primary Goals

Investigate and expose configurable CPU-heavy systems including:

* NPC update distance
* Crowd simulation distance
* Object update distance
* Shadow update distance
* Particle simulation distance
* Effect simulation distance
* Streaming distance
* Background update frequency
* LOD update frequency

Whenever possible, expose these as user-configurable INI settings.

---

## Desired Features

### NPC Optimization

Provide controls for:

* NPC activation distance
* NPC update distance
* Distant NPC update throttling

Example:

[NPC]
UpdateDistanceScale=0.75

---

### Crowd Optimization

Provide controls for:

* Crowd density
* Crowd update frequency
* Crowd simulation distance

Example:

[Crowds]
DensityScale=0.75

---

### Shadow Optimization

Provide controls for:

* Shadow update distance
* Shadow caster distance
* Cascade update frequency

Example:

[Shadows]
DistanceScale=0.75

---

### Particle Optimization

Provide controls for:

* Particle simulation distance
* Effect update distance
* Distant particle update throttling

Example:

[Particles]
SimulationScale=0.75

---

## Reverse Engineering Priorities

When identifying new engine systems, prioritize:

1. NPC update loops
2. Crowd simulation systems
3. Object update systems
4. Shadow update systems
5. Particle simulation systems
6. Streaming systems
7. Background worker systems

These are expected to have the highest CPU impact.

---

## Coding Standards

### New Features

Each feature should be isolated into its own module.

Example:

src/Hooks/NPC.cpp
src/Hooks/Shadows.cpp
src/Hooks/Particles.cpp

Avoid placing large amounts of logic directly into dllmain.cpp.

---

### Pattern Scanning

Continue using the existing pattern scanning framework.

Do not hardcode addresses.

All hooks should be version resilient whenever possible.

---

### Hooking

Continue using SafetyHook.

Prefer inline hooks only when necessary.

Document the purpose of every hook.

---

### Logging

All new systems should provide logging through spdlog.

Example:

[PerformanceFix] NPC update distance hook installed
[PerformanceFix] Shadow distance scale set to 0.75

---

## Non-Goals

Do NOT:

* Add cheats
* Modify combat systems
* Modify progression systems
* Modify save data
* Modify online functionality
* Introduce invasive anti-debugging bypasses unrelated to performance

---

## Success Criteria

A successful feature should:

1. Produce measurable CPU reduction.
2. Improve frame pacing.
3. Avoid visible gameplay issues.
4. Be configurable.
5. Be stable across long play sessions.

Performance improvements should be prioritized over visual fidelity where a user-configurable tradeoff is available.
