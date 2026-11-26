# repo-man

> *Pay your comprehension debt — or the Repo Man comes for your repo.*

AI 에이전트에게 코드를 맡길 때마다 우리는 **이해를 빌려 씁니다.**
갚지 않으면 이자가 붙고, 이자는 눈덩이처럼 불어나고, 어느 날 **Repo Man**(압류 집행인)이 당신의 repo를 압류하러 찾아옵니다.

`repo-man`은 프로젝트를 분석해 **사람이 실제로 이해하고 있는 부분과 그렇지 않은 부분**을 찾아내고,
어디에 weak point와 gap이 있는지 알려주며, 전체 구조를 시각화해 빚을 갚도록(=이해를 회복하도록) 돕는 도구입니다.

## 왜 필요한가

에이전트의 생산성을 사람이 따라가지 못하면서, 코드는 돌아가지만 아무도 제대로 이해하지 못하는 상태가 쌓이고 있습니다.
이 현상은 **comprehension debt(이해 부채)**, **cognitive debt(인지 부채)**라는 이름으로 불리기 시작했습니다.

- [Comprehension Debt — Addy Osmani](https://addyosmani.com/blog/comprehension-debt/)
- [From Technical Debt to Cognitive and Intent Debt — Storey (arXiv 2603.22106)](https://arxiv.org/abs/2603.22106)
- [How AI assistance impacts the formation of coding skills — Anthropic](https://www.anthropic.com/research/AI-assistance-coding-skills)

## 세계관

| 은행 용어 | repo-man에서의 의미 |
|---|---|
| 신용점수 | 모듈별로 검증된 이해도 점수 |
| 원금 + 이자 | 이해하지 못한 채 쌓인 AI 변경분 (방치할수록 불어남) |
| 연체 계좌 | AI가 바꿨는데 아직 이해하지 못한 영역 |
| 독촉장 | weak point / gap 리포트 |
| 상환 | 퀴즈와 설명을 통해 이해도를 회복하는 것 |
| 압류 예정 | 오래 방치된 고위험 모듈 (구조 지도에 빨간 딱지) |

## 계획 중인 기능

- **구조 지도** — 저장소를 분석해 아키텍처를 시각화하고, 그 위에 이해도를 색으로 겹쳐 표시
- **추심 (테스트)** — 코드베이스에 대한 질문으로 사용자의 이해도를 진단
- **독촉장 (리포트)** — AI 변경량 × 낮은 이해도 × 중요도로 위험 구역 우선순위 산출
- **이자 계산** — 코드가 바뀌면 해당 영역의 이해도가 감쇠

## 상태

🚧 아이디어 단계
