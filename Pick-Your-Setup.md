# Pick your setup

Two questions decide the setup: **which graphics API the game uses**, and **whether the game has its own DLSS, FSR or
XeSS**. The [setup program](Setup-Program) has a preset for each row below.

| Game | Proxy name | Motion comes from | Guide |
|---|---|---|---|
| DirectX 12 with DLSS, FSR or XeSS | `dxgi.dll` | the game's upscaler | [Install](Install) |
| DirectX 11 with DLSS | `dxgi.dll` | the game's upscaler, run as DLSS on DirectX 12 (`[Upscalers] Dx11Upscaler=dlss_12`) | [Troubleshooting guide](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/TROUBLESHOOTING.md) |
| DirectX 11 without an upscaler | `dxgi.dll` (`winmm.dll` if another mod uses `dxgi.dll`) | [Optical F5Low](Optical-F5Low) | [SETUP-DX11.md](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/docs/SETUP-DX11.md) |
| Vulkan game or emulator | `winmm.dll` or `version.dll` | Optical F5Low, or the game's upscaler | [SETUP-VULKAN.md](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/docs/SETUP-VULKAN.md); with DLSS: [Vulkan games with DLSS](Vulkan-Games-With-DLSS) |
| DirectX 11 on dxvk | `winmm.dll` or `version.dll`, never `dxgi.dll` (dxvk needs it) | Optical F5Low | [SETUP-DXVK.md](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/docs/SETUP-DXVK.md) |
| With ReShade | see the guide | | [SETUP-RESHADE.md](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/docs/SETUP-RESHADE.md) |

## Games without their own upscaler

Open the **Optical F5Low** page in the menu and pick a mode:

- **NR + frame generation:** Neural Rendering and frame generation. Then set the frame generation output, save, and
  restart the game.
- **NR only:** Neural Rendering without frame generation (lower cost).

Run these games in **borderless or windowed** mode.

## Not sure which API the game uses?

Turn on logging (`[Log] LogToFile=true`), start the game once, and follow "Setup check" in the
[troubleshooting guide](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/TROUBLESHOOTING.md): it reads the API and the upscaler from the log.
