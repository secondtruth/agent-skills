---
name: game-building
license: MIT
description: Build a playable game with a coding agent, from spec to proof of play — a staged spec with one playable loop first, generated or free assets in place of primitives, test tools built into the game, and checks made by looking, listening and playing. Use when building, extending, polishing or fixing a game.
---

# Game building

A game an agent builds rarely fails in the code. It fails because the picture
went unseen, the sound unheard and the keys unpressed: characters walk
backwards through a passing test suite, a horizon stays empty, a menu covers
the screen at one window size. This skill arranges the work so that each step
is seen, heard or played before it counts.

## Concept, engine, spec

**The game before the engine.** Who the player gets to be, the loop they
repeat, and what makes it theirs. Shape that with
the `game-conception` skill when it is among your available skills;
otherwise write those three in a paragraph and have the user confirm it. A game named as the model stands for
its genre and feel: world, characters and names are new.

**The engine** is the one the user names. When the choice is open, it follows
from how the user will watch the work and what they hold at the end, and the
choice is stated with its trade-off in a sentence. A browser game is built in
modules; a single growing file costs whole regenerations and loses features
between them.

**A written spec, built in bounded stages.** Each stage is one system or one
coherent set of fixes, described with numbers in place of adjectives (heights
in metres, speeds, counts, map size) and closed by its own test. The spec names
the usual cheats so that they are recognised: a city of identical boxes, a
mission of two waypoints, a feature that is only a label. A state file records
where the work stands, so a new session resumes from it.

**The first stage is one loop playable from start to end.** A small dense
world comes before a large empty one, and breadth is added once the loop holds.

## References and assets

Reference images sit in a folder of the repository and are what every visual
check compares against. When the user gives a reference video or game, take it
apart first: camera, pace, interface.

**Generate small things, assemble big ones by rule.** Props, characters and
vehicles come from the generators at hand — image first, then image to 3D, then
rig and motion — or from free asset libraries, with each licence recorded
beside the file. Characters share one skeleton so that they share animations.
Buildings come from a kit of pieces and recipes, placement from rules (at a
point, in a row, scattered). A world drawn in code from primitives reads as a
toy, and synthesised beeps read as a stopgap; whatever is still a placeholder
is marked as one.

**Audio hangs on real state.** Each cue is driven by the game-state transition
it belongs to, and the game has a mute that works and persists. Automated runs
start muted.

## Test tools in the game

Build them with the first stage:

- a hook that advances the game a given number of frames, with and without
  rendering: a hidden tab or a headless run fires few animation frames or none,
  and a stepped game is deterministic;
- jumps by URL parameter or a director menu: to a stage, a time of day, a game
  state; invulnerability; spawning by name;
- the game's state exposed for reading, since a number is checked faster than a
  picture.

## What each check proves

A check proves its own domain. A green suite stands beside a visible defect
without outranking it.

| Domain | The check |
|---|---|
| Look | Render, look, fix, render again: representative wide and close views and the critical interface states, at the target window size and a compact one, compared with the reference |
| Movement | Each mover's direction of travel compared with the way it faces, then a few of them filmed and looked at |
| Physics and content | The complete affected content — every track, level or vehicle the change touches — and the real transitions: restart, save and reload, mode changes |
| Performance | Budgets for frame time, draw calls and triangles, measured before and after each change, with the runtime named: a software-rendered run shows correctness, a frame rate comes from the target hardware |
| Audio | State, gain and cue read-backs show that the wiring works; listening is its own check and is reported as done or open |

When an automated step fails, reproduce it with real input and inspect state
and hit-testing before touching the game. Test driver, test camera and game
each have their own defects, and the fix belongs to the one that has it.

## Defects before new systems

A defect the user reports is reproduced, fixed at its cause and shown fixed
before the next system starts. Goals, content and tuning stay as they were: the
test turns green through the fix. A global offset that hides a local fault
moves the fault somewhere else.

## Handover

Before handing over, play the loop and hold the result against the quality that
was asked for; the gaps a first look reveals — an empty distance, an unreadable
sign, a stutter — are closed in the same turn. The report sorts every feature
into three groups: seen, heard or played; runs without errors; open for the
user to try. With it come screenshots or a capture, the controls and the start
command.

## Engine and discipline detail

This skill is the method. For the craft inside it, use what is among your
available skills, for example:

- engine choice, toolchains and headless capture for Godot, Bevy, Babylon.js
  and three.js: [godogen](https://github.com/htdt/godogen);
- camera, game feel, save systems, level design and the other disciplines, per
  engine: [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills);
- a browser 3D action game with generated assets, down to a single shipped
  file: [guizang-game-skill](https://github.com/op7418/guizang-game-skill).
