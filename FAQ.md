# FAQ

**Does it work on AMD or Intel cards?**
Neural Rendering through NVIDIA's runtime needs an NVIDIA RTX card. A separate vendor-neutral build of the forwarder runs
the same model with DirectX 12 compute instead; releases attach it as `Optional-Vendor-Neutral-DLSS5-Forwarder.zip`. It
still needs `nvngx_dlssnr.dll`, which holds the model's weights. See [AMD and Intel GPUs](AMD-and-Intel-GPUs). F5Low frame generation needs an NVIDIA GPU.

**My antivirus flags it.**
OptiScaler loads by being renamed over a DLL the game imports and hooks Direct3D and Vulkan, which looks like what
malware does. Check the zip's SHA-256 against the release notes and `SHA256SUMS.txt`. Cloud verdicts (ending in `!cl` or
`!ml`) often clear by themselves. If you must play before that, exclude only that one game folder, never a drive, and
never turn real-time protection off. Details: [setup guide](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/INSTALL-DLSSNR.md#if-antivirus-flags-the-download).

**Can I use it online?**
Not in anti-cheat-protected multiplayer games.

**Do I need DLSS in the game?**
No. Games without an upscaler use [Optical F5Low](Optical-F5Low). Games with DLSS give the best motion.

**Why is it slower on my RTX 20 or 30?**
Those cards run a much heavier path of the model. Lower the model resolution and use one pass.

**Can I use Special K with OptiScaler?**
Put `SpecialK64.dll` and an empty file named `SpecialK.dxgi` next to the game's exe and set `[Plugins] LoadSpecialK=true`.
OptiScaler does not load Special K while one of its frame generation inputs is on (the one exception is DLSSG via
Nvngx), because the two clash over the game's swap chain. The log then says "FG Inputs are enabled, LoadSpecialK
disabled".

**Can the menu be in Chinese?**
Yes, see [Compact view, themes and language](Compact-View-and-Themes).

**Where are my settings?**
In `OptiScaler.ini` next to the game's exe. The menu saves over it, so edit the file only with the game closed.

**How do I uninstall?**
If you used the [setup program](Setup-Program), use **Remove** there. Otherwise:
Run the uninstaller that `setup_windows.bat` created, or delete the proxy DLL, `OptiScaler.ini`, `nvngx.dll_dlssnr.dll`,
`nvngx_dlssnr.dll` and the `OptiScaler` folder. If you use junctions, see [Shared LUTs and weights](Shared-LUTs-and-Weights)
first.
