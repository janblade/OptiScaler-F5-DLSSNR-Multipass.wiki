# Neural Rendering

Neural Rendering runs NVIDIA's DLSS-NR model on the game's picture; OptiScaler drives the model and lets you shape the
result. Every option has a tooltip in the menu. The long explanations are in
[NR-MENU-DETAILS.md](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/docs/NR-MENU-DETAILS.md).

## Good first settings

1. **One pass.** Extra passes cost more and compound artefacts.
2. **Model resolution:** lower it if the cost is too high. RTX 20 and 30 cards run a much heavier path and usually need it.
3. Change one thing at a time and compare with Neural Rendering off.

## Where it runs (NR Pass at)

- **Before the game's upscaling:** the model sees the smaller render picture. Cheaper.
- **After the game's upscaling:** the model sees the full picture.
- **Finished Picture:** the model runs on the final picture, after the game's own post-processing. Helps with green
  noise, and is how it runs in games without an upscaler. Works in DirectX 12 games (including HDR, with frame generation
  on or off), in DirectX 11 games with their own DLSS, and in Vulkan games with their own DLSS. Not through dxvk.

## The main controls

- **Strength, lighting, detail and colour** of the effect.
- **Separate skin and scenery** controls. By default skin is picked by colour, so warm materials such as wood or sand can
  match: check **Preview mask**. In DirectX 12 games, tick **Read skin from the model** in the **Skin mask** card (**Passes &
  Colour** page), save and restart: the model then says where skin is, and **Skin softening** and **Tone and structure per
  region** work too.
- **Several passes**, with different settings each.
- **Upscale Mode: Superior Scaling:** runs the model at a reduced resolution and enlarges it with a private DLSS that
  steadies it over time (DirectX 12, NVIDIA DLSS). Where that DLSS cannot run, the log says "Superior Scaling without DLSS"
  and the steadying over time is off. Its **Direct DLSS SR** mode (off by default, DirectX 12) lets DLSS itself enlarge the
  result, for more detail at about 50-67% model resolution. Not game-tested yet.
- **Reuse detail between frames:** runs the model every other frame to save cost. If it flickers or ghosts, follow the
  [steps in the setup guide](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/INSTALL-DLSSNR.md#troubleshoot-flickering-or-ghosting-with-reuse-detail-between-frames).
- **LUT:** a colour grade (`.cube` file) applied to the picture the model works from. Files go in `OptiScaler\LUTs`.
- **Weights sets:** alternative model weights, one folder per set in `OptiScaler\nr_weights`. Two sets are in
  `Optional-Model-Weights.zip` on the release page.
- **Kernels page** (optional): other ways to run the model. The NVFP4 and FP8 sets need a folder from another
  project's release; INT8 stays grey with its current version. Which one, and the steps: [setup guide](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/INSTALL-DLSSNR.md#nvfp4-int8-and-fp8-kernel-sets-optional).
- **NR Profiles:** save and load a whole set of Neural Rendering settings.

To keep one copy of your LUTs and weights for all games, see [Shared LUTs and weights](Shared-LUTs-and-Weights).

## Costs and limits

- It costs GPU time on every frame it runs; the menu and the log show how much.
- It can change the look on fades and scene cuts; see [Troubleshooting](Troubleshooting).
- Using it before Ray Reconstruction is still experimental.
