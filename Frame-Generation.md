# Frame Generation

OptiScaler can generate frames between the game's real ones. You pick an **FG Input** (where the frames and motion come
from) and an **FG Output** (what generates them). Changing the output needs a restart.

| FG Output | What it is | Needs |
|---|---|---|
| **XeFG** | Intel's frame generation | DirectX 12 (DirectX 11 and Vulkan through OptiScaler's bridge) |
| **F5Low** | this fork's own frame generation, up to 6x | an NVIDIA GPU; `OptiScaler\plugins\f5low.dll` (in the zip) |
| **DLSS-G** | NVIDIA's frame generation | an RTX GPU and NVIDIA's Streamline files (helper script in the zip) |
| **FSR FG** | AMD's frame generation | |
| **Flip Meter (WIP)** | experimental, frames paced by AMD's driver | an AMD GPU, DirectX 12; not tested on an AMD card by us |

## F5Low

Set **FG Output** to **F5Low**, then pick its **Frame Generator**: **XeFG Tensor** (the default), **DLSS-G (NVIDIA)** or
**XeFG (Intel library)**. Save and restart. The overlay shows `F5Low 2x` (up to 6x) while it runs, and the Frame
Generation page says which generator really runs, with the reason on hover. Details:
[F5LOW-FRAME-GENERATION.md](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/docs/F5LOW-FRAME-GENERATION.md).

**DLSS-G as F5Low's generator** also works on RTX 20, 30 and 40 cards: F5Low unlocks NVIDIA's DLSS-G in memory when it
starts (nothing on disk is changed). It needs NVIDIA's Streamline files: put `sl.interposer.dll`, the other `sl.*.dll`
files and `nvngx_dlssg.dll` into the `OptiScaler\streamline` folder (make the folder if it is not there). Without them
F5Low cannot start and shows **"F5Low frame generation is off"**; switch the Frame Generator back to **XeFG Tensor** or
add the files. The Frame Generation page shows what is missing.

## DLSS-G

Use one owner of frame generation: the game's own (or an external unlocker), or OptiScaler's, not both. Adding NVIDIA's
files and choosing the owner: [DLSS-FRAME-GENERATION.md](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/docs/DLSS-FRAME-GENERATION.md).

## Frame cap and latency

The Framerate page sets the frame cap and low latency. Only one thing should own them: the game's Reflex, XeLL, or
OptiScaler's limiter. If the cap is not followed, or XeFG offers only 2x, see the frame generation part of the
[troubleshooting guide](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/TROUBLESHOOTING.md).

**High input lag with frame generation?**
1. Turn NVIDIA Reflex **on** in the game if it has it, and leave V-Sync off.
2. Set an FPS limit a little below the rate you see. The limit counts the frames you **see**, generated ones included.
   Example: the overlay shows 288, set 264. Without a limit, F5Low can stay at exactly twice your screen's refresh rate and
   the delay goes up; this is not solved yet.
3. Framerate page, **Input**: leave it on **Auto**. **Off** switches all low latency off, the game's own Reflex
   included, and the game then queues frames ahead of the GPU. With frame generation that feels like a lot of delay.
4. No Reflex setting in the game, or it must stay off? Set **Force Reflex** to Force Enable, together with the limit
   (v0.1.43 or newer).
5. If your GPU is already at its limit before frame generation (common on RTX 20 cards with Neural Rendering on), use
   2x instead of 4x: generated frames cost GPU time too, and the real frames wait for them.

**Reading the number:** the FPS overlay type **Reflex timings** shows the input latency. Since v0.1.43 it includes the wait
for F5Low, so it can be higher than before in the same game. The overlay also says when low latency is off, and why.
