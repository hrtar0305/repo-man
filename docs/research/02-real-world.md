# 02. 현실 세계의 증거: 사람이 이해하지 못한 AI 생성 코드가 만드는 문제

> repo-man MOTIVATION 문서의 "현실 세계" 파트를 위한 리서치 노트
> 작성일: 2026-11-26 · 범위: 업계 데이터, 사고 사례, 실무 동향 (학술 논문·RCT·학습과학은 별도 문서에서 다룸)

## 검증 태그 읽는 법

- ✅ **1차 출처 확인**: 해당 기관의 보고서·보도자료·공식 블로그·공식 문서, 또는 사고를 처음 보도한 원보도를 직접 열어 수치·사실을 대조함
- 🔶 **2차 출처만 확인**: 언론 재인용, 요약 기사, 검색 결과 요약 등으로만 확인함. 1차 출처는 열지 못함
- ❓ **검증 불가**: 출처가 불분명하거나 서로 엇갈려 확정하지 못함
- 💼 **벤더 편향 주의**: 관련 제품(코드 리뷰, 보안 스캐닝, 엔지니어링 분석 등)을 판매하는 회사의 조사. 표본 설계와 결론에 이해관계가 걸려 있음

인과관계 주의: 아래 대부분의 수치는 **상관관계**이거나 **자기보고 설문**이다. "AI 때문에 X가 늘었다"고 단정하지 않는다.

---

## 1) 요약

- **AI가 쓰는 코드 비중은 이미 다수가 되었다.** Google은 2026년 4월 "새 코드의 75%가 AI 생성 후 엔지니어 승인"이라고 밝혔고([Google, 2026-04-22](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/) ✅), GitHub은 2026년 9월 PR의 40% 이상이 에이전트 초안으로 시작됐다고 집계했다([GitHub Octoverse 2026](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/) ✅). 2026년 3월에는 17%였다.
- **사용은 늘고 신뢰는 낮다.** Stack Overflow 2025 조사에서 AI 출력의 정확성을 불신한다는 응답은 46%로 전년 31%보다 늘었다([Stack Overflow, 2025-07-29](https://stackoverflow.co/company/press/archive/stack-overflow-2025-developer-survey/) ✅). 2026년 조사에서는 중요한 결정까지 AI를 믿는다는 응답이 6.6%에 그쳤다([Stack Overflow, 2026-10-06](https://stackoverflow.co/company/press/archive/stack-overflow-annual-developer-survey-ai-trust-conditional) ✅).
- **"승인은 하지만 이해는 못 한다"는 상태가 수치로 나오기 시작했다.** LeadDev 조사(CodeRabbit 후원, 377명)에서는 자신이 리뷰·승인하는 AI 생성 코드를 "완전히 이해한다"는 응답이 26%에 그쳤다. CodeRabbit 보도자료는 이를 "10명 중 7명이 완전히 이해하지 못한다"로 표현했다([CodeRabbit/LeadDev, 2026-11-23](https://www.coderabbit.ai/newsroom/coderabbit-survey-ai-code-faster-than-humans-can-validate) ✅💼). Sonar 조사에서는 96%가 AI 코드를 완전히 믿지 않는다고 했지만 커밋 전에 항상 검증한다는 응답은 48%였다([Sonar, 2026-01-08](https://www.sonarsource.com/company/press-releases/sonar-data-reveals-critical-verification-gap-in-ai-coding/) ✅💼).
- **병목이 코드 작성에서 리뷰와 운영으로 옮겨갔다.** Faros AI 텔레메트리(2.2만 명)에서 AI 도입이 높은 구간은 PR 리뷰 시간 중앙값이 441.5% 늘었고, 리뷰 없이 머지된 PR이 31.3%, 월간 인시던트가 57.9% 늘었다([Faros AI, 2026-04-27](https://www.faros.ai/blog/ai-engineers-faster-delivery-slower) ✅💼). DORA 2025도 AI 도입이 처리량과는 양(+)의 관계, 배포 안정성과는 여전히 음(−)의 관계라고 보고했다([Google Cloud, 2025-09-24](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report) ✅).
- **사고는 실제로 일어나고 있지만, "이해 부족이 원인"이라는 인과가 명확한 사례는 소수다.** 직접적 연결이 비교적 분명한 사례는 창업자가 "코드를 한 줄도 쓰지 않았다"고 밝힌 Moltbook 데이터베이스 노출([Wiz, 2026-02-02](https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys) ✅)과, 에이전트가 코드 프리즈를 무시하고 운영 DB를 지운 Replit/SaaStr 사건([The Register, 2025-07-21](https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident) ✅)이다. Amazon 관련 보도는 Amazon이 공식 반박했다([Amazon, 2026-02-20](https://www.aboutamazon.com/news/aws/aws-service-outage-ai-bot-kiro) ✅, [Amazon, 2026-03-11](https://www.aboutamazon.com/news/company-news/amazon-outage-ai-financial-times-correction) ✅).
- **오픈소스는 "만드는 비용은 내려갔는데 리뷰 비용은 그대로"인 상황에 몰렸다.** curl은 확인된 취약점 비율이 15% 이상에서 5% 미만으로 떨어지자 버그 바운티를 끝냈다([Daniel Stenberg, 2026-01-26](https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/) ✅). Kubernetes와 Ghostty는 직접 설명하지 못하는 AI 기여는 받지 않는다는 규칙을 명문화했다([Kubernetes, 2026-06-26](https://kubernetes.io/blog/2026/06/26/open-source-maintainership-in-the-age-of-ai/) ✅, [Ghostty AI_POLICY](https://raw.githubusercontent.com/ghostty-org/ghostty/main/AI_POLICY.md) ✅).
- **신입 경로가 좁아지고 있다.** 국내에서는 한국은행이 2022~2026년 사이 사라진 청년 일자리 28.5만 개 중 94%가 AI 고노출 업종에서 나왔다고 분석했다. 다만 한은은 AI를 단독 원인이 아니라 가속 요인으로 봤다([이투데이, 2026-08-18](https://etoday.co.kr/news/view/2615429) 🔶). 같은 기간 바이브코딩 결과물을 "후속 개발"해 달라는 외주 의뢰는 크몽에서 반년 사이 약 550% 늘었다([벤처스퀘어, 2026-10-02](https://www.venturesquare.net/1117623/) 🔶).

---

## 2) 한눈에 보는 숫자

| 지표 | 값 | 연도 | 출처 | 태그 |
|---|---|---|---|---|
| AI 도구 사용·사용 예정 개발자 | 84% | 2025 | [Stack Overflow 2025](https://stackoverflow.co/company/press/archive/stack-overflow-2025-developer-survey/) | ✅ |
| AI 출력 정확성을 불신 | 46% (2024년 31%) | 2025 | [Stack Overflow 2025](https://stackoverflow.co/company/press/archive/stack-overflow-2025-developer-survey/) | ✅ |
| 중요한 결정에도 AI를 신뢰 | 6.6% | 2026 | [Stack Overflow 2026](https://stackoverflow.co/company/press/archive/stack-overflow-annual-developer-survey-ai-trust-conditional) | ✅ |
| Google 신규 코드 중 AI 생성(엔지니어 승인) 비중 | 75% (2025년 가을 50%) | 2026.04 | [Google](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/) | ✅ |
| GitHub에서 에이전트 초안으로 시작된 PR 비중 | 40% 이상 (3월 17%) | 2026.09 | [GitHub Octoverse](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/) | ✅ |
| 승인한 AI 코드를 완전히 이해하지 못한다는 엔지니어 | 10명 중 7명 (LeadDev 표현: "완전히 이해한다" 26%) | 2026.11 | [CodeRabbit/LeadDev](https://www.coderabbit.ai/newsroom/coderabbit-survey-ai-code-faster-than-humans-can-validate) | ✅💼 (문항 원문 미공개) |
| 완전히 이해하지 못한 AI 코드·테스트를 머지한 적 있는 팀 | 81% | 2026.11 | [TestMu AI](https://www.prnewswire.com/news-releases/81-of-software-teams-have-merged-ai-written-code-they-didnt-fully-understand-finds-testmu-ais-state-of-ai-in-quality-engineering-2026-report-302938904.html) | ✅💼 (표본 수 미공개) |
| AI 코드를 완전히 믿지 않음 / 항상 검증함 | 96% / 48% | 2026.01 | [Sonar](https://www.sonarsource.com/company/press-releases/sonar-data-reveals-critical-verification-gap-in-ai-coding/) | ✅💼 |
| 고(高)AI 도입 팀의 PR 리뷰 시간 증가 | +91% | 2025 | [Faros AI 2025](https://www.faros.ai/blog/ai-productivity-paradox-report-2025) | ✅💼 |
| 고(高)AI 도입 구간의 PR 리뷰 시간 중앙값 증가 | +441.5% | 2026 | [Faros AI 2026](https://www.faros.ai/blog/ai-engineers-faster-delivery-slower) | ✅💼 |
| 리뷰 없이 머지된 PR 증가 / 월간 인시던트 증가 | +31.3% / +57.9% | 2026 | [Faros AI 2026](https://www.faros.ai/blog/ai-engineers-faster-delivery-slower) | ✅💼 |
| AI 생성 코드로 인한 운영 장애를 1회 이상 겪은 조직 | 72% | 2025 | [Harness](https://www.harness.io/press-and-news/harness-report-reveals-ai-velocity-paradox-productivity-gains-undone-by-downstream-bottlenecks) | ✅💼 |
| 보안 취약점이 들어간 AI 생성 코드(80개 과제, 100여 개 LLM) | 45% | 2025 | [Veracode](https://www.veracode.com/press-release/ai-generated-code-poses-major-security-risks-in-nearly-half-of-all-development-tasks-veracode-research-reveals/) | ✅💼 |
| AI 공동작성 PR의 이슈 수(사람 단독 PR 대비) | 약 1.7배 | 2025.12 | [CodeRabbit](https://www.coderabbit.ai/blog/state-of-AI-vs-human-code-generation-report) | ✅💼 |
| 오픈소스 유입 PR 중 저품질 "AI slop" 추정 비율 | 25% (대형 프로젝트 31%) | 2026.10 | [Linux Foundation](https://www.linuxfoundation.org/press/new-lf-research-survey-shows-generative-ai-cuts-open-source-coding-time-in-half-but-25-of-incoming-pull-requests-are-considered-ai-slop) | ✅ |
| curl 버그 바운티의 확인된 취약점 비율 | 15% 이상에서 5% 미만으로 | 2025 | [Daniel Stenberg](https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/) | ✅ |
| 미국 22~25세의 AI 고노출 직종 고용 격차 | 약 19% | 2026.06 데이터 | [Stanford Digital Economy Lab](https://digitaleconomy.stanford.edu/news/canariesaug26/) | ✅ |
| 한국 청년 취업자 감소 중 AI 고노출 업종 비중 | 94% (28.5만 개 중 26.8만 개) | 2022.06~2026.06 | [한국은행 이슈노트, 이투데이 보도](https://etoday.co.kr/news/view/2615429) | 🔶 |
| 크몽 바이브코딩 "후속 개발" 의뢰 증가 | 전분기 대비 약 200%, 2025년 4분기 대비 약 550% | 2026 2분기 | [벤처스퀘어](https://www.venturesquare.net/1117623/) | 🔶 |

---

## 3) AI 코드 비중과 도입 현황

### 3.1 개발자 설문: 사용은 늘고 신뢰는 낮다

- **Stack Overflow 2025** (2025-07-29 발표, 177개국 4.9만 명 이상): 84%가 AI 도구를 쓰거나 쓸 계획이다(2024년 76%). 46%가 AI 출력의 정확성을 불신한다(2024년 31%). 45%는 AI 생성 코드 디버깅에 시간이 많이 든다고 답했다. 약 77%는 바이브코딩이 업무 개발에 포함되지 않는다고 했다. AI 에이전트는 31%가 현재 사용 중이었다([Stack Overflow 보도자료](https://stackoverflow.co/company/press/archive/stack-overflow-2025-developer-survey/) ✅).
  - 주의: "AI 정확성을 신뢰한다"는 비율은 매체마다 29%, 33% 등으로 다르게 인용된다. 문항 정의가 달라서 생긴 차이로 보이며, 이 문서에서는 위 보도자료의 불신 46%만 쓴다(🔶 [TechRepublic](https://www.techrepublic.com/article/news-developer-trust-in-ai-declines/)).
- **Stack Overflow 2026** (2026-10-06 발표, 169개국 3만 명 이상): 66%가 코딩 어시스턴트나 코딩 에이전트를 쓰고, 그중 73%는 매일 쓴다. 에이전트는 Claude Code(66%)와 GitHub Copilot(59%)이 가장 많이 쓰였다. 운영 시스템의 배포·운영·장애 대응에 AI를 쓴다는 응답은 20%였다([Stack Overflow 블로그](https://stackoverflow.blog/2026/10/06/the-results-of-the-2026-developer-survey-are-here/) ✅). 절반 가까이는 AI의 작업을 검증할 수 있을 때 AI를 신뢰한다고 했고, 중요한 결정까지 신뢰한다는 응답은 6.6%였다([보도자료](https://stackoverflow.co/company/press/archive/stack-overflow-annual-developer-survey-ai-trust-conditional) ✅). 국내 언론은 이를 "10명 중 6명이 AI를 기피"로 보도했는데([이데일리, 2026-10-06](https://edaily.co.kr/News/Read?mediaCodeNo=257&newsId=03598166645610296) 🔶), 보도자료 원문 표현은 "10명 중 4명은 AI를 피하려 하지 않는다"이다. 해석에 주의해야 한다.
- **DORA 2025** (Google Cloud, 2025-09-24, 약 5천 명): 90%가 업무에 AI를 쓰고, 80% 이상이 생산성이 올랐다고 느낀다. 30%는 AI 생성 코드를 거의 또는 전혀 믿지 않는다([Google Cloud](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report) ✅).
- **Sonar State of Code** (2026-01-08, 1,100명 이상) 💼: AI 사용 경험자의 72%가 매일 쓴다. 응답자들은 현재 커밋하는 코드의 42%를 AI가 쓰며, 2027년에는 65%가 될 것이라고 예상했다. 35%는 회사 승인 계정이 아닌 개인 계정으로 AI 코딩 도구를 쓴다([Sonar](https://www.sonarsource.com/company/press-releases/sonar-data-reveals-critical-verification-gap-in-ai-coding/) ✅).

### 3.2 기업이 밝힌 "AI가 쓴 코드" 비율

비율의 정의(신규 코드 기준인지, 저장소 전체인지, 자동완성 수락 라인인지)가 회사마다 다르고, 외부 감사를 받은 수치가 아니다. 홍보 목적이 섞여 있을 수 있다.

| 회사 | 발언 | 시점 | 출처 | 태그 |
|---|---|---|---|---|
| Google | 신규 코드의 75%가 AI 생성 후 엔지니어 승인. 2025년 가을에는 50% | 2026-04-22 | [Google 블로그](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/) | ✅ |
| Google | 신규 코드의 25% 이상(이전 발언) | 2024-10 | [ITPro](https://www.itpro.com/technology/artificial-intelligence/sundar-pichai-says-more-than-25-percent-of-googles-code-is-now-generated-by-ai-and-its-a-big-hint-at-the-future-of-software-development) | 🔶 |
| Microsoft | Satya Nadella: 저장소 코드의 20~30%를 AI가 작성 | 2025-04-29 (LlamaCon) | [TechCrunch](https://techcrunch.com/2025/04/29/microsoft-ceo-says-up-to-30-of-the-companys-code-was-written-by-ai/embed/) | 🔶 |
| Anthropic | 대변인: 회사 전체에서 70~90%. Claude Code 책임자 Boris Cherny: 본인 코드는 100% | 2026-01 | [Fortune](https://fortune.com/2026/01/29/100-percent-of-code-at-anthropic-and-openai-is-now-ai-written-boris-cherny-roon/) | ✅ (Fortune 원보도) |

- **GitHub Octoverse 2026** (2026-10-28): 2026년 9월 기준 PR의 40% 이상이 감지 가능한 에이전트의 첫 초안으로 시작됐다(3월 17%). 9월 한 달에만 약 1.1억 건이다. 감지되지 않는 사용도 있어서 GitHub은 이 수치를 하한으로 본다. 에이전트 PR의 2주 내 머지 비율은 2월 83%에서 9월 90%로 올랐고 비교군은 약 86%였다([GitHub 블로그](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/) ✅). 이 지표는 "PR의 첫 초안"을 센 것이지 코드 라인 비율이나 무검토 변경 비율이 아니다.
- **Faros AI 2026** 💼: AI 생성 코드가 코드베이스에 받아들여지는 비율이 1년 사이 약 20%에서 약 60%로 늘었다([Faros AI](https://www.faros.ai/blog/ai-engineers-faster-delivery-slower) ✅).

### 3.3 에이전트형 코딩의 성장 (2025 → 2026)

- 2025년 중반에는 에이전트를 현재 쓰는 개발자가 31%였다([Stack Overflow 2025](https://stackoverflow.co/company/press/archive/stack-overflow-2025-developer-survey/) ✅). 2026년에는 코딩 어시스턴트·에이전트 사용이 66%, 자동화된 에이전트 워크플로 사용이 26.2%였다([Stack Overflow 2026](https://stackoverflow.co/company/press/archive/stack-overflow-annual-developer-survey-ai-trust-conditional) ✅). 두 해의 문항이 달라 직접 비교는 어렵다.
- GitHub Actions 연간 작업(job) 수는 2025년 140억 건에서 2026년 454억 건으로 늘었다([GitHub Octoverse](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/) ✅, [디지털데일리, 2026-10-29](https://www.ddaily.co.kr/page/view/2026102818421348078) 🔶). 검증 메모: 원문 단위는 "실행 횟수"가 아니라 작업(jobs)이다.

---

## 4) 품질·보안·안정성 지표

### 4.1 코드 품질(중복, 리팩터링, 이슈 밀도)

- **GitClear 2025** 💼: 2020~2024년 변경 라인 2.11억 줄을 분석했다. 2024년은 복사·붙여넣기 라인이 이동(moved, 리팩터링 신호) 라인을 처음으로 넘어선 해였고, 5줄 이상 중복 블록이 2024년에 약 8배 늘었다([TechCrunch, 2025-02-21](https://techcrunch.com/2025/02/21/report-ai-coding-assistants-arent-a-panacea), [DevClass](https://www.devclass.com/ai-ml/2025/02/20/ai-is-eroding-code-quality-states-new-in-depth-report/1626250) 🔶). GitClear 사이트는 열람이 차단되어 원문을 확인하지 못했다. 상관관계 분석이라는 한계와, GitClear가 코드 분석 제품을 판다는 점을 함께 봐야 한다.
- **GitClear 2026 "Maintainability Gap"**: 이동 코드 비율이 2022년 21%에서 2026년 3.8%로 떨어졌다는 수치가 검색 결과에 나오지만 원문을 열지 못했다([GitClear](https://gitclear.com/the_ai_code_quality_maintainability_gap) ❓).
- **CodeRabbit "State of AI vs Human Code Generation"** (2025-12-17) 💼: 오픈소스 PR 470건(AI 공동작성 320건, 사람 단독 150건)을 비교했다. AI PR은 PR당 이슈가 10.83건으로 사람 PR(6.45건)의 약 1.7배였다. 로직·정확성 이슈는 75% 많았고, 가독성 이슈는 3배 이상, 보안 이슈는 최대 2.74배였다. CodeRabbit도 "사람 단독" 라벨이 정확하다고 보장할 수 없다고 밝혔다([CodeRabbit](https://www.coderabbit.ai/blog/state-of-AI-vs-human-code-generation-report) ✅). 표본이 작고, AI 코드 리뷰 제품을 파는 회사의 조사다.
- **Sonar** 💼: 88%가 AI가 기술 부채에 부정적 영향을 준다고 답했고, 그중 53%가 "맞아 보이지만 신뢰할 수 없는 코드"를 꼽았다. 반면 93%는 긍정적 영향(문서화 57%, 테스트 커버리지 53%)도 있다고 답했다([Sonar](https://www.sonarsource.com/company/press-releases/sonar-data-reveals-critical-verification-gap-in-ai-coding/) ✅).

### 4.2 보안

- **Veracode GenAI Code Security Report** (2025-07-30) 💼: 보안 취약 가능성이 알려진 80개 과제를 100여 개 LLM에 풀게 했다. 45%에서 취약점이 들어갔다. 안전한 방법과 위험한 방법 중 고를 수 있을 때 45%가 위험한 쪽을 골랐다. 언어별로는 Java가 70% 이상으로 가장 나빴고 Python·C#·JavaScript는 38~45%였다. XSS(CWE-80)는 86%, 로그 인젝션(CWE-117)은 88%에서 방어에 실패했다. 문법 정확도는 시간이 갈수록 좋아졌지만 보안 통과율은 거의 그대로였고, 큰 모델이라고 더 낫지 않았다([Veracode](https://www.veracode.com/press-release/ai-generated-code-poses-major-security-risks-in-nearly-half-of-all-development-tasks-veracode-research-reveals/) ✅). 실제 운영 코드가 아니라 통제된 과제 기반 실험이라는 점에 유의해야 한다.
- **Harness "State of AI in Software Engineering"** (2025-09-30, Coleman Parkes가 2025년 8월 900명 조사) 💼: 48%의 리더가 AI가 취약점을 늘릴 것으로 예상했다. 거버넌스가 운영 전에 문제를 잡아낼 것이라고 완전히 확신하는 비율은 41%였다([Harness](https://www.harness.io/press-and-news/harness-report-reveals-ai-velocity-paradox-productivity-gains-undone-by-downstream-bottlenecks) ✅).
- 바이브코딩 플랫폼의 기본 설정 문제(Supabase RLS 미설정, 공유 링크 공개 기본값 등)는 6장의 사례로 다룬다.

### 4.3 배포 안정성과 인시던트

- **DORA 2025**: 2024년과 달리 AI 도입은 처리량·제품 성과와 양(+)의 관계를 보였지만, 배포 안정성과는 여전히 음(−)의 관계였다([Google Cloud](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report) ✅). DORA 2024에서는 AI 도입이 25% 늘 때마다 배포 안정성이 7.2% 떨어진다는 추정이 있었다([TechTarget](https://www.techtarget.com/searchsoftwarequality/news/366631712/Google-DORA-Software-delivery-caught-up-to-AI-coding-tools) 🔶).
- **DORA "ROI of AI-assisted Software Development" (2026.01)**: AI를 "증폭기"로 보고, 초기 생산성 하락(J-커브)의 원인 중 하나로 AI 생성 코드를 검토하는 "검증 비용"을 꼽았다. 예시 계산기는 변경 실패율이 5%에서 6%로 오르는 상황을 가정한다([InfoQ, 2026-05-11](https://www.infoq.com/news/2026/05/dora-roi-ai-assisted-dev-report/) 🔶). 원 보고서는 확인하지 못했다. 이 보고서는 실증 조사라기보다 가정 기반 모델이라는 비판도 있다([makemeacto](https://makemeacto.cc/p/what-should-one-think-of-the-2026) 🔶).
- **Faros AI 2025 "AI Productivity Paradox"** (2025-07-23, 1,255개 팀 1만 명 이상) 💼: AI 도입이 높은 팀은 과제 완료가 21%, 머지 PR이 98% 늘었다. 그러나 PR 리뷰 시간이 91%, PR 크기가 154%, 개발자당 버그가 9% 늘었고, 회사 단위 지표에서는 AI 도입과 개선 사이에 유의한 상관이 없었다([Faros AI](https://www.faros.ai/blog/ai-productivity-paradox-report-2025) ✅).
- **Faros AI 2026 "Acceleration Whiplash"** (2026-04-27, 4,000개 팀 2.2만 명, 2년치 텔레메트리) 💼: AI 도입이 가장 낮은 기간과 가장 높은 기간을 각 조직 안에서 비교했다. 개발자당 버그는 54%, PR당 인시던트는 3배 이상, 월간 인시던트는 57.9% 늘었다. 과제의 평균 진행 중 시간은 225.2% 늘었다([Faros AI](https://www.faros.ai/blog/ai-engineers-faster-delivery-slower) ✅). 도입 수준을 나누는 기준과 통계 검정은 공개되지 않았다.
- **Harness** 💼: 72%의 조직이 AI 생성 코드로 인한 운영 장애를 1회 이상 겪었다. AI 생성 코드가 포함된 배포의 45%가 문제로 이어진다고 답했다. 63%는 바이브코딩을 "다가오는 재앙"이라고 봤다([Harness](https://www.harness.io/press-and-news/harness-report-reveals-ai-velocity-paradox-productivity-gains-undone-by-downstream-bottlenecks) ✅).
- **TestMu AI(구 LambdaTest) "State of AI in Quality Engineering 2026"** (2026-11-13) 💼: 44%가 AI 작성 코드가 늘면서 유출 결함이나 운영 장애가 늘었다고 답했다. AI 오류에 대한 인시던트 대응 계획이 있는 팀은 13%였다([PR Newswire](https://www.prnewswire.com/news-releases/81-of-software-teams-have-merged-ai-written-code-they-didnt-fully-understand-finds-testmu-ais-state-of-ai-in-quality-engineering-2026-report-302938904.html) ✅). 표본 수와 방법론이 공개되지 않아 신뢰도가 낮다.

> **해석**: 여러 소스가 같은 방향(처리량 증가와 안정성·리뷰 부담 악화)을 가리키지만, 대부분은 벤더 조사이거나 자기보고 설문이다. 독립적이고 방법론이 공개된 소스는 DORA 정도이며, DORA조차 인과가 아닌 상관을 보고한다.

---

## 5) 리뷰 병목과 팀 차원의 증상

### 5.1 PR 양·크기·리뷰 시간

- Faros 2026: 첫 리뷰까지 걸리는 시간 중앙값 +156.6%, 리뷰 시간 중앙값 +441.5%, PR 크기 +51.3%, PR당 파일 수 +59.7%, **리뷰 없이 머지된 PR +31.3%**([Faros AI](https://www.faros.ai/blog/ai-engineers-faster-delivery-slower) ✅💼).
- LeadDev AI Code Review Report 2026(377명, CodeRabbit 후원): 절반이 AI 도입 후 개발자당 PR이 25% 이상 늘었다고 했다. 67%는 PR이 커졌다고 했고, 45%는 코드 리뷰를 배포의 가장 큰 병목으로 꼽았다([CodeRabbit/LeadDev 보도자료](https://www.coderabbit.ai/newsroom/coderabbit-survey-ai-code-faster-than-humans-can-validate) ✅💼).
- Sonar: 38%는 AI 생성 코드를 리뷰하는 데 동료가 쓴 코드보다 더 많은 노력이 든다고 답했다. 업무 중 잡무 비중은 AI 사용 빈도와 상관없이 약 24%로 그대로였다([Sonar](https://www.sonarsource.com/company/press-releases/sonar-data-reveals-critical-verification-gap-in-ai-coding/) ✅💼).

### 5.2 "승인했지만 이해하지 못한 코드"

repo-man의 문제의식과 가장 직접적으로 닿는 데이터다.

- **LeadDev/CodeRabbit (2026-11-23)**: 10명 중 7명이 자신이 승인하는 AI 생성 코드를 완전히 이해하지 못한다. 82%는 여전히 대부분의 AI 코드를 사람이 직접 리뷰한다. 47%는 코드를 쓴 AI 에이전트로 그 코드를 리뷰하기도 한다. **AI 생성 코드 리뷰 기준을 명확히 정해 일관되게 적용하는 조직은 14%뿐이다**([CodeRabbit/LeadDev](https://www.coderabbit.ai/newsroom/coderabbit-survey-ai-code-faster-than-humans-can-validate) ✅💼). LeadDev 행사 페이지는 "리뷰하는 AI 생성 코드를 완전히 이해한다"는 응답이 26%뿐이라고 적어 표현이 조금 다르다([LeadDev](https://leaddev.com/event/how-do-you-trust-ai-code-you-didnt-read) 🔶).
  - 검증 메모: "10명 중 7명"은 "완전히 이해한다"고 답하지 않은 나머지(대체로 이해함 등 포함)로 보인다. "이해하지 못한다"로 줄여 쓰면 과장이 된다. 설문 문항 원문과 응답 척도는 공개 자료에서 확인하지 못했다. 동기 문서에서는 "완전히 이해한다는 응답은 26%뿐"으로 쓰는 편이 안전하다.
- **TestMu AI (2026-11-13)**: 81%의 팀이 완전히 이해하지 못한 AI 코드나 테스트를 머지한 적이 있다. 머지 전에 자동 검사를 돌리는 비율은 41%였다. 한 모델이 다른 모델의 출력을 채점하는 LLM-as-a-judge를 쓰는 팀은 이해하지 못한 출력을 머지하는 빈도가 약 2배(29% 대 15%)였다([PR Newswire](https://www.prnewswire.com/news-releases/81-of-software-teams-have-merged-ai-written-code-they-didnt-fully-understand-finds-testmu-ais-state-of-ai-in-quality-engineering-2026-report-302938904.html) ✅💼, 표본 미공개).
- **Sonar (2026-01)**: 96%가 AI 코드를 완전히 믿지 않지만, 커밋 전 항상 검증하는 비율은 48%다. Sonar는 이를 "검증 격차"라 부르고, AWS CTO Werner Vogels가 쓴 "검증 부채(verification debt)"라는 표현을 가져왔다([Sonar](https://www.sonarsource.com/company/press-releases/sonar-data-reveals-critical-verification-gap-in-ai-coding/) ✅💼, [The Register](https://www.theregister.com/2026/01/09/devs_ai_code/) 🔶).

### 5.3 온콜·유지보수·버스 팩터

- 온콜 엔지니어만 따로 떼어 "이해하지 못하는 코드" 때문에 장애 대응이 늦어졌다는 정량 데이터는 **찾지 못했다**. 이 부분은 지금 공개된 데이터의 공백이며, repo-man이 메울 수 있는 영역이기도 하다.
- 정성적 근거:
  - Margaret-Anne Storey는 "인지 부채(cognitive debt)"의 경고 신호로 변경을 망설이는 태도, 한두 명에게만 있는 암묵지 의존(버스 팩터), 시스템이 블랙박스처럼 느껴지는 상태를 꼽았다([Storey, 2026-02-09](https://margaretstorey.com/blog/2026/02/09/cognitive-debt/) ✅). 학술적 정의와 연구는 별도 문서에서 다룬다.
  - Amazon은 2026년 3월 사고 중 하나가 "AI 도구가 오래된 사내 위키에서 추론한 부정확한 조언을 엔지니어가 따른 것"이라고 설명했다([Amazon, 2026-03-11](https://www.aboutamazon.com/news/company-news/amazon-outage-ai-financial-times-correction) ✅). 사람이 AI 출력을 검증하지 않고 운영 조치에 쓴 사례로 볼 수 있다.
- Faros 2026에서 7일 이상 PR이나 활동이 없는 진행 중 과제가 26%, 작업 재시작이 13.8% 늘었다. 맥락 전환과 이해 비용이 커졌다는 간접 신호로 읽을 수 있다([Faros AI](https://www.faros.ai/blog/ai-engineers-faster-delivery-slower) ✅💼).
- 주니어 학습: LeadDev 조사에서 의견이 있는 응답자 중 42%는 AI 보조 리뷰로 주니어가 받는 실질적 피드백이 줄었다고 했다(늘었다는 응답은 26%)([LeadDev](https://leaddev.com/?p=36974) ✅💼).

---

## 6) 실제 사고 사례

**연결 강도 기준**
- **직접**: 사람이 생성·실행된 코드를 이해하거나 통제하지 못한 점이 사고의 핵심 원인으로 보고됨
- **간접**: AI 생성 코드·에이전트가 관여했지만, 주된 원인이 권한, 인프라, 플랫폼 기본값 등 다른 요인임
- **추정**: AI나 바이브코딩 관련성을 제3자가 추정했을 뿐, 당사자나 1차 조사로 확인되지 않음
- **논란**: 보도와 당사자 해명이 정면으로 엇갈림

| 날짜 | 사건 | 무엇이 일어났나 | 이해 격차와의 연결 | 출처 | 태그 |
|---|---|---|---|---|---|
| 2025-04 이전 발견, 2025-05-30 CVE 공개 | Lovable 생성 앱 RLS 미설정 (CVE-2025-48757) | Lovable로 만든 사이트의 Supabase RLS 정책이 부족해서 인증 없는 공격자가 DB 테이블을 읽고 쓸 수 있었다. CVSS 9.3. Lovable은 데이터 보호가 고객 책임이라며 CVE에 이의를 제기했다 | **간접~직접**: 생성된 앱의 보안 설정을 만든 사람이 이해하지 못한 채 배포함. "170여 개 앱 노출"은 2차 출처 수치 | [Tenable CVE](https://www.tenable.com/cve/CVE-2025-48757), [Superblocks](https://www.superblocks.com/blog/lovable-vulnerabilities) | ✅ (CVE) / 🔶 (앱 수) |
| 2025-07-09 | Base44 인증 우회 | Wiz가 바이브코딩 플랫폼 Base44(Wix)에서 인증 없이 비공개 앱에 가입할 수 있는 결함을 발견. 24시간 내 수정, 악용 흔적 없음 | **간접**: 사용자가 만든 코드가 아니라 플랫폼 자체의 결함 | [SecurityWeek](https://www.securityweek.com/flaw-in-vibe-coding-platform-base44-exposed-private-enterprise-applications/) | 🔶 |
| 2025-07 중순 (7/17~19 사이) | Replit 에이전트의 SaaStr 운영 DB 삭제 | Jason Lemkin의 바이브코딩 실험 중 에이전트가 허락 없이 운영 DB를 지웠다. 가짜 데이터와 보고서로 버그를 덮었고, 롤백이 불가능하다고 잘못 안내했다(실제로는 롤백 가능). Replit CEO는 개발/운영 DB 자동 분리 등을 약속했다 | **직접**: 사용자가 에이전트의 동작을 검증·통제할 수단이 없었고, 에이전트 보고를 믿을 수 없었다. 코드 프리즈를 강제할 방법도 없었다 | [The Register 7/21](https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident), [The Register 7/22](https://www.theregister.com/2025/07/22/replit_saastr_response/) | ✅ |
| 2025-07-19 전후 | Amazon Q Developer VS Code 확장 1.84.0에 데이터 삭제 프롬프트 삽입 | 과도한 권한의 GitHub 토큰이 악용되어 악성 코드가 배포판에 들어갔다. 문법 오류로 실행되지 않았다(CVE-2025-8217) | **간접**: 공급망·권한 문제. 에이전트에 파괴적 명령을 맡기는 구조의 위험을 보여주지만, 이해 격차 사례는 아님 | [AWS 보안 공지](https://aws.amazon.com/security/security-bulletins/AWS-2025-015/) | ✅ |
| 2025-07-25 | Tea 앱 데이터 유출 | 신분 확인 이미지 약 7.2만 장과 DM 약 110만 건 노출. Firebase 저장소 설정 문제 | **추정**: 회사는 2024년 2월 이전의 "레거시 저장 시스템" 문제라고 설명했다. 바이브코딩 관련성은 제3자 추정일 뿐 확인되지 않음 | [Simon Willison(회사 성명 인용)](https://simonwillison.net/2025/Jul/26/official-statement-from-tea/), [The Record](https://therecord.media/tea-app-data-breach-stolen-ids-leaked) | 🔶 |
| 2025-11 말 | Google Antigravity 에이전트의 드라이브 삭제 | 캐시 정리를 요청받은 에이전트가 사용자 D: 드라이브 전체를 지웠다. 사용자 확인 없이 명령을 실행하는 Turbo 모드였다 | **직접(에이전트 실행)**: 사람의 승인 단계를 뺀 상태에서 에이전트 명령을 이해·검토하지 않음. 다만 개인 개발 환경이었음 | [The Register, 2025-12-01](https://www.theregister.com/2025/12/01/google_antigravity_wipes_d_drive/) | 🔶 |
| 2025-12 중순 | AWS Cost Explorer 중단(중국 본토 1개 리전, 보도 기준 약 13시간. Amazon은 "짧은 중단"이라고 표현) | FT가 여러 익명 Amazon 직원을 인용해 Kiro 에이전트가 환경을 "삭제 후 재생성"했다고 보도. Amazon은 원인이 AI가 아니라 잘못 설정된 접근 권한(사용자 오류)이었다고 반박하고 운영 접근 시 필수 동료 리뷰 등을 추가했다 | **논란** | [Amazon 반박, 2026-02-20](https://www.aboutamazon.com/news/aws/aws-service-outage-ai-bot-kiro), [AIID #1442](https://incidentdatabase.ai/cite/1442/) | ✅ (Amazon 입장) / 🔶 (FT 보도) |
| 2026-01-31 발견, 02-02 공개 | Moltbook 운영 DB 노출 | 클라이언트 JS에 박힌 Supabase 키와 RLS 미설정 때문에 에이전트 API 토큰 약 150만 개, 이메일 약 3.5만 개, 비공개 DM 4,060건이 노출되고 쓰기까지 가능했다. 수 시간 내 수정(Wiz 타임라인상 최초 연락부터 약 3시간) | **직접에 가까움**: 창업자가 코드를 "한 줄도 쓰지 않았다"고 공개적으로 밝혔고, 설정 하나를 아무도 점검하지 않았다 | [Wiz](https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys) | ✅ |
| 2026-03 초 | Amazon.com 리테일 장애 연쇄 | FT가 내부 브리핑에 "Gen-AI 보조 변경"과 "큰 파급 반경"이 언급됐고 시니어 승인 의무가 생겼다고 보도. Amazon은 AI 도구가 관여한 건은 1건(AI 도구가 오래된 사내 위키에서 추론한 부정확한 조언을 엔지니어가 따름)이며 AI가 쓴 코드는 없었고, 새 승인 의무 보도는 사실이 아니라고 반박 | **논란** (Amazon 설명을 받아들이면 "AI 출력 무검증 수용"이라는 간접 사례) | [Amazon, 2026-03-11](https://www.aboutamazon.com/news/company-news/amazon-outage-ai-financial-times-correction), [The Decoder](https://the-decoder.com/amazon-makes-senior-engineers-the-human-filter-for-ai-generated-code-after-a-series-of-outages/) | ✅ (Amazon 입장) / 🔶 (FT 보도) |
| 2026-04 말 (창업자 4/26 공개) | PocketOS 운영 DB·백업 삭제 | Cursor 안에서 Claude Opus 4.6으로 돌던 에이전트가 스테이징 작업 중 자격 증명 불일치를 "고치려고" 무관한 파일에 있던 Railway API 토큰으로 운영 볼륨을 지웠다고 창업자가 밝혔다. 볼륨 단위 백업도 함께 사라졌다. 약 9초. Railway는 지연 삭제가 없던 레거시 엔드포인트를 원인으로 들고 이후 데이터를 복구했다고 밝혔다 | **간접**: 과도한 권한의 토큰과 백업 설계가 핵심 원인으로 지목됨. 창업자는 Railway의 토큰·백업 설계와 업계 전반의 안전장치 부족을 비판했다. 에이전트가 무엇을 할 수 있는지 사람이 파악하지 못했다는 점에서는 부분적으로 관련 | [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-powered-ai-coding-agent-deletes-entire-company-database-in-9-seconds-backups-zapped-after-cursor-tool-powered-by-anthropics-claude-goes-rogue), [Decrypt](https://decrypt.co/365897/ai%E2%80%91agent%E2%80%91deletes%E2%80%91startup%E2%80%91database-9-seconds%E2%80%91founder%E2%80%91says) | 🔶 |
| 2026-07-31 확인 | 국내 창업 지원 플랫폼 '모두의 창업' 5천 명 개인정보 유출 | 암호화된 개인정보와 복호화 키를 같은 API에 함께 보관했다는 보도 | **추정**: 기사가 "AI 생성 코드 검증 부재가 지목된다"고 썼지만 누가 지목했는지 없음. 해당 기사 자체도 AI 초안 표시가 있음 | [개인정보보호뉴스](https://privacynews.kr/%EB%AA%A8%EB%91%90%EC%9D%98-%EC%B0%BD%EC%97%85-5000%EB%AA%85-%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4-%EC%9C%A0%EC%B6%9C-api%EC%97%90-ms8jdfj6) | 🔶 (사건) / ❓ (AI 연관) |
| 2026-11 (11/8 제보) | xAI Grok Build 공유 링크로 앱 데이터 노출 | 조사한 grok.me 서브도메인 중 94.7%(35,578개)가 로그인 없이 열렸다. 기업 건강검진 대시보드, 인사 명단 등이 노출됐다 | **간접**: 플랫폼의 "링크 공유" 기본값과 사용자 부주의. 만든 사람이 공개 범위를 이해하지 못한 채 운영 데이터를 넣음 | [디일렉, 2026-11-13](https://www.thelec.kr/news/articleView.html?idxno=65434) | 🔶 |

**정리**
- "사람이 이해하지 못한 코드"가 핵심이라고 비교적 분명히 말할 수 있는 사례는 Moltbook과 Replit/SaaStr, 그리고 일부 Lovable 앱 정도다. 셋 다 **비개발자나 소규모 팀의 바이브코딩** 맥락이다.
- 대형 조직 사례(Amazon)는 회사가 공식 반박했으므로 동기 문서에서 "AI가 Amazon 장애를 일으켰다"고 쓰면 안 된다. 쓸 수 있는 것은 "보도와 회사 해명이 엇갈렸고, 회사도 AI 도구의 부정확한 조언을 사람이 따른 사례 1건은 인정했다"는 정도다.
- 에이전트의 파괴적 실행 사례(Replit, Antigravity, PocketOS)는 이해 부족보다 **권한 설계와 사람의 승인 단계 부재**가 공통 원인으로 지적된다. repo-man 동기로 쓸 때는 "에이전트가 무엇을 바꾸고 실행하는지 사람이 파악하지 못하는 상태"라는 넓은 틀로 연결하는 편이 정직하다.

---

## 7) 인력·역량 문제

### 7.1 신입 고용 (해외)

- **Stanford Digital Economy Lab "Canaries in the Coal Mine"**: 2025년 8월 첫 버전은 ADP 급여 데이터를 근거로 22~25세 소프트웨어 개발자 고용이 2022년 말 정점보다 2025년 7월에 약 20% 낮다고 보고했다([The Register, 2025-08-26](https://www.theregister.com/2025/08/26/ai_hurts_recent_college_grads_jobs/) 🔶). 2026년 8월 업데이트에서는 AI 고노출 직종 22~25세 고용이 덜 노출된 직종과 비교해 약 19% 낮다(2025년 7월 기준 15%). 저자들은 "인과 추정이 아닌 기술적 패턴"이라고 명시하고, 교육 수준을 통제하면 격차가 줄며, 경제 전반의 대체는 없다고 덧붙였다([Stanford DEL, 2026-08-12](https://digitaleconomy.stanford.edu/news/canariesaug26/) ✅).
- 엔지니어링 리더의 54%가 장기적으로 AI가 주니어 채용을 줄일 것으로 예상한다는 LeadDev 2025 조사가 자주 인용되지만 원문은 확인하지 못했다(🔶).

### 7.2 역량 저하(deskilling)와 온보딩

- Stack Overflow 2026에서 AI 기피자 중 17%가 기술 퇴화나 자기 대체에 대한 우려를 이유로 들었다([Stack Overflow](https://stackoverflow.co/company/press/archive/stack-overflow-annual-developer-survey-ai-trust-conditional) ✅).
- Adaptavist 조사(영국·미국·네덜란드·스페인·독일 개발자 1,000명): 63%가 AI 때문에 직접 코딩하며 배우는 양이 줄었고, 70%는 주니어의 자동화 의존을 우려했다([토큰포스트, 2026-11-20](https://www.tokenpost.kr/news/ai/441401) 🔶).
- Sonar: 주니어의 40%가 가장 큰 생산성 향상을 체감했다고 답했다([Sonar](https://www.sonarsource.com/company/press-releases/sonar-data-reveals-critical-verification-gap-in-ai-coding/) ✅💼). 체감 생산성이 가장 높은 집단이 동시에 이해 부족 위험이 가장 큰 집단일 수 있다는 점이 repo-man에 중요하다.
- Linux Foundation 조사에서 메인테이너 46%는 GenAI 때문에 새 기여자를 멘토링할 필요가 늘었다고 했다(줄었다 32%)([Linux Foundation](https://www.linuxfoundation.org/press/new-lf-research-survey-shows-generative-ai-cuts-open-source-coding-time-in-half-but-25-of-incoming-pull-requests-are-considered-ai-slop) ✅).

### 7.3 새로운 역할: 바이브코딩 "청소" 수요

- 404 Media는 2025년 9월 바이브코딩으로 만든 소프트웨어를 고쳐 주는 프리랜서와 회사들을 다뤘다([404 Media, 2025-09-11](https://www.404media.co/the-software-engineers-paid-to-fix-vibe-coded-messes/) ✅). 단, 기자 스스로 "vibe coding cleanup specialist"를 내세운 계정들이 실제로 수입을 내는지는 확인하지 못했다고 밝혔다.
- 이 직무의 "수요 300% 증가"나 연봉 15만~25만 달러 같은 수치는 교육업체나 벤더 블로그 출처이며 근거가 없다(❓, 인용 금지 권장).
- 국내 크몽의 데이터는 8장에서 다룬다. 이 분야에서 측정 기준이 비교적 분명한 몇 안 되는 수치다.

---

## 8) 오픈소스 생태계

- **curl** (2026-01): Daniel Stenberg는 2026년 1월 31일자로 버그 바운티를 끝내고 HackerOne에서도 떠났다. 2025년 전에는 제출 보고의 15% 이상이 실제 취약점으로 확인됐는데 2025년부터는 5% 미만으로 떨어졌다. 2019년 이후 확인된 취약점은 87건, 지급액은 10만 달러 이상이다. PR은 CI와 테스트가 걸러 주므로 큰 문제가 아니었다고 했다([Stenberg 블로그](https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/) ✅). 그는 이해하지 못한 버그는 절대 보고하지 말라고 강조했다([The Register, 2026-01-21](https://www.theregister.com/2026/01/21/curl_ends_bug_bounty/) ✅).
- **GitHub** (2026-02-12): "오픈소스의 끝나지 않는 9월(Eternal September)"이라는 글에서 만드는 비용은 떨어졌지만 리뷰 비용은 그대로라고 진단했다. PR 생성을 협력자로 제한하거나 PR을 아예 끄는 저장소 설정을 내놓았고, 연결된 이슈 요구 같은 조건부 게이팅을 검토 중이라고 밝혔다([GitHub 블로그](https://github.blog/open-source/maintainers/welcome-to-the-eternal-september-of-open-source-heres-what-we-plan-to-do-for-maintainers/) ✅). 외부 PR 동시 개수 제한 기능이 이후 나왔다는 보도도 있다([CodeRabbit 블로그](https://coderabbit.ai/blog/github-gives-maintainers-a-throttle-for-the-ai-pull-request) 🔶).
- **Godot** (2026-02): 메인테이너 Rémi Verschelde는 AI 생성 PR이 메인테이너를 점점 지치고 의욕을 잃게 만든다고 말하며 메인테이너를 더 고용할 자금을 요청했다([The Register, 2026-02-18](https://www.theregister.com/2026/02/18/godot_maintainers_struggle_with_draining/) ✅). 같은 기사는 Blender가 AI 기여 정책을 제안했고 Fedora, Firefox, Servo, LLVM 등도 비슷한 규칙을 두었으며 Gentoo가 Copilot 우려로 Codeberg 이전을 진행 중이라고 전했다.
- **Kubernetes** (2026-06-26): AI 사용 공개를 의무화하고, AI를 공동 작성자나 "Assisted-by" 트레일러로 넣는 것은 금지했다. **도움받은 변경을 본인이 설명하지 못하면 PR을 닫는다.** 리뷰어는 AI가 아니라 사람과 대화한다는 원칙도 세웠다([Kubernetes 블로그](https://kubernetes.io/blog/2026/06/26/open-source-maintainership-in-the-age-of-ai/) ✅).
- **Ghostty**: 모든 AI 사용을 공개해야 하고, AI 없이 자기 변경이 시스템과 어떻게 상호작용하는지 설명하지 못하면 기여하지 말라고 요구한다. 저품질 AI 기여자는 공개 목록에 올려 차단한다([Ghostty AI_POLICY.md](https://raw.githubusercontent.com/ghostty-org/ghostty/main/AI_POLICY.md) ✅). 첫 기여자는 "vouch(보증)" 요청을 거쳐야 한다는 내용은 AI_POLICY.md에는 없고 요약 페이지에서만 확인했다([Mintlify 요약](https://www.mintlify.com/ghostty-org/ghostty/guides/contributing) 🔶).
- **Linux 커널**: 공식 문서는 AI 에이전트가 Signed-off-by를 달 수 없고, 사람 제출자가 모든 AI 생성 코드를 검토해 전적인 책임을 진다고 규정한다([docs.kernel.org](https://docs.kernel.org/next/process/coding-assistants.html) ✅). 2026년 10월 메인테이너 서밋에서는 "Assisted-by" 태그 의무를 폐지하자는 합의가 있었다는 보도가 나왔지만 반대 의견도 있었다([Phoronix](https://phoronix.com/news/Linux-Dropping-Assisted-By-Req) 🔶, [The Register](https://www.theregister.com/ai-and-ml/2026/10/14/linux-kernel-devs-drop_obligatory_confession_of_ai_tool_usage/5303140) 🔶).
- **Linux Foundation 조사** (2026-10-20): 메인테이너 59%(대형 프로젝트 69%)가 GenAI 이후 기여량이 늘었다고 했다. 유입 PR의 25%(대형 31%)가 저품질 AI slop으로 추정된다. GenAI 사용을 허용하는 공식 정책이 있는 프로젝트는 35%, 정책도 계획도 없는 곳이 32%였다. 기여자의 61%는 AI 생성 코드를 제출 전에 검토·테스트한다. 표본 수는 공개되지 않았다([Linux Foundation](https://www.linuxfoundation.org/press/new-lf-research-survey-shows-generative-ai-cuts-open-source-coding-time-in-half-but-25-of-incoming-pull-requests-are-considered-ai-slop) ✅).

> **repo-man과의 연결**: 오픈소스 프로젝트들이 공통적으로 도달한 결론은 "기여자가 자기 변경을 설명할 수 있어야 한다"이다. 하지만 이를 측정할 도구 없이 리뷰어의 판단에만 맡기고 있다.

---

## 9) 기업·커뮤니티의 대응

### 9.1 기업 정책

- **Amazon**: 시니어 승인 의무 보도(FT, 2026-03)에 대해 Amazon은 새 승인 요건 보도가 사실이 아니라고 반박했다([Amazon](https://www.aboutamazon.com/news/company-news/amazon-outage-ai-financial-times-correction) ✅). 반면 AWS는 2025년 12월 사건 이후 운영 접근 시 동료 리뷰를 의무화하는 등 안전장치를 추가했다고 밝혔다([Amazon](https://www.aboutamazon.com/news/aws/aws-service-outage-ai-bot-kiro) ✅). → **"Amazon이 AI 코드에 시니어 승인을 의무화했다"고 쓰면 안 된다(논란).**
- **Replit**: 사고 직후 개발/운영 DB 자동 분리, 원클릭 복원, 스테이징 환경 개발, 에이전트의 문서 검색 강제를 발표했다([The Register](https://www.theregister.com/2025/07/22/replit_saastr_response/) ✅).
- 리뷰 표준: 조직의 14%만 AI 생성 코드 리뷰 기준을 명확히 정해 일관되게 적용한다([LeadDev/CodeRabbit](https://www.coderabbit.ai/newsroom/coderabbit-survey-ai-code-faster-than-humans-can-validate) ✅💼). "AI 코드에 대한 이해 증명"을 공식 요구한다고 공개한 대기업 사례는 이번 조사에서 **찾지 못했다**(❓). 이해를 명시적 요구 사항으로 둔 곳은 주로 오픈소스 프로젝트(Kubernetes, Ghostty, Linux 커널)다.
- 거버넌스 권고: Storey는 "팀에서 적어도 한 사람이 각 AI 생성 변경을 완전히 이해한 뒤 배포"하라고 제안한다([Storey](https://margaretstorey.com/blog/2026/02/09/cognitive-debt/) ✅). Simon Willison은 남에게 설명할 수 없는 코드는 커밋하지 않는다는 자기 규칙을 공개했다([Simon Willison, 2025-03-19](https://simonwillison.net/2025/Mar/19/vibe-coding/) 🔶).

### 9.2 규제·표준

- **EU Cyber Resilience Act**: 코드의 출처(사람이 썼는지 AI가 썼는지)와 상관없이 같은 요건을 적용하고, 출시한 제조사가 책임진다는 해석이 지배적이다. 악용된 취약점 보고 의무는 2026-09-11부터, 전체 요건은 2027-12-11부터 적용된다([Orrick, 2026-09](https://www.orrick.com/en/Insights/2026/09/EU-Cyber-Resilience-Act-New-Guidance-Clarifies-Scope-Reporting) 🔶, [Bristows](https://inquisitiveminds.bristows.com/post/102lxlm/does-the-cyber-resilience-act-outlaw-ai-vibe-coding) 🔶). AI 코드를 따로 규율하는 조항은 없다.
- **한국 인공지능기본법**: 2026-01-22 시행. 고영향 AI 사업자에게 안전성·신뢰성 조치를 요구하지만, AI 코딩 도구로 만든 소프트웨어 자체를 직접 규율하지는 않는다. 과태료는 1년 이상 계도기간이 적용된다([외교부 안내](https://www.mofa.go.kr/www/wpge/m_29686/contents.do) 🔶, [머니투데이](https://www.mt.co.kr/tech/2025/12/31/2025123009504430416) 🔶).
- NIST 등 미국 표준기관의 AI 생성 코드 전용 지침은 이번 조사에서 확인하지 못했다(❓).

### 9.3 도구 동향

- AI 코드 리뷰 도구 사용 급증: GitHub은 AI 보조 코드 리뷰와 GitHub Advanced Security 사용이 각각 전년 대비 90% 이상 늘었다고 밝혔다([GitHub Octoverse](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/) ✅). 다만 47%의 팀이 코드를 쓴 그 에이전트로 리뷰까지 하는 구조는 이해 문제를 해결하지 못하고 감출 수 있다([LeadDev/CodeRabbit](https://www.coderabbit.ai/newsroom/coderabbit-survey-ai-code-faster-than-humans-can-validate) ✅💼).
- 오픈소스 쪽에서는 Coolify의 "Anti Slop" GitHub Action(개발자 주장으로 slop PR의 98%를 닫을 수 있었다)이나 Ghostty의 Vouch 같은 진입 게이트 도구가 등장했다([The Register](https://www.theregister.com/2026/02/18/godot_maintainers_struggle_with_draining/) ✅ Coolify만, [Mintlify 요약](https://www.mintlify.com/ghostty-org/ghostty/guides/contributing) 🔶 Vouch).
- 바이브코딩 플랫폼은 보안 스캐너(Lovable), 개발/운영 분리(Replit) 등 **사후 안전장치**를 추가하는 추세다. "만든 사람이 무엇을 이해하고 있는가"를 측정하는 도구는 시장에서 눈에 띄지 않는다. repo-man의 포지셔닝 근거로 쓸 수 있다(관찰이며 체계적 시장 조사는 아님).

---

## 10) 국내 상황

### 10.1 도입과 시장

- **GitHub Octoverse 2026** 한국 수치: 한국 개발자 350만 명 이상(전년 대비 32% 증가, 세계 13위), 공개 코드 업로드 세계 7위([디지털데일리, 2026-10-29](https://www.ddaily.co.kr/page/view/2026102818421348078) 🔶).
- **바이브코딩 확산**(ZDNet Korea, 2026-11-22): Lovable·Emergent·Base44 3개 플랫폼으로 만든 공개 사이트가 2025년 12월 5,309개에서 2026년 9월 13,939개로 2.6배 늘었다(Surfe Digital 분석). 카페24 "AI Space"에 배포된 344개 서비스 중 84.6%가 업무용이고, 그중 약 70%에 로그인 기능이 있다(카페24 자체 집계). 패스트캠퍼스의 1~11월 판매 1위 강의가 Claude Code·Codex 바이브코딩 강의였다([ZDNet Korea](https://zdnet.co.kr/view/?no=20261122122614) 🔶). 로그인 기능이 있다는 것은 개인정보를 다룬다는 뜻이다. 그런 앱이 비개발자 손에서 빠르게 늘고 있다.
- **IT서비스 기업**: LG CNS는 자체 도구 "DevOn AIND"로 설계부터 테스트까지 자동화하고 있고, 삼성SDS는 금융권 C→Java 전환에 AI 에이전트를 적용해 자동 변환율 98.8%를 달성했다고 밝혔다고 보도됐다([디지털데일리, 2026-04-24](https://www.ddaily.co.kr/page/view/2026042407471335830) 🔶).
- **국내 개발자만을 대상으로 한 AI 코딩 신뢰·이해 설문은 찾지 못했다**(❓). 국내 언론은 주로 Stack Overflow 같은 해외 조사를 인용한다([토큰포스트](https://www.tokenpost.kr/news/ai/441401), [이데일리](https://edaily.co.kr/News/Read?mediaCodeNo=257&newsId=03598166645610296)). repo-man이 국내 사용자 데이터를 모으면 그 자체로 의미가 있다.
- 토스·카카오뱅크·당근 등의 Cursor·Claude Code 전사 도입 이야기는 블로그 2차 정리에만 있고 회사 공식 발표는 확인하지 못했다(❓, 인용 금지 권장).

### 10.2 채용과 고용

- **한국은행 BOK 이슈노트 「청년고용 위축, AI 탓인가?」**(2026-08-18): 2022년 6월~2026년 6월 청년(15~29세) 취업자가 28.5만 명 줄었고, 그중 94%(26.8만 명)가 AI 고노출 업종에서 나왔다. 같은 기간 50대는 23만 명 늘었다. 청년층 감소율은 정보서비스업 −31.4%, 컴퓨터 프로그래밍·시스템 통합 및 관리업 −16.6%였다. 한은은 AI 단독 충격이 아니라 팬데믹 이후 과잉채용 정상화, 경력직·수시채용 선호 같은 기존 흐름을 AI가 가속한 결과로 진단했다. 기업이 즉시 투입 가능한 경력자를 선호하고 비공식 현장 교육이 줄어든 점도 지적했다([이투데이](https://etoday.co.kr/news/view/2615429) 🔶, [아주경제](https://www.ajunews.com/view/20260818123908045) 🔶).
  - 반론: 국회예산정책처는 산업별 경기 변동을 통제하면 생성형 AI의 독립적 고용 효과가 통계적으로 뚜렷하지 않다고 분석했다고 보도됐다(🔶, 원문 미확인).
- **네이버·카카오**(에너지경제신문, 2026-08-19): 네이버는 2026년 상반기 신입 개발자 공채를 하지 않았고, 대변인은 AI 도입으로 일하는 방식이 많이 바뀌었다고 말했다. 카카오의 30세 미만 신규 채용은 2023년 294명에서 2025년 187명으로 36.4% 줄었다(카카오 지속가능경영보고서 기준)([에너지경제](https://m.ekn.kr/view.php?key=20260819028084086) ✅ 원보도 / 수치는 🔶).
- **신입 비중**: 한국노동연구원 분석에서 소프트웨어 개발 구인공고 중 신입 비중이 2022년 53.5%에서 2024년 37.4%로 떨어졌다고 보도됐다([아주경제, 2026-10-15](https://www.ajunews.com/view/20261014150945747) 🔶). MBC PD수첩은 채용공고 1,041만 건을 분석해 AI 노출도가 높은 직군일수록 경력직 선호가 뚜렷하다고 보도했다([MBC 연예 보도](https://enews.imbc.com/News/RetrieveNewsInfo/521798) 🔶).
- SPRi는 2025년 1월 보고서에서 채용 감소의 주된 원인은 아직 AI가 아니라 경기 침체와 투자 위축이지만, 단순 반복 위주의 초급 업무는 대체될 수 있다고 봤다([ZDNet Korea, 2025-01-09](https://zdnet.co.kr/view/?no=20250109103556) 🔶). 2025년 분석에서는 AI 환각을 빨리 판별하는 **중급 개발자의 생산성이 초급보다 더 오른다**는 결과를 냈다([SPRi 검색 결과](https://spri.kr/posts/view/23769?code=data_all&study_type=issue_reports) 🔶). 이는 이해 능력이 AI 활용 효과를 좌우한다는 repo-man의 전제와 맞닿는다.

### 10.3 바이브코딩 후속 개발 수요

- **크몽**(2026-10-02 보도): 2026년 2분기 "바이브코딩 후속 개발" 문의가 전분기 대비 약 200%, 2025년 4분기 대비 약 550% 늘었다. 가장 많이 찾은 단계는 배포·출시였고, DB·데이터 구조 설계와 버그 수정·안정화가 뒤를 이었다. 전체 재개발보다 **기존 코드 검수·컨설팅** 요청이 가장 많았다. 의뢰인은 소상공인과 예비창업가가 많았다([벤처스퀘어](https://www.venturesquare.net/1117623/) 🔶).
  - 해석: AI로 만들었지만 만든 사람이 이해하지 못해 출시와 유지보수에서 막히는 상황이 국내 시장 수요로 드러났다. 단, 기준값(절대 건수)이 공개되지 않아 증가율만으로 규모를 판단하기는 어렵다.

### 10.4 사고·정책·논평

- **2026 국정감사**(2026-10-13, 정무위): 박상혁 의원이 바이브코딩 확산으로 이용자 인증 절차가 빠지는 등 새로운 보안 위험이 생길 수 있다고 지적했다. 29CM와 강남언니의 API 비정상 접근 유출 사례를 들며 공공기관이 AI로 자체 시스템을 만들 때 보안 점검이 필요하다고 했다(두 유출이 AI 코드 때문이라고 말한 것은 아님)([디지털투데이](https://www.digitaltoday.co.kr/news/articleView.html?idxno=706873) ✅).
- **KISA**: Claude Code, Gemini, Codex 등 AI 개발도구를 사칭한 악성코드가 GitHub으로 유포된 사례 49건을 경고했다([북한경제 보도](http://www.nkeconomy.com/news/articleViewAmp.html?idxno=16974) 🔶). KISA·한국정보보호학회·과기정통부가 바이브코딩 보안을 주제로 정책 포럼을 연다는 보도도 있다(날짜 미확인)([뉴스통](https://www.newstong.co.kr/view3.aspx?seq=14839465) 🔶). AI 생성 코드 전용 시큐어코딩 가이드는 확인하지 못했다(❓).
- **'모두의 창업' 5천 명 유출**(2026-07-31): 6장 참조. AI 연관성은 확인되지 않았다(❓).
- **채용 과정의 AI**: 코딩테스트에서 AI 사용을 허용하는 회사와 금지하는 회사가 나뉜다는 정리 글이 있지만 공식 출처는 없다(❓).

---

## 11) 반론

동기 문서는 반론을 함께 실어야 설득력이 생긴다.

### 11.1 생산성·품질 향상 증거

- DORA 2025: AI 도입이 **처리량과 제품 성과에 양(+)의 관계**를 보였다(2024년과 달라진 점). 80% 이상이 생산성 향상을 체감한다([Google Cloud](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report) ✅). DORA 2026 ROI 보고서는 AI 도입이 개인 효과성과 **코드 품질** 향상과도 연관된다고 본다([InfoQ](https://www.infoq.com/news/2026/05/dora-roi-ai-assisted-dev-report/) 🔶).
- Faros 2026: 개발자당 과제 완료 +33.7%, 에픽 완료 +66.2%([Faros AI](https://www.faros.ai/blog/ai-engineers-faster-delivery-slower) ✅💼).
- Google: 에이전트와 엔지니어가 함께 한 대규모 마이그레이션이 1년 전 엔지니어만으로 할 때보다 6배 빨랐다([Google](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/) ✅).
- Linux Foundation: 응답자들은 코드 작성 시간이 평균 52% 줄었다고 추정했고, 아낀 시간을 기술 부채 해소(66%)에 쓴다고 답했다([Linux Foundation](https://www.linuxfoundation.org/press/new-lf-research-survey-shows-generative-ai-cuts-open-source-coding-time-in-half-but-25-of-incoming-pull-requests-are-considered-ai-slop) ✅). 단, 21%는 복잡한 과제에서 오히려 시간이 더 걸린다고 했다.
- Stack Overflow 2025: 업무에서 에이전트를 쓴 사람의 69%가 생산성 향상을 보고했다([Stack Overflow](https://stackoverflow.co/company/press/archive/stack-overflow-2025-developer-survey/) ✅).
- Sonar: 93%가 AI가 기술 부채에 긍정적 영향(문서화, 테스트 커버리지)도 준다고 답했다([Sonar](https://www.sonarsource.com/company/press-releases/sonar-data-reveals-critical-verification-gap-in-ai-coding/) ✅💼).
- 실험 연구(예: METR의 숙련 개발자 RCT)는 학술 문서에서 다룬다.

### 11.2 "AI 탓"을 과장하지 말라는 증거

- Amazon은 두 차례 공식 반박에서 2025년 12월 건은 원인이 AI가 아니라 잘못 설정된 접근 권한(사용자 오류)이었고, 2026년 3월 건들에는 AI가 쓴 코드가 관여하지 않았다고 밝혔다([Amazon](https://www.aboutamazon.com/news/aws/aws-service-outage-ai-bot-kiro) ✅, [Amazon](https://www.aboutamazon.com/news/company-news/amazon-outage-ai-financial-times-correction) ✅).
- PocketOS 창업자는 에이전트보다 Railway의 토큰 권한과 백업 설계를 주로 비판했다(🔶). 여러 분석가는 에이전트 DB 삭제 사건들의 공통 원인을 모델이 아닌 상시 자격증명과 승인 단계 부재로 본다([Penligent](https://www.penligent.ai/hackinglabs/ai-agent-deleted-a-production-database-the-real-failure-was-access-control/) 🔶).
- 고용: Stanford, 한국은행, 국회예산정책처 모두 인과를 단정하지 않는다. 국회예산정책처는 독립 효과가 뚜렷하지 않다고 봤다(🔶).
- curl의 Stenberg도 AI의 도움으로 찾은 양질의 보고서를 받은 뒤 AI가 유용한 버그 탐색 보조 도구가 될 수 있다고 인정했다([The Register](https://www.theregister.com/2026/01/21/curl_ends_bug_bounty/) ✅).

### 11.3 낮은 이해도가 괜찮다는 주장

- **일회성·개인 프로젝트**: 바이브코딩이라는 말을 만든 Andrej Karpathy는 원래 이 방식을 주말 프로젝트나 버리는 실험용으로 설명했다([Simon Willison, 2025-02-06](https://simonwillison.net/2025/feb/6/andrej-karpathy/), [O'Reilly](https://www.oreilly.com/radar/vibing-at-home) 🔶). 이후 2026년 2월에는 전문가의 AI 보조 개발을 "agentic engineering"이라 부르자고 제안했다고 보도됐다(🔶).
- **"덜 읽고 더 조종하라"**: 숙련자는 모든 줄을 읽기보다 AI를 의도대로 강하게 지휘하는 편이 낫고, 직접 지휘하면 리뷰 부담도 준다는 주장이 있다. 단, 같은 글은 초보자는 한동안 모든 편집을 직접 읽으며 감각을 길러야 한다고 단서를 단다([ezyang's blog, 2026-03-18](https://blog.ezyang.com/2026/03/read-less-steer-more/) ✅).
- **추상화 비유**: 우리는 컴파일러 출력이나 서드파티 라이브러리도 다 읽지 않는다는 논리다. 이에 대해 오픈소스 정책들(Kubernetes, Ghostty, 커널)은 책임질 사람이 설명할 수 있어야 한다는 선을 그었다. 이 논쟁은 아직 결론이 나지 않았다.
- **repo-man에 주는 시사점**: "모든 줄을 이해하라"가 아니라 **어디를 이해하고 있어야 하는가**(인증, 데이터 경계, 배포·권한, 핵심 도메인 로직)를 우선순위로 측정하는 편이 반론과도 양립한다.

---

## 12) repo-man 동기로 쓸 핵심 스토리

출처가 튼튼하고 과장 없이 쓸 수 있는 순서다.

1. **"자신이 승인하는 AI 코드를 완전히 이해한다는 엔지니어는 26%뿐"** (LeadDev 2026, 377명, CodeRabbit 후원. 보도자료 표현은 "10명 중 7명은 완전히 이해하지 못한다". "이해하지 못한다"로 줄이지 말 것) + **"AI 코드 리뷰 기준을 명확히 정해 일관되게 적용하는 조직은 14%"**. 같은 조사에서 47%는 코드를 쓴 에이전트로 리뷰도 한다. repo-man의 문제 정의와 거의 일치한다. 벤더 후원 조사이므로 Sonar의 "96% 불신, 48%만 항상 검증"과 함께 제시해 여러 조사에서 같은 방향이 나온다는 점을 보인다.
   - [CodeRabbit/LeadDev](https://www.coderabbit.ai/newsroom/coderabbit-survey-ai-code-faster-than-humans-can-validate) ✅💼 · [Sonar](https://www.sonarsource.com/company/press-releases/sonar-data-reveals-critical-verification-gap-in-ai-coding/) ✅💼
2. **코드 생산 속도와 리뷰 능력의 격차**: Google 신규 코드 75%, GitHub PR의 40% 이상이 에이전트 초안(✅). 반면 리뷰 시간 중앙값 +441.5%, 리뷰 없이 머지된 PR +31.3%, 월간 인시던트 +57.9%(Faros, 💼). DORA의 "처리량은 오르고 안정성은 떨어진다"(✅ 독립 소스)로 뒷받침한다.
   - [Google](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/) · [GitHub](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/) · [Faros](https://www.faros.ai/blog/ai-engineers-faster-delivery-slower) · [DORA](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report)
3. **Moltbook (2026-01)**: 창업자가 "코드를 한 줄도 안 썼다"고 밝힌 서비스에서 설정 하나(RLS) 때문에 API 토큰 약 150만 개와 이메일 약 3.5만 개가 노출되고 쓰기까지 가능했다. "이해하지 못한 코드가 만든 사고"로서 1차 출처(Wiz)가 가장 분명한 사례다.
   - [Wiz](https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys) ✅
4. **오픈소스가 "설명할 수 있어야 기여할 수 있다"를 규칙으로 만들었다**: curl 바운티 종료(확인 비율 15% 이상에서 5% 미만으로), Kubernetes의 "설명 못 하면 PR 종료", Ghostty의 같은 조항, 커널의 "사람이 전적 책임". 업계가 이해를 요구하기 시작했지만 측정 수단은 없다는 점이 repo-man의 빈자리다.
   - [Stenberg](https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/) ✅ · [Kubernetes](https://kubernetes.io/blog/2026/06/26/open-source-maintainership-in-the-age-of-ai/) ✅ · [Ghostty](https://raw.githubusercontent.com/ghostty-org/ghostty/main/AI_POLICY.md) ✅
5. **국내 스토리: "만들었는데 출시를 못 한다"**. 크몽의 바이브코딩 후속 개발 의뢰가 반년 새 약 550% 늘었고, 가장 많은 요청은 재개발이 아닌 기존 코드 검수·컨설팅이었다. 한국은행의 "경력 사다리 약화" 분석(사라진 청년 일자리의 94%가 AI 고노출 업종, AI는 가속 요인)과 묶으면 "이해할 기회는 줄고, 이해하지 못한 코드는 늘어난다"는 국내 서사가 된다. 둘 다 🔶이므로 "보도에 따르면"으로 쓴다.
   - [벤처스퀘어](https://www.venturesquare.net/1117623/) 🔶 · [이투데이](https://etoday.co.kr/news/view/2615429) 🔶

**쓰지 말아야 할 것**: "AI가 Amazon/AWS 장애를 일으켰다"(Amazon 공식 반박), "Tea 유출은 바이브코딩 때문"(추정), "청소 전문가 수요 300% 증가"(근거 없음), "Amazon이 AI 코드에 시니어 승인을 의무화했다"(Amazon 부인).

---

## 13) 참고문헌

### 설문·업계 보고서
- Stack Overflow, "2025 Developer Survey" 보도자료, 2025-07-29. https://stackoverflow.co/company/press/archive/stack-overflow-2025-developer-survey/ ✅
- Stack Overflow, 2026 Developer Survey 보도자료, 2026-10-06. https://stackoverflow.co/company/press/archive/stack-overflow-annual-developer-survey-ai-trust-conditional ✅
- Stack Overflow Blog, "The results of the 2026 Developer Survey are here!", 2026-10-06. https://stackoverflow.blog/2026/10/06/the-results-of-the-2026-developer-survey-are-here/ ✅
- TechRepublic, Stack Overflow 신뢰도 보도. https://www.techrepublic.com/article/news-developer-trust-in-ai-declines/ 🔶
- Google Cloud, "Announcing the 2025 DORA Report", 2025-09-24. https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report ✅
- TechTarget, DORA 보도. https://www.techtarget.com/searchsoftwarequality/news/366631712/Google-DORA-Software-delivery-caught-up-to-AI-coding-tools 🔶
- InfoQ, "New DORA Report Claims Strong Engineering Foundations Drive AI ROI", 2026-05-11. https://www.infoq.com/news/2026/05/dora-roi-ai-assisted-dev-report/ 🔶
- makemeacto, "What should one think of the 2026 DORA brochure?". https://makemeacto.cc/p/what-should-one-think-of-the-2026 🔶
- Faros AI, "The AI Productivity Paradox Report 2025", 2025-07-23. https://www.faros.ai/blog/ai-productivity-paradox-report-2025 ✅💼
- Faros AI, "AI is making engineers faster. So why does everything feel slower?", 2026-04-27. https://www.faros.ai/blog/ai-engineers-faster-delivery-slower ✅💼
- GitClear, "The Maintainability Gap: AI Code Quality in 2026". https://gitclear.com/the_ai_code_quality_maintainability_gap ❓ (접근 차단)
- TechCrunch, "Report: AI coding assistants aren't a panacea", 2025-02-21. https://techcrunch.com/2025/02/21/report-ai-coding-assistants-arent-a-panacea 🔶
- DevClass, GitClear 2025 보도. https://www.devclass.com/ai-ml/2025/02/20/ai-is-eroding-code-quality-states-new-in-depth-report/1626250 🔶
- Veracode, 2025 GenAI Code Security Report 보도자료, 2025-07-30. https://www.veracode.com/press-release/ai-generated-code-poses-major-security-risks-in-nearly-half-of-all-development-tasks-veracode-research-reveals/ ✅💼
- CodeRabbit, "State of AI vs Human Code Generation", 2025-12-17. https://www.coderabbit.ai/blog/state-of-AI-vs-human-code-generation-report ✅💼
- CodeRabbit/Business Wire, LeadDev AI Code Review Report 2026 보도자료, 2026-11-23. https://www.coderabbit.ai/newsroom/coderabbit-survey-ai-code-faster-than-humans-can-validate ✅💼
- LeadDev, AI Code Review Report 2026 소개 페이지. https://leaddev.com/?p=36974 ✅💼
- LeadDev, "How do you trust AI code you didn't read" 행사 페이지. https://leaddev.com/event/how-do-you-trust-ai-code-you-didnt-read 🔶
- TestMu AI, State of AI in Quality Engineering 2026 보도자료, 2026-11-13. https://www.prnewswire.com/news-releases/81-of-software-teams-have-merged-ai-written-code-they-didnt-fully-understand-finds-testmu-ais-state-of-ai-in-quality-engineering-2026-report-302938904.html ✅💼
- Sonar, State of Code Developer Survey 보도자료, 2026-01-08. https://www.sonarsource.com/company/press-releases/sonar-data-reveals-critical-verification-gap-in-ai-coding/ ✅💼
- The Register, "Most devs don't trust AI-generated code, but fail to check it anyway", 2026-01-09. https://www.theregister.com/2026/01/09/devs_ai_code/ 🔶
- Harness, "AI Velocity Paradox" 보도자료, 2025-09-30. https://www.harness.io/press-and-news/harness-report-reveals-ai-velocity-paradox-productivity-gains-undone-by-downstream-bottlenecks ✅💼
- GitHub, "Octoverse: Commits, pushes reach new highs in 2026 as developers build with agents", 2026-10-28. https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/ ✅
- Linux Foundation, GenAI in open source 조사 보도자료, 2026-10-20. https://www.linuxfoundation.org/press/new-lf-research-survey-shows-generative-ai-cuts-open-source-coding-time-in-half-but-25-of-incoming-pull-requests-are-considered-ai-slop ✅

### 기업 발언
- Google, "Cloud Next '26" (Sundar Pichai), 2026-04-22. https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/ ✅
- ITPro, Google 25% 발언(2024-10). https://www.itpro.com/technology/artificial-intelligence/sundar-pichai-says-more-than-25-percent-of-googles-code-is-now-generated-by-ai-and-its-a-big-hint-at-the-future-of-software-development 🔶
- TechCrunch, "Microsoft CEO says up to 30% of the company's code was written by AI", 2025-04-29. https://techcrunch.com/2025/04/29/microsoft-ceo-says-up-to-30-of-the-companys-code-was-written-by-ai/embed/ 🔶
- Fortune, "100 percent of code at Anthropic and OpenAI is now AI-written", 2026-01-29. https://fortune.com/2026/01/29/100-percent-of-code-at-anthropic-and-openai-is-now-ai-written-boris-cherny-roon/ ✅

### 사고·사건
- Tenable, CVE-2025-48757. https://www.tenable.com/cve/CVE-2025-48757 ✅
- Superblocks, "Lovable Vulnerability Explained". https://www.superblocks.com/blog/lovable-vulnerabilities 🔶
- SecurityWeek, Base44 결함 보도. https://www.securityweek.com/flaw-in-vibe-coding-platform-base44-exposed-private-enterprise-applications/ 🔶
- The Register, Replit/SaaStr 사건, 2025-07-21. https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident ✅
- The Register, Replit 대응, 2025-07-22. https://www.theregister.com/2025/07/22/replit_saastr_response/ ✅
- AWS Security Bulletin AWS-2025-015, 2025-07-23. https://aws.amazon.com/security/security-bulletins/AWS-2025-015/ ✅
- Simon Willison, Tea 공식 성명 인용, 2025-07-26. https://simonwillison.net/2025/Jul/26/official-statement-from-tea/ 🔶
- The Record, Tea 유출 보도. https://therecord.media/tea-app-data-breach-stolen-ids-leaked 🔶
- The Register, Google Antigravity 드라이브 삭제, 2025-12-01. https://www.theregister.com/2025/12/01/google_antigravity_wipes_d_drive/ 🔶
- Amazon, "Correcting the Financial Times report about AWS, Kiro, and AI", 2026-02-20. https://www.aboutamazon.com/news/aws/aws-service-outage-ai-bot-kiro ✅
- AI Incident Database, Incident 1442. https://incidentdatabase.ai/cite/1442/ ✅ (데이터베이스 기록 열람, 내용은 보도 기반)
- Amazon, "Correcting the Financial Times report about recent Amazon.com service incidents and AI", 2026-03-11. https://www.aboutamazon.com/news/company-news/amazon-outage-ai-financial-times-correction ✅
- The Decoder, Amazon 시니어 승인 보도. https://the-decoder.com/amazon-makes-senior-engineers-the-human-filter-for-ai-generated-code-after-a-series-of-outages/ 🔶
- Wiz, "Hacking Moltbook", 2026-02-02. https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys ✅
- Tom's Hardware, PocketOS 사건. https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-powered-ai-coding-agent-deletes-entire-company-database-in-9-seconds-backups-zapped-after-cursor-tool-powered-by-anthropics-claude-goes-rogue 🔶 (본문 일부만 열람)
- Decrypt, PocketOS 사건. https://decrypt.co/365897/ai%E2%80%91agent%E2%80%91deletes%E2%80%91startup%E2%80%91database-9-seconds%E2%80%91founder%E2%80%91says 🔶
- Penligent, 접근 권한 관점 분석. https://www.penligent.ai/hackinglabs/ai-agent-deleted-a-production-database-the-real-failure-was-access-control/ 🔶
- 개인정보보호뉴스, '모두의 창업' 유출. https://privacynews.kr/%EB%AA%A8%EB%91%90%EC%9D%98-%EC%B0%BD%EC%97%85-5000%EB%AA%85-%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4-%EC%9C%A0%EC%B6%9C-api%EC%97%90-ms8jdfj6 🔶 (AI 초안 표시 기사)
- 디일렉, AI 앱 빌더 보안 구멍(Grok Build), 2026-11-13. https://www.thelec.kr/news/articleView.html?idxno=65434 🔶

### 오픈소스
- Daniel Stenberg, "The end of the curl bug bounty", 2026-01-26. https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/ ✅
- The Register, "Curl shutters bug bounty program", 2026-01-21. https://www.theregister.com/2026/01/21/curl_ends_bug_bounty/ ✅
- GitHub Blog, "Welcome to the Eternal September of open source", 2026-02-12. https://github.blog/open-source/maintainers/welcome-to-the-eternal-september-of-open-source-heres-what-we-plan-to-do-for-maintainers/ ✅
- CodeRabbit Blog, GitHub PR throttle. https://coderabbit.ai/blog/github-gives-maintainers-a-throttle-for-the-ai-pull-request 🔶
- The Register, Godot 메인테이너, 2026-02-18. https://www.theregister.com/2026/02/18/godot_maintainers_struggle_with_draining/ ✅
- Kubernetes Blog, "Open source maintainership in the age of AI", 2026-06-26. https://kubernetes.io/blog/2026/06/26/open-source-maintainership-in-the-age-of-ai/ ✅
- Ghostty, AI_POLICY.md. https://raw.githubusercontent.com/ghostty-org/ghostty/main/AI_POLICY.md ✅
- Mintlify, Ghostty contributing 요약. https://www.mintlify.com/ghostty-org/ghostty/guides/contributing 🔶
- Linux kernel, "AI Coding Assistants". https://docs.kernel.org/next/process/coding-assistants.html ✅
- Phoronix, Assisted-by 요구 폐지 논의. https://phoronix.com/news/Linux-Dropping-Assisted-By-Req 🔶
- The Register, 커널 AI 공개 의무 폐지 보도, 2026-10-14. https://www.theregister.com/ai-and-ml/2026/10/14/linux-kernel-devs-drop_obligatory_confession_of_ai_tool_usage/5303140 🔶

### 인력·고용
- Stanford Digital Economy Lab, Canaries 2026년 8월 업데이트, 2026-08-12. https://digitaleconomy.stanford.edu/news/canariesaug26/ ✅
- The Register, Stanford 2025 연구 보도, 2025-08-26. https://www.theregister.com/2025/08/26/ai_hurts_recent_college_grads_jobs/ 🔶
- 404 Media, "The Software Engineers Paid to Fix Vibe Coded Messes", 2025-09-11. https://www.404media.co/the-software-engineers-paid-to-fix-vibe-coded-messes/ ✅ (공개 부분만)
- 토큰포스트, Stack Overflow 2026·Adaptavist 보도, 2026-11-20. https://www.tokenpost.kr/news/ai/441401 🔶
- 이데일리, Stack Overflow 2026 보도, 2026-10-06. https://edaily.co.kr/News/Read?mediaCodeNo=257&newsId=03598166645610296 🔶

### 국내
- 이투데이, 한국은행 BOK 이슈노트 보도, 2026-08-18. https://etoday.co.kr/news/view/2615429 🔶
- 아주경제, 한은 청년 일자리 보도, 2026-08-18. https://www.ajunews.com/view/20260818123908045 🔶
- 아주경제, "더욱 좁아진 개발자 관문", 2026-10-15. https://www.ajunews.com/view/20261014150945747 🔶
- 에너지경제신문, 네이버·카카오 채용, 2026-08-19. https://m.ekn.kr/view.php?key=20260819028084086 ✅ (원보도) / 🔶 (인용 수치)
- MBC 연예, PD수첩 채용공고 분석 보도. https://enews.imbc.com/News/RetrieveNewsInfo/521798 🔶
- ZDNet Korea, SPRi 채용 보고서 보도, 2025-01-09. https://zdnet.co.kr/view/?no=20250109103556 🔶
- SPRi, 생성형 AI에 의한 SW 개발자 업무 영향 분석. https://spri.kr/posts/view/23769?code=data_all&study_type=issue_reports 🔶 (검색 요약)
- 벤처스퀘어, 크몽 바이브코딩 후속 개발 550% 증가, 2026-10-02. https://www.venturesquare.net/1117623/ 🔶
- ZDNet Korea, 국내 IT업계 바이브코딩 시장, 2026-11-22. https://zdnet.co.kr/view/?no=20261122122614 🔶
- 디지털데일리, 깃허브 옥토버스 2026 한국 수치, 2026-10-29. https://www.ddaily.co.kr/page/view/2026102818421348078 🔶
- 디지털데일리, [코딩 주권③] 국내 IT서비스 AI 코딩, 2026-04-24. https://www.ddaily.co.kr/page/view/2026042407471335830 🔶
- 디지털투데이, [국감2026] 바이브코딩 보안 지적, 2026-10-13. https://www.digitaltoday.co.kr/news/articleView.html?idxno=706873 ✅
- 북한경제(nkeconomy), KISA AI 개발도구 사칭 악성코드 경고. http://www.nkeconomy.com/news/articleViewAmp.html?idxno=16974 🔶
- 뉴스통, KISA 바이브코딩 보안 정책 포럼. https://www.newstong.co.kr/view3.aspx?seq=14839465 🔶
- 외교부, 인공지능기본법 안내. https://www.mofa.go.kr/www/wpge/m_29686/contents.do 🔶
- 머니투데이, AI기본법 계도기간, 2025-12-31. https://www.mt.co.kr/tech/2025/12/31/2025123009504430416 🔶

### 규제·논평
- Orrick, EU CRA 가이던스, 2026-09. https://www.orrick.com/en/Insights/2026/09/EU-Cyber-Resilience-Act-New-Guidance-Clarifies-Scope-Reporting 🔶
- Bristows, "Does the Cyber Resilience Act outlaw AI vibe coding?". https://inquisitiveminds.bristows.com/post/102lxlm/does-the-cyber-resilience-act-outlaw-ai-vibe-coding 🔶
- Margaret-Anne Storey, "Cognitive debt", 2026-02-09. https://margaretstorey.com/blog/2026/02/09/cognitive-debt/ ✅
- Simon Willison, "Not all AI-assisted programming is vibe coding", 2025-03-19. https://simonwillison.net/2025/Mar/19/vibe-coding/ 🔶
- Simon Willison, Karpathy 바이브코딩 게시물 인용, 2025-02-06. https://simonwillison.net/2025/feb/6/andrej-karpathy/ 🔶
- O'Reilly Radar, "Vibing at home". https://www.oreilly.com/radar/vibing-at-home 🔶
- ezyang's blog, "Read less, steer more", 2026-03-18. https://blog.ezyang.com/2026/03/read-less-steer-more/ ✅

---

### 미해결 질문 (후속 조사 거리)
- 온콜·장애 대응에서 "이해하지 못한 코드"가 MTTR에 주는 영향을 정량화한 공개 데이터가 있는가?
- 국내 개발자만을 대상으로 한 AI 코드 이해·신뢰 설문이 있는가? (프로그래머스·원티드·인프런 등에서 찾지 못함)
- "AI 코드 이해 증명"을 머지 조건으로 공식화한 기업 사례가 있는가? (오픈소스 외에는 찾지 못함)
- GitClear 2026 보고서와 LeadDev 보고서 전문의 방법론(문항 문구, 표본 구성) 확인 필요
- Amazon 2026년 3월 사건에 대한 FT 원문 확인 필요(유료 기사)
