# AMD and Intel GPUs

On a Radeon or Arc card, OptiScaler-F5 gives you its upscalers (FSR 4 on RX 9000, XeSS or FSR 3.1 on older cards), XeFG
or FSR frame generation, and Neural Rendering through a separate **vendor-neutral** download. F5Low frame generation is
NVIDIA-only, so pick another frame generation output.

> The vendor-neutral Neural Rendering runtime has not yet been confirmed on a real AMD or Intel card in a release.
> Reports with `nr_port.log` are welcome.

## Downloads

From the [latest release](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/releases/latest):

| File | What it is | Needed for |
|---|---|---|
| `vX.Y.Z-Optiscaler-F5.zip` | OptiScaler with its upscalers and frame generation libraries | everything |
| `Optional-Vendor-Neutral-DLSS5-Forwarder.zip` | a vendor-neutral `nvngx.dll_dlssnr.dll`, `nr_port.ini` and a README | Neural Rendering on AMD / Intel |
| `nvngx_dlssnr.dll` **310.9** | NVIDIA's DLSS-NR model; the port reads its weights from it | Neural Rendering; you supply it, it is in no zip |

The main zip also has an `nvngx.dll_dlssnr.dll`, but that one goes through NVIDIA's driver and cannot start on AMD or
Intel. The optional zip's file of the same name replaces it.

## Settings

The zip's defaults are tuned for NVIDIA. The one setting you **must** change is **FG Output**: F5Low turns itself off on
a non-NVIDIA card.

| What | ini key | Choice |
|---|---|---|
| Upscaler, DirectX 12 | `[Upscalers] Dx12Upscaler` | `auto` picks FSR 4 on a capable card, else XeSS; or `ffx` (FSR 3.1 / 4) |
| Upscaler, DirectX 11 | `[Upscalers] Dx11Upscaler` | `xess_12` or `ffx_12` (run on the DirectX 12 bridge) |
| Upscaler, Vulkan | `[Upscalers] VulkanUpscaler` | `xess` or `ffx` |
| FG Output | `[FrameGen] FGOutput` | `fsrfg` or `xefg`; never `f5low` |

- Do not pick `dlss` or `dlss_12` on AMD: they fall back to FSR 2.2.
- Low latency: the default is XeLL. Anti-Lag 2 (`[Framerate] LowLatencyOutput=antilag2`) works through fakenvapi on an
  AMD card, which is not in the zip.
- Edit `OptiScaler.ini` only with the game closed: the menu saves its own copy over the file.

## Neural Rendering on AMD and Intel

The vendor-neutral `nvngx.dll_dlssnr.dll` runs the model itself with DirectX 12 compute and DirectML, so it needs no
NVIDIA driver. It runs the small network of the 310.9 model, about half the cost of the main one.

1. Install OptiScaler as in [Install](Install), then copy `nvngx.dll_dlssnr.dll` and `nr_port.ini` from the optional zip
   over the ones in the game folder, and put the 310.9 `nvngx_dlssnr.dll` directly next to the game's exe.
2. In the menu, open **Neural Rendering** and enable it.
3. The status line must say **Model backend: vendor-neutral port**. If it says **NVIDIA NGX**, the default file is still
   loaded: copy the optional zip's file again.
4. `nr_port.log` next to the DLL must say `network: small`. `network: main` means it found an older `nvngx_dlssnr.dll`
   (some games ship one in a subfolder): put the 310.9 one directly next to the exe.
5. Start light: **1 pass** and a lower **model resolution**, then raise it while the frame rate holds.

Keep the shipped `nr_port.ini`: its settings are the tested fast ones. For a speed report, set `prof=1` in it, play for a
minute and send `nr_port.log`.

Use a DirectX 12 game for Neural Rendering on these cards. Details: "Run without an NVIDIA GPU" in the
[setup guide](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.40/INSTALL-DLSSNR.md) and the README in the optional zip.
