# Install

Windows only. Takes a few minutes.

## 1. Get the files

1. Download `vX.Y.Z-Optiscaler-F5.zip` from the [latest release](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/releases/latest).
2. Get NVIDIA's model file `nvngx_dlssnr.dll` (it is not in the zip):
   - **RTX 50:** NVIDIA's original signed 310.8 file.
   - **RTX 20 / 30 / 40:** ShortFuse's cross-generation 310.8 file, from the pinned post in the RenoDX Discord.

   Check the file against the SHA-256 in the [setup guide](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.40/INSTALL-DLSSNR.md#choose-the-correct-runtime) with
   `Get-FileHash .\nvngx_dlssnr.dll -Algorithm SHA256` in PowerShell.

## 2. Put them in the game

1. Close the game **and** its launcher.
2. Find the folder with the game's real `.exe` (often below the game's main folder, e.g. `Binaries\Win64` or `bin\x64`).
3. Back up any mod files already there (`dxgi.dll`, `winmm.dll`, `OptiScaler.ini`, an `OptiScaler` folder).
4. Extract **the whole zip** into that folder, then put `nvngx_dlssnr.dll` next to it.
5. Run `setup_windows.bat` and choose **NVIDIA**. It renames `OptiScaler.dll` to a name the game loads (`dxgi.dll` is the
   usual choice) and creates an uninstaller.

The name matters per game type: Vulkan games, emulators and dxvk need `winmm.dll` or `version.dll`. See
[Pick your setup](Pick-Your-Setup).

## 3. Turn it on

1. Start the game. If it has DLSS, select it in the game's graphics settings.
2. Press **Insert** to open the OptiScaler menu, enable **Neural Rendering** and start with **one pass**.
3. Save in the menu. Some changes (frame generation output, plugins) need a restart.

## If something is off

- **No menu at all:** an `OptiScaler.ini` copied from another game can hold that game's exe name. Set
  `[ProcessFilter] TargetProcessName=auto`.
- **Antivirus warning:** see [FAQ](FAQ).
- Anything else: [Troubleshooting](Troubleshooting).

Full guide with game notes: [INSTALL-DLSSNR.md](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.40/INSTALL-DLSSNR.md).
