# 설정 가이드 — "값 어디서 바꿔?"

> 운영자가 조정할 값은 **`config/`의 yaml 4개** + **`.env` 1개**, 끝. 코드 수정 불필요.
>
> 변경 후 다음 사이클(2시간 이내)에 자동 반영. 재배포 불필요.

---

## 🎯 한눈에 — 무엇을 어디서 바꾸나

| 조정하고 싶은 것 | 파일 | 섹션 |
|---|---|---|
| **알림 임계값** (D7 ROAS < 5%, CPI 등) | `config/rules.yaml` | `ua.*`, `br.*`, `creative.*`, `media.*` |
| **소재 피로도** 분류 기준 (-0.30 / -0.15) | `config/rules.yaml` | `creative.fatigue_classification` |
| **매체 등급 A/B/C/D** 컷오프 | `config/rules.yaml` | `media.efficiency_grade` |
| **Trend Promote 규칙** (3 사이클 + 20%) | `config/rules.yaml` | `trend.promote_to_critical` |
| **Slack dedup 시간** + **Quiet hours** | `config/rules.yaml` | `dispatch.*` |
| **분석 기간** (7일 / 30일 baseline) | `config/rules.yaml` | `windows.*` |
| **SAN 만료 기준** (D-150 / D-180) | `config/rules.yaml` | `san.*` |
| **KPI 목표값** (D1 14%, D7 28% 등) | `config/kpi.yaml` | 전체 |
| **TYPE별 차등 KPI** (RT는 빠른 회수) | `config/kpi.yaml` | `kpi_by_type.*` |
| **캠페인 명명 규약** | `config/campaign_types.yaml` | 전체 |
| **LTV multiplier** (D7→D180 4.0x 등) | `config/ltv.yaml` | 전체 |
| **앱 / 토큰 / Slack webhook URL** | `.env` 또는 대시보드 🔐 카드 | — |
| **환율** (USD → KRW) | `.env` 또는 대시보드 🔐 카드 | `USD_TO_KRW_RATE` |
| **사이클 주기** + 디제스트 시각 | `.env` | `COLLECTION_INTERVAL_HOURS`, `DIGEST_TIMES` |
| **마켓 수수료 / VAT / 대행사 수수료** (2026-05~) | 대시보드 🔐 카드 | `revenue.*`, `cost.*` (per-app secrets.yaml) |
| **Meta brand metrics 연결** (도달/빈도/video) | 대시보드 🔐 카드 | `brand_media.meta.*` (per-app secrets.yaml) |
| **TYPE별 마스터 ON/OFF + 알림 임계값** | 대시보드 KPI 섹션 | `config/apps/{app}/kpi.yaml` overlay |
| **UA 퍼널 (레벨 마일스톤)** | 대시보드 UA 알림 섹션 | `config/apps/{app}/rules.yaml` overlay (`ua.funnel.*`) |
| **CPR (Pre-NU)** | 대시보드 UA 알림 섹션 | `ua.cpr.event_metric` |
| **CPE (RT)** | 대시보드 UA 알림 섹션 | `ua.cpe.event_metrics` |
| **Drive 동기화 폴더로 JSON export** (2026-05~) | 대시보드 🔐 카드 | `export.enabled` + `export.output_dir` (per-app secrets.yaml) |
| **Slack Bot 통합 발송** (텍스트 + 차트 + PDF 한 스레드) | `.env` | `SLACK_BOT_TOKEN`, `SLACK_BOT_CHANNEL` |
| **Gemini AI 인사이트** (자연어 요약) | `.env` | `GEMINI_ENABLED`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `GEMINI_MAX_TOKENS`, `GEMINI_THINKING_BUDGET` |

## 🪜 Per-app overlay 구조 (2026-05~)

신규 타이틀 추가/조정은 대시보드 또는 yaml overlay로 처리. 코드 변경 없음.

```
config/
├── kpi.yaml             ← 기본 KPI (모든 앱 공통 default)
├── rules.yaml           ← 기본 알림 룰
└── apps/
    └── {app_name}/
        ├── kpi.yaml     ← 해당 앱의 차이값만 (deep merge)
        ├── rules.yaml   ← 해당 앱의 룰 override (예: funnel 이벤트 키)
        └── secrets.yaml ← 토큰/웹훅/수수료 (gitignored)
```

CLI 확인:
```bash
./venv/Scripts/python scripts/show_config.py {app_name} --diff
```

---

## 📄 파일별 상세

### 1) `config/rules.yaml` — 메인 알림/분석 룰

**가장 자주 만지게 되는 파일.** 모든 임계값과 윈도우.

자주 조정하는 값:
```yaml
ua:
  d7_roas:
    critical_threshold: 5         # ⭐ "D7 ROAS X% 미만이면 Critical"
    critical_cost_min: 100000     # ⭐ "비용 X 이상일 때만"
  d30_roas:
    critical_threshold: 20
    critical_cost_min: 100000
  noise_cost_floor: 1000          # 이 비용 미만 row는 분석 제외

creative:
  fatigue_alert:
    critical: -0.5                # ⭐ "피로도 X 미만이면 Critical"
    warning_upper_bound: -0.3
    warning_imp_min: 50000

media:
  efficiency_grade:
    a_min: 100                    # ⭐ "D180 ROAS X% 이상 → A"
    b_min: 50
    c_min: 20

trend:
  promote_to_critical:
    streak_cycles: 3              # ⭐ "N 사이클 연속 악화"
    cumulative_pct: 20            # ⭐ "AND 누적 X% 변동"

dispatch:
  dedup_hours:
    warning: 6                    # 같은 Warning 6h 내 재발송 안 함
    info: 6
  quiet_hours:
    weekday_start: "22:00"        # ⭐ 야간 시작
    weekday_end: "08:00"          # ⭐ 야간 끝
    weekend_all_quiet: true       # 주말은 종일 quiet

windows:
  lookback_days: 7                # 분석 기간
  baseline_lookback_days: 30
```

전체 키 목록은 파일 자체에 주석으로 정리.

### 2) `config/kpi.yaml` — KPI 목표값

```yaml
kpi:                              # 기본 (TYPE 차등 없을 때)
  d1_roas_target: 14
  d7_roas_target: 28
  d30_roas_target: 60
  d180_forecast_target: 100       # 손익분기
  cpi_max: 3000

kpi_by_type:                      # TYPE별 차등
  RT:
    d7_roas_target: 50            # 빠른 회수 기대
  Pre-NU:
    d7_roas_target: 18            # 학습 기간 완화
```

리포트의 ✅/🟡/🔴 비교 기준. 분기별로 갱신 권장.

### 3) `config/campaign_types.yaml` — 캠페인 명명 규약

```yaml
parser:
  strategy: token_before_platform
  platform_tokens: ["AD", "iOS"]   # AD/iOS 직전 토큰을 TYPE으로 추출

known_types:                       # 새 TYPE 등장 시 경고용
  - NU
  - Pre-NU
  - RT
  - Boosting
  - Organic
  - Non-UA
```

명명 규약 변경 시만 손댐 (예: 새로 `Affiliate` 도입).

### 4) `config/ltv.yaml` — LTV 환산 배수

```yaml
fallback:
  game:                           # 카테고리 기본값 (게임)
    d180_to_d7: 4.0
    d180_to_d30: 2.5

channel_overrides:                # 채널별 override
  google.adwords:
    d180_to_d7: 4.27              # 운영 데이터 기반 추정
```

운영 6개월~ 데이터 누적 후 매체사 가이드/실측 기반 갱신.

### 5) `.env` — 환경/시크릿

```bash
# 앱 / 토큰
AIRBRIDGE_APP_NAME=relicheros
AIRBRIDGE_API_TOKEN=...

# Slack
SLACK_WEBHOOK_CRITICAL=...
SLACK_WEBHOOK_WARNING=...
SLACK_WEBHOOK_INFO=...

# 통화 / 환율
APP_CURRENCY=USD
USD_TO_KRW_RATE=1500

# 스케줄
COLLECTION_INTERVAL_HOURS=2       # 사이클 주기
DAILY_REPORT_TIME=09:00           # 일간 리포트
WEEKLY_REPORT_DAY=Monday          # 주간 리포트
DIGEST_TIMES=09:00,13:00,17:00,21:00  # 4h 디제스트

# 운영 모드
DRY_RUN=false                     # true면 콘솔 미리보기만

# Slack Bot 통합 발송 (일/주간 리포트, 2026-05-15~)
SLACK_BOT_TOKEN=xoxb-...          # 봇이 채널에 invited 되어 있어야 함
SLACK_BOT_CHANNEL=C0XXXXXX        # 채널 ID (UI에서 우클릭 → Copy link로 추출)

# Gemini AI 인사이트 (선택)
GEMINI_ENABLED=true
GEMINI_API_KEY=AIzaSy...
GEMINI_MODEL=gemini-2.5-flash      # 기본
GEMINI_MAX_TOKENS=8000             # 응답 총 토큰 (thinking + 출력 합산)
GEMINI_THINKING_BUDGET=2000        # thinking 전용 한도 (잘림 방지용 분리)
```

`per-app secrets.yaml` 추가 항목:
```yaml
export:
  enabled: true
  output_dir: G:/내 드라이브/Airbridge/exports   # Drive 데스크톱 sync 폴더
```

`.env`는 **호스트별로 다름** (운영/스테이징). git에 올라가지 않음.

---

## 🔄 변경 절차

### 일반적인 임계값 조정 (예: D7 ROAS 임계 5% → 8%)

```bash
# 1. config/rules.yaml 수정
ua:
  d7_roas:
    critical_threshold: 8    # 5 → 8

# 2. (선택) 회귀 스냅샷 갱신 — 어떤 알림이 영향받는지 확인
./venv/Scripts/python -m pytest tests/regression --snapshot-update
git diff tests/regression/__snapshots__/

# 3. commit + push
git add config/rules.yaml tests/regression/
git commit -m "tune: raise D7 ROAS critical threshold 5% → 8%"
git push
```

다음 사이클부터 자동 반영. 호스트 재시작 불필요.

### 긴급 음소거 (모든 알림 일시 중지)

```bash
# .env 수정
DRY_RUN=true
```

→ 다음 사이클부터 Slack 발송 안 됨, 콘솔 미리보기만.

### 새 KPI 시즌 적용 (분기마다)

```bash
# config/kpi.yaml 수정 — D7 ROAS 목표 28 → 30
git commit -m "kpi: raise D7 target 28% → 30% for Q2 2026"
```

---

## ❓ 자주 묻는 질문

### Q. **rules.yaml과 thresholds.yaml의 차이?**
A. **`rules.yaml`이 진짜 동작하는 파일**. `thresholds.yaml`은 옛 문서용 (legacy, dead config).

### Q. **yaml 수정했는데 안 바뀌어요**
A. 다음 사이클까지 기다리세요 (최대 2시간). 즉시 확인하려면:
```bash
./venv/Scripts/python scripts/run_once.py --agent full
```

### Q. **yaml 잘못 수정해서 시스템이 멈췄어요**
A. yaml 파싱 에러 시 시스템이 기본값으로 fallback (`agents/utils/rules.py`의 `default` 인자). 즉, **빈 yaml 또는 잘못된 yaml = 기존 하드코딩 동작**. 안전.

### Q. **변경 이력은 어디서 봐?**
A. `git log config/rules.yaml` — 누가 언제 무엇을 바꿨는지 모두 기록.

### Q. **TYPE 분류가 잘못 나옴**
A. `config/campaign_types.yaml`의 `platform_tokens` 확인. 캠페인명에 `_AOS`나 `_Android` 같은 다른 표기 쓰면 추가:
```yaml
platform_tokens: ["AD", "iOS", "AOS", "Android"]
```

### Q. **새 TYPE이 자동 인식 안 돼요**
A. 인식은 자동 (`_AD/_iOS` 직전 토큰). 다만 `known_types`에 추가하면 운영 로그 깔끔해짐:
```yaml
known_types:
  - NU
  - Pre-NU
  - RT
  - ...
  - Affiliate    # 추가
```

---

## 📚 더 자세히

- [JUDGMENT_CRITERIA.md](JUDGMENT_CRITERIA.md) — 각 룰의 수식·근거·협의 포인트 (마케팅 협의용)
- [MARKETING_BRIEF.md](MARKETING_BRIEF.md) — 마케팅 담당자용 한 장 브리프
- [THRESHOLDS.md](THRESHOLDS.md) — 룰 카탈로그 + 튜닝 절차
- [SETUP.md](SETUP.md) — 초기 설정
- [RUNBOOK.md](RUNBOOK.md) — 운영/장애 대응
