# Headroom Recorder

Multitrack recorder for television, reality and live production, for macOS.

**[Download the latest version](https://github.com/Productions-Headroom-inc/headroom-recorder-releases/releases/latest)**

## Requirements

- A Mac with Apple silicon (M1 or later)
- macOS 14 Sonoma or later

## Install

1. Open the [latest release](https://github.com/Productions-Headroom-inc/headroom-recorder-releases/releases/latest)
   and download the file named `Headroom-Recorder-<version>-arm64.dmg`.
2. Open the downloaded file. Drag **Headroom Recorder** into **Applications**, then eject
   the disk image.
3. Open **Headroom Recorder** from **Applications**. Do not run it from the disk image: it
   cannot update itself from there. The first time, macOS asks whether to open an app
   downloaded from the internet. Choose **Open**.
4. When macOS asks for microphone access, choose **Allow**. Headroom cannot record without
   it. If you chose Don't Allow, turn it on in
   **System Settings ▸ Privacy & Security ▸ Microphone**.
5. On the activation screen, enter your licence key, or choose **Start Trial**. A trial
   recording stops after 15 minutes.
6. For first-time setup, follow **Help ▸ Quick Start**.

## Update

Choose **File ▸ Check for Updates…** while nothing is recording. When a new version is
offered, choose **Install and Relaunch**.

Headroom never checks for or installs updates on its own, so an update cannot interrupt a
recording.

## About this repository

This repository holds no source code. It contains only:

- **Releases**: the signed and notarized disk image for each version.
- **`gh-pages` branch**: the update feed (`appcast.xml`) that **Check for Updates** reads.

Both are written by the release workflow of the private source repository. Do not edit them
by hand.
