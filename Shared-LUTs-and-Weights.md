# Shared LUTs and weights

OptiScaler reads LUTs from `OptiScaler\LUTs` and Neural Rendering weight sets from `OptiScaler\nr_weights`, both inside each
game's folder; no setting points them elsewhere. To keep **one** copy for all your games, make those two folders
**junctions** to a shared folder. Windows then treats the shared folder as if it were inside each game.

## Set it up

1. Make a shared folder, for example `D:\OptiScaler-Shared\LUTs` and `D:\OptiScaler-Shared\nr_weights`.
2. Move the `.cube` files and weight-set folders from your games into it. If two games have a set with the same name but
   different files, rename one first.
3. For each game, with the game closed, in PowerShell:

```powershell
$g = "C:\Games\<your game>\OptiScaler"
Rename-Item "$g\LUTs" LUTs.old
Rename-Item "$g\nr_weights" nr_weights.old
New-Item -ItemType Junction -Path "$g\LUTs"       -Target "D:\OptiScaler-Shared\LUTs"
New-Item -ItemType Junction -Path "$g\nr_weights" -Target "D:\OptiScaler-Shared\nr_weights"
```

4. Start the game, check the LUT and weights lists in the Neural Rendering menu, then delete the `.old` folders.

Your settings keep working: weight sets are chosen by folder name and LUTs by file name.

## Be careful

- **Do not use `Remove-Item -Recurse`** on a game's OptiScaler folder in Windows PowerShell 5.1: it can follow the
  junction and empty the shared folder. Delete the junction itself with `cmd /c rmdir "<path>\LUTs"`, or in Explorer.
- Unpacking a new release over a game puts its bundled LUTs into the shared folder, which is usually what you want.
