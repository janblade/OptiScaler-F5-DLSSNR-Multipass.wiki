# Low video memory cards

**For:** graphics cards with 8 GB of video memory or less, running Neural Rendering and/or frame generation.

## The problem

The game runs fine, then drops to a crawl when Neural Rendering is on; turn it off and it is smooth again. The game,
Neural Rendering and frame generation together need more video memory than the card has, so Windows moves memory out to
normal RAM and back every frame. Neural Rendering's memory is used every frame, so when it is moved out, everything waits.

## The fix

Tell OptiScaler to keep its own memory on the card, so Windows moves the game's memory out first instead.

1. Close the game.
2. In `OptiScaler.ini`, section `[Memory]`, set `ProtectMemory=all`.
3. Start the game. The setting is read once at start.

| Value | What stays on the card |
|---|---|
| `off` | nothing special, Windows decides |
| `fg` (the default) | frame generation |
| `all` | frame generation, Neural Rendering, OptiScaler itself and DLSS frame generation |

## What to expect

- **Better:** Neural Rendering and frame generation stay fast when memory runs short. In our test on a card squeezed to
  about 8 GB, Neural Rendering stayed around 50 fps where it otherwise fell to about 30 fps or lower.
- **Trade-off:** the game's textures are what gets moved out now, so you may see more texture pop-in for a moment.
- **Not a crash fix:** it helps slowdowns. A crash or "device hung" needs a [report with logs](Sending-Logs).

With logging on, `OptiScaler.log` has a line `GPU memory by module: ... protected NNNN MB`; with `all`, the protected
part includes Neural Rendering and OptiScaler.

## Still too slow?

Lower what uses the most: game textures one step down, DLSS Quality instead of native, Neural Rendering after upscaling or
a lower model resolution instead of Finished Picture, frame generation 2x instead of 4x. To undo, set
`ProtectMemory=auto` and restart.
