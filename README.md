# STR Layerhouse

A desktop app for people who 3D print a lot and have lost track of it. It keeps every part you make
in one place, knows your printers and the spools on your shelf, and tells you how to print each part
before handing it to your slicer.

**This is a closed beta.** The download needs a tester code. Sign up with the form linked in the Reddit
post and you'll get a personal code by DM.

## What it does

- **Catalog.** Every part gets an ID and a folder with its model files, photos and notes, filed in
  groups you name (Automotive, Printer upgrades, whatever fits).
- **Printers.** Type your printer's model and press Add. Size, build plate and slicing settings come
  from OrcaSlicer's own printer list (536 models).
- **Spools.** What you have, what's left, and a reorder link for each.
- **Print advice.** For each model: which printer, which of your spools, orientation, supports,
  ironing, brim. You can change any of it.
- **Slicing.** Slices in OrcaSlicer in the background with those settings, then opens the result in the
  slicer you use (OrcaSlicer, Flash Studio, Bambu Studio, Anycubic Slicer Next, PrusaSlicer).
- **History.** What you printed and how it came out, so the advice gets better.
- **Phone app** (Android). Check on prints and add spools from the shop.

## Requirements

- Windows 10 or 11 (64-bit), or Linux with Python 3.10 or newer.
- OrcaSlicer installed (free). The app slices with it even if you print from another slicer.
- Android 10 or newer for the phone app (optional).

## Install

**Windows**

1. Download `STR-Layerhouse-Beta-Setup-<version>.exe` from the newest release under **Releases**.
2. Run it. Windows may show "Windows protected your PC" because the installer isn't signed yet:
   choose **More info**, then **Run anyway**.
3. Enter your tester code when the app asks.

**Linux**

1. Download `STR-Layerhouse-Linux-Beta-<date>.zip` from the newest release under **Releases**.
2. Unzip it somewhere it can stay (for example `~/Apps/STR-Layerhouse`).
3. In a terminal in that folder run `./install.sh`. On Debian, Ubuntu or Mint, if it asks for it,
   run `sudo apt install python3-venv` and then `./install.sh` again.
4. Start **STR Layerhouse** from your app menu, or run `./run.sh`. It opens in your browser.
   `./run.sh stop` stops it.
5. Enter your tester code when the app asks.

OrcaSlicer is found as a Flatpak, an AppImage in `~/Applications`, or a regular install.

The app tells you when a new version is out.

## Reporting a problem

Use **Send feedback** at the bottom of any page in the app. It packs the app's log and a summary of
your setup (file and folder names removed, no models, no keys) and opens the bug form here under
**Issues**. You need a free GitHub account, and reports are public so other testers can see what's
already known. Every report gets read.

Questions and feature ideas go under **Discussions**.

## Privacy

Everything stays on your computer. The app contacts the internet only to:

- check once a day whether a newer version is out (it reads one small file from this page),
- download OrcaSlicer's printer presets the first time you add a printer of a new brand,
- send a bug report, when you choose to.

No accounts, no tracking, no ads during the beta.

## Known issues

- Phone app: the bottom tab bar can cover the last button on long screens. Scroll up a little.
- Brand-specific slicer presets are used only for spools you've added. Otherwise the generic preset
  for the material is used.

## Changes

See each release for what changed.
