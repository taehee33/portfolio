---
title: "usage-bar — 입력창 위 사용량 한 줄 Claude Code mod"
summary: "배경은 그대로 두고, Claude Code 입력창 위에 5시간·주간 사용량과 초기화 시각을 막대와 함께 한 줄로 보여 주는 mod."
stack: ["TypeScript", "TSX", "Claude Code mod API"]
order: 7
github: "https://github.com/taehee33/claude-usage-bar"
status: "GitHub 공개"
cover: "/projects/claude-usage-bar-colors.jpg"
---

## 문제

크리스마스 배경 mod에서 가장 자주 본 건 결국 입력창 위 사용량 한 줄이었어요. 배경 없이 그 줄만 쓰고 싶었어요.

## 해결

- 입력창 위 가운데에 `5시간 42% ■■■■■■■■■■  (수) 오전 3:20에 초기화 / 주간 6% …` 형태로 한 줄 표시
- 10칸 막대는 같은 ■ 글자를 색으로만 구분해 채운 칸과 빈 칸이 어울리게 함
- 50% 미만 초록, 50% 이상 노랑, 80% 이상 빨강
- Claude Code 공식 사용량 값만 사용하고, 1분마다 다시 그려 초기화 시각을 최신으로 유지
- `/plugin install usage-bar --marketplace taehee33/claude-usage-bar` 한 줄로 설치

## 배운 점

배경 mod에서 표시줄만 떼어 내 따로 배포하면서, 기능을 작게 나눌수록 설치하는 사람이 고르기 쉬워진다는 점을 느꼈어요.
