# Caleb Dickenson

Game designer and technical artist in Grand Rapids, Michigan. I run **Rotten Sewer Productions**, a one-person studio. I'm a designer, not a programmer: I design the games, direct the art and make the calls, and Claude Code agents write the code to my specs in Godot 4 and Blender. When something blocks a bigger goal, I come up with a creative fix and design it so the agents can build it.

## Games

**Mind Prison: The Last War**: a war-computer strategy game, released on Steam. [Store page](https://store.steampowered.com/app/4703150)

<img src="images/mind_prison.jpg" alt="Mind Prison: The Last War key art" width="600">

**Tour of Hell**: Vietnam War tactical first-person shooter in Godot 4.7. In production, playable build. Private repo.

<img src="images/tour_of_hell_huey.jpg" alt="Tour of Hell: a Huey on the landing zone at dawn" width="49%"> <img src="images/tour_of_hell_firebase.jpg" alt="Tour of Hell: the firebase at dusk" width="49%">

**Broken Provinces: Dark Shadows**: 3D fantasy real-time tactics game with regiment battles and a campaign map. In production, playable build. [Repo](https://github.com/CDickensonGMaker/broken-provinces-dark-shadows)

<img src="images/dark_shadows_army.jpg" alt="Broken Provinces: Dark Shadows, Human Empire army library built by Blender scripts" width="600">

## Public repos

| Repo | What it is |
|------|------------|
| [broken-provinces-dark-shadows](https://github.com/CDickensonGMaker/broken-provinces-dark-shadows) | Regiment battles, battle AI, campaign layer and a scripted Blender unit pipeline (Godot 4.7), designed by me and built with Claude Code agents |
| [broken-provinces-rpg](https://github.com/CDickensonGMaker/broken-provinces-rpg) | Earlier version of a PS1-style open world action RPG, now being reworked (Godot 4.7) |
| [Terrain-Engine](https://github.com/CDickensonGMaker/Terrain-Engine) | This is the earlier standalone terrain lab. It has been reworked several times since: the current version builds playable maps from real-world elevation data in Tour of Hell, and Broken Provinces: Dark Shadows uses its procedural terrain for battle maps. |
| [gdscript-lsp](https://github.com/CDickensonGMaker/gdscript-lsp) | Claude Code plugin that feeds the Godot editor's GDScript errors back to Claude, built with Claude Code agents to my design |

## How I work

I design, and Claude Code agents build, working as a production team. The setup has three zones:

**Decide**
- One rulebook every agent reads first
- A design council that argues a question from several angles and records the ruling
- Project pillars that every decision is checked against
- A memory of past rulings so the same question is not decided twice

**Make**
- Godot and Blender agents that work inside the tools through MCP servers
- Repeatable recipes for recurring jobs: characters, animation, exports, cutscenes

**Check and run**
- A read-only reviewer agent that returns PASS or REJECT against the task's stated finish line
- Numeric gates (frame time, triangle and texture budgets, probe results) instead of "looks fine"
- One laptop shared between jobs through a lock file

## Skills

Game design · Game AI design · Blender (modeling, rigging, animation) · Godot 4 · Directing Claude Code agents + MCP · Git / Git LFS
