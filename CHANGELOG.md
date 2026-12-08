# 변경 기록

pane-mod의 버전별 변경 사항을 최신 버전부터 적습니다. 버전 번호는 [Semantic Versioning](https://semver.org/lang/ko/)을 따릅니다. 기능을 추가하면 minor 버전을, 문제만 고치면 patch 버전을 올립니다. 설치본을 새 버전으로 바꾸는 방법은 [INSTALL.md](INSTALL.md) 6장에 있습니다.

## 1.3.0 (2026-12-08)

Claude Code 2.1.333부터 2.1.339까지의 mod 변경점을 반영했습니다. 이제 Claude Code 2.1.337 이상이 필요하며, 2.1.339에서 시험했습니다.

### 추가

- 승인 창, 질문, 대화 상자처럼 세션이 사람의 응답을 기다리는 동안 ` ● WORKING ` 대신 정보색(기본 테마에서는 하늘색)의 ` ◐ WAITING ` 배지와 기다리는 대상(`permission prompt`, `input needed` 등)을 보여 줍니다(`session.state` 이벤트). 힌트 줄 레이아웃에서는 `waiting: permission prompt`처럼 적습니다. 스프라이트 동작과 소리는 바뀌지 않습니다.
- **프롬프트 캐시의 상태**를 보여 줍니다(`usage().promptCache`). 캐시가 살아 있으면 만료까지 남은 시간을 분 단위로 올림해서 `warm 4m`로, 만료되었으면 `cold`로 적습니다. pane에서는 모델 카드의 토큰 행 끝에, band에서는 모델 행의 비용 뒤에 붙습니다.

### 변경

- **권한 모드**를 Claude Code가 가진 값(`$.state`의 `engine`·`mode`)으로 표시합니다. 세션이 시작될 때 값을 읽으므로 첫 프롬프트 전에도 `mode --` 대신 실제 모드가 보이고, Shift+Tab 등으로 모드가 바뀌면 다음 프롬프트를 기다리지 않고 바로 다시 그립니다. Claude Code가 이 값을 주지 않는 화면에서는 전처럼 프롬프트를 보낼 때 갱신합니다.
- **context 사용률**을 `/context`와 같은 기준으로 계산합니다. 모델의 창보다 작은 자동 압축 창이 정해져 있으면(`CLAUDE_CODE_AUTO_COMPACT_WINDOW`, 설정, 계정 등) 그 창(`rawMaxTokens`)으로 나누고, 모델 카드의 `98k/200k`도 그 창 크기를 적습니다. 1.2.1까지는 언제나 모델의 창으로 나눴기 때문에, 압축 창이 작은 세션에서는 사용률이 실제보다 낮게 보였습니다. context 경고(`▲ context 85%`)도 같은 값을 씁니다.
- diff 보기에서 **diff만 스크롤**되고, 파일 이름과 버튼이 있는 카드는 위에 고정됩니다(`Box`의 `overflowY: 'scroll'`, 터미널에서만). 다른 화면에서는 전처럼 pane 전체가 스크롤됩니다.
- 보관 한도를 넘은 로그 파일을 `/bin/rm` 대신 `$.fs.remove`로 지웁니다. 외부 프로그램을 실행하지 않으므로 Desktop 앱에서도 파일을 지울 수 있고, 외부 프로그램을 실행하는 경우는 `f: open file` 하나로 줄었습니다. 지울 수 없는 파일은 전처럼 내용을 비웁니다.
- 필요한 Claude Code 버전을 2.1.319에서 2.1.337로 올렸습니다.

### 수정

- Claude Code 2.1.334 이상의 `claude plugin validate`가 보고하던 타입 경고를 고쳤습니다. Pane의 `placement`에 `full`이 추가되었기 때문입니다. pane-mod는 `full` 배치를 요청하지 않으므로 동작은 바뀌지 않습니다.

### 문서

- README와 README.en.md의 요구 사항, 화면 구성, 설정 표, 힌트 줄, pane의 카드, diff 보기, 로그 스크롤, 로그 보관, 표시 항목과 출처, 이 mod가 컴퓨터에서 하는 일을 고쳤습니다.
- INSTALL.md의 요구 버전과 버전 표기를 고치고, 7장에 context 사용률과 WAITING 배지의 문제 해결을 추가했습니다.
- AGENTS.md의 기준 문서, 구조, hook 목록(28개), 테스트 작성 방법을 고쳤습니다.

## 1.2.1 (2026-11-30)

Claude Code 2.1.332에서 나오는 경고 두 가지에 대응했습니다. 필요한 Claude Code 버전은 2.1.319 그대로입니다.

### 변경

- 서브에이전트 패널의 행을 mod의 `ui.render` hook(`AgentRow`)으로 그립니다. 1.2.0은 플러그인의 `settings.json`으로 `subagentStatusLine`을 지정했는데, Claude Code가 이 방식에 `subagentStatusLine is deprecated in favor of mods and will stop working in a future release` 경고를 표시하고 이후 버전에서 없앨 예정이기 때문입니다. 행의 내용은 전과 같고, 행의 내용(`body`)만 바꾸므로 나머지는 Claude Code가 그리는 그대로입니다. 이 기능은 Claude Code 2.1.326 이상에서 동작하며, 그보다 낮은 버전에서는 패널이 기본 행을 그립니다.
- 플러그인의 `settings.json`과 `scripts/subagent-rows.sh`를 없앴습니다. mod가 데이터 폴더의 `subagents/<세션 ID>.jsonl`에 행을 쓰고 세션이 끝날 때 `/bin/rm`으로 지우던 일도 더 이상 하지 않습니다.

### 수정

- Claude Code 2.1.332의 `claude plugin validate`가 보고하던 타입 경고(`Type '"dock" | "inline" | "widget"' is not assignable to type '"dock" | "inline" | null'`)를 고쳤습니다. Pane의 `placement`에 Desktop 앱에서 최소화한 pane을 뜻하는 `widget`이 추가되었기 때문입니다. pane-mod는 `widget` 배치를 요청하지 않으므로 동작은 바뀌지 않습니다.

### 문서

- README와 README.en.md의 "서브에이전트 패널의 행", "이 mod가 컴퓨터에서 하는 일", 구조 표를 새 방식에 맞게 고쳤습니다. 외부 프로그램을 실행하는 경우는 두 가지로 줄었습니다.
- INSTALL.md 7장에 deprecated 경고의 해결 방법을 추가하고, 서브에이전트 패널의 문제 해결을 고쳤습니다.
- AGENTS.md의 기준 문서, 구조, hook 목록(26개), 작업 규칙을 고쳤습니다.

## 1.2.0 (2026-11-11)

Claude Code 2.1.297부터 2.1.322까지의 mod 변경점을 반영했습니다. 이제 Claude Code 2.1.319 이상이 필요합니다.

### 추가

- subagents 카드의 행을 누르면 그 서브에이전트의 **transcript를 메인 화면에** 띄웁니다(`$.ui.view`). 보고 있는 서브에이전트는 이름에 밑줄이 그어지고, 그 행을 다시 누르거나 목록 위의 `m: ◀ main conversation`을 누르면 메인 대화로 돌아갑니다. `agents: list`이면 band의 행도 누를 수 있습니다. 끝난 서브에이전트와 따로 뜬 tmux 서버에서 도는 teammate는 Claude Code가 transcript를 열어 주지 않으므로 누를 수 없습니다.
- 플러그인의 `settings.json`으로 Claude Code의 `subagentStatusLine`을 지정해서, 입력창 아래 **서브에이전트 패널의 행**을 band의 행과 같은 내용(이름과 타입, 작업 설명, 경과 시간, 도구 호출 수, 실행 중인 도구, 토큰 수)으로 그립니다. mod가 데이터 폴더의 `subagents/<세션 ID>.jsonl`에 행을 쓰고, `scripts/subagent-rows.sh`가 그 파일을 출력합니다. 사용자 설정에 `subagentStatusLine`이 있으면 그 설정이 우선하고, `agents: off`이면 패널은 기본 행을 그립니다. agent teams의 teammate 행에는 Claude Code가 이 설정을 적용하지 않습니다.
- 설정 `colorTheme`(기본값 `default`)으로 HUD의 **색 테마**를 고릅니다. `darcula`, `one-dark`, `github-dark`는 IntelliJ의 Darcula, Atom의 One Dark, GitHub의 어두운 테마의 색조로 WORKING 배지, 프로젝트와 branch, 게이지, effort, 권한 모드, 서브에이전트·작업·로그의 표시, 바뀐 줄 수, 카드 테두리를 그립니다. 초록은 여유, 빨강은 한도 근처처럼 색이 뜻하는 바는 어느 테마에서나 같습니다. 설정 항목은 모두 30개입니다.

### 변경

- pane의 바탕을 칠하지 않고 터미널의 배경색을 그대로 씁니다(`$.ui.open`의 `backgroundColor: 'transparent'`).
- 끝난 뒤 `SendMessage`로 다시 실행된 서브에이전트의 행은 경과 시간과 도구 호출 수를 새 실행부터 셉니다. 자기 백그라운드 작업을 기다리다 그 작업이 끝나서 깨어난 서브에이전트는 끝난 적이 없으므로 처음 실행부터 이어서 셉니다.
- `modelColor`와 `cardColor`의 기본값을 `claude`·`subtle`에서 `auto`로 바꿨습니다. `auto`는 색 테마의 색을 따르며, 기본 테마에서는 전과 같은 색입니다. 색을 적어 둔 경우에는 테마와 관계없이 그 색을 씁니다.
- 기본 테마에서 권한 모드 `acceptEdits`와 로그의 거절 표시(`⊘`)는 effort xhigh와 같은 주황(`#ffa726`)으로, 권한 모드 `plan`은 완료 표시와 같은 초록(`#66bb6a`)으로 맞췄습니다. 테마마다 색의 역할 수를 줄이기 위한 변경이며, 색의 차이는 거의 보이지 않습니다.
- `Text`의 deprecated된 `bold` 대신 `weight`를 씁니다.
- 필요한 Claude Code 버전을 2.1.292에서 2.1.319로 올렸습니다. `weight`(2.1.299), `$.ui.view`(2.1.300), 플러그인 폴더의 스크립트를 가리키는 `subagentStatusLine`(2.1.319)이 이 버전부터 동작합니다.

### 수정

- Claude Code 2.1.299부터 `turn.start`가 서브에이전트와 teammate의 턴에도 발생하면서 생긴 문제를 고쳤습니다. 메인 턴이 끝날 때 백그라운드 서브에이전트가 남아 있으면 스프라이트가 `working`에 머물렀고, 메인 턴이 없는 동안 teammate의 턴이 시작되면 다음 메인 턴의 로그 줄이 teammate의 프롬프트를 제목으로 기록했습니다. 이제 서브에이전트와 teammate의 턴은 스프라이트와 작업 로그에 영향을 주지 않습니다.
- 백그라운드 서브에이전트나 셸의 완료 알림으로 시작된 턴은 로그 줄의 제목에 알림에서 태그만 뺀 내용(작업 ID, 도구 호출 ID, 출력 파일 경로)을 적었습니다. 이제 알림의 요약(`Agent "…" finished` 등)을 제목으로 씁니다. 알림과 함께 보낸 프롬프트가 있으면 그 프롬프트를 씁니다.

### 문서

- README에 "서브에이전트 보기", "서브에이전트 패널의 행", "색 테마" 절을 추가했습니다. "이 mod가 컴퓨터에서 하는 일"에는 스크립트 실행과 행 파일의 쓰기·삭제를 적었습니다. README.en.md에도 같은 내용을 반영했습니다.
- INSTALL.md 2장의 설정 표에 `colorTheme`을 추가하고, 7장에 서브에이전트 패널의 문제 해결을 추가했습니다.
- AGENTS.md를 Claude Code 2.1.322의 문서와 타입 선언에 맞춰 고쳤습니다.

## 1.1.0 (2026-10-13)

### 추가

- pane에 **changes 카드**를 추가했습니다. Edit·Write로 파일을 고친 가장 최근 턴의 파일 목록과, 파일마다 추가하거나 삭제한 줄 수를 보여 줍니다. 그 턴 안에서 원래 내용으로 되돌린 파일은 목록에서 뺍니다.
- changes 카드의 행을 누르거나 숫자 키(`1`~`9`)를 누르면 pane 전체에 그 파일의 **diff**를 보여 줍니다. `w`로 바뀐 부분과 전체 파일을 오가고, `p`·`n`으로 이전 파일과 다음 파일로 넘어가며, `b`로 카드 화면으로 돌아갑니다.
- 설정 `showChanges`(기본값 `true`)를 추가했습니다. 설정 항목은 모두 29개입니다.

### 변경

- `paneOrder`의 기본값에 `changes`를 추가했습니다(`tasks,agents,context,recent,changes,log`). `paneOrder`를 직접 정해 두었다면, changes 카드는 적어 둔 카드들 뒤에 다른 카드와 함께 기본 순서대로 붙습니다.
- diff를 만들려고, Edit·Write가 끝난 뒤 그 파일을 한 번 다시 읽습니다. 512 KiB가 넘는 파일은 줄 수 대신 `?`를 적고 diff를 그리지 않습니다.

### 수정

- 환경 변수 `CLAUDE_PLUGIN_DATA`가 다른 플러그인의 데이터 폴더를 가리키면, 그 폴더에 로그를 쓰던 문제를 고쳤습니다. Claude Code의 Bash 도구 안에서 Claude Code를 다시 실행했을 때 이런 일이 생겼습니다. 이제는 이름이 `pane-mod-`로 시작하는 폴더만 따르고, 그 밖에는 `~/.claude/plugins/data/pane-mod-pane-mod`를 씁니다.

### 문서

- README 맨 위에 데모 화면과 빠른 시작을 두고, 자세한 설명은 아래로 옮겼습니다.
- `--plugin-dir`로 작업 사본을 실행할 때 설치본을 끄라는 안내를 뺐습니다. 작업 사본은 그 세션에서만 설치본을 대신합니다.
- 작업 사본은 설치할 때 고른 설정 대신 기본값으로 실행되면서도 설치본과 같은 로그 폴더를 씁니다. 그래서 기본 보관 한도에 따라 로그가 지워지지 않도록, 설정을 `--settings` 파일로 넘기는 방법을 INSTALL.md 3장에 적었습니다.
- 이 변경 기록(CHANGELOG.md)을 추가했습니다.

## 1.0.0 (2026-10-12)

첫 공개 버전입니다.

- 프로젝트, 모델과 effort, 사용량과 한도, 컨텍스트, Claude의 작업, 서브에이전트, 작업 로그를 pane의 카드로 보여 줍니다. 화면에 따라 입력창 위의 band나 힌트 줄 한 줄로도 그립니다.
- 세션별 작업 로그를 파일로 보관하고, 검색, 상세 보기, Markdown 파일 열기를 지원합니다.
- 승인 창 아래 한 줄에 기다린 시각과 사용 한도 경고를 보여 줍니다. toast나 소리로 알리지는 않습니다.
- 사용자가 지정한 idle·working 스프라이트를 움직이고, 상태별 소리를 재생합니다.
