---
title: "NUXBT fork — a Nintendo Switch web controller, made easier on macOS"
summary: "A fork of NUXBT, the open-source tool that controls a Nintendo Switch from your browser, reworked so macOS users can run it and troubleshoot it easily."
stack: ["Python", "Bluetooth (BlueZ)", "VirtualBox", "Vagrant", "GitHub Actions"]
order: 5
github: "https://github.com/taehee33/nuxbt_plus_hhh"
status: "Open-source fork"
blog: "https://blog.naver.com/test_todo_1/224225900154"
---

Original: [hannahbee91/nuxbt](https://github.com/hannahbee91/nuxbt). Below is what I added.

## Problem

NUXBT needs the Linux Bluetooth stack, so it can't run directly on macOS. Getting a VM to see a USB Bluetooth dongle is where most people got stuck.

## Solution

- A one-step macOS script that starts a VirtualBox + Vagrant Ubuntu VM and opens the web UI
- A "Detected Adapters" panel in the web UI, plus a flow for checking the host's USB devices
- A beginner-friendly Korean quickstart, usage guide and troubleshooting docs
- A release workflow reorganized around manual runs

## What I learned

I learned to read someone else's open-source code, adapt it to my own setup, and leave docs for whoever comes next.
