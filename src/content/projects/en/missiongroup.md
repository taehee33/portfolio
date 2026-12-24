---
title: "MissionGroup — Mission Control, grouped by app (macOS)"
summary: "A Mission Control replacement for macOS that groups your open windows by app; hover a group to fan out that app's windows. Includes keyboard navigation, window search and Dock previews."
stack: ["Swift", "SwiftUI", "ScreenCaptureKit", "Accessibility API", "Carbon Hotkey", "SMAppService"]
order: 9
github: "https://github.com/taehee33/MissionGroup"
download: "https://github.com/taehee33/MissionGroup/releases/latest"
status: "v0.7.1 on GitHub Releases"
cover: "/projects/missiongroup-overview.jpg"
---

## Problem

With 20–30 windows open, macOS Mission Control turns into a wall of tiny thumbnails, and finding the window you want takes longer than it should.

## Solution

- Open it with a hotkey, a hot corner or a 3/4-finger trackpad swipe; windows are grouped by app and fan out on hover
- Pick a window with the arrow keys, Tab and Return, or just start typing to search app names and window titles; Korean is compared letter by letter, so results show up before a syllable is finished
- See, switch, add and remove desktops (Spaces) from a strip along the top. macOS has no public API for this, so the list comes from private functions, and adding or removing presses Mission Control's own buttons through the Accessibility API (off by default)
- Hover a Dock icon to preview that app's windows, minimized ones included (off by default)
- Lay out tiles from the window list first (a few ms) and stream thumbnails in via ScreenCaptureKit, so it appears instantly
- Tracked down a flicker with screen recordings — translucent windows captured as transparent — and fixed it by compositing over the window's average color
- Match windows of the same app by window number and raise exactly that one through the Accessibility API, restoring minimized windows too
- The App Store sandbox can't control other apps' windows, so it ships as a Developer ID–signed, Apple-notarized DMG built by a single script

## Screens

![Hovering the Notes group fans out its three windows](/projects/missiongroup-expanded.jpg)

![Typing the Korean word for "travel" leaves only the windows with matching titles](/projects/missiongroup-search.jpg)

![A strip along the top shows three desktops and an add button](/projects/missiongroup-desktops.jpg)

![Dock preview with three Notes windows; the yellow badge marks a minimized one](/projects/missiongroup-dock-preview.jpg)

Shown with sample windows. The app's interface is in Korean.

## What I learned

Feeling fast depends less on total speed than on what you show first. And for an app that replaces a system feature, check macOS permissions and sandbox limits before choosing how to ship it.
