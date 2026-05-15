# 다음 단계 (Roadmap)

현재 main 브랜치에 구현 완료된 사항 + 앞으로 진행 필요한 작업들 정리.
업데이트 일자: 2026-05-15

**이력 전체는 [`CHANGELOG.md`](../CHANGELOG.md) 참고.**

---

## ✅ 구현 완료 (현 상태)

### 데이터 수집
- 4축 collector (UA / BR / Creative / Media) — 2시간 사이클
- UA collector: D1/D7 리텐션 자동 부착 (Airbridge retention API)
- UA collector: CPR/CPE 분모 이벤트 동적 fetch (config-driven)
- UA collector: 레벨 마일스톤 퍼널 이벤트 자동 fetch
- Meta Marketing API: facebook.business 캠페인에 reach/frequency/video 완료 enrichment
- Meta Ads CLI 어댑터 (대안 인증 경로)

### TYPE별 최적화 정책
- 🆕 NU: D7/D30 ROAS · CPI Z · PUR · 매출0 (기존)
- 🔁 RT: CPE (딥링크오픈 + 리어트리뷰션 + 신규설치 합산 단가)
- 🚀 Pre-NU: CPR (사전예약/회원가입 단가)
- 📈 Boosting: 설치 볼륨 미달
- 각 TYPE 마스터 ON/OFF + per-TYPE 임계값 (취사선택)

### 매출/비용 회계 조정
- 마켓 수수료 (App Store/Google Play) — toggle + %
- VAT (한국 10%) — toggle + %
- 대행사 수수료 — toggle + %
- 모든 조정은 secrets.yaml에 per-app, 기본값은 비활성

### 리포트
- 4h 디제스트 (09/13/17/21) — Slack #info webhook (텍스트만)
- **일/주간 리포트 — Slack Bot 통합 발송** (2026-05-15 재설계)
  - 짧은 헤더 root → 차트 4개 batch (한 thread reply) → 본문 Block Kit blocks → PDF
  - 각 표가 독립 section이라 코드블록 fence 깨짐 X
  - 차트가 thread reply 하나로 묶여 노출
- 본문 섹션 (위 → 아래 순):
  - Executive Summary (Critical/Warning 카운트, 비용/설치, Media TOP3)
  - 핵심 지표 (CPI, ROAS, LTVA ROAS, D1/D7 리텐션, 등급, 피로도)
  - **📅 일별 추이 — 월초~오늘 (데일리 한정, 최상단)**
  - 💼 OS × 매체 누적 (캠페인 토큰 기반 OS 그룹 + 리텐션 컬럼)
  - 🎯 TYPE × LTV forecast
  - 📊 일별/주차별 비교 (전전일/전일 또는 전전주/전주)
  - 🌏 권역별 누적
  - **🛒 매체 × 상품 누적 (2단계 그룹핑)** ← 2026-05-15 변경
  - 🎨 광고 소재 TYPE × 매체 TOP
  - 📡 Meta 브랜드 지표 (도달/빈도/video) — 설정 시
  - 🔻 UA 퍼널 — 채널별 단계 진행 + 전환율
  - 🤖 AI 요약 (Gemini 2.5 Flash, thinking_budget 분리로 잘림 방지)
- PDF (외부 공유용)
  - 차트 상단(시각) → 본문 텍스트(코드블록은 등폭 폰트 + 회색 박스로 표 느낌)

### 데이터 적재 (Google Sheets)
- Drive sync 폴더에 JSON export (per-app secrets `export.enabled`)
- Apps Script가 Daily/Weekly/Summary/Insights 4탭 자동 갱신
- **cohort 메트릭은 row 갱신** (D7 ROAS 등 시간 지나며 성숙된 값으로 overwrite)
- Adjustments 탭(마케터 입력) → `{app}-actions.json` → 다음 사이클 AI 컨텍스트

### 대시보드 (마케터 자율 운영)
- localhost:8765, 무인증 (QA PC 단독)
- per-app KPI/룰 overlay 편집 (한글 라벨, 단위 칩, 도움말)
- 기본/고급 tier 토글
- TYPE별 마스터 ON/OFF + 알림 임계값 편집
- 🔐 앱 연결 정보 카드 (토큰/웹훅/통화/수수료/Meta)
- 연결 테스트 (Airbridge + Slack 3채널)
- ⏰ Windows 작업 스케줄러 자동 등록/해제/즉시 실행
- 변경 이력 audit log

### 인프라
- Per-app config overlay (deep merge)
- Per-app secrets.yaml (gitignored)
- AI-agnostic (LLM 의존성 0, 어떤 외부 AI든 결과 분석 가능)

---

## 🟡 진행 필요 / 검토 중

### 사용자 입력 대기

**1. Meta 연결 활성화**
- 마케터가 Meta Business Suite에서 토큰 발급 OR `meta` CLI 설치
- 대시보드 🔐 카드에 Ad Account ID + (Token 또는 cli 선택) 입력
- 활성화 시 자동으로 reach/frequency/video 리포트에 포함됨

**2. CPR 활성화 (Pre-NU 활성화 시)**
- 사전예약/회원가입 추적 이벤트의 Airbridge 메트릭 키 확인
- 대시보드에서 `ua.cpr.event_metric`에 입력
- Pre-NU TYPE의 `enabled: true`로 마스터 토글

**3. CPE 활성화 (RT)**
- `ua.cpe.event_metrics` 에 3개 키 입력
- 예: `app_re_install, app_re_engagement, app_installs`
- 마케터가 Airbridge에서 실제 메트릭 키 확인 필요

**4. 매출/비용 조정 적용 결정**
- 마켓 수수료 (보통 30%) — 적용할지
- VAT (10%) — 적용할지
- 대행사 수수료 — 사용 중인 캠페인이 있다면 %
- 토글 ON 후 % 입력하면 다음 사이클부터 ROAS 등 모든 계산에 자동 적용

---

## 🔴 신규 작업 후보 (우선순위 순)

### 단기 (1~2주)

**1. Google Ads brand_media 어댑터** (1~2일)
- `mcp_client/brand_media/google_ads.py` 추가
- 도달, 노출 점유율, video views, 평균 시청 시간
- OAuth refresh token + Customer ID 필요
- 코드 패턴: Meta 어댑터와 동일 인터페이스 (MetaCampaignMetrics와 같은 dataclass)

**2. UA D1/D7 리텐션 알림 룰 추가** (0.5일)
- `kpi_by_type.*.alert_d1_retention_warning` 추가
- 리텐션이 평균 대비 떨어지면 Warning
- 현재는 리포트에만 노출, 알림은 미구현

**3. anomaly_detector — 퍼널 conversion drop 룰** (1일)
- 단계별 conversion rate가 평소 대비 -20% 이상 떨어지면 Warning
- 채널별 baseline 누적 후 비교

**4. Audit log per-user identity** (0.5일)
- 현재 IP 기록 → 추후 사용자 이름 기록 (다중 사용자 접근 시 필요)
- 지금은 QA PC 단독이라 시급도 낮음

### 중기 (1개월)

**5. YouTube Analytics API 어댑터** (2일)
- watch time, view rate, audience retention
- Google Workspace OAuth 활용 가능

**6. TikTok Ads Marketing API 어댑터** (2일)
- 도달, 빈도, video views, 평균 시청 시간
- Business Center 권한 + 앱 등록

**7. 대시보드 다중 사용자 접근** (1~2일)
- Basic Auth 또는 Tailscale 도입
- 결정: 사내망 / 외부망 / 인증 정책

**8. Naver SearchAd API 어댑터** (2일)
- 검색량, CTR, 노출 점유율 (한국 검색 brand)

### 장기 (서버 인프라 결정 후)

**9. Linux 서버 이전** (3~5일)
- Windows 작업 스케줄러 → Linux cron / systemd timer
- `dashboard/services/scheduler.py` 다중 OS 분기
- DASHBOARD_HOST=0.0.0.0 + Basic Auth 또는 OAuth
- 백업 + HA 구성 (선택)

**10. Google Workspace OAuth (com2us.com 도메인 제한)** (1일)
- 다중 사용자 환경에서 인증
- audit log per-user identity와 함께

**11. 모바일 친화 대시보드** (1주)
- 또는 Google Sheets 연동
- 마케터가 모바일로 KPI 조정

### 선택 / 나중에

**12. anomaly_detector — Creative 룰 TYPE 필터링** (0.5일)
- 부모 캠페인 TYPE 상속해서 Boosting/Pre-NU의 소재 피로도 알림 제외

**13. Media — 매체별 등급 기준 차등** (1일)
- 매체마다 typical 성능 다름 (naver 60% vs moloco 120%)
- `media.efficiency_grade.by_channel.{channel}.a_min` 등

**14. AI 요약 섹션 (LLM 통합)** (1일)
- 리포트에 자연어 인사이트 요약
- OpenAI/Anthropic/Gemini 어디든 plug-in 가능 (AI-agnostic 구조 활용)

**15. 백업 자동화** (0.5일)
- 매월 1일 raw export → S3/GCS

---

## 📦 GitHub repo 상태

- 브랜치: `main`
- 회귀 테스트: **754 passing** (4 pre-existing failures 무관)
- 운영 영향: 0 (Slack Bot 발송 재설계는 일/주간만, digest/monthly는 기존 webhook 유지)

## 📂 이관 시 필수 파일

```
.env                                   ← Airbridge 토큰, Slack webhook, DRY_RUN
config/apps/<each_app>/secrets.yaml    ← 앱별 secret (gitignored)
```

git clone + pip install + 위 2개 복사하면 새 PC에서 운영 가능.
Meta CLI 사용 시 `meta login` 1회 추가.

## 🔗 관련 문서

- [ARCHITECTURE.md](ARCHITECTURE.md) — 시스템 구조
- [CONFIG_GUIDE.md](CONFIG_GUIDE.md) — 설정값 위치 가이드
- [THRESHOLDS.md](THRESHOLDS.md) — 알림 룰 카탈로그
- [MARKETING_BRIEF.md](MARKETING_BRIEF.md) — 마케팅팀 협의용
- [RUNBOOK.md](RUNBOOK.md) — 운영 절차
- [SETUP.md](SETUP.md) — 초기 셋업
