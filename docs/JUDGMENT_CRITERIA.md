# 판단 기준 상세 가이드

> 시스템이 **무엇을, 어떤 수식으로, 어떤 임계값으로** 판단하는지 모두 풀어쓴 문서. 마케팅팀과 임계값/룰을 협의할 때 이 문서를 기준으로 토론하시면 됩니다. 모든 수식은 실제 코드(`agents/analyzers/anomaly_detector.py` 등)와 1:1 일치합니다.
>
> **단위 안내**: 모든 비용/매출 임계값은 **KRW 기준**입니다. USD 앱은 시스템이 자동으로 1500원/USD로 환산해서 비교합니다. (§9 통화 환산 참고)
>
> **새 기능 (2026-05)**: §13 TYPE 분류, §14 LTV forecast, §15 KPI 비교, §16 4h 디제스트가 추가되었습니다.

---

## 0. 기본 데이터 흐름

| 단계 | 산출물 | 어디서 |
|---|---|---|
| Airbridge 원본 | cost, installs, paying_users, app_revenue, custom_revenue_*, impressions, clicks | Airbridge API |
| Collector 변환 | KRW 정규화 + 파생 메트릭 (CPI/CTR/CVR/PUR/ROAS) | `agents/collectors/*.py` |
| Anomaly 룰 적용 | 임계값 통과한 row만 알림 후보로 | `agents/analyzers/anomaly_detector.py` |
| Trend 분석 | 사이클 누적 추세 | `agents/analyzers/trend_analyzer.py` |
| Comparator | 매체 간 상대 비교 → 인사이트 | `agents/analyzers/comparator.py` |

---

## 1. ROAS (Return on Ad Spend) 판단 ⭐

### 1.1 ROAS 산정 공식

```
ROAS(D-N) = (D-N 누적 매출 / 비용) × 100   # 단위: %
```

| 메트릭 | 의미 | Airbridge 메트릭 키 |
|---|---|---|
| `d1_roas` | 설치 후 1일 내 누적 매출 / 광고비 | `custom_revenue_cpws5j` |
| `d7_roas` | 설치 후 7일 내 누적 매출 / 광고비 | `custom_revenue_qhbda9` |
| `d30_roas` | 설치 후 30일 내 누적 매출 / 광고비 | `custom_revenue_4l2ut4` |
| `d180_roas` | 설치 후 180일 내 누적 매출 / 광고비 | `custom_revenue_yimysa` (Media만) |
| `blended_roas` | 전체 매출 / 전체 비용 (UA 축 합산) | `app_revenue / cost` |

> ⚠️ **주의**: `app_revenue`는 시점 기준 *누적* 매출 (설치 시점 기준 D-aged 아님). `custom_revenue_*`만 D-aged 코호트 매출. 두 값이 비슷한 시점이면 비슷하지만, 신작 런칭 직후엔 차이가 큽니다.

### 1.2 알림 룰 — D7 / D30 ROAS Critical

```python
# UA 축, row 단위 (channel × campaign × platform)
if d7_roas < 5 AND cost > ₩100,000  → 🔴 Critical
if d30_roas < 20 AND cost > ₩100,000 → 🔴 Critical
```

| 룰 | 임계값 | 의미 | 권고 |
|---|---|---|---|
| C-2 | D7 ROAS < **5%** | 설치 후 1주일에 광고비의 5%도 회수 못함 | 캠페인 OFF 검토 |
| C-3 | D30 ROAS < **20%** | 1개월 차에도 회수율 20% 미만 | 매체 효율 재평가 |

**비용 가드 (`cost > ₩100,000`)**: 노이즈 방지. 적은 비용(₩50,000 등)으로 ROAS 0%여도 단순 표본 부족이라 알림 안 함. ₩100,000 이상 spend가 있는 캠페인만 의미 있는 시그널로 봄.

### 1.3 임계값 근거 (협의 필요!)

위 5% / 20% 는 **모바일 게임 일반 벤치마크 기준** 코드에 박힌 값입니다:
- D7 ROAS 5%는 "1주차 회수가 안 되면 long-term LTV로 회복하기 어렵다"는 통념
- D30 ROAS 20%는 "30일에 1/5 회수면 페이백 6개월 이상 → 사실상 손해"라는 통념

**게임 장르별 / 단계별로 다르게 가야 할 가능성이 높습니다**:
- 캐주얼 게임 vs MMO/RPG: LTV 곡선이 완전 다름
- 신작 런칭기(D+30) vs 운영기(1년+): 신작은 D7 더 낮아도 OK
- 글로벌 vs KR: 권역별 ARPU 차이

→ **§협의 1번** 참고

### 1.4 ROAS와 Trend의 결합 (Promote-to-Critical)

D7 ROAS가 8%, 6%, 4%, 3%로 4 사이클 연속 하락하면:
- **단발적으로는 Warning이지만**
- TrendAnalyzer가 "3 사이클 이상 연속 악화 + 누적 변화율 -62%"를 감지
- 자동으로 Critical로 격상되어 #critical 채널로

이게 우리 시스템의 핵심 차별점 — **단발성 노이즈와 만성 악화를 자동 구분**.

---

## 2. CPI Z-score 판단

### 2.1 통계적 정의

```
CPI = cost / installs

기준선: 같은 채널의 30일 동안 사이클별 CPI 값들 (n개 표본)
mean  = 평균(baseline_cpis)
stdev = 표준편차(baseline_cpis)
Z     = (현재 CPI − mean) / stdev
```

**Z-score 의미**: 평균에서 몇 σ(시그마) 떨어져 있는가
- Z = 0: 평균
- Z = +1: 평균보다 1σ 높음 (비싸짐)
- Z = +2: 매우 이례적 (정규분포 기준 상위 2.3%)

### 2.2 임계값

| 조건 | 등급 | 의미 |
|---|---|---|
| Z > **2.0** AND n ≥ 30 | 🔴 Critical | "지난 30일 분포에서 평균보다 2σ 이상 벗어남 — 통계적으로 매우 이상" |
| **1.5** < Z ≤ 2.0 AND n ≥ 30 | 🟡 Warning | "변동 폭이 평소보다 큼" |
| Z ≤ 1.5 | (알림 없음) | 정상 변동 범위 |

**왜 ±1.5 / ±2.0?**:
- 이는 **통계학 표준 컨벤션** (95% / 99.7% CI 근처)
- 코드 자체는 **`>` (단방향, CPI 상승만)** 검사 — CPI 하락(저렴해짐)은 알림 안 함

### 2.3 표본 부족 처리 (n < 30)

신규 채널이거나 운영 시작 직후 30일 데이터가 없을 때:

```python
if len(baseline_cpis) < 30 AND len(baseline_cpis) > 0:
    z_simple = (현재 CPI / mean) - 1   # 단순 변화율
    if abs(z_simple) > 0.5:
        → ℹ️ Info (참고용 — "표본 부족, ±50% 초과 변동")
```

즉 **30일 누적되기 전엔 Critical/Warning 안 발화**, Info로 약하게 표시. 운영 1개월 후부터 본격 검출.

### 2.4 Stdev = 0 보호

같은 값이 30번 연속 나오는 등 분산 0인 경우 Z-score 미정의 → 알림 자동 skip. (이상 케이스 방지용)

### 2.5 협의 포인트

- **Z-score만으로 충분한가?** 절대값 필터도 추가할지 (예: "CPI > ₩5,000일 때만 alarm" — 작은 절대값에선 변동률만 큰 노이즈 무시)
- **하향 변동도 알림**? 현재는 CPI 상승만 검출 — 비정상적 하락(트래킹 오류 의심)도 알림 받고 싶은가?
- **30일 윈도우 적절성**? 14일 / 60일 등 다른 기간 검토 여지

---

## 3. 소재 피로도 (Creative Fatigue Score) ⭐

### 3.1 Fatigue Score 산정 공식

```
fatigue_score = (현재 7일 CTR / 직전 7일 CTR) − 1

CTR = clicks / impressions
```

**해석**:
- 0.0: CTR 변화 없음
- −0.10: CTR이 10% 떨어짐 (전주 1%였으면 0.9%)
- −0.30: CTR이 30% 떨어짐
- −0.50: CTR이 50% 떨어짐 (반토막)
- +0.20: CTR이 20% 향상

### 3.2 분류 임계값 (creative_agent.py)

| 조건 | 분류 | 의미 |
|---|---|---|
| `fatigue < -0.30` | **High** | 30% 이상 CTR 하락 (Critical 후보) |
| `-0.30 ≤ fatigue < -0.15` | **Medium** | 15-30% 하락 (주의 단계) |
| `-0.15 ≤ fatigue` | **정상** | 변동 범위 내 |
| 직전 7일 데이터 없음 | **신규** | 비교 대상 없음 (피로도 미산정) |

### 3.3 Anomaly 발화 (anomaly_detector.py)

```python
# Critical: 매우 강한 피로 (소재 OFF 검토)
if fatigue_score < -0.50:
    → 🔴 Creative · Fatigue_Score Critical

# Warning: 중간 피로 + 충분한 노출
if -0.50 ≤ fatigue_score < -0.30 AND impressions > 50_000:
    → 🟡 Creative · Fatigue_Score Warning
```

**노이즈 가드**: 노출 50,000 미만은 Warning 발화 안 함 (소량 표본의 변동률은 통계적 유의미성 부족)

### 3.4 추가 노이즈 필터 (creative_agent.py)

```python
NOISE_IMP_FLOOR = 10_000
# 직전 7일 또는 현재 7일 노출 < 10,000인 소재는 분석 자체에서 제외
```

따라서 **노출 1만 미만 소재는 fatigue_score 산출 안 됨** = 알림 후보 아님.

### 3.5 한계 / 알아둘 것

- **Float 정밀도**: `-0.30 / -0.15` 경계값 정확히 일치 시 분류가 비결정적 (예: 8500/100000/0.10−1 = -0.15000000000000002 → Medium). 운영상 실제 데이터에선 문제 없음
- **CTR만 본다**: CVR(설치 전환율) 하락은 별도 룰 없음. 소재 자체 매력도 ≠ 캠페인 효율
- **신규 소재 fatigue_score = None**: 첫 7일에는 비교 대상이 없어 측정 불가. 운영 시작 ~2주 후부터 의미 있음

### 3.6 협의 포인트

- **−0.50 (Critical) / −0.30 (Warning) 임계값 적정?** 
  - 우리 운영팀이 보통 "이 정도 하락이면 소재 교체"라고 보는 기준이 어디?
- **노출 가드 50,000 / 10,000** 적정?
  - 소액 테스트 캠페인은 노출 < 50k여도 의미 있을 수도
- **CTR 외 추가 시그널** 필요?
  - CVR 하락, 부정 댓글 비율, 평균 시청 시간(VTR) 등 — 일부는 Meta CLI 통합으로 가능
- **신규 소재(첫 7일) 처리**: 그동안 완전 무시 OK? 아니면 별도 "관찰 중" 알림?

---

## 4. PUR (Paying User Rate) 판단

### 4.1 산정 공식

```
PUR = (paying_users / installs) × 100   # 단위: %
```

설치한 유저 중 실제 결제한 유저 비율.

### 4.2 알림 룰

```python
if pur < 1% AND installs > 5,000:
    → 🟡 UA · PUR Warning
```

### 4.3 임계값 근거

- **1%** — 모바일 게임 평균 PUR이 보통 2-5%. 1% 미만이면 트래픽 품질이 의심됨
- **설치 5,000 가드** — 설치 적으면 PUR도 노이즈가 큼

### 4.4 협의 포인트

- 게임 장르별 PUR 기준 다름 (캐주얼 ~1%, RPG ~5% 등)
- 신작 런칭 후 N일 PUR 안정화되기 전엔 임계값 완화할지

---

## 5. Retention 판단 (UA 축, BR은 제외)

### 5.1 D1/D7 Retention 공식

```
D7 Retention = D-7 재방문 유저 수 / 설치 유저 수 × 100   # %
(Airbridge get_retention_report에서 직접 제공)
```

### 5.2 BR 제외 결정 (2026-05-15)

기존엔 BR collector가 `get_retention_report`로 `app_install` start + `app_open` /
`app_order_complete` return event를 호출해 D7 retention을 측정하고, 매체별 평균 대비
50% 미만이면 Warning을 발화했음. 운영 정책상 다음 이유로 **BR axis에서 제외**:

- 브랜드(BR) 채널은 도달/노출 기반 평가가 적합 — retention은 UA 채널의 핵심 지표
- 일부 앱(예: thestarlightkr)이 Airbridge 콘솔에 retention 이벤트를 등록하지 않아
  매번 API 400 → graceful skip → 0%로 표시되던 노이즈가 큼

### 5.3 UA D1/D7 Retention 활용

UA는 retention 호출 그대로 유지. row 단위 d1_retention/d7_retention이 리포트의
**MEDIA × OS** 표 + **핵심 지표 (D1/D7 리텐션)** 섹션에 cost-weighted blend로 노출.
현재 알림 룰은 없고 정보성 표시만 — 향후 임계값 추가 검토 가능.

### 5.4 Airbridge 측 사전 등록 필요

Airbridge는 actuals(`app_install`)과 retention 이벤트를 **별도 셋**으로 관리.
콘솔에서 retention용 Start/Return event를 1회 등록해야 우리 시스템이 채워줌:

1. https://app.airbridge.io/app/{app}/ → Setting → Retention
2. Start Event = `Install (App)` 같은 install 이벤트
3. Return Event = `App Open` / `Foreground` 같은 active 이벤트

미등록 시 우리 코드는 graceful skip + retention=0 (코드 수정 없음).

---

## 6. 효율 등급 A/B/C/D (Media 축)

### 6.1 등급 산정 (media_agent.py)

```python
def _grade(d180_roas: float) -> str:
    if d180_roas >= 100: return "A"   # 6개월 회수율 100%+ (=손익분기 이상)
    if d180_roas >= 50:  return "B"   # 50-99%
    if d180_roas >= 20:  return "C"   # 20-49%
    return "D"                         # < 20%
```

### 6.2 효율 점수 (Efficiency Score)

```
efficiency_score = (D30 ROAS × 0.4) + (D180 ROAS × 0.6)
```

**의도**: 단기(D30)와 장기(D180) 가중 평균. D180에 더 무게 둠 = 장기 회수가 핵심.

### 6.3 알림 룰 (2026-05-15 — 등급 의존 룰 모두 제거)

기존 등급 D Critical + Cost_Concentration Warning 룰은 절대 임계 기반 → 시즌별
튜닝 부담 + Phase C.3 ranking outlier 룰과 중복. 매체 간 상대 비교로 통일:

```python
# Info: 매체 간 효율 격차 (top/bottom D180 ROAS 비율)
if len(media) >= 2 AND (top.d180_roas / bottom.d180_roas) >= 1.5:
    → ℹ️ Media · Efficiency_Gap Info
```

추가로 Comparator의 cross-channel insights가 ranking 기반으로:
- `budget_reallocation_sim` — efficiency_score 상위/하위 50% median split
- `roas_underperformer_channel` — 매체별 D7 ROAS 하위(전체평균 50% 미만)
- 이전 등급 A/B/C/D 카운트 표시도 "Media 채널 수: N (TOP3)" 으로 변경

### 6.4 협의 포인트

- D180이 너무 짧다면 D365 / cumulative roas 검토
- 매체 간 ranking이 의미를 가지려면 비교 가능한 매체 ≥3개 운영 필요

---

## 7. 매체 간 비교 (Cross-Channel Insights, Comparator)

매주 인사이트 5종을 자동 생성합니다 (Weekly/Monthly 리포트에 포함).

### 7.1 Budget Efficiency Split

```
효율 상위 30% 매체의 비용 점유율 vs 하위 30%의 점유율
→ 하위 점유 > 상위 점유면 "예산 재배분 필요" 권고
```

### 7.2 UA-BR Interaction

```
BR 매체 임프레션 합계 vs UA 매체 평균 CVR
→ 정성적 분석 (현재 상관계수 미산출 — 표본 부족 시 의미 X)
```

### 7.3 Creative Longevity

```
채널별 평균 fatigue_score 계산 → 가장 높은 (=가장 적게 떨어진) 채널 식별
→ "이 매체에 우수 소재 추가 노출 검토"
```

### 7.4 OS Efficiency Gap

```
채널별 (iOS D180 ROAS) vs (Android D180 ROAS) 격차
→ 격차 가장 큰 매체 식별
→ "OS별 캠페인 분리 또는 SKAN 보정 점검"
```

### 7.5 Budget Reallocation Simulation

```
C/D 등급 매체의 총 비용 × 70% (가정 한계 ROI) = 예상 회수 매출
→ "C/D 등급 30~50% 단계적 축소, A/B로 이전 시 +X% 매출 예상"
```

**70% 한계 ROI 가정**: A/B 매체에 같은 예산 더 부어도 효율 떨어진다는 가정. 보수적 추정. → 협의 필요

### 7.6 협의 포인트

- 한계 ROI 70% 가정의 정합성
- "효율 상위/하위 30%" 분할 기준 — 매체 수가 적을 때(<6개) 분할이 의미 없음
- 인사이트 출력 시점: 현재 weekly+monthly만. daily에도 일부 포함할지

---

## 8. Trend 분석 + Promote-to-Critical

### 8.1 사이클 정의

- 1 사이클 = 2시간 (`COLLECTION_INTERVAL_HOURS`)
- 1 사이클당 1개 데이터 포인트 (각 메트릭별)

### 8.2 Trend Direction 분류

```
값들이 newest → oldest 순으로 [v0, v1, v2, ...]
delta = (v0 - v_oldest) / |v_oldest|

if delta > +5%  → "improving"   # 메트릭 값 상승 (예: ROAS 상승)
if delta < -5%  → "degrading"   # 메트릭 값 하락
else             → "stable"

if rel_stdev > 50% → "volatile"  # 변동 폭이 너무 큼 (의미 있는 추세 없음)
```

> ⚠️ **방향성 주의**: 시스템은 "값이 올라가면 improving"으로 라벨링. CPI는 낮을수록 좋고 ROAS는 높을수록 좋은데 코드는 단순 수치 변화만 봄. **CPI가 올라가도 "improving"으로 표기되는 의미 충돌**이 있습니다 — 운영 시 헷갈리지 않도록 주의 필요. (수정 예정 production 이슈)

### 8.3 Confidence 등급

| 사이클 수 | confidence |
|---|---|
| < 5 | low |
| 5-9 | medium |
| ≥ 10 | high |

10 사이클 = 20시간 데이터. 최소 1일 운영 후부터 high confidence.

### 8.4 Promote-to-Critical 조건 (핵심!)

```
다음 두 조건 모두 만족하면 Warning을 자동 Critical로 격상:

1. degrading_streak ≥ 3      # 3 사이클 연속 악화
2. abs(누적 변화율) > 20%    # 누적으로 20% 이상 변동
```

**의미**: 매 사이클은 노이즈일 수 있지만 **6시간 (3 사이클) 연속으로 같은 방향 악화 + 누적 영향 > 20%**면 만성적 문제로 판단 → 즉시 대응 채널로.

### 8.5 협의 포인트

- 3 사이클 / 20% 임계값 적정?
- 의미 방향성 (CPI/ROAS) 명확화 작업 우선순위
- 1 사이클 = 2시간 적절? 1시간 / 4시간 등 변경 검토

---

## 9. SAN 만료 (Self-Attribution Network)

### 9.1 SAN 채널 정의

매체사가 자체 어트리뷰션을 제공하는 채널 (Airbridge가 측정 안 하고 매체사 데이터를 그대로 받음). 이 데이터는 **180일 후 매체사 측에서 삭제**됨.

대상: facebook.business, google.adwords, tiktok, snapchat, twitter, linkedin

### 9.2 만료 단계 (san_check.py)

```python
days_old = today - period_end   # period_end가 며칠 전인지

if days_old > 180  → "expired"            # 만료
if days_old > 150  → "warning_expiry_soon" # 만료 임박 (D-30)
else                → "trustworthy"         # 정상
```

### 9.3 알림 룰

```python
if data_reliability == "warning_expiry_soon":  → 🟡 SAN_Expiry_Soon
if data_reliability == "expired":              → 🟡 SAN_Expired
```

### 9.4 운영 의미

데이터 신뢰도 표시 — **SAN 만료된 채널의 ROAS 등 수치는 신뢰도 낮음**. 매체사 콘솔에서 직접 확인 권장.

### 9.5 협의 포인트

- 마케팅팀이 만료 임박 알림(D-150) 받고 어떤 액션을 취하는지 표준화 필요
- **non-SAN 채널** (moloco, appier, apple.searchads 등) 은 영구 보관이라 별도 관리 불필요

---

## 10. 통화 환산 (USD → KRW)

### 10.1 자동 처리

- Airbridge 앱 설정의 currency를 `get_app_info`로 확인 (relicheros = USD)
- `.env`의 `APP_CURRENCY=USD` 설정 시 collector 단계에서 모든 cost/revenue를 1500원/USD로 환산
- 다운스트림 (analyzer/dispatcher/reporter)은 항상 KRW로 동작

### 10.2 변경 시점

```bash
# 환율이 1300으로 바뀌면
.env:
  USD_TO_KRW_RATE=1300
```

→ 다음 사이클부터 새 환율 적용. 과거 사이클 데이터는 재환산 X.

### 10.3 협의 포인트

- **환율 갱신 주기** — 분기별? 월별? 변동 무시?
- 다중 통화 앱 (한 앱에 여러 권역) 있으면 별도 처리 필요

---

## 11. Dedup + Quiet Hours

### 11.1 Dedup 윈도우 (anomaly_detector + dispatcher)

| 단계 | 윈도우 | 동작 |
|---|---|---|
| AnomalyDetector | 6시간 | 같은 (axis, entity, metric) 알림이 6h 내 발생했으면 다음 사이클 skip |
| AlertDispatcher Critical | 1시간 | Critical도 1h 내 같은 키 재발송 안 함 |
| AlertDispatcher Warning | 6시간 | Warning은 6h dedup |
| AlertDispatcher Info | 6시간 | Info는 6h dedup |

**예외**: Critical은 AnomalyDetector dedup 우회. 분석 단계에선 항상 발화하지만 Dispatcher에서 1h 재발송 금지.

### 11.2 Quiet Hours

- 평일 22:00 ~ 08:00 KST
- 주말 종일

이 시간에 **Warning/Info는 디제스트 큐로 enqueue** (다음 working hour 첫 사이클에 일괄 발송 — ⚠️ 디제스트 발송 로직 미구현, 현재는 그냥 skip).

**Critical은 quiet hours 무관 항상 발송**.

### 11.3 협의 포인트

- 디제스트 발송 구현 우선순위 (현재 미구현)
- 대규모 행사/런칭 직전 임시 음소거 프로세스
- 야간 / 주말에도 working으로 운영하는 권역 (글로벌 매체)이 있다면 quiet hours 조정

---

## 12. 협의 워크시트 (체크리스트)

마케팅팀과 함께 한 번 훑어보면서 결정해야 할 것:

### A. 임계값 적정성
- [ ] D7 ROAS Critical: < **5%**  (적절? 값 조정?)
- [ ] D30 ROAS Critical: < **20%**
- [ ] 비용 가드: > **₩100,000**
- [ ] CPI Z-score: Critical **2.0σ** / Warning **1.5σ**
- [ ] PUR Warning: < **1%**, 설치 > **5,000**
- [ ] BR Retention: 평균의 **50%** 미만
- [ ] Fatigue Critical: < **−0.50**, Warning: < **−0.30**, 노출 > **50,000**
- [ ] Media 등급: D180 ROAS **100/50/20%** 분할
- [ ] Trend Promote: **3 사이클** + 누적 **20%**
- [ ] 단일 매체 의존: > **50%** + C/D 등급
- [ ] SAN 만료 임박: D-**150**

### B. 게임/장르별 차등
- [ ] 같은 룰을 모든 앱에 일괄 적용? 아니면 앱별 / 장르별 임계값 조정 필요?
- [ ] 신작 런칭(D+30) vs 운영기 차등 룰 필요?
- [ ] 글로벌 vs KR 권역별 ARPU 차등 임계?

### C. 채널 멤버십 / 멘션
- [ ] 각 Slack 채널 (#critical, #warning, #info) 멤버 누구?
- [ ] Critical 발생 시 `@channel` 멘션할지 여부
- [ ] 1차 트리아지 담당 (Critical 도착 시 누가 먼저 확인)

### D. 운영 시간 / Quiet Hours
- [ ] 평일 22~08 / 주말 종일이 우리 팀 패턴에 맞나?
- [ ] 글로벌 매체가 야간에 활발하면 Quiet Hours 조정 필요?

### E. 정기 리포트 시각
- [ ] Daily 09:00 / Weekly 월 09:00 / Monthly 1일 09:00 — OK?
- [ ] 일/주/월 리포트 수신자 범위

### F. 환율 / 통화
- [ ] USD → KRW 환율 1500원 — 갱신 주기?
- [ ] 다중 통화 앱 운영 시 처리 방안

### G. 사고 대응 프로토콜
- [ ] Critical 알림 → 1차 점검 → 액션까지 SLA?
- [ ] 임시 음소거 사전 통지 프로세스 (행사/런칭 직전)
- [ ] 매주 알림 노이즈 검토 미팅 일정?

---

---

## 13. TYPE 분류 (캠페인 명명 규약 기반)

### 13.1 동작 방식

캠페인명을 `_`로 split → `AD` 또는 `iOS` 토큰을 찾고, **그 직전 토큰**을 TYPE으로 사용.

| 캠페인명 | TYPE |
|---|---|
| `(빈값)` | Organic |
| `HQ_HQ_PH_GA_NU_AD_ACA-PU_260430` | NU |
| `HQ_RT_iOS_LookalikeNU_260420` | RT (RT_가 _NU보다 platform marker에 가까움) |
| `HQ_Pre-NU_AD_KR_260501` | Pre-NU |
| `Boosting_iOS_KR_2026Q2` | Boosting |
| `Influencer_KR_NewLaunch_260315` | Non-UA (AD/iOS 토큰 없음) |

코드: `agents/utils/campaign_type.py`. 룰: `config/campaign_types.yaml`.

### 13.2 알려진 TYPE 6종

- **NU** — New User 획득 캠페인 (가장 일반적)
- **Pre-NU** — Pre-launch / 학습 단계 NU
- **RT** — Retargeting (기존 유저 재참여)
- **Boosting** — 차트 부스팅
- **Organic** — 캠페인명 없음 (자연 트래픽)
- **Non-UA** — 명명 규약 외 (Influencer 등)

새 TYPE 추출 시 운영자에게 info 로그 — 명명 규약 변경 감지용.

### 13.3 변경 방법
운영팀이 명명 규약 바꾸면 `config/campaign_types.yaml`의 `platform_tokens` 또는 `known_types` 수정. 코드 변경 불필요.

### 13.4 협의 포인트
- 새 TYPE 추가 (`Affiliate` 등) — 명명 규약에 platform marker 포함 시 자동 인식
- platform_tokens에 `AOS`, `Android` 추가 필요한 매체 있는지

---

## 14. LTV Forecast (D180 ROAS 예측)

### 14.1 산정 공식

```
forecast_d180_roas = D-N ROAS × historical_multiplier(D180/D-N)
```

채널별 historical multiplier × 현재 D-N ROAS = D180 시점 회수율 예측.

### 14.2 Multi-Stage 정밀도

| Stage | 가용 데이터 | 가중 공식 | 정확도 |
|---|---|---|---|
| **Stage 0** | D7만 | `1.0 × D7 × m7` | ±30% |
| **Stage 1** | D7 + D30 | `0.4 × D7 × m7 + 0.6 × D30 × m30` | ±20% |
| **Stage 2** | + D60 | `0.2 D7 + 0.3 D30 + 0.5 D60` | ±15% |
| **Stage 3** | + D90 | `0.1 D7 + 0.2 D30 + 0.3 D60 + 0.4 D90` | ±10% |

코호트 운영 기간이 길어질수록 자동으로 더 정밀한 stage 사용.

### 14.3 Multiplier 출처

```yaml
# config/ltv.yaml
fallback:
  game:                            # 카테고리 기본값
    d180_to_d7: 4.0
    d180_to_d30: 2.5
    d180_to_d60: 1.8
    d180_to_d90: 1.4
channel_overrides:
  google.adwords:
    d180_to_d7: 4.27               # 운영 데이터 기반 추정
    d180_to_d30: 3.20
```

운영 6개월 후 historical 충분히 누적되면 시스템이 자동으로 채널별 multiplier 갱신 (예정).

### 14.4 Payback Days 추정

```
payback_days = 180 × (100 / forecast_d180_roas)
```

- forecast 50% → payback 360일
- forecast 100% → payback 180일 (이미 손익분기)
- forecast 200% → payback 90일

### 14.5 알림 메시지에 표시 (예시)

```
🟡 [WARNING] D7 ROAS · google.adwords / NU
  • 현재 D7 ROAS: 11.9% (목표 28% 미달)
  • Forecast D180 ROAS: 50.7% (Stage 0, ±30%)
  • Payback 추정: 약 355일
  • 권고: 회수기간 길어 KPI 미달. 매체 효율 재평가
```

### 14.6 협의 포인트
- 카테고리 기본 multiplier 정확성 (게임 4.0x — 우리 게임에 맞나?)
- 채널별 historical 기반 자동 갱신 시점 (운영 6개월? 12개월?)
- 신작 (D180 미완성) fallback 처리

---

## 15. KPI 비교 (✅ / 🟡 / 🔴 / ❓)

### 15.1 비교 로직

```
✅ — current ≥ target × 1.0   (or current ≤ target × 1.0 for CPI)
🟡 — current ≥ target × 0.8   (or current ≤ target × 1.2 for CPI)
🔴 — 그 외 (미달)
❓ — target 미설정 또는 current 비-숫자
```

### 15.2 KPI yaml (`config/kpi.yaml`)

```yaml
kpi:                             # 전체 기본값
  d1_roas_target: 14
  d7_roas_target: 28
  d30_roas_target: 60
  d180_forecast_target: 100      # 손익분기
  cpi_max: 3000
  pur_min: 1.0

kpi_by_type:                     # TYPE별 차등
  RT:                            # 기존 유저 → 회수 빠름
    d1_roas_target: 25
    d7_roas_target: 50
  Pre-NU:                        # 학습 기간 → 완화
    d1_roas_target: 8
    d7_roas_target: 18
```

### 15.3 적용 위치
- **4h 디제스트**: D1/D7/CPI 목표 vs 현재 비교 표시
- **Daily/Weekly/Monthly 리포트**: 핵심 지표 섹션에 ✅/🟡/🔴

### 15.4 협의 포인트 ⭐
운영팀과 **분기별 KPI 목표값 합의**가 핵심. 위 기본값은 보수적 추정 — 실 운영 KPI에 맞춰 조정 필요.

---

## 16. 4h Digest

### 16.1 발송 시각

기본: **09 / 13 / 17 / 21 KST** (1일 4회). `.env`의 `DIGEST_TIMES`로 변경 가능.

### 16.2 내용 (의도적으로 짧게)

```
🕐 4h Digest — relicheros · 2026-05-08 13:00

🔥 4h 핵심
• 비용 ₩X · 설치 X · CPI ₩X
• 신규 알림: Critical X · Warning X · Info X

📊 KPI 대비
• D1 ROAS: 목표 14% / 현재 X%   ✅/🟡/🔴
• D7 ROAS: ...
• CPI: ...

🚨 직전 사이클 신규 알림 (최대 5건)
...

⏰ 다음 디제스트: HH:00 KST
```

### 16.3 종합 리포트와 차이

| 구분 | 4h Digest | Daily 종합 |
|---|---|---|
| 발송 | 1일 4회 (09/13/17/21) | 1일 1회 (09:00) |
| 길이 | 짧음 (~10줄) | 길음 (~50줄) |
| 표 | 없음 (KPI dashboard만) | MEDIA × OS / TYPE 표 포함 |
| 운영자 액션 스레드 | 짧게 | 본격 기록 |

### 16.4 협의 포인트
- 1일 4회가 적절? (3회 / 6회로 변경?)
- Quiet hours 디제스트 발송 여부 (현재는 그대로 발송)

---

## 부록: 알고 있어야 할 production 이슈

운영 중 마주칠 수 있는 것들:

1. **TrendAnalyzer 의미 방향성 미고려** — CPI 상승도 "improving"으로 라벨링됨. 코드 수정 예정. 그 전까진 trend_direction 해석 시 메트릭 본질을 같이 봐야 함.
2. **소재 fatigue 정확한 −0.30 / −0.15 경계** — float 정밀도로 비결정적. 실데이터에선 거의 발생 안 함.
3. **`mark_alerted` 동시성** — 같은 microsecond에 두 번 호출 시 IntegrityError. 비동기 dispatch에서 드물게 발생.
4. **`thresholds.yaml`은 dead config** — 운영자가 yaml 수정해도 무효. 코드 직접 수정 필요. yaml-driven 리팩토링이 향후 작업으로 예정됨.
5. **이메일 발송 미구현** — Slack #info 채널이 대체. 이메일 필요 시 SMTP 연결 필요.
6. **VTR (영상 시청률) 미수집** — Airbridge 메트릭 미제공. Meta CLI 통합 시 보강 가능.

---

문서 위치: `docs/JUDGMENT_CRITERIA.md`. 변경 사항은 PR로 코드와 함께 갱신됩니다.
