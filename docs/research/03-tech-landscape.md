# 03. 기술 지형도와 아키텍처 선택지 (2026-11-26 기준)

> 범례: ✅ 공식 출처(공식 문서, 프로젝트 자체 저장소나 페이지)에서 확인 / 🔶 2차 출처(블로그, 비교 사이트, 뉴스)만 있음 / ❓ 확인 못 함
> 버전, 가격, 유지보수 상태는 조사 시점 스냅샷이므로 구현 전에 다시 확인해야 합니다. "추정"이라고 적은 숫자는 출처가 아니라 이 문서의 계산값입니다.

---

## 1) 요약

- **가장 가까운 경쟁자들은 "퀴즈 하나"만 합니다.** Shikhu(CLI + 에이전트 스킬 + pre-push hook), pr-quiz와 Commit Comprehension Gate(PR 단위 GitHub Action), OwnIt(LLM 없이 정적 분석으로 퀴즈)가 있고, DeepWiki·GitDiagram·CodeViz·CodeWiki는 "이해를 돕는 문서/다이어그램"만 만듭니다. **"AI 변경량 × 검증된 이해도 × 중요도"를 모듈 단위로 합산해 구조 지도 위에 겹치고 시간에 따라 감쇠시키는 도구는 찾지 못했습니다.** repo-man이 차별화할 수 있는 지점이 여기입니다.
- **AI 작성 코드 식별은 2026년에 표준화가 진행 중입니다.** [git-ai](https://github.com/git-ai-project/git-ai)(Git Notes에 줄 단위 귀속 기록, Apache 2.0, 약 3k stars) ✅ 와 Cursor의 [Agent Trace](https://agent-trace.dev/)(v0.1.0 RFC) ✅ 가 대표적입니다. 둘 다 없으면 `Co-Authored-By` 트레일러와 Claude Code 세션 transcript(로컬 JSONL)를 쓸 수 있습니다. **이 신호들은 대부분 사용자 로컬 머신에만 있습니다.** 그래서 서빙 형태를 정할 때 이 점이 가장 큰 변수가 됩니다.
- **추천: 하이브리드 (로컬 우선 CLI + Claude Code 플러그인/MCP + 공개 저장소 전용 호스티드 데모).** TypeScript 단일 스택(tree-sitter, Claude API structured outputs, React Flow, MCP TS SDK)으로 만듭니다. 로컬 코어는 프라이버시와 신호 접근 문제를 풀고, 호스티드 데모는 포트폴리오에서 "URL 하나로 보여주기"를 맡습니다. 순수 호스티드 웹앱은 데모하기는 가장 좋지만 AI 귀속 신호를 거의 못 얻고, 비공개 코드와 신뢰할 수 없는 저장소 처리 비용을 혼자 떠안게 됩니다.
- **가장 큰 기술 리스크는 "점수가 의미 있는가"입니다.** LLM 채점이 동의어 치환 같은 표현 변화에 민감하다는 연구가 있습니다(단답형 루브릭 채점 연구, prompt injection에는 비교적 강건하다고 보고 [arXiv 2601.08843](https://arxiv.org/abs/2601.08843) ✅). 답을 AI에게 대신 쓰게 하는 문제는 pr-quiz 출시 때 이미 지적됐습니다([HN](https://hn.svelte.dev/item/44726672) 🔶). 그래서 정답을 정적 분석으로 뒷받침하는 문항(OwnIt 방식)과 LLM 채점 문항을 섞고, 점수는 시험이 아니라 "자기 진단"으로 포지셔닝하기를 권합니다.

---

## 2) 서빙 형태 비교

| 형태 | 사용자 마찰 | 프라이버시 (코드가 머신 밖으로 나가는가) | 신호 접근 (git 이력 / 에이전트 로그) | 포트폴리오 데모성 | 구현 난이도 (1인) | 비고 |
|---|---|---|---|---|---|---|
| **호스티드 웹앱** (repo URL 붙여넣기) | 가장 낮음 (클릭 한 번) | 나감. 서버에서 clone하고 LLM에 전송 | git 이력은 clone으로 가능. **agent transcript와 로컬 git-ai 노트는 대체로 없음** (git-ai 노트는 push 시 원격과 동기화된다고 함 [✅](https://github.com/git-ai-project/git-ai), 다만 대부분의 저장소는 git-ai를 안 씀) | 최고 (링크 하나) | 높음: 샌드박스, 큐, 인증, 비용 상한이 필요 | GitDiagram, DeepWiki가 이 형태 |
| **GitHub App / PR check** | 중간 (설치와 권한 승인) | 나감 | PR diff, 커밋, 트레일러. 설치 토큰은 1시간 유효이고 권한 범위가 제한됨 [🔶](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/rate-limits-for-github-apps) | 중간 (PR 코멘트 스크린샷) | 중간 | pr-quiz와 CCG가 Action으로 구현. 구조 지도를 보여주기엔 공간이 좁음 |
| **CLI** | 중간 (설치와 API key) | 사용자가 고른 LLM 제공자에게만 나감 | **최고**: 로컬 git, git-ai 노트, `~/.claude/projects/*.jsonl` transcript [🔶](https://code.claude.com/docs/en/hooks) | 낮음 (터미널) → 로컬 웹 UI를 띄우면 보완 가능 | 낮음 | Shikhu가 이 형태 [✅](https://github.com/arjunpatel7/shikhu) |
| **VS Code extension** | 중간 | CLI와 같음 | 높음 (워크스페이스와 git) | 중간 (webview로 지도 표시 가능) | 중간 (extension API 학습 필요) | CodeViz가 이 형태 [🔶](https://www.ycombinator.com/companies/codeviz). Cursor, Windsurf 같은 포크와의 호환은 ❓ |
| **MCP 서버** | 낮음~중간 (에이전트 설정에 추가) | CLI와 같음 (로컬 stdio일 때) | 높음 + 에이전트가 직접 "이 모듈 이해도 낮음"을 조회 가능 | 중간 (에이전트 대화 속 데모) | 낮음. MCP 최신 스펙은 2026-07-28이고 stateless 코어로 바뀜 [✅](https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning) | DeepWiki도 원격 MCP 서버를 제공 [✅](https://docs.devin.ai/work-with-devin/deepwiki-mcp) |
| **Claude Code plugin** (skills + hooks + MCP 묶음) | 낮음 (marketplace에서 설치) | CLI와 같음 | **최고**: hook 입력에 `transcript_path`, PostToolUse에 `tool_input`이 들어와서 AI 편집을 실시간으로 수집 가능 [✅](https://code.claude.com/docs/en/hooks) | 중간~높음 (트렌디함) | 낮음. 플러그인은 skills/agents/hooks/MCP를 한 단위로 묶음 [✅](https://code.claude.com/docs/en/plugins) | Claude Code 사용자로 한정됨. 다른 에이전트는 git-ai나 Agent Trace로 보완 |
| **데스크톱 앱** (Tauri 등) | 높음 (설치, 서명) | 로컬 | 높음 | 중간~높음 | 높음 (패키징, 업데이트) | magnovaai/codecity가 Tauri 2로 만듦 [🔶](https://awesome.ecosyste.ms/projects/github.com%2Fmagnovaai%2Fcodecity). 1인 MVP로는 과함 |
| **하이브리드** (로컬 CLI/플러그인 + 로컬 웹 UI + 공개 repo용 호스티드 데모) | 형태별로 다름 | 비공개 코드는 로컬, 공개 repo만 서버 | 로컬에서 최고, 데모에서는 git 이력 수준 | 높음 | 중간 (공유 코어가 핵심) | §6 C안 |

**판단 포인트:** repo-man의 핵심 공식에 들어가는 "AI 변경량" 신호는 로컬에 있습니다(transcript, hook, git-ai 노트). 호스티드만으로 가면 이 항을 휴리스틱(트레일러, 커밋 메시지)으로 때워야 합니다.

---

## 3) 계층별 기술 후보

### 3.1 코드 분석

| 후보 | 상태 (2026-11) | 트렌디함 | 1인 개발 적합성 | 비용 | 비고 |
|---|---|---|---|---|---|
| **tree-sitter** | 활발함. 최신 v0.27.2 (GitHub releases, CLI 에셋 2026-11-07) [✅](https://github.com/tree-sitter/tree-sitter/releases) | 중간 (표준 인프라) | 높음. 다언어 AST, 심볼, import 추출 | 무료 | 1차 파서로 가장 무난함. 호출 관계는 휴리스틱 수준 |
| **LSP / SCIP** | SCIP은 2026-03에 독립 프로젝트로 전환하고 Uber, Meta, Sourcegraph가 운영위원회를 꾸림 [🔶](https://docsearch.algolia.com/mcp/docs/repo/scip-code/scip). scip-typescript는 최근 릴리스 활동이 약해 보임 [🔶](https://packages.ecosyste.ms/api/v1/registries/npmjs.org/packages/@sourcegraph%2Fscip-typescript) | 중간 | 중간. 언어별 indexer 설치가 필요 | 무료 | 정확한 정의-참조 그래프가 필요할 때 2단계 옵션 |
| **stack graphs** | **아카이브됨** (2025-09-09, GitHub이 더 이상 지원 안 함) [✅](https://github.com/github/stack-graphs) | 낮음 | 낮음 | 무료 | **사용 비권장** |
| **Code Property Graph (Joern)** | 매일 자동 릴리스 (4.0.x) [✅](https://raw.githubusercontent.com/joernio/joern/master/README.md). 일부 아티팩트에 서명과 provenance가 없다는 지적 있음 [🔶](https://awesome.ecosyste.ms/projects/github.com%2Fjoernio%2Fjoern) | 중간 (보안 분석 쪽) | 낮음. JVM, Scala DSL | 무료 | 이해도 측정엔 과함. 데이터 흐름 문항을 만들 때만 고려 |
| **git history mining** (`git log --numstat`, blame, 변경 빈도, 공동 변경) | 성숙 | 중간 | 높음 | 무료 | hotspot과 중요도 산출의 기반. CodeScene의 knowledge map이 이 방식 [✅](https://codescene.io/docs/guides/social/knowledge-distribution.html) |

### 3.2 AI 작성 코드 식별 (자세한 내용은 §5)

| 후보 | 상태 | 신뢰도 | 1인 적합성 | 비고 |
|---|---|---|---|---|
| **git-ai** (Git Notes, `refs/notes/ai`) | 활발함. 약 3.0k stars, 5,583 commits. 14개 이상 에이전트 지원 [✅](https://github.com/git-ai-project/git-ai) | 높음 (에이전트가 직접 보고하고 휴리스틱이 없음) | 높음 (노트를 읽기만 하면 됨) | 사용자 쪽 설치가 전제 |
| **Agent Trace** (Cursor 제안 JSON 스펙) | v0.1.0 RFC, CC BY 4.0, 2026-01 [✅](https://agent-trace.dev/). Cline, OpenCode 등이 초기 채택 [🔶](https://www.thoughtworks.com/en-us/radar/platforms/agent-trace) | 높음 (채택된 곳에서) | 중간 | 저장 방식을 스펙이 의도적으로 정하지 않음 [✅](https://agent-trace.dev/). 공식 스펙은 agent-trace.dev (github.com/cursor/agent-trace는 404) |
| **커밋 트레일러** (`Co-Authored-By: Claude ...`) | Claude Code는 `attribution` 설정으로 켜고 끔 (`includeCoAuthoredBy`는 deprecated) [🔶](https://dev.classmethod.jp/en/articles/claude-code-attribution-setting/) | 낮음~중간 (끌 수 있고 커밋 단위임) | 높음 | 호스티드 모드에서 쓸 수 있는 거의 유일한 신호 |
| **에이전트 세션 transcript** | Claude Code는 `~/.claude/projects/<cwd>/<session>.jsonl`에 기록하고 기본 30일 후 정리한다는 보고 [🔶](https://dev.to/nishilbhave/claude-code-save-conversation-find-export-transcripts-2g1b). 스키마가 공식 문서화되지 않았고 버전마다 바뀜 [🔶](https://frederick-douglas-pearce.github.io/blog/2026/anatomy-of-a-claude-code-session/) | 높음 (무엇을 물었고 무엇을 고쳤는지) | 중간 (파서 유지보수 부담) | Shikhu가 이미 이 데이터로 질문을 만듦 [✅](https://github.com/arjunpatel7/shikhu) |

### 3.3 지식 표현과 검색

| 후보 | 상태 | 트렌디함 | 1인 적합성 | 무료 티어 | 비고 |
|---|---|---|---|---|---|
| **Plain Postgres** (+ 재귀 CTE로 그래프 탐색) | 성숙 | 낮음 | 최고 | Neon Free: 프로젝트당 1GB, 월 100 CU-hours, 5분 후 scale-to-zero [✅](https://neon.com/faqs/managed-postgres-databases-free-tier) / Supabase Free: 500MB, 1주 미사용 시 일시정지 [🔶](https://designrevision.com/blog/supabase-pricing) | 모듈 수천 개 규모면 그래프 DB가 필요 없음 |
| **pgvector** | Neon과 Supabase 무료 티어 모두 지원 [🔶](https://agentdeals.dev/compare/neon-vs-supabase) | 중간 | 높음 | 위와 같음 | 코드 청크 임베딩 검색용. 별도 벡터 DB 불필요 |
| **임베디드 그래프 DB: Kuzu → LadybugDB** | Kuzu는 2025-10-10 **아카이브** [✅](https://github.com/kuzudb/kuzu). 후속 LadybugDB("formerly known as Kuzu", MIT, 커밋 약 7천 개) 저장소 확인 [✅](https://github.com/LadybugDB/ladybug). 버전(v0.22.3, 2026-11)은 2차 출처만 [🔶](https://thedataquarry.com/blog/from-kuzu-to-ladybug/) | 높음 | 중간 (포크라서 생태계 리스크) | 무료 (MIT) | 로컬 우선안에서 Cypher를 쓰고 싶다면 후보. 단 "이미 한 번 버려진 계보"라는 점을 감안해야 함 |
| **Neo4j** | 성숙 | 중간 | 중간 | AuraDB Free: 노드 20만, 관계 40만, 1GB [✅](https://neo4j.com/docs/aura/quotas-and-limits/) (Neo4j의 다른 페이지엔 5만/17.5만으로 적혀 있어 콘솔에서 재확인 필요) | 호스티드안에서만 고려 |
| **GraphRAG (Microsoft)** | README에 "largely in maintenance mode" 명시 (새 PR과 새 기능 없음, 버그 수정·의존성·CVE 대응만) [✅](https://github.com/microsoft/graphrag) | 중간 | 낮음 (인덱싱 비용 큼) | 무료 (MIT) | 코드엔 이미 구조(AST, import)가 있으니 LLM으로 그래프를 "추출"할 필요가 작음 |
| **LightRAG** | 활발함. 약 40k stars, v1.5.8 [🔶](https://xerj.org/compare/lightrag-vs-graphrag). 기본 서버가 인증 없이 모든 인터페이스에서 listen한다는 경고 [🔶](https://www.mrtechking.com/lightrag-github/) | 높음 | 중간 | 무료 | 문서형 지식엔 맞지만 코드엔 정적 분석 그래프가 더 정확 |

**의견:** 코드 그래프는 tree-sitter와 git에서 결정론적으로 얻을 수 있습니다. 그래서 "GraphRAG"는 LLM 추출 그래프보다 **정적 분석 그래프 + 노드별 LLM 요약 + pgvector 검색** 조합이 비용과 정확도 모두에서 유리하다고 판단합니다(DeepWiki류와 CodeWiki의 모듈 분해 → 재귀 요약 방식과 같은 계열 [✅](https://arxiv.org/abs/2510.24428v4)).

### 3.4 LLM / 에이전트 계층

| 후보 | 상태 | 트렌디함 | 1인 적합성 | 비용 | 비고 |
|---|---|---|---|---|---|
| **Claude API + structured outputs** | GA(stable). `output_config.format`(json_schema)과 strict tool use 지원. 재귀 스키마, 숫자 범위 제약 등은 미지원 [✅](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) | 높음 | 최고 | Haiku 5.5 $0.10/$0.50 (100K 토큰 이하 프롬프트), Sonnet 5.5 $2/$10, Opus 5.5 $4/$20 per MTok. Batch는 50% 할인 [✅](https://platform.claude.com/docs/en/about-claude/pricing) | 퀴즈 생성과 채점은 단발 호출이면 충분함 |
| **Claude Agent SDK** (TS/Python) | 활발함. TS 0.3.332 [🔶](https://www.npmjs.com/package/@anthropic-ai/claude-agent-sdk), Python 0.2.18x [🔶](https://pypi.org/project/claude-agent-sdk/). Claude Code 바이너리를 라이브러리로 실행하며 tools, hooks, subagents, MCP, sessions, plugins 제공 [✅](https://code.claude.com/docs/en/agent-sdk/overview) | 최고 | 높음 | 토큰 비용과 같음 | **제3자 제품은 (사전 승인 없이는) claude.ai 로그인이나 rate limit을 쓸 수 없고 API key를 써야 함** [✅](https://code.claude.com/docs/en/agent-sdk/overview). "저장소를 탐색하며 질문 만들기" 같은 다단계 탐색에 적합 |
| **Claude Managed Agents** | Anthropic이 호스팅하는 샌드박스. 세션 런타임 $0.08/시간 + 토큰 [✅](https://platform.claude.com/docs/en/about-claude/pricing) | 높음 | 높음 | 위와 같음 | 호스티드안에서 "신뢰할 수 없는 repo clone + 분석" 샌드박스를 직접 운영하지 않는 대안 |
| **MCP** | 스펙 2026-07-28 (stateless 코어, initialize 핸드셰이크 제거) [✅](https://blog.modelcontextprotocol.io/posts/2026-07-28/) | 최고 | 높음 | 무료 | repo-man을 MCP 서버로 노출하면 에이전트가 "이 파일 이해도 낮음, 설명을 곁들여라"를 알 수 있음 |
| **Vercel AI SDK 7** | 2026-06-25 출시. WorkflowAgent(durable), tool approval, MCP Apps, telemetry. 7.0.x 패치로 계속 출시 중 [✅](https://vercel.com/changelog/ai-sdk-7) | 높음 | 높음 | 무료 | 프로바이더를 바꾸기 쉽고 UI 스트리밍이 강점 |
| **Mastra** | 1.0 (2026-01), core 1.79 (2026-10). 단 `ee/` 폴더는 운영 사용 시 별도 계약 필요 [🔶](https://www.respan.ai/market-map/compare/langgraph-vs-mastra) | 높음 | 중간 | 무료 (Apache 2.0, ee 제외) | 라이선스 경계를 확인해야 함 |
| **LangGraph** | 1.0 (2025-10), JS 1.4.x [🔶](https://www.speakeasy.com/blog/ai-agent-framework-comparison) | 중간 | 중간 | 무료 (MIT) | 이 프로젝트엔 과한 추상화일 가능성 |
| **OpenRouter** (모델 라우팅) | 무료 모델 일 50회 (크레딧 $10 이상 구매 시 1,000회), 유료는 크레딧 구매 수수료 [🔶](https://www.truefoundry.com/blog/openrouter-pricing) | 중간 | 높음 | 수수료 5.5% [🔶](https://dupple.com/learn/openrouter-pricing) | 사용자가 모델을 고르는 BYOK 시나리오에 유리. Shikhu도 OpenRouter 사용 [✅](https://github.com/arjunpatel7/shikhu) |

**비용 기반 라우팅 제안 (추정):** 파일/모듈 요약은 Haiku 5.5. 단 프롬프트가 100K 토큰을 넘으면 단가가 5배라서 [✅](https://platform.claude.com/docs/en/about-claude/pricing) 모듈 단위로 100K 이하로 잘라야 합니다. 문항 생성은 Sonnet 5.5, 정답 검증(2차 판정)은 다른 모델이나 같은 모델의 독립 호출로 합니다. 초기 전체 분석은 Batch API(50% 할인)를 씁니다. 반복되는 저장소 컨텍스트에는 prompt caching을 씁니다(Sonnet 5.5 캐시 히트 0.05x [✅](https://platform.claude.com/docs/en/about-claude/pricing)).

### 3.5 평가(Evals)와 관측성

| 후보 | 상태 | 1인 적합성 | 무료 | 비고 |
|---|---|---|---|---|
| **Langfuse** | 2026-01 ClickHouse가 인수. 코어는 MIT 유지를 표명 [✅](https://clickhouse.com/blog/clickhouse-acquires-langfuse-open-source-llm-observability). Code Evaluators, Experiments 등 추가 [🔶](https://agnost.ai/blog/langfuse-clickhouse-acquisition-what-it-means/) | 높음 | 셀프호스트 무료. 클라우드 Hobby: 월 5만 units, 데이터 접근 30일, 사용자 2명 [✅](https://langfuse.com/pricing) | 트레이스, 프롬프트 버전, 데이터셋 기반 실험 |
| **promptfoo** | OpenAI 인수에 합의. 오픈소스 유지를 약속 [✅](https://www.promptfoo.dev/blog/promptfoo-joining-openai/) | 높음 (CLI, YAML) | 무료 | CI에서 퀴즈 생성 회귀 테스트와 red-team(prompt injection) 테스트. 인수 이후 방향성 리스크가 있음 |
| **자체 골든셋** | — | 최고 | 무료 | **퀴즈 정답 정확성 문제에 가장 중요함**. §8 참고 |

### 3.6 프론트엔드와 시각화

| 후보 | 상태 | 트렌디함 | 1인 적합성 | 비고 |
|---|---|---|---|---|
| **React Flow (@xyflow/react)** | v12 라인 유지. 2026-11 기준 12.12.x [🔶](https://github.com/elastic/kibana/pull/305844), 2026년에도 성능 패치 계속 [✅](https://reactflow.dev/whats-new/2026-07-06) | 높음 | 최고 | 노드가 React 컴포넌트라서 "신용점수 카드" 노드를 만들기 쉬움. Vibe-GUIDE도 모듈 그래프를 React Flow로 렌더링하고 dagre로 배치 (본문 4.2절 [✅](https://arxiv.org/html/2609.23859v1)) |
| **ELK.js** | 0.12.0 (2026-07-17) [🔶](https://awesomedataviz.com/tools/elkjs/) | 중간 | 높음 | 계층형과 compound 레이아웃(폴더 → 모듈 중첩)에 dagre보다 적합. Web Worker에서 실행 |
| **Sigma.js** | v3 (2024), 3.0.3, v4 펀딩 중 [🔶](https://www.pkgpulse.com/guides/cytoscape-vs-vis-network-vs-sigma-graph-visualization-2026) | 중간 | 중간 | WebGL. 노드 수천 개 이상에서 유리 |
| **Cytoscape.js** | 3.34.0 [🔶](https://www.pkgpulse.com/guides/cytoscape-vs-vis-network-vs-sigma-graph-visualization-2026) | 낮음~중간 | 높음 | 그래프 분석 알고리즘이 내장됨 |
| **3D "code city"** (react-three-fiber) | R3F 기반 사례 다수 (magnovaai/codecity, RepoVerse) [🔶](https://discourse.threejs.org/t/repoverse-turning-a-github-repo-into-a-navigable-3d-city/93702). CodeCharta는 BSD-3 [🔶](https://github.com/maibornwolff/codecharta) | **최고 (wow)** | 중간 (카메라, 성능, 접근성) | 2D 지도를 기본으로 두고 "압류 예정 도시" 3D 뷰를 보너스로 두는 구성을 권장 |
| **Mermaid** | GitDiagram이 사용 [✅](https://github.com/ahmedkhaleel2004/gitdiagram) | 중간 | 최고 | 리포트나 README 출력용. 인터랙션은 약함 |
| **Next.js 16** | 16.4.6 안정, 16.5 canary [🔶](https://www.npmjs.com/package/next) | 높음 | 높음 | 호스티드 웹 |
| **스트리밍/생성형 UI** | AI SDK 7: UI 스트리밍, MCP Apps [✅](https://vercel.com/changelog/ai-sdk-7) | 최고 | 높음 | 분석 진행 상황 스트리밍, "추심원과의 대화"형 explain-back |

### 3.7 백엔드와 인프라

| 계층 | 후보 | 상태 / 비용 | 비고 |
|---|---|---|---|
| API 프레임워크 | **Hono** (TS) | v4 라인, 4.13.x [🔶](https://security.snyk.io/package/npm/hono/4.12.33) | Workers, Node, Bun에서 모두 실행. CLI의 로컬 서버로도 재사용 가능 |
| | **FastAPI** (Py) | 0.139.x (2026-07) [🔶](https://WWW.GITHUB.COM/tiangolo/fastapi/releases) | Python 생태계(Shikhu, deepwiki-open)를 선택할 경우 |
| Durable workflow / 큐 | **Trigger.dev v4** | 무료 티어 월 $5 크레딧, Hobby $10, 셀프호스트 Apache 2.0 [🔶](https://cadenya.com/other-content/trigger-dev-for-ai-agents) | 긴 분석 작업. 무료 티어 수치는 출처마다 다름 |
| | **Inngest** | 무료 실행량 수치가 출처마다 다름 (5만 등) [🔶](https://hokai.io/guides/trigger-vs-inngest) | 서버리스 step function |
| | **Temporal** | 클라우드 영구 무료 없음, 셀프호스트 MIT [🔶](https://kanopylabs.com/blog/inngest-vs-trigger-dev-vs-temporal) | 1인에겐 과함 |
| | **Vercel WorkflowAgent** (AI SDK 7) | [✅](https://vercel.com/changelog/ai-sdk-7) | AI SDK 안에서 durable 처리 |
| DB | Neon Postgres / Supabase | §3.3 참고 | |
| 인증 | **Better Auth** (GitHub OAuth) | Auth.js 유지보수가 2025-09에 Better Auth 팀으로 이관 [✅](https://better-auth.com/blog/authjs-joins-better-auth). Vercel 인수설은 ❓ (2차 출처만 있음) | Auth.js는 신규 기능 없음 |
| 신뢰할 수 없는 repo 샌드박스 | **Cloudflare Containers/Sandbox** | 2026-04 GA, Workers Paid($5/월)가 필요하고 active-CPU 과금 [✅](https://developers.cloudflare.com/changelog/post/2026-04-13-containers-sandbox-ga/) | 엣지 통합이 좋지만 cold start가 초 단위라는 보고 [🔶](https://www.getqpro.com/blog/sandbox-startup-benchmark-2026) |
| | **E2B** | Hobby 무료, 일회성 $100 크레딧, 세션 1시간 [🔶](https://fly.io/learn/ai-sandbox-pricing/) | |
| | **Vercel Sandbox** | Hobby: active CPU 월 5시간, 생성 5,000회 [🔶](https://www.marktechpost.com/2026/08/27/best-agent-sandboxes-2026-cold-start-pricing-network-policy/) | |
| | **Claude Managed Agents** | $0.08/세션시간 + 토큰 [✅](https://platform.claude.com/docs/en/about-claude/pricing) | 샌드박스와 에이전트 루프를 한 번에 |
| | **(대안) 실행하지 않는 분석** | — | repo-man은 코드를 **실행할 필요가 없음**. `git clone --depth` + 파싱만 하면 샌드박스 요구가 크게 줄어듦 (단 clone 크기 제한, LFS와 submodule 차단은 필요) |
| 배포 | Vercel / Cloudflare Workers / Railway | Vercel Hobby: 무료, 월 Active CPU 4 CPU-hrs, 함수 호출 100만, Fast Data Transfer 100GB, 함수 최대 300초, 초과 시 30일 대기 [✅](https://vercel.com/docs/plans/hobby). Railway 가격은 ❓ | GitDiagram은 Cloudflare Workers + R2 + Upstash Redis [✅](https://github.com/ahmedkhaleel2004/gitdiagram) |

### 3.8 학습 메커닉

| 후보 | 상태 | 비고 |
|---|---|---|
| **FSRS** (ts-fsrs) | ts-fsrs v6.0.0 (2026-10-28)에서 `DefaultScheduler`의 기본 모델이 FSRS-7로 바뀌었고 `version: 'FSRS-6'`으로 선택 가능. 기존 `FSRS` 클래스는 deprecated이며 FSRS-6 사용. 최신은 6.0.1 [✅](https://github.com/open-spaced-repetition/ts-fsrs/releases). FSRS-6은 ts-fsrs 5.0부터 [✅](https://github.com/open-spaced-repetition/ts-fsrs/blob/main/packages/fsrs/README.md) | "이해도 감쇠(이자)"를 망각 곡선으로 모델링하는 근거. **단, 코드 변경에 따른 감쇠는 FSRS 범위 밖**이므로 별도 항으로 곱해야 함 (§7) |
| **문항 형식** | — | ① 정적 분석으로 정답이 정해지는 구조 문항(누가 X를 호출하나, 이 함수를 바꾸면 영향받는 모듈은): OwnIt 방식, LLM 의존 없음 [🔶](https://devpost.com/software/ownit) ② LLM 생성 객관식: Shikhu, CCG [✅](https://github.com/arjunpatel7/shikhu) ③ explain-back(서술형, LLM 채점) ④ 디버깅 문항: Anthropic 연구에서 AI 사용 그룹과의 점수 차가 가장 크게 난 유형 [✅](https://www.anthropic.com/research/AI-assistance-coding-skills) ⑤ "어디를 고칠까" 위치 찾기 문항 |
| **부정행위 대응** | 해결된 사례 없음 | §8 참고 |

---

## 4) 경쟁 도구의 구현 방식과 빈틈

| 도구 | 구현 방식 | 하지 않는 것 (빈틈) |
|---|---|---|
| **Shikhu** | Python 3.12+ CLI(uv). OpenRouter로 파일 요약과 4지선다 생성. Claude Code transcript에서 개념 질문을 추출(`shikhu map`). 정답을 맞힌 문항이 "golden"이 되어 파일별 "knowledge coverage"를 올림. 로컬 pre-push hook(warn/block). `coverage.db`를 repo에 두고 gitignore. 에이전트 스킬(`/shikhu-inquiry` 등) 설치. MIT, 약 28 stars, PR 받지 않음 [✅](https://github.com/arjunpatel7/shikhu) | 구조 시각화 없음. AI 변경량과 중요도를 가중한 우선순위 없음. 코드 변경에 따른 감쇠는 "fresh golden" 여부 정도. CI 체크가 아님. 기본 지원 언어가 Py/JS/TS/HTML/CSS |
| **dkamm/pr-quiz** | GitHub Action. OpenAI API로 PR diff 퀴즈를 만들고 ngrok 임시 URL로 퀴즈 웹을 띄움. 최소 줄 수, 시간 제한, 시도 횟수 설정 [🔶](https://hn.svelte.dev/item/44726672) | PR 단위 일회성. 누적 이해도와 저장소 전체 지도 없음. ngrok 의존 |
| **Commit Comprehension Gate** | GitHub Action. Anthropic API로 diff 기반 객관식 3문항을 PR 코멘트로 게시하고, 정답 키를 base64 숨김 HTML 코멘트에 저장. required status check로 머지 차단. 재시도 무제한 [🔶](https://dev.to/islandbytes/i-built-a-merge-gate-that-quizzes-developers-on-their-own-code-changes-heres-why-and-how-5460) | 정답 키가 코멘트에 들어 있어 사실상 열람 가능. 누적 모델 없음 |
| **OwnIt** (Devpost) | Python 표준 라이브러리만으로 호출 그래프를 정적 분석해서 문항과 정답을 생성. 확신 못 하는 관계는 제외. 문항을 코드에 묶어 이후 변경 시 outdated 표시. **LLM과 API key 불필요** [🔶](https://devpost.com/software/ownit) | Python 전용. 개념 이해(왜) 문항 불가. 해커톤 수준 |
| **Crew Check** | 커밋 이력과 PR 관례에서 10문항 온보딩 시험을 만드는 스킬 [🔶](https://mcpmarket.com/tools/skills/crew-check) | 저장소, 저자 정보를 찾지 못함 ❓ |
| **Repo Reader** | 저장소 분석 → 난이도별 학습 경로, 업적·레벨 게이미피케이션, 퀴즈 [✅](https://github.com/Dprof-in-tech/repo-reader) | 온보딩용. "AI가 바꾼 부분"이라는 개념 없음. 유지보수 상태 ❓ |
| **DeepWiki (Cognition)** | 공개 repo를 위키로 만들고 무료 원격 MCP 서버(`ask_question` 등) 제공. 비공개 repo는 Devin 계정 필요 [✅](https://docs.devin.ai/work-with-devin/deepwiki-mcp) | 사람의 이해도를 측정하지 않음 |
| **deepwiki-open** | Next.js + TS 프론트, Python(uv) API, LiteLLM으로 Ollama/OpenAI/Gemini/OpenRouter 지원, Docker/Helm. MIT, 약 18.5k stars [✅](https://github.com/AsyncFuncAI/deepwiki-open) (스택 일부는 파일 구조에서 추론) | 위와 같음 |
| **CodeWiki** (ACL 2026 Findings) | 모듈 분해 → 재귀적 에이전트 문서 생성 → 계층 조립. 7개 언어. CodeWikiBench 제안. MIT [✅](https://arxiv.org/abs/2510.24428v4) | 문서 생성 연구. 측정 기능 없음. **모듈 분해와 평가 루브릭 설계는 참고할 가치가 큼** |
| **GitDiagram** | Next.js, React, TS, Tailwind, **Mermaid**. Cloudflare Workers + R2 + Upstash Redis. 다이어그램 컴포넌트가 파일로 링크됨. MIT, 약 19k stars [✅](https://github.com/ahmedkhaleel2004/gitdiagram) | 정적 다이어그램. 사람 이해도 오버레이 없음. **URL 붙여넣기 → 즉시 결과라는 데모 UX의 기준점** |
| **CodeViz** (YC S24) | VS Code extension. 호출 그래프와 아키텍처 다이어그램 [🔶](https://www.ycombinator.com/companies/codeviz) | 측정 없음. 현재 유지보수와 가격 ❓ |
| **CodeScene** | git 저자 기반 knowledge map, Knowledge Loss(퇴사자 코드 50% 이상), Knowledge Island(1인 95% 이상), off-boarding 시뮬레이터 [✅](https://codescene.io/docs/guides/social/knowledge-distribution.html) | **"작성 = 이해"를 전제함**. AI 시대엔 저자 본인도 이해 못 할 수 있다는 점이 repo-man의 논거. 상용 제품 |
| **Vibe-GUIDE** (연구) | IDE 안 기능 모듈 그래프(structural, live, manipulable, adaptive). 16명 무작위 대조 연구에서 Chat-only 대비 프로젝트 이해 유지 [✅](https://arxiv.org/abs/2609.23859) | 측정과 점수화 없음. React Flow + dagre 사용 (본문 4.2절 [✅](https://arxiv.org/html/2609.23859v1)) |
| **SHIELD** (연구, ASE '26 NIER) | "agents that teach": 에이전트의 추론에서 학습 순간을 찾아 워크플로 밖에서 전달하는 멀티 에이전트 시스템. 6가지 설계 원칙 [✅](https://arxiv.org/abs/2607.06101) | 초록엔 실험 결과가 없음. 측정 대신 학습 유도 |

**공통 빈틈 (repo-man의 기회):**
1. 이해도를 **모듈 단위로 누적하고 감쇠시키는** 모델이 없습니다. 대부분 PR이나 파일 단위의 일회성 게이트입니다.
2. **AI 귀속 신호(git-ai, Agent Trace, transcript)를 우선순위에 반영하는** 도구가 없습니다. Shikhu는 transcript를 질문 소스로만 씁니다.
3. **구조 지도 + 이해도 히트맵**을 결합한 도구가 없습니다. 시각화 도구는 측정을 안 하고, 측정 도구는 시각화를 안 합니다.
4. 퀴즈 **정답의 정확성**을 체계적으로 검증하는 도구가 없습니다. OwnIt만 정적 분석으로 이 문제를 회피합니다.

---

## 5) AI 작성 코드 식별 방법

신뢰도가 높은 순서로 정리하면 다음과 같습니다. repo-man은 **여러 어댑터를 두고, 신호마다 신뢰도 가중치를 붙이는 설계**가 현실적입니다.

| 순위 | 방법 | 단위 | 어디서 얻나 | 한계 |
|---|---|---|---|---|
| 1 | **git-ai 노트** (`refs/notes/ai`, 표준 v3.0.0) | 줄 (에이전트, 모델, 세션) | 로컬 또는 원격(push/fetch로 노트 동기화) [✅](https://github.com/git-ai-project/git-ai) | 사용자가 git-ai를 설치해야 함. rebase, squash 등은 지원한다고 명시 [🔶](https://github.com/git-ai-project/git-ai?tab=readme-ov-file) |
| 2 | **Agent Trace 레코드** | 줄/파일 범위, 기여자 유형 human/ai/mixed/unknown | 도구마다 다름 (스토리지를 정하지 않음) [🔶](https://www.infoq.com/news/2026/02/agent-trace-cursor/) | RFC 단계. merge와 rebase 처리가 미해결 |
| 3 | **Claude Code hooks** (PostToolUse `Write|Edit`) | 편집 이벤트 | repo-man 플러그인이 직접 수집 [✅](https://code.claude.com/docs/en/hooks) | Claude Code 한정. 이후 사람이 고친 부분은 git diff와 대조해야 함 |
| 4 | **세션 transcript JSONL** | 세션 (질문, 도구 호출) | `~/.claude/projects/` [🔶](https://dev.to/nishilbhave/claude-code-save-conversation-find-export-transcripts-2g1b) | 비공식 스키마, 30일 보존 기본값 |
| 5 | **커밋 트레일러** | 커밋 | git log | 설정으로 끌 수 있고, 커밋 안의 사람/AI 비율을 모름 |
| 6 | **휴리스틱** (커밋 크기, 시간 패턴, 메시지 스타일) | 커밋 | git log | 오탐 위험. git-ai도 "휴리스틱을 쓰지 않는다"를 설계 원칙으로 둠 [✅](https://github.com/git-ai-project/git-ai). **"AI 탐지기"로 홍보하지 말 것** |

**권장:** 자체 귀속 포맷을 만들지 말고 **git-ai 노트와 Agent Trace를 읽는 소비자**가 되는 편이 낫습니다. repo-man 플러그인의 hook은 "수집기"로 두되, 가능하면 git-ai가 깔려 있으면 그쪽에 위임합니다. 신호가 하나도 없는 저장소에서는 "AI 변경량" 항을 "최근 변경량(churn)"으로 대체하고 UI에 신뢰도를 표시합니다.

---

## 6) 아키텍처 후보 3안

비용 추정의 공통 가정 (추정): 중간 규모 저장소(약 5만 LOC, 약 50만 토큰). 초기 분석 시 Haiku 5.5로 모듈 요약(입력 50만, 출력 5만 토큰) → 약 $0.08. Sonnet 5.5로 문항 생성(20모듈 × 입력 1만, 출력 2천) → 약 $0.80. 채점은 문항당 약 $0.005. **저장소 하나당 초기 약 $1, Batch를 쓰면 약 $0.5** (단가 출처 [✅](https://platform.claude.com/docs/en/about-claude/pricing)). 실제 토큰 수는 tokenizer와 언어에 따라 달라지고, 4.7 이후 모델은 같은 텍스트에 토큰이 약 30% 더 나온다고 명시돼 있습니다 [✅](https://platform.claude.com/docs/en/about-claude/pricing).

### A안: 호스티드 웹 우선

```mermaid
flowchart LR
  U[사용자 브라우저] -->|GitHub OAuth / repo URL| W[Next.js 16 웹앱]
  W --> API[Hono API]
  API --> Q[Trigger.dev 작업 큐]
  Q --> SB[샌드박스: Cloudflare Sandbox / E2B]
  SB -->|shallow clone + tree-sitter + git log| G[(Postgres + pgvector)]
  Q --> LLM[Claude API: Haiku 요약 / Sonnet 문항]
  LLM --> G
  W -->|React Flow + ELK 지도, 퀴즈, 리포트| U
  GH[GitHub App - 선택] -->|PR webhook| API
```

- **구성요소:** Next.js 웹, Hono API, Trigger.dev, 샌드박스, Neon Postgres, Better Auth(GitHub), 선택적으로 GitHub App.
- **데이터 흐름:** URL → 큐 → clone, 파싱 → 모듈 그래프와 요약 → 문항 생성 → 사용자 응답 → 점수 저장 → 지도 렌더링.
- **MVP 범위:** 공개 repo만, 트레일러와 churn 기반 AI 변경량, 객관식 + 정적 문항, 2D 지도.
- **월 비용 (취미 규모, 추정):** Workers Paid $5 + 샌드박스 무료 티어 + Neon Free + LLM(저장소 30개 × $1 = $30) → **약 $10~40**. 방문자가 비용을 만들기 때문에 **rate limit과 일일 예산 상한이 필수**입니다.
- **Wow factor:** 높음 (URL 하나로 바로 데모).
- **주요 리스크:** AI 귀속 신호가 빈약해서 핵심 공식이 약해짐 / 비공개 코드 신뢰 문제 / 남의 repo 분석 비용을 개발자가 부담 / 신뢰할 수 없는 repo를 다루는 보안 운영 부담.

### B안: 로컬 우선 CLI + MCP / Claude Code 플러그인

```mermaid
flowchart LR
  subgraph 사용자 머신
    CC[Claude Code + repo-man plugin] -->|PostToolUse hook: AI 편집 이벤트| CORE
    CC <-->|MCP stdio: get_debt, quiz_me| CORE
    CLI[repo-man CLI] --> CORE[분석 코어 TS: tree-sitter, git, git-ai 노트, transcript 파서]
    CORE --> DB[(로컬 SQLite / .repo-man/)]
    CLI -->|repo-man serve| UI[로컬 웹 UI: React Flow 지도, 퀴즈]
    UI --> DB
  end
  CORE -->|BYOK API key| LLM[Claude API 또는 OpenRouter]
```

- **구성요소:** TS 분석 코어(npm 패키지), CLI, MCP 서버(코어를 감싼 얇은 레이어), Claude Code 플러그인(skills: `/repo-man:collect` 등, hooks, MCP), 로컬 웹 UI(Vite + React Flow).
- **데이터 흐름:** hook과 git-ai로 AI 편집을 기록 → 커밋 시 모듈별 "원금" 누적 → `repo-man quiz` 또는 에이전트가 MCP로 상환 퀴즈 제시 → FSRS와 변경 감쇠로 신용점수 갱신 → `serve`로 지도 표시.
- **MVP 범위:** TS/Python 저장소, git-ai 노트와 트레일러 리더, Claude Code hook 수집, 객관식 + 정적 문항, 로컬 2D 지도, MCP `get_delinquent_accounts` 도구.
- **월 비용:** 개발자 비용 **약 $0** (사용자가 자기 API key 사용. Agent SDK를 쓰면 이게 어차피 필수 [✅](https://code.claude.com/docs/en/agent-sdk/overview)). npm 배포와 문서 사이트만 필요합니다.
- **Wow factor:** 중간. "에이전트가 내 이해도를 알고 설명을 곁들여준다"는 데모는 트렌디하지만, 리크루터가 링크 하나로 체험하기는 어렵습니다.
- **주요 리스크:** 설치 마찰 / Claude Code 플러그인과 transcript 포맷 변경에 따른 파서 유지보수 / 데모성 부족.

### C안: 하이브리드 (공유 코어 + 로컬 우선 + 공개 repo 데모) ← 추천

```mermaid
flowchart TB
  subgraph core[packages/core - TypeScript]
    A1[분석기: tree-sitter + git mining]
    A2[귀속 어댑터: git-ai / Agent Trace / trailer / Claude transcript]
    A3[문항 엔진: 정적 문항 + LLM structured outputs]
    A4[점수 엔진: FSRS + 변경 감쇠 + 우선순위]
  end
  subgraph local[로컬 - 비공개 코드]
    P[Claude Code plugin: hooks + skills] --> M[MCP 서버]
    CLI[CLI + repo-man serve 로컬 UI]
  end
  subgraph hosted[호스티드 데모 - 공개 repo만]
    WEB[Next.js 웹: URL 붙여넣기] --> JOB[Trigger.dev 작업]
    JOB --> SBX[샌드박스: shallow clone, 코드 실행 없음]
    WEB --> PG[(Neon Postgres)]
  end
  M --> core
  CLI --> core
  SBX --> core
  core --> LLM[Claude API: Haiku/Sonnet 라우팅, Batch, 캐시]
  UI2[packages/ui: React Flow 신용 지도 + 3D 압류 도시 옵션] --- CLI
  UI2 --- WEB
```

- **구성요소:** pnpm 모노레포 = `core`(순수 TS 라이브러리) + `ui`(React 컴포넌트, 로컬과 웹이 공유) + `cli` + `mcp` + `plugin` + `web`(데모).
- **데이터 흐름:** 로컬은 B안과 같음. 웹 데모는 A안의 축소판입니다(공개 repo, 트레일러와 churn 신호만, 결과 캐시, 일일 예산 상한).
- **MVP 범위 (단계적):** ① core + CLI + 로컬 UI (B안 MVP) → ② Claude Code 플러그인과 MCP → ③ 유명 공개 repo 몇 개를 **사전 분석해 둔 정적 데모 페이지** → ④ URL 붙여넣기 실시간 분석.
- **월 비용 (추정):** ③까지는 정적 호스팅 무료 티어로 **약 $0~5**. ④부터 **약 $10~30** (A안보다 작음: 공개 repo, 캐시, 상한).
- **Wow factor:** 높음. 데모 링크 + "에이전트 연동" 스토리 + 공유 UI 패키지라는 엔지니어링 설계를 모두 보여줄 수 있습니다.
- **주요 리스크:** 범위가 넓어지는 것(1인). 완화책은 ③(정적 데모)을 ④보다 먼저 하고, ④는 선택 사항으로 두는 것입니다. 코어 API를 일찍 굳혀야 합니다.

| 비교 | A 호스티드 | B 로컬 | C 하이브리드 |
|---|---|---|---|
| AI 귀속 신호 | 약함 | 강함 | 로컬에서 강함, 데모에서 약함 |
| 프라이버시 | 약함 | 강함 | 강함 (비공개는 로컬) |
| 데모성 | 최고 | 낮음 | 높음 |
| 개발자 월 비용 | $10~40 | ≈$0 | $0~30 |
| 1인 난이도 | 높음 | 낮음 | 중간 (단계적) |

---

## 7) 추천안과 근거

**추천: C안 (하이브리드). 단 구현 순서는 B안을 먼저 합니다.**

근거:
1. **핵심 공식의 "AI 변경량" 항이 로컬에 있습니다.** hook 입력의 `transcript_path`와 `tool_input` [✅](https://code.claude.com/docs/en/hooks), git-ai 노트 [✅](https://github.com/git-ai-project/git-ai) 모두 사용자 머신이 1차 위치입니다. 호스티드 우선으로 가면 이 항이 트레일러 휴리스틱으로 약해지고, 경쟁 도구와 차별점이 사라집니다.
2. **비용과 계정 제약:** Agent SDK 기반 제3자 제품은 claude.ai 구독 로그인을 쓸 수 없습니다 [✅](https://code.claude.com/docs/en/agent-sdk/overview). 로컬 BYOK 구조면 개발자 비용이 0에 가깝고, 남의 repo 분석 비용을 떠안지 않습니다.
3. **포트폴리오:** 사전 분석한 공개 repo 데모 페이지(정적)만으로 "링크 하나" 요건을 거의 충족합니다. 실시간 URL 분석은 시간이 남으면 추가합니다.
4. **TypeScript 단일 스택:** tree-sitter 바인딩, Claude Agent SDK TS [✅](https://code.claude.com/docs/en/agent-sdk/overview), MCP TS SDK(2026-07-28 지원 Tier 1 SDK) [✅](https://blog.modelcontextprotocol.io/posts/2026-07-28/), React Flow, AI SDK 7, Hono가 모두 TS입니다. CLI, 플러그인, 웹이 코어와 UI를 공유할 수 있습니다.
5. **트렌디하지만 검증된 선택:** MCP 2026-07-28, Claude Code plugins, AI SDK 7, React Flow 12는 활발히 유지되고 있습니다. **피해야 할 것:** stack-graphs(아카이브), Kuzu(아카이브), Microsoft GraphRAG(maintenance mode), Auth.js 신규 도입(유지보수 모드).

**추천 기본 스택 (구현 계획의 출발점):**
- 분석: tree-sitter + `git log/blame` 마이닝. 정밀 참조가 필요해지면 SCIP를 2단계로 도입
- 귀속: git-ai 노트 리더 → Claude Code hook 수집기 → 트레일러 → churn 폴백
- 저장: 로컬은 파일 기반 SQLite(구체 라이브러리는 미선정 ❓), 데모는 Neon Postgres + pgvector
- LLM: Claude API structured outputs (Haiku 5.5 요약, Sonnet 5.5 문항/채점), Batch와 prompt caching. 저장소를 탐색하는 문항 생성은 Agent SDK
- 점수: 모듈 신용점수 = FSRS 기억 안정성(retrievability) × 변경 감쇠(마지막 검증 이후 변경된 줄 비율에 따른 계수). 우선순위 = AI 변경량 × (1 − 점수) × 중요도(fan-in, churn, 사용자 지정 가중치)
- UI: React Flow + ELK(Web Worker), 3D "압류 도시"는 R3F 옵션 뷰
- 평가: promptfoo 또는 자체 골든셋 CI, Langfuse 트레이스

**결정을 바꿀 조건:**
- 목표가 **"채용 담당자가 1분 안에 체험"**이 최우선이고 AI 귀속 정확도는 부차적이라면 → **A안**(호스티드 우선)으로 바꾸고 범위를 "공개 repo 이해도 진단"으로 좁힙니다.
- Claude Code 플러그인 생태계나 transcript 포맷이 크게 흔들리면 → MCP 서버와 git-ai 리더만 유지하고 hook 수집은 뺍니다.
- 팀이나 조직 사용(여러 사람의 이해도 비교)을 노린다면 → GitHub App + 호스티드 DB가 필요하므로 A안 요소가 커집니다. 이때 프라이버시와 인사평가 오용 문제가 생깁니다.
- Python에 더 익숙하다면 → 코어를 Python(FastAPI)으로 할 수 있지만 UI 공유 이점이 줄어듭니다.

---

## 8) 핵심 리스크와 대응

| 리스크 | 근거 | 대응 |
|---|---|---|
| **AI가 만든 퀴즈 정답이 틀림** | LLM 채점은 동의어 치환 같은 표현 변화에 민감 [✅](https://arxiv.org/abs/2601.08843) (채점 연구이며 문항 생성은 다루지 않음). pr-quiz에도 "LLM이 코드를 안다는 전제" 비판이 있음 [🔶](https://hn.svelte.dev/item/44726672) | ① 구조 문항은 **정적 분석으로 정답을 확정** (OwnIt 방식 [🔶](https://devpost.com/software/ownit)) ② LLM 문항은 생성 후 **독립 호출로 재풀이**해서 불일치하면 폐기 ③ 각 문항에 근거 코드 범위를 첨부하고 사용자가 "문항 이의제기" 가능 → 이의가 받아들여지면 점수 영향 제거 ④ Shikhu처럼 문항 수락/거부 단계를 둠 [✅](https://github.com/arjunpatel7/shikhu) ⑤ 골든셋으로 생성 품질 회귀 테스트 |
| **서술형(explain-back) 채점 불안정** | 3항목 이진 루브릭 기반 GPT-4o 채점이 인간과 약 70~80% 일치하고 5회 다수결이 도움됨 [✅](https://arxiv.org/abs/2412.06910v3). 주관적 루브릭 항목에서 일치도가 낮았다는 연구도 있음 [🔶](https://arxiv.org/html/2505.04645v1) | 이진 루브릭 항목(언급했나, 안 했나), 여러 번 채점 다수결, 저신뢰 결과는 점수에 반영하지 않고 "보류" 처리 |
| **사용자가 AI에게 답을 대신 쓰게 함** | 출시 시점부터 예측됨 [🔶](https://hn.svelte.dev/item/44726672) | 완전 방지는 불가능하다고 인정합니다. ① 제품을 **자기 진단 도구**로 포지셔닝 (팀 평가나 인사 사용은 비권장으로 명시) ② 응답 시간 제한, 붙여넣기 감지(웹 UI), "코드를 보지 않고 답하기" 모드 ③ 로컬 맥락이 필요한 문항(이 repo의 실제 호출자, 변경 영향) ④ 같은 개념을 다른 형식으로 다시 물어 일관성 확인 |
| **대형 저장소 LLM 비용** | Haiku 5.5는 100K 토큰 초과 프롬프트에서 단가 5배 [✅](https://platform.claude.com/docs/en/about-claude/pricing) | 모듈 단위로 100K 이하 청크, Batch 50%, prompt caching, 변경된 모듈만 증분 분석, 사용자 지정 범위(경로 필터), 실행 전 예상 비용 표시(Shikhu도 비용 프롬프트를 둠 [✅](https://github.com/arjunpatel7/shikhu)) |
| **비공개 코드 프라이버시** | 로컬 도구도 코드를 LLM 제공자에게 보냄 (Shikhu 문서에 명시 [✅](https://github.com/arjunpatel7/shikhu)) | 로컬 우선 + BYOK, `.repomanignore`, 전송 전 secret 스캔과 마스킹, 정적 문항만 쓰는 "오프라인 모드", 호스티드는 공개 repo만 |
| **분석 대상 repo의 prompt injection** | 간접 injection은 OWASP LLM01로 파일, RAG 청크 등에 숨긴 지시를 포함 [🔶](https://www.wiz.io/academy/ai-security/owasp-llm-top-10) | 코드는 항상 "데이터" 구획에 넣기(instruction hierarchy), 분석 LLM에 **도구 권한을 주지 않기**(Agent SDK 사용 시 read-only 도구만 허용, 네트워크 차단), 출력은 structured outputs 스키마로 강제 [✅](https://platform.claude.com/docs/en/build-with-claude/structured-outputs), promptfoo red-team 케이스를 CI에 추가 |
| **신뢰할 수 없는 repo 처리 (호스티드)** | — | 코드는 실행하지 않음, shallow clone, 크기와 파일 수 상한, submodule과 LFS 비활성, 샌드박스 네트워크 egress 제한 |
| **"이해도 점수"가 의미 있는가** | Anthropic 연구는 퀴즈로 학습 차이를 측정할 수 있음을 보였지만(AI 그룹 50% vs 67%) [✅](https://www.anthropic.com/research/AI-assistance-coding-skills), 실무 이해도와의 상관은 미검증 | ① **예측 타당도 실험**: 점수가 낮은 모듈과 높은 모듈에서 사용자에게 작은 버그 수정이나 위치 찾기 과제를 주고 소요 시간과 정답률 비교 ② **재검사 신뢰도**: 같은 모듈 다른 문항 세트 간 상관 ③ 점수를 단일 숫자가 아니라 **신뢰구간과 근거 문항 수**와 함께 표시 ④ 본인 프로젝트로 dogfooding 기록을 공개(포트폴리오 서사에도 도움) |
| **의존 생태계 변동** | Kuzu, stack-graphs 아카이브, promptfoo 인수, transcript 비공식 스키마 | 어댑터 패턴, 외부 포맷 파서에 버전 테스트 픽스처, 핵심 경로에 단일 벤더 의존 피하기 |

---

## 9) 참고 링크

**경쟁 도구와 연구**
- Shikhu: https://github.com/arjunpatel7/shikhu
- pr-quiz: https://github.com/dkamm/pr-quiz · HN: https://hn.svelte.dev/item/44726672
- Commit Comprehension Gate: https://dev.to/islandbytes/i-built-a-merge-gate-that-quizzes-developers-on-their-own-code-changes-heres-why-and-how-5460
- OwnIt: https://devpost.com/software/ownit
- Crew Check: https://mcpmarket.com/tools/skills/crew-check
- Repo Reader: https://github.com/Dprof-in-tech/repo-reader
- DeepWiki MCP: https://docs.devin.ai/work-with-devin/deepwiki-mcp · deepwiki-open: https://github.com/AsyncFuncAI/deepwiki-open
- CodeWiki: https://arxiv.org/abs/2510.24428v4 · https://aclanthology.org/2026.findings-acl.288/
- GitDiagram: https://github.com/ahmedkhaleel2004/gitdiagram
- CodeViz: https://www.ycombinator.com/companies/codeviz
- CodeScene Knowledge Distribution: https://codescene.io/docs/guides/social/knowledge-distribution.html
- Vibe-GUIDE: https://arxiv.org/abs/2609.23859 · SHIELD: https://arxiv.org/abs/2607.06101
- Anthropic, AI assistance and coding skills: https://www.anthropic.com/research/AI-assistance-coding-skills

**AI 귀속**
- git-ai: https://github.com/git-ai-project/git-ai · 표준 v3.0.0: https://github.com/git-ai-project/git-ai/blob/main/specs/git_ai_standard_v3.0.0.md
- Agent Trace: https://agent-trace.dev/ (공식 스펙) · https://www.infoq.com/news/2026/02/agent-trace-cursor/ · https://www.thoughtworks.com/en-us/radar/platforms/agent-trace
- Claude Code hooks: https://code.claude.com/docs/en/hooks · plugins: https://code.claude.com/docs/en/plugins
- Claude Code attribution 설정: https://dev.classmethod.jp/en/articles/claude-code-attribution-setting/
- Transcript 구조: https://frederick-douglas-pearce.github.io/blog/2026/anatomy-of-a-claude-code-session/

**LLM과 에이전트**
- Claude 가격: https://platform.claude.com/docs/en/about-claude/pricing
- Structured outputs: https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- Agent SDK: https://code.claude.com/docs/en/agent-sdk/overview · npm: https://www.npmjs.com/package/@anthropic-ai/claude-agent-sdk
- MCP 2026-07-28: https://blog.modelcontextprotocol.io/posts/2026-07-28/ · https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning
- AI SDK 7: https://vercel.com/changelog/ai-sdk-7
- Mastra vs LangGraph: https://www.respan.ai/market-map/compare/langgraph-vs-mastra
- OpenRouter 가격: https://openrouter.ai/pricing

**분석, 저장, 인프라**
- tree-sitter releases: https://github.com/tree-sitter/tree-sitter/releases
- SCIP: https://github.com/scip-code/scip
- stack-graphs 아카이브: https://github.com/github/stack-graphs
- Joern: https://raw.githubusercontent.com/joernio/joern/master/README.md
- Kuzu 아카이브와 LadybugDB: https://github.com/kuzudb/kuzu · https://github.com/LadybugDB/ladybug · https://oneuptime.com/blog/post/2026-08-12-kuzu-archived-pin-0-11-3-fork-or-migrate/view · https://thedataquarry.com/blog/from-kuzu-to-ladybug/
- GraphRAG / LightRAG: https://github.com/microsoft/graphrag · https://xerj.org/compare/lightrag-vs-graphrag
- Neon 무료 티어: https://neon.com/faqs/managed-postgres-databases-free-tier · Supabase: https://designrevision.com/blog/supabase-pricing
- Cloudflare Containers/Sandbox GA: https://developers.cloudflare.com/changelog/post/2026-04-13-containers-sandbox-ga/
- 샌드박스 가격 비교: https://fly.io/learn/ai-sandbox-pricing/ · https://www.marktechpost.com/2026/08/27/best-agent-sandboxes-2026-cold-start-pricing-network-policy/
- Trigger.dev / Inngest / Temporal: https://cadenya.com/other-content/trigger-dev-for-ai-agents · https://hokai.io/guides/trigger-vs-inngest · https://kanopylabs.com/blog/inngest-vs-trigger-dev-vs-temporal
- Better Auth와 Auth.js: https://better-auth.com/blog/authjs-joins-better-auth
- GitHub App rate limits: https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/rate-limits-for-github-apps

**프론트엔드와 시각화**
- React Flow: https://reactflow.dev/whats-new/2026-07-06
- 그래프 라이브러리 비교: https://www.pkgpulse.com/guides/cytoscape-vs-vis-network-vs-sigma-graph-visualization-2026 · ELK.js: https://awesomedataviz.com/tools/elkjs/
- Code city 사례: https://discourse.threejs.org/t/repoverse-turning-a-github-repo-into-a-navigable-3d-city/93702 · https://github.com/maibornwolff/codecharta
- Next.js: https://www.npmjs.com/package/next

**평가와 학습**
- Langfuse 인수: https://clickhouse.com/blog/clickhouse-acquires-langfuse-open-source-llm-observability
- promptfoo 인수: https://www.promptfoo.dev/blog/promptfoo-joining-openai/
- ts-fsrs: https://github.com/open-spaced-repetition/ts-fsrs · 업데이트: https://open-spaced-repetition.github.io/ts-fsrs/rss/updates.xml
- LLM 채점 신뢰도: https://arxiv.org/abs/2601.08843 · https://arxiv.org/abs/2412.06910v3 · https://arxiv.org/html/2505.04645v1
- OWASP LLM01 해설: https://www.wiz.io/academy/ai-security/owasp-llm-top-10
