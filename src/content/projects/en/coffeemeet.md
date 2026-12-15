---
title: "Coffee Meet — a home-brewing log"
summary: "Log your beans, recipes and every cup you brew, rate it afterwards, and get a suggestion for the next brew. Brew together with friends via QR. One codebase for iPhone, Android and the web."
stack: ["Expo", "React Native", "Expo Router", "zustand", "expo-sqlite", "Supabase", "Cloudflare Pages"]
order: 8
demo: "https://coffeemeet.pages.dev/"
status: "v0.3 beta"
---

## Problem

Brewing at home means tweaking beans, grind size and water temperature — but my notes were scattered, so I could never find the combination that tasted good last time.

## Solution

- Enter beans (with freshness and degassing from the roast date) and recipes once, then just pick them for each brew
- A brew timer, a reminder to rate the cup, and suggestions for grind size and temperature based on the rating
- Brews are saved on the device first (SQLite in the app, localStorage on the web) and synced to Supabase when signed in; guest mode works without an account
- “Brew together”: a friend scans a QR code and adds their notes to the same coffee from the web
- Dropped unneeded permissions (microphone, external storage) and kept reading data and links from the old name, coffeenote

## What I learned

With Expo, splitting only the platform-specific parts — storage, notifications, sharing — into separate files lets every other screen be shared across iPhone, Android and the web.
