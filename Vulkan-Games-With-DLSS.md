# Vulkan games with their own DLSS

A Vulkan game that calls DLSS itself gives OptiScaler real depth, motion and jitter, the best inputs for Neural Rendering
and frame generation. Example used here: **Hookshot** (a PC port that can be built with NVIDIA DLSS). The same steps
apply to other Vulkan games with DLSS.

## 1. Install

As in [Pick your setup](Pick-Your-Setup): OptiScaler next to the game's exe as `winmm.dll` (Vulkan games don't load
`dxgi.dll`), plus `nvngx_dlssnr.dll` and `nvngx.dll_dlssnr.dll` for Neural Rendering.

## 2. OptiScaler.ini (game closed)

| Section | Line | Why |
|---|---|---|
| `[Upscalers]` | `VulkanUpscaler=dlss` | run DLSS for the game's call |
| `[FrameGen]` | `FGInput=Upscaler` | frame generation reads the game's DLSS call |
| `[Libraries]` | `NvngxDlssPath=<full path to the game's nvngx_dlss.dll>` | only if the game keeps `nvngx_dlss.dll` in a subfolder; without it the log says `nvngx_dlss.dll not found, disabling DLSS` |

## 3. OptiScaler menu, Frame Generation page

Pick the **Vulkan route** before the game starts (leaving the bridge needs a restart):

- **Native swapchain:** the game's own swap chain. FSR FG, DLSS-G and F5Low (XeFG Tensor) run there; Neural Rendering
  runs on Vulkan.
- **Bridge, game's upscaler:** the game's picture is shown through a DirectX 12 swap chain. XeFG needs it; Neural
  Rendering then runs on DirectX 12.

Then set **FG Output** and restart the game once.

In the game's own settings: select **DLSS** (or DLAA) and turn the game's own frame generation and Reflex off, so
OptiScaler is the one owner.

**Finished Picture** works with the game's own DLSS (not with FSR or XeSS), on both routes.

## Frame cap

`FramerateLimit` (Framerate page) caps the frames you **see**. With 4x frame generation the game itself runs at a quarter
of it: `120` means 30 game frames per second.

## Is it working?

In `OptiScaler.log`: `Enabling DLSS` (OptiScaler found `nvngx_dlss.dll`) and `NVSDK_NGX_VULKAN_Init_Ext2` (the game's DLSS
start went through OptiScaler). If F5Low waits for a swap chain, check FG Input is `Upscaler` and the route matches the
output.

## Hookshot notes

- Hookshot's download has no DLSS (NVIDIA's licence keeps the SDK out); tick NVIDIA DLSS in its builder.
- In Hookshot's menu (F1): Upscaler **DLSS**, its NVIDIA Reflex **off**, its frame generation **off**.
- Long stretches at very low fps that recover by themselves are video memory running out; Hookshot's own texture cache
  can be limited (see its documentation), and [Low video memory cards](Low-Video-Memory-Cards) helps too.
- Hitches every few minutes early on are Hookshot compiling shaders; they fade as its cache fills.
