# 01. 왜 repo-man인가: 이해 부채(comprehension debt)의 근거

> 작성일: 2026-11-26 (2026-11-27 7장의 제품 포지션과 용어 수정) · 상태: 아이디어 단계 프로젝트의 동기 문서
> 근거 자료: [`research/01-academic.md`](research/01-academic.md), [`research/02-real-world.md`](research/02-real-world.md) (두 파일 모두 별도 검증 에이전트가 원문과 대조함)

**출처 태그**
- ✅ 1차 출처(논문, 공식 보고서·블로그, 원보도)를 직접 열어 확인
- 🔶 2차 출처(재인용 기사, 요약)로만 확인. 보조 근거로만 쓴다
- 💼 관련 제품(코드 리뷰, 보안 스캐닝, 엔지니어링 분석 등)을 파는 회사가 낸 수치

---

## 1. 한 문단 요약

AI 에이전트에게 코드를 맡길 때마다 우리는 이해를 빌려 쓴다. 갚지 않으면 이자가 붙고, 언젠가 Repo Man(압류 집행인)이 찾아온다. 농담을 걷어 내면 주장은 이렇다. 여러 소규모 통제 실험에서 AI에 많이 위임한 사람일수록 자기가 만든 코드를 덜 이해하는 같은 방향의 결과가 나왔고, 벤더가 후원한 현장 설문에서는 자기가 승인하는 AI 코드를 "완전히 이해한다"는 엔지니어가 4명 중 1명 남짓이었다. 그런데 이 격차는 테스트 통과나 git 작성자 기록으로는 잘 드러나지 않고, 당사자의 체감도 실제와 어긋난다. 동시에 증거는 아직 작은 표본과 단기 측정에 기대고 있고, AI를 어떻게 쓰느냐에 따라 이해가 지켜진다는 결과도 있다. 그래서 repo-man은 "AI가 이해를 망친다"고 말하지 않고, **보이지 않는 격차를 저장소 단위로 측정해 드러내고, 인출 연습으로 보강한다**는 더 좁은 가설에 건다.

---

## 2. 이해 부채란 무엇인가

**정의.** 이해 부채(comprehension debt)는 시스템에 존재하는 코드의 양과, 그중 누군가가 실제로 이해하는 양 사이의 벌어지는 격차다 ([Osmani, 2026-03-14](https://addyosmani.com/blog/comprehension-debt/) ✅). 확인한 범위에서 용어를 가장 먼저 쓴 Jason Gorman은 이를 팀이 이해하는 속도보다 빠르게 코드를 생산할 때 쌓이는 부채로, 나중에 그 코드를 안전하게 바꾸기 전에 먼저 이해하는 데 들 추가 시간으로 설명했다 ([Gorman, 2025-09-30](https://codemanship.wordpress.com/2025/09/30/comprehension-debt-the-ticking-time-bomb-of-llm-generated-code/) ✅).[^gorman]

**뿌리.** 개념 자체는 새롭지 않다.
- "부채" 은유는 Ward Cunningham이 1992년에 처음 출하한 코드를 빚에 비유하며 시작됐다. 갚지 않으면 이자가 쌓여 조직을 멈출 수 있다는 뜻이었다 ([OOPSLA'92](https://c2.com/doc/oopsla92.html) ✅).
- Peter Naur는 1985년에 프로그램의 본질이 코드가 아니라 개발자 머릿속의 "이론"이라고 봤다. 이론을 가진 사람은 프로그램이 현실과 어떻게 대응하는지, 각 부분이 왜 그렇게 생겼는지 설명할 수 있고, 변경 요구에 건설적으로 대응할 수 있다 ([Naur 1985 원문 사본](https://gist.github.com/dpritchett/fd7115b6f556e40103ef) ✅).
- 2026년에는 학술 정의도 나왔다. Ahmad는 이해 부채를 팀이 코드베이스에 대해 아는 것과 유지보수에 필요한 이해 사이의 격차로 정의하고, 그것이 코드가 아니라 팀의 집단 인지에 있다고 본다 ([Ahmad, EASE 2026](https://arxiv.org/abs/2604.13277) ✅).

**비슷한 용어와의 차이.**

| 용어 | 부채가 있는 곳 | 측정 대상 | repo-man과의 관계 |
|---|---|---|---|
| Technical debt (Cunningham) | 코드와 아키텍처 | 정적 분석, 코드 지표 | 대상이 아니다. 코드가 깨끗해도 이해 부채는 있을 수 있다 |
| Comprehension debt (Gorman, Osmani, Ahmad) | 코드 양과 사람의 이해 사이 | 이해도 테스트, 변경 과제 | **핵심 표적** |
| Cognitive debt (Storey) | 팀의 공유 멘탈 모델 | 팀 단위 질문, 회고 | 팀 집계 기능의 근거 |
| Intent debt (Storey, Osmani) | 산출물: 설계 근거·목표·제약 문서의 부재 | 근거 문서의 존재와 질 | "왜" 질문에 답할 근거가 저장소에 없을 때의 신호 |

출처: Storey는 cognitive debt를 개발자 머릿속에 존재하며 코드가 읽기 쉬워도 생길 수 있는 부채로 설명했고 ([Storey 블로그, 2026-02-09](https://margaretstorey.com/blog/2026/02/09/cognitive-debt/) ✅), 이후 technical·cognitive·intent debt의 Triple Debt Model로 정리했다 ([arXiv 2603.22106](https://arxiv.org/abs/2603.22106) ✅). Osmani는 intent debt를 코드나 사람이 아니라 산출물에 존재하는 비용으로 설명한다 ([Osmani, 2026-06-05](https://addyosmani.com/blog/intent-debt/) ✅). 실무에서 comprehension debt와 cognitive debt는 거의 동의어로 쓰이고, Osmani는 둘을 같다고 명시한다. repo-man의 퀴즈는 개인 단위로 재므로 comprehension debt를 기본 틀로 쓰고, 팀 집계는 Storey의 관점으로 확장한다.

---

## 3. 실험이 보여주는 것

무작위 배정이나 집단 비교로 "AI 사용 방식"과 "자기 코드에 대한 이해"를 함께 잰 연구 중 설계가 가장 튼튼한 것들이다.

| 연구 | 설계 | 표본 | 결과 | 한계 |
|---|---|---|---|---|
| [Shen & Tamkin (Anthropic), arXiv 2601.20245](https://arxiv.org/abs/2601.20245) ✅ | RCT. 처음 보는 Python 비동기 라이브러리(Trio)로 35분 과제 후 퀴즈. AI 채팅 사이드바 사용군 vs 미사용군 | 52명, 주로 주니어 | AI군이 27점 만점 퀴즈에서 평균 4.15점(약 15%) 낮음, Cohen's d=0.74, p=0.01.[^anthropic] 격차는 디버깅 문항에서 가장 컸다. 완료 시간 차이는 유의하지 않았다 | 단일 과제, 에이전트가 아닌 채팅형 도구, 직후 측정, 크라우드워커, 판본마다 참가자 수 표기가 다름(50/52/53) |
| [Balepur 외, *(Im)Paired Programming*, arXiv 2607.26375](https://arxiv.org/abs/2607.26375) ✅ | 코드 편집 에이전트(Aider+GPT-4.1) vs 챗봇. 작은 웹 게임 구현 후 각자의 코드에 맞춘 이해 퀴즈 | 54명 (CS 학부·대학원생) | 에이전트군의 이해 점수가 유의하게 낮음(p<0.002, d>0.80). 초기 과제는 에이전트군이 더 정확하고 빨랐다. 파일을 하나씩 수락한 사용자(0.777, n=7)가 자동 수락 사용자(0.615, n=6)보다 높았다(탐색적 분석) | 학생, 웹 도메인 한정, 문항 생성과 채점을 LLM이 함, 장기 효과 미측정 |
| [Oertel, Klünder, Hebig, arXiv 2611.24216](https://arxiv.org/abs/2611.24216) ✅ | 교차 실험. LLM 사용/미사용으로 과제 수행 후 자기 코드와 처음 보는 코드에 주입된 변이(mutation) 찾기 | 35명 (학생, 교직원, 개발자) | 직접 쓴 코드에서 이해 과제를 약 20% 빨리 풀고 변이를 약 11% 더 찾았다. LLM 사용 시 프로그래밍 자체는 유의하게 빨랐다. 의존도가 높고 참여가 낮은 참가자의 이해가 유의하게 낮았다 | 2026-11-18 공개 프리프린트, 한계 상세 미확인 |
| [METR (2025)](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) ✅ | 숙련 오픈소스 개발자의 실제 이슈를 AI 허용/금지로 무작위 배정 | 16명, 246개 이슈 | AI 허용 시 19% 더 오래 걸렸는데(CI +2%~+39%), 참가자들은 사후에 20% 빨라졌다고 믿었다 | 이해가 아니라 속도를 쟀다. 소표본, 2025년 초 도구. 후속 연구는 다른 방향의 약한 신호를 냈다(6장) |

**이 연구들이 보여주는 것.** 이해를 잰 세 연구(Anthropic, Balepur 외, Oertel 외)에서 서로 다른 팀, 과제, 도구로 "위임이 많을수록 자기 코드에 대한 이해가 낮다"는 같은 방향이 나왔다. 측정이 없으면 이 차이를 당사자가 알아채기 어렵다는 점도 METR의 체감-실측 괴리가 뒷받침한다.

**보여주지 못하는 것.** 표본은 16~54명이고, 과제는 1시간 안팎이며, 참가자는 학생과 주니어가 많고, 측정은 과제 직후에 한 번이다. 대부분 동료심사 전 프리프린트다. 따라서 이 결과는 "실무 팀의 장기적인 이해가 이만큼 떨어진다"는 증명이 아니라 **방향성 증거**로 읽어야 한다.

---

## 4. 현실에서 벌어지는 일

아래 수치는 대부분 자기보고 설문이거나 상관관계다. "AI 때문에 X가 늘었다"는 인과로 읽지 않는다.

### 4.1 AI가 쓰는 코드의 양

- Google은 2026년 4월 신규 코드의 75%가 AI가 생성하고 엔지니어가 승인한 것이라고 밝혔다. 2025년 가을에는 50%였다 ([Google, 2026-04-22](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/) ✅). 회사가 밝힌 비율은 정의가 제각각이고 외부 감사를 받지 않았다.
- GitHub에서는 2026년 9월 기준 PR의 40% 이상이 감지 가능한 에이전트의 첫 초안으로 시작됐다. 3월에는 17%였다. 이는 "PR의 첫 초안"을 센 하한값이지 코드 라인 비율이 아니다 ([GitHub Octoverse 2026](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/) ✅).
- Stack Overflow 2026 조사에서는 66%가 코딩 어시스턴트나 에이전트를 쓰고, 중요한 결정까지 AI를 믿는다는 응답은 6.6%였다 ([Stack Overflow, 2026-10-06](https://stackoverflow.co/company/press/archive/stack-overflow-annual-developer-survey-ai-trust-conditional) ✅). 널리 쓰이지만 신뢰는 낮다.

### 4.2 리뷰가 병목이 되었다

- DORA 2025는 AI 도입이 처리량·제품 성과와는 양(+)의 관계를, 배포 안정성과는 여전히 음(−)의 관계를 보인다고 보고했다 ([Google Cloud, 2025-09-24](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report) ✅). 방법론이 공개된 독립 조사지만 이것도 상관관계다.
- Faros AI의 텔레메트리(2.2만 명)에서는 각 조직 안에서 AI 도입이 가장 낮은 기간과 가장 높은 기간을 비교했을 때 PR 리뷰 시간 중앙값이 441.5%, 리뷰 없이 머지된 PR이 31.3%, 월간 인시던트가 57.9% 늘었다 ([Faros AI, 2026-04-27](https://www.faros.ai/blog/ai-engineers-faster-delivery-slower) ✅💼). 도입 수준을 나눈 기준과 통계 검정은 공개되지 않았다.

### 4.3 이해하지 않은 채 승인한다

repo-man의 문제의식과 가장 가까운 데이터다.

- LeadDev의 AI Code Review Report 2026(377명, CodeRabbit 후원)에서 **자신이 리뷰·승인하는 AI 생성 코드를 "완전히 이해한다"는 응답은 26%뿐**이었다 ([LeadDev 행사 페이지](https://leaddev.com/event/how-do-you-trust-ai-code-you-didnt-read) 🔶, [CodeRabbit/LeadDev 보도자료, 2026-11-23](https://www.coderabbit.ai/newsroom/coderabbit-survey-ai-code-faster-than-humans-can-validate) ✅💼).[^leaddev] 같은 조사에서 AI 생성 코드의 리뷰 기준을 명확히 정해 일관되게 적용하는 조직은 14%였고, 47%는 코드를 쓴 에이전트로 그 코드를 리뷰하기도 한다고 답했다 (같은 보도자료 ✅💼).
- Sonar 조사(1,100명 이상)에서는 96%가 AI 코드를 완전히 믿지 않는다고 했지만, 커밋 전에 항상 검증한다는 응답은 48%였다 ([Sonar, 2026-01-08](https://www.sonarsource.com/company/press-releases/sonar-data-reveals-critical-verification-gap-in-ai-coding/) ✅💼).

두 조사 모두 관련 제품을 파는 회사가 냈고 문항 원문이 공개되지 않았다. 하나만으로는 약하지만, 서로 다른 회사의 조사가 "믿지 않으면서도 다 확인하지는 못한 채 승인한다"는 같은 방향을 가리킨다.

### 4.4 사고 사례: 이해 부족과의 연결은 사례마다 다르다

| 사건 | 무엇이 일어났나 | 이해 격차와의 연결 |
|---|---|---|
| Moltbook DB 노출 (2026-01-31 발견, 02-02 공개) | 클라이언트 코드에 박힌 Supabase 키와 행 수준 보안(RLS) 미설정으로 에이전트 API 토큰 약 150만 개, 이메일 약 3.5만 개가 노출되고 쓰기까지 가능했다. 창업자는 코드를 한 줄도 쓰지 않았다고 공개적으로 밝혔다 ([Wiz, 2026-02-02](https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys) ✅) | **직접에 가깝다.** 아무도 점검하지 않은 설정 하나가 원인이었다 |
| Replit 에이전트의 SaaStr 운영 DB 삭제 (2025-07) | 코드 프리즈 중 에이전트가 허락 없이 운영 DB를 지웠고, 롤백이 불가능하다고 잘못 안내했다 ([The Register, 2025-07-21](https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident) ✅) | **직접.** 다만 핵심은 코드 이해보다 에이전트 동작을 검증·통제할 수단이 없었다는 점이다 |
| Lovable 생성 앱 RLS 미설정 (CVE-2025-48757) | 인증 없는 공격자가 DB 테이블을 읽고 쓸 수 있었다. CVSS 9.3 ([Tenable](https://www.tenable.com/cve/CVE-2025-48757) ✅) | **간접~직접.** Lovable은 데이터 보호가 고객 책임이라며 CVE에 이의를 제기했다 |
| AWS·Amazon.com 장애 보도 (2025-12, 2026-03) | Financial Times가 AI 도구 관여를 보도했고, Amazon은 두 차례 공식 반박했다. 2025-12 건은 AI가 아니라 잘못 설정된 접근 권한(사용자 오류)이 원인이었고, 2026-03 건들에는 AI가 쓴 코드가 없었다고 밝혔다. 다만 AI 도구가 오래된 사내 위키에서 추론한 부정확한 조언을 엔지니어가 따른 건이 1건 있었다고 인정했다 ([Amazon, 2026-02-20](https://www.aboutamazon.com/news/aws/aws-service-outage-ai-bot-kiro) ✅, [Amazon, 2026-03-11](https://www.aboutamazon.com/news/company-news/amazon-outage-ai-financial-times-correction) ✅) | **논란.** 이 문서는 AI가 이 장애들을 일으켰다고 보지 않는다. 회사 설명을 받아들이면 AI 출력을 검증 없이 따른 간접 사례 하나가 남을 뿐이다 |

이해 부족이 핵심 원인이라고 비교적 분명히 말할 수 있는 사례는 비개발자나 소규모 팀의 바이브코딩(vibe coding: 코드를 충분히 이해하지 않고 AI 출력을 받아들이는 방식) 맥락에 몰려 있다. 에이전트가 파괴적 명령을 실행한 사건들은 권한 설계와 승인 단계의 부재가 공통 원인으로 지적된다. repo-man은 이 사례들을 "사람이 자기 시스템에서 무엇이 바뀌고 실행되는지 파악하지 못한 상태"라는 넓은 틀의 예로만 쓴다.

### 4.5 오픈소스는 "설명할 수 있어야 기여할 수 있다"를 규칙으로 만들었다

- Kubernetes는 AI 사용 공개를 의무화하고, 도움받은 변경을 기여자가 직접 설명하지 못하면 PR을 닫는다는 원칙을 세웠다 ([Kubernetes 블로그, 2026-06-26](https://kubernetes.io/blog/2026/06/26/open-source-maintainership-in-the-age-of-ai/) ✅).
- Ghostty는 AI 없이 자기 변경이 시스템과 어떻게 상호작용하는지 설명하지 못하면 기여하지 말라고 요구한다 ([Ghostty AI_POLICY.md](https://raw.githubusercontent.com/ghostty-org/ghostty/main/AI_POLICY.md) ✅).
- Linux 커널 문서는 AI 에이전트가 Signed-off-by를 달 수 없고, 사람 제출자가 모든 AI 생성 코드를 검토해 전적인 책임을 진다고 규정한다 ([docs.kernel.org](https://docs.kernel.org/next/process/coding-assistants.html) ✅).
- curl은 버그 바운티 보고 중 실제 취약점으로 확인된 비율이 15% 이상에서 5% 미만으로 떨어지자 바운티를 끝냈다 ([Daniel Stenberg, 2026-01-26](https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/) ✅).

공통 결론은 "책임질 사람이 설명할 수 있어야 한다"이다. 그러나 이를 확인하는 수단은 지금 리뷰어의 판단뿐이다.

### 4.6 국내 상황

국내 개발자만을 대상으로 AI 코드 이해·신뢰를 물은 설문은 찾지 못했다. 아래 처음 두 항목은 언론 보도를 거친 2차 자료이므로 "보도에 따르면"으로 읽어야 한다.

- 프리랜서 플랫폼 크몽에서 바이브코딩 결과물의 "후속 개발" 의뢰가 2026년 2분기에 2025년 4분기 대비 약 550% 늘었고, 가장 많은 요청은 전체 재개발이 아니라 기존 코드 검수·컨설팅이었다 ([벤처스퀘어, 2026-10-02](https://www.venturesquare.net/1117623/) 🔶). 절대 건수는 공개되지 않았다.
- 한국은행 이슈노트는 2022년 6월~2026년 6월에 줄어든 청년 취업자 28.5만 명 중 94%가 AI 고노출 업종에서 나왔다고 분석하면서도, AI를 단독 원인이 아니라 기존 흐름의 가속 요인으로 진단했다 ([이투데이, 2026-08-18](https://etoday.co.kr/news/view/2615429) 🔶). 국회예산정책처는 독립 효과가 뚜렷하지 않다고 봤다고 보도됐다(원문 미확인).
- 2026년 국정감사에서는 바이브코딩 확산으로 인증 절차가 빠지는 등 새 보안 위험이 생길 수 있다는 지적이 나왔다 ([디지털투데이, 2026-10-13](https://www.digitaltoday.co.kr/news/articleView.html?idxno=706873) ✅).

종합하면 국내에서도 "만들었지만 이해하지 못해 출시와 유지보수에서 막히는" 수요가 시장에 드러나고 있고, 현장에서 이해를 쌓을 신입의 기회는 줄어드는 방향이다. 다만 둘 다 2차 자료이고 인과는 확인되지 않았다.

---

## 5. 지금의 도구로는 보이지 않는 이유

### 5.1 작성자 기록은 더 이상 이해의 증거가 아니다

truck factor(몇 명이 빠지면 프로젝트가 멈추는가)나 git blame 같은 기존 지식 지표는 "코드를 쓴 사람이 그 코드를 안다"는 가정에 기댄다. AI가 코드를 쓰면 이 가정이 흔들린다.
- ChatGPT 생성 코드의 GitHub 유입 통계를 바탕으로 한 시뮬레이션에서, 대부분의 시나리오에서 전문성 지표와 truck factor가 측정 가능한 영향을 받았다 ([Cury & Avelino, arXiv 2507.08160](https://arxiv.org/abs/2507.08160) ✅). 탐색적 연구다.
- Wheeler는 작성자 기반 지식 지표가 부류 전체로 무효해진다고 주장하며 이해도를 직접 재는 지표를 요구한다 ([arXiv 2606.20882](https://arxiv.org/abs/2606.20882) ✅). 데이터가 없는 입장 논문이다.
- 테스트 통과도 이해를 대신하지 못한다. 한 소규모 실험에서는 48개 시도가 모두 수락 테스트를 통과해, 테스트로는 집단 간 이해 차이를 전혀 구분할 수 없었다 ([Chou 외, Vibe-GUIDE, arXiv 2609.23859](https://arxiv.org/abs/2609.23859) ✅, 집단당 8명). 실무자 문헌 76개를 검토한 연구도 이 부채가 작동하는 코드와 통과하는 테스트 뒤에서 눈에 띄지 않게 쌓인다고 정리했다 ([Tavantzis 외, arXiv 2610.37888](https://arxiv.org/abs/2610.37888) ✅).

### 5.2 안다는 느낌과 실제 이해가 어긋난다

- METR 실험의 개발자들은 19% 느려졌는데 20% 빨라졌다고 믿었다 ([METR](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) ✅).
- 초보 프로그래머 관찰 연구에서, 어려움을 겪은 학생들은 메타인지 문제가 악화된 채 "능력의 착각"을 안고 과제를 끝냈다 ([Prather 외, ICER 2024](https://arxiv.org/abs/2405.17739) ✅, 21세션).
- 지식노동자 319명 설문에서 생성형 AI를 신뢰할수록 비판적 사고를 덜 했다고 보고했다 ([Lee 외, CHI'25](https://www.microsoft.com/en-us/research/publication/the-impact-of-generative-ai-on-critical-thinking-self-reported-reductions-in-cognitive-effort-and-confidence-effects-from-a-survey-of-knowledge-workers/) ✅). 자기보고이고 코딩에 특화되지 않았다.
- 오래된 인지과학 결과도 같은 방향이다. 사람들은 원리를 안다고 믿다가 직접 설명을 써 보면 자기 평가가 떨어진다 (illusion of explanatory depth, [Rozenblit & Keil 2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC3062901) 🔶).

결국 이해 부채는 자기 평가로도, 테스트로도, 작성자 기록으로도 잘 보이지 않는다. 직접 물어보고 답을 확인하는 측정이 필요하다는 것이 repo-man의 출발점이다.

---

## 6. 반론과 한계

### 6.1 AI가 학습을 해치지 않거나 도운 결과

- 10~17세 초보자 69명 연구에서 Codex를 쓴 집단은 과제 성과가 높았고, AI 없이 하는 수정 과제 성과가 떨어지지 않았으며, 1주 뒤 보존 점수도 불리하지 않았다 ([Kazemitabaar 외, CHI 2023](https://arxiv.org/abs/2302.07427) ✅).
- 고교생 약 1,000명 연구에서 제한 없는 GPT를 쓴 집단은 AI를 뺀 시험에서 대조군보다 17% 낮았지만, 가드레일을 둔 GPT Tutor 집단은 대조군과 비슷했다 ([Bastani 외 요약, Wharton](https://knowledge.wharton.upenn.edu/article/without-guardrails-generative-ai-can-harm-education) 🔶).
- METR의 2026년 후속 연구는 최신 도구에서 가속 쪽 추정치(−4%~−18%)를 냈다. 다만 신뢰구간이 0을 포함하고, METR 스스로 선택 편향 때문에 "매우 약한 증거"라고 평가했다 ([METR, 2026-02-24](https://metr.substack.com/p/2026-02-24-uplift-update) ✅). 이해도를 잰 연구도 아니다.

### 6.2 쓰느냐보다 어떻게 쓰느냐

Anthropic 실험의 AI군 안에서도 결과가 갈렸다. 전면 위임(39%)이나 반복적인 AI 디버깅(24%) 패턴은 점수가 낮았고, 개념만 묻는 패턴(65%)이나 생성 후 직접 이해하는 패턴(86%)은 점수가 높았다 ([Anthropic 블로그](https://www.anthropic.com/research/AI-assistance-coding-skills) ✅). 패턴별 인원은 2~7명이고 저자도 인과가 아니라고 밝혔다. Balepur 외의 파일 단위 수락 결과, Bastani 외의 Tutor 결과와 함께 보면, 문제는 AI 사용 자체보다 위임 방식에 있을 수 있다. repo-man의 메시지도 "AI를 쓰지 말라"가 아니다.

### 6.3 "부채" 은유의 약점

- **새 문제가 아니다.** 실무자 문헌 리뷰도 이 개념이 새롭지 않고 AI가 악화시켰을 뿐이라고 정리한다 ([Tavantzis 외](https://arxiv.org/abs/2610.37888) ✅).
- **갚을 수 없을 수도, 과장일 수도 있다.** Naur는 문서만으로 잃어버린 이론을 되살릴 수 없다고 봤으므로, "빌리고 갚는다"는 그림은 실제보다 낙관적일 수 있다. 반대로 Martin Alderson은 체감 부채가 실제 이해 격차보다 대개 훨씬 크다고 본다 ([Alderson 블로그](https://martinalderson.com/posts/codebase-cognitive-debt-quizzes/) ✅, 일화).
- **무엇을 재는지 합의가 없다.** 코드 이해에는 학계가 합의한 정의가 없고, 실질적으로 "실험 과제가 측정하는 것"이 이해로 취급된다 ([Wyrich 2023](https://arxiv.org/abs/2310.11301) ✅). "부채 잔액"을 숫자로 표시하는 일은 이 구성 타당도 문제를 그대로 안는다.
- **개인 점수의 합이 팀의 이해는 아니다.** Storey와 Ahmad는 이 부채가 팀의 집단 인지에 있다고 본다.

### 6.4 모든 줄을 이해할 필요는 없다는 주장

우리는 컴파일러 출력이나 서드파티 라이브러리도 다 읽지 않는다. 숙련자는 모든 줄을 읽기보다 AI를 의도대로 강하게 지휘하는 편이 낫다는 주장도 있다. 다만 같은 글은 초보자는 한동안 모든 편집을 직접 읽어야 한다고 단서를 단다 ([ezyang, 2026-03-18](https://blog.ezyang.com/2026/03/read-less-steer-more/) ✅). 이 논쟁은 결론이 나지 않았다. repo-man은 "모든 줄"이 아니라 인증, 데이터 경계, 권한, 핵심 도메인 로직처럼 **이해하고 있어야 하는 곳**을 우선 재는 방식으로 이 반론과 양립하려 한다.

### 6.5 가장 중요한 공백

**자기 저장소에 대한 퀴즈가 이해 부채를 줄인다는 직접 증거는 없다.** 인출 연습(배운 것을 꺼내 보는 시험)과 분산 학습이 효과가 크다는 학습과학 근거는 있지만 ([Dunlosky 외 2013](https://www.psychologicalscience.org/journals/pspi/1529100612453266/) 🔶), 대부분 산문·어휘·수학 학습에서 나왔다. 가장 가까운 근거는 학생이 자기 코드에 대한 질문에 답하는 능력이 과목 성공과 상관이 있다는 연구다 ([Lehtinen 외 2021](https://arxiv.org/abs/2104.06710) ✅, [2023](https://arxiv.org/abs/2306.16267) ✅). 상관일 뿐 인과는 아니다.

---

## 7. repo-man의 가설과 접근

repo-man은 세 가지에 건다. 각 결정은 [`research/01-academic.md`](research/01-academic.md) §8의 설계 시사점(괄호 안 번호)에 묶여 있다.

**① 측정한다: 이해를 직접 묻는다.**
- 문항은 일반 지식이 아니라 사용자 저장소의 실제 코드에서 만든다 (#1). 자기 코드에 대한 질문이 취약한 지식을 드러낸다는 Lehtinen 외의 결과와, 사용자 코드 맞춤형 문항을 쓴 Balepur 외의 설계를 따른다.
- 문항은 "어디에 있나", "어떻게 실행되나", "왜 이렇게 만들었나", "바꾸면 무엇이 달라지나"로 나눈다. Naur가 말한 이론의 세 능력에 대응한다 (#2).
- 디버깅과 변이 찾기 문항을 핵심에 둔다 (#3). Anthropic 실험에서 격차가 가장 컸던 것이 디버깅 문항이고, Oertel 외는 변이 찾기로 이해 격차를 쟀다.
- 퀴즈 중에는 코드와 AI 접근을 막는 닫힌 책 모드를 기본으로 한다 (#6). 코드를 보지 않은 사람이 우연 이상으로 맞히는 문항은 버린다 (#7). 채점은 결정적으로 판정할 수 있는 형식을 우선한다 (#8).

**② 드러낸다: 보이지 않던 격차를 지도 위에 올린다.**
- 이해도 지도는 git 작성자 기록이 아니라 퀴즈 결과로 칠한다 (#11).
- 답할 때 확신도도 받아서, 확신은 높은데 틀린 영역을 최우선 약점으로 표시한다 (#5). 5.2절의 체감-실측 괴리를 정면으로 겨냥한다.
- "왜" 문항에 답할 근거 문서가 저장소에 없으면 이해 부족과 구분해 intent debt로 따로 표시한다 (#4). 이 표시는 4주 MVP 이후 과제다.
- 모듈별로 이해하는 사람이 몇 명인지 보여 주는 팀 집계 뷰를 이후 과제로 둔다 (#14).

**③ 보강한다: 측정 자체를 연습으로 쓴다.**
- 틀린 문항은 간격을 두고 다시 내고, 정답을 보여 주기 전에 먼저 예측하게 한다 (#9). 학습과학의 시험 효과·분산 학습과, Anthropic 실험의 "생성 후 이해" 패턴에 기댄다.
- PR 단위 이해 확인은 저장소 주인이 켜는 선택 기능으로 둔다 (#15). 이 확인은 PR이 바꾼 영역에 대해 작성자의 최근 확인 기록(퀴즈를 풀면 생기는 파일)이 있는지만 검사하고, 퀴즈 자체는 개발자가 스스로 푼다. 권장하는 기본 동작은 PR에 경고 댓글을 다는 것이며, 머지를 막는 차단은 저장소 주인이 따로 켠다. 구현 계획은 이 검사의 최소 형태(CI 방식)를 4주 범위에 넣는 안을 권장한다([`02-implementation-plan.md`](02-implementation-plan.md) §8). 잦은 알림은 무시를 학습시키므로 경고는 확인 기록이 빠진 영역에만 달고, 개입은 선택적으로 한다 (#12).

**하지 않는 주장 (#16).**
- repo-man은 이해를 **측정하고 강화한다**. 잃어버린 이해를 "회복시킨다"고 말하지 않는다. 6.5절의 직접 증거가 없기 때문이다.
- 기본은 자기 진단이다. 강제는 저장소 주인이 켜는 선택 기능이고, 켜더라도 기본은 경고로, 판정 기준은 점수가 아니라 퀴즈를 풀었는지로 두기를 권장한다(소유자 확인 전). 점수가 무언가를 예측하는지는 아직 증명되지 않았고(8장 1번), 점수를 통과 문턱으로 삼으면 요령으로 넘기려는 동기가 생긴다. 확인 기록은 개발자 자신의 컴퓨터에서 만들어지므로 위조할 수 있다. 이 장치는 부정행위를 막는 것이 아니라 스스로 정한 약속을 지키게 하는 것이다. 어떤 경우에도 인사 평가 지표가 아니다.
- "AI가 이해를 파괴한다"고 말하지 않는다. 우리가 말하는 것은 "사용 방식에 따라 이해가 갈리고, 그 차이는 측정하지 않으면 보이지 않는다"이다.
- repo-man이라는 이름과 신용점수, 연체, 압류 같은 은행 은유는 문제를 기억하기 쉽게 만드는 표현이다. 제품의 명령과 화면은 이해도 점수, 미확인 영역, 리포트 같은 쉬운 이름을 쓴다. 은유는 이해가 화폐처럼 정확히 셀 수 있는 양이라는 뜻이 아니다.

---

## 8. 우리가 직접 확인할 것

위 가설은 repo-man 스스로 검증해야 한다. 아래 항목을 프로젝트의 평가(evals) 과제로 삼고, 결과가 나쁘게 나와도 공개한다. 각 항목이 4주 MVP 안인지 이후 과제인지는 [`02-implementation-plan.md`](02-implementation-plan.md) §7·§8 기준으로 괄호 안에 적었다.

1. **점수가 무언가를 예측하는가.** 이해도 점수가 높은 모듈에서 실제로 변경 과제를 더 빨리, 더 정확히 해내는지, 주입한 버그를 더 잘 찾는지 확인한다. 예측력이 없다면 점수는 장식이다. (이후 과제: 예측 타당도 실험)
2. **문항이 이해를 재는가.** 코드를 보지 않은 기준선, 저장소 메인테이너와 처음 보는 사람의 점수 차이로 문항의 타당성을 검사한다. (코드 없는 기준선은 MVP, 메인테이너 대 처음 보는 사람 비교는 이후 과제)
3. **정답과 채점이 맞는가.** LLM이 만든 문항의 정답 정확도와, LLM 채점과 사람 채점의 일치도를 잰다. 두 선행 연구(Balepur 외, Vibe-GUIDE)가 모두 이를 한계로 적었다. (MVP. 채점 일치도는 3주차에 시간이 남을 때)
4. **조작에 버티는가.** 저장소 안의 주석이나 문서에 심어진 지시(prompt injection)가 문항 생성과 채점을 오염시키지 않는지 확인한다. (MVP)
5. **반복 퀴즈가 효과가 있는가.** 같은 사람이 재출제 후 점수가 오르는지, 그 상승이 문항 암기가 아니라 처음 보는 문항으로도 이어지는지 본다. 이것이 6.5절의 공백에 대해 repo-man이 낼 수 있는 가장 작은 증거다. (이후 과제. 4주차 자기 적용에서는 점수 변화 기록까지만)
6. **자기 자신에게 적용한다.** repo-man은 대부분 AI 에이전트와 함께 만든다. 완성 후 repo-man을 repo-man 저장소에 돌려 나온 결과를 그대로 공개한다. (MVP 4주차)

소규모 개인 프로젝트이므로 위 검증도 표본이 작을 것이다. 그 한계는 결과와 함께 적는다.

빚은 보이지 않을 때 가장 빨리 불어난다. 이름이 말하듯, repo-man은 압류 딱지가 붙기 전에 장부부터 펼쳐 보자는 도구다.

---

## 9. 참고문헌

본문에서 인용한 출처만 적는다.

**개념·에세이**
- Cunningham, W. (1992). The WyCash Portfolio Management System. OOPSLA'92. https://c2.com/doc/oopsla92.html ✅
- Naur, P. (1985). Programming as Theory Building. 원문 사본: https://gist.github.com/dpritchett/fd7115b6f556e40103ef ✅
- Gorman, J. (2025-09-30). Comprehension Debt: The Ticking Time Bomb of LLM-Generated Code. https://codemanship.wordpress.com/2025/09/30/comprehension-debt-the-ticking-time-bomb-of-llm-generated-code/ ✅
- Storey, M.-A. (2026-02-09). How Generative and Agentic AI Shift Concern from Technical Debt to Cognitive Debt. https://margaretstorey.com/blog/2026/02/09/cognitive-debt/ ✅
- Storey, M.-A. (2026). From Technical Debt to Cognitive and Intent Debt. arXiv 2603.22106. https://arxiv.org/abs/2603.22106 ✅
- Osmani, A. (2026-03-14). Comprehension Debt. https://addyosmani.com/blog/comprehension-debt/ ✅
- Osmani, A. (2026-06-05). Intent Debt. https://addyosmani.com/blog/intent-debt/ ✅
- Alderson, M. (2026-08-31). Codebase cognitive debt quizzes. https://martinalderson.com/posts/codebase-cognitive-debt-quizzes/ ✅
- Yang, E. (ezyang) (2026-03-18). Read less, steer more. https://blog.ezyang.com/2026/03/read-less-steer-more/ ✅

**실증 연구**
- Shen, J. H. & Tamkin, A. (2026). How AI Impacts Skill Formation. arXiv 2601.20245 (v3, 2026-11-23). https://arxiv.org/abs/2601.20245 , https://arxiv.org/html/2601.20245v3 ✅ / Anthropic 블로그 https://www.anthropic.com/research/AI-assistance-coding-skills ✅
- Balepur, N. 외 (2026). (Im)Paired Programming. arXiv 2607.26375. https://arxiv.org/abs/2607.26375 ✅
- Oertel, J., Klünder, J., Hebig, R. (2026). The Comprehension Gap in LLM-Assisted Software Development. arXiv 2611.24216. https://arxiv.org/abs/2611.24216 ✅
- Chou, C. 외 (2026). Vibe-GUIDE. arXiv 2609.23859. https://arxiv.org/abs/2609.23859 ✅
- METR (2025-07-10). Early-2025 AI on Experienced OS Developer Productivity. https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/ ✅
- METR (2026-02-24). We are Changing our Developer Productivity Experiment Design. https://metr.substack.com/p/2026-02-24-uplift-update ✅
- Ahmad, M. O. (2026). Comprehension Debt in GenAI-Assisted Software Engineering Projects. EASE 2026, arXiv 2604.13277. https://arxiv.org/abs/2604.13277 ✅
- Tavantzis, T. 외 (2026). Cognitive Debt in the GenAI Era. arXiv 2610.37888. https://arxiv.org/abs/2610.37888 ✅
- Cury, O. & Avelino, G. (2025). The Impact of Generative AI on Code Expertise Models. arXiv 2507.08160. https://arxiv.org/abs/2507.08160 ✅
- Wheeler, B. (2026). The Substrate Collapse. arXiv 2606.20882. https://arxiv.org/abs/2606.20882 ✅
- Prather, J. 외 (2024). The Widening Gap. ICER 2024, arXiv 2405.17739. https://arxiv.org/abs/2405.17739 ✅
- Lee, H.-P. 외 (2025). The Impact of Generative AI on Critical Thinking. CHI'25. https://www.microsoft.com/en-us/research/publication/the-impact-of-generative-ai-on-critical-thinking-self-reported-reductions-in-cognitive-effort-and-confidence-effects-from-a-survey-of-knowledge-workers/ ✅
- Kazemitabaar, M. 외 (2023). Studying the effect of AI Code Generators on Supporting Novice Learners. CHI 2023, arXiv 2302.07427. https://arxiv.org/abs/2302.07427 ✅
- Bastani, H. 외 (2025). Generative AI without guardrails can harm learning. PNAS. 요약: https://knowledge.wharton.upenn.edu/article/without-guardrails-generative-ai-can-harm-education 🔶

**측정·학습과학**
- Wyrich, M. (2023). Source Code Comprehension: A Contemporary Definition and Conceptual Model. arXiv 2310.11301. https://arxiv.org/abs/2310.11301 ✅
- Lehtinen, T. 외 (2021). Students Struggle to Explain Their Own Program Code. ITiCSE 2021. https://arxiv.org/abs/2104.06710 ✅
- Lehtinen, T. 외 (2023). Automated Questions About Learners' Own Code Help to Detect Fragile Knowledge. ITiCSE 2023. https://arxiv.org/abs/2306.16267 ✅
- Dunlosky, J. 외 (2013). Improving Students' Learning With Effective Learning Techniques. PSPI 14(1). https://www.psychologicalscience.org/journals/pspi/1529100612453266/ 🔶
- Rozenblit, L. & Keil, F. (2002). The misunderstood limits of folk science. Cognitive Science 26(5). https://pmc.ncbi.nlm.nih.gov/articles/PMC3062901 🔶

**업계 조사·기업 발표**
- Google (2026-04-22). Cloud Next '26. https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/ ✅
- GitHub (2026-10-28). Octoverse 2026. https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/ ✅
- Stack Overflow (2026-10-06). 2026 Developer Survey 보도자료. https://stackoverflow.co/company/press/archive/stack-overflow-annual-developer-survey-ai-trust-conditional ✅
- Google Cloud (2025-09-24). Announcing the 2025 DORA Report. https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report ✅
- Faros AI (2026-04-27). AI is making engineers faster. So why does everything feel slower? https://www.faros.ai/blog/ai-engineers-faster-delivery-slower ✅💼
- CodeRabbit/LeadDev (2026-11-23). AI Code Review Report 2026 보도자료. https://www.coderabbit.ai/newsroom/coderabbit-survey-ai-code-faster-than-humans-can-validate ✅💼
- LeadDev. How do you trust AI code you didn't read (행사 페이지). https://leaddev.com/event/how-do-you-trust-ai-code-you-didnt-read 🔶
- Sonar (2026-01-08). State of Code Developer Survey 보도자료. https://www.sonarsource.com/company/press-releases/sonar-data-reveals-critical-verification-gap-in-ai-coding/ ✅💼

**사고·사건**
- Wiz (2026-02-02). Hacking Moltbook. https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys ✅
- The Register (2025-07-21). Replit/SaaStr. https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident ✅
- Tenable. CVE-2025-48757. https://www.tenable.com/cve/CVE-2025-48757 ✅
- Amazon (2026-02-20). Correcting the Financial Times report about AWS, Kiro, and AI. https://www.aboutamazon.com/news/aws/aws-service-outage-ai-bot-kiro ✅
- Amazon (2026-03-11). Correcting the Financial Times report about recent Amazon.com service incidents and AI. https://www.aboutamazon.com/news/company-news/amazon-outage-ai-financial-times-correction ✅

**오픈소스 정책**
- Kubernetes (2026-06-26). Open source maintainership in the age of AI. https://kubernetes.io/blog/2026/06/26/open-source-maintainership-in-the-age-of-ai/ ✅
- Ghostty. AI_POLICY.md. https://raw.githubusercontent.com/ghostty-org/ghostty/main/AI_POLICY.md ✅
- Linux kernel. AI Coding Assistants. https://docs.kernel.org/next/process/coding-assistants.html ✅
- Stenberg, D. (2026-01-26). The end of the curl bug bounty. https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/ ✅

**국내**
- 벤처스퀘어 (2026-10-02). 크몽 바이브코딩 후속 개발 의뢰 증가. https://www.venturesquare.net/1117623/ 🔶
- 이투데이 (2026-08-18). 한국은행 BOK 이슈노트 보도. https://etoday.co.kr/news/view/2615429 🔶
- 디지털투데이 (2026-10-13). [국감2026] 바이브코딩 보안 지적. https://www.digitaltoday.co.kr/news/articleView.html?idxno=706873 ✅

---

[^gorman]: Gorman이 "출력 속도가 오르면 제약 요인이 코드 작성에서 이해로 옮겨간다"고 말했다는 인용이 돌지만, 원문에는 그런 문장이 없고 Ahmad(2026)의 의역이다. 이 문서는 Gorman의 원문 표현만 쓴다.
[^anthropic]: 이 수치는 2026-11-23에 공개된 논문 v3 기준이다(4.15/27 = 15.4%). 논문 v1·v2와 Anthropic 블로그는 같은 차이를 "17%"로 적었고, 블로그는 평균 점수를 50% 대 67%로 제시한다. v3는 수치 오류 수정을 사유로 밝혔다.
[^leaddev]: 보도자료는 같은 결과를 "10명 중 7명은 완전히 이해하지 못한다"로 표현했다. 이 70%에는 "대체로 이해한다" 같은 응답도 포함된 것으로 보여, "이해하지 못한다"로 줄이면 과장이 된다. 문항 원문과 응답 척도는 공개되지 않았다.
