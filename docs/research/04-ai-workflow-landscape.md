# 04. AI 에이전트 개발 워크플로 지형도 (2026년 11월 기준)

> 작성일: 2026-11-26 · 목적: repo-man의 "AI 활용 계획" 수립을 위한 근거 자료
> 표기: ✅ 공식 문서에서 확인 · 🔶 2차 출처(블로그, 기사, 벤더 자료, 미검토 프리프린트) · ❓ 확인하지 못함(원출처를 찾지 못했거나 출처끼리 엇갈림)
> Claude Code 기능은 2026-11-26에 [공식 문서 색인(llms.txt)](https://code.claude.com/llms.txt)과 개별 문서 페이지를 직접 열어서 확인했다. 문서가 매주 바뀌므로 구현에 들어가기 전에 다시 확인해야 한다.

---

## 1) 요약

- **2026년 말에 굳어진 것**: 에이전트로 처리량(PR 수, 커밋 수)은 실제로 늘어난다. 다만 그 비용이 **리뷰 부담과 이해 부족**으로 옮겨 간다. 엔터프라이즈 종단 연구에서는 리뷰어 1인당 리뷰 부담이 2배가 됐다([He et al., arXiv 2607.01904](https://arxiv.org/abs/2607.01904) 🔶). AI 설정 파일을 커밋해 둔 저장소는 품질 악화 폭이 더 작았다([Denisov-Blanch et al., arXiv 2608.25241](https://arxiv.org/abs/2608.25241) 🔶, 관찰 연구). 이해 부채는 이제 실제로 측정되는 문제다. Anthropic RCT에서 AI 사용군의 이해도 퀴즈 점수는 50%, 비사용군은 67%였다([Anthropic](https://www.anthropic.com/research/AI-assistance-coding-skills) 🔶, 1차 연구 페이지).
- **Claude Code 기능**: subagent, skill, hook, plugin, MCP, worktree, dynamic workflow, `/code-review`, GitHub Action, Agent SDK, output style(Learning/Explanatory), scheduled task를 모두 공식 문서에서 확인했다 ✅. 실험 단계이거나 프리뷰인 기능은 agent teams(실험, 기본 꺼짐), agent view(research preview), scheduled tasks(research preview), Code Mode(실험), agent hook(실험)이다 ✅.
- **"하나의 오케스트레이터 세션 + subagent 위임" 패턴**은 공식 문서가 권장하는 기본 구조와 맞으므로 **채택을 권장**한다. 단, 사람이 요약만 보게 되는 구조라서 이해 부채 측면에서는 가장 위험한 패턴이기도 하다. 상태는 파일에 두고, 리뷰어에게는 결론이 아니라 산출물만 넘기고, 핵심 경로는 사람이 직접 diff를 읽고 explain-back을 쓰게 하는 장치가 반드시 같이 있어야 한다.
- **추천 워크플로 한 줄 요약**: 사람이 ADR과 스펙을 쓰고 → Plan subagent가 계획을 세우고 → worktree에 격리된 implementer가 테스트부터 구현하고 → 새 컨텍스트의 reviewer와 (핵심 모듈만) 타사 모델이 리뷰하고 → 사람이 explain-back과 퀴즈를 통과한 뒤 merge한다. 이 퀴즈와 이해도 기록 자체를 나중에 repo-man으로 대체한다(dogfooding).

---

## 2) 2026년 말 에이전트 개발 트렌드

### 2.1 표준 관행이 된 것

| 관행 | 근거 | 태그 |
|---|---|---|
| **CLI/터미널 에이전트가 주력**: Claude Code, Codex CLI, Copilot CLI 등 | Microsoft의 2026년 초 Claude Code·Copilot CLI 도입 연구([arXiv 2607.01418](https://arxiv.org/pdf/2607.01418)) | 🔶 |
| **저장소에 에이전트 설정 커밋**: CLAUDE.md, AGENTS.md, 에이전트 정의, skill | RAMP 성숙도 모델. 441개 저장소 대상, 설정 없는 agent-first 저장소는 인지 복잡도 증가율이 +53%로, 설정 있는 저장소(+27%)의 약 2배([arXiv 2608.25241](https://arxiv.org/abs/2608.25241)). 관찰 연구라 인과관계는 아님 | 🔶 |
| **AGENTS.md가 업계 공통 포맷으로 자리잡음** | 2025년 12월 Linux Foundation 산하 Agentic AI Foundation에 MCP, goose와 함께 기증됨([Linux Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation), [OpenAI](https://openai.com/index/agentic-ai-foundation/)). Claude Code도 v2.1.277부터 AGENTS.md를 직접 읽음([memory 문서](https://code.claude.com/docs/en/memory.md)) | ✅ (Claude Code 부분) / 🔶 |
| **병렬 실행과 worktree 격리** | Claude Code 공식 문서가 subagent, agent view, agent teams, dynamic workflows, projects의 5가지 병렬 방식을 정리함([agents](https://code.claude.com/docs/en/agents.md)) | ✅ |
| **AI 코드 리뷰가 사람 리뷰보다 커버리지가 넓어짐** | 2배 처리량 목표를 세운 회사에서 몇 달 만에 자동 리뷰 커버리지가 사람 리뷰를 넘어섬([arXiv 2607.01904](https://arxiv.org/abs/2607.01904)) | 🔶 |

### 2.2 과장(hype)으로 판명되었거나 근거가 약한 것

- **"AI로 개발자가 몇 배 빨라진다"**: METR의 2025년 RCT에서는 오히려 19% 느려졌다. 개발자 본인은 빨라졌다고 느꼈다([METR 2025](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) 🔶). METR는 2026년 2월 후속 실험 데이터가 선택 편향 때문에 "unreliable"하다고 스스로 밝혔다([METR 2026-02](https://metr.org/blog/2026-02-24-uplift-update/) 🔶). 지금 말할 수 있는 것은 "빨라졌을 가능성이 크지만 크기는 모른다"는 정도다.
- **"컨텍스트 파일만 잘 쓰면 성공률이 오른다"**: AGENTS.md를 평가한 연구 v3는 컨텍스트 파일이 과제 성공률을 일반적으로 높이지 않고 추론 비용만 20% 넘게 늘린다고 보고했다([arXiv 2602.11988](https://arxiv.org/abs/2602.11988) 🔶). 다른 ablation 연구도 정확도에는 유의한 변화가 없었다([arXiv 2607.27250](https://arxiv.org/html/2607.27250) 🔶). 반면 RAMP는 품질 비용과 상관관계가 있다고 했다. 즉 **성공률이 아니라 일관성과 품질 유지 쪽 효과**일 가능성이 있다. 근거끼리 충돌하는 상태다.
- **대규모 role-based 멀티에이전트**("PM 에이전트, 개발 에이전트, QA 에이전트…"): Anthropic은 직무별로 쪼개는 것이 "often counterproductive"라고 하고, 컨텍스트 경계를 기준으로 나누라고 권한다([claude.com, 2026-01](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them) 🔶, 벤더 공식 블로그).
- **스펙 도구의 생산성 수치**: Kiro의 "40시간 → 8시간", Spec Kit의 "재생성 사이클 한 자릿수 감소"는 방법론 공개 없이 2차 출처에서만 반복된다 ❓([정리 기사](https://www.thebcms.com/blog/spec-driven-development/)).

### 2.3 실패했거나 사고가 난 것

- **에이전트 CI에 대한 프롬프트 인젝션**: 2026년 2월 "Clinejection" 사고가 있었다. 악성 GitHub 이슈 제목이 AI 트리아지 봇을 탈취했고, 결국 변조된 npm 패키지가 배포됐다([CSA 연구 노트](https://labs.cloudsecurityalliance.org/research/csa-research-note-claude-code-github-action-prompt-injection/), [Vectara 사례 정리](https://github.com/vectara/awesome-agent-failures/blob/main/docs/case-studies/cline-supply-chain-attack.md) 🔶). OWASP 2026 집계에서는 에이전트 보안 데이터의 대부분이 코딩 에이전트에서 나왔다([Help Net Security](https://www.helpnetsecurity.com/2026/06/11/owasp-prompt-injection-ai-security-failures/) 🔶).
- **Slopsquatting**: 에이전트가 환각으로 만들어 낸 패키지 이름을 공격자가 미리 등록하는 공격이다([CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-agents-software-supply-chain-risk-20260/) 🔶).
- **처리량은 늘고 안정성은 떨어지는 트레이드오프**: DORA 2025의 핵심 결론으로 알려져 있다. 응답자 90%의 AI 사용과 AI 도입이 처리량 증가와 연결된다는 점은 Google의 보고서 소개 글에서 확인했다([Google](https://blog.google/technology/developers/dora-report-2025/) 🔶). 안정성과의 음(-)의 관계는 2차 요약에서만 확인했고 보고서 PDF 원문은 열어 보지 못했다 🔶.

---

## 3) Claude Code 기능 인벤토리

> 모두 2026-11-26에 공식 문서로 확인했다(✅). 버전 번호는 문서에 적힌 최소 요구 버전이다. 2026년 11월 최신 릴리스는 2.1.33x대로 보인다([Releasebot](https://releasebot.io/updates/anthropic/claude-code) 🔶, [공식 changelog](https://code.claude.com/docs/en/changelog)).

| 기능 | 무엇을 하는가 | 상태 | 문서 | repo-man에서의 구체적 활용 |
|---|---|---|---|---|
| **Subagents / 커스텀 에이전트 정의** | `.claude/agents/*.md`(YAML frontmatter + 시스템 프롬프트). 필드: `name`, `description`, `tools`, `disallowedTools`, `model`, `permissionMode`, `maxTurns`, `skills`, `mcpServers`, `hooks`, `memory`, `background`, `effort`, `isolation: worktree` 등. 최종 요약만 부모 컨텍스트로 돌아오고, 메인 대화가 직접 띄운 커스텀 subagent는 기본적으로 백그라운드에서 실행된다. 중첩은 기본 3단계까지. 내장 에이전트는 `Explore`, `Plan`, `general-purpose` 등 | ✅ GA | [sub-agents](https://code.claude.com/docs/en/sub-agents.md) | `planner`(읽기 전용), `implementer`(`isolation: worktree`), `reviewer`(읽기 전용, 새 컨텍스트), `quizmaster`(변경분 퀴즈 출제), `researcher`(haiku/sonnet). 저장소에 커밋해서 포트폴리오 산출물로 남긴다 |
| **Forked subagent** (`/subtask`) | 현재 대화 전체를 물려받는 subagent. 일반 subagent는 처음부터 새 컨텍스트로 시작한다 | ✅ | [agents](https://code.claude.com/docs/en/agents.md) | 맥락이 많이 필요한 작업에만 쓴다. 리뷰에는 쓰지 않는다(확증 편향을 그대로 물려받기 때문) |
| **Skills** | `.claude/skills/<name>/SKILL.md`. frontmatter 필드: `description`, `allowed-tools`, `disable-model-invocation`, `context: fork`, `agent`, `paths` 등. 호출될 때만 로드된다. 번들 skill은 `/code-review`, `/batch`, `/simplify`, `/verify`, `/loop`, `/workflow-authoring` 등 | ✅ GA | [skills](https://code.claude.com/docs/en/skills.md) | `/explain-back`(사람이 쓴 설명을 diff와 대조해 빈틈 지적), `/quiz-me`(변경분 3문항 출제, 정답은 숨김), `/adr-new`, `/journal`(빌드 일지 항목 작성). CLAUDE.md에 들어갈 절차를 skill로 옮겨서 기본 컨텍스트를 줄인다 |
| **Hooks** | 라이프사이클 이벤트마다 셸, HTTP, MCP tool, prompt, agent를 실행한다. 이벤트 예: `PreToolUse`, `PostToolUse`, `Stop`, `SubagentStart`, `SubagentStop`, `SessionStart`, `PreCompact`, `InstructionsLoaded`, `WorktreeCreate`. exit 2를 반환하면 동작을 막고 피드백을 준다. `agent` 타입 hook은 실험 단계 | ✅ GA(agent hook만 실험) | [hooks-guide](https://code.claude.com/docs/en/hooks-guide.md), [hooks](https://code.claude.com/docs/en/hooks.md) | `PostToolUse`: 편집 후 포매터와 린터 실행. `SubagentStop`: subagent 결과를 `docs/journal/agent-log/`에 남김(오케스트레이션 로그). `Stop`: "핵심 경로를 바꿨는데 explain-back이 없으면" 경고. `PreToolUse`: 의존성 설치 명령을 검사해 slopsquatting 방지 |
| **Plugins** | skill, agent, hook, MCP, output style, workflow를 하나로 묶어 배포한다. marketplace를 통해 설치. `claude plugin eval`로 플러그인 eval을 돌릴 수 있다 | ✅ GA | [plugins](https://code.claude.com/docs/en/plugins/overview.md), [plugin-evals](https://code.claude.com/docs/en/plugin-evals.md) | 후반에 repo-man의 "이해도 게이트"를 Claude Code 플러그인으로 배포하는 것이 제품 확장 아이디어가 된다. 초기에는 `.claude/`만 쓴다 |
| **MCP servers** | Model Context Protocol로 외부 도구를 연결한다. 도구 정의는 기본적으로 지연 로드된다. 문서는 CLI(`gh` 등)가 있으면 그쪽이 컨텍스트 면에서 더 효율적이라고 권한다 | ✅ GA | [mcp](https://code.claude.com/docs/en/mcp.md) | 초기에는 거의 쓰지 않는다(`gh` CLI로 충분). 나중에 repo-man 자체를 MCP 서버로 노출해서 에이전트가 "이 모듈의 사람 이해도"를 조회하게 만드는 것이 유력한 확장 방향이다 |
| **Git worktrees / 병렬 세션** | `claude --worktree <name>`, subagent에 `isolation: worktree` 지정, `.worktreeinclude`. 기본 위치는 `.claude/worktrees/`. 데스크톱 앱은 세션별로 worktree를 쓸 수 있다 | ✅ GA | [worktrees](https://code.claude.com/docs/en/worktrees.md), [desktop](https://code.claude.com/docs/en/desktop.md) | implementer는 항상 worktree에서 작업한다. 주의: 기본 base는 원격 기본 브랜치(`"fresh"`)라서, 진행 중인 브랜치 위에서 작업시키려면 `worktree.baseRef: "head"`를 설정해야 한다 |
| **Dynamic workflows** | Claude가 JS 스크립트(`agent()`, `pipeline()`, `parallel()`, `phase()`)를 작성하고, 런타임이 많은 subagent를 돌리며 결과를 교차 검증한다. `ultracode` 키워드나 "use a workflow"로 시작하고 `/workflows`로 지켜본다. `.claude/workflows/`에 저장하면 `/이름` 명령이 된다. 실행 중 사용자 입력은 받을 수 없다 | ✅ 유료 플랜 전체(Pro는 `/config`에서 켜야 함) | [workflows](https://code.claude.com/docs/en/workflows.md) | 저장소 전체 감사(예: "모든 analyzer 모듈의 테스트 누락 찾기, 발견 사항은 적대적으로 검증")와 리서치(`/deep-research`). 저장한 워크플로 스크립트는 "결정적 오케스트레이션"의 증거라서 포트폴리오에 넣기 좋다 |
| **Agent teams** | lead와 teammate 구조, 공유 task list, 메시지 교환. **실험 단계, 기본 꺼짐**(`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`). teammate를 worktree로 격리하지 않고, 세션 재개가 안 되며, 토큰 사용량이 많다(plan mode에서 약 7배). 켜 두면 Claude가 이름을 붙인 subagent가 teammate로 띄워진다 | ✅ 실험 | [agent-teams](https://code.claude.com/docs/en/agent-teams.md) | **사용하지 않는 것을 권장.** 오케스트레이터 + subagent 구조와 충돌하고 비용도 크다. 굳이 쓴다면 "경쟁 가설 디버깅" 1회 실험 정도 |
| **Agent view / 백그라운드 세션** | `claude agents`로 여러 백그라운드 세션을 한 화면에서 관리한다 | ✅ research preview | [agent-view](https://code.claude.com/docs/en/agent-view.md) | 세션을 하나만 쓰는 원칙과 맞지 않아서 보조 용도로만 쓴다 |
| **Projects** | claude.ai/code나 데스크톱에서 장기 대화 하나가 클라우드나 로컬 thread를 병렬로 띄운다 | ✅ public beta(Pro/Max/Ultra) | [claude-projects](https://code.claude.com/docs/en/claude-projects.md) | 오케스트레이터 모델과 개념이 겹친다. 3단계 이후 검토 |
| **Scheduled tasks(클라우드, 구 routines) / `/loop` / 데스크톱 예약 작업** | 클라우드에서 스케줄, API, GitHub 이벤트로 실행. `/schedule`로 만든다 | ✅ research preview | [routines](https://code.claude.com/docs/en/routines.md), [scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks.md), [desktop-scheduled-tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks.md) | 주간 작업: 의존성과 보안 점검, "이해도 이자 계산"(지난주 AI 변경량 대비 explain-back 비율) 리포트 생성 |
| **코드 리뷰**: `/code-review`, ultrareview, Code Review(관리형), `/security-review` | `/code-review [effort] [target] --fix --comment`는 모든 플랜에서 쓸 수 있고 세션 안에서 백그라운드 subagent로 돈다. `ultra`는 클라우드 멀티에이전트 리뷰(claude.ai 계정 필요). **관리형 Code Review는 Team/Enterprise 전용**이며 REVIEW.md로 조정한다 | ✅ | [code-review-local](https://code.claude.com/docs/en/code-review-local.md), [ultrareview](https://code.claude.com/docs/en/ultrareview.md), [code-review](https://code.claude.com/docs/en/code-review.md), [security](https://code.claude.com/docs/en/security.md) | PR마다 `/code-review high`, 릴리스 전에 `/code-review ultra`, 보안 경계를 바꿨으면 `/security-review`. 개인 플랜이면 관리형 대신 GitHub Action 리뷰 워크플로를 쓴다 |
| **Headless / CI · GitHub Action** | `claude -p`(Agent SDK CLI). `anthropics/claude-code-action@v1`: `@claude` 멘션 모드와 `prompt` 자동화 모드. `/install-github-app`으로 설정. 입력: `prompt`, `claude_args`(`--max-turns`, `--allowedTools`), `plugins`. 쓰기 권한이 있는 사용자만 트리거할 수 있고, 봇은 기본 차단. 공개 저장소의 포크 PR에는 GitHub가 secret을 전달하지 않는다 | ✅ GA | [headless](https://code.claude.com/docs/en/headless.md), [github-actions](https://code.claude.com/docs/en/github-actions.md) | PR 리뷰 워크플로(`/code-review:code-review --comment`). 나중에 "repo-man 이해도 리포트" job도 추가. `--max-turns`와 workflow timeout으로 비용 상한을 둔다 |
| **Agent SDK** (Python/TS) | Claude Code를 라이브러리로 쓴다. subagent, skill, hook, structured output, 비용 추적, OpenTelemetry를 지원한다 | ✅ GA | [agent-sdk/overview](https://code.claude.com/docs/en/agent-sdk/overview.md), [cost-tracking](https://code.claude.com/docs/en/agent-sdk/cost-tracking.md) | **repo-man 제품 자체의 후보 런타임.** 저장소 분석 에이전트와 퀴즈 생성을 structured output(JSON Schema)으로 구현할 수 있다. 공급자 선택은 소유자가 정할 일(§11) |
| **Memory / CLAUDE.md / AGENTS.md / auto memory** | CLAUDE.md(200줄 이하 권장), `.claude/rules/`(경로별 규칙), `@path` import, AGENTS.md 직접 읽기(v2.1.277+). auto memory는 Claude가 직접 쓰는 `MEMORY.md`(앞부분 200줄 또는 25KB까지 로드). subagent별 `memory: project` | ✅ | [memory](https://code.claude.com/docs/en/memory.md) | AGENTS.md를 단일 정본으로 두고(다른 도구와 공유), CLAUDE.md에는 `@AGENTS.md`와 Claude 전용 규칙만 둔다. 상세 절차는 skill로 보낸다 |
| **Permission modes / sandboxing** | `default`(=`manual`), `acceptEdits`, `plan`, `auto`(분류기 검토, v2.1.283+부터 터미널과 VS Code의 기본 시작 모드), `dontAsk`, `bypassPermissions`. **Bash sandbox는 macOS, Linux, WSL2만 지원하고 네이티브 Windows에서는 sandbox 없이 실행된다** | ✅ | [permission-modes](https://code.claude.com/docs/en/permission-modes.md), [sandboxing](https://code.claude.com/docs/en/sandboxing.md) | 소유자는 Windows 데스크톱을 쓴다. 기본은 auto 모드 + deny 규칙(네트워크 업로드, `git push --force` 등). 신뢰할 수 없는 저장소를 분석하는 실험은 devcontainer나 WSL2에서 한다 |
| **Output styles** | 내장 스타일은 `Proactive`, `Concise`, `Explanatory`(`Insight` 블록), **`Learning`**(설계 판단이 필요한 지점에 `TODO(human)`을 남기고 사람이 직접 작성). 커스텀 스타일도 가능. subagent에는 적용되지 않고 메인과 fork에만 적용된다 | ✅ | [output-styles](https://code.claude.com/docs/en/output-styles.md) | 이해 부채 방지의 핵심 장치. 핵심 알고리즘(이해도 점수, 감쇠 모델) 작업은 `Learning`, 일반 작업은 `Explanatory`. 커스텀 스타일 "Socratic Reviewer"도 고려 |
| **관측성**: `/usage`, `/insights`, status line, OpenTelemetry | `/usage`는 skill, subagent, plugin, MCP별 사용량 비중과 개선 권고를 보여 준다. `/insights`는 HTML 작업 패턴 리포트. OTel 메트릭: `claude_code.token.usage`, `claude_code.cost.usage`, `claude_code.lines_of_code.count`, `claude_code.pull_request.count` 등 | ✅ | [costs](https://code.claude.com/docs/en/costs.md), [monitoring-usage](https://code.claude.com/docs/en/monitoring-usage.md), [statusline](https://code.claude.com/docs/en/statusline.md) | 주간 비용과 패턴 리포트를 `docs/metrics/`에 남긴다(§7) |
| **기타 확인한 기능** | `/goal`(완료 조건을 정해 두고 계속 진행), checkpointing(`/rewind`), advisor tool(더 강한 모델에 자문), Code Mode(실험), cross-session messaging, 세션 transcript(`~/.claude/projects/`) | ✅ | [goal](https://code.claude.com/docs/en/goal.md), [checkpointing](https://code.claude.com/docs/en/checkpointing.md), [advisor](https://code.claude.com/docs/en/advisor.md), [code-mode](https://code.claude.com/docs/en/code-mode.md), [sessions](https://code.claude.com/docs/en/sessions.md) | advisor는 비용 라우팅 수단(§8). transcript는 오케스트레이션 로그의 원본 자료 |

---

## 4) 오케스트레이션 패턴과 실패 양상

### 4.1 패턴별 정리

| 패턴 | 설명 | Claude Code 구현 | 쓸 때 |
|---|---|---|---|
| **Orchestrator–worker** | 메인이 계획하고 위임하며 결과를 모은다 | 메인 세션 + subagent ✅ | 기본 패턴 |
| **병렬 worktree** | 서로 독립적인 변경을 각자의 체크아웃에서 진행 | `isolation: worktree`, `/batch`(5~30개 worktree subagent) ✅ | 파일이 겹치지 않는 작업 2개 이상 |
| **Planner / implementer / reviewer 분리** | 계획, 구현, 검증 컨텍스트를 분리 | `Plan` 내장 + 커스텀 에이전트 ✅ | 기능 단위 작업 |
| **적대적 검증** | 다른 에이전트가 발견 사항을 반박하려고 시도 | workflows의 adversarial review 패턴 ✅, `/codex:adversarial-review` ✅([OpenAI 플러그인 README](https://raw.githubusercontent.com/openai/codex-plugin-cc/HEAD/README.md)) | 보안, 핵심 알고리즘, 리서치 |
| **결정적 멀티에이전트 워크플로** | 계획을 코드(스크립트)에 담고, 중간 결과는 스크립트 변수에 둔다 | dynamic workflows ✅. `Date.now()`, `Math.random()`을 막아서 재실행 가능성을 보장 | 감사, 마이그레이션, 반복 절차 |

Anthropic 가이드는 멀티에이전트가 이기는 경우를 세 가지로 본다. **컨텍스트 보호**(대략 1,000토큰 넘게 무관한 출력이 나오는 하위 작업), **병렬 탐색**(이득은 "thoroughness, not speed"), **전문화**다. 그 밖의 경우에는 조율 비용이 이득보다 크다고 한다([claude.com](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them) 🔶).

### 4.2 알려진 실패 양상과 완화책

| 실패 양상 | 근거 | 완화책 |
|---|---|---|
| **핸드오프 중 맥락 손실(telephone game)** | 역할별 분할은 넘길 때마다 정확도가 떨어진다(위 claude.com 글). fork가 아닌 subagent는 시작할 때 CLAUDE.md 계층을 로드하지만 메인 대화 기록은 물려받지 않는다. 단, 내장 `Explore`, `Plan`, `web-fetch`와 `omitClaudeMd: true`인 subagent는 CLAUDE.md도 건너뛴다 ✅([sub-agents](https://code.claude.com/docs/en/sub-agents.md)). 검증 메모: "위임 프롬프트에 CLAUDE.md 내용을 다시 적으라"는 문장 자체는 공식 문서에서 확인하지 못했다. 다만 §11.1의 planner를 내장 `Plan`으로 돌리면 CLAUDE.md(와 import된 AGENTS.md)가 로드되지 않으므로, 커스텀 planner 정의를 쓰거나 위임 프롬프트에 핵심 규칙을 적어야 한다 | 위임 프롬프트는 "목표, 이미 배제한 것, 읽을 파일, 완료 기준" 템플릿을 쓴다. 상태는 대화가 아니라 파일(`docs/specs/*.md`, `docs/journal/`)에 둔다 |
| **위임 리뷰의 확증 편향** | 가설을 함께 넘기면 확인된 것처럼 돌아온다. 검증자는 1~2개 케이스만 확인하고 성공을 선언하기 쉽다("early victory problem") | 리뷰어에게는 **산출물(diff)과 스펙과 성공 기준만** 주고 구현 과정과 결론은 주지 않는다. negative test를 요구하고 전체 테스트를 반드시 돌리게 한다. fork 말고 새 subagent를 쓴다 |
| **비용 폭증** | 멀티에이전트는 단일 에이전트 대비 3~10배 토큰([claude.com](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them) 🔶), 채팅 대비 약 15배([Anthropic Engineering](https://www.anthropic.com/engineering/multi-agent-research-system) 🔶). workflow는 25개 agent 또는 150만 토큰을 넘으면 `Large workflow` 경고를 띄운다 ✅ | `workflowSizeGuideline: small`, subagent `model: haiku/sonnet`, `maxTurns`, `/usage`를 주간 점검. ultracode는 상시로 켜지 않는다 |
| **동시 편집 충돌** | agent teams는 worktree 격리를 하지 않는다 ✅ | implementer는 `isolation: worktree`로 고정한다. 같은 파일을 만지는 작업은 순차로 돌린다 |
| **오케스트레이터 컨텍스트 비대화** | subagent 요약이 메인 컨텍스트에 쌓인다 ✅([sub-agents](https://code.claude.com/docs/en/sub-agents.md)) | 기능 하나가 끝날 때마다 handoff 파일을 쓰고 `/clear`. 요약은 짧게 오도록 지시한다("findings ≤ 10 bullets") |
| **에이전트 간 권한 우회** | teammate나 subagent는 사용자를 대신해 승인할 수 없다. auto 모드 분류기는 다른 에이전트가 전해 온 승인 주장을 신뢰하지 않는다 ✅([agent-teams](https://code.claude.com/docs/en/agent-teams.md)) | 권한 요청은 사람이 직접 처리한다 |

### 4.3 "메인 오케스트레이터 하나" 패턴 평가 (소유자 질문)

**판정: 채택한다. 조건 5개를 붙인다.**

장점:
- 공식 문서가 상정한 기본 구조 그대로다. "Claude delegates and collects results inside one conversation: subagents" ✅([agents](https://code.claude.com/docs/en/agents.md)).
- 사람이 대화하는 창구가 하나라서 의사결정 기록이 한곳에 모이고, 포트폴리오용 "지휘 로그"로 쓰기 좋다.
- 시끄러운 작업(테스트 로그, 검색)은 subagent 쪽에 머물고 메인 컨텍스트는 깨끗하게 유지된다 ✅.

위험:
1. **사람이 요약만 보게 된다.** 이해 부채를 만드는 데 최적화된 구조다. repo-man의 존재 이유와 정면으로 부딪힌다.
2. 오케스트레이터가 자기가 위임한 결과를 스스로 검토하면 확증 편향이 생긴다.
3. 메인 컨텍스트가 길어지면 비용이 오르고(긴 세션은 요청마다 히스토리 전체를 보낸다 ✅ [costs](https://code.claude.com/docs/en/costs.md)) 지시 준수도가 떨어진다.
4. 백그라운드 subagent의 권한 프롬프트가 메인으로 몰린다 ✅.

조건:
1. **상태는 파일에.** 스펙, 계획, handoff, 저널은 저장소에 두고 오케스트레이터는 기능 단위로 `/clear`한다.
2. **리뷰는 독립적으로.** reviewer subagent는 새 컨텍스트에서 diff와 스펙만 받는다. 핵심 모듈은 타사 모델이 추가로 리뷰한다(§8).
3. **핵심 경로는 사람이 직접 읽는다.** `core/scoring`, `core/decay`, 퀴즈 생성 프롬프트 같은 핵심 경로 목록을 정해 두고, 여기에 들어간 변경은 사람이 diff를 직접 읽고 explain-back을 써야 merge할 수 있다.
4. **agent teams는 끈다.** 켜 두면 이름 붙은 subagent가 teammate로 바뀌어 모델 자체가 흔들린다 ✅.
5. **큰 fan-out은 workflow로 넘긴다.** subagent를 5개 넘게 띄워야 하면 workflow 스크립트로 돌려서 메인 컨텍스트에는 최종 결과만 남긴다 ✅.

---

## 5) 스펙 주도 개발과 컨텍스트 엔지니어링

### 5.1 도구와 관례

| 도구·관례 | 내용 | 근거 |
|---|---|---|
| **GitHub Spec Kit** | spec → plan → tasks 단계를 거치는 에이전트 중립 CLI | 커뮤니티 비교에서 "가장 무겁고, 마크다운이 넘친다"는 평([tunicyberlabs](https://tunicyberlabs.com/en/blog/spec-driven-development-tooling-2026-spec-kit-kiro-openspec) 🔶) |
| **Kiro** (AWS) | IDE 통합형 SDD | 벤더 벤치마크: 50개 티켓 중 Kiro 41개, Spec Kit 40개 merge([uvik](https://uvik.net/blog/spec-driven-development-benchmark/) 🔶, 이해관계자 자료) |
| **OpenSpec, Tessl** | 경량 또는 기존 코드 대상 | 🔶 |
| **AGENTS.md / CLAUDE.md** | 저장소 수준 지시 | 공식 권장: 200줄 이하, 상충되는 지시 제거, `.claude/rules/`로 경로별 분리 ✅([memory](https://code.claude.com/docs/en/memory.md)) |
| **ADR** | 결정 기록(맥락, 결정, 결과) | Storey의 intent debt(근거가 외부에 기록되지 않는 것)를 줄이는 직접적인 수단([arXiv 2603.22106](https://arxiv.org/abs/2603.22106) 🔶) |

### 5.2 무엇이 효과가 있었나 (증거 요약)

- **효과가 혼재한다.** 컨텍스트 파일이 성공률을 높인다는 근거는 약하다(§2.2). 품질 저하를 줄이는 것과는 상관관계가 있다(RAMP). 실무 결론: **짧게, 실행 가능한 명령과 금지 사항 위주로 쓰고, 저장소 개요는 쓰지 않는다.** 2602.11988 v3는 "repository overviews are not helpful"이라고 했다 🔶.
- **스펙 도구 자체보다 "검증 가능한 완료 기준"이 핵심**이다. 공식 best practice도 "give it a check to run"을 강조한다 ✅([best-practices](https://code.claude.com/docs/en/best-practices.md)).
- repo-man은 지금 README밖에 없는 그린필드 프로젝트다. Spec Kit 같은 무거운 체계 대신 **경량 SDD**를 권장한다. `docs/specs/NNN-feature.md`(문제, 수용 기준, 비목표, 테스트 목록) + `docs/adr/NNNN-*.md`. Spec Kit은 포트폴리오에서 비교 실험 대상(1회 해 보기)으로 남겨 둘 수 있다.

### 5.3 repo-man 컨텍스트 설계안
```
AGENTS.md            # 정본: 빌드/테스트 명령, 디렉터리 규칙, 금지사항 (≤120줄)
CLAUDE.md            # @AGENTS.md + Claude 전용 규칙(위임 프로토콜, 핵심 경로 목록)
.claude/rules/       # 경로별: core/**(테스트 우선 필수), prompts/**(eval 필수)
.claude/agents/      # planner, implementer, reviewer, quizmaster, researcher
.claude/skills/      # explain-back, quiz-me, adr-new, journal
.claude/workflows/   # 저장된 감사/리서치 워크플로
docs/adr/  docs/specs/  docs/journal/  docs/understanding/  docs/metrics/
```

---

## 6) 품질 게이트

| 게이트 | 방법 | 근거 |
|---|---|---|
| **테스트 우선** | implementer에게 "실패하는 테스트 먼저 → 사람(또는 reviewer)이 테스트 승인 → 구현" 순서를 지킨다. 테스트는 에이전트가 고치기 어렵게 별도 커밋으로 분리한다 | 공식 best practice: 검증 수단을 주라 ✅([best-practices](https://code.claude.com/docs/en/best-practices.md)) |
| **LLM 기능 eval** | repo-man은 퀴즈 생성, 답안 채점, 설명 평가에 LLM을 쓴다. 골든 데이터셋(샘플 저장소 + 기대 문항 특성 + 채점 루브릭)을 만들고 promptfoo로 PR마다 회귀를 검사한다. 하락 폭 임계값을 넘으면 실패 처리 | 실무 관례([dev.to 가이드](https://dev.to/lamingsrb/llm-evals-in-2026-a-practitioners-field-guide-26if) 🔶). "데이터셋과 루브릭이 레버리지, 도구는 commodity" 🔶 |
| **AI 코드 리뷰(CI)** | `claude-code-action@v1` + `code-review` 플러그인 워크플로. 로컬에서는 `/code-review high`, 릴리스 전에는 `ultra` | ✅([github-actions](https://code.claude.com/docs/en/github-actions.md), [code-review-local](https://code.claude.com/docs/en/code-review-local.md)) |
| **보안 리뷰** | `/security-review`, security-guidance 플러그인, Claude Security 플러그인 | ✅([security](https://code.claude.com/docs/en/security.md), [security-guidance](https://code.claude.com/docs/en/security-guidance.md), [claude-security](https://code.claude.com/docs/en/claude-security.md)) |
| **프롬프트 인젝션 방어(개발 환경)** | 공개 저장소에서는 Action 트리거를 쓰기 권한 사용자로 제한한다(기본값). 이슈 제목이나 본문을 프롬프트에 그대로 넣는 자동화는 만들지 않는다. `--allowedTools`는 최소로. secret은 GitHub Secrets에만 둔다 | ✅ 공식 문서 + Clinejection 교훈 🔶 |
| **프롬프트 인젝션 방어(제품)** | **repo-man은 신뢰할 수 없는 저장소의 코드와 주석을 LLM에 넣는 제품**이다. 분석 대상 텍스트는 데이터로 격리하고, 분석 에이전트에는 쓰기나 네트워크 도구를 주지 않고, 출력은 JSON 스키마로 검증한다. 인젝션 테스트 케이스를 eval에 포함한다 | 공식 권고: untrusted content를 바로 파이프하지 말고 VM을 쓰라 ✅([security](https://code.claude.com/docs/en/security.md)) |
| **공급망** | lockfile 필수. 새 의존성은 `PreToolUse` hook에서 감지해 사람이 승인한다. Dependabot을 쓴다. 플러그인과 MCP는 신뢰할 수 있는 출처만 쓴다 | 플러그인 보안 문서 ✅([plugins/security](https://code.claude.com/docs/en/plugins/security.md)), slopsquatting 🔶 |

---

## 7) 관측성과 비용

**수집 수단**(모두 ✅):
- `/usage`: 세션 토큰과 비용 추정, 그리고 **skill·subagent·plugin·MCP별 사용량 비중**과 개선 권고. 구독 플랜에서는 달러 금액이 청구액이 아니라 참고치다([costs](https://code.claude.com/docs/en/costs.md)).
- `/insights`: 최근 세션 최대 200개를 분석한 HTML 리포트(`~/.claude/usage-data/report.html`).
- status line: 컨텍스트와 비용을 상시 표시([statusline](https://code.claude.com/docs/en/statusline.md)).
- OpenTelemetry: `CLAUDE_CODE_ENABLE_TELEMETRY=1` + OTLP. 메트릭은 `claude_code.token.usage`, `claude_code.cost.usage`, `claude_code.commit.count`, `claude_code.pull_request.count`, `claude_code.active_time.total` 등이고, 이벤트로 `claude_code.tool_decision` 등이 있다([monitoring-usage](https://code.claude.com/docs/en/monitoring-usage.md)). 1인 프로젝트에는 과할 수 있다. 로컬 Prometheus나 console exporter를 한 번 붙여서 데모하는 정도면 충분하다.
- 세션 transcript(`~/.claude/projects/…`)와 subagent transcript(`…/subagents/`) ✅.
- `/workflows`: 에이전트별 토큰 사용량 ✅.

**보고할 가치가 있는 지표**(허영 지표는 빼고):

| 지표 | 이유 |
|---|---|
| merge된 PR당 비용과 토큰 | 효율성. "AI로 몇 줄 생성"보다 의미가 있다 |
| 역할별 토큰 비중(planner/implementer/reviewer/quizmaster) | 오케스트레이션 설계를 평가하는 데 쓴다 |
| reviewer가 잡은 결함 수 vs 사람이 잡은 결함 수, 타사 모델이 추가로 잡은 결함 | 리뷰 계층별 가치. §8 결정의 근거 |
| **explain-back 통과율, 모듈별 퀴즈 점수 추이** | 이 프로젝트의 핵심 KPI = "이해 부채 잔액" |
| eval 통과율 추이 | LLM 기능 품질 |
| PR 크기 분포 | 리뷰 예산을 지켰는지 |

**쓰지 말아야 할 지표**: 생성된 LOC, 에이전트 실행 횟수. 처리량은 늘지만 의미는 없다. "throughput is only a proxy" 🔶([arXiv 2607.01904](https://arxiv.org/abs/2607.01904)).

---

## 8) 멀티 모델 전략

| 용도 | 쓸 가치가 있는가 | 근거와 비고 |
|---|---|---|
| **같은 벤더 안 비용 라우팅**(Opus/Sonnet/Haiku) | **예, 기본값으로** | subagent별 `model` 필드 ✅. 공식 권고: 대부분은 Sonnet, 어려운 설계는 Opus, 단순 작업은 Haiku ✅([costs](https://code.claude.com/docs/en/costs.md)). advisor tool로 어려운 결정만 상위 모델에 자문하는 방법도 있다 ✅([advisor](https://code.claude.com/docs/en/advisor.md)) |
| **타사 모델 독립 리뷰**(Codex 등) | **핵심 경로에 한해 예** | OpenAI 공식 `codex-plugin-cc`가 `/codex:review`, `/codex:adversarial-review`, review gate(Stop hook)를 제공한다 ✅([README](https://raw.githubusercontent.com/openai/codex-plugin-cc/HEAD/README.md)). 단, "다른 벤더가 같은 모델의 새 세션보다 더 많이 잡는다"는 근거는 확립되지 않았다 ❓([Astralab](https://astralab.co/insights/cross-model-code-review)이 인용한 2026년 프리프린트들, 미검증). review gate는 사용량을 빠르게 소모한다고 README가 경고한다 |
| **제품 런타임의 멀티 공급자** | 소유자가 결정 | repo-man 사용자가 쓰는 모델(로컬 LLM 포함)을 지원하려면 공급자 추상화가 필요하다. 포트폴리오 측면에서는 "eval로 모델 간 비교"가 좋은 볼거리가 된다 |
| **여러 에이전트 도구를 병행 운영**(Cursor + Codex + Claude Code를 일상적으로) | **아니오, 복잡도만 늘어남** | 설정이 이중화되고 비용 추적이 분산된다. AGENTS.md를 정본으로 두면 나중에 다른 도구로 옮기는 비용은 낮게 유지된다 |

**권장**: 처음부터 2-vendor로 가지 말고 **측정 후 결정**한다. 1~2단계에서 핵심 PR 10개 정도에 Claude reviewer(새 컨텍스트)와 Codex review를 둘 다 돌린다. "Codex만 잡은 진짜 결함" 수를 기록하고, 그 결과로 유지할지 버릴지 정한다. 이 실험 결과 자체가 포트폴리오 콘텐츠가 된다.

---

## 9) 이해 부채 없는 에이전트 개발

### 9.1 근거
- Anthropic RCT(n=52): AI 사용군 퀴즈 50%, 비사용군 67%. 차이는 디버깅 문항에서 가장 컸다. **AI를 쓰는 방식에 따라 점수가 갈렸다.** 고득점 패턴은 "생성 후 이해 질문", "코드와 설명을 함께 요청", "개념 질문만 하기"였다. 저득점 패턴은 "전부 위임", "점점 더 의존", "AI로 디버깅 반복"이었다([Anthropic](https://www.anthropic.com/research/AI-assistance-coding-skills) 🔶, 소표본·단기·상관관계라는 한계).
- Osmani: comprehension debt(코드의 양과 사람이 이해한 양의 격차), intent debt(근거 기록의 부재)([comprehension debt](https://addyosmani.com/blog/comprehension-debt/), [intent debt](https://addyosmani.com/blog/intent-debt/) 🔶).
- Storey: Triple Debt Model(기술 부채, 인지 부채, 의도 부채)([arXiv 2603.22106](https://arxiv.org/abs/2603.22106)). 후속 연구 **Cognitive Tours**에서는 사용자 요구, 설계 결정, 코드, 테스트를 잇는 "투어"를 사람이 서술하고 AI는 낡은 부분을 감사만 하도록 역할을 나눴다([arXiv 2611.08456](https://arxiv.org/abs/2611.08456) 🔶, 2026-11, 실증 평가 없음). 투어 도구를 자기 자신에게 적용해 소개한 점은 repo-man dogfooding의 선례가 된다.
- 학생 프로젝트 연구에서는 커밋 전 "comprehension gate"가 유용한 실천으로 보고됐다([arXiv 2604.13277](https://arxiv.org/html/2604.13277v1) 🔶).
- 관련 리뷰: SE 교육 관점의 통합 리뷰(Mahmoud)는 학습 성과가 사전 지식, scaffolding, 검증, 과제 설계, 평가에 달려 있다는 "조건부 결론"을 내리고, AI 위임에 explain·verify·modify·account라는 증거 의무를 붙이는 프레임워크를 제안한다([arXiv 2609.29473](https://arxiv.org/pdf/2609.29473) 🔶). 검증 메모: 이 리뷰는 "많이 써도 검증하면 부채가 낮게 유지된다"는 것을 실증한 연구가 아니다. "위임량이 아니라 검증 습관이 핵심 변수"라는 해석은 이 프레임워크와 위 RCT의 사용 패턴 결과에서 나온 추론일 뿐이다.

### 9.2 구체적 실천 (repo-man 적용안)

| 실천 | 구현 |
|---|---|
| **Explain-back** | PR 템플릿에 "이 변경이 무엇을, 왜 하는가"를 사람이 AI 없이 3~5문장으로 쓰는 칸을 둔다. `/explain-back` skill이 diff와 대조해서 빠진 부분만 지적하고 대신 써 주지는 않는다 |
| **변경별 퀴즈** | `quizmaster` subagent가 diff에서 3문항(동작 예측, 실패 시나리오, 설계 이유)을 낸다. 사람은 AI 없이 답하고, 결과는 `docs/understanding/ledger.md`에 누적한다. 나중에 repo-man 데이터 포맷으로 옮긴다 |
| **사람이 쓰는 ADR** | 에이전트는 선택지 조사까지만 한다. "결정"과 "이유" 칸은 사람이 쓴다(intent debt 방지) |
| **Learning 모드** | 핵심 알고리즘 작업은 `/output-style learning`으로 한다. 설계 판단이 필요한 지점은 `TODO(human)`으로 남겨 사람이 직접 작성한다 ✅ |
| **리뷰 예산** | 핵심 경로 PR은 400줄 이하(목표치이며 엄격한 근거는 없다), 하루 사람 리뷰 시간 상한을 둔다. 예산을 넘는 변경은 쪼갠다 |
| **"디버깅은 내가 먼저"** | RCT에서 가장 큰 격차가 디버깅이었다. 핵심 경로 버그는 사람이 15분 먼저 가설을 세우고 기록한 뒤 에이전트에게 넘긴다 |
| **이해도 감쇠 반영** | README의 "이자 계산" 개념을 그대로 쓴다. 모듈이 바뀌면 ledger의 해당 모듈 점수를 "미검증"으로 되돌린다 |

### 9.3 Dogfooding 단계
1. **수동 단계(0~1단계)**: ledger(마크다운) + `/quiz-me` skill. 이것이 repo-man의 MVP 요구사항 정의가 된다.
2. **반자동 단계(2단계)**: repo-man CLI의 첫 기능 = "이 저장소의 최근 N개 AI 변경에 대한 퀴즈 출제와 ledger 갱신". 자기 저장소에 먼저 돌린다.
3. **자동 단계(3단계)**: GitHub Action에서 PR마다 repo-man이 "이해도 독촉장"을 코멘트로 단다. 구조 지도에 이해도 오버레이를 올린 결과를 README 배지나 스크린샷으로 공개한다. **"repo-man으로 repo-man을 지켰다"** 는 증거가 남는다.

---

## 10) 포트폴리오로 남길 산출물

| 산출물 | 위치 | 보여 주는 것 | 우선순위 |
|---|---|---|---|
| 에이전트, skill, hook, workflow 정의 | `.claude/` | 오케스트레이션 설계 역량(RAMP 3단계 이상) | 높음 |
| ADR(사람이 작성) | `docs/adr/` | 판단력. intent debt 관리 | 높음 |
| 빌드 저널(주간) | `docs/journal/` | 무엇을 맡겼고, 무엇이 실패했고, 무엇을 배웠는가. 실패 기록을 포함한다 | 높음 |
| 이해도 ledger와 퀴즈 추이 | `docs/understanding/` | 이해 부채를 실제로 관리했다는 증거(제품 철학과 일치) | **최우선** |
| eval 결과(promptfoo 리포트) | `evals/`, CI 아티팩트 | LLM 기능 품질 관리 | 높음 |
| 비용 리포트(월간 `/usage`, `/insights` 요약) | `docs/metrics/` | 비용 감각 | 중간 |
| 오케스트레이션 로그 발췌 | `docs/journal/agent-log/`(SubagentStop hook) | 위임→검증→통합 흐름의 실제 사례 | 중간 |
| 리뷰 계층 실험 보고서(Claude vs Codex) | `docs/research/` | 측정에 기반한 의사결정 | 중간 |
| 케이스 스터디(최종) | README, 블로그 | 위의 모든 것을 하나의 이야기로 묶음 | 높음 |

주의: transcript 원문은 내부 경로나 개인 정보가 섞일 수 있으므로 발췌하고 가린 뒤 공개한다.

---

## 11) 추천 워크플로 초안

### 11.1 기능 하나의 표준 루프
```
[사람] 스펙 초안(docs/specs) + 필요 시 ADR 작성
  → [오케스트레이터] planner(Plan, 읽기전용)로 계획 → 사람 승인
  → [implementer, isolation: worktree] 실패 테스트 먼저 → (핵심경로면 사람 테스트 승인) → 구현
  → [reviewer, 새 컨텍스트, diff+스펙만] + /code-review high  (+ 핵심경로: /codex:review)
  → [quizmaster] 3문항 → [사람] AI 없이 답변 + explain-back 작성
  → [사람] 핵심경로 diff 직접 읽기 → merge
  → [hook] SubagentStop 로그, 저널 항목, ledger 갱신 → 오케스트레이터 /clear
```

### 11.2 단계

| 단계 | 기간(안) | 목표 | 주요 산출물 |
|---|---|---|---|
| **0. 기반** | 1주 | 기술 스택 결정 ADR, AGENTS.md/CLAUDE.md, 에이전트 5종, skill 3종, hook(포맷, 로그), GitHub Action 리뷰, ledger 템플릿 | `.claude/`, `docs/adr/0001~` |
| **1. 스펙과 골격** | 1~2주 | 분석기, 퀴즈, 리포트의 인터페이스 설계. 샘플 저장소 기반 골든 데이터셋 | specs, eval 데이터셋 |
| **2. 코어 구현** | 3~6주 | 저장소 분석, 퀴즈 생성과 채점(LLM + eval), 이해도 점수와 감쇠. 리뷰 계층 실험(Claude vs Codex) | 동작하는 CLI, eval 리포트 |
| **3. Dogfooding과 시각화** | 2~4주 | 자기 저장소에 repo-man 적용, PR 코멘트 Action, 구조 지도와 이해도 오버레이 | 자기 진단 리포트 |
| **4. 공개** | 1~2주 | 케이스 스터디, 비용과 지표 정리, 저장된 workflow 공개 | README, 블로그 |

### 11.3 위험과 대응

| 위험 | 대응 |
|---|---|
| **에이전트 셋업 꾸미기에 시간을 빼앗겨 제품이 안 나옴**(포트폴리오 프로젝트에서 가장 흔한 함정) | 0단계는 1주로 제한한다. 에이전트는 5개를 넘기지 않는다. 쓰지 않는 정의는 삭제한다 |
| 이해 부채(아이러니) | §9 게이트. ledger 점수가 떨어지면 신규 기능을 멈춘다 |
| 비용 폭증 | workflow는 `small`, subagent 모델 하향, 주간 `/usage` 점검, Action에 `--max-turns`와 timeout |
| 제품의 프롬프트 인젝션 | 분석 대상은 데이터로 격리, 도구 최소화, 인젝션 eval |
| 프리뷰 기능 변경(agent view, scheduled tasks, Code Mode 등) | 핵심 루프는 GA 기능(subagent, skill, hook, worktree, Action)만으로 구성한다 |
| Windows 네이티브에서 sandbox 없음 ✅ | auto 모드 + deny 규칙. 외부 저장소 분석 실험은 WSL2나 devcontainer에서 |
| 단일 벤더 의존 | AGENTS.md를 정본으로 두고, 제품 런타임은 공급자를 추상화한다 |

### 11.4 소유자 결정이 필요한 사항
1. **구독 플랜**(Pro/Max/Team 등): 관리형 Code Review는 Team/Enterprise 전용이고, workflow 기본 크기와 사용량 한도도 플랜에 따라 다르다.
2. **기술 스택**(언어, 시각화 방식): 0단계 ADR로 남긴다.
3. **repo-man 제품의 LLM 공급자**: Claude 전용(Agent SDK)으로 갈지, 멀티 공급자나 로컬 모델을 지원할지. 분석 대상 코드가 외부로 전송된다는 프라이버시 문제와 맞물린다.
4. **타사 모델(Codex) 리뷰 실험을 할지**: OpenAI 계정과 비용이 필요하다.
5. **핵심 경로 목록과 리뷰 예산**(PR 크기 상한, 주당 사람 리뷰 시간).
6. **공개 범위**: transcript와 비용 데이터를 어디까지 공개할지.

---

## 12) 참고 링크

**Claude Code 공식 문서** (✅, 2026-11-26 확인)
- 색인: https://code.claude.com/llms.txt · changelog: https://code.claude.com/docs/en/changelog
- 병렬 에이전트 비교: https://code.claude.com/docs/en/agents.md
- Subagents: https://code.claude.com/docs/en/sub-agents.md · Agent teams: https://code.claude.com/docs/en/agent-teams.md · Agent view: https://code.claude.com/docs/en/agent-view.md
- Dynamic workflows: https://code.claude.com/docs/en/workflows.md · Worktrees: https://code.claude.com/docs/en/worktrees.md
- Skills: https://code.claude.com/docs/en/skills.md · Hooks: https://code.claude.com/docs/en/hooks-guide.md, https://code.claude.com/docs/en/hooks.md
- Plugins: https://code.claude.com/docs/en/plugins/overview.md · Plugin evals: https://code.claude.com/docs/en/plugin-evals.md · MCP: https://code.claude.com/docs/en/mcp.md
- Memory/AGENTS.md: https://code.claude.com/docs/en/memory.md · Output styles: https://code.claude.com/docs/en/output-styles.md
- Permission modes: https://code.claude.com/docs/en/permission-modes.md · Sandboxing: https://code.claude.com/docs/en/sandboxing.md · Security: https://code.claude.com/docs/en/security.md
- /code-review: https://code.claude.com/docs/en/code-review-local.md · Code Review: https://code.claude.com/docs/en/code-review.md · Ultrareview: https://code.claude.com/docs/en/ultrareview.md
- GitHub Actions: https://code.claude.com/docs/en/github-actions.md · Headless: https://code.claude.com/docs/en/headless.md · Agent SDK: https://code.claude.com/docs/en/agent-sdk/overview.md
- Scheduled tasks: https://code.claude.com/docs/en/routines.md · Costs: https://code.claude.com/docs/en/costs.md · Monitoring: https://code.claude.com/docs/en/monitoring-usage.md
- Best practices: https://code.claude.com/docs/en/best-practices.md · Desktop: https://code.claude.com/docs/en/desktop.md

**Anthropic, OpenAI 등 벤더 자료**
- Anthropic, AI assistance & coding skills (RCT, 2026-01): https://www.anthropic.com/research/AI-assistance-coding-skills · 프리프린트 https://www.arxiv.org/pdf/2601.20245
- Building multi-agent systems (2026-01): https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them
- Multi-agent research system: https://www.anthropic.com/engineering/multi-agent-research-system
- OpenAI Codex plugin for Claude Code: https://raw.githubusercontent.com/openai/codex-plugin-cc/HEAD/README.md
- Agentic AI Foundation: https://openai.com/index/agentic-ai-foundation/ · https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation

**연구** (🔶, 대부분 프리프린트)
- He et al., AI Writes Faster Than Humans Can Review: https://arxiv.org/abs/2607.01904
- Denisov-Blanch et al., A Few Pages of Markdown (RAMP): https://arxiv.org/abs/2608.25241
- Evaluating AGENTS.md: https://arxiv.org/abs/2602.11988 · Context files ablation: https://arxiv.org/html/2607.27250 · AGENTS.md efficiency: https://arxiv.org/abs/2601.20404
- Storey, Triple Debt: https://arxiv.org/abs/2603.22106 · Cognitive Tours: https://arxiv.org/abs/2611.08456
- Comprehension Debt in GenAI-assisted projects: https://arxiv.org/html/2604.13277v1 · Judgment-centred SE education: https://arxiv.org/pdf/2609.29473
- Microsoft CLI agent rollout: https://arxiv.org/pdf/2607.01418
- METR 2025: https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/ · METR 2026 설계 변경: https://metr.org/blog/2026-02-24-uplift-update/

**실무 및 2차 자료** (🔶)
- Osmani, Comprehension debt: https://addyosmani.com/blog/comprehension-debt/ · Intent debt: https://addyosmani.com/blog/intent-debt/
- CSA, Claude Code GitHub Action prompt injection 노트: https://labs.cloudsecurityalliance.org/research/csa-research-note-claude-code-github-action-prompt-injection/ · 공급망 노트: https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-agents-software-supply-chain-risk-20260/
- OWASP 2026 요약: https://www.helpnetsecurity.com/2026/06/11/owasp-prompt-injection-ai-security-failures/
- Clinejection 사례: https://github.com/vectara/awesome-agent-failures/blob/main/docs/case-studies/cline-supply-chain-attack.md
- SDD 비교: https://tunicyberlabs.com/en/blog/spec-driven-development-tooling-2026-spec-kit-kiro-openspec · 벤치마크: https://uvik.net/blog/spec-driven-development-benchmark/
- Cross-model review 논쟁: https://astralab.co/insights/cross-model-code-review
- LLM evals 가이드: https://dev.to/lamingsrb/llm-evals-in-2026-a-practitioners-field-guide-26if
- Releasebot(Claude Code 릴리스 추적): https://releasebot.io/updates/anthropic/claude-code

**❓ 확인하지 못한 주장** (본문에서 근거로 쓰지 않음)
- "Stack Overflow 2026 설문: AI 사용자의 76%가 이해 못 한 코드를 생성"(2차 블로그에서만 확인)
- Kiro "40시간 → 8시간", Spec Kit "재생성 사이클 한 자릿수 감소"(방법론 미공개)
- "다른 벤더 리뷰어가 같은 모델의 새 세션보다 더 많이 잡지 못한다"(Astralab이 인용한 2026년 프리프린트, 원문 미확인)
- DORA 2025 수치: 90% 도입과 처리량 연관은 Google 소개 글로 확인(🔶로 이동). 안정성 악화 부분은 1차 보고서를 직접 열어 보지 못함
