# NC Ally Web

**MCT NC / G-code analyzer — TOOL LIST, accurate XY-cut tool length, and 1px toolpath preview.**
Works on any modern browser (PC and mobile), 100% client-side: **your NC files never leave the device.**

**MCT 현장용 NC(G-code) 분석 웹 도구** — TOOL LIST · 공구 최소 기장 · 1px 공구경로 미리보기.
설치·서버·외부 라이브러리(CDN)가 필요 없으며, 모든 계산은 브라우저 안에서만 이루어집니다. **NC 파일은 어디로도 전송되지 않습니다.**

> Live: **https://englshin75-svg.github.io/nc-ally-web/** (if GitHub Pages is enabled)

Created by **DaemiSam (대미샘)**

---

## Features / 기능

| English | 한국어 |
|---|---|
| Single-file app — open `index.html`, works offline | 단일 파일 앱 — `index.html`만 열면 오프라인에서도 동작 |
| Drag & drop or pick `.nc · .tap · .cnc · .txt · .gcode · .min`, multiple files at once | `.nc · .tap · .cnc · .txt · .gcode · .min` 드래그앤드롭/선택, 여러 파일 동시 |
| Auto-detect UTF-8 → EUC-KR (CP949) | UTF-8 → EUC-KR(CP949) 자동 인식 |
| Group by work coordinate `G54–G59` (`G54.1 Pn`) and tool by `M6 Txx` (falls back to `G43 Hxx`) | 파일 안의 `G54~G59`(및 `G54.1 Pn`)로 그룹, `M6 Txx`(없으면 `G43 Hxx`)로 공구 인식 |
| TOOL LIST: tool no. · name (Ø/R) · max Z · min Z · depth · required min. tool length · wear check □ | TOOL LIST: T번호 · 공구명(Ø/R) · 최고점 Z · 최저점 Z · 가공 깊이 · 필요 최소 기장 · 물림 확인 □ |
| Max Z (z_max) uses only cutting blocks (G01–G03) with XY motion — `G00` rapids and vertical air cuts are excluded | 최고점 Z는 XY 이동이 있는 절삭 블록(G01~G03)의 Z만 사용 — `G00` 급이송·수직 허공 진입은 제외 |
| Min. tool length = `max(0, stock top Z − lowest Z) + 5 mm`, rounded up once to a 5 mm step | 필요 최소 기장 = `max(0, 소재 상단 Z − 최저점 Z) + 여유 5mm`를 5mm 단위로 1회만 올림 |
| Optional "Stock top Z (mm)" input — blank = auto, a number recalculates instantly | 「소재 상단 Z (mm)」 입력칸 — 비우면 자동, 숫자를 넣으면 즉시 재계산 |
| 1px toolpath preview: `G00` sky blue (`#38bdf8`), `G01–G03` red (`#f87171`); TOP / FRONT / ISO views, drag-rotate, wheel/pinch zoom, G00/cut toggles, tool filter | 1px 공구경로 미리보기: `G00` 하늘색(`#38bdf8`) · `G01~G03` 빨간색(`#f87171`), `TOP(F2) / FRONT(F3) / ISO(F4)`, 드래그 회전·휠/핀치 확대, `G00`/절삭 표시 체크, 공구 필터 |
| Summary stats: total lines, cutting distance, rapid distance, estimated time (F value, G00 15,000 mm/min, 10 s per tool change), tool count | 요약 통계: 총 줄 수 · 절삭 거리 · 급이송 거리 · 예상 시간(F 값 · G00 15,000 mm/min · 공구교환 10초) · 공구 수 |
| Output: one-page A4 print (`window.print()`) and CSV export (UTF-8 BOM for Excel) | 출력: A4 세로 1장 인쇄(`window.print()`), CSV 저장(UTF-8 BOM — 엑셀 한글 안 깨짐) |
| Korean / English UI switch | 한국어 / English 화면 전환 |
| Built-in sample files (G54 roughing T05, G55 semi-finishing T09, G56 finishing T12) | 「샘플 파일 불러오기」 내장 샘플 3종 |
| Pi Network (Pi App Studio): loads `https://sdk.minepi.com/pi-sdk.js`, awaits `Pi.init({ version: "2.0" })`, then `Pi.authenticate(["username"], …)` → exchanges `accessToken` at App Studio `/pi/auth/v1/login` (session token kept in memory only). Header **Pi 로그인 / Pi Sign In** button; outside Pi Browser nothing runs and the NC analyzer works as before | Pi Network(Pi App Studio): `https://sdk.minepi.com/pi-sdk.js` 로드 → `Pi.init({ version: "2.0" })` 완료 후 `Pi.authenticate(["username"], …)` → `accessToken`을 App Studio `/pi/auth/v1/login`에서 교환(세션 토큰은 메모리에만 보관). 헤더 **Pi 로그인 / Pi Sign In** 버튼, Pi Browser 밖에서는 아무 동작 없이 NC 분석기 그대로 동작 |

---

## Usage / 사용법

1. Open the live URL, or download `index.html` and open it in any browser.
2. Drop NC files (or press **Sample / 샘플 파일 불러오기**).
3. Check the TOOL LIST and the toolpath preview; print A4 or save CSV if needed.

1. 위 주소를 열거나 `index.html`을 내려받아 브라우저에서 엽니다.
2. NC 파일을 끌어다 놓거나 **샘플 파일 불러오기**를 누릅니다.
3. TOOL LIST와 공구경로를 확인하고, 필요하면 `A4 인쇄하기` · `CSV 저장`을 누릅니다.

## Files / 파일 구성

| File | Description |
|---|---|
| `index.html` | The entire app (HTML + CSS + JS, single file, offline-capable) |
| `logo.png` | App logo (1024×1024) |
| `pi-app-validation.txt` | Pi App Studio ownership validation token (exact 44-byte string, no newline) |

## Privacy / 개인정보

- No server, no analytics, no external requests. Files are parsed and rendered entirely in your browser.
- 서버·분석 도구·외부 요청이 없습니다. 파일은 브라우저 안에서만 읽고 그립니다.

---

© DaemiSam (대미샘)
