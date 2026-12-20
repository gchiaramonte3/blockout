# Directional shadows in Blockout

[Side by side](comparison.mp4) · [Before](before.mp4) · [After](after.mp4)

![A 10 cm arch and stairs at the origin and 55 m away, before and after the patch](comparison.png)

Both runs use the same five primitives, sun direction and two camera moves. The first three seconds show a 10 cm arch at the origin. The next three show the same set translated 55 m along X. Each individual video contains two 1280 × 720 exports at 24 fps joined at frame 72. The comparison adds labels. All videos are silent.

- [Original renderer](https://github.com/shrimbly/blockout/commit/b46d06f5a0568f1776321aaeb0af67aae8f5cd94)
- [Patched renderer](https://github.com/gchiaramonte3/blockout/commit/45a416b587be3d02db95f1c598823ed4b3266a10)

## Reproduce

**Use a fresh, disposable scene.** Both operation files clear the current objects and camera keys. Keep the renderer checkout on the version you want to test and save [repro.json](repro.json) and [repro-offset.json](repro-offset.json) next to it.

Start Blockout on the disposable scene, open its browser tab, and check the active scene before applying either file. From the renderer checkout, run the following with the paths adjusted for your copies.

```sh
node bin/canvas.mjs ls
node bin/canvas.mjs ops ../repro.json
node bin/canvas.mjs snapshot --view shot --t 1.5
node bin/canvas.mjs export --width 1280 --height 720 --fps 24 --grid off --name origin
node bin/canvas.mjs ops ../repro-offset.json
node bin/canvas.mjs snapshot --view shot --t 1.5
node bin/canvas.mjs export --width 1280 --height 720 --fps 24 --grid off --name offset
```

In each shot, look at the floor through the arch, the edge of the stairs and the contact between the small sphere and the floor.
