---
title: "Digimon Tamagotchi — a Digimon-raising web app"
summary: "Raise the Digimon from the classic handheld virtual pet in your browser. Running and updated through v0.6.0."
stack: ["React 18", "Tailwind CSS", "Firebase (Auth·Firestore)", "Supabase", "Vercel", "IndexedDB"]
order: 6
github: "https://github.com/taehee33/d2_tama_refact"
status: "v0.6.0 live"
thirdPartyIP: true
blog: "https://blog.naver.com/test_todo_1/224253775702"
---

## Problem

The first version saved only to the browser's localStorage, so switching devices lost your data, and evolution and rebirth records got mixed together.

## Solution

- Moved storage to Firebase Auth (Google and guest sign-in) with a slot-based Firestore layout
- Separate IDs for each slot and each Digimon's lifetime, so records never mix after a rebirth
- Evolution and Jogress commit state and logs together through Firestore transactions and a server API
- Batched duplicate requests in the notification center and limited reads to the latest 10 to cut Firestore read costs
- Mobile UI down to 320px wide

## What I learned

Even on a solo project, writing the “storage contract” down first keeps refactors from wobbling. I worked with AI coding tools (Claude, Codex) and kept versioned architecture notes along the way.

> Digimon is the intellectual property of Bandai. This is a non-commercial fan project.
