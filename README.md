# Level feet

A Blender effect that cuts slanted furniture legs off flat, where they meet the floor.

![Two slanted green chair legs. The left one stands on one edge. The right one is cut flat on the floor](images/preview.jpg)

- **Like a real saw cut:** the leg keeps its shape right down to the floor
- **Stays right** when the leg or the furniture moves
- **CC0:** free for anything, with no credit needed

## Quick start

1. Append the node group **Level feet** from `Level feet.blend`.
2. Add a Geometry Nodes modifier to the leg, and choose **Level feet**.
3. Set **Assembly** to an object that stands on the floor, such as the empty that holds the furniture.
4. Make the leg slightly too long, so that all of its foot goes below the floor.

The leg on the left in the picture has no effect on it, and the one on the right has. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Assembly | An object that stands on the floor. Its Z axis is up |

## Textures

None are included. The legs are a [Turned part](https://github.com/StoryUniverseStudio/turned-part) in [Worn paint](https://github.com/StoryUniverseStudio/paint-worn), which lists its textures.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and settings are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** made the effect with Blender's Python tools, rendered the pictures and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version. It was part of [Windsor chair](https://github.com/StoryUniverseStudio/windsor-chair) before. There it left a thin lip beside the foot, which is gone
