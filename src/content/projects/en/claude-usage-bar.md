---
title: "usage-bar — your Claude Code usage in one line"
summary: "Leaves the backdrop alone and shows your 5-hour and weekly Claude Code usage, with a bar and the reset time, in one line above the prompt."
stack: ["TypeScript", "TSX", "Claude Code mod API"]
order: 4
github: "https://github.com/taehee33/claude-usage-bar"
status: "Open source on GitHub"
cover: "/projects/claude-usage-bar-colors.jpg"
---

## Problem

What I looked at most in the Christmas mod was the usage line above the prompt. I wanted just that line, without the backdrop.

## Solution

- One centered line above the prompt: `5시간 42% ■■■■■■■■■■ (수) 오전 3:20에 초기화 / 주간 6% …` (5-hour and weekly usage with the reset day and time)
- A 10-cell bar where filled and empty cells are the same ■ told apart only by color, so they match
- Green under 50%, yellow from 50%, red from 80%, for each limit separately
- Uses only Claude Code's official usage values and redraws every minute to keep the reset time current
- Installs with one line: `/plugin install usage-bar --marketplace taehee33/claude-usage-bar`

## What I learned

Splitting the line out of the backdrop mod and shipping it on its own showed me that smaller, separate pieces are easier for people to pick from.
