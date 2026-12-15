---
title: "MissionGroup — 앱별로 묶어 보는 미션 컨트롤 macOS 앱"
summary: "창이 많을 때 미션 컨트롤 대신 열린 창을 앱별로 묶어 보여 주고, 묶음에 마우스를 올리면 그 앱의 창들이 펼쳐지는 macOS 앱."
stack: ["Swift", "SwiftUI", "ScreenCaptureKit", "Accessibility API", "Carbon Hotkey", "SMAppService"]
order: 9
github: "https://github.com/taehee33/MissionGroup"
download: "https://github.com/taehee33/MissionGroup/releases/latest"
status: "v0.3.0 GitHub Releases"
---

## 문제

창이 20~30개쯤 열리면 macOS 미션 컨트롤이 작은 썸네일로 꽉 차서, 원하는 앱의 창을 찾기가 오히려 더 오래 걸렸어요.

## 해결

- 단축키·핫코너·트랙패드 3·4손가락 쓸기로 열면, 열린 창을 앱별 묶음으로 보여 주고 마우스를 올리면 펼치기
- 창 목록(수 ms)으로 타일부터 깔고 썸네일은 ScreenCaptureKit으로 도착하는 대로 채워, 누르자마자 뜨게
- 반투명 창을 캡처하면 투명하게 찍혀 깜빡이던 문제를 화면 녹화로 찾아, 평균색 위에 합성해 해결
- 같은 앱의 여러 창을 창 번호로 정확히 짝지어 손쉬운 사용 API로 그 창만 앞으로 가져오기 (최소화된 창도 복원)
- 앱스토어 샌드박스로는 다른 앱 창을 다룰 수 없어, Developer ID 서명 + Apple 공증 DMG를 스크립트 하나로 배포

## 배운 점

‘빠르게 느껴지는 것’은 전체 속도보다 무엇을 먼저 보여 주느냐에 달려 있다는 것. 시스템 기능을 대신하는 앱은 macOS 권한과 샌드박스 제약을 먼저 확인하고 배포 방식을 정해야 한다는 것도 배웠어요.
