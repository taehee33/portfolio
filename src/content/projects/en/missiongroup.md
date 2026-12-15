---
title: "MissionGroup — Mission Control, grouped by app (macOS)"
summary: "A Mission Control replacement for macOS that groups your open windows by app; hover a group to fan out that app's windows."
stack: ["Swift", "SwiftUI", "ScreenCaptureKit", "Accessibility API", "Carbon Hotkey", "SMAppService"]
order: 9
github: "https://github.com/taehee33/MissionGroup"
download: "https://github.com/taehee33/MissionGroup/releases/latest"
status: "v0.3.0 on GitHub Releases"
---

## Problem

With 20–30 windows open, macOS Mission Control turns into a wall of tiny thumbnails, and finding the window you want takes longer than it should.

## Solution

- Open it with a hotkey, a hot corner or a 3/4-finger trackpad swipe; windows are grouped by app and fan out on hover
- Lay out tiles from the window list first (a few ms) and stream thumbnails in via ScreenCaptureKit, so it appears instantly
- Tracked down a flicker with screen recordings — translucent windows captured as transparent — and fixed it by compositing over the window's average color
- Match windows of the same app by window number and raise exactly that one through the Accessibility API, restoring minimized windows too
- The App Store sandbox can't control other apps' windows, so it ships as a Developer ID–signed, Apple-notarized DMG built by a single script

## What I learned

Feeling fast depends less on total speed than on what you show first. And for an app that replaces a system feature, check macOS permissions and sandbox limits before choosing how to ship it.
