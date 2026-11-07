# Hold My Items — Resource Pack & Lua Documentation

> **Source revision:** generated from `HoldMyItems_Generic_Block_IK_Find_Source.zip` supplied in this conversation (the most recent full source archive). The source includes Minecraft 26.2 naming, `ik.find`, first-person particles, the Blockbench-style editor and Blueprints. Documentation is a source review, not a verified game build.

This guide teaches how to author first-person animations using HMI's Lua resource-pack scripts and keyframe/Blueprint tools. Start with **Getting Started** if you have never written a Lua script; use the API index for exact function names.

## Getting started

1. [Quick start: your first pack](Guide-Getting-Started)
2. [Resource-pack layout and `loader.lua`](Guide-Resource-Packs-And-Loader)
3. [How `update()` executes: time, scopes, and shared data](Guide-Update-Loop-And-State)
4. [The four script stages and transform order](Guide-Script-Stages)
5. [Lua language patterns for HMI](Guide-Lua-Fundamentals)
6. [Matrix transforms, pivots and coordinate spaces](Guide-Matrices-And-Coordinates)

## Editors

- [Animation editor: workflow and panels](Editor-Animation-Editor)
- [Keyframes, graph, interpolation and model parts](Editor-Keyframes-And-Model-Parts)
- [Blueprint editor: nodes, wires and conditions](Editor-Blueprint-Editor)
- [Blueprint variables, generated code and export](Editor-Blueprint-Export)
- [Sound/particle events and project files](Editor-Events-And-Project-Files)

## Lua API by binding

- [Full global/function index](Reference-Api-Index)
- [Runtime globals and compatibility caveats](Reference-Runtime-Availability)
- [Keyframe state-machine API](Lua-Keyframes)
- [Particles](Lua-Particles) and [IK targeting](Lua-Ik)
- [Matrices](Lua-Matrices), [model parts](Lua-Model-Parts)
- [Player](Lua-Player), [item](Lua-Item), [item registry](Lua-Items)
- [Context](Lua-Context), [shared state](Lua-Shared)
- [Math](Lua-Jmath), [easings](Lua-Easings), [debug overlay](Lua-Debug)
- [Unregistered/stub binding classes](Lua-Optional-And-Stub-Bindings)

## Recipes & maintenance

- [Tips & tricks: interpolation, spring counters, pendulum, sway, overshoot](Guide-Tips-And-Tricks)
- [Troubleshooting and compatibility](Guide-Troubleshooting)
- [Copyable example scripts](Lua-Examples)
- [Source coverage and limitations](Reference-Source-Notes)

### Screenshots

The editor/Blueprint pages contain **SCREENSHOT PLACEHOLDER** blocks with suggested filenames so you can paste your own captures later. No imagery is invented.

### Important conventions

- Ordinary scripts use **LuaJ/Lua 5.2-style** syntax and a top-level `function update()`.
- HMI records transforms on **20 client ticks per second, with three substeps per tick**, then interpolates during rendering.
- The script category `item_model` is different from `item`: it changes **individual baked model quads**, not the entire held item.
- HMI's historical `context.isLeft` name is potentially misleading: the active tick code supplies a `rightArm` value to it. Confirm the physical-side convention in your resource pack before mirroring a pose.
