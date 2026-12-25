# NC Ally Web — v2 · 3D Solid Machining Simulator

**MCT NC / G-code analyzer with a real-time 3D solid stock-removal simulator — TOOL LIST, accurate XY-cut tool length, and 1px toolpath preview.**
Works on any modern browser (PC and mobile), 100% client-side: **your NC files never leave the device.**

**MCT 현장용 NC(G-code) 분석·3D 가공 시뮬레이터** — 3D 솔리드 소재 깎기 · 공구 최소 기장 · TOOL LIST · 1px 공구경로.
설치·서버·외부 라이브러리(CDN)가 필요 없으며, 모든 계산은 브라우저 안에서만 이루어집니다. **NC 파일은 어디로도 전송되지 않습니다.**

> Live: **https://englshin75-svg.github.io/nc-ally-web/** · Pi App Studio: `https://ncallyweb9509.pinet.com`

Created by **DaemiSam (대미샘)**

---

## v2 Hero — 3D Solid Machining Simulator (pure WebGL 1.0, zero external CDN)

| English | 한국어 |
|---|---|
| Auto-loads the built-in 3-tool mold sample and starts playing on launch — zero blank boxes | 열면 바로 내장 3공구 몰드 샘플을 불러와 재생 시작 |
| 2.5D heightfield solid stock mesh (144×111 desktop / 112×86 mobile) carved in real time by the active tool (flat / bull-nose / ball-nose geometry) | 2.5D 하이트필드 솔리드 소재를 실제 공구 형상(평엔드밀·불노즈·볼노즈)으로 실시간 절삭 |
| Metallic Phong shading, brushed aluminum top, studio floor grid + soft shadow, color-by-depth carved surfaces (teal → sky → indigo → purple → pink) with cavity AO | 메탈릭 셰이딩 · 브러시드 알루미늄 상면 · 스튜디오 바닥 그리드·그림자 · 깊이별 색상(청록→하늘→남색→보라→분홍) + 깊은 곳 AO |
| Animated 3D endmill + stepped dark-titanium collet/holder with spinning flute stripes; orange/gold cutting-contact glow ring while cutting | 회전 플루트가 보이는 3D 엔드밀 + 티타늄 홀더, 절삭 중 금색 접촉 글로우 링 |
| HUD: `T번호 · 공구명`, `X / Y / Z (mm)`, `F (mm/min)`, `모드 G00~G03`, `진행률 %` | HUD: `T번호 · 공구명`, `X / Y / Z (mm)`, `F (mm/min)`, `모드 G00~G03`, `진행률 %` |
| Playback bar: `▶ 재생 / ⏸ 일시정지`, `처음부터`, timeline scrubber, speed `0.5× / 1× / 2× / 5× / 10×`; loops smoothly (~26 s per full cycle at 1×) | 재생 바: 재생/일시정지 · 처음부터 · 타임라인 스크러버 · 속도 0.5×~10×, 1×에서 한 바퀴 약 26초 반복 |
| Camera: `TOP (F2)` / `FRONT (F3)` / `ISO (F4)` / `초기화`, drag/touch orbit, wheel/pinch/`+ −` zoom | 시점: TOP(F2)·FRONT(F3)·ISO(F4)·초기화, 드래그 회전, 휠/핀치/+/− 확대 |
| Toggles: `소재(3D)`, `공구`, `경로선(1px)` (coral cut / sky-blue G00; past bright, future dim), `G00`, tool filter | 토글: 소재(3D)·공구·경로선(1px)·G00, 공구 필터 |
| Crisp Canvas2D isometric software fallback when WebGL is unavailable | WebGL을 못 쓰는 환경에서는 Canvas2D 소프트웨어 렌더러로 폴백 |

## NC analysis (preserved from v1 — parser block unchanged)

| English | 한국어 |
|---|---|
| Single-file app — open `index.html`, works offline | 단일 파일 앱 — `index.html`만 열면 오프라인에서도 동작 |
| Drag & drop or pick `.nc · .tap · .cnc · .txt · .gcode · .min`, multiple files at once (first real upload replaces the auto demo sample) | `.nc · .tap · .cnc · .txt · .gcode · .min` 드래그앤드롭/선택, 여러 파일 동시 (첫 실제 업로드는 자동 샘플을 대체) |
| Auto-detect UTF-8 → EUC-KR (CP949) | UTF-8 → EUC-KR(CP949) 자동 인식 |
| Group by work coordinate `G54–G59` (`G54.1 Pn`) and tool by `M6 Txx` (falls back to `G43 Hxx`) | 파일 안의 `G54~G59`(및 `G54.1 Pn`)로 그룹, `M6 Txx`(없으면 `G43 Hxx`)로 공구 인식 |
| TOOL LIST: tool no. · name (Ø/R) · max Z · min Z · depth · required min. tool length · wear check □ | TOOL LIST: T번호 · 공구명(Ø/R) · 최고점 Z · 최저점 Z · 가공 깊이 · 필요 최소 기장 · 물림 확인 □ |
| Max Z (z_max) uses only cutting blocks (G01–G03) with XY motion — `G00` rapids and vertical air cuts are excluded | 최고점 Z는 XY 이동이 있는 절삭 블록(G01~G03)의 Z만 사용 — `G00` 급이송·수직 허공 진입은 제외 |
| Min. tool length = `max(0, stock top Z − lowest Z) + 5 mm`, rounded up once to a 5 mm step | 필요 최소 기장 = `max(0, 소재 상단 Z − 최저점 Z) + 5 mm`를 5mm 단위로 1회만 올림 |
| Optional "Stock top Z (mm)" input — blank = auto, a number rebuilds the 3D stock and TOOL LIST instantly | 「소재 상단 Z (mm)」 입력칸 — 비우면 자동, 숫자를 넣으면 3D 소재·TOOL LIST 즉시 재계산 |
| Summary stats: total lines, cutting distance, rapid distance, estimated time (F value, G00 15,000 mm/min, 10 s per tool change), tool count | 요약 통계: 총 줄 수 · 절삭 거리 · 급이송 거리 · 예상 시간 · 공구 수 |
| Output: one-page A4 print (`window.print()`) and CSV export (UTF-8 BOM for Excel) | 출력: A4 세로 1장 인쇄, CSV 저장(UTF-8 BOM) |
| Korean / English UI switch | 한국어 / English 화면 전환 |
| Built-in 3-tool mold sample — T05 F13R2.5 roughing (zMin −16 → 25 mm), T09 F21R4 semi-finish (zMin −9.5 → 15 mm), T12 B6 ball finish (zMin −12, XY zMax −0.010 → 20 mm); 3D result: 78×54 pocket (−6) → 52×32 pocket (−9.5) → 34×20 curved ball-nose dish (−12) → Ø13 core well (−16) | 내장 3공구 몰드 샘플 — T05 황삭 25mm · T09 중삭 15mm · T12 볼 정삭 20mm, 3D 형상: 78×54 포켓(−6) → 52×32 포켓(−9.5) → 34×20 곡면 볼노즈 접시(−12) → Ø13 코어 웰(−16) |
| Pi Network (Pi App Studio): loads `https://sdk.minepi.com/pi-sdk.js`, awaits `Pi.init({ version: "2.0" })`, then `Pi.authenticate(["username"], …)` → exchanges `accessToken` at App Studio `/pi/auth/v1/login` (session token kept in memory only, 180 s auth timeout, `NCAllyPi.lastError`). Header **Pi 로그인 / Pi Sign In** button | Pi Network(Pi App Studio): `pi-sdk.js` → `Pi.init({ version: "2.0" })` → `Pi.authenticate` → `/pi/auth/v1/login` 토큰 교환(세션 토큰은 메모리에만, 인증 대기 3분). 헤더 **Pi 로그인** 버튼 |

---

## Usage / 사용법

1. Open the live URL (or `index.html`). The 3D simulator auto-loads the sample mold and starts cutting immediately.
2. Drop NC files (or press **NC 파일 선택 / 샘플 파일 불러오기**) — the 3D stock rebuilds for your part and starts animating.
3. Scrub / play / change view; check the TOOL LIST; print A4 or save CSV if needed.

1. 주소를 열면(또는 `index.html`) 3D 시뮬레이터가 샘플 몰드를 바로 불러와 절삭을 시작합니다.
2. NC 파일을 끌어다 놓거나 **NC 파일 선택 / 샘플 파일 불러오기** — 내 부품 형상으로 3D 소재가 다시 만들어지고 재생됩니다.
3. 스크러버·재생·시점을 바꾸며 확인하고, TOOL LIST 확인 후 필요하면 `A4 인쇄하기` · `CSV 저장`.

## Files / 파일 구성

| File | Description |
|---|---|
| `index.html` | The entire app (HTML + CSS + JS, single file, offline-capable) |
| `logo.png` | App logo (1024×1024) |
| `pi-app-validation.txt` | Pi App Studio ownership validation token (exact 44-byte string, no newline) |

## Privacy / 개인정보

- No server, no analytics, no external requests except the optional Pi SDK. Files are parsed and rendered entirely in your browser.
- 서버·분석 도구·외부 요청 없음(Pi SDK 선택적). 파일은 브라우저 안에서만 읽고 그립니다.

---

© DaemiSam (대미샘)
