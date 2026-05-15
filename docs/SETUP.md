# Setup

운영 환경 / 로컬 개발 환경 모두 동일 절차를 따릅니다.

## 1. Python + 의존성

Python **3.13+** 권장 (asyncio.TaskGroup, freezegun 호환). 가상환경 사용은 필수.

```bash
python -m venv venv

# 운영
./venv/Scripts/pip install -r requirements.txt

# 개발 (테스트 도구 포함)
./venv/Scripts/pip install -r requirements-dev.txt
```

## 2. Airbridge API 토큰

1. https://app.airbridge.io 로그인
2. 좌측 하단 Settings → Tokens (조직 권한 필요)
3. **Create new token** → 권한: Read 권한만 부여 (Write 불필요)
4. 발급된 토큰을 `.env`의 `AIRBRIDGE_API_TOKEN`에 입력

토큰은 만료가 없지만, **권한 검토는 분기마다** 수행 권장.

## 3. Slack 통합 — Webhook + Bot

운영은 두 종류 발송 경로를 함께 사용:

### 3-A. Severity 알림 + 4h Digest — Webhook (3채널)

1. Slack 워크스페이스 → Apps → **Incoming Webhooks** 추가
2. 운영 채널 3개 생성:
   - `#r팀-airbridge-mcp-critical` — 즉시 대응 필요한 알림
   - `#r팀-airbridge-mcp-warning` — 일반 모니터링 알림
   - `#r팀-airbridge-mcp-info` — Info 등급 알림 + 4h digest + monthly 리포트
3. 각 채널의 webhook URL을 `.env`에 입력:
   - `SLACK_WEBHOOK_CRITICAL`
   - `SLACK_WEBHOOK_WARNING`
   - `SLACK_WEBHOOK_INFO`

### 3-B. 일/주간 리포트 — Slack Bot (단일 채널 통합)

2026-05-15부터 일/주간 리포트는 **Bot 단일 채널 + 스레드 구조**로 발송 (텍스트 + 차트 batch + PDF 한 묶음).

1. Slack 워크스페이스 → **Create New App → From scratch**
2. **OAuth & Permissions** → Bot Token Scopes에 추가: `chat:write`, `files:write`, `mrkdwn`
3. **Install to Workspace** → 발급된 `xoxb-...` 토큰 복사
4. 발송할 채널을 만들고 봇 초대 (`/invite @airbridge-monitor`)
5. 채널 ID 복사 (UI 우클릭 → Copy link 끝의 `C0XXXXXX`)
6. `.env`에 입력:
   - `SLACK_BOT_TOKEN=xoxb-...`
   - `SLACK_BOT_CHANNEL=C0XXXXXX`
7. 검증: `./venv/Scripts/python scripts/smoke_slack_bot.py`

per-app별 다른 채널이 필요하면 `config/apps/{app}/secrets.yaml`의 `slack.bot_channel`로 override 가능.

**테스트 시 권장 워크플로**:
- `#r팀-airbridge-mcp-test-*` 테스트 채널을 먼저 생성 → 1주일 soak → 운영 채널로 교체

## 4. `.env` 항목별 의미

`.env.example`을 복사한 뒤 채워 넣습니다.

```bash
# === Airbridge REST API ===
AIRBRIDGE_APP_NAME=my-app                  # 대시보드 URL의 {APP_NAME}
AIRBRIDGE_API_TOKEN=xxxxxxxx               # 위 2단계에서 발급
# AIRBRIDGE_API_BASE=https://api.airbridge.io  # 변경 불필요
# AIRBRIDGE_API_LANG=ko                       # 응답 메시지 언어

# === 환경 구분 ===
ENV=local                                  # local / staging / prod
DRY_RUN=true                               # ⚠️ 운영 전환 시 false
APP_TIMEZONE=Asia/Seoul                    # quiet hours / 리포트 시각 기준

# === 알림 ===
SLACK_WEBHOOK_CRITICAL=https://hooks.slack.com/services/T_XXXX/B_XXXX/XXXX
SLACK_WEBHOOK_WARNING=https://hooks.slack.com/services/T_XXXX/B_XXXX/XXXX
EMAIL_FROM=alerts@company.com              # 이메일 디제스트 발신자
EMAIL_TO=marketing@company.com,alice@x.com # 콤마 구분 다수 가능

# === 스케줄 ===
COLLECTION_INTERVAL_HOURS=2                # 다음 사이클 예측에만 사용
DAILY_REPORT_TIME=09:00                    # KST 기준
WEEKLY_REPORT_DAY=Monday                   # daily 시각과 같이 발화

# === 스토리지 ===
STORAGE_BACKEND=sqlite:///./storage/local.db
# 운영: redis://prod-redis:6379  (다중 worker 시)

# === 비용 가드 ===
DAILY_API_CALL_LIMIT=500                   # 미구현 (참고용)
RUN_TIMEOUT_MINUTES=30                     # 한 사이클 강제 종료 임계

# === 백업 (선택) ===
# BACKUP_BUCKET=s3://my-bucket/airbridge-raw/
```

### `DRY_RUN` 토글 주의

- `DRY_RUN=true`: Slack/이메일 발송 안 함, 모든 메시지가 콘솔에 미리보기로 출력
- `DRY_RUN=false`: 실제 발송. 운영 채널로 교체 후 신중히 변경

테스트 / 첫 deploy 시는 반드시 `true`. 1주일 soak 후 false로 전환 권장.

## 5. 백엔드 선택: SQLite vs Redis

### SQLite (`sqlite:///./storage/local.db`)
- **권장 환경**: 단일 host에서 cron / Task Scheduler 1개로 실행
- 별도 인프라 불필요, 파일 1개
- 동시 writer 1개 제한 (parallel run을 같은 db에 쓰면 lock 충돌 가능)

### Redis (`redis://host:6379`)
- **권장 환경**: 다중 worker / 분산 환경 / staging+prod 공유
- 기능 모듈 자체는 동작하지만, 현재 코드의 Redis 백엔드 어댑터 미구현 (TODO)

운영 1단계에서는 SQLite로 시작 → 다중 instance 필요 시 Redis로 마이그레이션.

## 6. 검증

설정이 끝났으면 다음 순서로 확인:

```bash
# 1) REST 연결 (토큰 + 권한 확인)
./venv/Scripts/python scripts/test_mcp_connection.py
# ✅ 연결 성공 — metrics metadata response keys: ...

# 2) 단일 collector (UA만, baseline + 현재 1주)
./venv/Scripts/python scripts/run_once.py --agent ua

# 3) 전체 사이클 (DRY_RUN)
./venv/Scripts/python scripts/run_once.py --agent full
# 콘솔에 [DRY_RUN/CRITICAL] / [DRY_RUN/WARNING] 미리보기

# 4) (선택) API 토큰 없이 룰셋만 검증
./venv/Scripts/python scripts/run_with_fixtures.py
```

`run_with_fixtures.py`는 `tests/fixtures/`의 가짜 데이터를 사용하므로 토큰 불필요. 룰셋 / 메시지 포맷 / 리포트 템플릿 변경 후 빠른 검증에 유용합니다.

## 7. 운영 yaml config (운영팀이 직접 편집)

`config/` 아래 4개 파일이 yaml-driven (코드 변경 없이 수정 가능):

| 파일 | 용도 | 편집 빈도 |
|---|---|---|
| `kpi.yaml` | D1/D7/D30 ROAS, CPI 등 KPI 목표값. TYPE별 차등(NU/RT/Pre-NU) 지원 | 분기마다 |
| `campaign_types.yaml` | 캠페인 명명 규약 → TYPE 분류 (NU/RT/Pre-NU/Boosting/등) | 명명 규약 변경 시 |
| `ltv.yaml` | 채널별 D7→D180 multiplier (LTV forecast용) | 운영 ~6개월 후 매체사 가이드 따라 갱신 |
| `channels.yaml` | UA/BR/SAN 채널 분류 (참고용 — 코드가 일부만 사용) | 신규 매체 추가 시 |

`thresholds.yaml`은 현재 dead config — 룰 변경은 코드 직접 수정 ([THRESHOLDS](THRESHOLDS.md)).

## 8. 다음 단계

- [RUNBOOK](RUNBOOK.md) — 스케줄 등록, 장애 대응
- [JUDGMENT_CRITERIA](JUDGMENT_CRITERIA.md) — 룰 수식·임계값 상세 (마케팅 협의용)
- [MARKETING_BRIEF](MARKETING_BRIEF.md) — 마케팅 담당자 협의용 브리프
- [THRESHOLDS](THRESHOLDS.md) — 룰 임계값 튜닝 (운영 1주일 후 권장)
