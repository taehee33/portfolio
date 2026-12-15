---
title: "커밋 (Coffee Meet) — 홈카페 추출 기록 앱"
summary: "원두·레시피·매번 내린 커피를 기록하고, 마신 뒤 평가로 다음 추출을 추천받는 앱. 친구와 QR로 함께 마시기도 돼요. iPhone·Android·웹을 코드 하나로."
stack: ["Expo", "React Native", "Expo Router", "zustand", "expo-sqlite", "Supabase", "Cloudflare Pages"]
order: 8
demo: "https://coffeemeet.pages.dev/"
status: "v0.3 베타"
---

## 문제

홈카페에서 원두와 분쇄도, 물 온도를 바꿔 가며 내려도 기록이 메모장에 흩어져 있어서, 어떤 조합이 맛있었는지 다음에 다시 찾기 어려웠어요.

## 해결

- 원두(로스팅 날짜로 신선도·디개싱 표시)와 레시피를 한 번 넣어 두고, 매번 고르기만 해서 기록
- 추출 타이머, 마신 뒤 평가 알림, 평가에 따라 분쇄도·물 온도 등 다음 추출 추천
- 기록은 먼저 기기에 저장(앱은 SQLite, 웹은 localStorage)하고, 로그인하면 Supabase와 동기화. 로그인 없이 게스트로도 사용
- 친구가 QR을 찍으면 웹에서 같은 커피에 함께 기록하는 ‘함께 마시기’
- 마이크·외부 저장소 같은 필요 없는 권한을 빼고, 옛 이름(coffeenote)의 데이터와 링크도 계속 읽도록 이름 변경

## 배운 점

Expo 하나로 iPhone·Android·웹을 같이 만들 때, 저장소·알림·공유처럼 플랫폼마다 다른 부분만 파일을 나눠 두면 나머지 화면은 그대로 함께 쓸 수 있다는 것.
