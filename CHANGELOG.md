# Changelog

이 저장소의 의미 있는 변경 이력. 최신이 위.

---

## 2026-05-15 (오늘) — 발송/표 정렬/AI 안정화 + BR retention 제거 + Media 등급 폐지 + UA retention 실 채움

| 분류 | 변경 | Commit |
|---|---|---|
| **fix** | **UA D1/D7 retention 실 채움** — 콘솔 saved report config 조회로 실 파라미터(`app_installs`/`any_event`/`return_on`) 정렬 + v5 응답 구조(`data.rows[].total.values[]`) 파싱 재작성. 273/320 rows 채워짐 (google.adwords D1 28.4%/D7 20.5% 등) | `9571d3d` |
| feat | 장기 라이브 타이틀용 Drive export 월별 archive 스크립트 + RUNBOOK §7 운영 가이드 | `e054577` |
| feat | 표 가시성 — KRW/카운트 한국어 단위 압축 (₩232M → 2.32억₩), 컬럼 폭 축소 | `44b6244` |
| docs | Sheets Insights 탭을 row 누적 + dedup 형식(8컬럼)으로 재설계 — Adjustments와 같은 구조 | `d26d381` |
| feat | MEDIA × OS → **OS × 매체 그룹핑** (▾ OS → └ 매체). 캠페인 토큰 기반(MO/PC/AD/iOS) 분류로 Mobile/Desktop도 누락 없이 노출 | `707c9f9` |
| feat | dashboard에서 등급 관련 라벨 5개 제거 (efficiency_grade/grade_d_critical/cost_concentration) | `f281199` |
| feat | **Media 효율 등급(A/B/C/D) 자체 제거** — 매체 간 상대 비교(ranking outliers + Efficiency_Gap)로 통일. 등급 D Critical + Cost_Concentration Warning 룰 폐지 | `5c41cf4` |
| docs  | 운영 문서 8개 정비 — README/CONFIG_GUIDE/RUNBOOK/THRESHOLDS/SETUP/JUDGMENT_CRITERIA/MARKETING_BRIEF + 후속 stale 참조 제거 | `6ad1aa4` (+이 commit) |
| feat | BR axis에서 retention 측정 제외 — `get_retention_report` 호출/메서드 삭제, `d7_retention` 필드 제거, anomaly `_detect_br` 룰 제거 | `2f22239` |
| docs | CHANGELOG 신규 + ARCHITECTURE/NEXT_STEPS/CLAUDE 갱신 | `c2f940c` |

| 분류 | 변경 | Commit |
|---|---|---|
| feat | Slack 발송을 Block Kit blocks + 차트 batch upload + 스레드 구조로 재설계 (긴 메시지 fence 깨짐 + 차트 묻힘 문제 해소) | `8c663b1` |
| feat | PDF 코드블록(표)을 등폭 폰트 Preformatted + 회색 박스로 렌더링 (엑셀 표 느낌, 외부 공유용 가독성) | `9afe0b0` |
| fix  | Gemini `thinking_budget` 명시(default 2000) + max_tokens 8000 — AI 요약 잘림 해소 | `644d6cf` |
| chore | 9월 전체 백필(`scripts/backfill_starlight_09_full.py`) + Slack fence 진단(`scripts/inspect_slack_fences.py`) | `a2615fd` |
| fix | Gemini max_tokens 1500 → 4000 (1차 시도; thinking으로 부족 → 다음날 8000 + budget로 재조정) | `a0dc538` |
| feat | PDF에서 차트를 본문 위로 배치 — 시계열 시각 → 표 흐름 정렬 | `fb09b59` |
| feat | 일/주간 리포트 Slack Bot 단일 채널 통합 발송 (텍스트 root + 차트/PDF thread reply) | `3940534` |
| chore | conftest `_safe_env`에 `SLACK_BOT_TOKEN` / `SLACK_BOT_CHANNEL` / `GEMINI_API_KEY` 빈값 강제 (테스트가 실 채널 발사 방지) | `2efaecd` |

## 2026-05-14 — Drive export 셋업 + UA 버그 + Gemini 키 회전

| 분류 | 변경 | Commit |
|---|---|---|
| chore | Gemini API key leak 재현 스크립트(`scripts/reproduce_gemini_403.py`) — 유관부서 캡처용 | `9a62754` |
| docs | Sheets Apps Script `appendRow([])` 빈 배열 회피 + cohort 갱신(append → overwrite) 로직 | `db0f2cd` |
| fix  | UA collector group_by 키 `event_occurred_date` → `event_date` (잘못된 dimension으로 v7 actuals 400) | `cce933a` |

## 2026-05-13 — Apps Script 사용성 + Phase E (Gemini AI 인사이트)

| 분류 | 변경 | Commit |
|---|---|---|
| docs | Apps Script 코드 한 블록 통합 + 트리거 3개로 정리 | `6e27f57` |
| docs | Apps Script `APP_NAME`을 시트 이름에서 자동 추출 (em-dash / prefix 패턴) | `1148d36` |
| feat | Phase E — Gemini 자연어 인사이트 + 히스토리/조정사항 컨텍스트 (history N개 snapshot + actions.json) | `63989a7` |
| chore | Slack Bot 설정 스모크 테스트 스크립트 | `d769705` |

## 2026-05-12 — Phase D (PDF + Sheets export)

| 분류 | 변경 | Commit |
|---|---|---|
| feat | Phase D.2 — 일/주간 리포트 PDF + 트렌드 차트 Slack Bot 업로드 | `8a97595` |
| feat | Phase D.1 — 리포트 JSON export (Drive 동기화 폴더용) + Google Sheets Apps Script 가이드 | `849033f` |

## 2026-05-11 — Phase C (소재 / ranking / 변동률 인사이트)

| 분류 | 변경 | Commit |
|---|---|---|
| feat | Phase C.4 — 소재 인사이트에 CTR 급락 / CPI 통합 (절대 임계 알림 대신 변동 기반) | `f293c5b` |
| feat | Phase C.3 — 상대 ranking outliers (ROAS 하위 / CPI 상위 매체 자동 식별) | `e9b00f1` |
| feat | Phase C.2 — 매체 / 권역 / 상품 / TYPE day-over-day 변동률 인사이트 | `8d16103` |
| feat | Phase C.1 — LTVA ROAS 표시 통일 (마케터 시트 수식과 일치) | `8b47212` |
| chore | "Blended" 표기 제거 — CPI / ROAS / 리텐션으로 단순화 | `ba575aa` |

## 2026-05-10 — Phase B (캠페인 토큰 + 일별/누적 비교)

| 분류 | 변경 | Commit |
|---|---|---|
| feat | Phase B.4 — 리포트에 권역/상품별 누적 breakdown 섹션 | `328cc12` |
| feat | Phase B.3 — 전전일/전일 + 전전주/전주 비교 (변동률 노출) | `c75ebea` |
| feat | Phase B.2 — UA collector 일별 group_by (`event_occurred_date` 추가; 5/14에 `event_date`로 정정) | `ce575fe` |
| feat | Phase B.1 — 캠페인명에서 country / product 추출 (KR/KR-KR + 상품명 토큰) | `f80b8ab` |

## 2026-05-08~09 — Phase A + 기반 작업

| 분류 | 변경 | Commit |
|---|---|---|
| feat | Phase A — KPI 절대값 제거 + 수수료 gross-up + 월초~오늘 윈도우 + D1 ARPU | `8e11e55` |
| feat | 캠페인명 토큰에서 platform 추출 (MO/AD/iOS/PC) | `214abb7` |
| docs | 현재 구현 상태 반영 + NEXT_STEPS 로드맵 신규 | `c5d86c1` |
| feat | UA 레벨 마일스톤 퍼널 분석 framework + thestarlightkr 적용 | `87eadb4` |

## 2026-05-05~07 — Brand media + 매출/비용 조정

| 분류 | 변경 | Commit |
|---|---|---|
| feat | Dashboard — 매출/비용 토글 + Meta 연결 설정 UI + 브랜드 지표 섹션 | `6d6efd1` |
| feat | Brand media — Meta Ads 통합 (Graph API + 공식 CLI) — 도달/빈도/Video | `69deab5` |
| feat | money/collectors — 매출/비용 조정 (마켓 수수료 + VAT + 대행사 수수료) | `5ff270c` |
| feat | UA 리텐션 + 소재 TYPE×매체 분석 + TYPE 정책 라벨 | `6b860af` |

## 2026-05-01~04 — TYPE 시스템 + Per-app 운영

| 분류 | 변경 | Commit |
|---|---|---|
| feat | TYPE별 최적화 메트릭 정립 (CPR / CPE / 볼륨 + UA 리텐션) | `7847e3d` |
| feat | Dashboard — marketer config editor (localhost, no auth, self-service) | `7f2884f` |
| feat | Per-app config overlay + per-TYPE alert thresholds | `e203be9` |
| feat | Externalize all operator-tunable thresholds to `rules.yaml` | `5a17285` |
| feat | 4h digest + MEDIA×OS / TYPE breakdown + KPI status | `107d10b` |
| feat | TYPE classifier + LTV projector + KPI lookup util | `ecc7b71` |
| docs | judgment criteria + marketer-facing brief + architecture SVG | `55e1028` `cfb247d` `5c55bba` |
| chore | backfill report tool + marketing-team slides | `9ae7017` |

## 2026-04 (이전) — 기반

| 분류 | 변경 | Commit |
|---|---|---|
| feat | Slack #info 채널 + scheduled report Slack delivery | `5e49b06` |
| feat | USD → KRW normalization at collector layer | `e3e4bf4` |
| feat | get_active_users_report client + activeUsers list-shape unwrap | `5f39c51` |
| docs | README, full docs/, CLAUDE.md + config inline annotations | `88b45a3` |
| test | pytest infra + 530 tests across all modules (97.7% coverage) | `f53e4d7` |
| fix  | collectors align with live Airbridge API + graceful event-missing | `f0750d1` |
| chore | initial commit | `d466256` |

---

## 카테고리별 누적 (참고)

- **데이터 수집**: 4축 collector(UA/BR/Creative/Media) — Airbridge actuals/retention/revenue + Meta Graph/CLI
- **분석**: AnomalyDetector(9 룰 + 데이터 품질) / TrendAnalyzer(promotion) / Comparator(insights)
- **TYPE 시스템**: NU / RT / Pre-NU / Boosting / Organic / Non-UA — 캠페인명 토큰 기반 분류
- **회계**: 마켓 수수료 + VAT + 대행사 수수료 (per-app secrets)
- **알림 / 리포트**: 4h digest, daily/weekly/monthly. 2026-05-15부터 일/주간은 Slack Bot 통합 발송(Block Kit blocks + 차트 batch + PDF, 한 스레드)
- **Drive 연동**: JSON export → Drive sync 폴더 → Google Sheets Apps Script가 일자별 누적 적재 (cohort 성숙 시 row 갱신)
- **AI 인사이트**: Gemini 2.5 Flash, thinking_budget 분리로 출력 토큰 보장. history + actions 컨텍스트로 권고 → 이행 → 결과 추적
- **운영**: localhost 대시보드 + Windows Task Scheduler + audit log + 회귀 754 passing
