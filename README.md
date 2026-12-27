# 🐺 우리가 개팀 월드 스케줄

리니지M 월드 보스 스케줄 PWA — **실시간 카운트다운 · 보스 알림 · 👑 군주 호출 · 📢 공지사항**

- **앱 URL**: https://dnjfao286-design.github.io/gaeteam-world-schedule/
- **스케줄 시트(구글 시트)**: https://docs.google.com/spreadsheets/d/1cLm55gRa8Zz4QfQAA-v_106GwFTPilaZyLpllS0a580/edit
- **JSON API (Apps Script)**: https://script.google.com/macros/s/AKfycbws6UYuxrz1NTgoRDaLAR_iTABTWZY_mvgUFzaOIgsyLoj95Z_v3GE92YACrlWVDiU8/exec

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 모바일 PWA (오늘 / 주간 / 알림 설정 / 설치 + 👑 군주 호출 모달) |
| `manifest.json` | PWA 매니페스트 (설치·아이콘·테마) |
| `sw.js` | 서비스워커 캐시 `gaeteam-schedule-v1` |
| `icon-192.png` · `icon-512.png` · `apple-touch-icon.png` · `og-image.png` | 로고 아이콘·카톡 미리보기 |

## 스케줄 수정 방법

구글 시트의 **`스케줄`** 탭만 고치면 됩니다. 저장 후 **1분 이내**(서버 캐시 60초)에 모든 팀원 앱에 반영돼요.

| 열 | 내용 |
| --- | --- |
| A 활성 | `TRUE` / `FALSE` (FALSE면 앱에서 숨김) |
| B 요일 | 월~일 |
| C 카테고리 | 오만 · 신념 · 중간월드 · 이벤트 · 잊혀진 섬 · 라스타바드 · 공성전 · 헬레이드 · 휴식 |
| D 일정명 | 예: `오만 1부` |
| E 상세위치 | 예: `오만 1층 & 6층` |
| F 시작시간 | `HH:MM` (텍스트) |
| G 종료시간 | `HH:MM` (없으면 비움) |
| H 보스젠메모 | 예: `보스 젠 12:25 ~ 12:35` |
| I 정렬순서 | 10, 20, 30 … |
| J 비고 | 확인 메모 |

### 시트 탭

- **`스케줄`**: 위 표 (50행: 월~금 각 8, 토 7, 일 4)
- **`설정`**: `군주PIN`(기본 `041716`) · `호출메시지최대길이`(120) · `호출쿨다운초`(10) · `앱URL`
- **`공지`**: 군주가 보낸 공지사항 (최신 활성 행이 오늘 탭 상단 배너로 표시)
- **`호출_기록`**: 일시 · 유형 · 메시지 · 결과

## 👑 군주 호출 · 📢 공지사항

- 앱 헤더의 👑 버튼 → 군주 PIN 입력 → **📣 긴급 호출** / **📢 공지사항** 선택 → 메시지(최대 120자) → 확인 후 전송.
- OneSignal 앱 `팀어택 정산`(App ID `dbaf1f37-27d4-4ed2-9366-93d201be9c8b`)의 **태그 `gt_app=gaeteam` + `gt_call=1`** 구독자에게만 푸시가 가요. (`OneSignal.login()`은 호출하지 않아 기존 팀어택 구독과 완전히 분리)
- 전송 API: `POST {API}` `{ "action":"sendLordCall", "pin":"…", "message":"…", "kind":"call" | "notice" }`
- 공지 내리기: `POST` `{ "action":"clearNotice", "pin":"…" }`
- OneSignal REST API 키는 Apps Script **스크립트 속성** `ONESIGNAL_REST_API_KEY`에 저장(시트/코드에 노출되지 않음).

## 알림 동작 (정직한 안내)

- **보스 알림(정시·5분·10분·15분·30분 전)** 과 **🌙 방해금지 시간**은 앱(브라우저/PWA)이 **열려 있을 때** 정확히 동작합니다. 앱을 완전히 닫으면 브라우저 제한으로 예약 알림은 울리지 않아요.
- **👑 군주 호출 · 📢 공지**는 OneSignal 웹 푸시라서 **앱을 닫아 둬도** 휴대폰 알림으로 도착합니다(알림 허용 + 홈 화면 설치 권장).
- 방해금지 중에는 보스 알림·소리·토스트를 끄고, 푸시 수신 태그(`gt_call`)도 앱이 켜져 있는 동안 잠시 꺼 둡니다.

## API (읽기 전용)

- `GET {API}` → `{ ok, updatedAt, notice, items[] }` (CacheService 60초, `?fresh=1`로 즉시 갱신)
- `GET {API}?action=ping` / `?action=calls` (최근 8건 발송 기록)
