# Airbridge 모니터링 시스템 — 마케팅 담당자 협의용

> **TL;DR** — 2시간 주기로 Airbridge 데이터를 자동 수집해 4가지 관점(UA / BR / Creative / Media)으로 분석하고, 임계값을 넘으면 Slack 채널 3개로 자동 알림하는 시스템. 운영 전환 전 임계값과 채널 운영 방침에 대한 마케터 측 의견 부탁드립니다.
>
> **2026-05 업데이트**: 4h 디제스트, TYPE 분류(NU/RT/Pre-NU/Boosting/Organic/Non-UA), LTV forecast(D7→D180), KPI 자동 비교 기능이 추가되었습니다.

---

## 1. 어떻게 동작하나요

```
매 2시간마다
   ↓
Airbridge에서 4개 관점 데이터 수집
   ↓
임계값 룰 + 추세 + 매체 간 비교 자동 분석
   ↓
이상 발견 → 심각도(Critical / Warning / Info)로 분류
   ↓
심각도별 별도 Slack 채널로 발송
   ↓
매일 09:00 / 매주 월요일 09:00 / 매월 1일 09:00 — 정기 리포트
```

운영 시작하면 **마케터가 별도 화면을 매일 보지 않아도** 이상 신호가 자동으로 Slack에 도착합니다.

---

## 2. 4가지 분석 관점

| 축 | 분석 대상 | 핵심 메트릭 | 사용 매체 |
|---|---|---|---|
| **UA** (퍼포먼스) | 직접 반응형 광고 | CPI · CVR · D1/D7/D30 ROAS · PUR(결제율) | facebook.business, google.adwords, tiktok, apple.searchads, moloco, appier |
| **BR** (브랜딩) | 노출 중심 광고 | Reach · CPM · 어시스트 | youtube_ads, google_display, trade_desk |
| **Creative** | 광고 소재 단위 | CTR · 피로도(전주 대비) · 수명 | (모든 매체의 ad_creative_id) |
| **Media** | 매체 종합 평가 | Cost share · ROAS · 효율 등급 A~D | 위 모든 매체 통합 |

### 노이즈 필터 (분석 제외 기준)
- UA: 비용 < ₩1,000 인 row는 분석 제외 (테스트성 / 잔여 spend 무시)
- Creative: 노출 < 10,000 소재는 피로도 분석 제외 (표본 부족)
- 데스크톱 매출은 별도 트래킹 (`desktop_bonus_revenue`)

---

## 3. 알림 발생 룰 — 핵심 협의 포인트 ⭐

> 모든 임계값은 **단위 무관 숫자 비교**입니다. 시스템이 USD → KRW 환산(1500원/USD)을 자동으로 처리하므로, 아래 임계값은 **KRW 기준**으로 해석하시면 됩니다.

### 🔴 Critical — 즉시 대응 필요 (실시간 알림)

| ID | 룰 | 트리거 조건 | 권고 조치 |
|---|---|---|---|
| C-1 | **CPI 급등** | 30일 평균 대비 Z-score > 2.0 | 입찰/타겟팅 점검 |
| C-2 | **D7 ROAS 부진** | D7 ROAS < 5% **AND** 비용 > ₩100,000 | 캠페인 OFF 검토 |
| C-3 | **D30 ROAS 실패** | D30 ROAS < 20% **AND** 비용 > ₩100,000 | 매체 효율 재평가 |
| C-4 | **전 OS 매출 0** | 매출 = 0 **AND** 비용 > ₩20,000 | 트래킹 장애 의심 |
| C-5 | **소재 피로도 High** | Fatigue Score < -0.5 (전주 대비 50% 이상 CTR 하락) | 소재 OFF 검토 |
| ~~C-6~~ | ~~**Grade D 매체**~~ | _2026-05-15 제거_ — 등급(A/B/C/D) 폐지, 매체 간 상대 ranking으로 대체 | — |

### 🟡 Warning — 모니터링 권장 (Working hour만)

| ID | 룰 | 트리거 조건 | 권고 조치 |
|---|---|---|---|
| W-1 | **CPI 변동** | Z-score 1.5 ~ 2.0 (Critical 직전 단계) | CPI 변동 폭 모니터링 |
| W-2 | **PUR 저조** | PUR < 1% **AND** 설치 > 5,000 | 결제 전환/스토어 점검 |
| ~~W-3~~ | ~~**Retention 저하**~~ | _2026-05-15 제거_ — BR axis는 retention 측정 제외 (UA만 유지) | — |
| W-4 | **소재 피로도 Medium** | Fatigue Score -0.3 ~ -0.5 **AND** 노출 > 50,000 | 소재 교체 준비 |
| W-5 | **iOS 매출 0** | iOS 플랫폼 + 매출=0 + 비용 > ₩10,000 | SKAN 점검 |
| ~~W-6~~ | ~~**단일 매체 의존**~~ | _2026-05-15 제거_ — 등급 의존 룰 폐지 (comparator의 효율 ranking으로 대체) | — |
| W-7 | **어트리뷰션 누락** | 미할당 비용 비율 > 20% | 트래킹 점검 |
| W-8 | **SAN 만료 임박** | 데이터 보관 D-150 ~ D-180 | 매체사 콘솔 확인 |
| W-9 | **SAN 만료** | 데이터 보관 D-180 초과 | 매체사 콘솔에서 직접 확인 |

### ℹ️ Info — 참고 (정기 리포트와 함께 묶음)

| ID | 룰 | 의미 |
|---|---|---|
| I-1 | **CPI 표본 부족** | 베이스라인 < 30 사이클, 변동폭만 표시 (참고용) |
| I-2 | **매체 간 효율 격차** | 최고/최저 매체 D180 ROAS 1.5배 이상 차이 → 예산 재배분 신호 |

---

## 4. Slack 채널 운영 방침

| 채널 | 받는 알림 | 재발송 정책 |
|---|---|---|
| `#r팀-airbridge-mcp-critical` | Critical만 | 같은 이슈는 1시간 내 재발송 안 됨 |
| `#r팀-airbridge-mcp-warning` | Warning만 | 6시간 내 dedup. **야간(22:00~08:00)/주말은 자동 디제스트** |
| `#r팀-airbridge-mcp-info` | Info + 일/주/월간 리포트 | 6시간 dedup |

### Quiet Hours
- **평일 22:00 ~ 08:00, 주말 종일** — Warning은 알림 안 옴 (디제스트 큐로 보관 → 다음 working hour 첫 사이클에 일괄 전송)
- **Critical은 24/7 즉시 발송** (시스템 장애 / 매출 0 / D7 ROAS 부진 등은 시간 무관)

### Promote-to-Critical (자동 격상)
- 같은 (매체, 캠페인, 메트릭) 이상이 **3 사이클(=6시간) 연속 악화** + **누적 변화율 > 20%** 면 Warning이 자동으로 Critical로 격상되어 #critical 채널로 갑니다 — 만성 악화를 놓치지 않게.

---

## 4-A. 4h Digest — 매일 4회 짧은 KPI 스냅샷 (#info 채널)

```
🕐 4h Digest — relicheros · 2026-05-08 13:00

🔥 4h 핵심
• 비용 ₩X · 설치 X · CPI ₩X
• 신규 알림: Critical 0 · Warning 1 · Info 3

📊 KPI 대비
• D1 ROAS: 목표 14% / 현재 6.8%   🔴
• D7 ROAS: 목표 28% / 현재 11.9%  🟡
• CPI: 목표 ≤₩3,000 / 현재 ₩2,420  ✅

🚨 직전 사이클 신규 알림
• 🟡 Media/Cost_Concentration — channel=google.adwords
• ℹ️ UA/CPI — campaign=...
```

- **시각**: 09:00 / 13:00 / 17:00 / 21:00 KST (1일 4회)
- **목적**: 운영 진행 중 흐름 인지 (Daily 09:00은 "어제 정리", 13/17/21은 "오늘 진행 체크")
- **길이**: 짧게 (~10줄). KPI 대비 + 신규 알림만

## 4-B. TYPE 분류 (캠페인 명명 규약 기반)

캠페인명을 6가지 TYPE으로 자동 분류 → 리포트의 TYPE 표에 노출.

| TYPE | 의미 | 캠페인명 예시 |
|---|---|---|
| **NU** | New User 획득 | `HQ_HQ_PH_GA_NU_AD_ACA-PU_260430` |
| **Pre-NU** | Pre-launch / 학습 단계 | `HQ_Pre-NU_AD_KR_260501` |
| **RT** | Retargeting | `HQ_RT_iOS_LookalikeNU_260420` |
| **Boosting** | 차트 부스팅 | `Boosting_iOS_KR_2026Q2` |
| **Organic** | 자연 트래픽 (캠페인명 없음) | (빈값) |
| **Non-UA** | 명명 규약 외 | `Influencer_KR_NewLaunch_260315` |

분류 규칙: 캠페인명에서 `_AD` 또는 `_iOS` 토큰 직전 토큰을 TYPE으로 사용. 운영팀 명명 규약 변경 시 `config/campaign_types.yaml`만 수정.

## 4-C. LTV Forecast (D180 ROAS 예측)

D7 ROAS만 봐서는 "미래에 얼마나 회수될지" 모름 → 채널별 historical multiplier 사용해 D180 ROAS 예측.

```
현재 D7 ROAS 11.9% × historical multiplier 4.27x = Forecast D180 ROAS ~51%
→ Payback 추정: 약 355일
```

데이터 누적 단계별로 정확도 향상:
- Stage 0 (D7만): ±30%
- Stage 1 (+D30): ±20%
- Stage 2 (+D60): ±15%
- Stage 3 (+D90): ±10%

알림 메시지에 함께 표시 — "현재 D7 부진하지만 D180 예측은 양호" 같이 **장기 LTV 관점 판단** 가능.

## 4-D. KPI 자동 비교 (✅/🟡/🔴)

`config/kpi.yaml`에 KPI 목표값 정의 → 4h 디제스트와 일별 리포트에 ✅/🟡/🔴로 표시.

```yaml
kpi:
  d1_roas_target: 14
  d7_roas_target: 28
  d30_roas_target: 60
  cpi_max: 3000

kpi_by_type:                  # TYPE별 차등
  RT:                         # 빠른 회수 기대
    d7_roas_target: 50
  Pre-NU:                     # 학습 기간 완화
    d7_roas_target: 18
```

⭐ **운영팀과 분기별 KPI 합의가 핵심**. 위 값은 보수적 추정 — 실 운영 KPI로 조정 필요.

## 5. 정기 리포트 (#info 채널)

| 종류 | 발송 시각 | 기간 | 포함 내용 |
|---|---|---|---|
| **Daily** | 매일 09:00 KST | 직전 1일 | Critical/Warning 카운트, UA 총비용/설치, Media TOP 3, 핵심 지표(CPI/ROAS, 등급별 매체 수) |
| **Weekly** | 매주 월요일 09:00 | 직전 7일 | + Cross-Channel Insights (예산 효율 분포, 매체 간 ROAS 격차, 소재 수명, OS 격차, 예산 재배분 시뮬) |
| **Monthly** | 매월 1일 09:00 | 직전 월 전체 | + 월간 종합 비교 |

리포트 메시지 형태 (예시):
```
📊 Daily Report — relicheros (2026-05-06 ~ 2026-05-07)

Executive Summary
• Critical 0 · Warning 1 · Info 3
• UA 비용 ₩14,909,000 · 설치 6,162
• Media TOP3: google.adwords

핵심 지표
• CPI: ₩2,420
• ROAS: 17.0%
• Media 채널 수: 7 (TOP3: moloco · appier · facebook.business)
• High 피로도 소재: 0

TOP 3 이슈 (Critical)
없음

📎 Raw CSV: <다운로드>
```

---

## 6. 알림이 안 오면 어떻게 되나요 (False Negative 안전장치)

만약 시스템 자체가 죽거나 데이터 수집이 끊기면:
- 별도 **Heartbeat** 모니터가 1시간마다 체크 (예정 — 운영 등록 시점)
- 마지막 사이클이 6시간 이상 끊기면 → **시스템 장애 알림**이 #critical 채널로 별도 발송

즉, "오늘 알림이 너무 조용하다 → 시스템이 죽은 거 아닌가?"를 자동 감지합니다.

---

## 7. 현재 한계 (운영 전 알아두세요)

| 항목 | 상태 | 영향 |
|---|---|---|
| **VTR (영상 시청률)** | 미수집 | Airbridge가 view_completes 메트릭 미제공. Meta CLI 직접 통합 시 추가 가능 (별도 작업) |
| **대시보드 UI** | Slack 채널이 대시보드 역할 | 별도 웹 화면 없음. 데이터 직접 조회 필요 시 SQLite 쿼리 또는 Airbridge 콘솔 |
| **이메일 발송** | 비활성 | Slack으로 대체. 이메일 필요 시 별도 SMTP 설정 |
| **임계값 운영자 셀프 변경** | 불가 | 코드 수정 + 배포 필요 (yaml은 현재 문서용). 추후 yaml-driven으로 개선 예정 |
| **신규 매체 자동 분류** | 불가 | UA/BR 채널 리스트가 코드 하드코딩. 신규 매체 도입 시 엔지니어와 협의 |

---

## 8. 마케터 측 협의 사항 ⭐

운영 시작 전 결정/조율 필요한 항목:

### A. 임계값 적정성 검토
위 룰의 임계값들이 우리 게임 / KPI 기준에 맞는지:
- D7 ROAS 5% / D30 ROAS 20% — 이 수준이 "off 검토" 트리거로 적절한지?
- 비용 임계값 ₩100,000 — 너무 낮거나 높지 않은지? (소규모 캠페인이 무차별 발화하지 않도록)
- 소재 피로도 -0.5 (50% CTR 하락) — 실제 운영 감각과 일치하는지?

> **운영 첫 1주 데이터 기반으로 같이 튜닝합시다.** 너무 시끄럽거나 너무 조용하면 즉시 조정.

### B. 알림 채널 멤버십
- 각 채널에 누가 들어가야 하는지 (운영자 / 매니저 / 외부 협력사)
- 멘션 정책 — Critical 발생 시 `@channel`로 모두 깨울지, 특정 담당자만 멘션할지

### C. Quiet Hours / 운영 시간
- 평일 22:00 ~ 08:00 / 주말 디제스트 — 우리 팀 운영 패턴에 맞는지?
- 글로벌 권역 매체(예: appier 등 SEA)가 한국 야간 시간에 폭증하는 패턴이 있다면 Quiet Hours 조정 필요할 수도

### D. 정기 리포트 시각
- 09:00 KST가 적절한지? 출근 직전(08:30) 또는 회의 직전(10:30) 등 다른 시각 선호 있나?
- 일/주/월 리포트의 수신자 범위 (마케터만? 매니지먼트 포함?)

### E. 룰 추가/제거 요청
- "이런 알림도 있으면 좋겠다" 아이디어
- "이건 굳이 알림 필요 없다" 제외 요청
- 매체사별 / 캠페인별 차등 임계값이 필요한지

### F. KPI 목표값 (`config/kpi.yaml`) ⭐ 신규
- D1/D7/D30 ROAS 목표가 우리 KPI와 일치하는지
- TYPE별 차등 (RT는 빠른 회수, Pre-NU는 학습 완화)이 적절한지
- 분기별 목표 갱신 주기

### G. LTV Multiplier (`config/ltv.yaml`) ⭐ 신규
- 카테고리 기본값(게임 4.0x) 정확성 검토
- 채널별 override가 필요한 매체 — 운영 데이터 기반 입력
- 신작 (D180 미완성) fallback 방식

### H. 4h Digest 운영 ⭐ 신규
- 시각 09/13/17/21 KST 적절? (3회 / 6회로 변경?)
- Quiet hours에 디제스트 발송 여부 (현재는 그대로 발송)

### F. 운영 사고 대응 프로토콜
- Critical 알림 받으면 **누가 가장 먼저** 확인 / 대응할지 (1차 트리아지)
- "임시 음소거"가 필요한 상황 (대규모 신작 런칭 등) — 사전 알림 받을지

---

## 9. 시스템 정보 (참고용)

- **운영 환경**: Windows Task Scheduler / cron 으로 매 2시간 실행
- **현재 모니터링 앱**: `relicheros` (Pepp Heroes: Relic Quest) — 추가 앱은 별도 환경 분리 필요
- **데이터 보관**: SQLite로 90일 (이후 자동 삭제 권장)
- **테스트 커버리지**: 558개 자동 테스트, 97.7%
- **문서**: 
  - [README](../README.md), [SETUP](SETUP.md), [ARCHITECTURE](ARCHITECTURE.md), [RUNBOOK](RUNBOOK.md), [THRESHOLDS](THRESHOLDS.md) — 엔지니어용
  - 본 문서 — 마케터용

---

## 다음 단계

1. **본 문서 검토** → 위 8개 협의사항에 대한 의견 정리
2. **운영 시작 미팅** → 임계값/채널/시각 합의
3. **DRY_RUN=true 상태로 1주일 soak** → 실제 알림 발생 패턴 모니터링
4. **임계값 1차 튜닝** → False positive/negative 비율 보고 조정
5. **정식 운영 시작** (DRY_RUN=false 전환)

질문이나 코멘트는 R팀 개발 담당자(`mwlee@com2us.com`)에게 직접 또는 본 repo의 PR/Issue로.
