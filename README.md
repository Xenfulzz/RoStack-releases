# RoStack — Roblox Multi-Instance Manager

Download page and update feed for RoStack, a Windows 10/11 desktop app for organising Roblox accounts, launching and tracking Roblox instances, tiling their windows across monitors, and watching system resources.

## Download

1. Open the **[latest release](https://github.com/Xenfulzz/RoStack-releases/releases/latest)**.
2. Download **`RoStack-Setup-<version>.exe`** and run it.
3. Windows SmartScreen may say "Windows protected your PC" because the installer is not code-signed. Choose **More info → Run anyway**.

## Updates

RoStack updates itself. It checks this page on startup and every 6 hours, downloads new versions in the background (verified with a SHA-512 checksum), and installs them the next time you restart it. You can also check manually, or turn automatic updates off, in **Settings → About and updates**.

## What RoStack does and does not do

RoStack launches Roblox only through Roblox's official `roblox://` link and uses Roblox's public profile API for avatars. It never signs in for you, never reads cookies or Roblox memory, and does not modify the Roblox client or bypass its single-instance behaviour or anti-cheat. Roblox decides which account is signed in; RoStack only records the account you assigned to each instance.

This repository contains release files only.
