# Troubleshooting

The full guide is [TROUBLESHOOTING.md](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.40/TROUBLESHOOTING.md). It is written so you can also hand it, with your log,
to an AI assistant.

## Get a log first

Step by step: [Sending logs](Sending-Logs).

In `OptiScaler.ini` set `[Log] LogToFile=true` and `LogLevel=2`, start the game, make the problem happen, close the game.
`OptiScaler.log` is next to the game's exe. Turn logging off again afterwards: it can cause stutter.

## Quick checks

- **Right version?** The log's first line names the build. An old DLL left in the folder is a common cause.
- **Right process?** `Game's Exe: <name>.exe` must be the game, not its launcher.
- **Right proxy name?** `OptiScaler working as <name>.dll`. Next to dxvk it must not be `dxgi.dll`.
- **Plugins?** Third-party `.asi` plugins are not part of OptiScaler. Test once with `[Plugins] LoadAsiPlugins=false`.

## Common problems

| Problem | Where to look |
|---|---|
| Neural Rendering does nothing on a GTX card | It needs an RTX card; see the guide's DLSS-NR section. |
| "create failed ... FAIL_PlatformError" | Wrong or missing `nvngx_dlssnr.dll` for your GPU: [Install](Install). |
| Brightness pumps or flickers on fades and scene cuts | The guide's DLSS-NR section. |
| Flicker or ghosting with Reuse detail between frames | [Steps in the setup guide](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.40/INSTALL-DLSSNR.md#troubleshoot-flickering-or-ghosting-with-reuse-detail-between-frames). |
| F5Low is greyed out | It needs an NVIDIA GPU and `plugins\f5low.dll`; the Frame Generation page shows the reason. |
| XeFG offers only 2x, or the frame cap is not followed | The guide's frame generation section. |
| The game closes at start with dxvk | Both dxvk DLLs next to the exe, and OptiScaler not named `dxgi.dll`. |
| A lot of input lag with frame generation | Framerate page, **Input** on **Auto**, not Off; Reflex on in the game; 2x on a GPU at its limit. [More](Frame-Generation). |
| "F5Low frame generation is off" with the DLSS-G generator | NVIDIA's Streamline files are missing from `OptiScaler\streamline`: [Frame Generation](Frame-Generation). |
| Slowdowns on an 8 GB card with Neural Rendering on | [Low video memory cards](Low-Video-Memory-Cards). |
| "Device hung" soon after opening a menu, with Finished Picture and frame generation on | Known in v0.1.40 on 8 GB cards; a fix is in testing. Until it is released, use Neural Rendering after upscaling instead of Finished Picture, and [send logs](Sending-Logs). |

## Reporting a bug

[Open an issue](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/issues) with:

1. `OptiScaler.log` made at `LogLevel=2`, and `OptiScaler.ini`.
2. Your GPU and driver version, and the files in `OptiScaler\plugins`.
3. Whether dxvk, RTSS, ReShade or Special K are installed.
4. For picture problems, a screenshot or short video and when it happens.
5. For a crash, `OptiScaler_crash.dmp` (set `[Log] CrashDump=true` first and make it crash again).
