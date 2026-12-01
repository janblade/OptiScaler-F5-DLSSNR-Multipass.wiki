# OptiScaler-F5

OptiScaler-F5 is an experimental community version of [OptiScaler](https://github.com/optiscaler/OptiScaler). It adds
**Neural Rendering**: NVIDIA's AI model that changes lighting, detail and colour in a game, with controls for how strong
it is and how much performance it costs. It also adds **Optical F5Low**, which lets Neural Rendering and frame generation
work in games that have no DLSS, FSR or XeSS of their own, and **F5Low**, its own frame generation.

**[Download the latest release](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/releases/latest)** · [Discord](https://discord.gg/xzkNNwxbZu) · [Report a bug](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/issues)

## Start here

| I want to... | Page |
|---|---|
| Install it | [Install](Install) |
| Know which setup fits my game (DirectX 12, DirectX 11, Vulkan, dxvk) | [Pick your setup](Pick-Your-Setup) |
| Tune the effect | [Neural Rendering](Neural-Rendering) |
| Use it in a game without DLSS | [Optical F5Low](Optical-F5Low) |
| Add frame generation | [Frame Generation](Frame-Generation) |
| Share LUTs and weights between games | [Shared LUTs and weights](Shared-LUTs-and-Weights) |
| Fix a problem | [Troubleshooting](Troubleshooting) · [FAQ](FAQ) |
| Change the code | [Contributing](Contributing) |

## What you need

- An NVIDIA RTX 20, 30, 40 or 50-series GPU and a 64-bit game. Older cards can be much slower. AMD and Intel cards can use
  the separate vendor-neutral build (see [FAQ](FAQ)).
- NVIDIA's model file `nvngx_dlssnr.dll`, downloaded separately. Which one depends on your GPU: see [Install](Install).

## Keep in mind

- Neural Rendering costs performance and can flicker or show other artefacts. Start with one pass.
- Do not use it in anti-cheat-protected multiplayer games.

This wiki is written from the repository's own guides. Where a page and the repository disagree, the repository wins:
please open an issue.
