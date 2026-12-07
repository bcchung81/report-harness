# 보고서 도구 설치 핸드오프 — Windows · Orca · Claude Code (report-harness · slop-rewrite · exa)

한 줄 요약: Windows PC의 Orca(터미널 앱) 안에서 쓰는 Claude Code에 보고서 도구 3묶음(report-harness 전부, slop-rewrite, exa 웹 검색)을 **user 전역 범위**로 설치하고, 같은 이름으로 이미 설치된 것은 user 전역으로 맞추는 절차서입니다. 작성일 2026-12-07.

- 독자: 대상 PC의 Claude Code 세션(주 독자)과 그 옆의 사용자. 대상은 Windows 10/11 + Orca + Claude Code(설치·로그인 완료)로 가정합니다.
- **시작하는 법**: 사용자가 대상 PC의 다운로드 폴더에 `report-tools-handoff-<날짜>.zip`(이 문서 묶음 + `.env.local`)을 둡니다. 에이전트는 이 zip을 `$env:TEMP\report-tools\bundle`에 풀어 이 README를 읽고 시작합니다. 설치 위치는 `$HOME\workspace\report-harness`(2단계에서 GitHub clone)이고, zip의 `.env.local`은 3단계가 `$DOC`(= `$HOME\workspace\report-harness\docs\report-tools-handoff`)로 복사합니다. 2단계 뒤로는 `$DOC\README.md`를 읽습니다(같은 문서가 GitHub report-harness 저장소에도 있음).
- 문서 묶음(저장소 안 `docs/report-tools-handoff/`): `README.md`, `files/exa`(CLI), `files/exa-search/SKILL.md`(스킬), `.env.example` — 모두 git에 올라갑니다. `.env.local`은 올라가지 않습니다.
- cross-verify 스킬은 스킬 10개에 함께 들어가지만 패널 CLI(codex·agy)는 이 문서 범위 밖입니다 — 대상 PC에 없으면 그 스킬만 쓰지 않습니다.
- Orca 동작은 macOS Orca 1.4.291에서 관찰한 것입니다. Windows에서 다르면 **확인하며 진행 — 다르면 사용자에게 묻기**로 합니다(이 문서에서 「확인하며 진행」 표시가 붙은 곳 모두).

## 1. 지켜야 할 것

| 규칙 | 내용 |
|---|---|
| 키 값 | 대화·로그·보고·커밋 어디에도 쓰지 않습니다. 사용자에게 키를 대화창에 붙여 달라고 하지 않습니다. 키가 든 MCP(korean-law·context7)에는 `claude mcp get`을 쓰지 않습니다(값이 나옴). |
| 키 입력 방식 | 키는 사용자가 `.env.local`에 편집기(메모장)로 직접 넣습니다. |
| 에이전트의 몫 | `Start-Process "URL"`로 발급 페이지를, `notepad.exe "$DOC\.env.local"`로 편집기를 띄우고, 채울 줄 이름을 알리고, 「끝」 답을 받은 뒤 **값 없이 참/거짓만** 확인합니다. |
| 설치 범위 | 전부 user 전역. 스킬 `$HOME\.claude\skills\`, MCP `claude mcp add -s user`, 플러그인 `--scope user`. project·local 범위로 새로 설치하지 않습니다. |
| 기존 설치 | 이 문서가 다루는 이름만 user 전역으로 맞추고 그 밖의 것은 건드리지 않습니다(5절). 바꾸기 전에 백업하고, 바꾼 것은 값 없이 보고에 적습니다. 지우는 일은 사용자에게 한 번 확인받습니다. |
| 재시작 | 끝나면 Orca와 Claude Code를 다시 시작해야 PATH·스킬·MCP가 잡힙니다. |
| 중복 설치 금지 | report-harness를 「플러그인 설치」와 「스킬 복사」로 두 번 넣지 않습니다(스킬·kordoc 중복). 이 문서는 **스킬 복사 + user MCP** 방식입니다. |
| 실패 보고 | 실패는 실패라고 보고합니다. 선택 항목이 막히면 건너뛰고 이유를 적습니다. **필수**: kordoc MCP · report-harness 스킬 10개 · slop-rewrite 진입 스킬 · exa CLI. |
| 지어내지 않기 | 이 문서에 없는 설치 명령을 만들어 쓰지 않습니다. Windows·Orca 동작이 문서와 다르면 추측해서 고치지 말고, 보이는 것을 사용자에게 보여 주고 묻습니다. |

## 2. 작업 행동 지침

설치하는 에이전트가 따르는 지침이자, 13단계(선택)에서 대상 PC의 user 전역 CLAUDE.md에 그대로 덧붙일 블록입니다. 아래 코드 블록이 단일 출처입니다(13단계 명령이 이 README에서 블록을 그대로 꺼냅니다).

```markdown
<!-- report-tools-handoff:behavior v1 -->
## 행동 지침

속도보다 신중함을 앞세운다. 사소한 일은 판단해서 줄여 적용한다.

1. **작업 전에 생각한다.** 가정은 명시하고, 불확실하면 묻는다. 해석이 여러 개면 조용히 하나를 고르지 말고 제시한다. 더 단순한 방법이 있으면 말하고, 타당하면 반대한다. 불분명하면 멈추고 무엇이 불분명한지 짚어서 묻는다.
2. **단순함이 먼저다.** 요청 범위만 한다. 요청하지 않은 기능·추상화·설정을 넣지 않고, 일어날 수 없는 상황의 오류 처리도 넣지 않는다. 문서도 요청하지 않은 장이나 표를 붙이지 않는다. 200줄로 쓴 것이 50줄로 되면 다시 쓴다.
3. **외과적으로 고친다.** 필요한 곳만 건드리고 기존 서식·문체를 따른다. 관련 없는 문제를 발견하면 고치지 말고 알린다. 내 변경 때문에 안 쓰게 된 것만 치운다. 바뀐 모든 줄이 사용자 요청으로 거슬러 올라가야 한다.
4. **검증 가능한 목표를 정하고 확인될 때까지 한다.** 여러 단계 작업은 「1. [단계] → 검증: [확인]」 형식의 짧은 계획으로 적는다. 성공 기준이 약하면 먼저 강하게 정한다. 분석·문서는 수치·ID·날짜를 원문과 대조하고, 생성한 한글 문서는 렌더로 확인하고, 파일을 옮긴 뒤에는 존재 여부를 확인한다. 테스트 우선(TDD)은 사용자가 요청할 때만 한다. 실패는 실패라고 보고한다.

## 작업 요령

- 셸 작업 디렉터리는 호출 사이에 유지된다 — 절대 경로를 쓰고, 폴더를 옮기기 전에는 상위로 나온다.
- 한글 파일명은 NFC·NFD가 섞일 수 있다 — 비교 전에 NFC로 정규화한다. 일부 zip은 CP949 이름이라 목록에서 글자가 깨진다.
- 한글 문서: 읽기는 kordoc parse_document(이미지 PDF는 ocr: true, 엑셀은 형식을 먼저 확인), 작성·수정은 generate_document·patch_document → render_document로 확인, 검수는 lint_document.
- 삭제·외부 전송·배포처럼 되돌리기 어려운 일은 사용자 지시를 받고 한다. 지울 때는 휴지통으로 보내는 방식을 먼저 쓴다.

## 에이전트 분업

지시받은 작업은 난이도에 맞춰 서브에이전트(Agent 도구의 model·effort)로 실행한다.

| 난이도 | 예 | 모델 · effort |
|---|---|---|
| 쉬움 | 정해진 절차, 한두 파일 수정, 찾기, 규칙이 분명한 변환 | haiku · low |
| 보통 | 여러 파일, 문서 대조, 도구·표 작성, 웹 자료 수집 | sonnet · medium |
| 어려움 | 계약·외부 API 문구 해석, 정합성 보장, 여러 시스템을 엮는 판단 | opus · high |
| 매우 어려움 | 되돌리기 어려운 영향, 원인 불명 장애 | opus · xhigh |

- 메인은 계획·분할·지시·결과 검토·통합·사용자 보고를 맡고, 질문 답·짧은 확인은 직접 한다. 서브에이전트 결과는 실행·원문 대조로 확인한다.
- 지시문에 목표·입력·출력 경로·손대면 안 되는 파일·성공 기준·보고 형식을 적는다. 독립 작업은 병렬로, 앞 결과가 필요한 작업은 그 결과를 본 뒤에 띄운다. 같은 파일을 두 에이전트에 맡기지 않는다. 삭제·외부 전송·배포는 메인이 사용자 지시를 받고 한다.

## 병렬 창(Orca)

- 열기: 지금 터미널을 나눠 만든다(orca terminal split --terminal <지금 터미널 핸들 — PowerShell은 $env:ORCA_TERMINAL_HANDLE, Git Bash는 $ORCA_TERMINAL_HANDLE> …, 필요하면 다시 나눠 2×2). 같은 폴더에서 창마다 claude 세션을 띄운다. 새 탭·terminal create·agent launch·worktree create는 쓰지 않는다.
- 지시: 창마다 공통 규칙 .team/<이름>.md(소유 파일·금지 사항·보고 형식)와 지시문을 주고, 보고서 끝 줄 STATUS: DONE 을 감시한다.
- 회수: 결과를 검토한 뒤 그 창의 claude를 /exit로 끝내고 orca terminal close로 닫는다(claude가 살아 있는 채 닫으면 다른 탭에 되살아난다). 회차마다 orca terminal list --worktree active 로 남은 창을 확인한다.
- 브라우저 자동화 도구처럼 같은 작업 공간을 다투는 도구는 한 번에 한 에이전트만 쓴다.
```

이 설치는 같은 설정 파일(`.claude.json`·skills 폴더)을 고치므로 병렬 창·서브에이전트로 나누지 않고 한 세션에서 차례로 합니다.

## 3. 명령 실행 방법(Windows)

| 항목 | 정한 것 |
|---|---|
| 셸 | Windows의 Claude Code 셸 도구는 Git Bash로 돕니다(Git for Windows 필요). 버전에 따라 PowerShell 도구가 따로 있을 수 있습니다. |
| 명령 블록 | 이 문서의 명령 블록은 PowerShell입니다. **PowerShell 도구가 있으면 그것으로, 없으면 블록 전체를 `$env:TEMP\report-tools\` 아래 `.ps1` 파일로 저장해 Git Bash에서 `powershell.exe -NoProfile -ExecutionPolicy Bypass -File <파일>`로 실행합니다.** 사용자는 Orca의 PowerShell 터미널에 그대로 붙여 넣어도 됩니다. |
| .ps1 인코딩 | Windows PowerShell 5.1은 BOM 없는 `.ps1`을 시스템 코드 페이지로 읽어 한글 문자열이 깨집니다. 저장한 `.ps1`은 BOM 있는 UTF-8로 둡니다(아래 Git Bash 예). 확인하며 진행 |
| 변수 | 셸 상태가 이어지지 않을 수 있어 블록마다 첫 줄에서 `$DOC` 등을 다시 정합니다. |
| 파일 쓰기 | 모든 파일은 BOM 없는 UTF-8로 씁니다(`Write-Utf8NoBom`). `Set-Content -Encoding utf8`은 쓰지 않습니다 — PS 5.1은 BOM을 붙여 SKILL.md 앞머리·`secrets.env` 첫 줄·`report-harness.json`(파이썬 json이 BOM에서 실패)을 깨뜨립니다. |
| 폴더 복사 | `robocopy <원본> <대상> /MIR /XD __pycache__ /NFL /NDL /NJH /NJS` — 종료 코드 0~7은 성공, 8 이상은 실패(`$LASTEXITCODE`로 판정). |
| 권한(600 대신) | `icacls <파일> /inheritance:r /grant:r "$($env:USERNAME):(R,W)"` — `.env.local`·`secrets.env`에 겁니다. |
| MCP 명령 | `claude mcp add … -- cmd /c …`는 Git Bash에 직접 치지 않고 PowerShell 블록으로 실행합니다(Git Bash가 `/c` 같은 인자를 경로로 바꿀 수 있음). |
| JSON 읽기 | Windows PowerShell 5.1의 `ConvertFrom-Json`은 JSON 배열을 한 덩어리로 다음 명령에 넘깁니다. 명령 출력은 `Out-String`으로 합치고 결과를 괄호로 감싸 펼친 뒤 거릅니다(예: `(claude plugin list --json \| Out-String \| ConvertFrom-Json) \| Where-Object …`). |
| 출력 한글 | 블록 첫 줄 `[Console]::OutputEncoding = [Text.Encoding]::UTF8`은 파이썬 출력(한글 경로 포함)을 PowerShell이 바르게 읽게 합니다. |

Git Bash에서 저장한 `.ps1`에 BOM을 붙여 실행하는 예(파일 경로는 저장한 곳으로):

```bash
F="$TEMP/report-tools/step.ps1"          # Write 도구로 블록을 저장한 파일
{ printf '\357\273\277'; cat "$F"; } > "$F.bom.ps1"
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "$F.bom.ps1"
```

블록 머리에 쓰는 줄(블록마다 필요한 줄만 다시 적습니다):

```powershell
[Console]::OutputEncoding = [Text.Encoding]::UTF8
$DOC = "$env:USERPROFILE\workspace\report-harness\docs\report-tools-handoff"
function Write-Utf8NoBom([string]$Path, [string]$Text) { [IO.File]::WriteAllText($Path, $Text, (New-Object Text.UTF8Encoding $false)) }
$kv = @{}; Get-Content -Encoding UTF8 "$DOC\.env.local" | ForEach-Object { if ($_ -match '^\s*([A-Z0-9_]+)\s*=\s*(.*?)\s*$') { $kv[$matches[1]] = $matches[2].Trim('"',"'") } }
```

- 마지막 줄은 `.env.local`을 `$kv`로 읽습니다(값은 출력하지 않음). 채워졌는지는 `[bool]$kv['EXA_API_KEY']`처럼 참/거짓만 출력하고, 명령에 값을 넘길 때는 `-e "LAW_OC=$($kv['LAW_OC'])"`처럼 변수로만 넘깁니다.
- 경로 표기: `$HOME` = `$env:USERPROFILE`. 스킬 `$HOME\.claude\skills`, user MCP·설정 `$HOME\.claude.json`, 플러그인 기록 `$HOME\.claude\plugins\installed_plugins.json`, 개인 명령 폴더 `$HOME\.local\bin`.

## 4. 로컬 설정 파일 .env.local

키와 경로는 **`.env.local` 하나**로 지정합니다.

- 위치: `$DOC\.env.local` (= `$HOME\workspace\report-harness\docs\report-tools-handoff\.env.local`). 저장소 `.gitignore`의 `.env.*` 규칙으로 git에 안 올라갑니다. 권한은 본인 읽기·쓰기만(`icacls`).
- 형식: `이름=값` 한 줄씩(앞뒤 공백·따옴표 없이, 값 뒤 주석 금지).

| 이름 | 필수/선택 | 어디에 반영되나 | 발급 페이지 |
|---|---|---|---|
| EXA_API_KEY | 필수 | 10단계에서 `$HOME\workspace\secrets.env`의 `EXA_API_KEY=` 줄로 옮김(exa CLI가 환경변수 EXA_API_KEY → 이 파일 순으로 읽는 자리) | https://dashboard.exa.ai/api-keys |
| LAW_OC | 선택 | korean-law MCP 등록 때 `-e LAW_OC`로 user 설정(`.claude.json`)에 들어감 | https://open.law.go.kr/LSO/openApi/guideList.do (회원가입 → 로그인 → 「Open API 사용 신청」 → 발급된 OC, 무료) |
| CONTEXT7_API_KEY | 선택(없어도 동작, 한도 낮음) | context7 MCP 등록 때 `-e`로 user 설정에 들어감 | https://context7.com/dashboard |
| REPORTS_DIR · STATE_DIR · KNOWLEDGE_VAULT | 선택 | `$HOME\.claude\report-harness.json`의 `reports_dir` · `state_dir` · `knowledge_vault`로 병합(빈 값은 건드리지 않음). `~`를 써도 하네스가 Windows 홈(`$env:USERPROFILE`)으로 펼칩니다 | - |

마련하는 법: 기준 PC에서 채워 둔 `.env.local`이 다운로드 폴더의 zip에 들어 있고, 3단계가 `$DOC\.env.local`로 복사합니다. zip은 **사용자가 USB 같은 직접 경로로** 옮깁니다(메일·메신저·git 금지). zip이 없으면 3단계에서 `.env.example`을 복사해 만든 뒤 6단계에서 채웁니다.

에이전트 규칙: `.env.local`을 `Get-Content`로 화면에 출력·인용하지 않습니다. 3절의 `$kv` 읽기 줄로만 읽고, 참/거짓만 출력합니다.

## 5. 기존 설치 조정 원칙

대상 PC에 같은 이름의 플러그인·스킬·MCP가 이미 있으면 **user 전역으로 맞춥니다.** 4단계에서 점검 결과와 조정 목록을 사용자에게 보여 주고 한 번 확인받은 뒤, 각 설치 단계의 「이미 있을 때」대로 처리합니다.

| 대상 | 원칙 |
|---|---|
| 다루는 이름 | 스킬 10개(report-pipeline, report-research, report-analyze, report-draft, report-export, report-review, report-writing, report-doctor, humanizer, cross-verify) + exa-search + 진입 스킬 slop-rewrite·taste-builder·styleguide-builder, MCP kordoc·korean-law·context7, 플러그인 insane-search·firecrawl, report-harness 플러그인. **그 밖의 것은 건드리지 않습니다.** |
| MCP — user 범위 | 같은 이름이 있고 설정이 다르면(판 다름·`cmd /c` 없음·키 갱신) `.claude.json`을 `.claude.json.bak-yyyyMMdd-HHmm`로 복사한 뒤 `claude mcp remove <이름> -s user` → 문서 명령으로 다시 add. 같으면 건너뜁니다. |
| MCP — local 범위 | 그 프로젝트 폴더로 가서(`Push-Location <경로>`) `claude mcp remove <이름> -s local` 뒤 user로 등록합니다. 같은 이름이 local에 있으면 그 프로젝트에서는 local이 user보다 앞서 user 설정이 쓰이지 않기 때문입니다. |
| MCP — project 범위 | `.mcp.json`(저장소에 올라가는 파일)은 고치지 않고 알리기만 합니다. |
| MCP — 비교 방법 | 키가 든 서버는 `claude mcp get`을 쓰지 않고 점검 스크립트(4단계 `rt-check.py`)로만 비교합니다. 스크립트는 이름·범위·판정만 내고 env 값은 출력하지 않습니다. |
| 플러그인 | insane-search·firecrawl이 project/local 범위면 `claude plugin install <id> --scope user` 뒤 그 프로젝트 폴더에서 `claude plugin uninstall <id> --scope <원래 범위>`. 비활성이면 `claude plugin enable <id> --scope user`. |
| report-harness 플러그인 | 어느 범위든 설치돼 있으면 이 문서 방식과 스킬·kordoc이 겹치므로, 사용자 확인 뒤 `claude plugin uninstall report-harness@report-harness --scope <범위>`. |
| 스킬 | `$HOME\.claude\skills`의 같은 이름은 `$HOME\.claude\skills-backup-yyyyMMdd\`(스킬 폴더 밖 — 안에 두면 옛 스킬이 같이 읽힐 수 있음)로 옮긴 뒤 새로 설치합니다. 프로젝트 `.claude\skills`에 같은 이름이 있으면 둘이 겹친다고 알리고 그 프로젝트 사본을 지울지 묻습니다. |
| 설정 파일 | `report-harness.json`이 있으면 백업(`.bak-yyyyMMdd-HHmm`) 뒤 `.env.local`에 값이 있는 키만 바꾸고 나머지 키는 둡니다(병합). `secrets.env`에 `EXA_API_KEY` 줄이 있으면 백업 뒤 그 줄 값만 바꿉니다(다른 줄은 그대로). |
| 애매하면 | user 전역과 어긋나는 project·local 사본은 user로 옮기는 것이 기본이고, 판단이 애매하면 묻습니다. |

## 6. 기준 판

| 대상 | 출처 | 기준 판 | 비고 |
|---|---|---|---|
| report-harness | https://github.com/bcchung81/report-harness (공개) | 0.7.7 — 이 문서와 같은 커밋(main) | 설치한 판은 `git log -1 --oneline`으로 보고에 적습니다. |
| kordoc MCP | npm | kordoc@4.24.59 | 하네스가 고정한 판. 다른 판으로 바꾸지 않습니다. |
| slop-rewrite | https://github.com/byungjunjang/slop-rewrite (공개) | 기준 커밋 fb01a12 | |
| exa CLI | 저장소 안 `files/exa` | sha256 c7f7b5d8b38aa716050041104ddb9484f67e77da847b2ebbea0a19a5bb0ca123 (11,411바이트) | |
| exa-search 스킬 | 저장소 안 `files/exa-search/SKILL.md` | sha256 d65ead78384f6dea0f0a6f75ea2b5c31ebdabefcc71f6a882c854142544d194c | |

저장소의 `.gitattributes`(`docs/report-tools-handoff/files/** -text`)로 동봉 파일은 바이트 그대로 받습니다. 그래도 clone은 두 저장소 모두 `git clone -c core.autocrlf=false`로 합니다.

## 7. 한눈에 보기

모두 user 전역입니다.

| 구분 | 이름 | 종류 | 설치 위치 | 필수/선택 | 키 | 키 발급 페이지 |
|---|---|---|---|---|---|---|
| report-harness | 스킬 10개(5절 목록) | 스킬 | `$HOME\.claude\skills\<이름>` | 필수 | 없음 | - |
| report-harness | kordoc | MCP | user 설정 | 필수 | 없음 | - |
| report-harness | korean-law | MCP | user 설정 | 선택 | LAW_OC | https://open.law.go.kr/LSO/openApi/guideList.do |
| 조사 도구 | context7 | MCP | user 설정 | 선택 | CONTEXT7_API_KEY(선택) | https://context7.com/dashboard |
| 조사 도구 | insane-search | 플러그인(스킬) | user | 선택 | 없음 | - |
| 조사 도구 | firecrawl | 플러그인(스킬+원격 MCP) | user | 선택 | 로그인(OAuth) | 재시작 뒤 /mcp에서 인증 |
| slop-rewrite | 저장소 + 진입 스킬 | 스킬 | `$HOME\workspace\slop-rewrite` + `$HOME\.claude\skills\` | 필수(진입 스킬 slop-rewrite) | 없음 | - |
| exa | exa CLI + exa-search 스킬 | CLI·스킬 | `$HOME\.local\bin\exa`(+`exa.cmd`) + `$HOME\.claude\skills\exa-search` | 필수(CLI) | EXA_API_KEY | https://dashboard.exa.ai/api-keys |

## 8. 실행 순서 요약

1. 사전 점검(python3 처리 포함) → 2. report-harness clone + DOC → 3. .env.local 놓기(다운로드 zip → `$DOC`) → 4. 기존 설치 점검(보고·확인만) → 5. 스킬 10개 → 6. .env.local 채우기 → 7. MCP + 조정 → 8. 플러그인 + 조정 → 9. slop-rewrite → 10. exa → 11. report-harness.json 병합 → 12. Orca 프로필 반영 → 13. (선택) 행동 지침 CLAUDE.md → 14. 재시작 뒤 최종 확인 → 15. 보고(26절 형식).

## 9. 1단계 사전 점검

```powershell
foreach ($c in 'winget', 'git', 'node', 'python', 'python3', 'claude') {
  $cmd = Get-Command $c -ErrorAction SilentlyContinue
  if ($cmd) { "{0}: {1}" -f $c, $cmd.Source } else { "{0}: 없음" -f $c }
}
git --version; node -v; python --version; claude --version
"ANTHROPIC_API_KEY(지금 셸): {0}" -f [bool]$env:ANTHROPIC_API_KEY
"ANTHROPIC_API_KEY(사용자 환경변수): {0}" -f [bool][Environment]::GetEnvironmentVariable('ANTHROPIC_API_KEY', 'User')
```

- 없는 것은 설치합니다: `winget install --id Git.Git -e` / `winget install --id OpenJS.NodeJS.LTS -e` / `winget install --id Python.Python.3.12 -e`. **winget도 없으면 사용자에게 묻고 멈춥니다.** 설치 뒤에는 Orca를 다시 열어야 PATH가 잡힙니다(다시 연 뒤 이 블록을 반복).
- node는 18 이상(npx 필요), python은 3.9 이상. report-harness의 파이썬 스크립트는 표준 라이브러리만 씁니다.
- 인증 주의(하네스 설치 문서 0-1절): `ANTHROPIC_API_KEY` 환경변수가 있으면 구독 로그인이어도 API 종량제로 과금됩니다. 구독으로 쓰려면 비워 둡니다. 에이전트는 **값을 읽지 않고** 참/거짓만 확인하며, 참이면 사용자에게 알립니다.

### 9-1. python3 명령 만들기

report-harness 스킬들이 `python3`를 20곳 이상에서 부릅니다. python.org 설치판(winget 포함)은 `python`·`py`만 만들고, `python3`는 Microsoft Store 앱 실행 별칭(스토어를 여는 가짜)일 수 있습니다.

```powershell
$py = (Get-Command python -ErrorAction SilentlyContinue).Source
if (-not $py -or $py -like '*\WindowsApps\*') { throw 'python이 없거나 스토어 별칭임 — 사용자에게 알리고 멈춤' }
python -c "import sys; print(sys.version.split()[0], sys.version_info >= (3, 9))"   # True여야 함
$dir = Split-Path $py
if (Test-Path "$dir\python3.exe") { 'python3.exe 이미 있음' } else { Copy-Item $py "$dir\python3.exe"; 'python3.exe 만듦' }
(Get-Command python3).Source
python3 --version
```

Git Bash(Claude Code의 셸 도구)에서도 확인합니다.

```bash
python3 --version && command -v python3
```

- 두 셸 모두 버전이 나와야 합니다. 스토어가 열리거나 오류가 나면 사용자에게 「설정 > 앱 > 고급 앱 설정 > 앱 실행 별칭」에서 `python3`·`python` 별칭을 끄도록 안내한 뒤 다시 확인합니다.
- 복사가 권한 오류로 실패하면 사용자에게 묻습니다.

→ 확인: git·node·python·python3·claude 버전이 나옴(python3는 두 셸 모두). ANTHROPIC_API_KEY 상태를 사용자에게 알림.

## 10. 2단계 report-harness clone + DOC 정의

```powershell
$WS = "$env:USERPROFILE\workspace"
New-Item -ItemType Directory -Force $WS | Out-Null
if (Test-Path "$WS\report-harness\.git") { git -C "$WS\report-harness" pull }
else {
  if (Test-Path "$WS\report-harness") { $old = "$WS\report-harness.bak-$(Get-Date -Format yyyyMMdd-HHmm)"; Move-Item "$WS\report-harness" $old; "git이 아닌 기존 폴더를 백업으로 옮김: $old" }
  git clone -c core.autocrlf=false https://github.com/bcchung81/report-harness "$WS\report-harness"
}
$DOC = "$WS\report-harness\docs\report-tools-handoff"
Get-ChildItem -Force $DOC | Select-Object Name
git -C "$WS\report-harness" log -1 --oneline
```

→ 확인: 목록에 `README.md` `.env.example` `files`가 보임(`.env.local`은 아직 없을 수 있음). 이후 블록은 첫 줄에서 `$DOC`를 다시 정합니다.

## 11. 3단계 .env.local 놓기(다운로드 zip에서 복사)

```powershell
$DOC = "$env:USERPROFILE\workspace\report-harness\docs\report-tools-handoff"
$f   = "$DOC\.env.local"
$acl = "$($env:USERNAME):(R,W)"
# 다운로드 폴더 — OneDrive 등으로 옮겨졌을 수 있어 셸에서 실제 위치를 받음
$dl = try { (New-Object -ComObject Shell.Application).Namespace('shell:Downloads').Self.Path } catch { $null }
if (-not $dl) { $dl = "$env:USERPROFILE\Downloads" }
$zip = Get-ChildItem -LiteralPath $dl -Filter 'report-tools-handoff-*.zip' -ErrorAction SilentlyContinue | Sort-Object LastWriteTime -Descending | Select-Object -First 1
if ($zip) {
  $tmp = "$env:TEMP\report-tools\bundle"
  if (Test-Path $tmp) { Remove-Item $tmp -Recurse -Force }
  Expand-Archive -LiteralPath $zip.FullName -DestinationPath $tmp -Force
  $src = Get-ChildItem $tmp -Recurse -Force -File | Where-Object { $_.Name -eq '.env.local' -and $_.FullName -notmatch '__MACOSX' } | Select-Object -First 1
  if (-not $src) { Remove-Item $tmp -Recurse -Force; throw "zip($($zip.Name))에 .env.local이 없음 — 사용자에게 알리고 멈춤" }
  $readme = Get-ChildItem $tmp -Recurse -File | Where-Object { $_.Name -eq 'README.md' -and $_.FullName -notmatch '__MACOSX' } | Select-Object -First 1
  if ($readme -and (Get-FileHash $readme.FullName).Hash -ne (Get-FileHash "$DOC\README.md").Hash) { 'zip의 README가 저장소 README와 다름 — 저장소(clone한) 쪽을 따르고 사용자에게 알림' }
  if (Test-Path $f) { $bak = "{0}.bak-{1}" -f $f, (Get-Date -Format 'yyyyMMdd-HHmm'); Copy-Item $f $bak; icacls $bak /inheritance:r /grant:r $acl | Out-Null; "기존 .env.local 백업: $bak" }
  Copy-Item -LiteralPath $src.FullName -Destination $f -Force
  Unblock-File -LiteralPath $f
  Remove-Item $tmp -Recurse -Force          # 키가 든 임시 사본을 남기지 않음
  ".env.local 복사: {0} → {1}" -f $zip.Name, $f
} elseif (Test-Path $f) { 'zip 없음 — 이미 있는 .env.local을 씀' }
else { Copy-Item "$DOC\.env.example" $f; 'zip 없음 — .env.example로 새로 만듦(6단계에서 채움)' }
icacls $f /inheritance:r /grant:r $acl | Out-Null
$kv = @{}; Get-Content -Encoding UTF8 $f | ForEach-Object { if ($_ -match '^\s*([A-Z0-9_]+)\s*=\s*(.*?)\s*$') { $kv[$matches[1]] = $matches[2].Trim('"',"'") } }
foreach ($k in 'EXA_API_KEY', 'LAW_OC', 'CONTEXT7_API_KEY', 'REPORTS_DIR', 'STATE_DIR', 'KNOWLEDGE_VAULT') { "{0}: {1}" -f $k, [bool]$kv[$k] }
```

- 다운로드 폴더의 `report-tools-handoff-*.zip`(가장 최근 것)을 임시로 풀어 `.env.local`만 `$DOC`로 복사합니다. 있던 `.env.local`은 백업하고, 임시로 푼 폴더는 바로 지웁니다. macOS에서 만든 zip의 `__MACOSX` 폴더는 무시합니다.
- 값은 보지 않고 줄별 참/거짓만 출력합니다.
- 다운로드 폴더의 zip은 지우지 않습니다. 키가 들어 있으니 설치가 끝나면 지울지 사용자에게 묻습니다(보고의 「남은 일」).

→ 확인: `$DOC\.env.local`이 있고 `icacls $f` 결과에 본인 계정만 보임.

## 12. 4단계 기존 설치 점검(보고만)

점검 스크립트 `rt-check.py`를 만들어 실행합니다. 이 단계는 **아무것도 바꾸지 않습니다.** 7단계·12단계도 같은 스크립트로 판정합니다.

```powershell
[Console]::OutputEncoding = [Text.Encoding]::UTF8
$DOC = "$env:USERPROFILE\workspace\report-harness\docs\report-tools-handoff"
function Write-Utf8NoBom([string]$Path, [string]$Text) { [IO.File]::WriteAllText($Path, $Text, (New-Object Text.UTF8Encoding $false)) }
New-Item -ItemType Directory -Force "$env:TEMP\report-tools" | Out-Null
$code = @'
# rt-check.py — 이 문서가 다루는 이름만 본다. 키·환경변수 값은 출력하지 않는다.
import glob, json, os, re, sys
HOME = os.path.expanduser("~")
MCP = {"kordoc": ("kordoc@4.24.59", None),
       "korean-law": ("korean-law-mcp", "LAW_OC"),
       "context7": ("@upstash/context7-mcp", "CONTEXT7_API_KEY")}
SKILLS = ["report-pipeline", "report-research", "report-analyze", "report-draft", "report-export",
          "report-review", "report-writing", "report-doctor", "humanizer", "cross-verify",
          "exa-search", "slop-rewrite", "taste-builder", "styleguide-builder"]

def same_path(a, b):
    return os.path.normcase(os.path.abspath(a)) == os.path.normcase(os.path.abspath(b))

def env_local(doc):
    kv, p = {}, os.path.join(doc, ".env.local")
    if os.path.exists(p):
        for line in open(p, encoding="utf-8-sig"):
            m = re.match(r"\s*([A-Z0-9_]+)\s*=\s*(.*?)\s*$", line)
            if m:
                kv[m.group(1)] = m.group(2).strip("\"'")
    return kv

def claude_json(d):  # 기본 계정은 $HOME\.claude.json, 그 밖의 설정 폴더는 폴더 안 .claude.json
    if same_path(d, os.path.join(HOME, ".claude")):
        return os.path.join(HOME, ".claude.json")
    return os.path.join(d, ".claude.json")

def load(p):
    try:
        with open(p, encoding="utf-8-sig") as f:
            return json.load(f)
    except FileNotFoundError:
        return {}

def words(s):
    return [str(s.get("command", ""))] + [str(a) for a in s.get("args", [])]

def wrapped(s):
    w = [x.lower() for x in words(s)]
    return w[0] in ("cmd", "cmd.exe") and w[1:2] == ["/c"]

def verdict(name, s, kv):
    # same 그대로 둠 / diff 지우고 다시 넣음 / hold 다르지만 .env.local에 키가 없어 다시 넣으면 기존 키가 사라짐
    pkg, key = MCP[name]
    shape = wrapped(s) and pkg in words(s)
    env = s.get("env") or {}
    if key and not kv.get(key) and env.get(key):
        return "same" if shape else "hold"
    if key and env.get(key, "") != kv.get(key, ""):
        return "diff"
    return "same" if shape else "diff"

def config_dirs():
    ds = [os.environ.get("CLAUDE_CONFIG_DIR"), os.environ.get("ORCA_CLAUDE_CONFIG_DIR"), os.path.join(HOME, ".claude")]
    orca = os.environ.get("ORCA_USER_DATA_PATH")
    if orca:
        ds += sorted(glob.glob(os.path.join(orca, "claude-profiles", "*", "home")))
    out = []
    for d in ds:
        if d and not any(same_path(d, o) for o in out):
            out.append(d)
    return out

def report(doc):
    kv = env_local(doc)
    for d in config_dirs():
        data = load(claude_json(d))
        print("== 설정 폴더:", d, "| 파일 있음:", bool(data))
        for n, s in sorted((data.get("mcpServers") or {}).items()):
            tag = ("대상, 판정=" + verdict(n, s, kv)) if n in MCP else "대상 아님(건드리지 않음)"
            print("  user MCP", n, "| npx:", "npx" in " ".join(words(s)).lower(), "| cmd /c:", wrapped(s), "|", tag)
        for proj, pv in sorted((data.get("projects") or {}).items()):
            for n in sorted(set(pv.get("mcpServers") or {}) & set(MCP)):
                print("  local MCP", n, "@", proj)
        print("  같은 이름 스킬:", [n for n in SKILLS if os.path.isdir(os.path.join(d, "skills", n))])
    cwd = os.getcwd()
    print("== 지금 폴더:", cwd)
    print("  project MCP(.mcp.json, 고치지 않음):", sorted(set(load(os.path.join(cwd, ".mcp.json")).get("mcpServers") or {}) & set(MCP)))
    print("  project 스킬(.claude/skills):", [n for n in SKILLS if os.path.isdir(os.path.join(cwd, ".claude", "skills", n))])

def decide(doc):  # 지금 CLAUDE_CONFIG_DIR(없으면 기본 계정)만 판정해 JSON으로
    kv = env_local(doc)
    d = os.environ.get("CLAUDE_CONFIG_DIR") or os.path.join(HOME, ".claude")
    data = load(claude_json(d))
    servers = data.get("mcpServers") or {}
    out = {"dir": d, "user": {}, "local": {}, "hold": []}
    for n, (pkg, key) in MCP.items():
        out["user"][n] = verdict(n, servers[n], kv) if n in servers else "absent"
        out["local"][n] = []
        for proj, pv in (data.get("projects") or {}).items():
            s = (pv.get("mcpServers") or {}).get(n)
            if s is None:
                continue
            if key and not kv.get(key) and (s.get("env") or {}).get(key):
                out["hold"].append(n + " @ " + proj)
            else:
                out["local"][n].append(proj)
    print(json.dumps(out, ensure_ascii=False))

if sys.argv[1] == "report":
    report(sys.argv[2])
else:
    decide(sys.argv[2])
'@
Write-Utf8NoBom "$env:TEMP\report-tools\rt-check.py" $code
python -X utf8 "$env:TEMP\report-tools\rt-check.py" report $DOC
'== 플러그인(지금 세션)'
(claude plugin list --json | Out-String | ConvertFrom-Json) | Where-Object { $_.id -match '^(insane-search|firecrawl|report-harness)@' } | Select-Object id, scope, enabled, projectPath | Format-Table -AutoSize
```

- 「지금 폴더」는 Claude Code를 연 폴더입니다. Orca 프로필이 있으면 프로필마다의 `.claude.json`도 함께 봅니다(플러그인 목록은 12단계에서 프로필마다 봄).
- `claude plugin list --json`의 출력 모양이 위 필드(id·scope·enabled·projectPath)와 다르면 출력의 필드 이름을 보고 맞춥니다. 확인하며 진행
- 결과를 표로 사용자에게 보여 줍니다: 무엇이 어느 범위에 있는지, 5절대로 무엇을 옮기거나 바꿀지(값 없이). **사용자의 확인을 받은 뒤** 5단계로 갑니다. report-harness 플러그인 제거와 프로젝트 스킬 사본 삭제는 따로 묻습니다.

## 13. 5단계 report-harness 스킬 10개

저장소의 `skills\` 폴더 그대로 복사합니다. report-* 스킬은 형제 폴더 `..\report-pipeline`을 찾으므로 **10개가 같은 폴더에 나란히** 있어야 합니다.

```powershell
$src = "$env:USERPROFILE\workspace\report-harness\skills"
$sk  = "$env:USERPROFILE\.claude\skills"
$bk  = "$env:USERPROFILE\.claude\skills-backup-$(Get-Date -Format yyyyMMdd)"
New-Item -ItemType Directory -Force $sk | Out-Null
$fail = @()
foreach ($s in 'report-pipeline', 'report-research', 'report-analyze', 'report-draft', 'report-export', 'report-review', 'report-writing', 'report-doctor', 'humanizer', 'cross-verify') {
  if (-not (Test-Path "$src\$s\SKILL.md")) { $fail += "$s(저장소에 없음)"; continue }
  if (Test-Path "$sk\$s") {                                   # 이미 있으면 백업으로 옮김
    New-Item -ItemType Directory -Force $bk | Out-Null
    $dst = "$bk\$s"; if (Test-Path $dst) { $dst = "$bk\$s-$(Get-Date -Format HHmmss)" }
    Move-Item "$sk\$s" $dst
  }
  robocopy "$src\$s" "$sk\$s" /MIR /XD __pycache__ /NFL /NDL /NJH /NJS | Out-Null
  if ($LASTEXITCODE -ge 8) { $fail += "$s(robocopy $LASTEXITCODE)" }
}
if ($fail) { '실패: ' + ($fail -join ', ') } else { '10개 복사 끝' }
```

- 이미 있을 때: 위 블록이 `skills-backup-날짜`로 옮깁니다(옮긴 이름은 보고에 적음). 4단계에서 프로젝트 `.claude\skills`에 같은 이름이 나왔으면 사용자 답대로 처리합니다.
- 저장소에 10개 중 없는 폴더가 있으면 그대로 보고하고 멈춥니다.

→ 확인: `Get-ChildItem "$env:USERPROFILE\.claude\skills" | Where-Object Name -match '^(report-|humanizer|cross-verify)'`에 10개, 각 폴더에 `SKILL.md`. 설치 판은 `git -C "$env:USERPROFILE\workspace\report-harness" log -1 --oneline`.

## 14. 6단계 .env.local 채우기

필수 `EXA_API_KEY`, 선택 `LAW_OC`·`CONTEXT7_API_KEY`가 3단계에서 False였으면 채웁니다. 에이전트가 발급 페이지와 메모장을 띄우고, 그 페이지에서 할 일과 채울 줄 이름을 알린 뒤 「끝」 답을 기다렸다가 다시 참/거짓으로 확인합니다. 선택 키는 사용자가 「건너뛰기」를 고를 수 있고, 건너뛴 항목은 보고에 적습니다.

**Exa (필수)**

- 띄우기: `Start-Process "https://dashboard.exa.ai/api-keys"` 와 `notepad.exe "$DOC\.env.local"`
- 페이지에서 할 일: Exa 가입·로그인 → API Keys에서 키 만들기 → 복사.
- 채울 줄: `EXA_API_KEY=` 뒤에 붙여 넣고 저장(따옴표·공백 없이).
- 확인: 아래 확인 블록에서 `EXA_API_KEY: True`

**법제처 OC (선택)**

- 띄우기: `Start-Process "https://open.law.go.kr/LSO/openApi/guideList.do"` 와 `notepad.exe "$DOC\.env.local"`
- 페이지에서 할 일: 회원가입 → 로그인 → 「Open API 사용 신청」 → 발급된 OC 확인(무료).
- 채울 줄: `LAW_OC=`
- 확인: `LAW_OC: True` (없으면 korean-law만 등록하지 않고 나머지는 정상)

**Context7 (선택 — 키 없이도 동작하나 한도 낮음)**

- 띄우기: `Start-Process "https://context7.com/dashboard"`(로그인 페이지로 넘어감) 와 `notepad.exe "$DOC\.env.local"`
- 페이지에서 할 일: 로그인 → 대시보드에서 API 키 복사.
- 채울 줄: `CONTEXT7_API_KEY=`
- 확인: `CONTEXT7_API_KEY: True`

확인 블록(값은 출력하지 않음):

```powershell
$DOC = "$env:USERPROFILE\workspace\report-harness\docs\report-tools-handoff"
$kv = @{}; Get-Content -Encoding UTF8 "$DOC\.env.local" | ForEach-Object { if ($_ -match '^\s*([A-Z0-9_]+)\s*=\s*(.*?)\s*$') { $kv[$matches[1]] = $matches[2].Trim('"',"'") } }
foreach ($k in 'EXA_API_KEY', 'LAW_OC', 'CONTEXT7_API_KEY') { "{0}: {1}" -f $k, [bool]$kv[$k] }
```

## 15. 7단계 MCP(kordoc · korean-law · context7) + 조정

`rt-check.py`의 판정대로 처리합니다: `absent` 새로 등록, `same` 건너뜀, `diff` 백업 뒤 지우고 다시 등록, `hold` 그대로 두고 보고. local 범위 사본은 지우고 user로 등록합니다. 12단계에서 Orca 프로필마다 다시 실행하므로 **이 블록은 PowerShell 도구가 있어도 `$env:TEMP\report-tools\rt-mcp.ps1`(BOM 있는 UTF-8)로 저장해 실행합니다.**

```powershell
[Console]::OutputEncoding = [Text.Encoding]::UTF8
$DOC = "$env:USERPROFILE\workspace\report-harness\docs\report-tools-handoff"
$kv = @{}; Get-Content -Encoding UTF8 "$DOC\.env.local" | ForEach-Object { if ($_ -match '^\s*([A-Z0-9_]+)\s*=\s*(.*?)\s*$') { $kv[$matches[1]] = $matches[2].Trim('"',"'") } }
$v = python -X utf8 "$env:TEMP\report-tools\rt-check.py" decide $DOC | ConvertFrom-Json
"설정 폴더: {0} | kordoc={1} korean-law={2} context7={3}" -f $v.dir, $v.user.kordoc, $v.user.'korean-law', $v.user.context7
$CJ = if ($env:CLAUDE_CONFIG_DIR) { Join-Path $env:CLAUDE_CONFIG_DIR '.claude.json' } else { "$env:USERPROFILE\.claude.json" }
if (Test-Path $CJ) { Copy-Item $CJ ("{0}.bak-{1}" -f $CJ, (Get-Date -Format 'yyyyMMdd-HHmm')) }
foreach ($n in 'kordoc', 'korean-law', 'context7') {
  foreach ($proj in @($v.local.$n)) {                        # local 사본은 user 설정을 가리므로 뺌
    if ($proj) { Push-Location $proj; claude mcp remove $n -s local; Pop-Location; "local에서 뺌: {0} @ {1}" -f $n, $proj }
  }
  if ($v.user.$n -eq 'diff' -and ($n -ne 'korean-law' -or $kv['LAW_OC'])) { claude mcp remove $n -s user }
}
if ($v.user.kordoc -in 'absent', 'diff') { claude mcp add -s user kordoc -- cmd /c npx -y kordoc@4.24.59 mcp }
if ($v.user.'korean-law' -in 'absent', 'diff') {
  if ($kv['LAW_OC']) { claude mcp add -s user korean-law -e "LAW_OC=$($kv['LAW_OC'])" -- cmd /c npx -y korean-law-mcp }
  else { 'LAW_OC 비어 있음 — korean-law 건너뜀(기존 등록은 그대로)' }
}
if ($v.user.context7 -in 'absent', 'diff') {
  if ($kv['CONTEXT7_API_KEY']) { claude mcp add -s user context7 -e "CONTEXT7_API_KEY=$($kv['CONTEXT7_API_KEY'])" -- cmd /c npx -y '@upstash/context7-mcp' }
  else { claude mcp add -s user context7 -- cmd /c npx -y '@upstash/context7-mcp' }
}
if ($v.hold) { '키가 없어 그대로 둔 등록: ' + ($v.hold -join ', ') }
python -X utf8 "$env:TEMP\report-tools\rt-check.py" decide $DOC   # 다시 판정 — 셋 다 same(LAW_OC 없으면 korean-law는 absent)
```

- 네이티브 Windows에서 npx로 띄우는 MCP는 `cmd /c`로 감싸야 합니다. 기존 등록에 `cmd /c`가 없으면 `diff`로 판정돼 다시 등록됩니다.
- `'@upstash/context7-mcp'`의 따옴표는 지우지 않습니다(PowerShell에서 `@`로 시작하는 낱말은 다르게 읽힘).
- kordoc 판은 4.24.59로 고정합니다. 최신으로 바꾸지 않습니다.
- 4단계에서 project 범위(`.mcp.json`)에 같은 이름이 나왔으면 고치지 않고 보고에 적습니다.

→ 확인: 마지막 판정 줄에서 kordoc·context7이 `same`, korean-law는 LAW_OC가 있으면 `same`. `claude mcp list`에 세 이름이 보임(연결 상태는 14단계에서 봄).

## 16. 8단계 플러그인 + 조정

report-research의 tool-playbook이 「있으면 쓰는」 조사 도구입니다. 하나가 실패해도 나머지는 계속하고, 실패하면 이유를 적고 넘어갑니다.

- insane-search: 봇 차단 사이트 조사, 스킬, 키 없음.
- firecrawl: 웹 수집 스킬 + 원격 MCP `https://mcp.firecrawl.dev/v2/mcp-search`.

```powershell
claude plugin marketplace add fivetaku/gptaku_plugins --scope user                 # 이미 있으면 건너뜀
claude plugin marketplace add anthropics/claude-plugins-official --scope user      # 이미 있으면 건너뜀
$pl = @((claude plugin list --json | Out-String | ConvertFrom-Json) | ForEach-Object { $_ })
foreach ($id in 'insane-search@gptaku-plugins', 'firecrawl@claude-plugins-official') {
  $all  = @($pl | Where-Object { $_.id -eq $id })
  $user = $all | Where-Object { $_.scope -eq 'user' } | Select-Object -First 1
  if (-not $user) { claude plugin install $id --scope user }
  elseif (-not $user.enabled) { claude plugin enable $id --scope user }
  else { "{0}: user 범위에 이미 있음" -f $id }
  foreach ($o in ($all | Where-Object { $_.scope -in 'project', 'local' })) {   # 4단계에서 사용자 확인을 받은 것만
    Push-Location $o.projectPath; claude plugin uninstall $id --scope $o.scope; Pop-Location
    "{0}: {1} 범위에서 뺌 @ {2}" -f $id, $o.scope, $o.projectPath
  }
}
(claude plugin list --json | Out-String | ConvertFrom-Json) | Where-Object { $_.id -match '^(insane-search|firecrawl|report-harness)@' } | Select-Object id, scope, enabled, projectPath | Format-Table -AutoSize
```

- project 범위 해제는 그 저장소의 공유 설정을 바꿉니다. 4단계에서 확인을 못 받았으면 그 줄은 건너뛰고 보고합니다.
- **report-harness 플러그인이 어느 범위든 있으면**(마지막 목록에 `report-harness@report-harness`) 사용자 확인 뒤 지웁니다. project·local 범위면 그 `projectPath`로 `Push-Location` 한 뒤 실행합니다.

```powershell
claude plugin uninstall report-harness@report-harness --scope user     # 범위는 목록의 scope 값으로
```

- firecrawl 인증(OAuth)은 **재시작 뒤** 14단계에서 합니다. /mcp에서 `plugin:firecrawl:firecrawl` → Authenticate를 누르면 브라우저가 열립니다. 에이전트 도구 목록에 `mcp__plugin_firecrawl_firecrawl__authenticate`가 보이면 그것을 불러 받은 주소를 `Start-Process`로 띄워도 됩니다.

→ 확인: 마지막 목록에 insane-search·firecrawl이 `user`·enabled, report-harness 플러그인은 없음(사용자가 남기기로 했으면 보고에 적음).

## 17. 9단계 slop-rewrite

저장소를 `$HOME\workspace\slop-rewrite`에 두고, user 전역에서 부를 수 있게 **진입 스킬**을 `$HOME\.claude\skills\`에 만듭니다. 본체 스킬 3개는 저장소 안 `.claude/skills/{slop-rewrite,styleguide-builder,taste-builder}`에 있습니다.

```powershell
$SR = "$env:USERPROFILE\workspace\slop-rewrite"
if (Test-Path "$SR\.git") { git -C $SR pull }
else { git clone -c core.autocrlf=false https://github.com/byungjunjang/slop-rewrite $SR }
git -C $SR log -1 --oneline        # 기준 fb01a12와 다르면 보고에 적음
```

### 17-1. 진입 스킬 3개

slop-rewrite(필수), taste-builder·styleguide-builder(선택, 넣는 쪽을 권함)를 한 번에 만듭니다. 본문의 절대경로는 `$env:USERPROFILE`의 `\`를 `/`로 바꾼 값 + `/workspace/slop-rewrite`입니다(`~`를 쓰지 않음). taste-builder·styleguide-builder의 앞머리(name·description)는 저장소 각 `SKILL.md`에서 **그대로** 가져옵니다(description이 여러 줄 `|` 블록이면 그대로).

```powershell
function Write-Utf8NoBom([string]$Path, [string]$Text) { [IO.File]::WriteAllText($Path, $Text, (New-Object Text.UTF8Encoding $false)) }
$SR  = "$env:USERPROFILE\workspace\slop-rewrite"
$abs = ($env:USERPROFILE -replace '\\', '/') + '/workspace/slop-rewrite'
$sk  = "$env:USERPROFILE\.claude\skills"
$bk  = "$env:USERPROFILE\.claude\skills-backup-$(Get-Date -Format yyyyMMdd)"
$front = @{ 'slop-rewrite' = @'
---
name: slop-rewrite
description: 한국어 문서 윤문·퇴고·AI 티 제거·검토는 slop-rewrite 파이프라인으로 한다. 트리거 · "윤문해줘", "퇴고해줘", "AI 티 없애줘", "검토만", "/slop-rewrite".
---
'@ }
foreach ($n in 'taste-builder', 'styleguide-builder') {           # 저장소 앞머리를 그대로
  $src = @(Get-Content -Encoding UTF8 "$SR\.claude\skills\$n\SKILL.md")
  $end = [Array]::IndexOf($src, '---', 1)
  if ($src[0] -ne '---' -or $end -lt 1) { throw "$n 앞머리를 못 찾음 — 멈춤" }
  $front[$n] = ($src[0..$end] -join "`n") + "`n"
  "{0} 앞머리 키: {1}" -f $n, (($src[1..($end - 1)] | Where-Object { $_ -match '^[A-Za-z_-]+:' } | ForEach-Object { ($_ -split ':')[0] }) -join ', ')
}
$body = @'
본체는 `@ABS@/.claude/skills/@NAME@/SKILL.md` 다. 그 파일을 읽고 따르며, 상대 경로 명령은 `@ABS@` 에서 돌린다. 원칙·스타일가이드·취향은 그 폴더의 것을 쓴다.
'@
foreach ($n in 'slop-rewrite', 'taste-builder', 'styleguide-builder') {
  if (Test-Path "$sk\$n") { New-Item -ItemType Directory -Force $bk | Out-Null; Move-Item "$sk\$n" "$bk\$n-$(Get-Date -Format HHmmss)" }
  New-Item -ItemType Directory -Force "$sk\$n" | Out-Null
  Write-Utf8NoBom "$sk\$n\SKILL.md" ($front[$n] + $body.Replace('@ABS@', $abs).Replace('@NAME@', $n) + "`n")
}
Get-Content -Encoding UTF8 "$sk\slop-rewrite\SKILL.md"
```

- 「앞머리 키」 줄에 name·description 밖의 키가 나오면 그 줄들은 진입 스킬에서 빼고 보고합니다.
- 이미 있을 때: 위 블록이 `skills-backup-날짜`로 옮긴 뒤 새로 만듭니다.

### 17-2. 파이썬 의존성(선택)

- 윤문·검사는 표준 라이브러리만 씁니다. **styleguide-builder(블로그 수집)만** `requirements.txt`(beautifulsoup4, lxml)가 필요합니다: `Push-Location "$env:USERPROFILE\workspace\slop-rewrite"; python -m pip install --user -r requirements.txt; Pop-Location`
- 오류가 나면 억지로 우회하지 말고 사용자에게 묻습니다(건너뛸지 등). `requirements-optional.txt`(pymupdf)는 유지보수용이라 설치하지 않습니다.

### 17-3. 확인

```powershell
Push-Location "$env:USERPROFILE\workspace\slop-rewrite"
python -X utf8 .claude/skills/slop-rewrite/tests/run_acceptance.py
"종료 코드: $LASTEXITCODE"
Pop-Location
```

→ 확인: 종료 코드 0, `$HOME\.claude\skills\slop-rewrite\SKILL.md` 본문의 경로가 실제 폴더를 가리킴. 실패하면 출력 끝부분을 보고에 적음.

주의: `taste/` 폴더에는 개인 코멘트·원문 인용이 쌓입니다. 공개 저장소에 올리지 않습니다(`.gitignore`가 기본 제외).

## 18. 10단계 exa CLI·스킬

exa CLI는 확장자 없는 파이썬3 파일(첫 줄 `#!/usr/bin/env python3`, 표준 라이브러리만)입니다. Git Bash는 이 첫 줄로 `python3`를 불러 실행하고(그래서 9-1이 먼저), PowerShell·cmd에서는 같은 폴더의 `exa.cmd`가 부릅니다.

```powershell
function Write-Utf8NoBom([string]$Path, [string]$Text) { [IO.File]::WriteAllText($Path, $Text, (New-Object Text.UTF8Encoding $false)) }
$DOC = "$env:USERPROFILE\workspace\report-harness\docs\report-tools-handoff"
$bin = "$env:USERPROFILE\.local\bin"
$sk  = "$env:USERPROFILE\.claude\skills\exa-search"
$bk  = "$env:USERPROFILE\.claude\skills-backup-$(Get-Date -Format yyyyMMdd)"
# 1) 동봉 파일 sha256 대조(다르면 중단하고 보고)
$h1 = (Get-FileHash "$DOC\files\exa" -Algorithm SHA256).Hash.ToLower()
$h2 = (Get-FileHash "$DOC\files\exa-search\SKILL.md" -Algorithm SHA256).Hash.ToLower()
if ($h1 -ne 'c7f7b5d8b38aa716050041104ddb9484f67e77da847b2ebbea0a19a5bb0ca123') { throw 'exa 해시 다름 — 중단' }
if ($h2 -ne 'd65ead78384f6dea0f0a6f75ea2b5c31ebdabefcc71f6a882c854142544d194c') { throw 'SKILL.md 해시 다름 — 중단' }
# 2) 이미 있으면 백업
New-Item -ItemType Directory -Force $bin, $sk, $bk | Out-Null
if (Test-Path "$bin\exa")      { Copy-Item "$bin\exa" "$bk\exa.bin" -Force }
if (Test-Path "$bin\exa.cmd")  { Copy-Item "$bin\exa.cmd" "$bk\exa.cmd" -Force }
if (Test-Path "$sk\SKILL.md")  { Copy-Item "$sk\SKILL.md" "$bk\exa-search.SKILL.md" -Force }
# 3) 설치
Copy-Item "$DOC\files\exa" "$bin\exa" -Force
Copy-Item "$DOC\files\exa-search\SKILL.md" "$sk\SKILL.md" -Force
Write-Utf8NoBom "$bin\exa.cmd" ('@python "%~dp0exa" %*' + "`r`n")
# 4) 사용자 PATH(없을 때만 더함 — Orca·Claude Code 재시작 뒤 반영)
$userPath = [Environment]::GetEnvironmentVariable('Path', 'User')
if (($userPath -split ';') -contains $bin) { 'PATH 이미 있음' }
else { [Environment]::SetEnvironmentVariable('Path', $(if ($userPath) { "$userPath;$bin" } else { $bin }), 'User'); 'PATH에 더함' }
```

### 18-1. secrets.env 반영

`.env.local`의 `EXA_API_KEY`를 `$HOME\workspace\secrets.env`로 옮깁니다. 줄이 이미 있으면 백업 뒤 그 줄 값만 바꾸고, 다른 줄은 그대로 둡니다. 셸 프로필·프로젝트 파일에는 키를 복사하지 않습니다.

```powershell
function Write-Utf8NoBom([string]$Path, [string]$Text) { [IO.File]::WriteAllText($Path, $Text, (New-Object Text.UTF8Encoding $false)) }
$DOC = "$env:USERPROFILE\workspace\report-harness\docs\report-tools-handoff"
$kv = @{}; Get-Content -Encoding UTF8 "$DOC\.env.local" | ForEach-Object { if ($_ -match '^\s*([A-Z0-9_]+)\s*=\s*(.*?)\s*$') { $kv[$matches[1]] = $matches[2].Trim('"',"'") } }
$se  = "$env:USERPROFILE\workspace\secrets.env"
$acl = "$($env:USERNAME):(R,W)"
if (-not $kv['EXA_API_KEY']) { throw 'EXA_API_KEY 비어 있음 — 6단계로' }
$lines = @(); $hit = $false
if (Test-Path $se) {
  $bak = "$se.bak-$(Get-Date -Format 'yyyyMMdd-HHmm')"
  Copy-Item $se $bak; icacls $bak /inheritance:r /grant:r $acl | Out-Null
  $lines = @(Get-Content -Encoding UTF8 $se)
}
$out = @(foreach ($l in $lines) { if ($l -match '^\s*EXA_API_KEY\s*=') { $hit = $true; "EXA_API_KEY=$($kv['EXA_API_KEY'])" } else { $l } })
if (-not $hit) { $out += "EXA_API_KEY=$($kv['EXA_API_KEY'])" }
Write-Utf8NoBom $se (($out -join "`n") + "`n")
icacls $se /inheritance:r /grant:r $acl | Out-Null
"secrets.env: EXA_API_KEY 줄 {0}" -f $(if ($hit) { '바꿈' } else { '더함' })
```

→ 확인: `(Select-String -Path "$env:USERPROFILE\workspace\secrets.env" -Pattern '^EXA_API_KEY=.+').Count` → 1(값은 출력하지 않음). 이 세션에서는 `& "$env:USERPROFILE\.local\bin\exa.cmd" search "공공부문 AI 도입 가이드" -n 1`로 시험해도 됩니다(종료 코드 0). 요청마다 비용이 stderr에 찍힙니다(소액). 종료 코드: 1 키 없음 · 2 사용법 · 3 API/네트워크(401 키 문제 · 402 크레딧 부족 · 429 한도).

## 19. 11단계 설정 파일 report-harness.json 병합

하네스는 `CLAUDE_CONFIG_DIR`와 상관없이 `$HOME\.claude\report-harness.json`만 읽습니다(환경변수 `REPORT_HARNESS_CONFIG`로만 바뀜). 없으면 산출물이 실행 위치(cwd)의 `reports\`·`.report-harness\`에 생깁니다. `.env.local`의 경로 값이 있는 키만 바꾸고 나머지 키는 둡니다. 세 값이 모두 비면 파일을 만들거나 바꾸지 않습니다.

```powershell
[Console]::OutputEncoding = [Text.Encoding]::UTF8
function Write-Utf8NoBom([string]$Path, [string]$Text) { [IO.File]::WriteAllText($Path, $Text, (New-Object Text.UTF8Encoding $false)) }
$DOC = "$env:USERPROFILE\workspace\report-harness\docs\report-tools-handoff"
New-Item -ItemType Directory -Force "$env:TEMP\report-tools" | Out-Null
$code = @'
import json, os, re, shutil, sys, time
if os.environ.get("REPORT_HARNESS_CONFIG"):
    sys.exit("REPORT_HARNESS_CONFIG가 설정돼 있음 — 어느 파일에 쓸지 사용자에게 묻고 멈춤")
kv = {}
for line in open(os.path.join(sys.argv[1], ".env.local"), encoding="utf-8-sig"):
    m = re.match(r"\s*([A-Z0-9_]+)\s*=\s*(.*?)\s*$", line)
    if m:
        kv[m.group(1)] = m.group(2).strip("\"'")
keys = {"reports_dir": "REPORTS_DIR", "state_dir": "STATE_DIR", "knowledge_vault": "KNOWLEDGE_VAULT"}
new = {k: kv[v] for k, v in keys.items() if kv.get(v)}
p = os.path.join(os.path.expanduser("~"), ".claude", "report-harness.json")
if not new:
    print("경로 값 없음 — 파일을 만들거나 바꾸지 않음")
    sys.exit(0)
cfg = {}
if os.path.exists(p):
    with open(p, encoding="utf-8-sig") as f:
        cfg = json.load(f)
    shutil.copy2(p, p + time.strftime(".bak-%Y%m%d-%H%M"))
changed = sorted(k for k in new if cfg.get(k) != new[k])
cfg.update(new)
with open(p, "w", encoding="utf-8", newline="\n") as f:
    f.write(json.dumps(cfg, ensure_ascii=False, indent=2) + "\n")
print("작성:", p, "| 바꾼 키:", changed, "| 그대로 둔 키:", sorted(set(cfg) - set(new)))
'@
Write-Utf8NoBom "$env:TEMP\report-tools\rh-config.py" $code
python -X utf8 "$env:TEMP\report-tools\rh-config.py" $DOC
```

| 키 | 뜻 |
|---|---|
| reports_dir | 보고서 산출물 폴더 |
| state_dir | 하네스 상태 폴더(rules.md·lessons.jsonl 등) |
| knowledge_vault | 지식 저장소(Obsidian vault) 경로(선택) |

이 밖에 `template_hwpx`(HWPX 틀, 보통 비움)·`font_dirs`(글꼴 폴더 목록)도 쓸 수 있으나 `.env.local`로는 만들지 않고, 이미 있으면 그대로 둡니다.

→ 확인: 파일이 있으면 `python -m json.tool "$env:USERPROFILE\.claude\report-harness.json"`이 오류 없이 출력됨.

## 20. 12단계 Orca 프로필 반영

Orca 터미널은 `ORCA_USER_DATA_PATH`(Orca 데이터 폴더)·`ORCA_CLAUDE_CONFIG_DIR`(지금 세션이 쓰는 Claude 설정 폴더)·`ORCA_TERMINAL_HANDLE` 같은 환경변수를 넣습니다. Orca는 Claude 계정을 여러 「프로필」로 둘 수 있고, 프로필마다 `$env:ORCA_USER_DATA_PATH\claude-profiles\<id>\home` 폴더를 Claude 설정 폴더(`CLAUDE_CONFIG_DIR`)로 씁니다. 기본(host) 계정은 `$HOME\.claude`를 씁니다. macOS에서 관찰한 구조는 아래와 같습니다(Windows에서는 확인하며 진행 — 폴더 위치·링크 방식이 다르면 추측해서 고치지 말고 사용자에게 보여 주고 묻기).

| 프로필 home 안 | 관찰 | 할 일 |
|---|---|---|
| skills·plugins·agents | `$HOME\.claude` 아래로의 링크(공유) | 링크인지 확인. 링크가 아니면 알리고, 스킬(10개 + exa-search + 진입 스킬)을 그 폴더에도 같은 방식으로 복사할지 묻기 |
| .claude.json(user 범위 MCP 목록) | 프로필마다 따로 있는 실제 파일, 프로필끼리 목록이 달랐음(동기화 안 됨) | 프로필마다 7단계 블록 실행 |
| settings.json(enabledPlugins 등) | 프로필마다 실제 파일, Orca가 맞추는 것으로 보이나 확인 필요 | 프로필마다 플러그인 enabled 확인 |
| CLAUDE.md | 링크가 없었음 | 13단계를 프로필마다 |

(1)~(3) 지금 세션 설정 폴더, 프로필 목록, 링크 확인:

```powershell
$cur = if ($env:CLAUDE_CONFIG_DIR) { $env:CLAUDE_CONFIG_DIR } elseif ($env:ORCA_CLAUDE_CONFIG_DIR) { $env:ORCA_CLAUDE_CONFIG_DIR } else { "$env:USERPROFILE\.claude" }
"지금 세션 설정 폴더: $cur"
$profiles = @()
if ($env:ORCA_USER_DATA_PATH) { $profiles = @(Get-Item "$env:ORCA_USER_DATA_PATH\claude-profiles\*\home" -ErrorAction SilentlyContinue) }
"Orca 프로필 수: {0}" -f $profiles.Count
foreach ($p in $profiles) {
  "== {0}" -f $p.FullName
  foreach ($n in 'skills', 'plugins', 'agents') { Get-Item (Join-Path $p.FullName $n) -ErrorAction SilentlyContinue | Select-Object Name, LinkType, Target | Format-Table -HideTableHeaders | Out-String }
  foreach ($f in '.claude.json', 'settings.json', 'CLAUDE.md') { "{0} 있음: {1}" -f $f, (Test-Path (Join-Path $p.FullName $f)) }
}
```

- `ORCA_USER_DATA_PATH`가 없거나 프로필이 0개면 (4)·(5)는 건너뜁니다(7·8단계가 이미 지금 계정에 반영함).

(4)·(5) MCP와 플러그인을 프로필마다(기본 계정 포함) 맞춥니다. 7단계에서 저장한 `rt-mcp.ps1`을 설정 폴더만 바꿔 다시 실행합니다. 판정이 `same`이면 건너뛰므로 여러 번 돌려도 됩니다.

```powershell
$saved = $env:CLAUDE_CONFIG_DIR
$dirs = @($null) + @(Get-Item "$env:ORCA_USER_DATA_PATH\claude-profiles\*\home" -ErrorAction SilentlyContinue | ForEach-Object FullName)   # $null = 기본 계정
foreach ($d in $dirs) {
  if ($d) { $env:CLAUDE_CONFIG_DIR = $d } else { Remove-Item Env:CLAUDE_CONFIG_DIR -ErrorAction SilentlyContinue }
  "== 설정 폴더: {0}" -f $(if ($d) { $d } else { '기본(host)' })
  powershell.exe -NoProfile -ExecutionPolicy Bypass -File "$env:TEMP\report-tools\rt-mcp.ps1"
  $pl = @((claude plugin list --json | Out-String | ConvertFrom-Json) | ForEach-Object { $_ })
  foreach ($id in 'insane-search@gptaku-plugins', 'firecrawl@claude-plugins-official') {
    $u = $pl | Where-Object { $_.id -eq $id -and $_.scope -eq 'user' } | Select-Object -First 1
    if (-not $u -or -not $u.enabled) { claude plugin enable $id --scope user } else { "{0}: enabled" -f $id }
  }
}
if ($saved) { $env:CLAUDE_CONFIG_DIR = $saved } else { Remove-Item Env:CLAUDE_CONFIG_DIR -ErrorAction SilentlyContinue }
```

- 프로필에서 `claude plugin enable`이 「설치 안 됨」으로 실패하면 플러그인 폴더 공유가 안 된 것입니다. 사용자에게 알리고 그 프로필에서 8단계 설치를 할지 묻습니다.
- 프로필별 local 범위 사본도 같은 블록이 처리합니다(4단계 점검에서 나온 것만, 사용자 확인을 받은 범위에서).
- firecrawl 인증은 프로필마다 따로일 수 있습니다(14단계). 확인하며 진행

(6) 행동 지침 CLAUDE.md는 13단계에서 프로필 home마다 넣습니다.

→ 확인: 위 블록의 각 설정 폴더 판정 줄이 `same`이고 플러그인이 enabled.

## 21. 13단계 (선택) 행동 지침을 user 전역 CLAUDE.md에 넣기

**사용자에게 먼저 묻습니다.** 넣기로 하면 2절의 블록을 지금 세션 설정 폴더의 `CLAUDE.md`(기본 계정은 `$HOME\.claude\CLAUDE.md`)와 Orca 프로필 home마다의 `CLAUDE.md` 끝에 덧붙입니다. 파일이 있으면 백업하고, 표지 주석이 이미 있으면 건너뛰며, 덮어쓰지 않습니다.

```powershell
function Write-Utf8NoBom([string]$Path, [string]$Text) { [IO.File]::WriteAllText($Path, $Text, (New-Object Text.UTF8Encoding $false)) }
$DOC  = "$env:USERPROFILE\workspace\report-harness\docs\report-tools-handoff"
$mark = '<!-- report-tools-handoff:behavior v1 -->'
$readme = [IO.File]::ReadAllText("$DOC\README.md", [Text.Encoding]::UTF8)
$m = [regex]::Match($readme, '(?s)```markdown\r?\n(<!-- report-tools-handoff:behavior v1 -->.*?)\r?\n```')
if (-not $m.Success) { throw 'README에서 행동 지침 블록을 못 찾음 — 멈춤' }
$block = $m.Groups[1].Value -replace "\r\n", "`n"
$targets = @("$env:USERPROFILE\.claude")
if ($env:CLAUDE_CONFIG_DIR) { $targets += $env:CLAUDE_CONFIG_DIR }
if ($env:ORCA_USER_DATA_PATH) { $targets += @(Get-Item "$env:ORCA_USER_DATA_PATH\claude-profiles\*\home" -ErrorAction SilentlyContinue | ForEach-Object FullName) }
foreach ($d in ($targets | Select-Object -Unique)) {
  $f = Join-Path $d 'CLAUDE.md'
  if (Test-Path $f) {
    $old = [IO.File]::ReadAllText($f, [Text.Encoding]::UTF8)
    if ($old.Contains($mark)) { "{0}: 이미 있음 — 건너뜀" -f $f; continue }
    Copy-Item $f ("{0}.bak-{1}" -f $f, (Get-Date -Format 'yyyyMMdd-HHmm'))
    Write-Utf8NoBom $f ($old.TrimEnd() + "`n`n" + $block + "`n")
  } else { Write-Utf8NoBom $f ($block + "`n") }
  "{0}: 덧붙임" -f $f
}
```

→ 확인: 대상마다 `Select-String -Path <CLAUDE.md> -SimpleMatch '<!-- report-tools-handoff:behavior v1 -->'`이 한 줄.

## 22. 14단계 재시작 뒤 최종 확인

사용자가 Claude Code를 끝내고 Orca를 다시 연 뒤 새 Claude Code 세션을 시작합니다(PATH·스킬·MCP 반영). 새 세션에서:

| 확인 | 명령·동작 | 기대 |
|---|---|---|
| MCP | `claude mcp list` | kordoc · korean-law(LAW_OC 있을 때) · context7이 Connected, 명령이 `cmd /c npx …` |
| 플러그인 | `claude plugin list` | insane-search · firecrawl(user, enabled), report-harness 플러그인 없음 |
| firecrawl 인증 | /mcp → `plugin:firecrawl:firecrawl` → Authenticate | 브라우저 로그인 뒤 연결됨(Orca 프로필마다 따로일 수 있음) |
| 하네스 | /report-doctor 한 번 | kordoc 연결 확인 포함 |
| 자동완성 | /report-, /slop-rewrite, /exa-search 입력 | 스킬이 목록에 보임 |
| Git Bash | `python3 --version`, `command -v exa`, `exa search "공공부문 AI 도입 가이드" -n 1` | 버전·경로가 나오고 검색 종료 코드 0 |
| PowerShell | `exa search "공공부문 AI 도입 가이드" -n 1` (`exa.cmd`) | 종료 코드 0 |
| Orca 프로필 | 다른 프로필로 세션을 열어 `claude mcp list` | 같은 MCP가 보임 |

- 스킬 복사 방식이라 doctor가 고정판 대신 `npx -y kordoc mcp`로 안내할 수 있습니다. 실제 등록은 4.24.59입니다.
- PowerShell·cmd에서 exa 출력이나 한글 질의가 깨지면 Git Bash 결과를 기준으로 보고, 다른 점을 보고에 적습니다. 확인하며 진행

## 23. 문제 해결

| 증상 | 원인·조치 |
|---|---|
| kordoc 연결 실패 | PowerShell에서 `npx -y kordoc@4.24.59 mcp`를 직접 실행해 오류를 봅니다(첫 실행은 내려받는 중일 수 있음). 등록 명령에 `cmd /c`가 있는지 `rt-check.py report`로 확인합니다. |
| npx MCP 전부 연결 실패 | 네이티브 Windows는 `cmd /c` 감싸기가 필요합니다. 7단계 블록을 다시 실행하면 `diff`로 판정돼 고쳐집니다. |
| 등록 명령에 `cmd /c`·`--`가 빠짐 / `-y` 옵션 오류 | `(Get-Command claude).Source`가 `.ps1`이면 PowerShell 스크립트 껍데기가 `--`를 먹었을 수 있습니다. 같은 줄을 `claude.cmd`로 불러 보고, 다르면 사용자에게 묻습니다. 확인하며 진행 |
| hwpx 없이 md만 나옴 | kordoc 미연결입니다. |
| korean-law 실패 | LAW_OC 없음이면 정상입니다. |
| python3가 스토어를 열거나 「찾을 수 없음」 | 앱 실행 별칭입니다. 「설정 > 앱 > 고급 앱 설정 > 앱 실행 별칭」에서 `python3`·`python`을 끄고 9-1을 다시 합니다. |
| robocopy가 1·2·3 등을 냄 | 0~7은 성공입니다. 8 이상만 실패로 봅니다. |
| SKILL.md가 스킬로 안 읽힘 / json 오류 / 키 첫 줄이 안 읽힘 | BOM이 붙었을 수 있습니다. `Set-Content -Encoding utf8` 대신 `Write-Utf8NoBom`으로 다시 씁니다. `report-harness.json`은 11단계를 다시 실행하면 BOM 없이 다시 씁니다. |
| .ps1 실행 때 한글이 깨지거나 문자열 오류 | `.ps1`을 BOM 있는 UTF-8로 저장합니다(3절). |
| exa: command not found / `exa`를 인식할 수 없음 | PATH 반영은 Orca·Claude Code 재시작 뒤입니다. 사용자 PATH에 `$HOME\.local\bin`이 있는지 `[Environment]::GetEnvironmentVariable('Path','User')`로 봅니다. |
| exa 401 / 402 / 429 | 401 키 문제, 402 크레딧 부족, 429 한도. |
| 다운로드 zip을 못 찾음 / zip에 .env.local 없음 | zip 이름이 `report-tools-handoff-*.zip`인지, 다운로드 폴더가 OneDrive 등으로 옮겨졌는지 확인합니다. macOS Finder 압축에는 `.env.local`이 들어가고 `__MACOSX` 폴더가 함께 생기며 무시해도 됩니다. |
| .env.local 값이 비어 읽힘 | 줄 형식 `이름=값`(앞뒤 공백·따옴표 없이)을 확인합니다. |
| 스킬이 안 보임 | 재시작했는지, 폴더에 `SKILL.md`가 있는지, Orca 프로필의 skills가 `$HOME\.claude\skills` 링크인지 확인합니다. |
| 한 프로필에서만 MCP가 없음 | MCP는 프로필끼리 동기화되지 않습니다. 12단계 (4)·(5)를 다시 실행합니다. |

## 24. 갱신·제거

갱신:

```powershell
git -C "$env:USERPROFILE\workspace\report-harness" pull     # 그 뒤 5단계 블록 반복
git -C "$env:USERPROFILE\workspace\slop-rewrite" pull       # 진입 스킬은 그대로
```

제거(**사용자 확인 뒤**, Orca 프로필이 있으면 프로필마다):
- `claude mcp remove <이름> -s user`
- `claude plugin uninstall <id> --scope user`
- 스킬은 바로 지우지 않고 `$HOME\.claude\skills-backup-날짜\`로 옮깁니다.
- report-harness 상태 폴더(rules.md·lessons.jsonl)는 지우지 않습니다.

## 25. 참고 (설치 대상 아님)

- 하네스 안전망 훅 2개(초안 린트·hwpx 검증)는 **플러그인으로 설치할 때만** 붙습니다. 스킬 복사 방식에는 없고 기준 PC도 같습니다.
- python-hwpx는 웹앱판 전용이라 설치하지 않습니다.
- claudian 위키(https://github.com/bcchung81/claudian, Obsidian vault)는 `knowledge_vault`용 별도 저장소라 이 문서 범위 밖입니다. 원하면 그 저장소의 INSTALL.md를 따릅니다.
- cross-verify의 패널 CLI(codex·agy)는 이 문서 범위 밖입니다.

## 26. 보고 형식 (설치한 에이전트가 사용자에게 낼 것)

키 값은 어디에도 쓰지 않습니다.

| 항목 | 결과(설치됨/이미 있음/조정함/건너뜀/실패) | 비고(실패 이유·키 등록 여부 — 값 없이) |
|---|---|---|
| .env.local | zip에서 복사함/새로 채움 | zip 이름, 채운 키 이름만 |
| 기존 설치 조정 결과 | | 옮기거나 바꾼 것(이름·원래 범위 → user, 백업 파일 위치), 남겨 둔 것과 이유(project 범위·hold 등) |
| Orca 프로필 반영 | | 프로필 수, 링크 여부, 프로필별 MCP·플러그인 결과 |
| report-harness 스킬 10개 | | 설치 판(git log 한 줄) |
| kordoc MCP | | |
| korean-law MCP | | 키 등록 여부 |
| context7 MCP | | 키 등록 여부 |
| insane-search 플러그인 | | |
| firecrawl 플러그인 | | 인증 여부 |
| slop-rewrite 저장소·진입 스킬 | | 커밋, 시험 결과 |
| exa CLI·스킬 | | 키 등록 여부, Git Bash·PowerShell 검색 시험 종료 코드 |
| report-harness.json | | 경로, 바꾼 키 이름 |
| 행동 지침 CLAUDE.md | 넣음/건너뜀/사용자가 안 함 | 대상 파일 |

그 아래에 적을 것: 재시작 필요 여부, 사용자에게 남은 일(firecrawl 인증, 미입력 키, 앱 실행 별칭 끄기, 키가 든 다운로드 zip 삭제 여부 등), 「확인하며 진행」 자리에서 문서와 달랐던 점.

마지막 줄: `STATUS: DONE` (실패가 있으면 `STATUS: DONE_WITH_FAILURES`)
