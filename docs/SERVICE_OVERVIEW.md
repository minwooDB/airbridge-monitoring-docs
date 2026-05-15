# Airbridge Monitoring — 서비스 개요 (사내 공유용)

> Airbridge MMP 광고 데이터를 자동으로 수집·분석·알림·리포트하는 **마케팅 모니터링 시스템**.
> 마케터가 직접 운영하는 룰셋 + AI 인사이트 + Google Sheets/Slack 적재까지 통합.

---

## 🎯 한 줄 요약

> 매 2시간마다 Airbridge에서 광고 성과를 가져와, 9개 룰로 이상 신호를 자동 감지하고,
> 일·주간 리포트(차트 + AI 요약 + PDF)를 마케팅팀 Slack/Google Sheets로 전달.

---

## 📍 배경 — 왜 만들었나

### 기존 운영의 한계
- Airbridge 콘솔을 마케터가 **직접 매일 클릭으로 확인** → 변동 감지 늦음, 누락
- 임계값(D7 ROAS, CPI 등) 기준 알림이 콘솔에 **충분히 세분화돼 있지 않음**
- 매체별/타입별/캠페인 토큰 기반 분석을 **개별 시트에 수작업**으로 정리
- 외부 공유(타 부서, 대행사)할 때 매번 **수작업 정리·취합**

### 해결 방향
- 운영 룰(임계값/윈도우/dedup)을 코드 외부의 yaml로 분리 → 마케터 자율 조정
- TYPE(NU/RT/Pre-NU/Boosting)별 차등 KPI + LTV forecast (D7/D30 → D180)
- 매체/캠페인 토큰(KR-KR/MO/PC/AD/iOS) 기반 자동 분류 → 비교 가능 단위
- AI 인사이트(Gemini)로 매일 자연어 요약 + "어제 권고 vs 오늘 결과" 추적
- Google Drive Sheets 자동 적재 → 마케터가 평소 보는 환경 그대로

---

## 🔁 운영 워크플로우

```
┌────────────────────────────────────────────────────────────────┐
│  Airbridge MMP API  (Actuals / Retention / Revenue / Funnel)   │
└─────────────────────────────┬──────────────────────────────────┘
                              │ 2시간마다
                              ▼
┌────────────────────────────────────────────────────────────────┐
│  Tier 1: Collector × 4 (병렬, 5분 budget each)                 │
│    UA / BR / Creative / Media                                  │
│    캠페인명 토큰에서 TYPE·OS·국가·상품 자동 추출                  │
└─────────────────────────────┬──────────────────────────────────┘
                              ▼
┌────────────────────────────────────────────────────────────────┐
│  Tier 2: Analyzer × 3 (순차)                                   │
│    AnomalyDetector  ── 9개 룰 + Z-score + 6h dedup             │
│    TrendAnalyzer    ── 연속성 누적 + promote_to_critical        │
│    Comparator       ── 매체 간 ranking + 5종 인사이트            │
└─────────────────────────────┬──────────────────────────────────┘
                              ▼
┌────────────────────────────────────────────────────────────────┐
│  Tier 3: Alert + Report                                        │
│    Anomaly 알림 → Slack #critical / #warning / #info (webhook) │
│    4h Digest (09/13/17/21 KST) → Slack #info webhook           │
│    Daily 09:00 / Weekly Mon 09:00 리포트                       │
│      → Slack Bot 통합 발송: 헤더 + 차트 4개 + 본문 + PDF (스레드)│
│      → Drive sync 폴더에 JSON snapshot (외부 입력)              │
└─────────────────────────────┬──────────────────────────────────┘
                              ▼
┌────────────────────────────────────────────────────────────────┐
│  Google Sheets (Apps Script 자동)                              │
│    Summary  ─ 최신 핵심 지표                                    │
│    Daily/Weekly ─ 일/주별 row 누적 (cohort 성숙 시 row 갱신)     │
│    Insights ─ anomaly + cross-channel 일별/매체별 row 누적       │
│    Adjustments ─ 마케터 직접 입력 → AI 인사이트 history로 환류    │
└────────────────────────────────────────────────────────────────┘
```

---

## ✨ 주요 기능

### 1. 4축 자동 수집 (2시간 사이클)
- **UA** (퍼포먼스): CPI / D1/D7/D30 ROAS / D1 ARPU / 리텐션
- **BR** (브랜딩): Reach / CPM (retention은 측정 제외, reach 중심)
- **Creative**: 소재별 CTR · 피로도 점수 (전주 대비)
- **Media**: 매체 종합 — TOP3 / 매체 간 효율 격차

### 2. 9개 룰 기반 자동 알림
| 등급 | 룰 종류 | Slack 채널 |
|---|---|---|
| 🔴 Critical | CPI 급등(Z>2) / D7 ROAS < 5% / 매출=0 / 소재 피로도 High 등 | `#critical` (1h dedup) |
| 🟡 Warning | CPI 변동 / PUR 저조 / iOS 매출 0 / SAN 만료 임박 등 | `#warning` (6h dedup, quiet hours 디제스트) |
| ℹ️ Info | 매체 간 효율 격차 / CPI 표본 부족 | `#info` |

### 3. 일/주간 리포트 — Slack Bot 통합 발송
한 채널에 **한 스레드로** 헤더 → 차트 4개 → 본문 → PDF 묶음:
- 시계열 차트 4개 (CPI / D7 ROAS / D1 리텐션 / D1 ARPU)
- 본문(Block Kit 14~18 sections):
  - Executive Summary / 핵심 지표
  - **📅 일별 추이 — 월초~오늘** (cohort 성숙 시 row 자동 갱신)
  - 💼 OS × 매체 누적 (캠페인 토큰 기반)
  - 🎯 TYPE × LTVA ROAS forecast
  - 📊 일별 비교 (전일/전전일)
  - 🌏 권역별 누적 / 🛒 매체 × 상품 누적 / 🎨 소재 TOP / 🔻 UA 퍼널
  - 🤖 **AI 요약** (Gemini 2.5 Flash, 어제 권고-이행-결과 추적)
- 외부 공유용 PDF (차트 상단 + 본문, 표는 등폭 폰트 + 회색 박스)

### 4. Google Sheets 자동 적재
- Drive 동기화 폴더 → Apps Script 트리거 → 시트 갱신
- **Daily/Weekly 시트**: 같은 (event_date, channel, campaign, platform) row가
  매일 cohort 성숙된 D7 ROAS로 갱신 → 시점별 스냅샷이 아닌 **최신 라이프타임값**
- **Insights 시트**: anomaly + cross-channel 인사이트를 Adjustments와 같은
  row 누적 포맷(date·source·type·dimension·target·severity·summary·recommendation)
- **Adjustments 시트** (마케터 직접 입력): 어제 권고 이행 / 예산 변경 →
  다음 사이클 AI 인사이트의 컨텍스트로 활용

### 5. AI 인사이트 (Gemini 2.5 Flash)
- 매일 자연어 요약 — 핵심 변동 + 권고 액션
- 최근 N일 snapshot 히스토리 + Adjustments JSON을 컨텍스트로 받아
  "어제 권고 → 오늘 이행 → 결과" 추적
- thinking_budget 분리(2000) + max_tokens 8000 — 응답 잘림 방지

---

## ⚙️ 운영 정책

| 항목 | 값 |
|---|---|
| 사이클 주기 | 2시간 (외부 스케줄러 트리거) |
| Daily 리포트 | 매일 09:00 KST |
| Weekly 리포트 | 매주 월요일 09:00 |
| 4h Digest | 09 / 13 / 17 / 21 KST |
| Quiet hours | 평일 22:00–08:00, 주말 종일 (Warning만 디제스트로 큐) |
| TYPE별 차등 KPI | NU / RT / Pre-NU / Boosting 마스터 ON/OFF + per-TYPE 임계 |
| 회계 조정 (옵션) | 마켓 수수료 / VAT / 대행사 수수료 (per-app toggle) |
| 통화 | USD → KRW 자동 환산 (`APP_CURRENCY` env) |
| 데이터 보관 | Drive JSON 60일 후 archive (월별 폴더), storage/local.db 90일 prune |

---

## 🧰 마케터가 직접 조정 가능한 것 (dashboard)

`http://127.0.0.1:8765/apps/{app_name}` (localhost, 무인증, QA PC 단독)

- TYPE별 마스터 ON/OFF + 알림 임계값
- 매체 채널 추가 / 제외
- 마켓 수수료 / VAT / 대행사 수수료 (per-app)
- Meta Ads 연결 (Graph API 또는 Meta CLI) — 도달/빈도/video 메트릭 추가
- KPI 목표값 (D1/D7/D30 ROAS, CPI)
- UA 퍼널 (레벨 마일스톤 이벤트)
- 즉시 1회 실행 / 스케줄러 등록·해제

---

## 🛣️ 로드맵 / 다음 단계

### 단기
- Google Ads brand_media 어댑터 (도달/노출 점유율) — Meta와 동일 인터페이스
- UA D1/D7 리텐션 알림 룰 (현재는 표시만)
- 퍼널 conversion drop 룰 (단계별 -20% 이상)

### 중기
- YouTube Analytics / TikTok Ads Marketing / Naver SearchAd 어댑터
- 대시보드 다중 사용자 접근 (Basic Auth / Tailscale)

### 장기
- Linux 서버 이전 (Windows Task Scheduler → cron/systemd)
- 모바일 친화 대시보드 (또는 Google Sheets에 더 의존)

---

## 📚 더 자세한 문서

- [ARCHITECTURE.md](ARCHITECTURE.md) — 데이터 플로우, 페이로드 스키마, 모듈 책임
- [MARKETING_BRIEF.md](MARKETING_BRIEF.md) — 룰 카탈로그 + 마케팅팀 협의용
- [JUDGMENT_CRITERIA.md](JUDGMENT_CRITERIA.md) — 각 룰의 수식·임계값 근거
- [CONFIG_GUIDE.md](CONFIG_GUIDE.md) — 운영자가 값 조정하는 가이드
- [RUNBOOK.md](RUNBOOK.md) — 운영 절차 / 장애 대응
- [SHEETS_APPS_SCRIPT.md](SHEETS_APPS_SCRIPT.md) — Google Sheets 셋업
- [CHANGELOG.md](../CHANGELOG.md) — 날짜별 변경 이력

---

*문서 자동 mirror 대상 — public docs repo에 자동 sync (`.github/workflows/sync-docs-public.yml`)*
