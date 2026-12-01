# Frame Generation

OptiScaler can generate frames between the game's real ones. You pick an **FG Input** (where the frames and motion come
from) and an **FG Output** (what generates them). Changing the output needs a restart.

| FG Output | What it is | Needs |
|---|---|---|
| **XeFG** | Intel's frame generation | DirectX 12 (DirectX 11 and Vulkan through OptiScaler's bridge) |
| **F5Low** | this fork's own frame generation, up to 6x | an NVIDIA GPU; `OptiScaler\plugins\f5low.dll` (in the zip) |
| **DLSS-G** | NVIDIA's frame generation | an RTX GPU and NVIDIA's Streamline files (helper script in the zip) |
| **FSR FG** | AMD's frame generation | |

## F5Low

Set **FG Output** to **F5Low**, then pick its **Frame Generator**: **XeFG Tensor** (the default), **DLSS-G (NVIDIA)** or
**XeFG (Intel library)**. Save and restart. The overlay shows `F5Low 2x` (up to 6x) while it runs, and the Frame
Generation page says which generator really runs, with the reason on hover. Details:
[F5LOW-FRAME-GENERATION.md](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.40/docs/F5LOW-FRAME-GENERATION.md).

## DLSS-G

Use one owner of frame generation: the game's own (or an external unlocker), or OptiScaler's, not both. Adding NVIDIA's
files and choosing the owner: [DLSS-FRAME-GENERATION.md](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.40/docs/DLSS-FRAME-GENERATION.md).

## Frame cap and latency

The Framerate page sets the frame cap and low latency. Only one thing should own them: the game's Reflex, XeLL, or
OptiScaler's limiter. If the cap is not followed, or XeFG offers only 2x, see the frame generation part of the
[troubleshooting guide](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.40/TROUBLESHOOTING.md).
