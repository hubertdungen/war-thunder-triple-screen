# Changelog

## 0.1.1-beta — 2026-12-07

- Fix: the automatic display restore always failed on Windows PowerShell 5.1
  (`Cannot convert "System.Object[]" ... to type "System.Int32"`), leaving the
  side monitors in their temporary 2560×1440 mode. The saved layout is now read
  back entry by entry; a monitor that was unplugged meanwhile is skipped.
- Fix: no more 240-second timeout while the official launcher is still open
  (patching, downloading, or waiting for Play). The wait only counts once neither
  the launcher nor the game is running. Closing the launcher without starting the
  game cancels the session cleanly (exit code 2) and restores the displays.
- A layout saved by an interrupted session is now adopted and restored when the
  next session ends, instead of blocking the next start.
- Errors end with a one-line message and exit code 1 instead of a PowerShell
  stack trace; warnings and errors are coloured in the console.

## 0.1.0-beta — 2026-08-06

- Detect the complete three-monitor primary row and its effective resolutions.
- Validate 100% Windows display scale before touching the game window.
- Promote side displays to a matching driver-exposed mode when requested.
- Back up and atomically update War Thunder's normal `config.blk`.
- Start through the official War Thunder launcher and BattlEye flow.
- Attach safely to an already-running `aces.exe` window.
- Remove the standard title bar and place a real 7680×1440 client area at the
  exact virtual-desktop coordinates.
- Use bounded stabilization instead of an endless resize loop.
- Save and restore temporary Windows display-mode changes.

