# AGENTS.md — lilacanime-desktop

이 문서는 2026-12-12 기준 코드·워크플로·설정을 읽고 적었다. 확인하지 못한 것은 '확인 못 함'으로 표시했다.

## 1. 이 저장소가 하는 일

이 저장소(sdsssdvx2/lilacanime-desktop)는 **whispelyn-byte/LilacAnime-desktop 의 포크**다(GitHub 저장소 정보 `fork: true`, `parent: whispelyn-byte/LilacAnime-desktop`). `main` 은 원본과 같은 Electron 데스크톱 앱 "LilacAnime"(Windows·macOS용 애니 목록·플레이어, 자막 검색·번역, 다운로드, 기기 동기화)의 코드다(`package.json` `main: electron/main.cjs`, `README.md`). 이 포크 주인의 자체 작업은 다른 브랜치에 있다. `companion-mvp` 브랜치는 `main` 에 `companion/` 폴더와 `companion-*.yml` 워크플로 3개를 더한 것으로(`main` 대비 추가만 있음, `git diff main origin/companion-mvp`), 앱 파일을 고치지 않고 로컬 CDP로 붙는 별도 Windows 프로그램 "Lilac Companion"(로컬 자막 자동 매칭, 소스 진단·자동 선택)을 만든다(`companion/README.md`, `companion/package.json`). `libmpv-*`, `mpv-native-engine*` 등 수십 개 브랜치는 플레이어 엔진 실험·검증용이다(브랜치 이름과 Actions 실행 기록 기준).

## 2. 운영 브랜치와 배포 방식

- 기본 브랜치: `main` (GitHub 저장소 정보). 브랜치 보호 없음(API: Branch not protected).
- `main` 의 워크플로:
  - `.github/workflows/build.yml` — `v*` 태그 push 또는 수동 실행. Windows NSIS 설치 파일과 macOS dmg 2개를 빌드하고, 태그 push일 때만 그 태그의 GitHub Release(이 포크)에 올린다. 릴리스가 없으면 draft로 만들고, 있으면 `.dmg` 는 `--clobber` 로 덮어쓰고 `.exe` 는 없을 때만 올린다. `main` 에 일반 push만 해서는 아무 것도 돌지 않는다.
  - `.github/workflows/subtitle-sync-check.yml` — 수동 실행만. 배포 없음.
  - 이 포크에서 `main` 브랜치로 돈 워크플로 실행 기록은 없다(Actions API, 2026-12-12 조회).
- 앱 자동 업데이트는 **원본 저장소**의 릴리스를 본다(`electron/updater.cjs` 11행 `https://api.github.com/repos/whispelyn-byte/LilacAnime-desktop/releases`). 그래서 이 포크에 올린 릴리스는 사용자 앱의 자동 업데이트로 가지 않는다. README의 다운로드 링크도 원본 저장소 릴리스를 가리킨다(`README.md`).
- 실제로 쓰이는 작업 브랜치: `companion-mvp` (가장 많은 실행 기록, 최근 커밋 2026-12-03). 이 브랜치의 워크플로(`git show origin/companion-mvp:.github/workflows/...`):
  - `companion-build.yml` — `companion-mvp` 에 `companion/**` 또는 이 워크플로 파일이 바뀐 push, 또는 수동 실행. 테스트 → `LilacCompanion.exe`·`LilacCompanion-Setup-1.0.2.exe` 빌드 → **이 포크의 GitHub Release `lilac-companion-v1.0.2` 를 만들거나 자산을 `--clobber` 로 덮어쓴다.** 태그·버전 1.0.2가 워크플로에 고정돼 있다.
  - `companion-ci.yml` — 같은 경로의 push(`companion-mvp`)·PR·수동. 테스트만.
  - `companion-integration.yml` — 같은 경로 push·수동. 원본 저장소 `main` 을 받아 앱을 띄우고 CDP 연결을 점검. 배포 없음.
  - `companion-feature-gates.yml` — `companion-dynamic-sources-20261105` 브랜치에만 있음. PR(`companion/**`)·수동. 빌드·테스트만(`permissions: contents: read`).
- 그 밖에 `libmpv-*` 브랜치의 워크플로들이 `libmpv-r2k-v0.5.54-r*` 같은 프리릴리스를 이 포크에 만들었다(릴리스 목록 API). 이 브랜치들은 실험용으로 보이며 지금 운영 중인지는 확인 못 함.
- **실제 사용 중인 Companion은 GitHub를 거치지 않는다(2026-12-12 확인).** 주인 PC에서 도는 판은 1.5.x(2026-12-10 설치)이고, 이 저장소 `companion-mvp`의 `companion/package.json`은 아직 1.0.2, 릴리스 `lilac-companion-v1.0.2`도 그 판이라 **쓰이지 않는다.** 1.5.x 원본은 이 저장소 밖(주인 PC의 별도 작업 폴더, git 아님)에서 빌드·설치하고, 판마다 설치 기록과 되돌리기 줄을 그쪽 기록에 남긴다. LilacAnime 앱 자체는 원본(whispelyn-byte) 릴리스로 자동 업데이트된다. 그래서 **이 저장소 `main`·`companion-mvp` 병합은 실제 사용 환경에 아무것도 반영하지 않는다.**
- 루트의 `AGENTS.md` 만 바꾸는 커밋은 `main`(태그 아님)이나 `companion-mvp`(경로 필터 `companion/**` 밖)에 병합돼도 위 워크플로를 자동으로 돌리지 않는다.

## 3. 로컬에서 시험 돌리는 명령

`package.json` 에 `test` 스크립트는 없다. 확인한 명령:

```bash
npm install          # README.md '개발'
npm start            # prestart 가 npm run vendor(scripts/build-jassub.cjs, scripts/build-anime4k.cjs) 를 먼저 돌림
npm run dist         # Windows 설치 파일 dist/LilacAnime-Setup.exe
npm run dist:mac     # macOS dmg
npm run pack         # electron-builder --dir

# tests/*.test.cjs 는 대부분 node:test 를 쓴다(파일 상단 require('node:test'))
node --test tests/startup.test.cjs
# 예외: tests/flix-proxy.test.cjs 는 node:test 없이 도는 일반 스크립트
node tests/flix-proxy.test.cjs
# *.electron.cjs, *.live.cjs 는 Electron 으로 직접 실행(파일 상단 주석)
node node_modules/electron/cli.js tests/issue7.electron.cjs
```

`companion-mvp` 브랜치의 Companion:

```bash
cd companion
npm install
npm test             # node --test tests/*.test.mjs
npm run build:win    # pkg 로 dist/LilacCompanion.exe
```

모든 테스트가 지금 통과하는지는 확인 못 함(실행하지 않음).

## 4. 건드리면 안 되는 것

- **릴리스 덮어쓰기**: `v*` 태그를 push하면 `build.yml` 이 이 포크 릴리스의 `.dmg` 를 `--clobber` 로 덮어쓴다. `companion-mvp` 에 `companion/**` 변경을 push하면 `companion-build.yml` 이 `lilac-companion-v1.0.2` 릴리스 자산을 덮어쓴다(버전을 올리지 않아도 같은 태그에 덮어씀).
- **원본 저장소로의 PR·push 금지**: 이 저장소는 포크다. 변경은 `sdsssdvx2/lilacanime-desktop` 안에서만.
- **과금 API**: 자막 번역은 사용자가 넣은 키로 Gemini·OpenAI·DeepL·Qwen·Claude 를 호출한다(`electron/subtitle-translator.cjs`, `electron/anthropic-api.cjs`). 실제 키로 번역 기능을 돌리면 요금이 나갈 수 있다.
- **실제 사이트 접속 테스트**: `tests/*.live.cjs` 는 실제 소스 사이트·API에 접속한다(각 파일 상단 주석 "Read-only ... check"). `tests/subtitle-sync.live.cjs` 는 임시 폴더에 uv·Python·ffsubsync 를 설치한다.
- **사용자 데이터**: 앱 설정·API 키·자막 캐시는 `%APPDATA%\lilacanime-desktop\`, 다운로드는 `동영상\LilacAnime\`(README '저장 위치'). Companion 상태는 `%LOCALAPPDATA%\LilacCompanion\state.json`(`companion/README.md`). 테스트는 임시 폴더를 쓴다(`tests/startup.test.cjs` 의 `mkdtempSync`).
- **Actions 저장 공간**: 아티팩트 보존을 7일로 줄인 이유가 "Actions storage kept filling" 이다(`main` 최신 커밋 메시지, `build.yml` `retention-days: 7`). 큰 아티팩트를 오래 두는 변경은 피한다.
- 비밀값: 워크플로는 `github.token` 만 쓴다. 저장소에 커밋된 비밀값은 찾지 못함.

## 5. 되돌리는 방법

- 롤백 전용 워크플로는 없다. 실제 사용 중인 Companion 되돌리기는 저장소 밖 설치 스크립트의 되돌리기 옵션(바로 앞 판 백업으로 교체, 라일락이 꺼진 때)으로 한다 — 이 저장소에서는 할 수 없다.
- 코드: `git revert <커밋>` 후 PR로 병합. `main` 은 push만으로 빌드가 돌지 않으므로 되돌린 버전을 릴리스하려면 새 `v*` 태그가 필요(`build.yml`).
- Companion 릴리스: `companion-mvp` 에서 `companion/**` 를 되돌리는 revert 커밋을 push하면 `companion-build.yml` 이 다시 빌드해 같은 릴리스 `lilac-companion-v1.0.2` 자산을 덮어쓴다. 또는 원하는 ref로 `companion-build.yml` 을 수동 실행.
- 포크 릴리스는 앱 자동 업데이트에 쓰이지 않으므로(`electron/updater.cjs`), 사용자에게 배포된 앱 버전을 되돌리는 방법은 이 포크에서 확인 못 함.

## 6. 환경 변수·시크릿 이름

| 이름 | 어디서 쓰는지 |
|---|---|
| `GITHUB_TOKEN` (`github.token`) | `.github/workflows/build.yml` release 단계 `GH_TOKEN`; `companion-build.yml` 릴리스 업로드 |
| `GH_REPO`, `TAG` | `build.yml` release 단계 (값은 저장소·태그 이름) |
| `ELECTRON_SKIP_BINARY_DOWNLOAD` | `.github/workflows/subtitle-sync-check.yml` |
| `LILAC_SMOKE_REANIME` | `electron/main.cjs` |
| `LOCALAPPDATA`, `PROGRAMFILES`, `PATH`, `WINDIR`, `SystemRoot` | `electron/main.cjs`, `electron/local-ai.cjs` (OS 기본 변수) |
| `LILAC_CDP_PORT`, `LILAC_SOURCE_AUTO`, `LILAC_SOURCE_CACHE_MS`, `LILAC_SOURCE_DECISION_CACHE_MS`, `LILAC_SOURCE_QUICK_CACHE_MS`, `LILAC_SOURCE_RETRY_MS`, `LILAC_SOURCE_SWITCH_MAX_SECONDS`, `LILAC_SUBTITLE_ROOT`, `LILAC_SUBTITLE_SAFETY_SCAN_MS` | `companion/src/main.mjs` (`companion-mvp` 브랜치) |
| `LILAC_EXE`, `CI` | `companion/src/lilac/launcher.mjs` (`companion-mvp`) |
| `LILAC_FFMPEG` | `companion/src/source/ffmpeg-media.mjs` (`companion-mvp`) |

번역 API 키는 환경 변수가 아니라 앱 설정 파일에 저장된다(`electron/subtitle-translator.cjs`). `secrets.*`·`vars.*` 를 쓰는 워크플로는 `main`·`companion-mvp` 에서 찾지 못함.

## 7. 지금 실패 중인 워크플로·눈에 띄는 문제

- Companion 워크플로(`companion-build`, `companion-ci`, `companion-feature-gates`)의 최근 실행은 모두 성공(2026-12-03). `companion-integration` 최근 실행 성공(2026-11-03).
- 이 포크에 등록된 워크플로는 177개이고, 그중 59개는 가장 최근 실행이 실패, 5개는 취소다. 모두 `libmpv-*` 실험 브랜치의 워크플로이며 가장 최근 실패는 2026-11-01(`r45-prime-size-sweep.yml`, `r45-focus-transition-visual-diagnostic.yml`, `libmpv-r44-overlay-prewarm-race.yml`, 브랜치 `libmpv-r3f-054-r41-visual-handoff-stall-trace`). 그 뒤로 이 브랜치들에 실행 기록은 없다(Actions API).
- `main` 의 `build.yml` 은 이 포크에서 한 번도 실행된 적이 없다(Actions API).
- 원격 브랜치가 94개이고 `tmp-ignore`~`tmp-ignore6`, `ignore-this`, `noop-do-not-use`, `libmpv-r3f-054-r39-do-not-use` 처럼 쓰지 말라는 이름의 브랜치가 남아 있다.
- `companion-build.yml` 은 버전 `1.0.2` 와 릴리스 태그를 직접 적어 두었다. `companion/package.json`·`installer/LilacCompanion.iss` 버전만 올리면 스모크 테스트(`'Lilac Companion 1\.0\.2'` 일치 검사)가 실패하고, 버전을 그대로 두면 같은 릴리스를 덮어쓴다.
- Companion 기본 자막 폴더가 `D:\Utility\자막` 으로 적혀 있다(`companion/README.md`; `LILAC_SUBTITLE_ROOT` 로 바꿀 수 있음).
- 열린 PR #1: `companion-dynamic-sources-20261105` → `companion-mvp`.
- 원본 저장소와 `main` 이 얼마나 차이 나는지는 확인 못 함(이 세션에서 원본 저장소 API 접근 불가).

## 8. 사람 손이 남는 곳

- **원본이 둘로 갈라짐**: 실제 판(1.5.x)은 저장소 밖에만 있다. GitHub를 진짜 원본으로 삼으려면 그 소스를 `companion-mvp`의 `companion/`로 옮기고 `companion-build.yml`의 고정 버전 1.0.2·스모크 검사 문자열을 함께 바꾸는 결정·작업이 사람 몫이다(그 전엔 `companion-mvp`에 push하면 1.0.2 릴리스만 덮어쓴다).
- **새 판 설치 시점**: 설치는 라일락이 꺼져 있을 때만 한다. 켜 둔 동안은 기다린다.
- **실제로 쓰는지**: 2026-11 초 뒤로 주인이 라일락으로 영상을 본 기록이 없다. 기능을 더 늘릴지는 사람이 정한다.
- **번역 키·요금**: 앱 번역 키는 사용자가 앱 설정에 넣는다. 유료 공급자 키로 시험하지 말 것.
