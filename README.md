# Airbridge Monitoring

Airbridge MMP 데이터를 2시간마다 수집해 4축(UA / BR / Creative / Media)으로 분석하고, 임계값 이상 이벤트를 Slack/이메일로 알리는 마케팅 모니터링 시스템.

## 주요 기능

- **4축 자동 수집** — User Acquisition / Branding / Creative / Media 효율을 별도 collector로 병렬 수집 (BR은 reach 중심, UA만 cohort retention 측정)
- **3단 분석** — Anomaly Detector(임계값) → Trend Analyzer(연속성) → Comparator(매체 간 비교)
- **자동 알림** — Severity별 Slack 채널 라우팅, 6시간 dedup, quiet hours 자동 디제스트
- **4h Digest** — 09/13/17/21 KST 짧은 KPI 스냅샷 (Slack #info webhook)
- **일/주간 리포트 — Slack Bot 통합 발송** (2026-05-15 재설계)
  - 짧은 root 헤더 → 차트 4개 batch (한 thread reply) → 본문 Block Kit blocks → 외부공유용 PDF
  - 각 표가 독립 section이라 코드블록 fence 깨짐 X
  - 본문 섹션: Executive Summary → 핵심 지표 → **📅 일별 추이(MTD)** → MEDIA×OS → TYPE → 일별 비교 → 권역 → **매체×상품(2단계 그룹핑)** → 광고 소재 → 퍼널 → AI 요약(Gemini)
- **Drive 적재** — JSON export → Drive sync 폴더 → Apps Script가 Daily/Weekly/Summary/Insights 4탭 자동 갱신 (cohort 성숙 시 row overwrite)
- **AI 인사이트** — Gemini 2.5 Flash + thinking_budget 분리. history snapshot + actions.json으로 권고→이행→결과 추적
- **TYPE 분류** — 캠페인명 기반 자동 분류 (NU / RT / Pre-NU / Boosting / Organic / Non-UA)
- **LTV Forecast** — D7/D30/D60/D90 multi-stage로 D180 ROAS 예측 + Payback 추정
- **KPI 자동 비교** — yaml에 정의한 목표값과 ✅/🟡/🔴 비교
- **DRY_RUN 모드** — 실제 발송 없이 콘솔로 모든 메시지 미리보기

## 아키텍처

```
                       ┌─────────────────────┐
                       │   Orchestrator      │
                       │  (2h cycle, 30m TO) │
                       └──────────┬──────────┘
                                  │
            ┌─────────┬───────────┼───────────┬─────────┐
            ▼         ▼           ▼           ▼         ▼
        ┌──────┐  ┌──────┐   ┌──────┐    ┌──────┐  parallel
        │  UA  │  │  BR  │   │ Cre. │    │ Media│  (5min budget each)
        └──┬───┘  └──┬───┘   └──┬───┘    └──┬───┘
           └─────────┴─────┬────┴───────────┘
                           ▼
                  ┌────────────────┐      ┌──────────────────┐
                  │ Anomaly Detector│ ──► │ SharedStore       │
                  │   (rules + Z)  │      │ (sqlite/redis)    │
                  └────────┬───────┘      │ runs / dedup      │
                           ▼              │ baseline cpis     │
                  ┌────────────────┐      └──────────────────┘
                  │ Trend Analyzer │      
                  │ (promote 룰)    │
                  └────────┬───────┘
                           ▼
                  ┌────────────────┐
                  │   Comparator   │
                  │   (인사이트)     │
                  └────────┬───────┘
                           ▼
              ┌────────────────────────┐
              │  AlertDispatcher        │ ──► Slack #critical / #warning (webhook)
              │  (severity routing,     │ ──► Email (digest)
              │   quiet hours, dedup)   │
              └────────────┬───────────┘
                           ▼
                  ┌──────────────────────────┐
                  │  ReportGenerator         │
                  │  digest    → webhook #info│
                  │  daily/wk  → Bot 통합     │  ──► root + 차트 batch +
                  │             (Block Kit)   │      본문 blocks + PDF
                  │  monthly   → webhook      │      (한 thread)
                  └──────────────┬───────────┘
                                 ▼
                  ┌──────────────────────────┐
                  │  ReportExporter (JSON)    │ ──► Drive sync 폴더
                  │                           │      → Sheets Apps Script
                  └──────────────────────────┘
```

## 빠른 시작

```bash
# 1) 가상환경 + 의존성
python -m venv venv
./venv/Scripts/pip install -r requirements.txt          # 운영
./venv/Scripts/pip install -r requirements-dev.txt      # 개발/테스트

# 2) .env 설정 (.env.example 참고)
cp .env.example .env
# AIRBRIDGE_APP_NAME, AIRBRIDGE_API_TOKEN, SLACK_WEBHOOK_*  채우기

# 3) REST 연결 확인
./venv/Scripts/python scripts/test_mcp_connection.py

# 4) 1회 사이클 (DRY_RUN)
./venv/Scripts/python scripts/run_once.py --agent full

# 5) 스케줄 등록 (Windows Task Scheduler / cron)
#    매 2시간마다: python scripts/run_scheduled.py
```

## 디렉토리

```
airbridge-monitoring/
├── agents/
│   ├── collectors/       # UA, BR, Creative, Media — 4축 수집
│   ├── analyzers/        # Anomaly, Trend, Comparator
│   ├── alerting/         # Dispatcher (Slack), ReportGenerator (HTML)
│   ├── base.py           # Severity, Axis enums
│   └── orchestrator.py   # 1 사이클 흐름 제어
├── mcp_client/
│   ├── airbridge.py      # Airbridge REST API 클라이언트 (httpx)
│   └── san_check.py      # SAN 채널 D-150/180 만료 판정
├── storage/
│   ├── local_store.py    # SQLAlchemy (sqlite/redis) — KV/runs/dedup/baseline
│   └── cache.py          # 디스크 TTL 캐시 (메타데이터용)
├── config/
│   ├── thresholds.yaml   # 룰북 (현재는 문서용 — docs/THRESHOLDS.md 참고)
│   ├── channels.yaml     # UA/BR/SAN 채널 분류
│   ├── routing.yaml      # severity → 채널 매핑, quiet hours
│   ├── campaign_types.yaml  # TYPE 분류 규약 (NU/RT/Pre-NU/Boosting/etc.)
│   ├── kpi.yaml          # KPI 목표값 (D1/D7/D30 ROAS, CPI 등) — TYPE별 차등 지원
│   └── ltv.yaml          # LTV multiplier (D7→D180 등)
├── prompts/              # 각 에이전트 스펙 (Tier 1-3)
├── scripts/
│   ├── run_once.py       # 단일 사이클 (DRY_RUN 권장)
│   ├── run_scheduled.py  # 스케줄러용 진입점
│   ├── run_with_fixtures.py  # API 키 없이 룰셋만 검증
│   ├── monthly_backup.py # Raw export 다운로드
│   └── test_mcp_connection.py
└── tests/
    ├── unit/             # 모듈별 유닛 테스트 (518건)
    ├── integration/      # 전체 사이클 통합 (6건)
    ├── regression/       # 골든 스냅샷 (6건)
    └── fixtures/         # mock + real(thestarlightkr) 데이터
```

## 테스트

```bash
./venv/Scripts/python -m pytest                          # 전체 (~5분, 754 passing)
./venv/Scripts/python -m pytest -m unit                  # 유닛만
./venv/Scripts/python -m pytest -m integration           # 통합만
./venv/Scripts/python -m pytest --cov                    # 커버리지
./venv/Scripts/python -m pytest tests/regression --snapshot-update  # 룰 변경 후 스냅샷 갱신
```

## 문서

- [CHANGELOG](CHANGELOG.md) 📜 — 날짜별 / Phase별 변경 이력
- [CONFIG_GUIDE](docs/CONFIG_GUIDE.md) ⭐ — **운영자가 값 조정 시 한 장 가이드**
- [SETUP](docs/SETUP.md) — `.env` 항목별 의미, 토큰 발급, 백엔드 선택
- [ARCHITECTURE](docs/ARCHITECTURE.md) — 데이터 플로우, 페이로드 스키마, 모듈별 책임
- [RUNBOOK](docs/RUNBOOK.md) — 스케줄 등록, 장애 대응, 알림 음소거
- [SHEETS_APPS_SCRIPT](docs/SHEETS_APPS_SCRIPT.md) — Google Sheets 적재 셋업 + Apps Script
- [JUDGMENT_CRITERIA](docs/JUDGMENT_CRITERIA.md) — 룰 수식·임계값 상세 (마케팅 협의용)
- [MARKETING_BRIEF](docs/MARKETING_BRIEF.md) — 마케팅 담당자 협의용 브리프
- [THRESHOLDS](docs/THRESHOLDS.md) — 룰 카탈로그 + 튜닝 절차
- [NEXT_STEPS](docs/NEXT_STEPS.md) — 구현 완료 + 로드맵
- [CLAUDE.md](CLAUDE.md) — Claude Code/AI 어시스턴트가 알아야 할 컨벤션

## 라이선스

Internal — Com2us 마케팅팀.
