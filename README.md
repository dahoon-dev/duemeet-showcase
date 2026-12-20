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

## 로컬 테스트 대시보드

개발 환경에서 테스트 실행 결과와 연결 상태를 한곳에서 확인하기 위한 대시보드입니다. 아래 이미지는 로컬에서 실행한 화면 예시입니다.

![로컬 테스트 대시보드: 백엔드 health 응답, DB 조회와 Mock 통신 시연](images/local-test-dashboard.jpg)

- Spring Boot health API의 실제 HTTP 응답과 로컬 MySQL의 읽기 전용 조회 결과를 각각 확인합니다. 두 확인은 독립적이며 health 응답이 애플리케이션의 DB 조회 과정을 추적하는 것은 아닙니다.
- Mock 카테고리와 임시 지출을 이용해 대시보드 전용 Mock API의 요청 본문과 응답을 시각화합니다. Mock 데이터는 메모리에만 저장됩니다.
- 백엔드 및 프런트엔드 테스트를 실행하고 결과를 확인할 수 있습니다.

대시보드는 개발자 로컬 환경에서 실행하는 도구이며, 이 공개 저장소에는 실행 화면 예시와 설명만 포함합니다.
