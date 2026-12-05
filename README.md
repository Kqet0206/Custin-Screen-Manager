# Custin Screen Manager

A lightweight Windows batch utility designed to optimize system performance and switch screen resolutions for competitive gaming (such as CS2, Valorant, Fortnite, etc.).

## Features

* **FPS Boost (`[ON/OFF]`):**
  * Switches Windows power plan to **High Performance**.
  * Temporarily stops non-essential background services (`Windows Update`, `SysMain`).
  * Flushes DNS cache and cleans temporary system files (`%temp%`).
* **Screen Resolution Booster (`[ON/OFF]`):**
  * Instantly switches display resolution to **1280x960** (4:3 stretched/gaming preset) using built-in Windows PowerShell API without third-party tools.
  * Automatically restores default **1920x1080** resolution when turned off or stopped.
* **One-Click Restore (`Start / Stop`):**
  * Press **Start** to apply your selected settings before launching a game.
  * Press **Stop** after your gaming session to revert power plans, restart services, and restore your native resolution.
* **Bugs Diagnostics:**
  * Built-in Windows system file integrity check and repair (`sfc /scannow`).
* **Auto-Elevation:**
  * Automatically requests Administrator privileges on launch.

## How to Use

1. Download `CustinScreenManager.bat` directly from the repository files.
2. Double-click the file to run it (accept the Administrator UAC prompt).
3. Go to **2. Settings** and toggle **Boost FPS** or **Boost Screen Resolution** to `[ON]`.
4. Return to the main menu (`0`) and select **1. Start**.
5. Launch your game!
6. Once finished playing, return to the window and select **1. Stop** to restore your system defaults.

## Requirements & Notes

* **OS:** Windows 10 / Windows 11.
* **Default Resolution:** The script restores resolution to **1920x1080** by default. If you use a monitor with a different native resolution (e.g., 2560x1440), edit the `$dm.dmPelsWidth` and `$dm.dmPelsHeight` values inside the `.bat` file before running.
* **Antivirus Note:** Because `.bat` scripts modify system services and power settings, Windows Defender or third-party antivirus software may occasionally show a warning. You can inspect the entire source code directly in the file to verify it is 100% safe.
