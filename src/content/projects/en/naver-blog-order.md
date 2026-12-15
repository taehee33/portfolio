---
title: "Naver Blog & Cafe photo order + AI rotation"
summary: "A Chrome and Whale extension that uploads multiple photos to Naver Blog and Naver Cafe in the order you choose, and finds sideways photos with on-device AI so you can rotate them."
stack: ["Chrome Extension MV3", "onnxruntime-web (WASM)", "Offscreen Document", "Cache Storage", "Playwright", "GitHub Pages"]
order: 7
github: "https://github.com/taehee33/naver-blog-order"
store: "https://chromewebstore.google.com/detail/plppacomhopmompmahdianidmdocbcfl"
whale: "https://store.whale.naver.com/detail/nkohmknkioggffnigejdmlgjefhfndae"
blog: "https://blog.naver.com/test_todo_1/224476897567"
status: "v1.4.0 on Chrome & Whale stores"
---

## Problem

Uploading a batch of photos to the Naver editor shuffles their order, so posts where order matters — like travel logs — meant fixing it by hand every time.

## Solution

- Sort by file name, modified date, capture date (EXIF), size or type; dropping a whole folder works too
- Parses EXIF from JPEG, HEIC and PNG directly to sort by capture date
- Runs an orientation-detection ONNX model inside the browser (nothing is uploaded) and rotates through the Naver editor's own tool, never touching the original files
- The model is downloaded only when needed and verified with SHA-256
- Automated Playwright tests plus a real 39-photo upload check

## What I learned

Taking a tool I built for my own annoyance all the way through store listings, a privacy policy and promotion — a full product cycle — and designing on-device AI so personal photos never leave the computer.
