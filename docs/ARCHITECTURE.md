# Architecture

전체 시스템은 **3-tier 파이프라인**으로 구성됩니다.

![Airbridge 멀티 에이전트 모니터링 구조 (알림 전용)](architecture-spec.svg)

```
Tier 1: 수집 (4 collectors, 병렬)
   ↓
Tier 2: 분석 (3 analyzers, 순차)
   ↓
Tier 3: 알림/리포트 (Dispatcher + ReportGenerator)
```

각 tier는 입력/출력 dict 스키마로 격리되어 있어, 한 모듈 교체가 다른 모듈에 영향 주지 않습니다.

## 데이터 플로우

```
┌──────────────────────────────────────────────────────────────┐
│ Orchestrator.run()  (전체 30분 timeout)                      │
└──────────────────────────────────────────────────────────────┘
   │
   ├─► [parallel, 5min budget each]
   │       ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐
   │       │ UAAgent │  │ BRAgent │  │CreativeAg│  │MediaAgnt│
   │       └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘
   │            │            │            │            │
   │            ▼            ▼            ▼            ▼
   │       Airbridge       Airbridge   Airbridge   Airbridge
   │       (actuals×2)    (act+ret)   (actuals×2) (act×2+rev)
   │            │            │            │            │
   │            └────────────┼────────────┴────────────┘
   │                         ▼
   │               results: dict[axis, dict]
   │                         │
   ├─► [if all failed: send_critical → exit]
   │
   ├─► [sequential]
   │       AnomalyDetector.detect(results)        → list[dict]
   │            │ (uses store.get_baseline_cpis,
   │            │  store.was_alerted_recently/mark_alerted)
   │            ▼
   │       TrendAnalyzer.analyze(anomalies)       → list[dict]
   │            │ (uses store.get_recent_runs)
   │            ▼
   │       Comparator.compare(results)            → dict[insights, report_section]
   │
   ├─► AlertDispatcher.dispatch(anomalies, trends, insights)
   │       │
   │       ├── Critical → Slack #critical (1h dedup)
   │       ├── Warning  → Slack #warning  (6h dedup, quiet hours skip)
   │       └── Info     → Slack #info     (6h dedup)
   │
   └─► [if scheduled time]
           ReportGenerator.generate_digest                        ← 4회/일 (09/13/17/21 KST)
              → Slack #info webhook (KPI 스냅샷, 텍스트만)

           ReportGenerator.generate_{daily|weekly}                ← 1회/일 / 1회/주
              → _publish_report_bundle (Slack Bot 통합 발송, 2026-05-15 재설계)
                 ├ 1) chat.postMessage(text=짧은 헤더) → thread_ts 캡처
                 ├ 2) files_upload_v2(file_uploads=[차트 4개], thread_ts=ts)
                 │       → 1개 thread reply에 차트 4개 그룹 노출
                 ├ 3) chat.postMessage(blocks=[Block Kit blocks], thread_ts=ts)
                 │       → 표 코드블록이 깨지지 않도록 각 표가 독립 section
                 │       → AI 요약(`🤖 AI 요약`) 본문에 부착 (Gemini 2.5 Flash)
                 └ 4) files_upload_v2(PDF, thread_ts=ts) → 외부 공유용
              → JSON snapshot도 ReportExporter로 Drive sync 폴더에 export
                 (Apps Script가 시트로 누적 적재 — cohort 성숙 시 row 갱신)

           ReportGenerator.generate_monthly                       ← 1회/월
              → 기존 webhook 경로 유지 (#info 텍스트만)
```

## 페이로드 스키마

각 tier 사이의 dict 형태는 다음과 같습니다.

### Collector → Analyzer

UA / BR / Creative / Media 별로 다르지만 공통 필드:

```python
{
  "axis": "UA" | "BR" | "Creative" | "Media",
  "period": {"from": "2026-04-23", "to": "2026-04-30"},
  "rows": [...],                    # 또는 "media_summary"
  "summary": {...},                 # 집계 통계
  "data_quality_flags": {           # UA만 — 나머지는 옵션
    "unattributed_cost_pct": 5.2,
    "san_channels_expiring": [...],
    "san_channels_expired": [...],
  },
}
```

각 collector의 row 스키마는 prompts/{ua,br,creative,media}_agent.md 참고.

### Analyzer → Dispatcher

```python
# AnomalyDetector 출력: list[dict]
{
  "axis": "UA",
  "severity": "Critical" | "Warning" | "Info",
  "entity": {"channel": "moloco", "campaign": "c1"},
  "metric": "D7_ROAS",
  "current_value": 2.5,
  "baseline": None | float,
  "z_score": None | float,
  "rule": "D7 ROAS < 5% AND 비용 > ₩100,000",
  "evidence_rows": [{...}],
  "data_reliability": "trustworthy" | "warning_expiry_soon" | "expired",
  "suggested_action": "캠페인 OFF 검토",
  "detected_at": "2026-04-30T09:00:00+00:00",
}

# TrendAnalyzer 출력: list[dict]
{
  "axis": "UA",
  "metric": "D7_ROAS",
  "entity": {...},
  "trend_direction": "stable"|"improving"|"degrading"|"degrading_strong"|"degrading_mild"|"volatile",
  "duration_cycles": 6,
  "confidence": "low" | "medium" | "high",
  "d1_change_pct": -10.0,
  "w1_change_pct": -25.0,
  "m1_change_pct": -45.0,
  "promote_to_critical": True,        # → Dispatcher가 Warning을 Critical로 격상
  "supporting_data_points": [{"saved_at": "...", "value": 2.5}, ...],
}

# Comparator 출력: dict
{
  "insights": [
    {
      "type": "budget_efficiency_split",
      "summary": "효율 상위 30% 매체 예산 점유율 ...",
      "current_state": {...},
      "recommendation": "...",
      "expected_impact": {...},
    },
    ...
  ],
  "report_section": "## Cross-Channel Insights\n\n### 1. ...",
}
```

## 모듈별 책임

### `agents/utils/` (2026-05 신규)

- **`campaign_type.py`** — 캠페인명 → TYPE 분류 (NU/RT/Pre-NU/Boosting/Organic/Non-UA). `_AD`/`_iOS` 토큰 직전 토큰을 TYPE으로 추출. 룰: `config/campaign_types.yaml`
- **`ltv.py`** — D180 ROAS forecast. Multi-stage(D7/D30/D60/D90) 가중. 채널별 historical multiplier (`config/ltv.yaml`)
- **`kpi.py`** — KPI 목표값 lookup + ✅/🟡/🔴 status. TYPE별 차등 지원 (`config/kpi.yaml`)
- **`money.py`** — USD ↔ KRW 환산 (`APP_CURRENCY` env)
- **`config_loader.py`** — yaml 로딩 인프라 (lru_cache)

### `mcp_client/`

- **`airbridge.py`** — Airbridge REST API 클라이언트
  - 토큰 헤더 자동 부착, 4xx/5xx → `AirbridgeAPIError`
  - 비동기 task pattern (POST → 폴링 → 결과)
  - 모든 응답을 `{data: {rows: ...}}` 형태로 unwrap
- **`san_check.py`** — SAN(Self-Attribution Network) 채널의 D-180 만료 판정
  - facebook.business / google.adwords / tiktok 등 해당
  - period_end 기준 0~150일: trustworthy, 151~180일: warning_expiry_soon, >180일: expired

### `storage/`

- **`local_store.py`** — SQLAlchemy 기반 SharedStore
  - `kv` 테이블: 임의 직렬화 가능한 키-값 (orchestrator metadata 등)
  - `runs` 테이블: (run_id, axis) PK로 collector payload 저장
  - `alert_history` 테이블: (key, sent_at) — dedup
  - `get_baseline_cpis(channel, days=30)` — Z-score 입력용
- **`cache.py`** — TTLCache (디스크 JSON, 24h)
  - MCP 메타데이터 같은 거의 안 바뀌는 응답 캐싱

### `agents/collectors/`

| Collector | 입력 메트릭 | 출력 |
|-----------|-----------|------|
| **UAAgent** | impressions, clicks, cost, installs, paying, app_revenue, custom D1/D7/D30 | rows × {channel, campaign, platform, cpi, ctr, cvr, pur, d1/d7/d30 roas} |
| **BRAgent** | impressions, clicks, cost, installs + retention API | rows × {channel, sub_publisher, campaign, ctr, cpm, vtr, d7_retention} |
| **CreativeAgent** | 위 + 직전 동일 길이 윈도우 | rows × {creative_id, name, channel, campaign, ctr, ctr_prev, fatigue_score, fatigue_level} |
| **MediaAgent** | 위 + revenue trend API | media_summary × {channel, platforms, cost_share, blended_d7/d30/d180_roas, efficiency_grade A~D, rank} |

각 collector는 `BaseCollector.collect(from, to, baseline)` 시그니처를 구현합니다.

### `agents/analyzers/`

| Analyzer | 입력 | 출력 | 기능 |
|----------|------|------|------|
| **AnomalyDetector** | results (4축) | list[dict] | 9개 룰 + 데이터 품질 5종 + Z-score + 6h dedup |
| **TrendAnalyzer** | anomalies + 30일 history | list[dict] | 5+ cycle 누적, promote_to_critical, low/medium/high confidence |
| **Comparator** | results (4축) | dict | 5종 인사이트 (예산 집중, UA-BR, 소재 수명, OS 격차, 재배분 시뮬) |

### `agents/alerting/`

- **`formatting.py`** — 메트릭별 표기 규칙
  - KRW 메트릭 (CPI/CPM/Cost) → `₩1,234`
  - PCT 메트릭 (ROAS/PUR) → `12.34%`
  - SCORE (Fatigue) → `+0.45` / `-0.45`
  - RATIO (Efficiency_Gap) → `1.85배`
  - 0매출 indicator → `₩0 (매출 없음)`
- **`dispatcher.py`** — Severity 라우팅 + dedup + quiet hours
  - Critical: 1h 재발송 금지, quiet hours 무관
  - Warning: 6h dedup, quiet hours 시 디제스트 큐로 enqueued
  - Info: dashboard 카운터만
- **`report_generator.py`** — daily/weekly/monthly 리포트 빌더 + 발송
  - Executive summary, 핵심 지표, **일별 추이(MTD)** ← 데일리 최상단,
    MEDIA×OS / TYPE / 일별 비교 / 권역 / **매체×상품(2단계 그룹핑)** /
    광고 소재 / 퍼널 / TOP3 critical / (weekly+) cross-channel insights
  - `_render_blocks` — slack_text를 빈 줄 단위로 분해해 Block Kit section blocks
    리스트 반환 (각 section ≤2900자, fence 깨짐 방지)
  - `_publish_report_bundle` — 일/주간 한정. Bot 단일 채널 + 스레드 구조
  - CSV 다운로드 링크: Airbridge `get_raw_export_url` 호출 (period 180일 초과 시 graceful skip)
- **`slack_files.py`** — Slack Bot 파일/메시지 헬퍼
  - `post_text(text, blocks=, thread_ts=)` — chat.postMessage (mrkdwn + 선택 blocks)
  - `upload_file(thread_ts=)` / `upload_pdf(thread_ts=)` — 단일 파일 업로드
  - `upload_files_batch(file_uploads, thread_ts=)` — multi-file 한 메시지 업로드
- **`pdf_report.py`** — 외부 공유용 PDF 빌더
  - 차트(상단) + 본문 텍스트(하단) 구조
  - ``` 코드블록을 등폭 폰트(D2Coding/NanumGothicCoding 우선) + 회색 박스로
    Preformatted 출력 — 엑셀 표 느낌
- **`charts.py`** — type(NU/RT/Pre-NU) × event_date 시계열 차트 (matplotlib Agg)
- **`ai_insights.py` / `gemini_client.py`** — Gemini 2.5 Flash 인사이트
  - `GEMINI_MAX_TOKENS` (default 8000) / `GEMINI_THINKING_BUDGET` (default 2000)
    — thinking과 출력 토큰을 분리해 잘림 방지
  - history(N개 snapshot) + actions(`{app}-actions.json`) 컨텍스트로 권고 → 이행 → 결과 추적

### `agents/orchestrator.py`

1 사이클 흐름:

1. 분석/베이스라인 윈도우 결정 (현재: 7일 / 30일)
2. 4 collector 병렬 호출 (각 5분 타임아웃)
3. 모두 실패 시 → system critical → 종료
4. anomaly → trend → compare 순차 실행 (실패 시 critical + 빈 결과로 계속)
5. dispatcher.dispatch
6. 스케줄 매칭 시 daily/weekly/monthly 리포트 생성
7. 요약을 `runs` 테이블에 저장

## 시간 / 스케줄

- **Orchestrator 사이클**: 외부 스케줄러(cron / Task Scheduler)가 `COLLECTION_INTERVAL_HOURS`(기본 2h)마다 트리거
- **Daily Report**: KST `DAILY_REPORT_TIME` (기본 09:00) 트리거 사이클
- **Weekly Report**: `WEEKLY_REPORT_DAY` + 09:00 (기본 Monday 09:00)
- **Monthly Report**: 매월 1일 + 09:00

리포트는 별도 스케줄이 아니라 **사이클 내에서 시각 매칭으로 발화**됩니다. 즉 09:00 트리거 사이클이 누락되면 그 날 daily 리포트도 누락. 운영 시 09:00 전후 ±10분 사이클 보장 필요.

## 알려진 제약

[CLAUDE.md](../CLAUDE.md)의 "알려진 production 이슈" 섹션 참고. 핵심:

- `thresholds.yaml`은 dead config (코드가 읽지 않음)
- `mark_alerted` 동시성 PK 충돌 가능성
- 통화 단위 모호 (`cost > 100_000` 비교)
- TrendAnalyzer는 메트릭 의미 방향성 미고려 (CPI 상승 → "improving"으로 라벨링)

## 추가 모듈 (2026-05~)

### Per-app config overlay
- `agents/utils/config_loader.py` deep merge
- base `config/*.yaml` 위에 `config/apps/{app}/*.yaml` 덮어쓰기
- `AIRBRIDGE_APP_NAME` env로 자동 해석 → 기존 호출부 무수정 동작

### Per-app secrets
- `agents/utils/app_secrets.py` — `secrets.yaml`(gitignored) 우선, `.env` fallback
- API 토큰, Slack webhook, 통화/환율, 마켓/VAT/대행사 수수료, Meta 연결 정보 등

### TYPE-aware 알림 시스템
- `kpi_by_type.{NU|RT|Pre-NU|Boosting}.enabled` — 마스터 ON/OFF
- `kpi_by_type.{type}.alert_*` — per-TYPE 알림 임계값 (취사선택)
- AnomalyDetector가 row.type으로 룰별 적용 여부 / 임계값 결정
- 룰 종류:
  · D7/D30 ROAS Critical (NU, RT 주력)
  · CPR Critical (Pre-NU 주력)
  · CPE Critical (RT 주력 — 딥링크 + 리어트리뷰션 + 신규설치 합산)
  · 설치 볼륨 미달 Warning (Boosting 주력)
  · BR 리텐션 Warning (TYPE별 ratio)
  · 기타 PUR/매출 0/CPI Z-score

### 매출/비용 회계 조정
- `agents/utils/money.py:CurrencyConverter`
- `to_krw(value)` — 환율 변환만
- `net_revenue(value)` — 환율 + 마켓 수수료 + VAT 차감 (revenue 필드용)
- `adjusted_cost(value)` — 환율 + 대행사 수수료 가산 (cost 필드용)
- 각 조정은 명시적 ON/OFF toggle + 비율 (% 기준)

### Brand Media adapters
- `mcp_client/brand_media/` 패키지
- 도달/빈도/video metrics는 매체 native API에서 가져옴 (Airbridge는 attribution만)
- 현재 지원: Meta (Graph API + 공식 CLI 양쪽 어댑터)
- 로드맵: Google Ads, YouTube Analytics, TikTok, Naver, Kakao
- UA collector가 facebook.business 채널 row에 `brand_metrics` 필드 부착

### UA 퍼널
- `rules.yaml` ua.funnel — event_metrics 리스트 + stage_labels 리스트
- UA collector가 동적으로 메트릭 fetch, row.funnel = {label: count}
- 리포트 섹션 *🔻 UA 퍼널 — 레벨 진행* 채널별 단계 + 전환율
- thestarlightkr 적용: 튜토리얼 → Lv5 → Lv10 → Lv30 → Lv50 → Lv100

### Dashboard (마케터 자율 운영)
- `dashboard/` FastAPI, localhost:8765, 무인증
- `dashboard/labels.yaml` — 코드 키 → 한글 라벨/단위/도움말/그룹/tier 매핑
- 라우트: app 목록, 편집기, secrets, 작업 스케줄러, 연결 테스트
- 백업 + audit log + idempotent overlay 저장
