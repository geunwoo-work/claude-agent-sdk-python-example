# Claude Agent SDK for Python — Examples

[`claude-agent-sdk`](https://github.com/anthropics/claude-agent-sdk-python) 공식 examples를 학습용으로 묶어둔 저장소다. 각 파일은 SDK의 한 기능(MCP 툴 / hooks / subagents / permission / session 등)을 작은 단위로 보여준다.

원본: <https://github.com/anthropics/claude-agent-sdk-python/tree/main/examples>

---

## 사전 요구사항

- **Python 3.10 이상**
- **Claude Code CLI** — examples는 내부적으로 `claude` 명령을 subprocess로 띄운다. 미설치면 `CLINotFoundError`.
  ```bash
  npm install -g @anthropic-ai/claude-code
  claude --version
  ```
- **Anthropic 계정 인증** — Claude Code에 한 번 로그인해두면 별도 환경변수 없이도 동작한다. 직접 키를 쓰고 싶다면:
  ```bash
  export ANTHROPIC_API_KEY=sk-ant-...
  ```

---

## 설치 (uv 권장)

```bash
git clone git@github.com:geunwoo-work/claude-agent-sdk-python-example.git
cd claude-agent-sdk-python-example

uv sync                                          # 기본 의존성
uv sync --extra session-stores                   # session_stores 예제까지
uv sync --extra session-stores --extra trio      # trio 변주까지
```

`uv` 대신 `pip`을 쓰는 경우:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e .                                 # 기본
pip install -e '.[session-stores,trio]'          # 옵셔널 그룹 포함
```

---

## 실행 패턴

대부분 단일 파이썬 스크립트다. 다음 둘 중 한 가지로 실행한다.

```bash
# uv
uv run python examples/quick_start.py

# 활성화된 venv
python examples/quick_start.py
```

> ⚠️ 일부 예제는 **현재 작업 디렉토리에 파일을 만든다** (`hello.py`, `hello.txt`, `safe_output/`). 깔끔히 격리하려면 `mkdir -p /tmp/sdk-demo && cd /tmp/sdk-demo` 후 `uv run --project <이 레포 경로> python <레포 경로>/examples/...py` 형태로 실행.

---

## Examples 한눈에

| 파일 | 무엇을 보여주나 |
|---|---|
| `quick_start.py` | `query()` 한 번으로 메시지를 받아본다. SDK 첫 실행. |
| `mcp_calculator.py` | `@tool` + `create_sdk_mcp_server`로 in-process MCP 툴 만들기. |
| `tools_option.py` | `allowed_tools` / `disallowed_tools`로 도구 화이트·블랙리스트. |
| `tool_permission_callback.py` | `can_use_tool` 콜백으로 툴 호출 직전 사람-in-the-loop 승인. |
| `max_budget_usd.py` | 누적 비용이 임계치를 넘으면 자동 종료 (`max_budget_usd`). |
| `hooks.py` | `HookMatcher`로 PreToolUse / PostToolUse 등 라이프사이클 훅. |
| `agents.py` | `AgentDefinition`으로 서브에이전트 등록 + 라이프사이클 훅. |
| `filesystem_agents.py` | `.claude/agents/*.md` 파일에서 서브에이전트 자동 로드. |
| `plugin_example.py` | `plugins=[{"type": "local", "path": "..."}]`로 로컬 플러그인 + skills. |
| `setting_sources.py` | `setting_sources=["user", "project"]`로 settings/skills 자동 발견. |
| `system_prompt.py` | `system_prompt`로 페르소나/제약 직접 주입. |
| `streaming_mode.py` | `ClaudeSDKClient`로 양방향 스트리밍 + `resume=`. |
| `streaming_mode_ipython.py` | Jupyter/IPython 환경에서 스트리밍. |
| `streaming_mode_trio.py` | `trio` 런타임 변주. |
| `include_partial_messages.py` | 토큰 단위 부분 메시지 수신 (스트리밍 UI). |
| `stderr_callback_example.py` | `claude` CLI의 stderr 캡처해서 디버깅. |
| `session_stores/` | 대화 내역 영속화: Postgres / Redis / S3 reference 어댑터. |

자세한 설명은 각 파일 상단 docstring과 코드 안 주석을 참고. `session_stores/`는 별도의 [README](examples/session_stores/README.md)를 둔다.

---

## 추천 학습 순서

처음 SDK를 만진다면 다음 순서를 권한다 — "내가 직접 도입한다"는 시점의 자연스러운 누적 흐름이다.

1. `quick_start.py` — 일단 한 번 굴려본다
2. `mcp_calculator.py` — 내 도구를 붙여본다
3. `tool_permission_callback.py` — 사람-in-the-loop 승인
4. `hooks.py` — 자동 가드레일
5. `agents.py` — 역할 나누기 (멀티 에이전트)
6. `plugin_example.py` — 패키징·배포
7. `session_stores/` — 장기 대화와 resume

---

## 자주 만나는 문제

- **`CLINotFoundError`** — `claude` 명령이 PATH에 없다. `npm install -g @anthropic-ai/claude-code` 후 `which claude`로 확인.
- **`tool_permission_callback.py`에서 y/N 프롬프트가 안 뜬다** — 정상이다. 콜백 안의 화이트리스트(Read/Glob/Grep/Bash/Write/Edit)에 걸리지 않는 *모르는 도구*가 호출돼야만 `input()` 분기로 떨어진다. 강제로 보고 싶으면 화이트리스트 분기를 주석 처리하거나 `WebSearch`/`WebFetch`처럼 화이트리스트 밖의 도구를 쓰는 프롬프트를 던질 것.
- **`input()`이 즉시 EOF로 처리된다** — 백그라운드/파이프로 실행 중이다. 반드시 인터랙티브 터미널에서 직접 실행.
- **session_stores 예제의 백엔드 의존성 에러** — `uv sync --extra session-stores`로 옵셔널 그룹 설치.

---

## 라이선스

원작자 [Anthropic, PBC](https://www.anthropic.com/)의 [MIT License](LICENSE)를 그대로 따른다. examples 코드는 원본 [`anthropics/claude-agent-sdk-python`](https://github.com/anthropics/claude-agent-sdk-python) 저장소에서 가져왔다.
