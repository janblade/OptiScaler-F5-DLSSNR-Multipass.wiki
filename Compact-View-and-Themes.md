# Compact view, themes and language

New in v0.1.43. Tested in one DirectX 12 game without HDR; not game-tested yet in DirectX 11, Vulkan or HDR games, or with
a gamepad.

## Compact view

A small menu with the settings used most. Press **Compact** in the menu to switch to it. **More** opens the full page of
a section. To open it this way from the start, set `[Menu] CompactMenu=true`.

## Themes

Pick one on the **Overlay & Look** page: Tech (the default), Deep Space, Grimoire, Street or White Armour. The full menu
can use the theme too; while it does, the accent and background colour settings are not used.

You can make your own: a folder in `OptiScaler\themes` with a `theme.ini` and a `theme.rcss`. How to:
[THEMES.md](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/v0.1.43/docs/THEMES.md).

## Chinese menu

Choose **Chinese (Simplified)** under **Language** in the theme settings, then restart the game. English stays the
default. In the ini it is `[Menu] Language=zh`.

Found a line that is still English? Set `[Menu] LogMissingText=true`: those lines are written to
`OptiScaler.missing.txt` next to `OptiScaler.ini`. Send us that file.
