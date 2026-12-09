# [바나공] OUR FAVORITE SPORTS TEAMS

> **오픈소스개발과활용 팀 프로젝트 · 팀명: 바나공**  
> 조원 3명이 각자 응원하는 스포츠 팀(축구·야구·F1)의 매력과 우승 기록, 명경기를 소개하는 팀 웹사이트입니다.

---

## 완성 웹사이트 바로가기
 **[https://ryeonwooko07.github.io/favorite-sports-team/](https://ryeonwooko07.github.io/favorite-sports-team/)**

---

## 팀원 소개 및 역할 분담

| 이름 | GitHub ID | 역할 | 담당 구단 및 주요 작업 |
| :---: | :---: | :---: | :--- |
| **고연우** | [@ryeonwooko07](https://github.com/ryeonwooko07) | 팀장 | 첼시 FC 상세 페이지(`chelsea.html`), 메인 구조(`index.html`), 코드 리뷰, GitHub Pages 배포 및 최종 취합 |
| **김성은** | [@sungeun-bot](https://github.com/sungeun-bot) | 팀원 | LG 트윈스 상세 페이지(`lgtwins.html`), 멀티 페이지 구조 제안, 경기 기록 및 이미지 구성 |
| **이종연** | [@jongyeon0504](https://github.com/jongyeon0504) | 팀원 | 메르세데스-AMG F1 상세 페이지(`mercedes.html`), 탭 전환 UI 구조 구현 및 이미지 출처 정리 |

---

## 주요 페이지 구성

처음에는 한 페이지(`index.html`)에 세 팀을 모두 소개하려 했으나, 각 구단의 이야기를 더 풍성하게 담고 팀원 간 코드 충돌을 줄이기 위해 **메인 요약 카드 → 구단별 전용 페이지** 구조로 발전시켰습니다.

* **메인 페이지 (`index.html`)**
  * 상단 퀵 메뉴(`Chelsea FC`, `LG Twins`, `Mercedes-AMG F1`)
  * 다크 네이비 배경 위에 각 팀의 상징색(파랑·레드·민트)과 경기 현장 사진으로 통일감을 준 요약 카드
* **첼시 FC (`chelsea.html`)**
  * 4개 메뉴 탭: 주앙 페드루 & 입덕 계기 / 구단 역사·우승 기록 / 명경기·하이라이트 / 구단 프로필·홈구장
  * 유튜브 하이라이트 링크 및 상단·하단 팀 프로젝트 홈 복귀 버튼
* **LG 트윈스 (`lgtwins.html`)**
  * 1990 창단 우승 · 1994 신바람 야구 · 2023 통합우승 소개
  * 4개 메뉴 탭: 팀 역사·기록 / 기억에 남는 경기 / 2023 챔피언 시즌 / 팀 전력·전술
* **메르세데스-AMG 페트로나스 F1 (`mercedes.html`)**
  * 챔피언 머신(W17, W05, W11) 소개 및 역대 드라이버·컨스트럭터 챔피언십 기록
  * 4개 메뉴 탭: 팀 역사·기록 / 기억에 남는 경기 / 2026 챔피언 시즌 / 머신 기술

---

## 사용 기술
* **Frontend:** HTML5, CSS3, JavaScript
* **Collaboration & Deploy:** Git, GitHub (Issues, Branch, Pull Request, Code Review), GitHub Pages

---

## 주요 파일 구조

```text
favorite-sports-team/
├── index.html          # 팀 프로젝트 메인 화면 (3개 구단 요약 카드)
├── style.css           # 메인 화면 공통 스타일시트
├── chelsea.html        # 첼시 FC 전용 상세 페이지
├── lgtwins.html        # LG 트윈스 전용 상세 페이지
├── mercedes.html       # 메르세데스-AMG F1 전용 상세 페이지
├── README.md           # 프로젝트 소개 문서
└── 이미지 파일들        # 각 구단 경기 사진 및 로고 (chelsea.jpg, chelsealogo.png, lg.jpg 등)
```

---

GitHub 협업 및 개선 기록
브랜치 분리 & Pull Request 병합

팀원별 브랜치(chelsea, feat/lg-twins, feat/mercedes-f1)를 나누어 작업한 뒤 PR(#5, #6, #7)을 통해 main 브랜치에 병합했습니다.

PR과 이슈(#2, #4 등)를 연동하여 병합 시 관련 작업이 추적되도록 관리했습니다.

코드 리뷰 및 배포 전 품질 점검(QA)

팀장이 각 팀원의 PR 변경 내역을 검토하고 오타 수정 및 페이지 구조 통일 피드백을 진행했습니다.

메인 카드 사진 통일 (Issue #9): 첼시 카드만 구단 로고로 되어 있던 부분을 경기 현장 사진(chelsea.jpg)으로 교체하여 3개 카드의 시각적 통일감을 완성했습니다.

팀원 회고
고연우 (팀장): 브랜치 분리와 PR 병합, 코드 리뷰, GitHub Pages 배포, 문서화(README) 및 최종 발표 PPT 제작까지 프로젝트 전반을 단독으로 총괄하며 실전 협업과 배포 과정을 익혔습니다. 팀원 간 참여도 편차로 인해 전체 취합과 마무리를 혼자 감당해야 했던 점은 아쉬웠지만, 끝까지 완성도 있는 결과물을 배포해 낸 값진 경험이었습니다.

이종연: 좋아하는 F1 팀을 직접 웹페이지로 구현하고 탭 전환 UI와 이미지 저작권 출처 표기까지 꼼꼼히 마무리했습니다. 팀장의 코드 리뷰를 반영해 전체 디자인 톤을 맞추며 오픈소스 협업 방식을 익힐 수 있었습니다.

김성은: (회고 미제출 — 최종 마무리 및 ppt 준비 단계 미참여)
