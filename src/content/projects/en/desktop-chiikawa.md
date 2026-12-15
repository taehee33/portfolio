---
title: "Desktop Chiikawa — a desktop pet that weeds along with your workday"
summary: "A macOS and Windows desktop pet whose characters pull weeds in step with your work hours. The field empties as you work, and the last weed comes out at clock-out."
stack: ["Godot 4", "GDScript", "Python (asset pipeline)", "Real-ESRGAN", "KMA & Open-Meteo APIs"]
order: 10
status: "v0.6.7, shared with friends"
thirdPartyIP: true
---

## Problem

I wanted a small, cute companion on my always-on desktop that shows how much of the workday is left — without staring at a number.

## Solution

- Daily progress is computed only from the OS clock, so after a restart or sleep the field instantly matches the current time
- Behavior follows your schedule: weeding, lunch, a guitar break, naps and bedtime, and a wave goodbye at clock-out
- Transparent click-through window, multi-monitor support, real weather backgrounds (Korea Meteorological Administration at home, Open-Meteo abroad), plus a local-music and YouTube player
- A Python asset pipeline that removes backgrounds and aligns size and foot position of character sheets; 1,300+ automated tests
- One Godot codebase for macOS and Windows, with in-app update notices

## What I learned

Time-driven programs stay consistent when they recompute from “now” instead of persisting state. I worked with AI tools (Codex, then Claude) in milestones, splitting requirements and review.

> Chiikawa (ちいかわ) characters belong to Nagano and the rights holders. This is an unofficial, non-commercial fan project shared only with friends, so there is no public download link.
