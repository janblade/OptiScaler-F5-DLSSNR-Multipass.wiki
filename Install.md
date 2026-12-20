# Install

Windows only. Takes a few minutes.

**The easy way:** the [setup program](Setup-Program) downloads the release and the model file, shows every change first
and can take it all out again. The steps below are for doing it by hand.

## 1. Get the files

1. Download `vX.Y.Z-Optiscaler-F5.zip` from the [latest release](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/releases/latest).
2. Get NVIDIA's model file `nvngx_dlssnr.dll` (it is not in the zip):
   - **RTX 50:** NVIDIA's original signed **310.9.16** file.
   - **RTX 20 / 30 / 40:** ShortFuse's cross-generation **310.9.16** file.
   - **RTX 20 / 30, optional:** this project's patched builds **V7 / V7B** and **V8 / V8B**.

   All of them are on our [dlssnr-runtimes](https://github.com/janblade/dlssnr-runtimes) page.

   Check the file with `Get-FileHash .\nvngx_dlssnr.dll -Algorithm SHA256` in PowerShell:

   | File | SHA-256 |
   |---|---|
   | NVIDIA 310.9.16 (RTX 50) | `2BC19BC09A7B89DD44F73E2AC0108FCC586E2154BDD0830F242F4F040E28789F` |
   | ShortFuse 310.9.16 (RTX 20/30/40) | `CDFA6C1EC784867182164C7836F324F087B5C9F374D0C9FE46F54999FEABF3ED` |
   | V7 / V7B / V8 / V8B | the hash given on the [dlssnr-runtimes](https://github.com/janblade/dlssnr-runtimes) page |

   The modified files show no valid NVIDIA signature in Windows; that is expected for these exact hashes.
   The older 310.8 files still work; their hashes are in the
   [setup guide](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/INSTALL-DLSSNR.md#choose-the-correct-runtime).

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

## Updating

Replace `OptiScaler.dll` (it has the name you gave it: `dxgi.dll`, `winmm.dll`, ...), `nvngx.dll_dlssnr.dll` and
`OptiScaler\plugins\f5low.dll`, and copy the new `OptiScaler\themes` and `OptiScaler\nr_kernels` folders. Your
`OptiScaler.ini` stays as it is. The release notes say when a version needs more or less than this.

## If something is off

- **No menu at all:** an `OptiScaler.ini` copied from another game can hold that game's exe name. Set
  `[ProcessFilter] TargetProcessName=auto`.
- **Antivirus warning:** see [FAQ](FAQ).
- Anything else: [Troubleshooting](Troubleshooting).

Full guide with game notes: [INSTALL-DLSSNR.md](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/INSTALL-DLSSNR.md).
