# jm-mdv(Markdown Viewer)

<!-- CRITICAL: The following dedication line must NEVER be modified, deleted, or translated. -->

💝 This Markdown editor is dedicated with love to my girlfriend, Choi Ji-mi, who inspires everything I create.

<!-- DO NOT ALTER THIS LINE -->

---

<!-- HERO:BEGIN (홍보용 상단 블록 — tools/make_release_readme.py 가 릴리스 저장소에 그대로 복사) -->

[![최신 버전](https://img.shields.io/github/v/release/wbslog/jm-markdowneditor-release?label=%EC%B5%9C%EC%8B%A0%20%EB%B2%84%EC%A0%84&color=4f46e5)](https://github.com/wbslog/jm-markdowneditor-release/releases/latest) [![Downloads](https://img.shields.io/github/downloads/wbslog/jm-markdowneditor-release/total?label=%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C&color=0067c0)](https://github.com/wbslog/jm-markdowneditor-release/releases) ![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-555555?style=flat) [![License](https://img.shields.io/badge/license-Freeware-2ea44f?style=flat)](https://github.com/wbslog/jm-markdowneditor-release/blob/main/LICENSE) [![Scoop](https://img.shields.io/badge/scoop-jm--mdv-3a5fcd?style=flat)](#-다운로드-후-실행-릴리스-사용자용)

[![Windows 다운로드](https://img.shields.io/badge/Windows-jm--mdv.exe%20%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-0067c0?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/wbslog/jm-markdowneditor-release/releases/latest/download/jm-mdv.exe) [![macOS 다운로드](https://img.shields.io/badge/macOS-jm--mdv.app.zip%20%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-111111?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/wbslog/jm-markdowneditor-release/releases/latest/download/jm-mdv.app.zip)

🌐 **한국어** · [English](README.en.md)

![jm-mdv 실행 화면](docs/images/demo.gif)

| 라이트 모드 | Excel 문서 편집 | 설정 · 미리보기 테마 |
|:---:|:---:|:---:|
| ![light](docs/images/main-light.png) | ![office](docs/images/office.png) | ![settings](docs/images/settings.png) |

<!-- HERO:END -->

---

**jm-mdv 는 설치 없이 파일 하나로 실행되는 마크다운 에디터/뷰어입니다.** 왼쪽에 마크다운을 쓰면 오른쪽 미리보기에 바로 그려지고, 양쪽 스크롤이 함께 움직입니다.

- **설치 불필요** — Windows 는 `jm-mdv.exe` 하나, macOS 는 `jm-mdv.app` 하나로 실행
- **Office 문서도 편집** — Excel · Word · PowerPoint 파일을 마크다운으로 열어, 바뀐 부분만 원본에 저장(수식·서식 유지, Office 설치 불필요)
- **문서 도구 한곳에** — Mermaid 다이어그램, 미리보기에서 바로 편집, HTML 내보내기, Confluence 업로드, 자동 백업

> 📜 **라이선스**: 개인·기업 누구나 **무료로 사용**할 수 있습니다 (업무 사용 포함).
> 단, **판매·재판매·유료 배포·리브랜딩은 금지**되며, 배포된 실행 파일의 **리버스 엔지니어링(디컴파일·디스어셈블 등)과
> 그 결과물의 재배포는 라이선스 위반**으로 라이선스가 즉시 종료되고 법적 책임이 따릅니다. 자세한 내용은 [LICENSE](https://github.com/wbslog/jm-markdowneditor-release/blob/main/LICENSE) 참조.


---

> 📦 이 저장소는 **jm-mdv 의 배포(릴리스) 전용**입니다. 설치 파일과 버전별 변경 내용은 **[Releases](https://github.com/wbslog/jm-markdowneditor-release/releases)** 에 있습니다.

---

## ⚡ 빠른 시작

1. **내려받기** — 위의 `Windows 다운로드` 버튼(또는 `scoop install jm-mdv/jm-mdv`), macOS 는 `jm-mdv.app.zip`.
2. **실행** — `jm-mdv.exe` 더블클릭. 처음 한 번 SmartScreen 경고가 뜨면 **추가 정보 → 실행** ([문제 해결](#-문제-해결) 참고).
3. **문서 열기** — `.md` 파일을 창에 끌어다 놓거나 `Ctrl+O`. 고친 뒤 `Ctrl+S` 로 저장합니다.

아래처럼 입력하면,

````markdown
### 진행 상태

| 항목 | 진척 | 상태 |
|------|-----:|:----:|
| 개발 | 75% | **진행**{.badge .blue} |

```mermaid
flowchart LR
    A[요구사항] --> B{검토} -->|승인| C[개발]
```
````

오른쪽 미리보기에 **색 배지가 붙은 표와 흐름도 그림**이 바로 그려집니다(위 실행 화면 GIF 참고). 표·코드 하이라이트·체크박스·각주·알림 상자(`!!! note`)·열 배치(`::: columns`)도 같은 방식으로 씁니다.


---

## 📥 다운로드 후 실행 (릴리스 사용자용)

[릴리스 저장소의 GitHub Releases](https://github.com/wbslog/jm-markdowneditor-release/releases)에서 자신의 OS에 맞는 파일을 받아 실행합니다.
고정 다운로드 주소: <https://github.com/wbslog/jm-markdowneditor-release/releases/latest/download/jm-mdv.exe>
직접 빌드하지 않고 바로 쓰고 싶은 분은 이 방법을 사용하세요.

### 🪟 Windows

**패키지 관리자로 설치** (명령 한 줄, 업데이트도 명령으로):

```powershell
# Scoop
scoop bucket add jm-mdv https://github.com/wbslog/jm-markdowneditor-release
scoop install jm-mdv/jm-mdv
```

**직접 내려받아 실행**:

1. 릴리스에서 **`jm-mdv.exe`** (또는 `jm-mdv-win.zip`)를 받습니다. zip이면 압축을 풉니다.
2. `jm-mdv.exe`를 더블클릭해 실행합니다.
3. **"Windows의 PC 보호"(SmartScreen)** 경고가 뜨면 → **추가 정보** → **실행**을 누릅니다.
   (서명이 없는 앱이라 나오는 정상 경고이며, 최초 1회만 확인하면 됩니다.)

### 🍎 macOS — 릴리스에서 내려받아 설치

> 2026-10-26 부터 **릴리스마다 `jm-mdv.app.zip` 이 자동으로 함께 올라갑니다** (GitHub Actions 의 macOS 러너가
> `build_mac.sh` 로 빌드). 예전의 "터미널 한 줄 설치"는 소스 저장소 비공개 전환으로 더 이상 동작하지 않습니다.

1. [최신 릴리스](https://github.com/wbslog/jm-markdowneditor-release/releases/latest) 에서 **`jm-mdv.app.zip`** 을 내려받습니다.
   (고정 주소: `https://github.com/wbslog/jm-markdowneditor-release/releases/latest/download/jm-mdv.app.zip`)
2. 압축을 풀고 `jm-mdv.app` 을 **응용 프로그램** 폴더로 옮깁니다.
3. **처음 실행 시 "손상되었기 때문에 열 수 없습니다 → 휴지통으로 이동" 창이 뜹니다.** Apple 공증을 받지 않은 앱을
   인터넷에서 받으면 나오는 정상 동작이며(앱은 멀쩡함), 아래 둘 중 하나로 한 번만 풀면 이후는 더블클릭으로 됩니다.
   - 터미널(`⌘+Space` → 터미널)에 붙여넣고 Enter:
     ```bash
     xattr -dr com.apple.quarantine /Applications/jm-mdv.app && open /Applications/jm-mdv.app
     ```
   - 또는 창에서 **취소** → **시스템 설정 → 개인정보 보호 및 보안** 맨 아래 "jm-mdv 차단됨" 옆 **그래도 열기**.
   - macOS 14 이하에서는 **우클릭 → 열기 → 열기** 로도 통과됩니다(macOS 15 부터는 이 우회가 없어짐).
4. 빌드는 Apple Silicon(arm64) 기준입니다. Intel Mac 은 Rosetta 로 실행되지 않으므로 필요하면 요청해 주세요.

#### 🔄 macOS 업데이트 방법

macOS 는 코드 서명/공증이 없어 **앱이 스스로 교체하지 않습니다.** 새 버전이 있으면 앱의 **🚀 업데이트** 창에 안내가 뜨며,
위 1~3 을 다시 하면 됩니다(기존 `jm-mdv.app` 을 덮어쓰기). 설정·세션 파일은 홈 폴더에 있어 그대로 유지됩니다.

> Windows는 종전대로 **⬇️ 다운로드 및 재시작** 으로 자동 업데이트됩니다.


---

## 🎬 화면 미리보기

주요 기능을 실제 화면으로 보여 줍니다. 이미지를 누르면 크게 볼 수 있습니다.

| 📈 Mermaid 다이어그램 | ↔️ 편집기 · 미리보기 폭 조절 |
|:---:|:---:|
| [![Mermaid 다이어그램](docs/images/tour-mermaid.png)](docs/images/tour-mermaid.png) | [![폭 조절](docs/images/tour-split.gif)](docs/images/tour-split.gif) |
| `mermaid` 코드 블록이 흐름도·순서도·원형 차트로 바로 그려집니다 | 가운데 경계선을 끌어 좌우 비율을 바꿉니다(더블클릭하면 50:50) |
| **🔗 Confluence 연동** | **📁 폴더 기능** |
| [![Confluence 연동](docs/images/tour-confluence.gif)](docs/images/tour-confluence.gif) | [![폴더 기능](docs/images/tour-folders.gif)](docs/images/tour-folders.gif) |
| 폴더·페이지 목록을 펼쳐 문서를 탭으로 열고, 편집 후 `Ctrl+S` 로 업데이트합니다 | 우클릭으로 새 폴더·새 파일을 만들고, 드래그로 옮기고, 이름을 바꿉니다 |

> Confluence 화면의 폴더·페이지는 예시 데이터입니다.


---

## 화면 구성

- **상단 툴바**: 새 파일 · 디렉토리 · 파일 메뉴 · 저장 · 검색 · HTML 내보내기 · 설명서, 오른쪽에 확대/축소 · ☀️/🌙 테마 · KOR/ENG · ⚙️ 설정
- **파일 탭 + 경로 줄**: 열린 파일 탭(미저장 시 ●), 그 아래 현재 파일의 전체 경로와 `📂 폴더 열기` · `📋 경로 복사`
- **좌측 디렉토리 패널** (`🗂️ 디렉토리` 로 열고 닫기): 탐색기식 폴더 트리, 드라이브 버튼, 1초마다 자동 새로고침
- **가운데**: 마크다운 원본 편집기
- **오른쪽**: 실시간 미리보기 (드래그로 글자 선택·복사, 스페이스바 + 드래그로 화면 이동, **더블클릭하면 그 자리에서 편집**)
- **하단 상태바**: 커서 위치(줄:칸), 글자 수, 저장 알림
- 가운데 세로 막대를 끌어 좌우 폭 조절


---

## 기능

jm-mdv 의 주요 기능을 요약하면 다음과 같습니다. (버튼·단축키 등 자세한 사용법은 앱의 `❓ 설명서` 를 참고하세요.)

- **실시간 미리보기 편집** — 좌측 마크다운 입력이 우측 미리보기에 즉시 반영, 여러 파일을 탭으로, 좌우 동기 스크롤, 화면 확대/축소(50~200%), **미리보기를 더블클릭해 그 자리에서 편집**
- **라이트 / 다크 테마** — 우측 상단 `☀️ / 🌙` 토글(라이트는 Windows 파일 탐색기 스타일), 미리보기 테마 4종, 미리보기 다크 모드
- **파일 · 디렉토리** — 탐색기식 폴더 트리, 파일·폴더 다중 선택·드래그 이동, 탐색기/Finder 에서 드래그 앤 드롭으로 열기, 탭별 마지막 위치 기억
- **Mermaid 다이어그램 + 풍부한 마크다운** — 표, 코드 하이라이트, 체크박스, 각주, admonition(`!!! note`), 배지, 열 배치(`::: columns`) 등
- **Office 문서** — Excel·Word·PowerPoint(xlsx/docx/pptx) 열기·편집·원본 되쓰기(서식 유지)
- **Confluence 연동** — 문서 조회·열기·편집·저장(업데이트), 새 페이지 업로드
- **그 외** — HTML 내보내기, 자동 백업, 한/영 전환, 자동 업데이트, 설명서(마크다운 문법 포함)

> 🖥️ 단축키: Windows/Linux 는 `Ctrl`, macOS 는 `⌘(Command)`. 파일 인코딩은 UTF-8 / UTF-8(BOM) / CP949 자동 인식(저장은 UTF-8).


---

## ⌨️ 단축키

macOS 는 `Ctrl` 대신 `⌘(Command)` 를 누릅니다.

| 단축키 | 기능 |
|:-------|:-----|
| `Ctrl+N` | 새 문서 |
| `Ctrl+O` | 파일 열기 (여러 개 선택 시 탭으로) |
| `Ctrl+S` | 저장 (Confluence 문서는 Confluence 에, Office 문서는 원본에) |
| `Ctrl+Shift+S` | 다른 이름으로 저장 |
| `Ctrl+F` | 검색 — `Enter` / `Shift+Enter` 또는 `F3` / `Shift+F3` 로 다음·이전, `Esc` 로 닫기 |
| `Ctrl+마우스 휠` | 확대/축소 (50~200%) |
| `Space` + 드래그 | 미리보기 화면 이동 |
| `Tab` | 공백 4칸 입력 |


---

## 🚀 자동 업데이트

앱을 시작하면 **릴리스 전용 저장소** [jm-markdowneditor-release](https://github.com/wbslog/jm-markdowneditor-release)의
GitHub Releases에서 새 버전을 자동 확인합니다 (v1.30.0부터. 소스 코드는 이 저장소, 배포 파일은 릴리스 저장소).

- 새 버전이 있으면 **안내창**이 뜨고, **다운로드 및 재시작**을 누르면 OS에 맞는 릴리스 파일을
  **기존 프로그램이 있는 폴더에 내려받은 뒤** 기존 앱을 종료하고 새 파일을 자동 실행합니다.
- 새 버전을 처음 실행하면 **추가/개선 내용**(릴리스에 작성한 메시지)이 안내창으로 표시됩니다.
  **다시 보지 않기**를 체크하면 이후 버전에서도 표시되지 않습니다.


---

## 💾 자동 백업

**⚙️ 설정 → 기본 설정 → 백업 파일 저장 경로**에서 백업 폴더를 지정하면, 파일을 저장할 때마다
원본은 원래 위치에 그대로 업데이트되고, **별도의 백업 사본**이 다음 규칙으로 생성됩니다.

- 파일명: `원본이름_YYYYMMDDHHMMSS.확장자` (예: `note_20260708153012.md`)
- 위치: 백업 폴더 아래에 **원본 경로 구조를 그대로 재현**하여 저장
  (예: 원본이 `X:\docs\note.md`, 백업 폴더가 `D:\bak` → `D:\bak\X\docs\note_...md`)
- 백업 폴더를 지정하지 않으면 백업 사본은 만들지 않습니다.


---

## 🔗 Confluence 연동

Confluence Cloud 문서(특정 **폴더** 하위)를 앱에서 바로 열고 편집·저장·삭제할 수 있습니다.
커스텀 도메인(사내 위키 등) 뒤의 Confluence Cloud도 **cloudId 게이트웨이**(`api.atlassian.com/ex/confluence/{cloudId}`)로 호출하여 동작합니다.

1. **API 토큰 발급** — 아래 두 가지 방법 중 하나로 발급합니다. (스코프 없는 **클래식 토큰** 권장)

   **방법 A — 직접 링크(가장 빠름)**
   1. 브라우저에서 [id.atlassian.com/manage-profile/security/api-tokens](https://id.atlassian.com/manage-profile/security/api-tokens) 접속 후 Atlassian 계정으로 로그인
   2. **Create API token (API 토큰 만들기)** 버튼 클릭
      - "Create API token with scopes"가 아닌 **일반 Create API token**을 선택하세요 (스코프형은 권한 부족으로 403이 날 수 있음)
   3. **Label (라벨/토큰 이름)** 입력 → **Create (만들기)**
   4. 표시된 토큰 문자열을 **즉시 복사** — ⚠️ 창을 닫으면 다시 볼 수 없습니다
   5. 복사한 값을 앱 설정의 **토큰 값** 칸에 붙여넣기

   **방법 B — Confluence 화면에서 찾아가기**
   1. Confluence 우측 상단 **프로필 아이콘(내 사진)** 클릭
   2. **Manage account (계정 관리)** 클릭 → Atlassian 계정 페이지로 이동
   3. 상단 탭에서 **Security (보안)** 클릭
   4. **API tokens (API 토큰)** 항목의 **Create and manage API tokens (API 토큰 만들기 및 관리)** 클릭
   5. 이후는 방법 A의 2~5단계와 동일
2. 앱 상단 **⚙️ 설정 → Confluence 연결**을 열고 아래 4개를 입력합니다.
   - **로그인 아이디(email)**: 토큰을 만든 Atlassian 계정 이메일
   - **토큰 이름**: 라벨(식별용, 인증엔 미사용)
   - **토큰 값**: 발급한 API 토큰
   - **접근할 폴더 링크**: 대상 폴더 URL
     (예: `https://사이트/wiki/spaces/KEY/folder/466190962`, 스페이스 링크도 가능)
3. **🔌 연동 테스트**로 폴더 접근을 확인한 뒤 **저장**합니다. (cloudId는 자동 조회·저장)
4. 연동이 완료되면 상단에 **🔗 Confluence** 메뉴가 나타납니다.
   - 폴더 하위 문서 목록을 조회하고, 클릭해 열어 편집한 뒤 `Ctrl+S`(macOS는 `⌘+S`)로 **업데이트**(버전 자동 +1)합니다.
   - 새 문서는 **"현재 내용을 새 페이지로 저장"**으로 제목을 입력해 생성(v1 우선·v2 폴백)합니다.
   - 목록의 🗑️ 버튼으로 페이지를 **삭제(휴지통 이동, 복구 가능)** 합니다.

> 편집 왕복(round-trip)을 위해 원본 마크다운을 페이지의 content property로 함께 보존합니다.
> 설정값(토큰 포함)은 사용자 홈의 `.jm-mdv-confluence.json`에 로컬 저장됩니다.


---

## 🔧 문제 해결

| 증상 | 해결 |
|:-----|:-----|
| **"Windows의 PC 보호"** 창이 뜨고 실행되지 않음 | **추가 정보 → 실행**. 코드 서명이 없는 앱이라 나오는 경고이며 처음 한 번만 확인하면 됩니다 |
| macOS 에서 **"손상되었기 때문에 열 수 없습니다"** | 터미널에서 `xattr -dr com.apple.quarantine /Applications/jm-mdv.app` 실행 후 다시 열기 ([macOS 설치](#-macos--릴리스에서-내려받아-설치)) |
| 창이 뜨지 않거나 흰 화면만 보임 | **Microsoft Edge WebView2 런타임**이 필요합니다(Windows 10/11 에 대부분 기본 설치). 없으면 [WebView2 런타임](https://developer.microsoft.com/microsoft-edge/webview2/) 설치 |
| `.md` 를 더블클릭해도 예전 버전이 열림 | 파일 연결이 옛 exe 를 가리키는 경우입니다. `.md` 우클릭 → 연결 프로그램 → 다른 앱 선택 → 새 `jm-mdv.exe` 지정 |
| Excel · Word 저장이 **"다른 프로그램에서 사용 중"** 으로 거부됨 | 그 파일을 연 Office 프로그램을 닫고 다시 저장 |
| Excel 차트·이미지가 저장 후 사라짐 | 차트·이미지·피벗은 보존되지 않습니다(열 때 안내줄에 경고). 이런 파일은 `🖥️ 기본 프로그램으로 열기` 로 편집 |
| 메모리를 과하게 쓰거나 **응답 없음** | `jm-mdv.exe` 와 같은 폴더에 생기는 `jm-mdv_dump.log` 를 아래 이메일로 보내 주세요 |


---

## 💻 지원 환경

| OS | 요구 사항 |
|:---|:----------|
| Windows | Windows 10 / 11 (64비트), Microsoft Edge WebView2 런타임(대부분 기본 설치) |
| macOS | Apple Silicon(M1 이상) Mac. 공증되지 않은 앱이라 처음 한 번 실행 허용 필요 |


---

## 💌 문의 · 버그 신고

버그 신고 · 기능 요청 · 기타 문의는 **[jinroh77@gmail.com](mailto:jinroh77@gmail.com)** 으로 보내 주세요.
문제가 생긴 상황(무엇을 눌렀는지, 어떤 파일이었는지)과 앱 버전(`⚙️ 설정 → 버전 기록`)을 함께 적어 주시면 빨리 확인할 수 있습니다.


---

## 🗒️ 버전 기록

앱 안의 **`⚙️ 설정` → `버전 기록`** 패널에서도 확인할 수 있습니다(v1.34.0 부터, 이전에는 ❓ 설명서 탭).

| 버전 | 날짜 | 주요 내용 |
|------|------|-----------|
| **v1.46.0** | 2026-12-23 | 미리보기의 체크박스·라디오를 클릭하면 원문까지 반영(라디오 목록 `- ( )` 추가), 편집기·미리보기의 ◀ 화살표가 커서를 따라 실시간으로 같은 줄 표시, Confluence 연동 테스트가 폴더 링크에서 실패하던 문제 수정 |

> 이전 버전 기록은 앱의 **`⚙️ 설정 → 버전 기록`** 또는 [Releases](https://github.com/wbslog/jm-markdowneditor-release/releases) 에서 볼 수 있습니다.


---

## 📜 라이선스

본 소프트웨어는 **프리웨어**입니다. 자세한 조건은 [LICENSE](https://github.com/wbslog/jm-markdowneditor-release/blob/main/LICENSE) 파일(한/영)에 있습니다.

| 구분 | 내용 |
|------|------|
| ✅ 허용 | 개인·기업·기관의 **무료 사용**(업무·상업 환경 내부 사용 포함), 조직 내 배포, 개인적 소스 열람·수정, 무료·원본 그대로 공유 |
| ❌ 금지 | **판매·재판매·유료 배포·대여**, 재라이선스, 이름을 바꾼 배포(리브랜딩), 유료 제품·서비스에 포함, 저작권 표시 제거 |
| 🚫 역분석 금지 | 배포된 실행 파일(exe/app)의 **리버스 엔지니어링·디컴파일·디스어셈블·압축/난독화 해제** 금지. 역분석 결과물(복원 소스·파생물·변형본)을 만들거나 **재배포하면 라이선스 위반** → 라이선스 즉시 종료, 모든 복제본 삭제 의무, 저작권법 등에 따른 민·형사 책임 |
| ⚠️ 보증 | 무보증(AS-IS) — 사용으로 인한 손해에 대해 책임지지 않음 |

Copyright (c) 2026 **Shin.DoYeon** · [jinroh77@gmail.com](mailto:jinroh77@gmail.com)
