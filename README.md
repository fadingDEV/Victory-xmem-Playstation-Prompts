# Victory-xmem-Playstation-Prompts
Add optional PlayStation button prompts to Victory-xmem

This patch adds an optional PlayStation prompt style to VIctory-xmem. It redraws the controller icons in memory, including Cross, Circle, Square, Triangle, L1/R1, L2/R2, L3/R3, the D-pad, touchpad, and Options button.

The patch is based on [VIctory-xmem](https://github.com/lobomfz/VIctory-xmem/tree/main) `0fd7614`. The prompt hook is limited to the supported Xbox Series master executable. The redraw is adapted from [Darner’s PlayStation prompt implementation](https://github.com/tyr0nsur/Darner/blob/e3dc83a1d3b8fd16de2302d496d4cb11b25bc38f/crates/darner-game/src/prompts/playstation.rs).

### How to try it

From your VIctory-xmem checkout:

```sh
git apply /path/to/VIctory-xmem-playstation-prompts.patch
./build.sh
./run.sh play VICTORY_PROMPTS=playstation
```

To keep it enabled, set `VICTORY_PROMPTS=playstation` in `run.conf` or choose **Controller prompts → PlayStation** in the F1 menu and restart.

### Testing

- The patch applied cleanly to a fresh checkout of `0fd7614`.
- The Windows build succeeded and 139 tests passed, including a mock game-loader test that served the redrawn icons.
