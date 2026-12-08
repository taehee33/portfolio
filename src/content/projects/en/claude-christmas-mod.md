---
title: "christmas-night — a snowy Christmas night mod for Claude Code"
summary: "Turns the Claude Code desktop app into a snowy Christmas night: the tree lights go out and snow piles up as your 5-hour usage grows."
stack: ["TypeScript", "TSX", "SVG", "Claude Code mod API"]
order: 3
github: "https://github.com/taehee33/claude-christmas-mod"
status: "Open source on GitHub"
cover: "/projects/claude-christmas-mod.jpg"
---

## Problem

When I use Claude Code for long stretches, checking how much of my 5-hour and weekly limits is left meant digging into settings. I wanted the workspace itself to show my usage, without reading numbers.

## Solution

- Drew the backdrop myself in SVG: a dark, snowy night with a glowing Christmas tree
- 79 tree lights go out one by one with 5-hour usage; at 100% the star on top goes dark too
- The higher the 5-hour usage, the harder it snows; snow settles in patches on message cards, the ground, the tree and the gift box, and melts when the window resets
- One centered line above the prompt shows 5-hour and weekly usage with a 10-cell bar and the reset day and time (yellow from 50%, red from 80%)
- Uses only Claude Code's official usage values (rate limits) and never calls a model, so it costs no usage
- Unit tests check the line's text and color rules

## What I learned

Snow drawn as one continuous line along a card looked fake, so I redrew it several times as scattered low, wide drifts of different heights. I also learned that colored text runs must sit inside a single text element to keep the line from wrapping.
