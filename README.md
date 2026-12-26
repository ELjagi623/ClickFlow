<div align="center">

<img src="assets/icon.png" width="96" alt="ClickFlow icon">

# ClickFlow

**Find icons on your screen and click them in the order you choose, with the waits you choose.**

[![Latest release](https://img.shields.io/github/v/release/ELjagi623/ClickFlow?style=flat-square)](https://github.com/ELjagi623/ClickFlow/releases/latest)
[![MIT license](https://img.shields.io/badge/license-MIT-f4c430?style=flat-square)](LICENSE)
![Platform](https://img.shields.io/badge/Windows_10%2F11-tested-0078d4?style=flat-square)

[Website](https://clickflow.eljagi.com/en) · [Download](#download) · [Quick start](#quick-start) · [Features](#features) · [Reference](docs/reference.md) · [中文](README.zh-CN.md)

<img src="docs/images/screenshot-simple.png" width="760" alt="ClickFlow main window in Simple mode: the step list, the target image and the speed controls">

</div>

ClickFlow watches the screen, finds an icon by **image matching**, and clicks it. You build a list of steps (find this, click, wait, find that, click, wait) and ClickFlow repeats them until you stop it.

It is a generic tool with no site-specific logic. The bundled `instagram_story_like` profile, which likes a story and moves to the next one, is just data: two steps, a heart and a next-arrow.

> [!WARNING]
> Automating likes or any other interaction may violate Instagram's, or any other service's, terms of use and can get an account limited or banned. Keep the volume low, use long randomised delays (the jitter setting), and set a small max-click limit. You are responsible for how you use it. ClickFlow is an independent project and is not affiliated with or endorsed by Instagram, Meta or any other service.

## Download

Two downloads on the [latest release](https://github.com/ELjagi623/ClickFlow/releases/latest), both for Windows 10 / 11 (64-bit), with no installer and no Python:

| File | Use it when |
| --- | --- |
| `ClickFlow-<version>-windows-folder.zip` | **Recommended.** Unzip anywhere and double-click `ClickFlow.exe` inside (keep the files next to it). Starts in about a second or two. |
| `ClickFlow.exe` | You want one single file. It unpacks itself on every start, so it opens a few seconds slower. |

- The first start creates `C:\Users\<you>\ClickFlow\` for profiles and logs. To uninstall, delete the program folder (or the exe) and that one.
- Windows SmartScreen may say "unknown publisher" because the exe is not code-signed. Choose **More info > Run anyway**.
- Some antivirus tools flag PyInstaller programs. Compare the file's SHA-256 with the `.sha256` files published next to the downloads, or [build it yourself](docs/reference.md#build-the-exe-yourself).

Prefer source? You need Python 3.11+. Run `run.bat` on Windows or `./run.sh` on macOS / Linux (X11); the script creates a virtual environment and starts the app.

## Quick start

The example below uses the Instagram story profile. The icons look different on every screen, so you capture them once on yours.

1. Start ClickFlow. The `instagram_story_like` profile opens.
2. Open the story viewer so the heart and the "next story" arrow are visible.
3. Select a step and press **Re-select**. Drag a tight rectangle around the icon, then drag a **search box** around the area where it appears. Use the unliked (outline) heart for step 1 and the next-story arrow for step 2. The heart step already has *Outline / transparent icon* switched on, so busy story backgrounds do not hide it.
4. Press **Test this step**. It looks once and tells you plainly whether a run would click, and with what confidence. If not, it explains why and offers a one-click fix.
5. Press **Dry run** to watch the whole flow with boxes and no clicks.
6. Press **Start**. You get a 2-second delay to switch to the story window.

> [!IMPORTANT]
> The default profile runs at top speed with a 500-click limit and infinite loops. Lower the **Speed** slider and the click limit before real use.

To practise safely, run `python -m clickflow.mock_window`. It shows a fake story viewer that counts clicks.

## Features

- **Flexible steps.** Each step has its own template image, match threshold, search box, click offset, click type (left, right, double), waits, timeout, and what to do when nothing is found (skip, retry, stop, or press a fallback key).
- **Speed slider.** One control sets the time between clicks, from no added delay to 1.5 s. Tick *Advanced* to edit each step's waits by hand.
- **Search boxes and display presets.** A search box limits a step to where its icon appears, which is about 55 ms per scan on any screen size. Presets store boxes per display resolution and switch automatically for each monitor.
- **Test this step.** A single look that says whether a run would click. On failure it diagnoses the cause (icon size changed, outside the search box, a see-through icon, threshold too strict, or absent) and can apply the fix.
- **Transparent icons.** *Outline / transparent icon* mode compares only an icon's own lines, so see-through icons such as an outline heart are found on busy or colourful backgrounds.
- **Not-found fallbacks.** Optionally look again around the last match, or click where the icon was last found. A *Skip if this image is there* check (for example the red, already-liked heart) stops a fallback click from undoing a like. See the [reference](docs/reference.md#transparent-icons-and-not-found-fallbacks).
- **Safe by design.** Dry run, a total click limit, random delay jitter, and an optional end-condition image.
- **Live log and run dashboard.** While a run is going you see the status, clicks, loops, elapsed time and the latest match. Open the *Log* panel for every step's confidence, position and click coordinates.
- **Simple and Advanced modes**, a calm light theme, and an English (default) or Chinese interface you can switch in the top bar.

<p align="center">
  <img src="docs/images/screenshot-running.png" width="380" alt="The run dashboard while a run is active">
  <img src="docs/images/screenshot-advanced.png" width="380" alt="Advanced mode, Match &amp; area tab">
</p>

## Stopping a run

Any of these works at any time:

| Method | How |
| --- | --- |
| Hotkey | Press **F8** (configurable in *Global settings*) |
| STOP button | Click the red button floating at the top-centre of the screen |
| Screen corner | Move the mouse into any corner of the screen |
| Stop in the app | Click *Stop* in the ClickFlow window |

## Platform notes

- **Windows** works out of the box, including 125% / 150% display scaling. Windows cannot send input to windows running as Administrator unless ClickFlow is elevated too, and a locked workstation cannot be captured.
- **macOS** needs *Screen Recording* and *Accessibility* permissions (the stop hotkey may also need *Input Monitoring*). ClickFlow checks on start and tells you what is missing.
- **Linux** needs an X11 session. Wayland blocks screen capture and synthetic input.

> [!NOTE]
> ClickFlow has been tested on Windows 11 only. macOS and Linux support is best effort.

## Documentation

- [Reference](docs/reference.md): how matching works, display presets, design decisions, architecture, tests, known limits and troubleshooting
- [Contributing](CONTRIBUTING.md): set up, run the tests, design rules
