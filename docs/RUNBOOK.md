# Runbook

운영 단계의 일상 작업 + 장애 대응 절차.

## 1. 스케줄러 등록

### Windows (Task Scheduler)

1. Task Scheduler 열기 → **Create Basic Task**
2. 이름: `Airbridge Monitoring`
3. Trigger: **Daily** → Recur every 1 day, **Repeat task every 2 hours, for a duration of 1 day**
4. Action: **Start a program**
   - Program: `C:\dev\airbridge-monitoring\venv\Scripts\python.exe`
   - Arguments: `scripts/run_scheduled.py`
   - Start in: `C:\dev\airbridge-monitoring`
5. Conditions → **Wake the computer to run this task** 활성화
6. Settings → **Run task as soon as possible after a scheduled start is missed** 활성화

### Linux (cron)

```bash
# crontab -e
0 */2 * * * cd /opt/airbridge-monitoring && /opt/airbridge-monitoring/venv/bin/python scripts/run_scheduled.py >> /var/log/airbridge.log 2>&1
```

### 시각 매칭 주의

- 09:00 KST 사이클이 **반드시 발생**해야 daily 리포트가 나갑니다.
- 짝수 시간 시작 (00:00, 02:00, ..., 22:00 KST) 권장 — 09:00 사이에 사이클이 들어가도록 09:00 주변에 추가 보정 trigger 검토
- 또는 09:00에 별도 트리거 1회 추가:
  ```
  0 9 * * * cd /opt/airbridge-monitoring && /opt/airbridge-monitoring/venv/bin/python scripts/run_scheduled.py
  ```

## 2. 로그 / 출력 위치

| 종류 | 위치 |
|------|------|
| 표준 출력 (DRY_RUN 미리보기 포함) | 스케줄러 로그 (cron: `/var/log/airbridge.log`, Windows: Task Scheduler History) |
| Slack 발송 실패 | logger.exception 출력 — 스케줄러 로그에서 `Slack send failed` 검색 |
| SQLite 데이터베이스 | `STORAGE_BACKEND` 경로 (기본 `./storage/local.db`) |
| 메타데이터 캐시 | `cache/mcp_metadata.json` (24h TTL) |
| Run 요약 | `runs` 테이블의 `(run_id, "_summary")` |

`runs` 테이블 직접 조회 (트러블슈팅용):

```bash
sqlite3 storage/local.db
> SELECT run_id, axis, saved_at FROM runs ORDER BY saved_at DESC LIMIT 20;
> SELECT key, sent_at FROM alert_history ORDER BY sent_at DESC LIMIT 50;
```

## 3. 장애 시나리오별 대응

### 🔴 모든 collector 실패

**증상**: Slack에 `🔴 [SYSTEM] 모든 수집 에이전트 실패` 수신.

**원인 우선순위**:
1. **API 토큰 만료/무효화** — `python scripts/test_mcp_connection.py` 실행해 401 확인
2. **Airbridge 서비스 장애** — https://status.airbridge.io
3. **네트워크 / 방화벽** — `curl https://api.airbridge.io/dataspec/v2/...` 시도
4. **app_name 변경** — `.env`의 `AIRBRIDGE_APP_NAME`이 대시보드와 일치하는지

**대응**:
- 토큰 무효 → 새 토큰 발급 (SETUP.md 2단계) → `.env` 업데이트 → 다음 사이클에서 자동 복구
- 서비스 장애 → 복구 대기. **알림은 모든 사이클마다 발송** (dedup 우회) — 너무 시끄러우면 `DRY_RUN=true` 임시 적용
- 네트워크 → 인프라팀 확인

### 🔴 분석 파이프라인 실패

**증상**: Slack에 `🔴 [SYSTEM] 분석 파이프라인 실패: ...` 수신.

**원인**: AnomalyDetector / TrendAnalyzer / Comparator 중 하나에서 예외. 보통 collector가 새로운 응답 shape을 내거나, 베이스라인 데이터가 손상된 경우.

**대응**:
- 로그에서 stack trace 확인 → 어느 analyzer에서 실패했는지 파악
- `runs` 테이블에서 직전 사이클의 collector 출력 확인:
  ```sql
  SELECT axis, payload FROM runs WHERE run_id = (SELECT MAX(run_id) FROM runs);
  ```
- 입력 shape 변경이면 → 해당 collector의 `_transform`에 가드 추가 후 재배포
- 베이스라인 손상이면 → `alert_history` 또는 `runs`의 손상 row 삭제

### 🟡 알림이 너무 많거나 너무 적음

**너무 많음**: 6h dedup이 작동하지 않음 → 같은 (axis, entity, metric) 키가 매번 다르게 생성되는지 확인. 보통 entity dict의 키 순서나 None 처리 변경 시 발생.

**너무 적음**: 임계값이 너무 보수적이거나, dedup 윈도우가 너무 길거나, 통화 단위 미스매치 (USD 앱에서 `cost > 100_000` 거의 트리거 안 됨 — [THRESHOLDS](THRESHOLDS.md) 참고).

**튜닝**:
- **임시 음소거** (긴급): `DRY_RUN=true`로 변경 → 알림 중지 (모든 메시지가 콘솔 미리보기로 전환)
- **임계값 조정**: `agents/analyzers/anomaly_detector.py`의 하드코딩된 숫자 직접 수정 (현재 `thresholds.yaml`은 사용 안 됨 — [THRESHOLDS](THRESHOLDS.md))
- **특정 채널 무시**: 임시로 `config/channels.yaml`에서 채널 제외 — 단 코드는 channels.yaml도 일부만 사용, 각 collector의 하드코딩 리스트 (`UA_CHANNELS`, `BR_CHANNELS`)도 같이 수정 필요

### 🟡 SQLite lock 충돌

**증상**: `sqlite3.OperationalError: database is locked`

**원인**: 다중 worker가 같은 db에 동시 write.

**대응**:
- 단기: 스케줄러 trigger 1개로 줄이고 모니터링
- 장기: Redis 백엔드로 마이그레이션 (현재 미구현 — STORAGE_BACKEND adapter 추가 필요)

### 🟡 Slack webhook 불통 (#critical / #warning / #info / digest)

**증상**: 로그에 `Slack send failed` 반복.

**원인**:
1. Webhook URL revoke (Slack 워크스페이스 측에서 무효화)
2. 채널 삭제 / 봇 추방
3. Rate limit (분당 1건 권장)

**대응**:
- Slack 앱 설정에서 webhook 재발급 → `.env` 업데이트
- 채널 복구 또는 다른 채널로 재발급
- Rate limit는 dispatcher의 dedup으로 보통 회피 가능 — 문제 지속 시 발화량 자체를 줄일 것

### 🟡 Slack Bot 통합 발송 실패 (일/주간 리포트)

**증상**: 일/주간 리포트 채널에 root 헤더만 뜨고 차트/PDF 누락 OR root조차 안 옴.

**원인**:
1. `SLACK_BOT_TOKEN` 만료 / 권한 부족 (`chat:write`, `files:write`)
2. `SLACK_BOT_CHANNEL` 미지정 또는 봇이 채널에 invited 안 됨
3. Block Kit blocks가 50개 한도 초과 또는 한 section이 3000자 초과
4. 차트 PNG 사이즈 한도 초과 (드물지만 가능)

**대응**:
- `scripts/smoke_slack_bot.py` 실행해 토큰/채널 연결 확인
- 채널 ID(`C0XXXXXX`) 다시 확인 — UI 우클릭 → Copy link에서 추출
- 봇이 채널에 invited 됐는지 확인 (`/invite @airbridge-monitor`)
- blocks 갯수 초과는 `_render_blocks`가 50으로 자동 제한, section 길이는 ~2900자에서 자동 split

## 4. 운영 모니터링 (모니터링의 모니터링)

시스템 자체가 죽으면 알림이 안 와서 모름. 외부에서 점검 권장:

### Heartbeat (Dead-man-switch)

- 매 사이클 마지막에 `runs` 테이블에 `_summary` row가 생김
- **외부에서 N시간(예: 6h)마다** sqlite를 읽어 `MAX(saved_at)` 확인
- 너무 오래되면 별도 채널(예: `#r팀-airbridge-mcp-system`)로 알림
- 간단한 cronjob 예시:
  ```bash
  0 * * * * cd /opt/airbridge-monitoring && python -c "
  import sqlite3, time
  conn = sqlite3.connect('storage/local.db')
  age_h = (time.time() - conn.execute('SELECT MAX(saved_at) FROM runs').fetchone()[0])/3600
  if age_h > 6: print(f'STALE: {age_h:.1f}h')
  "
  ```

### 디스크 사용량

- `runs` 테이블이 무한 증가 — 30일 이상 된 row 정기 삭제 권장 (현재 미구현):
  ```sql
  DELETE FROM runs WHERE saved_at < datetime('now', '-90 days');
  ```
- `alert_history`는 `prune_alert_history(days=30)` 메서드 있음 — 아직 호출되는 곳 없음. 추가 권장.

## 5. 알림 임시 음소거

긴급 상황(시연, 데모, 예정된 이슈) 시:

```bash
# 옵션 A: DRY_RUN 모드로 전환 (가장 빠름)
# .env에서 DRY_RUN=true → 다음 사이클부터 콘솔 미리보기만

# 옵션 B: 스케줄러 일시 정지
# Windows: Task Scheduler → 우클릭 → Disable
# Linux: crontab -e 에서 해당 줄 주석

# 옵션 C: webhook 환경변수 삭제 (특정 severity만)
# .env에서 SLACK_WEBHOOK_WARNING= (빈 값) → warning만 stdout으로

# 옵션 D: Slack Bot 발송만 차단 (일/주간 리포트만 멈추기)
# .env에서 SLACK_BOT_TOKEN= (빈 값) → digest/anomaly는 webhook 그대로,
# 일/주간만 graceful skip
```

복구 시 역순.

## 6. 정기 점검 체크리스트

**일간** (자동화 권장):
- [ ] 직전 24h `runs` 카운트 ≥ 12건 (2h × 12 = 24h)
- [ ] System critical 발화 0건
- [ ] Slack 채널에 메시지 정상 도착

**주간**:
- [ ] 디스크 사용량 (storage/, cache/, logs/) 점검
- [ ] 알림 노이즈/누락 비율 검토 → 임계값 튜닝 필요성 평가
- [ ] `data_quality_flags`의 SAN 만료 임박 체크 → 매체 콘솔 확인

**월간**:
- [ ] `monthly_backup.py` 실행 → S3/외부 저장소에 raw export 백업
- [ ] `runs` / `alert_history` 90일 이전 row 삭제
- [ ] **장기 라이브 타이틀: Drive export JSON archive** —
      `./venv/Scripts/python scripts/archive_old_exports.py --app {app} --days 60`
      (60일 이전 daily/weekly JSON을 `archive/{YYYY-MM}/`로 이동. `latest.json`과
      `actions.json`은 항상 보존)
- [ ] 토큰 만료 / 권한 검토
- [ ] 신규 매체 추가 / 종료 매체 제거 (`channels.yaml` + collector 코드)

## 7. 장기 라이브 타이틀 운영 (1년+ 누적)

**Drive export JSON 누적 정책**:
- 일별 1개 + 주별 1개 = 일 평균 ~2개 파일, 1년 ~600개. 한 폴더에 다 쌓이면 무거움.
- **월별 archive 권장**: `archive_old_exports.py` 매월 1일 자동 실행 → 60일 이전
  파일을 `{output_dir}/archive/{YYYY-MM}/`로 이동.
- `latest.json` / `actions.json`은 archive 안 됨 (Apps Script가 매일 사용).
- AI 인사이트의 history N개 컨텍스트는 최근 N개 파일만 lookup하므로 archive 영향 X.

**분석 시 archive 폴더 활용**:
- `archive/2025-09/` 폴더 열면 9월 일자별 snapshot 모두 그대로 — DataStudio /
  BigQuery 등에 batch upload 가능.
- 동일 스키마(`schema_version: 1.0`) 유지 — 옛 데이터도 호환.

**storage/local.db 정리**:
- runs / alert_history 90일 이전 row 정기 삭제 (수동, 또는 cron).
  ```sql
  DELETE FROM runs WHERE saved_at < datetime('now', '-90 days');
  DELETE FROM alert_history WHERE sent_at < datetime('now', '-90 days');
  VACUUM;
  ```

**raw export 보관 (월 1회)**:
- `monthly_backup.py` 실행 → `monthly_backups/{YYYY-MM}/` 에 raw CSV 저장.
- 외부 저장소(S3/GCS) 동기화는 별도 cron 권장.
