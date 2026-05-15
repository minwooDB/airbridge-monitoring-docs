# Thresholds

이 문서는 알림 룰의 임계값과 튜닝 가이드를 다룹니다.

## ⚠️ 중요: `thresholds.yaml`만 dead config

`config/thresholds.yaml`은 **현재 코드가 읽지 않습니다**. 운영자가 yaml을 수정해도 동작은 변하지 않습니다.

**예외 (2026-05~)**: 다음 yaml들은 정상 동작합니다:
- `config/kpi.yaml` — KPI 목표값 (4h 디제스트, 리포트에 사용)
- `config/campaign_types.yaml` — TYPE 분류 규약
- `config/ltv.yaml` — LTV multiplier

`thresholds.yaml`만 향후 리팩토링 대상.

실제 임계값은 모두 `agents/analyzers/anomaly_detector.py`에 **하드코딩**되어 있습니다:

```python
# agents/analyzers/anomaly_detector.py:76
if row.get("d7_roas", 0) < 5 and row.get("cost", 0) > 100_000:
    out.append(...)
```

임계값을 변경하려면 **코드를 직접 수정**하고 테스트 스냅샷을 갱신해야 합니다:

```bash
# 1) anomaly_detector.py에서 임계값 수정
# 2) 회귀 스냅샷 갱신
./venv/Scripts/python -m pytest tests/regression --snapshot-update
# 3) 변경 내용 검토 후 commit
git diff tests/regression/__snapshots__/
```

향후 yaml-driven 리팩토링은 별도 작업으로 계획되어 있습니다 (현재 미정).

## 룰 카탈로그 (2026-04 시점 코드 기준)

### 🔴 Critical 룰

| ID | 메트릭 | 조건 | 의미 |
|----|--------|------|------|
| **CPI Z-score** | UA / CPI | Z > 2.0 (n ≥ 30 베이스라인) | CPI 급등 (입찰/타겟팅 점검) |
| **D7 ROAS** | UA / D7_ROAS | < 5% AND cost > 100,000 | 단기 회수 부진 (캠페인 OFF 검토) |
| **D30 ROAS** | UA / D30_ROAS | < 20% AND cost > 100,000 | 30일 회수 실패 (매체 효율 재평가) |
| **All-OS 0매출** | UA / All_OS_Zero_Revenue | revenue=0 AND cost > 20,000 | 트래킹 장애 의심 |
| **소재 피로도 High** | Creative / Fatigue_Score | < -0.5 | 소재 OFF 검토 |
| ~~**Grade D 매체**~~ | ~~Media / D180_ROAS~~ | _제거됨 (2026-05-15)_ | 등급(A/B/C/D) 자체 폐지 — 매체 간 상대 비교(comparator ranking outliers + Efficiency_Gap)로 통일 |

### 🟡 Warning 룰

| ID | 메트릭 | 조건 | 의미 |
|----|--------|------|------|
| **CPI Z-score** | UA / CPI | 1.5 < Z ≤ 2.0 (n ≥ 30) | CPI 변동 모니터링 |
| **PUR 저조** | UA / PUR | < 1% AND installs > 5,000 | 결제 전환 점검 |
| ~~**D7 Retention 저조** (BR)~~ | ~~BR / D7_Retention~~ | _제거됨 (2026-05-15)_ | BR axis는 retention 측정 제외 — reach 중심 |
| **소재 피로도 Medium** | Creative / Fatigue_Score | -0.5 ≤ score < -0.3 AND impressions > 50,000 | 소재 교체 준비 |
| **iOS 0매출** | UA / iOS_Zero_Revenue | platform=iOS AND revenue=0 AND cost > 10,000 | SKAN 점검 |
| ~~**단일 매체 의존도**~~ | ~~Media / Cost_Concentration~~ | _제거됨 (2026-05-15)_ | 등급 의존 룰 폐지 — comparator의 budget_efficiency_split + 효율 ranking으로 대체 |
| **어트리뷰션 누락** | UA / Unattributed_Cost_Pct | > 20% | 트래킹 점검 |
| **SAN 만료 임박** | UA / SAN_Expiry_Soon | period_end가 D-150 ~ D-180 | 매체사 콘솔 확인 |
| **SAN 만료** | UA / SAN_Expired | period_end가 D-180 초과 | 매체사 콘솔에서 직접 확인 |

### ℹ️ Info 룰

| ID | 메트릭 | 조건 | 의미 |
|----|--------|------|------|
| **CPI 표본 부족** | UA / CPI | n < 30 AND \|change\| > 50% | 참고용, 베이스라인 누적 중 |
| **매체 효율 격차** | Media / Efficiency_Gap | top/bottom D180 ROAS ≥ 1.5배 (≥2 채널) | 예산 재배분 여지 |

## 💱 통화 단위 주의 (USD vs KRW)

코드의 임계값들 (`100_000`, `20_000`, `10_000`, `5_000`)은 **단위 표시 없는 숫자 비교**입니다. 코드의 메시지 문자열에는 `₩100,000`이라고 쓰여 있지만, 실제 비교는 `cost > 100_000`이라 통화에 무관.

**영향**:
- KRW 앱 (예: ₩100,000 = ~$75): 임계값 적정 발화
- USD 앱 (예: $100,000 = ~₩135M): 임계값 거의 트리거 안 됨

운영 첫 1주일 동안 알림 발생량 모니터링 → 통화에 맞게 코드 조정 필요. 향후 `os_thresholds` (yaml에 명시되어 있지만 미구현) 같은 다차원 차등이 필요해지면 별도 리팩토링.

## 튜닝 절차

### 1. 1주일 soak 후 검토

운영 시작 후 첫 주에 다음을 측정:

- **알림 발화량**: severity별 / 채널별 수치
- **False positive 비율**: "이건 알람 받을 필요 없었는데" 비율 (10% 미만 권장)
- **False negative 비율**: 문제였는데 알림 못 받은 케이스 (수동 확인)
- **시각 분포**: quiet hours에 critical 자주 발생하는지

### 2. 임계값 조정

**알림이 너무 시끄러움** → 임계값 빡빡하게:
- `cost > 100_000` → `cost > 200_000`
- `d7_roas < 5` → `d7_roas < 3`
- `Fatigue_Score < -0.3` → `Fatigue_Score < -0.4`

**중요한 사건을 놓침** → 임계값 느슨하게:
- 위와 반대 방향
- + dedup 윈도우 단축 (`DEDUP_WINDOW_HOURS = 6` → `4`)

### 3. 코드 수정 후 회귀 검증

```bash
# 1) anomaly_detector.py 수정
# 2) 회귀 테스트 — 어느 룰이 어떻게 영향받는지 확인
./venv/Scripts/python -m pytest tests/regression -v
#    → 변경된 anomaly가 fail
# 3) 의도한 변경이면 스냅샷 갱신
./venv/Scripts/python -m pytest tests/regression --snapshot-update
# 4) commit 시 diff에 어떤 anomaly가 늘었나/줄었나 명확히 보임
git diff tests/regression/__snapshots__/
```

### 4. 단위 테스트도 함께 갱신

`tests/unit/test_anomaly_detector.py`의 `should_fire` / `should_not_fire` 케이스도 같이 조정. 특히 **AND 게이트 검증** (3-case strategy) 유지.

## Dedup 윈도우

- **AnomalyDetector dedup**: 6h (`agents/analyzers/anomaly_detector.py:DEDUP_WINDOW_HOURS`)
  - Critical은 dedup 우회 (단 mark_alerted는 호출됨)
  - Warning/Info는 6h 내 같은 (axis, entity, metric) → skip
- **Dispatcher 재발송 금지**: Critical 1h, Warning 6h
  - Analyzer dedup을 통과한 알림에 추가 적용
  - 같은 critical을 1시간에 1번씩 발송 (지속적 critical 상황 reminder)

윈도우 단축 시 알림량 폭증 가능 — 신중히 변경.

## Promote-to-Critical (Trend 기반)

`TrendAnalyzer`가 다음을 만족하면 `promote_to_critical=True` 반환:

1. 같은 (axis, entity, metric)이 **3 사이클 이상 연속 degrading**
2. **누적 변화율 > 20%**

Dispatcher는 이런 anomaly를 받으면 **Warning → Critical로 격상**해 critical 채널로 라우팅. 즉 단발성은 Warning이지만 지속되면 자동으로 Critical로 승격.

조정하려면 `agents/analyzers/trend_analyzer.py`:

- `DEGRADING_STREAK_FOR_PROMOTE = 3` — 연속 사이클 수
- `DEGRADING_STRONG_THRESHOLD_PCT = 20` — 누적 변화율 임계
- `LOW_CONFIDENCE_MIN_CYCLES = 5` — 5 사이클 미만이면 promote 안 함

## 향후 개선 제안

- [ ] yaml 기반 임계값 로딩 (현재 dead config 해결)
- [ ] OS별 차등 (iOS/Android 따로 — yaml에 이미 정의되어 있음)
- [ ] 통화 단위 명시 + 자동 환산
- [ ] CVR Z-score 룰 (yaml W-002, 미구현)
- [ ] daily_burn_rate 룰 (yaml C-004, 미구현)
- [ ] 채널별 임계값 override (예: 신규 매체는 더 느슨하게)
