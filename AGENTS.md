# Level feet: notes for AI agents

One geometry nodes effect for Blender, used as a modifier on other models. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Level feet.blend` | The effect, in a node group called `Level feet`. **This is the master** |
| `asset.json` | The version, every setting with its limits, and what it needs |

## What to rely on

- **It cuts along the piece's own Z axis.** A leg that lies along X or Y in its own space will come out wrong.
- **It moves points and never adds or deletes any,** so the surface stays closed and materials stay as they are.
- **All of the foot has to reach below the floor,** or part of it stays rounded.

## Change it

Edit the node group in the Blender file. Keep setting and attribute names the same. Then follow the shared guide.
