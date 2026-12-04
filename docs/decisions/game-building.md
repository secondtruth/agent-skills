# Game building skill

## Decision

Build an original `game-building` skill in the engineering plugin, beside `game-conception` in thinking: conception finds the game, this skill gets it built and proven. It is a method (staged spec, assets, test tools, checks by domain, handover), independent of the engine. Engine and discipline detail stays with the large existing collections, which the skill links.

The content comes from a survey of 25 published attempts to build an open-world game with coding agents (what the builds rated best had in common, and what failed again and again) and from one long build session of a browser racing game, whose agent reported what the user had to ask for twice.

## Scouting, 2026-12-04

Discovery terms: game development, game, three.js game, gamedev, on the GitHub topics `claude-skills`, `agent-skills` and `claude-code-skills`. Each SKILL.md below was fetched and read.

| Find | Kind | Verdict |
|---|---|---|
| [op7418/guizang-game-skill](https://github.com/op7418/guizang-game-skill) (AGPL-3.0) | single skill, no marketplace | Reference: the closest in stance (nobody looked, listened or pressed the keys), written from one browser 3D action game. Bound to that genre and to single-file shipping, and its licence rules out adapting the text. The frame-stepping hook and the three-group report are ideas it shares with our own sources; they are written here in our own words. |
| [htdt/godogen](https://github.com/htdt/godogen) (MIT) | two skills, no marketplace | Reference: engine choice, toolchains and headless capture for Godot, Bevy, Babylon.js and three.js, plus asset generation. |
| [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) (Apache-2.0) | 79 skills and a router, Claude plugin marketplace | Reference: engines, disciplines and genres in depth. It routes a task to craft knowledge; it holds no method for an unattended build and its proof. |
| [zenstory-ai/novel-to-game](https://github.com/zenstory-ai/novel-to-game) (MIT) | five skills | Not used: adapts novels; its blind playtest as a first-time player is a good idea for a later revision. |
| [efeislekel/game-forge-claude-skill](https://github.com/efeislekel/game-forge-claude-skill) (no licence) | single skill | Rejected: a repackaging of two other collections without a licence of its own. |

## Review scenarios

Desk review of the instructions, without independent behavioural runs:

- "Build me a racing game" yields a paragraph of concept, an engine named with its trade-off, and a first stage that is one race from start to finish.
- A test suite passes while the screenshots show an empty horizon: the look check fails and the stage stays open.
- A locator click times out on a visible button: real input and hit-testing are tried before the game is changed.
- The user reports road geometry faults: they are reproduced and fixed at the cause before a new game mode starts, with checkpoints and par times untouched.
- "Make it more realistic" after a handover is the case the handover section exists to prevent.

## Delivery state

Source skill, plugin descriptions and keywords, and the README row are updated; the engineering manifests are bumped in the same pull request. Installed copies remain generated outputs.
