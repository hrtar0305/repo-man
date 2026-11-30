# repo-man 동기(MOTIVATION) 문서 — 학술·개념 편: "Comprehension Debt" 문헌 리뷰

작성일: 2026-11-26 · 범위: 개념 계보, 실증 연구, 이해도 측정법, 학습과학·자동화 연구, 반론, repo-man 설계 시사점

**검증 태그**
- ✅ 1차 출처(논문 초록/본문, 저자 블로그 원문 등)를 직접 열어 확인
- 🔶 2차 출처(보도, 요약, 기관 홍보문, 검색 결과 요약)로만 확인
- ❓ 확인 불가 또는 출처 간 불일치가 해소되지 않음

> 주의: 2026년 연구 상당수는 arXiv 프리프린트(비동료심사)이며, 표본이 작고(10–60명) 단기 측정이다. 아래 수치는 "방향성 증거"로 읽어야 한다.

---

## 1. 요약

- **용어의 뿌리는 오래됐고, 이름만 새롭다.** 부채 은유는 Ward Cunningham(1992)에서, "프로그램은 개발자 머릿속의 이론"이라는 관점은 Peter Naur(1985)에서 왔다. "comprehension debt"라는 표현은 내가 찾은 범위에서 Jason Gorman(2025-09-30)이 가장 먼저 썼고, Addy Osmani(2026-03)가 대중화했다. "cognitive debt"는 MIT Media Lab 프리프린트 제목(2025-06)에 먼저 등장했고, Margaret-Anne Storey(2026-02 블로그, 2026-03 arXiv)가 소프트웨어 팀 개념으로 정리했다. ✅
- **가장 강한 인과 증거는 Anthropic의 RCT다** (Shen & Tamkin, n=52). AI 사용군은 퀴즈 점수가 낮았다(Cohen's d=0.738, p=0.01). 속도 이득은 통계적으로 유의하지 않았다. **단, 차이의 크기 표기가 판본마다 다르다.** v1·v2와 블로그는 "17%"(블로그는 50% vs 67%), 2026-11-23 v3는 "15.4%"(27점 만점 중 4.15점)로 적는다. ✅
- **2026년 하반기 연구들이 같은 방향을 가리킨다.** 에이전트 사용 학생은 자기 코드에 대한 이해 점수가 낮았다(Balepur 외, n=54, d>0.80). 자기가 직접 쓴 코드는 생성 코드보다 이해 과제를 약 20% 빨리 풀었고 변이(mutation)를 약 11% 더 찾았다(Oertel 외, n=35). ✅
- **"어떻게 쓰느냐"가 "쓰느냐 마느냐"보다 중요하다.** 개념 질문, 생성 후 이해 같은 상호작용 패턴은 점수를 지켰다(Anthropic). 가드레일을 둔 GPT Tutor는 학습 손실이 없었다(Bastani 외). Codex를 쓴 초보자도 1주 뒤 보존 점수에서 불리하지 않았다(Kazemitabaar 외). ✅/🔶
- **지각과 실제가 어긋난다.** METR 2025 RCT에서 개발자들은 19% 느려졌는데도 20% 빨라졌다고 믿었다. AI 신뢰가 높을수록 비판적 사고가 줄었다(Lee 외, CHI'25, n=319). 학생들은 "능력의 착각"을 안고 과제를 끝냈다(Prather 외). 측정 없이는 부채가 보이지 않는다는 repo-man의 전제를 뒷받침한다. ✅
- **작성자 기반 지식 지표(truck factor, git blame)는 AI 시대에 신뢰도가 떨어진다.** 탐색적 시뮬레이션(Cury & Avelino)과 입장 논문(Wheeler)이 이 점을 지적한다. 이해도를 직접 측정하는 도구가 필요하다는 주장이 학계에서도 나온다. ✅
- **학습과학은 "퀴즈가 이해를 되돌린다"를 부분적으로 지지한다.** 인출 연습과 분산 학습은 효용이 "높음", 자기설명은 "중간"으로 평가된다(Dunlosky 외 2013). 다만 이 근거는 대부분 텍스트·어휘 학습에서 나왔고, 코드베이스 이해로 그대로 옮겨진다는 직접 증거는 아직 없다. 🔶
- **반론도 실재한다.** "새로운 문제가 아니다", "추상화 비용을 병으로 본다", "체감 부채가 실제 부채보다 크다" 같은 비판이 있다. 대부분 의견글이나 회색문헌이지만, 부채 은유의 과장을 경계해야 한다는 점은 타당하다. 🔶/❓

---

## 2. 개념 계보

| 용어 | 누가 | 언제 | 정의(의역) | 출처 / 태그 |
|---|---|---|---|---|
| Programming as Theory Building | Peter Naur | 1985 | 프로그래밍의 본질은 코드가 아니라 개발자가 갖는 "이론"을 구축하는 일이다. 이론을 가진 사람은 (1) 프로그램이 현실 세계와 어떻게 대응하는지, (2) 각 부분이 왜 그렇게 생겼는지 설명할 수 있고, (3) 변경 요구에 건설적으로 대응할 수 있다. 팀이 해산되면 프로그램은 실행은 되어도 "죽은" 것이며, 문서만으로 이론을 되살리는 것은 불가능하다고 본다. | [Naur 1985 전문 사본](https://gist.github.com/dpritchett/fd7115b6f556e40103ef) ✅ (원문 텍스트 사본). 서지: Microprocessing and Microprogramming 15, pp.253–261 🔶 |
| Ironies of Automation | Lisanne Bainbridge | 1983 | 자동화가 일상 작업을 가져가면 수동 기술이 퇴화한다. 남은 인간의 일은 지루한 감시와 드문 비상 개입이며, 정작 개입 순간이 가장 어렵다. | [Automatica 19(6)](https://en.wikipedia.org/wiki/Ironies_of_Automation), [Acolyer 해설](https://blog.acolyer.org/2020/01/08/ironies-of-automation/) 🔶 |
| Technical debt(부채 은유) | Ward Cunningham | 1992-03-26 (OOPSLA'92 경험 보고) | 처음 출하한 코드는 빚과 같다. 즉시 재작성으로 갚으면 개발 속도를 높이지만, 갚지 않으면 "이자"가 쌓여 조직을 멈출 수 있다. | [c2.com OOPSLA'92](https://c2.com/doc/oopsla92.html) ✅ |
| Illusion of explanatory depth | Rozenblit & Keil | 2002 | 사람들은 장치의 작동 원리를 안다고 믿지만, 직접 설명을 써 보게 하면 자기 평가가 떨어진다. | [Cognitive Science 26(5) / PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3062901) 🔶 |
| Cognitive offloading | Risko & Gilbert | 2016 | 과제의 인지적 부담을 줄이려고 신체적 행동으로 정보 처리 요구를 바꾸는 것. 예: 메모, 기기 사용. | [Trends Cogn Sci 20(9)](https://pubmed.ncbi.nlm.nih.gov/27542527/) 🔶 |
| Vibe coding | Andrej Karpathy | 2025-02-02 (X 게시물) | 코드의 존재를 잊고 AI 출력을 그대로 받아들이는 코딩 방식. 이후 "코드를 충분히 이해하지 않고 수용한다"는 뜻으로 정착했다. Collins 사전 2025 올해의 단어. | [MIT Tech Review](https://www.technologyreview.com/2025/04/16/1115135/what-is-vibe-coding-exactly/amp/), [OpenSSF 용어집](https://glossary.openssf.org/vibe-coding/) 🔶 (원 게시물 미확인) |
| Cognitive debt (AI 맥락, 에세이 작성) | Kosmyna 외 (MIT Media Lab) | 2025-06-10 (arXiv) | 논문 제목에 "Accumulation of Cognitive Debt"를 사용했다. 다만 프로젝트 페이지에는 용어 정의가 없다. | [arXiv 2506.08872](https://arxiv.org/abs/2506.08872), [프로젝트 FAQ](https://www.media.mit.edu/projects/your-brain-on-chatgpt/overview/) ✅ |
| Comprehension debt | Jason Gorman (Codemanship) | 2025-09-30 | 팀이 이해 속도보다 빠르게 코드를 생산할 때 쌓이는 부채. 나중에 코드를 안전하게 바꾸기 전에 먼저 이해하는 데 들 "추가 시간"으로 정의한다. | [Codemanship 블로그](https://codemanship.wordpress.com/2025/09/30/comprehension-debt-the-ticking-time-bomb-of-llm-generated-code/) ✅ |
| Cognitive debt (소프트웨어 팀) | Margaret-Anne Storey | 2026-02-09 (블로그) | 빠르게 움직이는 팀에서 쌓이며 "개발자의 머릿속"에 존재하는 부채. 코드가 읽기 쉬워도 존재할 수 있다. 학생 팀이 7–8주차에 간단한 변경도 못 하게 된 사례를 제시한다. | [Storey 블로그](https://margaretstorey.com/blog/2026/02/09/cognitive-debt/) ✅ |
| Comprehension debt (대중화) | Addy Osmani | 2026-03-14 (블로그), 2026-04-13 (O'Reilly Radar 재게재) | 시스템에 존재하는 코드의 양과, 그중 실제로 누군가가 이해하는 양 사이의 벌어지는 격차. cognitive debt와 동의어로 쓴다. | [Osmani 블로그](https://addyosmani.com/blog/comprehension-debt/), [O'Reilly Radar](https://www.oreilly.com/radar/comprehension-debt-the-hidden-cost-of-ai-generated-code/) ✅ |
| Triple Debt Model: technical / cognitive / intent debt | Margaret-Anne Storey | 2026-03-23 (arXiv v1), v4 2026-04-06 | cognitive debt는 팀 공유 이해의 침식이며 팀·프로젝트 수준의 속성이다. intent debt는 시스템 진화를 이끄는 근거·목표·제약이 명시되지 않았거나 사라진 상태다. | [arXiv 2603.22106](https://arxiv.org/abs/2603.22106) ✅. 게재처 ICPC 2026이라는 보고 🔶 |
| Comprehension debt (학술 정의) | Muhammad Ovais Ahmad | 2026-04-14 (EASE 2026) | 팀이 코드베이스에 대해 아는 것과, 유지보수에 필요한 이해 사이의 격차. 코드가 아니라 팀의 집단 인지에 존재한다. Gorman을 용어 도입자로 인용한다. | [arXiv 2604.13277](https://arxiv.org/abs/2604.13277), [HTML](https://arxiv.org/html/2604.13277v1) ✅ |
| Cognitive surrender | Steven Shaw & Gideon Nave (Wharton) | 2026-02 (SSRN 워킹페이퍼) | AI의 답을 비판적 검토 없이 자기 추론 대신 받아들이는 것. AI를 직관·숙고에 이은 "System 3"으로 보는 Tri-System 이론을 제안한다. | [Wharton Exec Ed 요약](https://executiveeducation.wharton.upenn.edu/thought-leadership/wharton-at-work/2026/05/thinking-fast-slow-and-artificially/) 🔶, [SSRN 6097646](https://papers.ssrn.com/abstract=6097646) (403으로 원문 미열람) |
| Cognitive offloading vs surrender (개발자 맥락) | Addy Osmani | 2026-05-05 | offloading은 "어떻게"를 넘기되 "무엇"에 대한 판단은 유지하는 것이다. surrender는 AI 출력이 곧 내 출력이 되어 검토할 것이 남지 않는 상태다. Shaw & Nave를 출처로 밝힌다. | [Osmani 블로그](https://addyosmani.com/blog/cognitive-surrender/) ✅ |
| Intent debt (대중화) | Addy Osmani | 2026-06-05 | 시스템이 왜 지금 모습인지 설명하는 근거·목표·제약이 외재화되지 않은 비용. 코드나 사람이 아니라 산출물(artifact)에 존재한다. Storey의 Triple Debt Model을 출처로 든다. | [Osmani 블로그](https://addyosmani.com/blog/intent-debt/) ✅ |
| Knowledge debt | Mehra 외 6인 | 2026-07-07 (ASE'26 NIER) | 에이전트가 개발자가 완전히 이해하지 못한 방식으로 코드를 바꿀 때 쌓이는 "개발자 수준"의 기술부채 유사물. | [arXiv 2607.06101](https://arxiv.org/html/2607.06101) ✅ |

**계보 관련 논쟁 (일부 해소)**
- Ahmad(2026) 2절은 Gorman이 "출력 속도가 오르면 제약 요인(limiting factor)이 코드 작성에서 이해로 옮겨간다"고 주장했다고 **의역**해 적는다(직접 인용 부호 없음). 한 매체도 그 문장이 Gorman의 원문에 없다고 지적한다([Dark Factory Dev](https://darkfactory.dev/news/2026-08-06-evening/story-3)). 검증 메모: Gorman 원문을 다시 대조한 결과 "병목/제약 요인이 옮겨간다"는 문장은 없고, 가장 가까운 표현은 "이해보다 빠르게 생산한다"는 속도 비교다. 따라서 이 귀속은 Ahmad의 해석이다 ✅. repo-man 문서에서 Gorman을 인용할 때는 원문 표현만 쓴다.
- Gorman보다 앞선 "comprehension debt" 용례가 있는지는 확인하지 못했다 ❓.

---

## 3. 용어 비교

| 용어 | 부채가 "어디에" 있나 | 단위 | 측정 가능성 | repo-man과의 관계 |
|---|---|---|---|---|
| Technical debt | 코드·아키텍처 | 코드베이스 | 정적 분석, 코드 지표 | 대상 아님. 혼동하지 않도록 구분 필요 |
| Comprehension debt (Gorman/Osmani/Ahmad) | 코드 양과 인간 이해 사이의 격차 | 개인~팀 | 이해도 테스트, 변경 과제 | **핵심 표적** |
| Cognitive debt (Storey) | 사람의 머릿속, 팀의 공유 멘탈 모델 | 팀·프로젝트 | 팀 단위 질문, 회고 | 팀 집계 대시보드의 근거 |
| Cognitive debt (MIT) | 개인의 인지 참여 저하 (EEG, 회상) | 개인 | 생리·회상 측정 | 은유적 출처. 코드와는 직접 무관 |
| Intent debt (Storey/Osmani) | 산출물(문서, 스펙, ADR)의 부재 | 저장소 | 근거 문서의 존재·질 | "왜" 질문에 답이 없다면 intent debt 신호 |
| Knowledge debt (Mehra 외) | 개발자 개인의 능력 | 개인 | 학습 확인(closed-loop) | 개인 리포트와 유사 |
| Cognitive offloading | 행동(도구 사용) 자체 | 개인 | 중립적 개념 | 그 자체로는 나쁘지 않음 |
| Cognitive surrender | 검증 없는 수용 | 개인 | 오답 AI 조건에서의 수용률 | "부채를 지는 메커니즘"(Osmani) |
| Vibe coding | 실천 방식 | 개인 | 해당 없음 | 부채의 주요 발생원 |

**정리:** comprehension debt와 cognitive debt는 실무에서 사실상 동의어로 쓰인다. Osmani는 둘을 같다고 명시한다. 차이를 두자면, Storey는 "팀의 공유 이해"를 강조하고 Osmani와 Gorman은 "코드량 대비 이해량"을 강조한다. repo-man의 퀴즈는 개인 단위로 측정하므로 기본 프레임은 comprehension debt가 자연스럽다. 팀 집계 기능을 넣는다면 Storey식 cognitive debt로 확장할 수 있다.

---

## 4. 실증 연구

| 연구 | 설계 | 표본 | 핵심 수치 | 한계 | 태그 |
|---|---|---|---|---|---|
| Shen & Tamkin (Anthropic), *How AI Impacts Skill Formation*, arXiv 2601.20245 | RCT. 새 Python 비동기 라이브러리(Trio) 학습: 35분 과제 후 퀴즈 | 52명 (AI 26 / 대조 26), 주로 주니어 | 퀴즈 27점 만점에서 평균 4.15점 차이. **v1·v2는 "17%", v3(2026-11-23 "수치 오류 수정")는 "15.4%"**. 블로그는 50% vs 67%. d=0.738, p=0.01. 가장 큰 격차는 디버깅 문항. 완료 시간 차이는 유의하지 않음(블로그 기준 약 2분, p=0.391) | 단일 과제, 채팅형 사이드바(에이전트 아님), 직후 측정, 크라우드워커, 참가자 수 표기(50/52/53) 불일치 | ✅ [arXiv](https://arxiv.org/abs/2601.20245), [v3 HTML](https://arxiv.org/html/2601.20245v3), [블로그](https://www.anthropic.com/research/AI-assistance-coding-skills) |
| 같은 연구의 상호작용 패턴 분석 | 화면 녹화 질적 분석 | AI군 | 저득점(<40%): 전면 위임(n=4, 39%), 점진적 의존(n=4, 35%), 반복 AI 디버깅(n=4, 24%). 고득점(≥65%): 생성 후 이해(n=2, 86%), 코드+설명 혼합(n=3, 68%), 개념 질문(n=7, 65%) | 패턴별 n=2–7. 인과 아님(저자 명시) | ✅ [블로그](https://www.anthropic.com/research/AI-assistance-coding-skills) |
| Balepur 외, *(Im)Paired Programming*, arXiv 2607.26375 | 집단 간 비교: 코드 편집 에이전트(Aider+GPT-4.1) vs 챗봇. 웹 틱택토 변형 게임(5x5 "zic-zac-zoe") 구현 후 이해 퀴즈, 이어서 에이전트 없이 확장 과제 | 54명 (CS 학사·석사·박사) | 에이전트군의 이해 점수가 유의하게 낮음(p<0.002, d>0.80). 초기 과제는 에이전트군이 더 정확하고 빠름. 에이전트군 중 파일 단위로 하나씩 수락한 사용자 0.777(n=7), 자동 수락 사용자 0.615(n=6). 초보자는 전문가와 비슷한 정확도의 코드를 냈지만 이해는 더 낮음 | 학생, 웹 도메인, 맞춤 환경, LLM 생성 문항과 채점, 장기 효과 미측정, 탐색적 분석 | ✅ [arXiv](https://arxiv.org/abs/2607.26375), [HTML](https://arxiv.org/html/2607.26375v1) |
| Oertel, Klünder, Hebig, *The Comprehension Gap…*, arXiv 2611.24216 | 교차(crossover) 실험 + 인터뷰. LLM 사용/미사용으로 과제 수행 후 자기 코드와 처음 보는 코드에서 주입된 변이 찾기 | 35명 (학생, 교직원, 개발자) | 자기 작성 코드에서 이해 과제를 약 20% 빨리 풀고 변이를 약 11% 더 찾음. LLM 사용 시 프로그래밍 과제는 유의하게 빨랐음. 의존도가 높고 참여가 낮은 참가자는 이해가 유의하게 낮음. 36%가 자기 코드를 더 잘 이해한다고 보고 | 프리프린트(2026-11-18), 한계 상세 미확인 | ✅ [arXiv](https://arxiv.org/abs/2611.24216) |
| Chou 외, *Vibe-GUIDE*, arXiv 2609.23859 | 무작위 집단 간: 모듈 그래프 UI vs 채팅 전용. 연속 과제 3개 | 16명 (각 8) | 주 이해 점수 중앙값 6.0 vs 5.5(차이 거의 없음). 컴포넌트 관계 7.5 vs 4.0(CI가 0 포함). **정확한 코드 위치 0.5 vs 2.0(그래프군이 더 낮은 경향, δ −0.45, CI가 0 포함)**. 사전 명시되지 않은 지표인 후속 과제 속도 변화만 CI가 0을 제외 | 표본 매우 작음. 수락 테스트가 있어 한 번에 위임 가능했음. 읽기 전용 접근 상태에서 시험해 무도움 기억을 측정하지 못함. 채점은 LLM만 사용 | ✅ [arXiv](https://arxiv.org/abs/2609.23859), [HTML](https://arxiv.org/html/2609.23859) |
| METR (2025), 숙련 오픈소스 개발자 RCT | 이슈 단위 무작위 배정(AI 허용/금지) | 16명, 246개 이슈 | AI 허용 시 19% 더 오래 걸림(CI +2%~+39%). 사전 기대는 24% 가속, 사후 믿음은 20% 가속 | 소표본, 2025년 초 도구, 익숙한 저장소 | ✅ [METR](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) |
| METR (2026-02) 후속 | 동일 방법, 확장 | 57명, 143개 저장소, 800+ 과제 | 복귀 참가자 −18%(가속, CI −38%~+9%). 신규 참가자 −4%(CI −15%~+9%). METR 스스로 "매우 약한 증거"라 평가하고 설계 변경을 발표 | 30–50%가 AI 없이 하기 싫은 과제를 제출하지 않음(선택 편향) | ✅ [METR Substack](https://metr.substack.com/p/2026-02-24-uplift-update) |
| Lee 외 (Microsoft Research/CMU), CHI'25 | 설문 | 지식노동자 319명, 사례 936건 | GenAI 신뢰가 높을수록 비판적 사고가 적고, 자기 확신이 높을수록 많음. 비판적 사고가 검증·통합·과제 관리로 이동 | 자기보고, 코딩 특화 아님 | ✅ [MSR](https://www.microsoft.com/en-us/research/publication/the-impact-of-generative-ai-on-critical-thinking-self-reported-reductions-in-cognitive-effort-and-confidence-effects-from-a-survey-of-knowledge-workers/) |
| Kosmyna 외 (MIT), *Your Brain on ChatGPT*, arXiv 2506.08872 | LLM / 검색 / 도구 없음 3집단 에세이 작성, EEG. 4차 세션에서 조건 교차 | 54명 (4차 세션 18명) | LLM군의 뇌 연결성이 가장 약함. 자기 에세이 인용 정확도와 소유감이 가장 낮음 | 프리프린트, 소표본, 에세이 과제. 별도 논평이 재현성·EEG 방법론을 비판 | ✅ [arXiv](https://arxiv.org/abs/2506.08872), [논평 2601.00856](https://arxiv.org/abs/2601.00856) |
| Shaw & Nave (Wharton), SSRN 2026 | 사전등록 실험 3건 | 1,372명, 약 1만 시행 | AI가 맞으면 정확도 +25pp, 틀리면 −15pp. 오답 조건에서도 확신이 상승. Osmani는 "오답 수용 73%"라고 인용 | 원문 미열람. 비코딩 추론 과제 | 🔶 [Wharton](https://executiveeducation.wharton.upenn.edu/thought-leadership/wharton-at-work/2026/05/thinking-fast-slow-and-artificially/), 73%는 [Osmani](https://addyosmani.com/blog/cognitive-surrender/) 경유 🔶 |
| Prather 외, *The Widening Gap*, ICER 2024 | 실험실 관찰 + 인터뷰 + 시선추적 | 21세션 (초보자) | 21명 중 20명이 과제 완료. 어려움을 겪은 학생은 메타인지 문제가 악화되었고 "능력의 착각"을 안고 끝남 | 소표본, 단일 문제 | ✅ [arXiv 2405.17739](https://arxiv.org/abs/2405.17739) |
| Ahmad, EASE 2026, arXiv 2604.13277 | 성찰 일지 질적 분석 | 학부생 207명, 일지 621편, 8주 | 부채 축적 패턴 4개(블랙박스 수용, 맥락 불일치, 의존성 위축, 검증 생략)와 완화 패턴 1개(이해 비계로서의 GenAI) | 자기보고, 단일 대학 | ✅ [arXiv](https://arxiv.org/abs/2604.13277) |
| Tavantzis 외 (Storey 포함), arXiv 2610.37888 | 회색문헌 리뷰 | 76개 실무자 출처 | 부채는 작동하는 코드와 통과하는 테스트 뒤에서 눈에 띄지 않게 쌓임. 예방책: 설계 근거 문서화, 리뷰 가능한 크기의 변경, **이해도 게이트(comprehension gates)**, 지식 공유 의식 | 회색문헌, ICSE-SEIP 심사 중 | ✅ [arXiv](https://arxiv.org/abs/2610.37888) |
| Lyu 외, *How Do Practitioners Build SE Agents?*, arXiv 2607.10856 | 인터뷰 + 설문 | 20명 인터뷰 + 80명 설문 | 6대 과제 중 하나로 "코드가 이해를 앞지르는 comprehension debt"를 꼽음. 생성 코드 리뷰가 핵심 업무로 부상 | 도전 과제별 빈도 미공개(초록 기준) | ✅ [arXiv](https://arxiv.org/abs/2607.10856) |
| Anderson 외 (Storey 포함), *ChatGPT: Friend or Foe…*, EASE 2026 | 탐색적 실험실 연구, think-aloud | 10명 (AI 5 / 비AI 5) | 10명 중 9명이 막힘. 막힘의 원인 7가지. AI는 막힘 해소에 도움이 되기도, 방해가 되기도 함 | 매우 소표본 | ✅ [arXiv 2605.10702](https://arxiv.org/abs/2605.10702) |
| Kara 외, *LACY*, FSE 2026 Industry | 통제 연구, 30K+ LOC 레거시 금융 시스템 (Beko) | 미기재 | 전문가가 안내한 코드 투어 83% vs AI 전용 투어 57%(이해 퀴즈) | 표본 크기 미기재(초록), 기업 1곳 | ✅ [arXiv 2603.25391](https://arxiv.org/abs/2603.25391) |
| Cury & Avelino, arXiv 2507.08160 | 시뮬레이션 (ChatGPT 생성 코드의 GitHub 유입 통계 기반) | 미기재 | 대부분의 시나리오에서 전문성 지표와 Truck Factor에 측정 가능한 영향 | 탐색적 연구, 수치는 초록에 없음 | ✅ [arXiv](https://arxiv.org/abs/2507.08160) |
| Wheeler, *The Substrate Collapse*, arXiv 2606.20882 | 입장 논문 (데이터 없음) | — | 작성자 기반 지식 지표는 "부류 전체가" 무효라고 주장. 반증 가능한 예측을 제시 | 실증 없음 | ✅ [arXiv](https://arxiv.org/abs/2606.20882) |
| Xia 외, TSE 2018 | 현장 연구 (애플리케이션 간 상호작용 로깅) | 전문 개발자 78명, 3,148시간, 7개 프로젝트 | 업무 시간의 약 58%가 프로그램 이해. 시니어가 주니어보다 비율이 유의하게 낮음 | AI 이전 시기 | ✅ [Monash 초록](https://research.monash.edu/en/publications/measuring-program-comprehension-a-large-scale-field-study-with-pr/) |

**짧은 메모**
- **Anthropic 수치 표기 주의.** "17% 낮다"는 v1·v2와 블로그(및 이를 인용한 Osmani)의 표현이다. 블로그의 50% vs 67%는 17 퍼센트포인트 차이다. 최신 v3는 4.15/27 = 15.4%로 고쳐 적었다. repo-man 문서에는 "27점 만점 퀴즈에서 평균 4.15점(약 15%) 낮음, d=0.74"처럼 v3 기준으로 쓰고, 버전 차이를 각주로 남기는 것이 안전하다.
- **Osmani 수치의 출처.** Osmani가 출처 없이 쓴 "위임자는 40% 미만, 개념 질문자는 65% 이상"은 Anthropic의 패턴 분류 기준(저득점 <40%, 고득점 ≥65%)과 일치한다. 원출처는 Anthropic으로 보인다. 다만 패턴 그룹은 n=2–7이다.
- **METR은 이해도가 아니라 속도를 쟀다.** repo-man에 주는 함의는 "체감과 실측이 어긋난다"는 데까지다.

---

## 5. 이해도 측정 방법론

### 5.1 연구자들이 실제로 쓰는 방법
- **체계적 매핑** ([Wyrich, Bogner, Wagner, ACM CSUR 2023/24](https://arxiv.org/abs/2206.11102), [HTML](https://ar5iv.labs.arxiv.org/html/2206.11102)) ✅: 1979–2019년 코드 이해 실험 95편을 분석했다.
  - 측정 지표: **정답률**이 70편(73.7%)으로 가장 많다. 정답률+시간 조합이 가장 흔한 다중 지표(23편)다. 2010–2019년 논문의 4분의 1 이상이 생리 측정(fMRI, fNIRS, 시선추적)을 썼고, 주관적 자기평가도 늘었다.
  - 과제 유형: "코드에 대한 정보 제공"이 77편(81%)이다. 세부는 이해 질문 33, **출력 결정 26**, 요약 22, 회상 7, 다이어그램 매칭 3이다. 그 밖에 디버깅 11편(버그 찾기 7, 수정 3), 유지보수 8편(빈칸 채우기 3, 확장 3, 리팩터 2), 주관 평가 27편이다.
  - 문제점: 연구마다 측정 구현이 달라 비교하기 어렵고, 다중 지표 결합은 드물다.
- **개념 정의의 공백** ([Wyrich 2023, arXiv 2310.11301](https://arxiv.org/abs/2310.11301)) ✅: 코드 이해는 학계에서 합의된 정의가 없다. 실질적으로 "실험 과제가 측정하는 것"이 이해로 취급된다.
- **Block Model** (Schulte, ICER 2008) 🔶 ([개요](https://textbooks.cs.ksu.edu/tlcs/4-designing-cs-lessons/06-the-block-model)): 이해를 4개 수준(atoms, blocks, relations, macro structure)과 3개 차원(텍스트 구조, 실행, 기능·목적)의 격자로 본다. 문항 설계 분류표로 쓸 수 있다.
- **Questions about Learners' Code (QLC)**: 학습자 자신이 제출한 코드에서 자동으로 문항을 생성한다.
  - Lehtinen 외 2021: 약 3분의 1이 자기 코드를 설명하는 데 어려움을 겪었고, 설명 문항의 정답은 올바른 프로그램 제출보다 과목 성공·잔류와 더 강하게 상관했다 ✅ ([arXiv 2104.06710](https://arxiv.org/abs/2104.06710)).
  - 2023 후속: 의도적으로 쉬운 문항인데도 27%가 자기 코드에 대한 질문 중 하나 이상을 틀렸고, 프로그램 논리 문항에서 어려움을 겪은 학생들은 과목 점수 중앙값이 낮았다 ✅ ([arXiv 2306.16267](https://arxiv.org/abs/2306.16267)).
  - Block Model 기준으로 정적(텍스트) 문항 성공률은 80% 이상, 동적(실행) 문항은 50% 미만이었다는 보고가 있다 🔶 (검색 요약 경유, 원문 표 미확인).
- **2026 AI 연구의 측정 설계 사례**
  - Anthropic: 14문항 27점. 개념, 코드 읽기, 디버깅 문항으로 구성했고, 구문 오류의 영향을 줄이려고 코드 작성 문항은 뺐다 ✅.
  - Balepur 외: GPT가 템플릿으로 **각 사용자의 코드에 맞춰 생성한** 12문항(회상 6, 추론 6). 추론 문항은 "이 코드를 바꾸면 사이트가 어떻게 달라지나"를 묻는다. 코드를 보지 않고 푼 학생 2명이 0.38점(우연 수준 0.50 이하)을 받아, 추측으로는 풀 수 없음을 검증했다 ✅.
  - Oertel 외: 자기 코드와 처음 보는 코드에 **변이를 주입하고 찾게 했다** ✅.
  - Vibe-GUIDE: 23점 루브릭. 자기가 만든 기능, 건드리지 않은 기능, 실행 순서, 컴포넌트 관계, 정확한 코드 위치로 나눠 측정했다 ✅.
  - Anderson 외: think-aloud와 Polya의 문제해결 단계로 코딩했다 ✅.
- **산업 현장의 퀴즈**
  - LACY는 온보딩에 이해 퀴즈를 내장했다 ✅.
  - Martin Alderson은 에이전트에게 "난이도가 오르는 5문항을 내고 틀린 부분을 설명하라"고 시키는 방식을 소개했다. 정량 결과는 없고 일화적이다 ✅ ([블로그](https://martinalderson.com/posts/codebase-cognitive-debt-quizzes/)).

### 5.2 repo-man 퀴즈 설계에 주는 함의
1. **문항 유형은 다층으로 구성한다.** 회상·위치("이 기능은 어느 파일?"), 실행 추적·출력 예측, 디버깅·변이 찾기, 변경 영향("X를 바꾸면?"), 근거("왜 이렇게 설계했나?")를 섞는다. 앞의 네 가지는 Wyrich 분류와 Block Model에, 근거 문항은 Naur의 세 능력과 intent debt에 대응한다.
2. **디버깅·실행 문항의 비중을 높인다.** 이해 격차가 가장 크게 드러난 영역이다. Anthropic에서는 디버깅 문항의 격차가 가장 컸고, QLC 연구에서는 동적 문항의 성공률이 낮았다 🔶.
3. **"코드 없이 풀기" 기준선으로 문항을 검증한다** (Balepur 외 방법). 저장소를 모르는 사람이 우연 수준을 넘어 맞히는 문항은 걸러낸다.
4. **정답률, 응답 시간, 자기 확신도를 함께 기록한다.** 정답률+시간은 표준 조합이다. 확신도는 4.2의 착각 연구와 연결된다.
5. **닫힌 책(closed-book) 모드를 둔다.** Vibe-GUIDE는 읽기 전용 접근을 허용해 "무도움 기억"을 측정하지 못했다는 한계를 스스로 밝혔다.
6. **LLM 생성 문항과 채점의 오류를 관리한다.** Balepur 외와 Vibe-GUIDE 모두 이를 한계로 적었다. 결정적(deterministic)으로 채점 가능한 문항(객관식, 출력 예측, 위치 지정)을 우선하고, 서술형은 루브릭과 사람 확인 옵션을 둔다.

---

## 6. 학습과학·자동화 연구의 근거

### 6.1 "시험이 이해를 되돌린다"의 근거
| 원리 | 핵심 근거 | repo-man 연결 | 태그 |
|---|---|---|---|
| Testing effect / retrieval practice | Roediger & Karpicke (2006, Psych Science): 지연 시험에서 반복 시험이 반복 학습보다 보존이 좋았다. 반복 학습은 오히려 확신만 높였다. 워싱턴대 보도자료 기준 1주 후 61% vs 40% | 퀴즈 자체가 측정이자 학습 개입이다 | 🔶 [PubMed](https://pubmed.ncbi.nlm.nih.gov/16507066/), [WashU 보도](https://source.washu.edu/2006/03/repeated-testtaking-better-for-retention-than-repeated-studying-research-shows/) (수치는 보도자료) |
| 학습기법 종합 평가 | Dunlosky 외 (2013, PSPI): 연습 시험과 분산 연습은 "높은 효용", 자기설명은 "중간", 재독·밑줄은 "낮은 효용" | "AI 요약을 다시 읽기"보다 퀴즈가 낫다는 근거 | 🔶 [APS](https://www.psychologicalscience.org/journals/pspi/1529100612453266/) |
| Spaced repetition | Cepeda 외 (2006, Psych Bull): 317개 실험 메타분석. 최적 학습 간격은 보존 기간이 길수록 늘어난다 | 약점 문항을 간격을 두고 재출제한다 | 🔶 [PubMed](https://pubmed.ncbi.nlm.nih.gov/16719566/) |
| Self-explanation | Chi 외 (1989, Cognitive Science): 예제를 스스로 많이 설명한 학생이 더 잘 배웠고, 자기 이해를 더 정확히 점검했다 | "이 함수가 왜 필요한지 설명하라" 같은 서술형 문항 | 🔶 [ASU](https://education.asu.edu/lcl/publications/chi-m-t-h-bassok-m-lewis-m-reimann-p-glaser-r-1989-self-explanations-how-students) |
| Generation effect | Slamecka & Graf (1978): 단서에서 단어를 스스로 생성하면 읽기만 할 때보다 기억이 좋다. 단, 집단 간 설계나 회상 검사에서는 효과가 사라지거나 역전되기도 한다 | 답을 보여 주기 전에 먼저 예측하게 한다(Anthropic의 "생성 후 이해" 패턴과 유사) | 🔶 [JEP:HLM](https://andymatuschak.org/prompts/Slamecka1978.pdf) |
| Illusion of explanatory depth | Rozenblit & Keil (2002): 설명을 써 보게 하면 자기평가가 하락한다 | 퀴즈 전후로 자기평가를 받아 "착각 폭"을 보여 준다 | 🔶 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3062901) |

**적용 한계(분석):** 위 근거는 주로 산문·어휘·수학 학습에서 나왔다. "자기 저장소에 대한 퀴즈가 이해 부채를 갚는다"는 직접 증거는 내가 찾은 범위에 없다. 근접한 증거는 세 가지다. (a) QLC 정답이 과목 성공과 상관이 있다는 것(상관일 뿐 인과는 아님), (b) LACY의 퀴즈 내장 온보딩, (c) Bastani 외의 "가드레일을 둔 튜터는 학습을 해치지 않는다". 따라서 repo-man은 "복구한다"보다 "측정하고, 인출 연습으로 보강한다"고 말하는 것이 정직하다.

### 6.2 자동화 연구
- **Bainbridge (1983)** 🔶: 감시만 하던 숙련 운영자는 미숙련자가 된다. 드문 이상 상황을 사람이 30분 넘게 감시하기는 어렵다. 처방은 교대마다 짧은 수동 조작, 그것이 어려우면 시뮬레이터 연습이다. 이는 repo-man의 "주기적 퀴즈 = 시뮬레이터 훈련" 비유를 직접 뒷받침한다.
- **Parasuraman & Manzey (2010, Human Factors)** 🔶 ([PubMed](https://pubmed.ncbi.nlm.nih.gov/21077562/)): 자동화 안주(complacency)와 자동화 편향은 주의(attention) 기제를 공유한다. 안주는 초보자와 전문가 모두에게서 나타나고 단순한 연습으로는 극복되지 않는다. 다중 과제 부하에서 더 잘 생긴다. 여러 에이전트를 동시에 돌리는 환경이 바로 이 조건이다.
- **Cognitive offloading** (Risko & Gilbert 2016) 🔶: 오프로딩 자체는 중립적이다. 사람은 오프로딩이 더 효율적이라고 믿을 때 오프로딩하는데, 그 믿음이 늘 정확하지는 않다.
- **Cognitive surrender** (Shaw & Nave) 🔶: AI 정답 조건에서는 +25pp, 오답 조건에서는 −15pp였고 확신은 오답 조건에서도 올랐다. 즉 이해 부족은 확신 상승과 함께 온다.
- **지각-실측 괴리의 수렴 증거** ✅: METR(19% 느려졌는데 20% 빨라졌다고 믿음), Prather(능력의 착각), Lee 외(AI 신뢰 ↔ 비판적 사고 감소), Balepur 외(이해가 약하다고 자기보고하면서도 에이전트를 선호).

---

## 7. 반론과 한계

### 7.1 AI가 학습·이해를 도운(또는 해치지 않은) 증거
- **Kazemitabaar 외 (CHI 2023, n=69, 10–17세)** ✅ ([arXiv 2302.07427](https://arxiv.org/abs/2302.07427)): Codex를 쓰자 코드 작성 과제 완료율이 1.15배, 점수가 1.8배였다. 수동 수정 과제 성과는 떨어지지 않았다. 1주 뒤 보존 점수는 약간 높았지만 유의하지 않았다. 사전 실력이 높은 학습자는 보존에서 유의하게 유리했다.
- **Bastani 외 (PNAS 2025, 고교생 약 1,000명)** 🔶 ([Wharton Knowledge](https://knowledge.wharton.upenn.edu/article/without-guardrails-generative-ai-can-harm-education)): 연습 중 성적은 GPT Base +48%, GPT Tutor +127%였다. AI를 뺀 시험에서는 Base군이 대조군보다 17% 낮았고 Tutor군은 대조군과 비슷했다. **도구 설계가 결과를 좌우한다**는 증거다.
- **Anthropic의 고득점 패턴** ✅: 개념 질문(n=7)은 65%, 생성 후 이해(n=2)는 86%였다. 이해를 지키는 AI 사용 방식이 존재한다.
- **Qiao 외 SLR (ACM TOCE, 31편, 2022–2024)** 🔶 ([arXiv 2510.17894](https://arxiv.org/abs/2510.17894)): GenAI 설명은 이해 학습에 쓰일 수 있다. 다만 부정확하거나 불명확한 설명, 초보자의 프롬프트 작성 어려움이 문제로 지적된다.
- **Ahmad (2026)** ✅: GenAI를 "이해 비계"로 쓴 완화 패턴을 확인했다.
- **METR 2026 후속** ✅: 최신 도구에서는 가속(−4%~−18%) 쪽 추정치가 나왔다(두 CI 모두 0 포함). 다만 METR 스스로 이를 신뢰하기 어려운 신호이자 "매우 약한 증거"라고 평가했고, 선택 편향 때문에 실제 가속이 더 클 수도 있다고 본다. 이해도를 측정한 연구는 아니다.
- **Peng 외 (2023, Copilot)** ✅ ([arXiv 2302.06590](https://arxiv.org/abs/2302.06590)): HTTP 서버 구현을 55.8% 빨리 끝냈다. 이해는 측정하지 않았다.

### 7.2 "좋은 테스트가 있으면 인간 이해는 덜 중요하다"는 논증
- Gorman 본인도 생성 코드를 병합 전에 리뷰·이해·재작업하는 팀은 속도가 느려져, LLM으로 아낀 시간이 이후 노력으로 상쇄되곤 한다고 쓴다. 일종의 교환관계다 ✅.
- Lyu 외는 평가 주도 개발, 그리고 스펙을 코드와 함께 테스트·버전 관리하는 1급 산출물로 다루는 흐름을 보고한다 ✅. 이해 부담을 스펙과 평가로 옮기는 방향이다.
- "부채 모델은 추상화의 비용을 병으로 오독한다. 계약(통과/실패)과 eval·불변식으로 관리하는 '컴파일러 모델'이 맞다"는 의견글이 있다 ❓ ([Medium, dqj1998](https://medium.com/@dqj1998/the-mirage-of-cognitive-debt-deconstructing-the-anxiety-418671a6d598), 403으로 원문 미열람, 검색 요약만 확인).
- **반론에 대한 반론(증거):** Tavantzis 외는 부채가 "통과하는 테스트 뒤에서" 쌓인다고 보고한다 ✅. Vibe-GUIDE에서는 과제가 한 번에 위임하기 쉬웠고 48개 시도가 모두 수락 테스트를 통과해, 테스트 통과 여부로는 집단 간 이해 차이를 전혀 구분할 수 없었다 ✅. 테스트는 정확성을 보장할 뿐, 변경 능력(Naur의 세 번째 능력)을 보장하지는 않는다.

### 7.3 "부채" 프레임의 약점
- **새 문제가 아니다.** Tavantzis 외도 개념이 새롭지 않고 AI가 악화시켰을 뿐이라고 정리한다 ✅. 회색문헌에는 "AI가 증폭한 나쁜 엔지니어링 관행"이라는 실무자 견해도 있다 🔶.
- **은유의 과잉 확장.** Cunningham은 2009년에 부채 은유를 대충 짠 코드에 대한 면허로 읽는 데 반대했다 🔶. 기술부채 은유 자체가 온갖 문제를 담는 말로 늘어났다는 비판도 있다 🔶 ([Somerfield](https://medium.com/@daniel.somerfield/rethinking-technical-debt-c52fd24b6226)).
- **상환이 불가능할 수 있다(분석).** Naur에 따르면 문서만으로 이론을 되살리는 것은 불가능하다. 따라서 "빌리고 갚는다"는 은유는 실제보다 낙관적일 수 있다. 반대로 Alderson은 체감 부채가 실제 이해 격차보다 대개 훨씬 크다고 본다 ✅(일화). 즉 은유가 과장일 수도 있다.
- **측정 대상이 불분명하다.** 이해에는 합의된 정의가 없다(Wyrich 2023) ✅. "부채 잔액"을 수치로 표시하는 일은 구성 타당도 문제를 안는다.
- **증거 기반이 약하다.** 핵심 RCT들은 n=16–54, 1시간 내외, 학생·주니어 중심, 직후 측정이다. 대부분 프리프린트다. MIT 연구는 저자 FAQ가 직접 "뇌 손상" 같은 해석을 피하라고 요청했고 ✅, 재현성 논평도 나왔다 ✅. Anthropic 논문은 2026-11-23에 수치를 수정했다 ✅.
- **팀 대 개인.** Storey와 Ahmad는 부채가 팀의 집단 인지에 있다고 본다 ✅. 개인 퀴즈 점수의 합이 팀의 공유 이해와 같지 않을 수 있다.

---

## 8. repo-man에 주는 시사점

| # | 설계 결정 | 근거 |
|---|---|---|
| 1 | **문항을 사용자 저장소의 실제 코드에서 생성한다.** 일반 지식 퀴즈는 만들지 않는다 | 자기 코드에 대한 질문이 취약한 지식을 드러내고 성과와 상관이 있음(Lehtinen 외 2023, 27% 실패) ✅. Balepur 외도 사용자 코드 맞춤형 문항을 사용 ✅ |
| 2 | **문항 분류를 Naur의 세 능력과 Block Model에 매핑한다.** "무엇/어디"(구조), "어떻게 실행"(동작), "왜"(근거), "바꾸면?"(변경) | Naur 1985 ✅, Block Model 🔶, Wyrich 과제 분류 ✅ |
| 3 | **디버깅·변이 찾기 문항을 핵심으로 둔다.** 코드에 버그를 주입하고 찾게 한다 | Anthropic: 디버깅에서 격차가 가장 큼 ✅. Oertel 외: 변이 탐지로 이해 격차를 측정 ✅ |
| 4 | **"왜" 문항에 답할 근거 문서가 없으면 intent debt로 따로 표시한다** | Storey의 Triple Debt ✅, Osmani의 intent debt ✅ |
| 5 | **확신도를 함께 수집해 "착각 지도"를 그린다.** 높은 확신+오답 영역을 최우선 약점으로 표시한다 | IOED 🔶, METR의 지각 괴리 ✅, Shaw & Nave의 확신 상승 🔶, Prather의 능력의 착각 ✅ |
| 6 | **닫힌 책 모드를 기본으로 한다.** 퀴즈 중에는 코드와 AI 접근을 막는다 | Vibe-GUIDE가 읽기 전용 접근 때문에 무도움 기억을 측정하지 못했다는 한계 ✅ |
| 7 | **"코드 없이 풀기" 기준선으로 문항을 검증한다.** 추측 가능한 문항은 버린다 | Balepur 외의 검증 절차(0.38 < 우연 0.50) ✅ |
| 8 | **결정적으로 채점 가능한 형식을 우선한다.** LLM 채점은 루브릭과 다중 실행, 사람 확인 옵션을 둔다 | Balepur 외와 Vibe-GUIDE가 LLM 생성·채점 오류를 한계로 명시 ✅ |
| 9 | **틀린 문항은 간격을 두고 재출제하고, 정답 공개 전에 먼저 예측하게 한다** | 시험 효과·분산 학습(Dunlosky, Cepeda, Roediger & Karpicke) 🔶, 생성 효과 🔶, Anthropic의 "생성 후 이해" 패턴 ✅ |
| 10 | **아키텍처 시각화는 "관계" 이해용으로 쓰고, "위치" 문항으로 보완한다** | Vibe-GUIDE: 그래프군은 관계 점수가 높은 경향(7.5 vs 4.0), 정확한 위치 점수는 낮음(0.5 vs 2.0). 둘 다 CI가 0을 포함 ✅ |
| 11 | **git blame과 커밋 작성자를 "이해의 증거"로 쓰지 않는다.** 오버레이는 퀴즈 결과 기반으로 칠한다 | Cury & Avelino ✅, Wheeler(입장 논문) ✅ |
| 12 | **개입은 선택적·적응적으로 한다.** 잦은 알림은 무시를 학습시킨다 | SHIELD의 6개 설계 원칙(Contextual, Grounded, Ambient, Selective, Adaptive, Closed-Loop) 중 일부. 사용자 평가가 없는 제안(저자가 향후 과제로 명시) ✅ |
| 13 | **메인테이너가 문항이나 해설을 직접 작성·주석할 수 있게 한다** | LACY: 전문가 안내 투어 83% vs AI 전용 57% ✅ |
| 14 | **팀 집계 뷰를 제공한다.** 모듈별로 "이해자 수"를 보여 주는 이해도 기반 truck factor | Storey: 부채는 팀 속성 ✅. Wheeler가 이해도 기반 지표를 요구 ✅ |
| 15 | **PR이나 에이전트 작업 직후 "이해도 게이트"를 선택 기능으로 둔다** | 실무자 예방책으로 comprehension gates가 보고됨(Tavantzis 외) ✅. Alderson의 PR 전 퀴즈 제안 ✅. Balepur 외: 파일을 하나씩 수락한 사용자의 이해가 자동 수락보다 높음(0.777 vs 0.615, n=7 vs 6, 탐색적 분석) ✅ |
| 16 | **동기 문서에서 주장 수위를 조절한다.** "AI가 이해를 파괴한다"가 아니라 "사용 방식에 따라 이해가 갈리고, 그 차이는 측정하지 않으면 보이지 않는다"로 쓴다 | Kazemitabaar, Bastani(GPT Tutor), Anthropic 고득점 패턴 ✅/🔶. 증거의 표본 한계(7.3) |

---

## 9. 참고문헌

**개념·에세이**
- Naur, P. (1985). Programming as Theory Building. *Microprocessing and Microprogramming* 15. 원문 텍스트 사본: https://gist.github.com/dpritchett/fd7115b6f556e40103ef ✅ (서지 🔶)
- Bainbridge, L. (1983). Ironies of Automation. *Automatica* 19(6). https://en.wikipedia.org/wiki/Ironies_of_Automation , 해설 https://blog.acolyer.org/2020/01/08/ironies-of-automation/ 🔶
- Cunningham, W. (1992). The WyCash Portfolio Management System. OOPSLA'92 Experience Report. https://c2.com/doc/oopsla92.html ✅
- Gorman, J. (2025-09-30). Comprehension Debt: The Ticking Time Bomb of LLM-Generated Code. https://codemanship.wordpress.com/2025/09/30/comprehension-debt-the-ticking-time-bomb-of-llm-generated-code/ ✅
- Storey, M.-A. (2026-02-09). How Generative and Agentic AI Shift Concern from Technical Debt to Cognitive Debt. https://margaretstorey.com/blog/2026/02/09/cognitive-debt/ ✅
- Storey, M.-A. (2026). From Technical Debt to Cognitive and Intent Debt. arXiv 2603.22106. https://arxiv.org/abs/2603.22106 ✅
- Osmani, A. (2026-03-14). Comprehension Debt. https://addyosmani.com/blog/comprehension-debt/ ✅ / O'Reilly Radar 재게재(2026-04-13): https://www.oreilly.com/radar/comprehension-debt-the-hidden-cost-of-ai-generated-code/ ✅
- Osmani, A. (2026-05-05). Cognitive Surrender. https://addyosmani.com/blog/cognitive-surrender/ ✅
- Osmani, A. (2026-06-05). Intent Debt. https://addyosmani.com/blog/intent-debt/ ✅
- Alderson, M. (2026-08-31). Codebase cognitive debt quizzes. https://martinalderson.com/posts/codebase-cognitive-debt-quizzes/ ✅
- Dark Factory Dev (2026-08-06). Gorman/Osmani 귀속 논쟁. https://darkfactory.dev/news/2026-08-06-evening/story-3 ✅(열람) / 주장 내용은 ❓
- Karpathy, A. (2025-02-02). "vibe coding" X 게시물. 2차: https://www.technologyreview.com/2025/04/16/1115135/what-is-vibe-coding-exactly/amp/ , https://glossary.openssf.org/vibe-coding/ 🔶
- Shaw, S. & Nave, G. (2026). Thinking—Fast, Slow, and Artificial. SSRN 6097646. https://papers.ssrn.com/abstract=6097646 (미열람) / 요약 https://executiveeducation.wharton.upenn.edu/thought-leadership/wharton-at-work/2026/05/thinking-fast-slow-and-artificially/ 🔶
- dqj1998. The Mirage of Cognitive Debt (Medium). https://medium.com/@dqj1998/the-mirage-of-cognitive-debt-deconstructing-the-anxiety-418671a6d598 ❓
- Somerfield, D. Rethinking Technical Debt (Medium). https://medium.com/@daniel.somerfield/rethinking-technical-debt-c52fd24b6226 🔶

**실증 연구 (SE / HCI)**
- Shen, J. H. & Tamkin, A. (2026). How AI Impacts Skill Formation. arXiv 2601.20245 (v3 2026-11-23). https://arxiv.org/abs/2601.20245 , https://arxiv.org/html/2601.20245v3 ✅ / Anthropic 블로그 https://www.anthropic.com/research/AI-assistance-coding-skills ✅
- Balepur, N. 외 (2026). (Im)Paired Programming. arXiv 2607.26375. https://arxiv.org/abs/2607.26375 ✅
- Oertel, J., Klünder, J., Hebig, R. (2026). The Comprehension Gap in LLM-Assisted Software Development. arXiv 2611.24216. https://arxiv.org/abs/2611.24216 ✅
- Chou, C. 외 (2026). Vibe-GUIDE. arXiv 2609.23859. https://arxiv.org/abs/2609.23859 ✅
- Ahmad, M. O. (2026). Comprehension Debt in GenAI-Assisted Software Engineering Projects. EASE 2026, arXiv 2604.13277. https://arxiv.org/abs/2604.13277 ✅
- Tavantzis, T. 외 (2026). Cognitive Debt in the GenAI Era. arXiv 2610.37888. https://arxiv.org/abs/2610.37888 ✅
- Lyu, Y. 외 (2026). How Do Practitioners Build SE Agents? arXiv 2607.10856. https://arxiv.org/abs/2607.10856 ✅
- Anderson, N. 외 (2026). ChatGPT: Friend or Foe When Comprehending and Changing Unfamiliar Code. EASE 2026, arXiv 2605.10702. https://arxiv.org/abs/2605.10702 ✅
- Kara, Z. B. 외 (2026). LACY. FSE 2026 Industry, arXiv 2603.25391. https://arxiv.org/abs/2603.25391 ✅
- Nachuma, C. & Zibran, M. F. (2026). Comprendia. ICSME 2026 Tool Demo, arXiv 2608.10290. https://arxiv.org/abs/2608.10290 ✅ (정량 결과 없음)
- Mehra, R. 외 (2026). Agents That Teach (SHIELD). ASE'26 NIER, arXiv 2607.06101. https://arxiv.org/abs/2607.06101 ✅
- Cury, O. & Avelino, G. (2025). The Impact of Generative AI on Code Expertise Models. arXiv 2507.08160. https://arxiv.org/abs/2507.08160 ✅
- Wheeler, B. (2026). The Substrate Collapse. arXiv 2606.20882. https://arxiv.org/abs/2606.20882 ✅
- METR (2025-07-10). Early-2025 AI on Experienced OS Developer Productivity. https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/ ✅
- METR (2026-02-24). We are Changing our Developer Productivity Experiment Design. https://metr.substack.com/p/2026-02-24-uplift-update ✅
- Lee, H.-P. 외 (2025). The Impact of Generative AI on Critical Thinking. CHI'25. https://www.microsoft.com/en-us/research/publication/the-impact-of-generative-ai-on-critical-thinking-self-reported-reductions-in-cognitive-effort-and-confidence-effects-from-a-survey-of-knowledge-workers/ ✅
- Kosmyna, N. 외 (2025). Your Brain on ChatGPT. arXiv 2506.08872. https://arxiv.org/abs/2506.08872 ✅ / FAQ https://www.media.mit.edu/projects/your-brain-on-chatgpt/overview/ ✅
- Stankovic, M. 외 (2025). Comment on: Your Brain on ChatGPT. arXiv 2601.00856. https://arxiv.org/abs/2601.00856 ✅
- Prather, J. 외 (2024). The Widening Gap. ICER 2024, arXiv 2405.17739. https://arxiv.org/abs/2405.17739 ✅
- Kazemitabaar, M. 외 (2023). Studying the effect of AI Code Generators on Supporting Novice Learners. CHI 2023, arXiv 2302.07427. https://arxiv.org/abs/2302.07427 ✅
- Bastani, H. 외 (2025). Generative AI without guardrails can harm learning. PNAS 122(26). https://www.pnas.org/doi/10.1073/pnas.2422633122 (403) / https://knowledge.wharton.upenn.edu/article/without-guardrails-generative-ai-can-harm-education 🔶
- Peng, S. 외 (2023). The Impact of AI on Developer Productivity: Evidence from GitHub Copilot. arXiv 2302.06590. https://arxiv.org/abs/2302.06590 ✅
- Qiao, Y., Shihab, M. I. H., Hundhausen, C. (2025/26). A Systematic Literature Review of the Use of GenAI Assistants for Code Comprehension. ACM TOCE, arXiv 2510.17894. https://arxiv.org/abs/2510.17894 🔶
- Xia, X. 외 (2018). Measuring Program Comprehension: A Large-Scale Field Study with Professionals. IEEE TSE 44(10). https://research.monash.edu/en/publications/measuring-program-comprehension-a-large-scale-field-study-with-pr/ ✅

**측정 방법론**
- Wyrich, M., Bogner, J., Wagner, S. (2023/24). 40 Years of Designing Code Comprehension Experiments. ACM CSUR 56(4). https://arxiv.org/abs/2206.11102 ✅
- Wyrich, M. (2023). Source Code Comprehension: A Contemporary Definition and Conceptual Model. arXiv 2310.11301. https://arxiv.org/abs/2310.11301 ✅
- Schulte, C. (2008). Block Model. ICER'08. 개요 https://textbooks.cs.ksu.edu/tlcs/4-designing-cs-lessons/06-the-block-model 🔶
- Lehtinen, T., Lukkarinen, A., Haaranen, L. (2021). Students Struggle to Explain Their Own Program Code. ITiCSE 2021. https://arxiv.org/abs/2104.06710 ✅
- Lehtinen, T., Seppälä, O., Korhonen, A. (2023). Automated Questions About Learners' Own Code Help to Detect Fragile Knowledge. ITiCSE 2023. https://arxiv.org/abs/2306.16267 ✅
- Siegmund, J. (2016). Program Comprehension: Past, Present, and Future. SANER 2016 FoSE. https://www.se.cs.uni-saarland.de/publications/docs/FoSE16.pdf 🔶 (본문에서 직접 인용하지 않음)

**학습과학·자동화**
- Roediger, H. L. & Karpicke, J. D. (2006). Test-Enhanced Learning. *Psychological Science* 17(3). https://pubmed.ncbi.nlm.nih.gov/16507066/ 🔶 / WashU 보도 https://source.washu.edu/2006/03/repeated-testtaking-better-for-retention-than-repeated-studying-research-shows/ 🔶
- Dunlosky, J. 외 (2013). Improving Students' Learning With Effective Learning Techniques. *PSPI* 14(1). https://www.psychologicalscience.org/journals/pspi/1529100612453266/ 🔶
- Cepeda, N. J. 외 (2006). Distributed practice in verbal recall tasks. *Psych Bulletin* 132(3). https://pubmed.ncbi.nlm.nih.gov/16719566/ 🔶
- Chi, M. T. H. 외 (1989). Self-explanations. *Cognitive Science* 13. https://education.asu.edu/lcl/publications/chi-m-t-h-bassok-m-lewis-m-reimann-p-glaser-r-1989-self-explanations-how-students 🔶
- Slamecka, N. J. & Graf, P. (1978). The Generation Effect. *JEP: HLM* 4(6). https://andymatuschak.org/prompts/Slamecka1978.pdf 🔶
- Rozenblit, L. & Keil, F. (2002). The misunderstood limits of folk science. *Cognitive Science* 26(5). https://pmc.ncbi.nlm.nih.gov/articles/PMC3062901 🔶
- Risko, E. F. & Gilbert, S. J. (2016). Cognitive Offloading. *Trends Cogn Sci* 20(9). https://pubmed.ncbi.nlm.nih.gov/27542527/ 🔶
- Parasuraman, R. & Manzey, D. H. (2010). Complacency and Bias in Human Use of Automation. *Human Factors* 52(3). https://pubmed.ncbi.nlm.nih.gov/21077562/ 🔶
