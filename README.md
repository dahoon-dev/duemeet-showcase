# DueMeet | 함께 쓰는 가계부

개인 수입·지출을 기록하고 공동 가계부를 함께 관리하는 서비스입니다. 개인과 공동 데이터의 접근 범위를 구분하고, 반복되는 고정비를 자동으로 가계부에 반영하는 기능을 개발했습니다.

**주요 기술** Java 21 · Spring Boot 3.3 · MyBatis · MySQL · Redis · Flutter

## 서비스 화면

<table><tr><td align="center"><strong>수입·지출 입력</strong></td><td align="center"><strong>가계부 요약</strong></td></tr><tr><td><img src="images/entry.jpg" alt="수입과 지출 입력 화면" width="360"></td><td><img src="images/summary.jpg" alt="가계부 요약 화면" width="360"></td></tr></table>

## 주요 기능

- 개인 가계부와 공동 가계부의 거래 내역 관리
- 로그인 사용자와 요청 범위에 따른 접근 권한 확인
- 반복 일정에 맞춘 고정비 거래 생성과 알림

## 구조

```mermaid
flowchart LR
    App[Flutter 앱] --> API[Spring Boot API]
    API --> Guard[가계부 접근 범위 검증]
    Guard --> Service[가계부 서비스]
    Service --> DB[(MySQL)]
    API --> Redis[(Redis)]
    Batch[고정비 배치] --> DB
```

## 설계에서 집중한 부분

**가계부 접근 범위** — 개인 가계부와 공동 가계부는 확인해야 하는 권한이 다릅니다. 로그인 사용자 상태와 요청 형태를 먼저 확인하고, 개인 범위 접근 권한 또는 공동 그룹 소속을 검사하도록 공통 검증 로직을 분리했습니다. [상세 보기](docs/authorization.md)

**고정비 자동 반영** — 고정비의 반복 일정을 계산하고, 해당 날짜에 생성된 거래가 있는지 확인한 뒤 가계부에 반영합니다. [상세 보기](docs/recurring-cost.md)

> 이 저장소는 서비스의 구현 방식을 설명하기 위한 문서입니다.
