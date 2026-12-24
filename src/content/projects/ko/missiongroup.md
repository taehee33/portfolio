---
title: "MissionGroup — 앱별로 묶어 보는 미션 컨트롤 macOS 앱"
summary: "창이 많을 때 미션 컨트롤 대신 열린 창을 앱별로 묶어 보여 주고, 묶음에 마우스를 올리면 그 앱의 창들이 펼쳐지는 macOS 앱. 키보드 조작, 창 검색, Dock 미리보기도 지원해요."
stack: ["Swift", "SwiftUI", "ScreenCaptureKit", "Accessibility API", "Carbon Hotkey", "SMAppService"]
order: 9
github: "https://github.com/taehee33/MissionGroup"
download: "https://github.com/taehee33/MissionGroup/releases/latest"
status: "v0.7.1 GitHub Releases"
cover: "/projects/missiongroup-overview.jpg"
---

## 문제

창이 20~30개쯤 열리면 macOS 미션 컨트롤이 작은 썸네일로 꽉 차서, 원하는 앱의 창을 찾기가 오히려 더 오래 걸렸어요.

## 해결

- 단축키·핫코너·트랙패드 3·4손가락 쓸기로 열면, 열린 창을 앱별 묶음으로 보여 주고 마우스를 올리면 펼치기
- 화살표·tab·return으로 창을 고르고, 글자를 바로 치면 앱 이름과 창 제목으로 검색. 한글은 자모 단위로 비교해 글자를 완성하기 전에도 결과가 나오게
- 창 보기 위쪽에서 데스크탑(Space)을 보고 이동·추가·삭제. 공개 API가 없어 목록은 비공개 함수로 읽고, 추가·삭제는 미션 컨트롤 버튼을 손쉬운 사용으로 눌러 처리 (기본값 꺼짐)
- Dock 아이콘에 마우스를 올리면 최소화된 창까지 썸네일로 보여 주는 Dock 미리보기 (기본값 꺼짐)
- 창 목록(수 ms)으로 타일부터 깔고 썸네일은 ScreenCaptureKit으로 도착하는 대로 채워, 누르자마자 뜨게
- 반투명 창을 캡처하면 투명하게 찍혀 깜빡이던 문제를 화면 녹화로 찾아, 평균색 위에 합성해 해결
- 같은 앱의 여러 창을 창 번호로 정확히 짝지어 손쉬운 사용 API로 그 창만 앞으로 가져오기 (최소화된 창도 복원)
- 앱스토어 샌드박스로는 다른 앱 창을 다룰 수 없어, Developer ID 서명 + Apple 공증 DMG를 스크립트 하나로 배포

## 화면

![메모 앱 묶음에 마우스를 올려 창 세 개가 펼쳐진 모습](/projects/missiongroup-expanded.jpg)

![‘여행’을 쳐서 제목이 맞는 창만 찾은 모습](/projects/missiongroup-search.jpg)

![창 보기 위쪽에 데스크탑 세 개와 추가 버튼이 보이는 모습](/projects/missiongroup-desktops.jpg)

![Dock 미리보기에 메모 앱의 창 세 개가 나온 모습. 노란 표시는 최소화된 창](/projects/missiongroup-dock-preview.jpg)

예시 창으로 만든 화면이에요.

## 배운 점

‘빠르게 느껴지는 것’은 전체 속도보다 무엇을 먼저 보여 주느냐에 달려 있다는 것. 시스템 기능을 대신하는 앱은 macOS 권한과 샌드박스 제약을 먼저 확인하고 배포 방식을 정해야 한다는 것도 배웠어요.
