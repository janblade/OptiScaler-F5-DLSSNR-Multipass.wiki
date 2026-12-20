# The setup program

`OptiScaler-F5-Setup.exe` puts OptiScaler-F5 into a game and takes it out again. It is a separate download on the
[latest release](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/releases/latest). It is new in v0.1.43, so
please tell us if something goes wrong.

It is not signed, so Windows may warn you the first time you start it.

## Install into a game

1. Close the game.
2. Run the setup and press **Get the latest release**. It checks the size and SHA-256 that GitHub lists before it uses
   the file. You can also pick the nightly build, a release zip you already have, or put the setup into an extracted
   release folder and run it there.
3. Pick the game's `.exe` and the **Kind of game**: DirectX 12, DirectX 11 or Vulkan, each with or without an upscaler in
   the game, or dxvk. This sets what that kind of game needs. Not sure? See [Pick your setup](Pick-Your-Setup).
4. Under **Neural Rendering file**, the setup suggests the `nvngx_dlssnr.dll` for your card. Press **Download** to get it.
5. Read the list of changes and press **Set up this game**.

If a file is already there, you choose: **Replace** (the old one goes to the backup folder) or **Keep**. Your own
`OptiScaler.ini` is kept unless you say otherwise.

## Change it later

Under **Installed games**, with the game closed:

- **Configure...** changes settings worth choosing before the game starts (frame generation, plugins, HDR, menu key,
  log), the Neural Rendering file, and the file name OptiScaler-F5 runs under.
- **Reset to preset...** goes back to the release's own settings plus a preset. Your menu key, LUTs, weights, language and
  theme are kept unless you untick them.
- **Remove** deletes only what the setup put there and puts your old files back. If you changed `OptiScaler.ini`, your
  version is kept as `OptiScaler.ini.f5kept`.

## Good to know

- It goes online only when you press a download button.
- Backups are in `OptiScaler-F5 Backup` inside the game folder.
- Downloads stay in `%LOCALAPPDATA%\OptiScaler-F5\downloads`, about 200 MB each. You can delete that folder any time.
- It does not find out the kind of game for you yet, and it cannot update an older install that was made by hand.

More detail: [installer/README.md](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/installer/README.md).
