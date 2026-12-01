# Sending logs

A log shows what OptiScaler and frame generation were doing when something went wrong. With one, a problem can usually
be found in one go. It takes about two minutes.

**Close the game before you edit any ini file.** OptiScaler saves its menu settings over `OptiScaler.ini` while the game
runs. Use Notepad; each setting is one line: a name, `=`, and a value. Change the existing line, don't add a second one.

## 1. OptiScaler log (always)

In `OptiScaler.ini` (next to the OptiScaler DLL, for example `dxgi.dll` or `winmm.dll`), section `[Log]`:

```ini
[Log]
LogToFile=true
LogLevel=2
```

`OptiScaler.log` is written next to the DLL. Use `LogLevel=0` (the most detailed) only when asked: it makes very large
logs and adds latency of its own.

Only if you are asked for it, also set in `[Log]`:

- The game **crashes**: `CrashDump=true` (writes `OptiScaler_crash.dmp` next to the log).
- The screen **freezes**, goes black, or shows "device removed" / a GPU hang: `D3D12Dred=true`.
- **Video memory** problems or stutter after a while: `LogGpuMemory=true`.

## 2. F5Low log (only when FG Output is F5Low)

Open `OptiScaler\plugins\f5low.ini` (create it with Notepad if it is not there) and set:

```ini
[f5low]
Log=1
```

`f5low.log` is written next to `f5low.dll`. Only if asked: `Prof=1` (frame generation is slow) or `Dred=1` (a GPU hang
with F5Low).

## 3. Make the problem happen

Start the game and do what causes the problem. If it crashes, let it. Otherwise let it run about 30 seconds while the
problem is visible, then close the game normally. Each start overwrites the logs, so copy them **before** starting again.

## 4. What to send

Zip together `OptiScaler.log`, `OptiScaler.ini`, `OptiScaler_crash.dmp` (if it exists), and with F5Low also `f5low.log`
and `f5low.ini`. In the report, write the game and how you start it (Steam, Game Pass, ...), your graphics card and
driver, the OptiScaler-F5 version, what you did and what happened, and the last version that worked if there was one.
[Open an issue](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/issues) or post in the Discord.

## 5. Turn logging off again

Set `LogToFile=false` in `OptiScaler.ini` and `Log=0` in `f5low.ini`, and put `CrashDump` and `D3D12Dred` back to `false`.
