# MAP (We Meet Trip)

[![Repositories](https://img.shields.io/badge/MSA_Repositories-7_Public_Repos-002C5F?style=flat-square)](#repository-map)
[![Tests](https://img.shields.io/badge/Automated_Tests-2%2C827_Passed_(Offline_CI)-059669?style=flat-square)](#verification--engineering-quality)
[![Zero-Key E2E](https://img.shields.io/badge/Local_E2E-Zero--Key_Docker_Compose-2563EB?style=flat-square)](#quick-start-외부-키비용-없이-실행)
[![License](https://img.shields.io/badge/License-MIT_(Code)-475569?style=flat-square)](#고지-및-라이선스)

> **"날짜·이동수단·취향을 바탕으로 실측 장소와 도로 동선, 시간표를 생성하고 동행자 채팅·카메라 객체 인식까지 제공하는 MSA 기반 AI 여행 일정 플랫폼"**

교육·학습 목적으로 정제해 공개한 **7개 마이크로서비스 저장소 묶음**입니다. 외부 API 키나 비용 없이 합성 제공자(`fake`)와 스텁으로 한 기계에서 전체 스택을 실행하고 검증할 수 있습니다. *(현재 운영 중인 서비스가 아닙니다.)*

---

## Architecture

![MAP 전체 서비스 아키텍처](https://raw.githubusercontent.com/we-meet-trip/.github/main/profile/assets/service-architecture.png)

- **단일 진입점(BFF)**: 모든 클라이언트 요청은 `nginx` 관문과 `map-project-user`(Spring Boot)를 통과해 RS256 JWT 인증·기능별 AI 동의·요청 한도·암호화를 일관되게 강제합니다.
- **외부 데이터 단일 게이트웨이**: 기상청·AirKorea·카카오·두루누비·ODsay·따릉이·PM 등 11개 이상 공급자와 자체 OSRM 경로 엔진을 `map-project-hub`(FastAPI·PostGIS)에 캡슐화해 사전 폴링·Redis 캐시·결정적 룰을 통합 관리합니다.
- **스키마·역할·좌표 보안 경계**: 4개 PostgreSQL 스키마(`user_service`, `hub_data`, `langgraph`, `admin_data`)에 서비스별 런타임/마이그레이션 DB 역할을 분리하고, 서비스 간 좌표는 **AES-256-GCM 봉투(`loc`)**로만 교환합니다.

---

## Repository Map

전체 실행과 상세 안내는 [**`map-project-infra`**](https://github.com/we-meet-trip/map-project-infra)에서 시작합니다.

| 저장소 | 스택 | 핵심 역할 |
|---|---|---|
| [**`map-project-infra`**](https://github.com/we-meet-trip/map-project-infra) | Docker Compose · nginx · Prometheus · Grafana | 전체 안내, 서비스/관리 2-스택 오케스트레이션, DB 부트스트랩·격리 검증 (**시작점**) |
| [**`map-project-client`**](https://github.com/we-meet-trip/map-project-client) | Flutter 3.41 · Dart · Google Maps SDK | iOS·Android(및 Web) 앱 — 지도 동선·랜덤미션·STOMP 채팅·카메라 Vision·음성 입력 |
| [**`map-project-user`**](https://github.com/we-meet-trip/map-project-user) | Spring Boot 3.5 · Java 17 · Flyway · Redis | 사용자 BFF — RS256 JWT 인증, 일정·날씨 변화 감지 재계획, STOMP 채팅, AI 동의 |
| [**`map-project-agent`**](https://github.com/we-meet-trip/map-project-agent) | FastAPI · LangGraph · Gemini · Redis Streams | 14노드 추천 그래프 — 실측 후보 내 장소 선정(환각 차단)·2-opt 동선·3중 쿼터 제어 |
| [**`map-project-hub`**](https://github.com/we-meet-trip/map-project-hub) | FastAPI · PostGIS · Alembic · APScheduler · OSRM | 외부 API 단일 게이트웨이, 기상청 사전 폴링, 결정적 룰(반경·강수 실내 가점·금지구역) |
| [**`map-project-yolo`**](https://github.com/we-meet-trip/map-project-yolo) | FastAPI · WebSocket · YOLO11n · Gemini Vision | 실시간 카메라 탐지 + 멀티모달 식별, 3단계 BFF 허가 검증(연결·처리 전·전송 전) |
| [**`map-project-admin`**](https://github.com/we-meet-trip/map-project-admin) | FastAPI · React · Vite · TypeScript | 운영 콘솔 — RBAC, 쓰기 전 감사 로그 강제, `hub_data` 읽기 전용 SQL 뷰어, 위임 제어 |

---

## Key Workflows

![MAP 주요 서비스 워크플로우 10종](https://raw.githubusercontent.com/we-meet-trip/.github/main/profile/assets/service-workflow.png)

- **결정적 룰 + LLM 하이브리드 추천 (`agent` · `hub`)**: 허브가 이동수단 반경(도보 3km·자전거/킥보드 10km)·강수 50%+ 실내 가점(+0.15)·체류시간을 계산하고, LLM은 **실측 후보 인덱스 안에서만** 선택해 좌표 창작을 차단합니다. 최근접이웃 + 2-opt와 OSRM(`--mmap 1`)으로 실도로 동선과 시간표를 구성합니다.
- **실시간 동행 채팅 & 날씨 감지 재계획 (`user` · `client`)**: 일정 단위 STOMP + Redis Pub/Sub 채팅방과 초대 링크를 제공하며, 저장 시점 예보 대비 강수 변화 감지 시 1클릭 재계획을 지원합니다.
- **WebSocket 멀티모달 카메라 인식 (`yolo` · `user`)**: `/ws/vision` 프레임·질문을 YOLO11n 탐지 힌트 + Gemini Vision으로 식별하며, 3단계 BFF 허가 API로 로그인·동의 변경·계정 한도를 통제합니다.
- **감사 가능한 운영 콘솔 (`admin` · `infra`)**: Control DB 장애 격리, `owner`/`operator`/`viewer` RBAC, 모든 쓰기 작업의 사전 감사 로그를 강제합니다.

---

## Verification & Engineering Quality

| 검증 영역 | 결과 |
|---|---|
| **7개 저장소 통합 자동화 테스트** | **총 2,827개 통과** (외부 키·네트워크 없이 오프라인 CI 통과)<br>`user` 922 · `hub` 647 · `client` 541(`flutter analyze` 0 이슈) · `agent` 439 · `yolo` 121 · `admin` 92 · `infra` 65 |
| **무키 통합 E2E 재현 검증** | 7개 공개 레포 신규 클론 → 단일 Compose 기동 → 가입·동의·추천·일정 저장/암호화·6개 서비스 로그 좌표 노출 **0건**·운영 콘솔 조회 통과 |
| **인프라 리소스 최적화** | OSRM `--mmap 1` 적용: 3.1GB 그래프 기동 1분+ → **10초 이내**, 메모리 1GiB+ OOM → **~380MiB** (전 프로파일 11개 컨테이너 합계 1.95GiB) |

---

## Tech Stack

`Flutter 3.41` · `Google Maps SDK` · `Spring Boot 3.5 (Java 17)` · `FastAPI (Python 3.12)` · `LangGraph` · `Gemini API` · `YOLO11n` · `React / TypeScript` · `PostgreSQL 17 + PostGIS` · `Redis (Streams · Pub/Sub · Cache)` · `OSRM` · `nginx` · `Docker Compose` · `Prometheus · Grafana`

---

## Quick Start (외부 키·비용 없이 실행)

```sh
mkdir map && cd map
for r in infra user agent hub yolo admin client; do
  git clone https://github.com/we-meet-trip/map-project-$r
done
cd map-project-infra
./scripts/make-local-env.sh
docker compose --profile full up -d --build
```

확인 방법, 관리 스택(`docker-compose.admin.yml`), 선택 프로파일(`vision`, `routing`, `monitoring`) 안내는 [map-project-infra](https://github.com/we-meet-trip/map-project-infra) README를 참고하세요.

---

## Contributors

[@dmlwjds2](https://github.com/dmlwjds2) · [@pkhamin](https://github.com/pkhamin) · [@Ryu-Jemu](https://github.com/Ryu-Jemu) (류제무) · [@seooyoon](https://github.com/seooyoon) (배서윤) · [@yj2trigger](https://github.com/yj2trigger)

## 고지 및 라이선스

- 교육·학습 목적으로 공개한 코드이며 운영 중인 서비스가 아닙니다. 보안 취약점은 각 저장소의 비공개 취약점 신고(`Security → Report a vulnerability`)로 알려 주세요.
- 연동하는 외부 서비스·데이터 제공자(한국관광공사, 기상청, 공공데이터포털, 국토교통부, 서울특별시, 한국환경공단, 카카오, 네이버, Google, Apple, LangChain, ODsay, OpenStreetMap, Ultralytics, Wikimedia 등)와 제휴 관계가 없으며, 언급한 상표와 서비스 이름은 각 소유자에게 있습니다.
- MIT 라이선스는 각 저장소의 코드에만 적용됩니다(Copyright (c) The MAP Contributors). 공공·개방 자료, 모델 가중치, 라이브러리(`map-project-yolo`의 Ultralytics AGPL-3.0 의존 고지 등)는 각 저장소의 `docs/data.md` 및 `NOTICE`를 따릅니다.
