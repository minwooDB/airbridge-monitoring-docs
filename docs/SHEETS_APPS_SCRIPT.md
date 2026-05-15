# Google Sheets 연동 — Apps Script 셋업 (GCP 불필요)

마케터 본인 Google 계정 권한만으로 시트에 일/주간 리포트 데이터를 자동 적재.
**GCP 프로젝트 / Sheets API / 서비스 계정 모두 불필요.**

## 동작 흐름

```
[QA PC]                                  [Google Drive 클라우드]      [Google Sheet]
orchestrator → 일/주간 리포트 생성 시
  → exports/{app}-{type}-latest.json    ─Drive 데스크톱 sync─→  My Drive/.../  ─→ Apps Script (1일 1회)
  → exports/{app}-{type}-{date}.json                                              ↓
                                                                              시트 누적 업데이트
```

**핵심**: 우리 시스템은 Drive 동기화 폴더에 JSON을 떨굴 뿐. Drive 데스크톱 앱이
파일을 클라우드에 자동 sync. 시트 Apps Script가 sync된 JSON을 읽어 행 추가.

---

## 셋업 (1회, ~20분)

### 1) Google Drive 데스크톱 설치

https://www.google.com/drive/download/ → Windows 버전 → 회사 Google 계정 로그인.
동기화 폴더 경로 확인 (보통 `G:\My Drive\` 또는 `C:\Users\<you>\My Drive\`).

### 2) Drive 내 export 폴더 생성

```
G:\My Drive\
  └ Airbridge\
      └ exports\                  ← 우리 시스템이 JSON을 자동 떨굴 폴더
```

### 3) 대시보드에서 export 활성화

http://127.0.0.1:8765/apps/<app_name> → 🔐 카드:

| 필드 | 값 |
|---|---|
| 📂 리포트 JSON export 활성화 | **사용** |
| 📂 Export 경로 | `G:/My Drive/Airbridge/exports` |

저장.

### 4) Google Sheet 만들기

빈 시트 1개 생성. 이름은 자유 (예: "Airbridge Daily Report — 더 스타라이트").

### 5) Apps Script 추가

시트 화면에서 **확장 프로그램 → Apps Script**. 열린 편집기에 아래 코드 붙여넣기.

```javascript
/**
 * Airbridge 일/주간 리포트 → 시트 동기화.
 * Drive에 sync된 JSON을 읽어 'Daily' / 'Weekly' / 'Summary' 시트에 행 추가.
 */

// 스프레드시트 이름에서 app_name을 자동 추출.
// 권장 이름 패턴 (셋 중 아무거나):
//   "airbridge-adjustments-thestarlightkr"
//   "airbridge-thestarlightkr"
//   "Airbridge Monitor — thestarlightkr"  (em-dash 구분)
//   "thestarlightkr"                       (앱 이름만)
// 그 외 이름이면 시트 이름 통째로 app_name으로 간주 (fallback).
function _resolveAppName() {
  const title = SpreadsheetApp.getActiveSpreadsheet().getName().trim();
  const PREFIXES = ['airbridge-adjustments-', 'airbridge-monitor-', 'airbridge-'];
  const low = title.toLowerCase();
  for (const p of PREFIXES) {
    if (low.startsWith(p)) return title.substring(p.length).trim();
  }
  const m = title.match(/[—–]\s*(\S+)\s*$/);
  if (m) return m[1].trim();
  return title.replace(/\s+/g, '');
}

const APP_NAME = _resolveAppName();

function pullAirbridgeDaily() {
  pull_(`${APP_NAME}-daily-latest.json`, 'Daily');
}

function pullAirbridgeWeekly() {
  pull_(`${APP_NAME}-weekly-latest.json`, 'Weekly');
}

function pull_(fileName, sheetName) {
  const files = DriveApp.getFilesByName(fileName);
  if (!files.hasNext()) {
    Logger.log(`Drive에서 파일 못 찾음: ${fileName}`);
    return;
  }
  const data = JSON.parse(files.next().getBlob().getDataAsString());

  // 1) Summary 시트 — 최신 합계 1행으로 갱신
  writeSummarySheet_(data);

  // 2) Daily/Weekly 시트 — 일별/주차별 행 누적
  writeRowsSheet_(data, sheetName);

  // 3) 인사이트 시트 — Cross-Channel Insights 텍스트
  writeInsightsSheet_(data);
}

function writeSummarySheet_(data) {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const sheet = ss.getSheetByName('Summary') || ss.insertSheet('Summary');
  sheet.clear();
  const s = data.summary || {};
  sheet.appendRow(['Updated', data.generated_at]);
  sheet.appendRow(['Period', `${data.period?.from} ~ ${data.period?.to}`]);
  sheet.appendRow(['']);   // 빈 줄 (Apps Script는 빈 배열 거부 → 빈 문자열 1개)
  sheet.appendRow(['Metric', 'Value']);
  sheet.appendRow(['Total Cost (₩)',  s.total_cost]);
  sheet.appendRow(['Total Installs',  s.total_installs]);
  sheet.appendRow(['Total Revenue (₩)', s.total_revenue]);
  sheet.appendRow(['CPI (₩)',         s.blended_cpi]);
  sheet.appendRow(['ROAS (%)',         s.blended_roas]);
  sheet.appendRow(['LTVA ROAS (%)',    s.blended_ltva_roas]);
  sheet.appendRow(['D1 Retention (%)', s.blended_d1_retention]);
  sheet.appendRow(['D7 Retention (%)', s.blended_d7_retention]);
  // 알림 카운트
  const c = data.anomaly_counts || {};
  sheet.appendRow(['']);   // 빈 줄 (Apps Script는 빈 배열 거부 → 빈 문자열 1개)
  sheet.appendRow(['Critical alerts', c.critical || 0]);
  sheet.appendRow(['Warning alerts',  c.warning  || 0]);
  sheet.appendRow(['Info alerts',     c.info     || 0]);
}

function writeRowsSheet_(data, sheetName) {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const sheet = ss.getSheetByName(sheetName) || ss.insertSheet(sheetName);
  const COLS = [
    'event_date', 'channel', 'platform', 'type', 'country', 'product',
    'cost', 'installs', 'revenue',
    'CPI', 'D1_ROAS', 'D7_ROAS', 'D1_ARPU',
    'D1_retention', 'D7_retention',
    'LTVA_ROAS', 'campaign',
  ];
  // 헤더가 없으면 생성
  if (sheet.getLastRow() === 0) {
    sheet.appendRow(COLS);
  }
  // 같은 (event_date, channel, campaign, platform) 조합이 이미 있으면 최신 값으로 덮어씀.
  // 코호트 메트릭(D1/D7/D30 ROAS, LTVA, D1 ARPU, 리텐션)은 시간이 지나며 성숙되므로
  // 매 사이클마다 그 row를 최신 cohort 값으로 갱신해야 함. 시점별 스냅샷 보존 안 함
  // (라이프타임 단계로 보는 게 분석 의도라 최신 성숙값만 의미 있음).
  const existing = sheet.getDataRange().getValues();
  const headerRow = existing[0];
  const keyIdx = {
    event_date: headerRow.indexOf('event_date'),
    channel: headerRow.indexOf('channel'),
    campaign: headerRow.indexOf('campaign'),
    platform: headerRow.indexOf('platform'),
  };
  const rowIdxByKey = {};
  for (let i = 1; i < existing.length; i++) {
    const k = [
      existing[i][keyIdx.event_date],
      existing[i][keyIdx.channel],
      existing[i][keyIdx.campaign],
      existing[i][keyIdx.platform],
    ].join('|');
    rowIdxByKey[k] = i + 1;   // sheet rows are 1-indexed
  }

  const rows = data.ua_rows || [];
  for (const r of rows) {
    const k = [r.event_date, r.channel, r.campaign, r.platform].join('|');
    const values = [
      r.event_date, r.channel, r.platform, r.type, r.country, r.product,
      r.cost, r.installs, r.revenue,
      r.cpi, r.d1_roas, r.d7_roas, r.d1_arpu_net,
      r.d1_retention, r.d7_retention,
      r.forecast_d180_roas, r.campaign,
    ];
    if (rowIdxByKey[k]) {
      // 기존 row 덮어쓰기 — 코호트 성숙 반영
      sheet.getRange(rowIdxByKey[k], 1, 1, values.length).setValues([values]);
    } else {
      sheet.appendRow(values);
      rowIdxByKey[k] = sheet.getLastRow();
    }
  }
}

function writeInsightsSheet_(data) {
  // Adjustments 탭과 같은 row-based 누적 포맷 (2026-05-15 변경).
  // (date, source, type, dimension, target, severity, summary, recommendation) 8컬럼.
  // dedup key = (date, source, type, target). 같은 키는 skip → 같은 인사이트가
  // 사이클마다 중복 누적되지 않음.
  // anomalies(매 사이클 발화) + insights(weekly cross-channel) 둘 다 같은 시트에
  // 누적 → 마케터가 date/source/dimension 필터로 매체별·기간별 보기 가능.
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const sheet = ss.getSheetByName('Insights') || ss.insertSheet('Insights');
  const COLS = ['date', 'source', 'type', 'dimension', 'target',
                'severity', 'summary', 'recommendation'];
  if (sheet.getLastRow() === 0) sheet.appendRow(COLS);

  const existing = sheet.getDataRange().getValues();
  const headerRow = existing[0];
  const idx = {
    date:   headerRow.indexOf('date'),
    source: headerRow.indexOf('source'),
    type:   headerRow.indexOf('type'),
    target: headerRow.indexOf('target'),
  };
  const seenKeys = new Set();
  for (let i = 1; i < existing.length; i++) {
    seenKeys.add([
      existing[i][idx.date], existing[i][idx.source],
      existing[i][idx.type], existing[i][idx.target],
    ].join('|'));
  }

  const date = (data.generated_at || '').substring(0, 10);

  // 1) anomalies → 알림 row
  (data.anomalies || []).forEach(a => {
    const dimTarget = _extractDimensionTarget_(a.entity);
    const type = a.metric || a.axis || 'unknown';
    const k = [date, 'anomaly', type, dimTarget[1]].join('|');
    if (seenKeys.has(k)) return;
    sheet.appendRow([
      date, 'anomaly', type, dimTarget[0], dimTarget[1],
      a.severity || '', a.rule || '', a.suggested_action || '',
    ]);
    seenKeys.add(k);
  });

  // 2) insights — Cross-Channel (weekly에서 채워짐)
  (data.insights || []).forEach(i => {
    const target = i.target || i.channel || '';
    const dim = target ? 'channel' : 'global';
    const k = [date, 'insight', i.type, target].join('|');
    if (seenKeys.has(k)) return;
    sheet.appendRow([
      date, 'insight', i.type || '', dim, target,
      'Info', i.summary || '', i.recommendation || '',
    ]);
    seenKeys.add(k);
  });
}

function _extractDimensionTarget_(entity) {
  // anomaly.entity는 axis/룰마다 형태가 달라 normalize 필요.
  // 채널 기반이 가장 흔함 → channel + (campaign / platform) 결합.
  if (!entity || typeof entity !== 'object') return ['global', ''];
  if (entity.channel) {
    let target = String(entity.channel);
    if (entity.campaign) target += ' / ' + entity.campaign;
    if (entity.platform) target += ' / ' + entity.platform;
    return ['channel', target];
  }
  // top/bottom pair (Efficiency_Gap)
  if (entity.top && entity.bottom) {
    return ['channel-pair', entity.top + ' ↔ ' + entity.bottom];
  }
  // app-level (data quality 등)
  if (entity.app) return ['global', String(entity.app)];
  // fallback — 첫 키값
  const keys = Object.keys(entity);
  if (keys.length === 0) return ['global', ''];
  return [keys[0], String(entity[keys[0]])];
}

// ===== Adjustments 탭 → JSON export (Phase E.6) =====
// 마케터가 'Adjustments' 시트에 적은 조정사항을 actions JSON으로 Drive에 떨굼.
// 다음 daily/weekly 리포트 생성 시 우리 시스템이 이 파일을 읽어 Gemini AI 인사이트의
// 히스토리 컨텍스트로 사용 — "어제 권고 → 오늘 이행 → 결과" 추적.
function pushAdjustmentsAsJson() {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const sheet = ss.getSheetByName('Adjustments');
  if (!sheet) { Logger.log('Adjustments 탭이 없음'); return; }
  const range = sheet.getDataRange().getValues();
  if (range.length < 2) { Logger.log('Adjustments 데이터 없음 (헤더만)'); return; }

  const header = range[0].map(h => String(h).trim().toLowerCase());
  const idx = {
    date:      header.indexOf('date'),
    dimension: header.indexOf('dimension'),
    target:    header.indexOf('target'),
    action:    header.indexOf('action'),
    author:    header.indexOf('author'),
    notes:     header.indexOf('notes'),
  };

  const actions = [];
  for (let i = 1; i < range.length; i++) {
    const row = range[i];
    if (!row[idx.date] || !row[idx.action]) continue;   // 필수 누락 행 스킵
    actions.push({
      date:      formatDate_(row[idx.date]),
      dimension: idx.dimension >= 0 ? String(row[idx.dimension] || '') : '',
      target:    idx.target    >= 0 ? String(row[idx.target]    || '') : '',
      action:    String(row[idx.action]),
      author:    idx.author    >= 0 ? String(row[idx.author]    || '') : '',
      notes:     idx.notes     >= 0 ? String(row[idx.notes]     || '') : '',
    });
  }

  const payload = {
    app_name: APP_NAME,
    generated_at: new Date().toISOString(),
    actions: actions,
  };
  const fileName = `${APP_NAME}-actions.json`;
  const content = JSON.stringify(payload, null, 2);

  const existing = DriveApp.getFilesByName(fileName);
  if (existing.hasNext()) {
    existing.next().setContent(content);   // overwrite
  } else {
    // daily 파일이 있는 같은 폴더에 만들기
    const ref = DriveApp.getFilesByName(`${APP_NAME}-daily-latest.json`);
    if (ref.hasNext()) {
      ref.next().getParents().next().createFile(fileName, content, MimeType.PLAIN_TEXT);
    } else {
      DriveApp.createFile(fileName, content, MimeType.PLAIN_TEXT);
    }
  }
  Logger.log(`actions export 완료: ${actions.length}건`);
}

function formatDate_(v) {
  if (Object.prototype.toString.call(v) === '[object Date]') {
    return Utilities.formatDate(v, Session.getScriptTimeZone(), 'yyyy-MM-dd');
  }
  return String(v).trim();
}
```

### 6) 트리거 설정 (총 3개)

Apps Script 편집기 좌측 **⏰ 트리거** → **트리거 추가**를 3번 반복:

| # | 실행할 함수 | 이벤트 소스 | 트리거 유형 | 시간 |
|---|---|---|---|---|
| 1 | `pullAirbridgeDaily`     | 시간 기반 | 일별 타이머 | 오전 10시–11시 (daily 09:30 KST 후) |
| 2 | `pullAirbridgeWeekly`    | 시간 기반 | 주별 타이머 → 월요일 | 오전 10시–11시 |
| 3 | `pushAdjustmentsAsJson`  | 시간 기반 | 시간 타이머 | **1시간마다** (조정사항 자주 반영) |

3번 함수는 'Adjustments' 탭이 비어 있어도 안전 (헤더만 있으면 로그만 남기고 끝).

---

## 결과

시트에 자동 생성되는 탭 3개:

| 탭 | 내용 | 누적 방식 |
|---|---|---|
| **Summary** | 최신 핵심 지표 (CPI / ROAS / LTVA / 리텐션 + 알림 카운트) | 매번 덮어쓰기 |
| **Daily** / **Weekly** | 일자/주차별 row. cohort 메트릭 시간 지나며 갱신 | overwrite-by-key (cohort 성숙 반영) |
| **Insights** | (date · source · type · dimension · target · severity · summary · recommendation) 8컬럼 row 누적. anomalies + cross-channel insights 모두 | append + dedup-by-(date,source,type,target) |

**Insights 탭 활용** (2026-05-15 변경 — 기존 clear 후 덮어쓰기에서 누적형으로):
- `date` 필터로 특정 날짜 인사이트만 조회
- `dimension=channel` 필터로 매체별 분리, `target=moloco` 등으로 매체 단위 시계열
- `source=anomaly` 는 매 사이클 발화 알림, `source=insight`는 weekly cross-channel
- Adjustments 탭의 row 형식과 동일 — 마케터가 같은 방식으로 다룰 수 있음

시트에서 차트 만들기:
1. Daily 탭 → 컬럼 선택 (event_date + CPI) → 삽입 → 차트 → line chart
2. 자동으로 일별 추세 그래프

---

## 동작 확인

대시보드의 ⏰ "지금 1회 실행" 버튼으로 사이클 강제 → 일/주간 리포트 생성 시점에 export 트리거. Apps Script도 수동 실행 가능 (편집기 상단 ▶ 버튼).

---

## 문제 해결

| 증상 | 원인 / 해결 |
|---|---|
| Apps Script가 파일 못 찾음 | Drive 데스크톱 sync 완료 대기. 시트 → 파일 → 페이지 새로고침 후 재시도 |
| 데이터 중복 누적 | seenKeys 로직 미작동 — Apps Script 로그 확인 (`보기 → 로그`) |
| `DriveApp 권한 요청` 화면 | 첫 실행 시 권한 승인 필요 — 본인 Google 계정 사용 |
| export 파일 자체가 안 생김 | 대시보드의 `export.enabled` 체크 + `output_dir` 확인 |

---

# Phase E.6 — Adjustments 탭 → 우리 시스템으로 (액션 히스토리)

마케터가 시트의 ``Adjustments`` 탭에 조정사항(권고 이행, 예산 변경, 정지 등)을
입력해 두면, Apps Script가 이를 ``{app}-actions.json``으로 Drive 폴더에 export.
다음 daily/weekly 리포트 생성 시 우리 시스템이 그 JSON을 읽어 Gemini 인사이트의
**히스토리 컨텍스트**로 활용 — "어제 권고 → 오늘 이행 → 결과" 추적.

## 통합 흐름 (한 Google Sheet에서 운영)

**중요**: ``Adjustments`` 탭은 가능한 한 **기존 리포트 시트와 같은 Google Sheet 안에** 두세요.
그래야 마케터가 한 시트만 열어도 [자동 적재된 리포트] + [본인이 적은 조정사항]을
한 화면에서 보고, AI도 두 가지를 한 번에 입력으로 받습니다.

```
한 Google Sheet
├─ README          (선택, xlsx 템플릿 가져오면 자동 포함)
├─ Summary         ← Apps Script pullAirbridgeDaily/Weekly 자동
├─ Daily           ← 일자별 row 누적, 마케터가 직접 차트 추가 가능
├─ Weekly          ← 주차별 누적
├─ Insights        ← Cross-Channel Insights 자연어 요약
└─ Adjustments     ← 마케터 직접 입력 (date / dimension / target / action / author / notes)

         ↓ Apps Script 트리거 (시간별/일별)

Drive 동기화 폴더에 JSON 두 종류 떨어짐:
   {app}-daily-YYYY-MM-DD.json   ← Summary/Daily 탭이 받아온 리포트 (Phase D.1)
   {app}-actions.json            ← Adjustments 탭 → JSON export (Phase E.6)

         ↓ 우리 시스템이 다음 daily/weekly 리포트 생성 시 둘 다 읽음

Gemini 프롬프트 = [시스템 룰] + [최근 N일 리포트 + ai_insight] + [최근 N일 조정사항] + [오늘 데이터]
   → 같은 응답에서 "어제 권고 vs 실제 이행 vs 오늘 결과"를 통합 분석
```

AI가 둘을 어떻게 연결하는지는 시스템 프롬프트(``agents/alerting/ai_insights.py``)의
"히스토리 활용 규칙" 섹션 참고:
- 이행된 권고는 효과만 평가하고 반복 X
- 미이행 권고는 ``[이행 대기]`` 표시 후 유지
- 이행했는데 결과 악화면 원인 추정 + 대안 제시

### 1) Adjustments 탭 추가

시트에 새 탭 **``Adjustments``** 생성. 1행은 헤더로 다음 6개 컬럼 고정:

| date | dimension | target | action | author | notes |
|---|---|---|---|---|---|
| 2026-05-14 | channel | Moloco | 예산 -20% 반영 | mwlee | 어제 권고 #1 이행 |
| 2026-05-14 | creative | NU_Female_v3 | 신규 3종 배포 | mwlee | CTR 회복 시도 |
| 2026-05-13 | channel | Appier | 일시 정지 | mwlee | 3일 연속 ROAS 저하 |

- ``date``는 ``YYYY-MM-DD`` 형식 (필수). ``action``도 필수.
- 나머지 컬럼은 옵션 — 비워둬도 OK.
- 행 추가는 자유롭게, 정렬 불필요 (우리 시스템이 최신순 정렬).

### 2) Apps Script 코드

`pushAdjustmentsAsJson` 함수는 **위 셋업의 5) Apps Script 추가 코드 블록에 이미 포함**되어 있습니다.
별도로 붙여넣을 필요 없이, 위 코드를 그대로 사용하면 됩니다.

### 3) 트리거

위 셋업의 6) 트리거 표에 `pushAdjustmentsAsJson`(시간 타이머, 1시간마다) 항목이 이미 포함되어 있습니다.

### 4) 동작 확인

1. Adjustments 탭에 1행이라도 추가
2. Apps Script 편집기 상단 함수 드롭다운에서 ``pushAdjustmentsAsJson`` 선택 → ▶ 실행
3. 같은 Drive 폴더에 ``{app}-actions.json`` 생성됐는지 확인
4. 다음 daily 리포트에 Gemini 응답이 그 액션을 참조하는지 확인 (예: "어제 Moloco -20% 이행, CPI 8.5k로 안정 → 추가 5% 축소 권장")

### 5) 트러블슈팅

| 증상 | 해결 |
|---|---|
| actions.json이 안 생김 | Adjustments 탭에 date/action 컬럼이 채워졌는지, Apps Script 로그(보기 → 로그) 확인 |
| 우리 시스템이 안 읽음 | Drive 동기화 폴더(``EXPORT_OUTPUT_DIR``)와 actions.json이 같은 폴더인지 확인 |
| 날짜 형식 오류 | ``date`` 셀이 진짜 날짜 타입이거나 ``YYYY-MM-DD`` 텍스트여야 함 |
