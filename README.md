# unity-xr-interaction-lab

상호작용 툴킷 없이 만든 VR 상호작용 연습용 프로젝트입니다. 손으로 잡기와 던지기, 몸에 대서 장착하기, 타격 판정, 방패, 짚라인, VR 안에서 그립 위치 맞추기를 스테이션별로 넣었습니다.

VR 게임을 개발하며 다뤄 본 상호작용을 회사 코드 없이 새로 작성했습니다. 구현은 Claude Code로 했고, 씬은 기본 도형으로 만든 확인용입니다. 헤드셋 실측 튜닝은 하지 않았습니다.

## 실행

1. Unity 6000.3으로 `Assets/Demos/InteractionLab.unity`를 열고 Play한다.
2. 숫자 키 1~7로 스테이션을 옮겨 다닌다.
3. 헤드셋이 없으면 데스크톱 손 시뮬레이터로 움직인다. 마우스가 오른손, Q를 누르고 있으면 왼손, 왼쪽 버튼이 그립이다.

판정 규칙은 `Packages/com.jongreul.xr-interaction/Runtime/Core/` 아래에 UnityEngine 참조 없이 두었고, EditMode와 PlayMode 테스트가 있습니다.

## 포트폴리오

[강종렬 포트폴리오](https://app.notion.com/p/jongreulk/2026-v2-3ec49fd9829281b89ec8f28b4fd21d3f)

---

A small VR interaction lab for Unity built without an interaction toolkit (grab and throw, body sockets, strike detection, shield, zipline, in-headset grip alignment). Written from scratch with Claude Code. No company code. MIT license.
