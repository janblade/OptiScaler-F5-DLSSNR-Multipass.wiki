# Optical F5Low

Neural Rendering and frame generation need to know how the picture moves. Games with DLSS, FSR or XeSS hand that over;
many games do not. **Optical F5Low** estimates the motion from the finished picture itself, and uses the game's depth
when it finds it, so both features work there too.

## Turning it on

Open the **Optical F5Low** page in the menu and pick a mode (**NR + frame generation** or **NR only**). With
`[DlssNr] NativeDebugView=true` the page also shows the motion estimate and the depth it picked. Setup per API:
[Pick your setup](Pick-Your-Setup).

## What to expect

- **Motion from the picture has limits.** At a character's outline the estimate cannot always tell which side moves,
  and smooth, low-contrast areas such as skin or sky are hard to track. Neural Rendering on faces can shimmer more than
  in a game that gives real motion vectors. Where a game's own motion is good, it is better: in games with an upscaler,
  keep the motion for frame generation on **Game**.
- **Depth helps.** When the depth finder picks the game's depth, character edges are clearly better. The log says
  whether depth is used.
- **Scene cuts start fresh.** On a hard cut (a camera cut, a loading screen) the motion and Neural Rendering reset.
  That is correct, but in dialogue with many camera cuts it can show as a short change at each cut.

## Cleaner screen borders

**Fill motion that cannot be matched** (on by default) gives cleaner screen borders and edges in generated frames, most
visible when the camera turns fast at a low frame rate. It costs about 0.2 ms at 1440p in games where no depth is found,
almost nothing elsewhere.

## Motion profile

The page offers motion profiles for kinds of games. Profiles that have not beaten Default in the tests are not offered.
Default is the right start.

## Costs

The motion estimate runs every frame, about a millisecond of GPU time. If it costs frames even with Neural Rendering and
frame generation unused, see that entry in the [troubleshooting guide](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/TROUBLESHOOTING.md).
