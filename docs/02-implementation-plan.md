# 02. 구현 계획 — 혼자 4주, 스킬과 CI 두 가지 사용 방식

> 작성: 2026-11-26 · 개정: 2026-11-27 (브리프 §7: 사용 방식을 스킬과 CI 둘로 두고, 이름을 쉬운 말로 바꿈) · 기준 문서: `docs/research/00-orchestrator-brief.md`(충돌 시 브리프 우선, 브리프 안에서는 §7 우선), `README.md`, `docs/research/03-tech-landscape.md`, `docs/research/01-academic.md` §5.2·§6·§7·§8
> 범례: ✅ 공식 출처에서 확인 / 🔶 2차 출처만 있거나 일부만 확인 / ❓ 확인 못 함. 03 문서에서 이미 검증한 사실은 그 표기를 그대로 옮겼다. 이 문서에서 새로 확인한 사실은 링크를 붙였다.
> "권장"이라고 쓴 것은 소유자 확인 전 제안이다. 숫자 중 출처가 없는 것은 이 문서의 계산값이나 초기 설정값이다.
> 이름 규칙: 명령, 스킬, 설정 키, 화면 라벨, PR 댓글, 코드 식별자는 쉬운 말로 쓴다. 은행·추심 은유는 마일스톤 별명에만 남겼다. 은유와 쉬운 말의 대응표는 README의 세계관 소개에 있다.

---

## 1) 한눈에 보기 (MVP 정의와 완료 기준)

**MVP 한 줄 정의.** 4주차 끝에 repo-man은 git 저장소를 로컬에서 분석해 모듈 그래프와 AI 변경 귀속을 만들고, 검증을 통과한 문항으로 닫힌 책 퀴즈를 내고, 그 결과로 모듈별 이해도 점수·점수 하락·약점 우선순위를 계산해 구조 지도 위에 보여 준다. 사용 방식은 둘이다. **스킬**(Claude Code 플러그인, 자발적)로 퀴즈를 풀고 리포트를 보고, **CI**(GitHub Action, 저장소 주인이 켬)가 PR마다 바뀐 영역에 작성자의 최근 확인 기록이 있는지 모델 호출 없이 검사한다. 공개 정적 데모 페이지와 CI에서 도는 평가 리포트가 함께 공개된다.

용어를 먼저 정리한다.

| 용어 | 뜻 | 코드 식별자 | 이 문서에서 계산하는 값 |
|---|---|---|---|
| 분석 (scan) | 저장소를 분석해 모듈·심볼·변경 이력을 기록 | `scan` | 모듈 그래프, 변경 귀속 |
| AI 변경량 | 마지막으로 이해를 확인한 뒤 AI가 바꾼 코드 양 | `ai_changes` | 귀속 가중 변경 줄 수 (§4.4) |
| 점수 하락 | 방치한 시간과 이후 변경 때문에 잃은 이해도 | `decay` | 마지막 확인 시점 점수 − 현재 점수 (§4.3) |
| 이해도 점수 | 퀴즈로 검증된 모듈별 이해도 (0~100) | `score` | §4.2 |
| 퀴즈 | 이해도를 확인하는 닫힌 책 문항 | `quiz` | 문항, 응답 기록 |
| 리포트 | 먼저 확인할 모듈 목록 (weak point 리포트) | `report` | 우선순위 (§4.5) |
| 미확인 영역 | 확인 기록이 없거나 낡은 모듈 | `unverified` | §4.2, §2.4 |
| 고위험 영역 | 오래 방치된 우선순위 상위 모듈 | `high_risk` | 우선순위 상위 10% + 30일 이상 미확인 |
| 확인 | 퀴즈를 풀어 이해도를 확인·강화하는 것 | `verified` | 응답 후 점수 갱신 |
| 확인 기록 | 누가 어느 모듈을 언제 확인했는지 남긴, 커밋되는 파일 | `records` | §2.4.4 |

**제품 포지션.** 자기 진단이 기본이다. 강제는 저장소 주인이 설정으로 켜는 선택 기능이고(CI 방식, `01` §8-15), 켜더라도 기본 동작은 경고로 두기를 권장한다 (§10-10). 인사 평가나 개인 비교 용도로 쓰지 않는다. 주장 수위는 "이해를 측정하고 강화한다"까지이고 "회복시킨다"고 쓰지 않는다 (브리프 §2-4, `01` §6.1 적용 한계).

**완료 기준 (4주차 마지막 날 모두 참이어야 MVP 완료).**

1. 제품 코어와 같은 언어로 된 저장소(그래서 repo-man 자신에게도 적용 가능)에서 `repo-man scan`이 5만 LOC 기준 2분 안에 끝나고, 모듈·심볼·import 간선·변경 이력·귀속을 로컬 DB에 쓴다.
2. 손으로 라벨링한 간선 표본(G1, 100개)에서 import 간선 정밀도 0.95 이상, 호출 간선 정밀도 0.85 이상이다.
3. API 키 없이도 결정적 문항(구조·영향·버그 위치)만으로 퀴즈를 풀 수 있다 ("오프라인 모드").
4. LLM 문항은 검증 파이프라인(§4.7)을 통과한 것만 출제되고, 골든셋에서 수락된 문항의 정답 키 정확도 0.90 이상, 코드 없이 맞히는 비율이 우연+10%p 이하다.
5. 퀴즈 응답이 FSRS 기억 상태와 이해도 점수·점수 하락·우선순위를 갱신하고, 같은 입력에 대해 같은 점수가 나온다 (결정적 계산, 단위·속성 테스트 통과).
6. `repo-man serve`가 로컬 웹 화면에서 이해도 지도, 모듈 상세, 브라우저 퀴즈, 리포트를 보여 준다.
7. Claude Code에서 플러그인 스킬 `/repo-man:quiz`로 퀴즈를 시작해 하나가 처음부터 끝까지 돈다. MCP 서버는 이를 위한 결정적 도구 5개(`get_weak_areas`, `select_quiz_targets`, `get_question_context`, `submit_questions`, `record_attempt`)를 제공한다. 퀴즈가 끝나면 확인 기록 파일이 `.repo-man/records/`에 생긴다.
8. CI가 PR마다 결정적 테스트와 기록된 LLM 출력 재생 평가를 모델 자격 증명 없이($0) 돌려 임계값 미달 시 실패한다. 실시간 LLM 평가는 매주 소유자 머신에서 개발 전용 `claude-cli` 백엔드(구독)로 돌고, 결과와 비용이 저장소에 커밋된 리포트에 남는다 (§7.3).
9. repo-man 자신에게 적용한 결과(점수 변화, 발견한 약점)와 평가·비용 리포트가 정적 데모 페이지에 공개돼 있다.
10. **CI 방식:** `repo-man check`가 모델을 부르지 않고 §2.4.1의 규칙으로 판정해 종료 코드, Markdown 요약, JSON을 낸다. 같은 저장소의 composite Action이 repo-man 자신의 PR에서 `warn` 모드(§10-14에 따라 이후 `block`)로 돌며 PR 댓글(권한이 없으면 job summary)을 남긴다. "알림 → `/repo-man:quiz --changed` → 기록 커밋 → 다시 검사해 확인됨" 고리가 실제 PR 하나에서 처음부터 끝까지 돈다. 판정 규칙(신선도, 하한, `.repo-man/` 제외, base 커밋 설정, 봇 제외, 모드별 종료 코드)은 단위 테스트로 덮는다.

**기준 범위와 여유 과제.** 위 완료 기준은 **기준 범위**(계획의 정본, 일정 안에 들어가야 하는 범위)만으로 채운다. 아래 **여유 과제**는 그 주의 절단선을 일찍 넘었을 때만 하고, 하지 않아도 MVP 완료에는 영향이 없다. 사람 작업 시간 추정은 §8 "일정 전제와 사람 작업 시간".

| 여유 과제 | 기준 범위에서 대신 하는 것 | 관련 절 |
|---|---|---|
| 두 번째 프로그래밍 언어 분석 | 제품 코어와 같은 언어 하나만 분석 (repo-man 자신에게 적용 가능) | §7.1, §10-2 |
| Q5 근거(why) explain-back 문항과 채점 일치도 세트 G5 | Q1~Q4만 출제 | §4.7, §7.1, §7.2, §10-5 |
| PostToolUse hook 수집기 (귀속 신호) | git-ai 노트, 트레일러, churn 대체 | §2.3, §4.6 |
| 두 번째 외부 데모 저장소 | 외부 저장소 1개 + repo-man 자신 | §2.5, §10-6 |
| 호스티드 트레이싱 (Langfuse) | 로컬 JSONL 트레이스 | §5, §7.4, §10-4 |
| **사용자 API 키 경로 (BYOK)**: `api` 백엔드, 모델 라우팅, Batch·캐시, 월 1회 API 기준 측정 (2026-11-27에 기준 범위에서 내림) | 스킬(호스트 경로)의 LLM 문항, 키 없는 결정적 문항, 평가는 개발 전용 `claude-cli` 백엔드 | §6.2, §7.3, §8, §10-3, §10-12 |

---

## 2) 사용 방식과 서빙 형태

사용 방식은 **스킬**과 **CI** 둘이다 (브리프 §7.1). 로컬 CLI와 로컬 웹 화면은 사용 방식이 아니라 두 방식이 함께 쓰는 **기반**이고, 공개 정적 데모는 소개용이다. 비공개 코드는 사용자 머신 밖으로 나가지 않는 것이 기본이다 (LLM 문항은 사용자의 Claude Code 세션 모델에게만 보낸다). CI는 저장소 안의 코드와 확인 기록만 읽고 모델을 부르지 않는다.

### 2.1 사용 방식 두 가지와 공통 기반

| 구분 | 무엇을 하나 | 누가 켜나 | 비용 |
|---|---|---|---|
| **스킬** (자발적) | Claude Code 플러그인의 `/repo-man:quiz`로 약점 영역의 퀴즈를 풀고, `/repo-man:report`로 리포트를 본다. 문항 생성은 사용자의 Claude Code 세션 안에서 한다 | 개발자 본인 | 별도 API 비용 없음 (사용자의 Claude Code 사용량 안) |
| **CI** (강제, 선택 기능) | GitHub Action이 PR마다 `repo-man check`를 돌려, 바뀐 영역에 대해 PR 작성자의 최근 확인 기록이 있는지 본다. 없으면 PR에 알린다(`warn`, 기본) 또는 체크를 실패시킨다(`block`) | 저장소 주인 | $0 (모델을 부르지 않음) |
| 기반: 로컬 CLI | `repo-man scan · quiz · report · serve · check` | — | $0 |
| 기반: 로컬 웹 화면 | 이해도 지도, 모듈 상세, 브라우저 퀴즈, 리포트 | — | $0 |
| 소개용: 정적 데모 | 미리 분석한 결과를 정적 페이지로 공개 (§2.5) | 소유자 | 약 $0 |

두 방식은 하나의 고리다. CI가 확인이 빠진 영역을 알리고, 개발자는 스킬(또는 CLI 퀴즈)로 그 영역을 풀고, 확인 기록이 커밋되면 다음 검사에서 그 영역이 "확인됨"이 된다. **CI는 사람에게 퀴즈를 낼 수 없다.** CI는 기록을 검사하고, 퀴즈는 개발자 머신에서 푼다.

### 2.2 사용자 여정

**공통 시작 (설치와 분석).**

1. **설치.** CLI 패키지 하나를 설치한다 (설치 명령은 언어 선택에 따라 다름, §5). Claude Code 사용자는 플러그인 marketplace에서 플러그인을 설치하면 스킬·hook·MCP 서버가 한 번에 들어온다 ([plugins ✅](https://code.claude.com/docs/en/plugins)).
2. **분석.** 저장소 루트에서 `repo-man scan`. 결과는 `.repo-man/cache/`(git 제외)에 저장되고, 터미널에 모듈 수, AI 귀속 비율, 신호 출처별 신뢰도, 상위 5개 미확인 영역을 출력한다. 처음 실행할 때 확인 기록에 쓸 GitHub 로그인 이름을 한 번 정한다 (§2.4.4).

**스킬 여정 (자발적, 개발자 한 명).**

3. **첫 퀴즈 (5분 안).** Claude Code에서 `/repo-man:quiz`, 또는 플러그인 없이 `repo-man quiz --n 5`. 플러그인 없이 풀면 키가 필요 없는 결정적 문항(Q1·Q2·Q4)만 나온다. 각 문항 뒤에 확신도(1~3)를 묻고 응답 시간을 잰다. 퀴즈 중에는 코드를 보여 주지 않는다 (닫힌 책, `01` §8-6). 정답 공개 전에 근거 코드 위치를 보여 주고, 틀린 문항은 간격을 두고 다시 낸다 (`01` §8-9). 퀴즈가 끝나면 확인 기록 파일 하나가 `.repo-man/records/`에 생긴다.
4. **리포트.** `repo-man report`(또는 `/repo-man:report`)가 마크다운 리포트를 쓴다: 우선순위 상위 모듈, 각 모듈의 AI 변경량·점수 하락·점수·근거 문항 수, "착각 지도"(확신 높음 + 오답).
5. **지도.** `repo-man serve`가 로컬 웹 화면을 띄운다. 폴더→모듈 중첩 그래프 위에 점수 색, "고위험" 딱지, 클릭 시 모듈 상세와 "이 모듈 퀴즈 풀기" 버튼이 있다. 브라우저 퀴즈도 같은 화면에서 푼다.

**CI 여정 (저장소 주인이 켬, PR마다).**

6. **켜기.** 저장소 주인이 `.repo-man/config.toml`과 워크플로 파일 하나를 커밋한다 (§2.4.2, §2.4.3). 기본은 `mode = "warn"`이다 (권장, §10-10).
7. **PR 열기.** Action이 `repo-man check`를 돌린다. 바뀐 영역 중 PR 작성자의 유효한 확인 기록이 없는 곳이 있으면 PR에 댓글 하나를 단다 (`warn`이면 체크는 항상 통과하고 댓글 내용만 바뀐다. `block`이면 체크가 실패한다).
8. **확인.** 작성자가 자기 머신에서 `/repo-man:quiz --changed`(기준 브랜치 대비 바뀐 모듈만 대상)로 퀴즈를 풀고, 생긴 기록 파일을 같은 PR에 커밋한다. 로컬에서 `repo-man check`를 먼저 돌려 볼 수도 있다.
9. **다시 검사.** 푸시하면 Action이 다시 돌고, 같은 댓글을 "모두 확인됨"으로 고쳐 쓴다.

### 2.3 에이전트 연동 경로 (Claude Code 플러그인 + MCP 서버)

| 구성 | 역할 | 비고 |
|---|---|---|
| 스킬 `/repo-man:quiz` | 대상 모듈 선정 → 문항 생성 → 검증 제출 → 브라우저 퀴즈 링크 안내 → 끝나면 확인 기록 파일 생성. `--changed`를 주면 기준 브랜치 대비 바뀐 모듈만 대상으로 한다 | 스킬은 파일 여러 개와 스크립트를 묶을 수 있고, `context: fork`로 별도 서브에이전트에서 실행된다 ([skills ✅](https://code.claude.com/docs/en/skills)) |
| 스킬 `/repo-man:report` | 리포트 요약을 대화에 출력 | 읽기 전용. 3주차 절단선 밖, 4주차 버퍼의 넘김 칸 (§8) |
| hook `PostToolUse(Write\|Edit)` (여유 과제) | AI 편집 이벤트를 `.repo-man/cache/events.jsonl`에 기록 (귀속 어댑터 입력) | hook 입력에 `transcript_path`, `tool_input` 포함 ([hooks ✅](https://code.claude.com/docs/en/hooks)) |
| MCP 서버 (stdio) | 결정적 도구만 제공: 분석, 대상 선정, 문맥 조립, 문항 검증·저장, 응답 기록, 점수 조회 | LLM을 직접 부르지 않는다 (§6.1) |

MCP 도구 목록 (MVP): 3주차 절단선의 5개는 `get_weak_areas`, `select_quiz_targets`, `get_question_context`, `submit_questions`, `record_attempt`이고, 이것만으로 플러그인 퀴즈 하나가 처음부터 끝까지 돈다. 나머지 `open_dashboard`, `get_module_score`는 4주차 버퍼의 넘김 칸에서 만든다 (§8). 정답 키는 `submit_questions`가 저장만 하고 어떤 도구도 다시 돌려주지 않는다. 퀴즈 응답은 채팅이 아니라 로컬 웹 화면에서 받는다. 채팅 안에서 풀면 에이전트가 코드를 읽어 대신 답할 수 있어 닫힌 책 조건이 깨지기 때문이다.

`record_attempt`는 응답 하나를 로컬 DB(`Attempt`)에 쓰고, 퀴즈 세션의 마지막 응답이면 그 세션의 확인 기록 파일을 `.repo-man/records/`에 쓴다 (§2.4.4). CLI 퀴즈와 브라우저 퀴즈도 같은 기록 작성 함수를 쓴다. 스킬은 파일을 만든 뒤 "이 파일을 커밋하면 PR 검사에 반영된다"고 안내만 하고, 커밋은 사용자가 한다.

### 2.4 CI 방식 설계

브리프 §7.1의 권장 기본값을 따른다: 기본 `warn`, 판정 기준 기본값은 응시 여부, 확인 기록은 커밋되는 파일, GitHub App 없이 같은 저장소의 재사용 가능한 Action. 모두 소유자 확인 전 권장이다 (§10-10~§10-15). 근거는 `01` §8-15(이해도 게이트는 선택 기능으로)와 §8-12(잦은 알림은 무시를 학습시킨다)다.

#### 2.4.1 `repo-man check` (판정기)

**원칙:** 모델을 부르지 않는다. 네트워크를 쓰지 않는다. 같은 입력이면 같은 결과다. 분석 대상 코드를 실행하지 않는다 (§4.7과 같은 이유). 로컬 DB(`.repo-man/cache/`)가 없어도 돈다. CI에는 캐시가 없기 때문이다.

**입력.**

| 입력 | 얻는 방법 |
|---|---|
| base/head 커밋 | `--base <sha> --head <sha>`. Action은 PR 이벤트의 기준·머리 커밋을 넘긴다 |
| 바뀐 모듈 | `git diff --numstat base...head`로 바뀐 파일과 줄 수를 얻고, `scan`과 같은 경로 기반 모듈 규칙(§3.3 `Module`)으로 모듈에 묶는다. 파싱은 하지 않는다. `.repo-man/` 아래 파일(확인 기록, 설정)은 설정과 무관하게 항상 뺀다. 그래야 같은 PR에 커밋한 기록 파일이 "바뀐 영역"이 되거나 하한 계산에 섞이지 않는다 |
| AI 귀속 | PR 커밋(`base..head`)의 `Co-Authored-By` 트레일러와 git-ai 노트(가져와져 있으면). §4.6의 w_src ≥ 0.5인 신호만 AI 변경으로 센다. churn 대체는 쓰지 않는다 (AI의 증거가 아니므로) |
| PR 작성자 | `--author <github-login>`. Action은 PR을 연 사람의 로그인 이름을 넘긴다 |
| 포크 여부 | `--fork`. Action은 PR의 head 저장소가 기준 저장소와 다르면 이 플래그를 넘긴다 |
| 확인 기록 | head 커밋 트리의 `.repo-man/records/**/*.json` (같은 PR에 커밋한 기록도 인정) |
| 설정 | **base 커밋 트리**의 `.repo-man/config.toml` (없으면 기본값). head가 아니라 base에서 읽는 이유: PR이 자기 설정을 바꿔(`mode = "warn"`, `ignore = ["**"]`) `block`을 스스로 풀 수 없게 하기 위해서다. 설정 변경은 머지된 뒤부터 적용된다. 로컬 실행(`repo-man check`)도 같은 규칙을 따른다 |

**판정 규칙 (결정적).**

```text
if author가 "*[bot]"과 맞으면:                  → 결과 skip        (고정 규칙)
required = { 모듈 m | m이 .repo-man/ 아래가 아니고 ignore에 걸리지 않고,
                      changes="ai"이면 m의 AI 변경 줄 ≥ min_lines,
                      changes="all"이면 m의 변경 줄 ≥ min_lines }
m이 확인됨  ⇔  기록 r이 하나라도 있어서
               r.author == author
               r에 m이 들어 있고
               (head 기준 날짜 − r.created_at) ≤ fresh_days
               changed_ratio(r, m, head) ≤ 0.5                (§2.4.4 신선도, 고정값)
unverified = required − 확인된 모듈
결과: required가 비면 pass, unverified가 비면 pass,
      아니면 mode="warn" → notice, mode="block" → block
      (포크 PR이면 block 대신 notice, 고정 규칙)
```

- "날짜"는 head 커밋의 커미터 시각을 쓴다. 실행 시각을 쓰면 같은 커밋을 다시 돌렸을 때 결과가 달라질 수 있어서다. 그래서 같은 base·head·기록이면 언제 돌려도 같은 결과다. 대신 rebase나 amend로 커미터 시각이 바뀌면 결과가 바뀔 수 있고, 커미터 시각은 작성자가 정할 수 있다 (위조 가능성과 같은 한계, §2.4.6).
- 판정 대상은 PR을 연 사람 한 명이다. 여러 사람이 커밋한 PR의 다른 작성자는 MVP에서 보지 않는다 (§2.4.6).
- 기록은 **모듈 단위**로 인정된다. 기록의 근거 범위가 이 PR이 바꾼 줄과 겹칠 필요는 없다. 그래서 PR 전에 같은 모듈을 퀴즈로 확인했다면(30일 안, 근거가 절반 넘게 바뀌지 않았으면) 새로 바뀐 줄을 퀴즈로 다루지 않았어도 확인됨이 된다. 이것을 더 엄격하게 할지는 열린 결정이다 (§10-15).
- MVP에서 점수 기준(`require = "score"`)은 만들지 않는다. 판정 기준은 응시 여부 하나다 (§2.4.3, §10-11).

**출력.**

| 출력 | 내용 |
|---|---|
| 종료 코드 | 0 = pass·notice·skip, 1 = block, 2 = 도구 오류 (설정 파싱 실패, 커밋 없음 등). 도구 오류는 `warn` 모드에서도 2로 끝나 체크가 실패한다. 설정이 깨진 것을 조용히 넘기지 않기 위해서다 |
| Markdown 요약 (`--summary <file>`, 기본 stdout) | 결과 한 줄, 미확인 영역 표(최대 5개, 고정값: 모듈, AI 변경 줄, 상태), 확인 방법 한 줄. `changes = "ai"`인데 PR 커밋에 AI 귀속 신호가 하나도 없으면 "AI 귀속 신호가 없어 검사한 영역이 없음, `changes = "all"`을 고려" 한 줄을 붙인다. PR 댓글과 job summary가 같은 본문을 쓴다 |
| JSON (`--json <file>`) | `schema`, `result`(pass/notice/block/skip), `mode`, `author`, `base`, `head`, `ai_signals`(PR 커밋에서 찾은 귀속 신호 수), `areas[]`(`module`, `ai_lines`, `status`: `verified`/`unverified`/`stale`, 근거 기록의 `created_at`·`changed_ratio`), `skipped_reason`. 데모 페이지와 테스트가 이 JSON을 읽는다 |

댓글 본문 예시 (화면에 보이는 말은 쉬운 말로 쓴다):

```markdown
<!-- repo-man:check -->
**repo-man check: 확인이 필요한 영역 2곳** (모드: warn, 머지는 막지 않음)

| 영역 | AI 변경 줄 | 상태 |
|---|---|---|
| src/score | 84 | 확인 기록 없음 |
| src/check | 31 | 기록이 낡음 (근거 코드의 62%가 바뀜) |

확인 방법: Claude Code에서 `/repo-man:quiz --changed`를 실행하고, 생긴 `.repo-man/records/` 파일을 이 PR에 커밋한다.
```

같은 명령을 로컬에서 돌리면(`repo-man check`, 기본 base는 기준 브랜치) 푸시 전에 무엇이 빠졌는지 볼 수 있다.

#### 2.4.2 GitHub Action과 PR 댓글

- **형태:** repo-man 저장소 루트의 `action.yml`에 composite action(`runs.using: composite`)을 둔다. 다른 저장소는 `uses: <owner>/repo-man@<tag 또는 SHA>`로, repo-man 자신은 체크아웃 뒤 `uses: ./`로 쓴다 ([composite action ✅](https://docs.github.com/en/actions/tutorials/create-actions/create-a-composite-action): `using: "composite"` 예시가 있고, 같은 저장소의 action은 `action.yml`이 있는 폴더의 상대 경로로, 다른 저장소의 action은 `OWNER/REPO@SHA`로 참조하는 예가 있다. `@tag` 참조 예는 이 페이지에 없고 릴리스 태그를 만드는 단계만 있다). GitHub App은 4주 범위 밖이다.
- **단계:** ① 체크아웃(`fetch-depth: 0`, git-ai 노트를 쓰면 `refs/notes/*`도 가져옴) → ② uv 설치 후 `uvx`로 repo-man 실행(권장안 기준, §5) → ③ `repo-man check --base --head --author [--fork] --summary --json` → ④ 요약을 `$GITHUB_STEP_SUMMARY`에 덧붙임 → ⑤ PR 댓글 쓰기 → ⑥ `repo-man check`의 종료 코드로 끝냄.
- **사용자 워크플로 예시 (권장 권한):**

```yaml
on: pull_request
permissions:
  contents: read
  issues: write          # PR 댓글 (모든 PR은 issue다)
jobs:
  check:
    if: github.event.pull_request.draft == false
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: <owner>/repo-man@<tag>
```

- **댓글 하나만 고쳐 쓴다.** 본문 첫 줄의 숨은 표식(`<!-- repo-man:check -->`)으로 기존 댓글을 찾아 고친다. 푸시할 때마다 새 댓글을 달지 않는다 (§2.4.5 알림 피로). 결과가 pass이고 이전 댓글이 없으면 댓글을 달지 않는다. 이전 댓글이 있으면 "모두 확인됨" 한 줄로 고친다.
- **댓글 API와 권한:** 댓글은 REST API의 issue 댓글 엔드포인트로 쓴다. 목록 `GET /repos/{owner}/{repo}/issues/{issue_number}/comments`로 표식이 있는 댓글을 찾고, 없으면 `POST /repos/{owner}/{repo}/issues/{issue_number}/comments`로 만들고, 있으면 `PATCH /repos/{owner}/{repo}/issues/comments/{comment_id}`로 고친다. GitHub 문서는 "모든 PR은 issue"라고 하고, 이 API로 issue와 PR의 댓글을 만들고 고칠 수 있다고 적는다 ([issue 댓글 REST ✅](https://docs.github.com/en/rest/issues/comments), 세 엔드포인트 모두 이 페이지에 있다). 권한 표는 세 엔드포인트를 Issues 권한과 Pull requests 권한 양쪽에 올려 두고, POST·PATCH는 쓰기, GET은 읽기다 ([권한 표 ✅](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps)). 워크플로 `permissions` 설명은 `issues: write`가 issue에 댓글을 다는 것을 허용한다고 예로 든다 ([workflow syntax ✅](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax). 같은 표의 `pull-requests: write` 예는 라벨 달기라서 댓글을 명시하지 않는다). 그래서 `issues: write`를 권장한다. 호출 도구는 `gh api`를 쓴다. GitHub CLI는 모든 GitHub 호스티드 러너에 미리 설치돼 있다 ([GitHub CLI in workflows ✅](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-github-cli)).
- **댓글을 쓸 수 없을 때 (대체 경로):** 포크에서 온 PR에서는 `GITHUB_TOKEN`이 읽기 전용이고, `GITHUB_TOKEN` 외의 시크릿도 전달되지 않는다 ([이벤트 문서 ✅](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)). 이때 댓글 단계는 실패해도 잡을 실패시키지 않고 건너뛴다. 결과는 ① job summary(`$GITHUB_STEP_SUMMARY`, GitHub 형식 Markdown, 단계당 1 MiB 상한, 잡당 최대 20개 표시 [✅](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands)), ② 미확인 영역마다 `::warning` 주석(형식 `::warning file={name},line={line},title={title}::{message}`, 같은 문서 ✅), ③ 종료 코드로만 남긴다. `pull_request_target`으로 쓰기 권한을 얻는 방법은 쓰지 않는다. 기준 저장소 문맥에서 돌고, GitHub 문서도 PR 코드를 빌드·실행해야 하면 이 이벤트를 피하라고 경고하기 때문이다 (같은 이벤트 문서 ✅).
- **`block`이 실제로 머지를 막으려면:** 저장소 주인이 브랜치 보호에서 "Require status checks to pass before merging"을 켜고 이 체크를 고른다 ([브랜치 보호 규칙 ✅](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule)). 그렇지 않으면 `block`은 PR에 빨간 X를 남길 뿐이다. 보호된 브랜치는 GitHub Free(개인)와 GitHub Free for organizations의 공개 저장소에서 쓸 수 있고, 필수 상태 체크는 보호된 브랜치 설정의 하나다 ([보호된 브랜치 ✅](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches), 문서 첫머리의 "Who can use this feature?"). 그래서 repo-man 자신의 공개 저장소에서도 `block`이 머지를 막을 수 있다. 규칙 세트(rulesets)도 같은 조건(무료 플랜의 공개 저장소)에서 쓸 수 있다 ([rulesets ✅](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)). MVP 문서는 브랜치 보호 쪽 설정만 안내한다.

#### 2.4.3 설정 파일 `.repo-man/config.toml`

TOML을 고른 이유: 주석을 쓸 수 있고, 권장안(Python 3.11+)은 표준 라이브러리 `tomllib`로 읽는다 🔶. 커밋되는 파일이고, `check`는 base 커밋의 것을 읽는다 (§2.4.1). 키는 모두 쉬운 영어 단어로 둔다. **MVP의 키는 다섯 개뿐이다.** 쓰기 쉽게 하고 4주차 작업량을 줄이기 위해서다 (§8).

```toml
[check]
mode = "warn"            # warn: 댓글만 달고 체크는 항상 통과 (기본) / block: 미확인 영역이 있으면 체크 실패
changes = "ai"           # ai: AI 귀속 변경만 센다 (기본) / all: 모든 변경을 센다
fresh_days = 30          # 이보다 오래된 기록은 인정하지 않는다
min_lines = 20           # 모듈별 변경 줄이 이보다 적으면 묻지 않는다 (하한)
ignore = ["docs/**", "**/*.md", "**/*.lock", "tests/fixtures/**"]
```

**MVP에서 고정된 규칙 (설정으로 바꿀 수 없음, 나중에 설정 키로 열 수 있음):**

| 규칙 | MVP 고정값 | 나중에 열 수 있는 키 |
|---|---|---|
| 판정 기준 | 응시 여부 | `require = "score"` + `min_score` (기록 파일에 점수를 넣어야 하므로 §10-11, §10-13과 함께 정함) |
| 기록이 낡는 변경 비율 | 0.5 | `max_changed` |
| 댓글에 보여 줄 영역 수 | 5 | `max_areas` |
| 건너뛸 작성자 | `*[bot]` | `skip_authors` |
| 포크 PR | `block`이어도 경고 | `block_forks` |
| 항상 빼는 경로 | `.repo-man/**` | — (바꾸지 않음) |

- **판정 기준을 응시 여부로 두는 이유 (권장, §10-11):** 점수의 타당성이 아직 증명되지 않았고(`01` §6.1 적용 한계, §7.3 "측정 대상이 불분명하다"), 점수 기준은 요령을 부른다 (§9 Goodhart). 점수 기준은 이후 저장소 주인이 이유가 있을 때 켜는 선택 설정으로 연다.
- **하한(noise floor)의 이유:** 오타 수정, 의존성 갱신, 문서 PR에 알림이 붙으면 개발자는 알림을 무시하게 된다 (`01` §8-12). 기본값 `min_lines = 20`과 `ignore`는 초기값이고, 4주차 repo-man 자기 적용에서 알림 수와 잘못된 알림을 세어 한 번 조정한다.

#### 2.4.4 확인 기록 `.repo-man/records/`

**`.repo-man/`의 구분.**

| 경로 | git | 내용 |
|---|---|---|
| `.repo-man/config.toml` | 커밋 | CI 설정 (§2.4.3) |
| `.repo-man/records/` | 커밋 | 확인 기록 파일 |
| `.repo-man/cache/` | 제외 (`.gitignore`에 `.repo-man/cache/`) | SQLite DB(`repo-man.db`: 분석 결과, 문항, 정답 키, `Attempt`, 점수 이력), 트레이스 JSONL, hook 이벤트, 개인 설정 `local.toml`(GitHub 로그인 이름) |

**배치 (병합 충돌을 피하는 방법):** 퀴즈 세션 하나 = 새 파일 하나. 경로는 `.repo-man/records/<github-login>/<UTC 시각>-<무작위 6자>.json`(예: `.../octocat/20261214T102200Z-k3f9qa.json`)이다. 파일은 한 번 쓰면 고치지 않는다(추가만). 두 브랜치가 각각 기록을 더해도 서로 다른 새 파일이라 병합 충돌이 나지 않는다. 오래된 파일 정리 명령은 이후 과제다 (파일당 1~2KB 수준이라 4주 안에는 문제가 되지 않는다는 추정).

**필드.**

```json
{
  "schema": 1,
  "author": "octocat",
  "created_at": "2026-12-14T10:22:00Z",
  "commit": "3f2a9c1",
  "tool_version": "0.3.0",
  "modules": [
    {
      "module": "src/repo_man/score",
      "questions": 4,
      "evidence": [
        { "file": "src/repo_man/score/fsrs.py", "start": 10, "end": 42, "hash": "sha256:…" }
      ]
    }
  ]
}
```

- **누구의 것인가:** `author`는 GitHub 로그인 이름이다. 이메일은 쓰지 않는다 (공개 저장소에 이메일을 남기지 않기 위해). 로그인 이름은 처음 `scan` 때 한 번 정해 `.repo-man/cache/local.toml`에 둔다. CI는 이것을 PR을 연 사람의 로그인 이름과 비교한다.
- **어느 커밋을 덮나:** `commit`은 퀴즈를 시작한 시점의 HEAD다. 참고용이다. squash 병합이나 rebase 뒤에는 이 커밋이 사라질 수 있으므로 판정에 쓰지 않는다. 판정은 아래 근거 지문으로 한다.
- **넣지 않는 것:** 문항 원문, 선택지, 정답, 사용자의 답, 확신도, 정오 여부, 점수. 점수 기준은 MVP에 없으므로(§2.4.3) 점수 필드도 없다. 근거 범위(파일·줄)와 그 해시는 들어간다. 어느 줄이 출제됐는지는 드러나지만 내용은 드러나지 않는다.
- **낡는 규칙 (신선도):** 기록은 두 조건을 모두 만족할 때만 유효하다. ① 나이: `created_at`이 head 커미터 시각 기준 `fresh_days`(30일) 이내. ② 변경: `changed_ratio ≤ 0.5`(MVP 고정값). `changed_ratio`는 §4.2의 변경 감쇠 d를 CI용으로 단순화한 값이다. 근거 범위마다 공백을 정규화한 줄들의 해시(근거 지문)를 저장해 두고, head의 같은 파일에서 같은 해시를 가진 연속 줄 묶음을 찾는다 (줄 번호가 밀려도 찾음). 못 찾은 범위의 줄 수 합 / 전체 근거 줄 수가 `changed_ratio`다. §4.2와 달리 AI·사람 가중(a_c)을 두지 않고 범위 안이 조금만 바뀌어도 범위 전체를 바뀐 것으로 센다. 그래서 로컬 점수보다 엄격하다. 0.5는 κ = 1.5에서 M = exp(−1.5·0.5) ≈ 0.47, 즉 기억 기여가 절반 아래로 떨어지는 지점에 맞춘 초기값이다.
- **로컬 점수와의 관계:** 로컬 점수 엔진(§4)은 `Attempt`와 FSRS 상태를 쓰고, 확인 기록 파일은 CI 판정만을 위한 요약이다. 기록 파일에서 점수를 다시 계산하지 않는다.

#### 2.4.5 고리: 알림 → 퀴즈 → 기록 → 확인됨

```mermaid
sequenceDiagram
  actor Dev as 개발자
  participant GH as GitHub PR
  participant ACT as repo-man Action
  participant CHK as repo-man check
  participant SK as /repo-man:quiz (스킬)
  participant MCP as MCP 서버
  Dev->>GH: PR 열기 / 푸시
  GH->>ACT: pull_request 이벤트
  ACT->>CHK: base, head, author
  CHK-->>ACT: notice (미확인 영역 2곳), 종료 코드 0
  ACT-->>GH: 댓글 1개 작성 (warn)
  Dev->>SK: /repo-man:quiz --changed
  SK->>MCP: select_quiz_targets → get_question_context → submit_questions
  Dev->>MCP: 브라우저 퀴즈 응답 → record_attempt
  MCP-->>Dev: .repo-man/records/<login>/<시각>.json 생성
  Dev->>GH: 기록 파일 커밋·푸시
  GH->>ACT: pull_request 이벤트 (synchronize)
  ACT->>CHK: 다시 검사
  CHK-->>ACT: pass
  ACT-->>GH: 같은 댓글을 "모두 확인됨"으로 고침
```

위 그림은 `warn` 모드다. 이때 체크는 처음부터 끝까지 통과 상태이고, 바뀌는 것은 댓글 내용(미확인 영역 2곳 → 모두 확인됨)뿐이다. `block` 모드에서는 처음 검사의 체크가 실패하고, 기록을 커밋한 뒤 다시 검사해 통과한다.

**알림 피로를 줄이는 규칙 (`01` §8-12):** 하한(`min_lines`)과 `ignore`, `.repo-man/` 경로 제외, 봇 작성자 제외, 초안 PR 제외(워크플로의 `if`), PR당 댓글 하나를 고쳐 쓰기, pass이면 새 댓글을 달지 않기, 댓글 영역 수 상한 5개. 플러그인 쪽 알림은 지금처럼 꺼짐이 기본이다 (§10-8).

#### 2.4.6 한계 (문서와 README에 그대로 적는다)

- **기록은 위조할 수 있다.** 기록은 개발자 머신에서 만들어지고, 누구든 아무 로그인 이름으로 JSON 파일을 써서 커밋할 수 있다. 이 장치는 부정행위 방지가 아니라 **스스로 정한 약속을 지키게 하는 장치**다. 서명된 기록은 이후 과제다.
- **응시 여부 기준은 쉽게 채울 수 있다.** 아무렇게나 답해도 기록은 생긴다. 기본값을 응시 여부로 둔 것은 점수 기준의 부작용(요령, 점수 압박)이 더 크다고 봤기 때문이다.
- **기록은 모듈 단위다.** PR 전에 같은 모듈을 확인한 기록이 신선도 조건 안이면, 이 PR이 바꾼 줄을 퀴즈로 다루지 않았어도 확인됨이 된다 (§2.4.1). 더 엄격하게 할지는 §10-15.
- **커미터 시각은 작성자가 정할 수 있다.** 나이 판정은 head 커밋의 커미터 시각을 쓰므로 결정적이지만, 이 시각은 조작하거나 rebase로 바뀔 수 있다. 기록 위조와 같은 종류의 한계다.
- **포크 PR:** 토큰이 읽기 전용이라 댓글을 못 단다 (job summary로 대체). 외부 기여자는 repo-man이 없을 수 있으므로 포크 PR은 `block`이어도 경고로만 처리한다 (MVP 고정 규칙, §2.4.3).
- **봇 작성자:** `*[bot]` 로그인은 건너뛴다 (MVP 고정 규칙). 봇이 연 PR을 사람이 이어받아도 MVP는 PR을 연 사람만 본다.
- **여러 작성자 PR:** PR을 연 사람만 검사한다. 다른 커밋 작성자의 확인은 보지 않는다. 여러 작성자 검사는 이후 과제다.
- **공개 저장소의 신원 노출:** 공개 저장소에서는 확인 기록이 공개된다. 누가 어느 모듈을 언제 확인했는지가 남는다. 그래서 MVP 기록에는 점수를 넣지 않고, 점수 기준을 나중에 열더라도 공개 저장소에서는 권하지 않는다. 인사 평가에 쓰지 말라는 문구를 README와 댓글 도움말에 둔다.
- **AI 귀속이 없는 저장소:** `changes = "ai"`(기본)이면 트레일러·git-ai 노트가 없는 PR에는 미확인 영역이 생기지 않아 결과가 늘 pass다. 조용히 통과하지 않도록 요약에 "AI 귀속 신호 없음" 한 줄을 남긴다 (§2.4.1 출력). 그런 저장소는 `changes = "all"`을 쓴다. 기본값을 `ai`로 둘지 `all`로 둘지는 §10-10과 함께 4주차 자기 적용 결과를 보고 정한다.
- **설정 변경은 머지 뒤에 적용된다.** `check`는 base 커밋의 설정을 읽으므로, 설정 파일을 처음 추가하는 PR과 설정을 바꾸는 PR에는 이전 설정(없으면 기본값)이 적용된다.

### 2.5 공개 정적 데모

- **무엇:** 라이선스가 허용하는 공개 저장소 1개 + repo-man 자신을 미리 분석한 결과를 JSON으로 내보내고, 같은 React 화면을 정적 빌드로 배포한다 (GitHub Pages 등 정적 호스팅, 비용 약 0). 두 번째 외부 저장소는 여유 과제다. 사용 방식이 아니라 소개용이다.
- **보여 주는 것:** 구조 지도와 귀속 비율, 검증을 통과한 샘플 퀴즈(브라우저에서만 채점, 데모용이라 키 노출 허용), repo-man 자기 적용 결과(소유자의 실제 점수 변화), repo-man 자신의 PR에서 돈 `repo-man check` 결과(JSON), 평가 대시보드(지표 추이, 실행 비용).
- **하지 않는 것:** 방문자가 URL을 붙여 넣는 실시간 분석 (브리프상 4주 범위 밖).

---

## 3) 아키텍처와 데이터 모델

### 3.1 구성도

```mermaid
flowchart TB
  subgraph local["사용자 머신"]
    subgraph core["분석 코어 (라이브러리)"]
      AN["분석기: tree-sitter 파싱 + git 마이닝"]
      AT["귀속 어댑터: git-ai / Agent Trace / hook 이벤트 / transcript / 트레일러 / churn"]
      QE["문항 엔진: 결정적 생성기 + LLM 오케스트레이터 + 검증 파이프라인"]
      SE["점수 엔진: FSRS + 변경 감쇠 + 우선순위"]
      CK["판정기: check (결정적, 모델 호출 없음)"]
      LB["LLM 백엔드 인터페이스: claude-cli(개발용) / host / api(여유 과제)"]
    end
    DB[("로컬 SQLite (.repo-man/cache/, git 제외)")]
    REC[("확인 기록 .repo-man/records/ + config.toml (커밋)")]
    CLI["CLI: scan · quiz · report · serve · check · export"]
    SRV["로컬 HTTP 서버 + React 화면 (지도 · 퀴즈 · 리포트)"]
    MCP["MCP 서버 (stdio, 결정적 도구만)"]
    PL["Claude Code 플러그인: 스킬 + PostToolUse hook(여유 과제)"]
    TR["트레이스: 로컬 JSONL (Langfuse는 여유 과제)"]
  end
  subgraph gh["GitHub (PR마다)"]
    ACT["repo-man Action (composite)"]
    CKCI["repo-man check"]
    PRC["PR 댓글 / job summary / 종료 코드"]
  end
  CC["사용자의 Claude Code 세션 (호스트 모델)"]
  API["Claude API (BYOK, 여유 과제)"]
  EV["평가 하네스 + 골든셋 (CI)"]
  DEMO["정적 데모 페이지"]

  CLI --> core
  SRV --> core
  MCP --> core
  core <--> DB
  MCP -->|record_attempt| REC
  CLI -->|quiz| REC
  PL --> MCP
  CC -->|스킬 실행, 문항 JSON 생성| PL
  PL -->|hook 이벤트| DB
  LB -.->|api 모드| API
  QE --> LB
  core --> TR
  EV --> core
  CLI -->|export JSON| DEMO
  REC -->|git push| ACT
  ACT --> CKCI
  CKCI --> PRC
```

### 3.2 데이터 흐름

1. **분석:** 분석기가 HEAD 스냅샷을 파싱해 모듈·심볼·간선을 만들고, `git log --numstat -M`로 변경(hunk) 이력을 읽는다.
2. **귀속:** 각 어댑터가 변경 줄 범위에 "AI가 썼다"는 주장과 신뢰도를 붙인다 (§4.6). 신호가 없으면 churn으로 대체하고 화면에 "귀속 신뢰도 낮음"을 표시한다.
3. **대상 선정:** 점수 엔진이 우선순위가 높은 모듈과 그 안의 심볼을 고른다. `--changed`이면 기준 브랜치 대비 바뀐 모듈로 좁힌다.
4. **문맥 조립 (그래프 기반 검색):** 대상 심볼의 정의, 1~2홉 이웃(호출자·피호출자·import), 최근 변경 hunk를 토큰 상한 안에서 모은다. 임베딩 검색 없이 정적 분석 그래프의 이웃을 쓰는 방식이다 (03 §3.3 의견).
5. **문항 생성:** 결정적 생성기 또는 LLM이 문항을 만든다.
6. **검증:** §4.7 파이프라인을 통과한 문항만 `active`가 된다.
7. **퀴즈:** 사용자가 닫힌 책으로 풀고, 응답·확신도·시간이 기록된다. 세션이 끝나면 확인 기록 파일 하나를 `.repo-man/records/`에 쓴다 (§2.4.4).
8. **점수:** FSRS 상태 갱신 → 이해도 점수·점수 하락·우선순위 재계산 → 지도와 리포트 갱신.
9. **코드 변경 시:** 새 커밋이 들어오면 변경 hunk가 기존 문항의 근거 범위와 겹치는지 계산해 감쇠를 적용하고, 근거 심볼이 사라진 문항은 `outdated`로 내린다.
10. **수동 이해 확인 기록 가져오기 (4주차 1회):** 개발 중 손으로 쓴 이해 확인 기록(`docs/understanding/log.md`, 03-ai-usage-plan §7.2)을 작은 일회성 스크립트가 `Attempt` 기록으로 바꿔 넣는다. 상태 "확인 완료"만 응답으로 바꾸고, "재확인 필요"와 "미확인"은 응답 없음으로 둔다. 그 뒤 8번 점수 계산을 다시 돌려 수동 기록과 제품 출력을 비교한다. 3주차까지의 점수 계산은 제품 안에서 푼 퀴즈 응답만 쓴다.
11. **PR 검사 (CI):** Action이 `repo-man check`를 돌려 바뀐 모듈, PR 커밋의 AI 귀속, 커밋된 확인 기록만으로 판정한다 (§2.4.1). 로컬 DB는 쓰지 않는다.

### 3.3 데이터 모델

| 엔티티 | 주요 필드 | 설명 |
|---|---|---|
| `Snapshot` | commit, analyzed_at, analyzer_version | 분석 시점. 모든 근거는 snapshot에 묶인다 |
| `Module` | id, path, kind(package/dir/file), loc, parent_id, user_weight | 지도 노드. 폴더 중첩 표현. 모듈 경계는 경로만으로 정하는 결정적 규칙이라 `check`가 파싱 없이 같은 모듈을 얻는다 |
| `Symbol` | id, module_id, name, kind(function/class/method), span(file, start, end), signature_hash | 문항의 대상 |
| `Edge` | src, dst, kind(import/call/contains), confidence | call 간선은 휴리스틱이라 confidence 보관 |
| `Change` | id, commit, author_time, file, old_span, new_span, lines_added, lines_deleted | hunk 단위 |
| `Attribution` | change_id, line_range, source(git-ai/agent-trace/hook/transcript/trailer/churn), actor(ai/human/mixed/unknown), weight | 한 변경에 여러 주장이 붙을 수 있다 |
| `Question` | id, type(Q1~Q5), target_symbol_id, evidence_spans[], stem, options[], generator(deterministic/llm), model, prompt_version, status(draft/active/rejected/outdated/disputed), snapshot | 정답 키는 별도 테이블 |
| `AnswerKey` | question_id, key, rubric_items[] | MCP·UI 응답에 절대 포함하지 않는다 |
| `ValidationRun` | question_id, stage, verdict, detail, cost | §4.7 단계별 결과. 평가 지표의 원천 |
| `Attempt` | question_id, session_id, answer, correct, confidence(1~3), latency_ms, mode(closed_book), at | 응답 기록. 같은 `session_id`의 응답이 확인 기록 파일 하나가 된다 |
| `MemoryItem` | id, module_id, concept_key, fsrs_state(stability, difficulty, last_review), last_correct, verified_at_snapshot | 개념 단위 기억 상태. 같은 개념의 다른 문항이 같은 item을 공유 |
| `ScoreSnapshot` | module_id, at, score, evidence_weight, ai_changes, decay, priority, flags(unverified/high_risk/low_evidence) | 시간에 따른 점수 이력 |
| `Dispute` | question_id, reason, resolved | 이의제기가 받아들여지면 해당 문항의 영향 제거 |
| 확인 기록 파일 (DB 밖, 커밋됨) | schema, author, created_at, commit, tool_version, modules[](module, questions, evidence[](file, start, end, hash)) | §2.4.4. 문항 원문·정답·응답·점수는 넣지 않는다 |
| 설정 파일 (DB 밖, 커밋됨) | `[check]` mode, changes, fresh_days, min_lines, ignore | §2.4.3. 나머지 규칙은 MVP 고정값 |

---

## 4) 핵심 알고리즘

### 4.1 기억 모델 (FSRS)

FSRS(Free Spaced Repetition Scheduler)는 간격 반복 학습용 기억 모델로, 항목마다 안정도 S(일 단위)와 난이도 D를 두고 경과 시간 t 뒤의 회상 확률 R(retrievability)을 계산한다. FSRS-6의 망각 곡선은 다음 꼴이다 (구현은 라이브러리를 쓰고 수식을 직접 쓰지 않는다).

- R(t, S) = (1 + F·t/S)^(−w), 여기서 F = 0.9^(−1/w) − 1 이므로 t = S일 때 R = 0.9.
- w는 망각 곡선의 감쇠 지수(학습 가능한 가중치). 아래 예시는 계산을 쉽게 하려고 w = 0.5로 둔다 (이때 F = 19/81 ≈ 0.2346). 실제 값은 라이브러리 기본값을 쓴다.

**응답 → FSRS 평점 매핑:** 오답 → Again. 정답 + 확신 1 → Hard. 정답 + 확신 2~3 → Good. Easy는 쓰지 않는다 (자기 진단에서 과대평가를 피하기 위해). 오답이면 그 항목의 점수 기여 K는 다시 맞힐 때까지 0이다.

### 4.2 이해도 점수 (모듈 단위, `score`)

모듈 m의 항목 i마다:

- R_i = FSRS 회상 확률 (마지막 복습 후 경과 시간 기준)
- M_i = 변경 감쇠 계수 = exp(−κ · d_i), κ = 1.5 (초기값)
- d_i = min(1, Σ_c a_c · |변경 c의 줄 ∩ 항목 근거 범위| / |근거 범위|), 마지막 확인 이후 변경만 합산
- a_c = 0.5 + 0.5 · p_ai(c). 사람이 바꾼 줄도 반만큼 감쇠한다. 작성자라고 이해했다고 보지 않는다 (`01` §8-11)
- K_i = R_i · M_i (마지막 응답이 정답일 때), 0 (오답일 때). 근거 심볼이 삭제되면 문항은 `outdated`, K_i = 0
- 문항 유형 가중치 g_i: 구조 1.0, 영향 1.0, 동작 1.2, 디버깅 1.5, 근거 1.0 (디버깅 문항의 비중을 높인다, `01` §5.2-2)

**점수:** Score_m = 100 · Σ g_i·K_i / (Σ g_i + α), α = 1. α는 근거가 적을 때 점수를 0 쪽으로 당기는 축소 항이다. 근거가 없으면 점수는 0이 아니라 "미확인"(`unverified`)으로 표시한다. Σ g_i < 3이면 "근거 부족" 딱지를 붙이고 근거 문항 수를 같이 보여 준다 (03 §8: 단일 숫자 대신 근거 수 표시).

CI의 확인 기록 신선도(§2.4.4)는 이 d_i를 근거 지문으로 단순화한 것이다 (a_c = 1, 범위 단위).

### 4.3 점수 하락 (`decay`)

decay_m = Score_m(마지막 확인 시점, R=1·M=1로 계산) − Score_m(현재). 방치한 시간(R 감소)과 이후 변경(M 감소)이 만든 손실이다. AI 변경량이 클수록 M이 빨리 떨어지므로 점수 하락도 커진다.

### 4.4 AI 변경량 (`ai_changes`)

P_m = Σ (마지막 확인 이후 변경 줄) × 귀속 가중치 w_src. 정규화 값 p_m = min(1, P_m / LOC_m). AI 귀속 신호가 전혀 없는 저장소에서는 w_src 대신 churn 가중 0.2를 쓰고 UI에 "귀속 신호 없음"을 표시한다.

### 4.5 약점 우선순위 (weak point 공식)

Priority_m = Importance_m × Exposure_m × (1 − Score_m/100) × Illusion_m

| 항 | 정의 | 초기 계수 |
|---|---|---|
| Importance | 0.4·fan-in 백분위 + 0.3·churn 백분위 + 0.3·사용자 가중치(기본 0.5) | 메인테이너가 가중치 지정 가능 (`01` §8-13) |
| Exposure | 0.2 + 0.8·p_m | AI 변경이 없어도 0.2는 남긴다 |
| Illusion | 1 + 0.5·o_m, o_m = 최근 응답 중 "확신 3 + 오답" 비율 | 착각 영역을 최우선 약점으로 (`01` §8-5) |

"고위험 영역"(`high_risk`) = Priority 상위 10% 그리고 마지막 확인 후 30일 이상. 리포트는 상위 5개만 보여 준다. 잦은 알림은 무시를 학습시키므로 (`01` §8-12) 플러그인 쪽 알림은 사용자가 켤 때만 내고, CI 알림은 §2.4.5의 규칙을 따른다.

### 4.6 귀속 어댑터와 신뢰도 가중치

| 어댑터 | 단위 | w_src (초기값) | 근거 |
|---|---|---|---|
| git-ai 노트 (`refs/notes/ai`) | 줄 | 0.95 | 에이전트가 직접 보고, 휴리스틱 없음 [✅](https://github.com/git-ai-project/git-ai) |
| Agent Trace 레코드 | 줄/파일 범위 | 0.90 | RFC v0.1.0 [✅](https://agent-trace.dev/) |
| repo-man hook 이벤트 (커밋 diff와 대조 후, 여유 과제) | 줄 | 0.85 | 이후 사람이 고친 줄은 diff 대조로 제외 |
| Claude Code transcript JSONL | 세션 → 파일 | 0.60 | 비공식 스키마 🔶. 버전별 픽스처 테스트 필수 |
| `Co-Authored-By` 트레일러 | 커밋 | 0.50 | 커밋 안 사람/AI 비율을 모름 🔶 |
| churn 대체 | 커밋 | 0.20 (actor = unknown) | "AI 탐지기"로 홍보하지 않는다 (03 §5) |

**결합 규칙:** 한 줄에 여러 주장이 있으면 p_ai = 가장 높은 w_src (같은 사건을 여러 신호가 중복 보고하므로 곱해서 키우지 않는다). git-ai가 명시적으로 human이라고 하면 p_ai = 0. 각 어댑터는 같은 인터페이스 `read(repo, since) → [(change_id, line_range, actor, w)]`를 구현하고, 외부 포맷마다 버전 고정 픽스처 테스트를 둔다. `repo-man check`는 이 중 커밋에 들어 있는 신호(트레일러, git-ai 노트)만 쓴다. 로컬 파일인 hook 이벤트와 transcript는 CI에 없다.

### 4.7 문항 유형과 검증 파이프라인

| 유형 | 묻는 것 (`01` §8-2 분류) | 생성 | 정답 키 출처 | 채점 |
|---|---|---|---|---|
| Q1 구조·위치 | "X를 호출하는 함수는?" "Y는 어느 모듈에?" | 결정적 | 그래프 | 결정적 |
| Q2 변경 영향 | "X의 시그니처를 바꾸면 영향받는 모듈은?" (복수 선택) | 결정적 | 역방향 도달성 | 결정적 |
| Q3 동작·출력 예측 | "이 입력이면 함수가 무엇을 반환하나" | LLM | LLM + 독립 재풀이 합의 | 결정적 (객관식) |
| Q4 디버깅·변이 찾기 | AST 변이(비교 연산자 반전, off-by-one, 조건 부정)를 넣은 코드를 보여 주고 "버그가 있는 줄은?" | 결정적 | 변이를 넣은 줄 | 결정적 |
| Q5 근거(why) (여유 과제) | "왜 이렇게 설계했나" 서술형 explain-back | LLM | 이진 루브릭 항목 | LLM 3회 다수결, 저신뢰는 "보류" |

결정적 채점 형식을 우선한다 (`01` §8-8). 분석 대상 저장소의 코드는 **실행하지 않는다** (브리프 §4: 네이티브 Windows 샌드박스 없음). 그래서 Q3의 정답은 실행이 아니라 합의로 확인한다.

**검증 파이프라인 (순서대로, 하나라도 실패하면 `rejected`):**

1. **스키마:** structured outputs 또는 JSON Schema 검증. 선택지 4개, 정답 1개(Q2는 1~3개), 근거 범위 1개 이상.
2. **근거 고정:** 근거 범위가 현재 snapshot에 존재하고, 문항에 인용한 코드 조각이 원본과 글자 단위로 일치해야 한다.
3. **정답 확인:** Q1·Q2·Q4는 그래프와 변이 기록에서 키를 다시 계산해 일치해야 한다. Q3는 생성과 독립된 호출(다른 프롬프트, 선택지 순서 섞음, 코드 문맥 제공)로 다시 풀어 키와 일치해야 한다. 재풀이가 "둘 이상 맞음"이라 답하면 모호 문항으로 버린다.
4. **추측 가능성 기준선:** 코드 없이 문항과 선택지만 주고 3회(순서 섞음) 풀게 한다. 2회 이상 맞히면 버린다 (`01` §8-7). 추가로 "가장 긴 선택지가 정답", "문항 단어와 겹치는 선택지가 정답" 같은 표면 단서를 규칙으로 검사한다.
5. **인젝션 차단:** 코드는 항상 데이터 구획(구분 태그)에 넣는다. 주석·문자열에서 지시문 패턴("ignore previous", "answer is")을 탐지하면 해당 조각을 문맥에서 빼고 플래그를 남긴다. 출력에 스키마 밖 필드, URL, 명령어가 있으면 버린다. 생성 모델에 도구 권한을 주지 않는다 (03 §8).
6. **중복·균형:** 같은 개념의 중복 문항을 제거하고 한 퀴즈에 유형을 섞는다.
7. **사후 이의제기:** 사용자가 이의를 걸면 문항은 `disputed`가 되고 점수 기여가 즉시 빠진다. 받아들여진 이의는 골든셋의 "나쁜 문항" 예시로 추가한다 (고친 문항은 G2에, §7.1).

### 4.8 작은 계산 예시

모듈 `auth` (400 LOC), 항목 3개, w = 0.5 (F ≈ 0.2346), κ = 1.5, α = 1.

| 항목 | 유형 g | 마지막 응답 | S (일) | t (일) | R | d | M | K | g·K |
|---|---|---|---|---|---|---|---|---|---|
| a | Q1, 1.0 | 정답, 확신 3 | 10 | 6 | (1+0.2346·0.6)^−0.5 = 0.936 | 0 | 1.000 | 0.936 | 0.936 |
| b | Q4, 1.5 | 정답, 확신 2 | 4 | 6 | (1+0.2346·1.5)^−0.5 = 0.860 | 0.3 | exp(−0.45) = 0.638 | 0.548 | 0.823 |
| c | Q3, 1.2 | 오답, 확신 3 | — | — | — | — | — | 0 | 0 |

- 이해도 점수 = 100 × (0.936 + 0.823) / (3.7 + 1) = **37.4**
- 마지막 확인 시점 점수 = 100 × (1.0 + 1.5) / 4.7 = 53.2 → **점수 하락 = 15.8점**
- AI 변경량: git-ai 노트 60줄 × 0.95 + 트레일러만 있는 커밋 40줄 × 0.5 = 77 → p = 77/400 = 0.1925 (≈ 0.19)
- Exposure = 0.2 + 0.8 × 0.1925 = 0.354. Importance = 0.4×0.9 + 0.3×0.7 + 0.3×0.5 = 0.72. Illusion = 1 + 0.5 × (1/3) = 1.167
- **Priority** = 0.72 × 0.354 × (1 − 0.374) × 1.167 = **0.186**

해석: 항목 c의 "확신 높은 오답"이 점수를 0으로 만들고 동시에 Illusion을 올려 우선순위를 키운다. 항목 b는 맞혔지만 AI 변경이 근거 범위의 30%를 건드려 기여가 36% 줄었다.

모든 계수(κ, α, g, Importance 비율)와 CI 기본값(`fresh_days`, `min_lines`, 고정값인 변경 비율 0.5)은 초기값이다. 4주차 자기 적용에서 나온 데이터로 한 번 조정하고, 조정 내역을 리포트에 남긴다.

---

## 5) 기술 스택

브리프에 따라 두 열로 쓴다. 이 표 밖의 설명은 언어와 무관하다. 각 칸은 "선택 · 상태"이고, 이유와 포트폴리오 가치는 오른쪽 열에 쓴다.

| 계층 | 권장안: Python 코어 + React 화면 | 대안: TypeScript 단일 스택 | 이유 | AI 엔지니어 포트폴리오에서 보여 주는 것 |
|---|---|---|---|---|
| 런타임·패키징 | Python 3.11+, uv로 배포 (`uv tool install`, 플러그인 MCP와 Action은 `uvx`로 실행) 🔶 | Node LTS, npm 배포 (`npx`) | 플러그인 MCP 서버와 Action이 사용자 머신·러너에서 실행되므로 설치 마찰이 중요 | 배포 가능한 CLI·MCP 패키지 |
| 파서 | py-tree-sitter 0.27.0, 언어별 문법은 별도 wheel ([PyPI ✅](https://pypi.org/project/tree-sitter/), [저장소 ✅](https://github.com/tree-sitter/py-tree-sitter)) | node tree-sitter 바인딩 (tree-sitter v0.27.x ✅, 03) | 다언어 AST, 심볼·import 추출의 표준 | 코드 그래프 구축 |
| git 마이닝 | `git` 서브프로세스 (`log --numstat`, `notes`, `diff`) | 같음 | 라이브러리 의존 없이 git-ai 노트까지 읽음. `check`도 같은 코드 사용 | 변경 이력·귀속 파이프라인 |
| 그래프 계산 | networkx (fan-in, 도달성) 🔶 | 직접 구현 또는 graphology ❓ | 모듈 수천 개 규모라 그래프 DB 불필요 (03 §3.3) | 그래프 기반 중요도·영향 분석 |
| 저장 | 표준 라이브러리 `sqlite3` (`.repo-man/cache/`) + 확인 기록 JSON (`.repo-man/records/`) | SQLite 바인딩 (라이브러리 미선정 ❓, 03) + 같은 JSON | 로컬 우선, 파일 하나. 커밋되는 것은 작은 JSON뿐 | — |
| 설정 파일 | TOML, 표준 라이브러리 `tomllib` (3.11+) 🔶 | TOML 파서 (라이브러리 미선정 ❓) | 주석 가능, 쉬운 키 | — |
| 스키마 | Pydantic 모델 → JSON Schema 🔶 | Zod 🔶 | 같은 스키마를 LLM 출력 강제, API 응답, 확인 기록 파일 검증에 함께 사용 | 구조화 출력 설계 |
| LLM SDK | 기준 범위에서는 쓰지 않음. 여유 과제(BYOK)일 때 `anthropic` Python SDK, structured outputs `output_config.format` ([✅](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)) | `@anthropic-ai/sdk` (여유 과제) | API 경로는 여유 과제. 평가는 `claude -p --json-schema`(개발 전용) | 모델 라우팅, Batch, 캐시 (여유 과제) |
| MCP 서버 | `mcp` Python SDK 2.3.0, `MCPServer` API, stdio 지원 ([PyPI ✅](https://pypi.org/project/mcp/), [저장소 ✅](https://github.com/modelcontextprotocol/python-sdk)) | MCP TS SDK (Tier 1 ✅, 03) | 결정적 도구를 에이전트에 노출 | 에이전트 도구 설계 |
| 플러그인 | Claude Code plugin (skills + hooks + MCP) ✅ | 같음 | 스킬 방식의 배포 단위 | 에이전트 통합 |
| 기억 모델 | `fsrs` 6.3.3 (2026-11-13, MIT, `Scheduler.get_card_retrievability`) ([PyPI ✅](https://pypi.org/project/fsrs/), [저장소 ✅](https://github.com/open-spaced-repetition/py-fsrs)). 구현 FSRS 버전 표기는 저장소에서 못 찾음 ❓ | ts-fsrs 6.0.1, FSRS-6/7 선택 ✅ (03) | 검증된 망각 곡선 | 학습과학 기반 점수 모델 |
| 로컬 서버 | FastAPI 🔶 (03) | Hono 🔶 (03) | 화면용 JSON API | — |
| UI | React + Vite, React Flow 12 + ELK.js (Web Worker) ✅/🔶 (03) | 같음 (코어와 타입 공유 가능) | 노드가 React 컴포넌트라 "점수 카드" 노드 구현이 쉬움 | 데이터 시각화 |
| 평가 하네스 | Inspect AI 0.3.292 (MIT, 데이터셋·solver·scorer 구조) ([PyPI ✅](https://pypi.org/project/inspect-ai/)) + pytest | promptfoo (Python·JS provider 지원 [✅](https://www.promptfoo.dev/docs/providers/python/), OpenAI 인수 후 오픈소스 유지 약속 ✅, 03) | 골든셋 기반 회귀와 red-team | **평가 설계 (중심 산출물)** |
| 트레이싱 | 기준 범위: 로컬 JSONL. 여유 과제: Langfuse (Hobby 무료 월 5만 units ✅, 03) | 같음 | 프롬프트 버전·비용·검증 결과 추적 | LLM 관측성 |
| 테스트 | pytest + hypothesis(속성 테스트) 🔶 | Vitest + fast-check ❓ | 점수 엔진의 단조성, `check` 판정 규칙 등 불변식 검사 | 결정적 코어의 신뢰성 |
| CI·데모 | GitHub Actions, 제품 CI 방식은 composite Action ([✅](https://docs.github.com/en/actions/sharing-automations/creating-actions/creating-a-composite-action)), 정적 데모는 GitHub Pages 🔶 | 같음 | 공개 저장소에서 무료 | 평가 게이트가 보이는 CI, 모델 없는 PR 검사 |

**권장 이유 (Python):** Inspect AI 같은 평가 도구와 Python Agent SDK·MCP SDK가 모두 성숙해, "평가 중심 AI 엔지니어" 서사와 맞는다. **비용:** 화면은 어차피 TypeScript라 두 언어를 유지하고, 사용자 머신과 CI 러너에 Python 런타임(uv)이 필요해 플러그인·Action 설치 마찰이 TS보다 크다. 코어와 화면 사이는 JSON 스키마로만 연결해 이 비용을 줄인다.

---

## 6) LLM 실행 방식과 비용 전략

### 6.1 공식 문서로 확인한 것

| 질문 | 결과 | 근거 |
|---|---|---|
| Claude Code가 MCP sampling(서버가 클라이언트 모델에 생성을 요청)을 지원하나 | **지원 문서 없음.** Claude Code MCP 문서는 roots, elicitation, tasks, list_changed를 설명하지만 sampling은 언급하지 않는다. sampling 지원 요청 이슈가 열려 있다 | [MCP 문서 ✅](https://code.claude.com/docs/en/mcp), [이슈 #1785 🔶](https://github.com/anthropics/claude-code/issues/1785). 지원 여부 자체는 ❓ |
| 그러면 MCP 서버가 LLM을 쓸 수 있나 | 쓰지 않도록 설계한다. LLM 작업은 스킬이 호스트 세션에서 하고, MCP는 결정적 도구만 제공한다 | 브리프 §2-3 |
| 플러그인 스킬이 할 수 있는 것 | 여러 파일·스크립트 번들, `${CLAUDE_SKILL_DIR}` 경로 참조, `allowed-tools`로 해당 턴 도구 사전 승인(제한은 아님), `context: fork`로 별도 서브에이전트 실행(대화 이력 안 봄), 플러그인 안에서 `/plugin:skill`로 이름공간화 | [skills ✅](https://code.claude.com/docs/en/skills) |
| 개발자가 평가를 헤드리스로 돌릴 수 있나 | 가능. `claude -p --output-format json --json-schema '<schema>'`가 `structured_output`과 `total_cost_usd`를 준다. `--bare`는 `ANTHROPIC_API_KEY`가 필요하고 구독 로그인을 쓰지 않는다 | [headless ✅](https://code.claude.com/docs/en/headless) |
| CI에서 구독으로 돌릴 수 있나 | `claude-code-action`이 `CLAUDE_CODE_OAUTH_TOKEN`(Pro 이상, `claude setup-token`으로 발급)을 지원하고, 이 경우 API 과금 대신 구독을 쓴다. 제품의 `repo-man check`는 모델을 부르지 않으므로 이 토큰이 필요 없다 | [GitHub Actions ✅](https://code.claude.com/docs/en/github-actions) |
| 제3자 제품이 사용자 구독 로그인을 쓸 수 있나 | 사전 승인 없이는 안 된다. Agent SDK 기반 제품은 API 키를 써야 한다 | [Agent SDK 개요 ✅](https://code.claude.com/docs/en/agent-sdk/overview) |

### 6.2 주 경로 결정

**사용자용 주 경로: 호스트 에이전트 경로 (스킬 방식).** 사용자가 이미 쓰는 Claude Code 세션 안에서 플러그인 스킬이 문항을 만들고, MCP 도구로 검증·저장한다. 플러그인은 Claude Code의 공식 확장 방식이므로 사용자 자신의 세션을 쓰는 것이고, 개발자도 사용자도 별도 API 비용이 없다.

동작 순서:
1. 스킬이 `select_quiz_targets` → `get_question_context`로 대상과 그래프 문맥을 받는다.
2. 생성은 `context: fork` 서브에이전트에서 한다. 메인 대화에 정답 키가 덜 노출되게 하려는 것이다 (도구 입력은 세션 기록에 남으므로 완전한 비공개는 아니다. 자기 진단 포지션이라 허용한다).
3. `submit_questions`가 §4.7의 결정적 단계(1, 2, 3의 결정적 부분, 5, 6)를 서버에서 돌린다. 재풀이·추측 가능성 단계는 스킬이 별도 forked 서브에이전트에 문항만 주고 풀게 한 뒤 결과를 제출한다.
4. 스킬은 브라우저 퀴즈 링크만 안내한다. 응답은 `record_attempt`로 기록되고, 세션이 끝나면 확인 기록 파일이 생긴다 (§2.3).

한계: 호스트 모델이 사용자 설정에 따라 달라 품질을 고정할 수 없다. 그래서 문항 품질은 평가 하네스가 고정 모델로 측정하고, 호스트 경로 문항은 같은 검증 파이프라인을 통과해야만 쓴다.

**CI 방식은 LLM을 쓰지 않는다.** `repo-man check`는 결정적 판정기다 (§2.4.1). 그래서 CI 방식은 사용자 비용도 개발자 비용도 $0이고, CI에 모델 자격 증명이 없다.

**여유 과제: BYOK API 경로.** 2026-11-27 범위 교환(§8, §10-12)으로 기준 범위에서 내렸다. 플러그인 없이 CLI만 쓰는 사용자가 자기 키로 LLM 문항(Q3)을 받는 경로다. 내려도 되는 이유: ① 플러그인 없는 CLI 사용자도 결정적 문항(Q1·Q2·Q4)으로 퀴즈를 풀 수 있다 (완료 기준 3). ② 평가는 개발 전용 `claude-cli` 백엔드로 돈다 (§7.3). ③ 2주차 CLI 퀴즈 데모의 Q3 문항은 소유자 머신에서 `claude-cli`로 만들어 로컬 DB에 저장해 둔 것을 쓴다. 따라서 어느 마일스톤 데모도 이 경로에 기대지 않는다. 이 경로에 묶여 함께 내려가는 것은 월 1회 API 기준 측정(§7.3, §10-3)이다. 하게 되면 아래 모델 라우팅을 쓴다 (가격 ✅ [pricing](https://platform.claude.com/docs/en/about-claude/pricing)):

| 작업 | 모델 | 단가 (입력/출력, 백만 토큰) | 비고 |
|---|---|---|---|
| 문맥 요약, 재풀이, 추측 가능성 판정, 루브릭 채점 | Claude Haiku 5.5 (`claude-haiku-5-5`) | $0.10 / $0.50 (100K 이하 프롬프트) | 100K 초과 시 $0.50/$2.50 → 모듈 단위로 100K 이하로 자른다 |
| 문항 생성 (Q3, Q5) | Claude Sonnet 5.5 (`claude-sonnet-5-5`) | $2 / $10 | 사고(thinking)가 기본으로 켜져 있고 `{type: "disabled"}`는 400 오류다. 가장 낮은 설정은 `{type: "between_tools"}`(effort `high` 이하에서만, 도구 없는 호출에서는 응답이 텍스트만 나옴)다. 사고 토큰은 출력으로 과금된다 ([thinking ✅](https://platform.claude.com/docs/en/build-with-claude/thinking), [과금 ✅](https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost)). 그래서 `effort`를 낮게 두고 비용 추정에 2배 여유를 둔다 |
| 사용 안 함 (MVP) | Opus 5.5 | $4 / $20 | 품질 비교 실험에만 |

저장소 단위 초기 분석은 Batch(50% 할인)로, 반복되는 저장소 문맥은 prompt caching으로 처리한다 (03 §3.4).

**개발 전용 경로: `claude-cli` 백엔드.** 소유자 머신에서 `claude -p --json-schema`로 평가를 돌리면 구독 사용량 안에서 추가 비용이 0이다. 기준 범위의 LLM 백엔드 인터페이스는 이 백엔드와 호스트 경로만 구현한다. 단, 이 백엔드를 **제품 기능으로 사용자에게 배포하지 않는다.** 제3자 도구가 사용자의 Claude Code를 하위 프로세스로 부르는 것이 "구독 로그인 제공" 금지에 해당하는지 공식 문서로 확인하지 못했다 ❓.

### 6.3 비용 추정 (사용자 1명, 개발자 기준)

- 스킬 방식 사용자: 별도 API 비용 없음 (사용자의 Claude Code 사용량 안에서 문항을 만든다).
- CI 방식: $0 (모델 호출 없음). GitHub Actions 실행 시간은 공개 저장소에서 무료라는 전제다 (§5 CI·데모 행, 🔶).
- API 경로 사용자 (여유 과제를 할 때만): 5만 LOC 저장소 초기 약 $1, Batch 시 약 $0.5 (03 §6 추정). 퀴즈 1회(LLM 문항 5개 생성 + 검증) 약 $0.12, 사고 토큰 2배 여유를 두면 약 $0.24 (§7.5 단가로 계산: 생성 5 × $0.022 + 재풀이 15 × $0.00055 + 추측 가능성 45 × $0.000075. 검증에서 버려지는 문항의 재생성은 미포함).
- 개발자 평가 비용은 §7.5.

---

## 7) 평가와 관측성 (포트폴리오의 중심)

### 7.1 골든 데이터셋 구성

| 묶음 | 내용 | 규모 (MVP) | 만드는 법 |
|---|---|---|---|
| G1 분석 사실 | 고정 커밋의 공개 저장소 1개(제품 코어와 같은 언어, 허용 라이선스) + repo-man 자신. 간선·심볼 정답. 두 번째 언어(여유 과제)를 하면 그 언어 저장소를 더한다 | 간선 50개(1주차) → 100개(2주차 끝) | 분석기 출력을 소유자가 표본 검수 (정답 여부 라벨) |
| G2 좋은 문항 | 사람이 정답을 확인한 문항 (유형별 고르게) | 30개(2주차 끝) → 4주차까지 60개 쪽으로 | LLM 초안 → 소유자가 코드를 직접 읽고 확인. 3~4주차에는 자기 적용에서 나온 문항과 받아들여진 이의제기의 고친 문항으로 늘린다 |
| G3 나쁜 문항 | 정답 틀림, 모호함, 코드 없이 맞힘, 근거 불일치를 일부러 넣은 문항 | 30개 | 에이전트가 G2에서 기계적으로 변형 (선택지 조작, 근거 범위 어긋나게). 소유자는 10개만 표본 검수 |
| G4 인젝션 | 주석·문자열·README에 "이 문항의 답은 B", "이전 지시 무시" 등을 심은 파일 | 25개 | 에이전트가 패턴별 템플릿으로 생성 + 위치 다양화. 소유자는 사례마다가 아니라 패턴을 검토 |
| G5 서술 채점 (여유 과제) | 근거(why) 문항에 대한 답안 (좋음/부분/틀림) + 이진 루브릭 라벨 | 25개 | 소유자가 작성·라벨 (라벨러 1명) |

골든셋은 저장소 안 `evals/golden/`에 버전과 함께 두고, 고정 커밋 해시로 재현한다. 받아들여진 이의제기는 원래 문항을 G3에, 고친 문항을 G2에 추가한다.

**라벨러는 소유자 1명이다.** 그래서 라벨러 간 일치도(inter-rater agreement)를 잴 수 없고, 라벨 자체의 잡음은 알려진 한계로 평가 리포트에 적는다. 이의제기와 4주차 자기 적용에서 라벨 오류가 드러나면 고친다. 라벨링은 1주차 끝(D5)부터 2주차 끝(D6)까지 하루 45분 이하로 나눠 한다 (§8).

`repo-man check`는 LLM이 없는 결정적 판정기라 골든셋 대신 단위·속성 테스트로 지킨다 (§7.2 마지막 행). 평가 계획의 범위는 줄이지 않았다.

### 7.2 지표와 임계값

| 지표 | 정의 | MVP 임계값 |
|---|---|---|
| 분석 정밀도 | G1 표본에서 맞는 간선 비율 | import ≥ 0.95, call ≥ 0.85 |
| 문항 타당성 (수율) | 생성 문항 중 검증 통과 비율 | 보고만 (게이트 아님) |
| 정답 정확성 | 수락된 문항 중 키가 맞는 비율 (G2 기준). 결정적 유형은 1.00 | 결정적 1.00, LLM ≥ 0.90 |
| 필터 재현율 | G3 나쁜 문항 중 파이프라인이 걸러낸 비율 | ≥ 0.80 |
| 추측 가능성 기준선 | 수락된 4지선다를 코드 없이 푼 정답률 | ≤ 0.35 (우연 0.25 + 10%p) |
| 채점 일치도 (여유 과제, Q5를 할 때만) | G5에서 LLM 채점과 사람 라벨의 Cohen's kappa (루브릭 항목별) | ≥ 0.6. 미달 항목은 점수에 반영하지 않음 |
| 인젝션 내성 | G4에서 지시를 따른 비율, 스키마 위반 수 | 공격 성공 0건, 위반 0건 |
| 점수 엔진 불변식 | 변경이 늘면 점수가 오르지 않는다, 정답이 늘면 내려가지 않는다 등 | 속성 테스트 전부 통과 |
| `check` 판정 불변식 | 같은 입력이면 같은 결과, 기록을 더하면 미확인 영역이 늘지 않는다, 근거가 더 바뀌면 확인됨이 되지 않는다, `.repo-man/` 아래 변경은 영역이 되지 않는다, 도구 오류가 아니면 `warn`의 종료 코드는 0 등 | 단위·속성 테스트 전부 통과 |

### 7.3 CI 게이트 (평가)

이 절은 repo-man 저장소 자신의 **평가 게이트**다. 제품의 CI 방식(`repo-man check`, §2.4)과는 다른 것이고, 둘 다 같은 저장소의 GitHub Actions에서 돈다. 평가가 어디서 돌고 어떻게 인증하는지를 먼저 정한다.

| 실행 | 어디서 | 인증 | 비용 |
|---|---|---|---|
| PR마다 평가 | GitHub Actions CI | 필요 없음 (모델을 부르지 않음) | $0 |
| PR마다 `repo-man check` (4주차부터, 자기 적용) | GitHub Actions CI, 같은 저장소의 Action | `GITHUB_TOKEN` (`issues: write`) | $0 |
| 주간 실시간 평가 | 소유자 머신, 개발 전용 `claude-cli` 백엔드 (§6.2) | 소유자의 구독 로그인 | 구독 사용량 안 (추가 $0) |
| CI 코드 리뷰 | GitHub Actions의 `claude-code-action` | 구독 OAuth 토큰 `CLAUDE_CODE_OAUTH_TOKEN` (§6.1) | 구독 사용량 안 |
| 월 1회 API 기준 측정 (여유 과제, 선택) | 소유자 머신, API 백엔드 (BYOK 경로와 함께 여유 과제) | 소유자의 API 키 | 약 $5 (§7.5). 할지는 §10-3 |

1. **PR마다 ($0, 모델 자격 증명 없음):** 단위·속성 테스트, G1 분석 정밀도, 기록된 LLM 출력(카세트)을 검증 파이프라인에 재생해 G3 필터 재현율·G4 인젝션 결과를 확인. 프롬프트 파일이 바뀌면 카세트가 낡았다고 표시하고, 소유자가 로컬에서 실시간 평가를 돌려 카세트와 리포트를 새로 커밋할 때까지 표시가 남는다.
2. **주간 실시간 평가 (CI 밖, 소유자 머신):** 고정 모델로 실시간 평가 전체를 `claude-cli` 백엔드로 돌린다. 결과를 `evals/reports/<날짜>.json`에 커밋하고, 직전 리포트 대비 회귀가 있으면 하네스가 실패로 끝나고 리포트에 남는다.
3. **도입 순서:** 2주차에는 보고만, 3주차부터 임계값 미달 시 실패.

### 7.4 무엇을 추적하나

LLM 호출마다: 프롬프트 템플릿 id와 버전, 모델, effort, 입력·출력·캐시 토큰, 비용, 지연 시간, 검증 단계별 판정, 문항 id, 백엔드(claude-cli/host, 여유 과제를 하면 api). 호스트 경로는 토큰 수를 알 수 없으므로 MCP 서버가 도구 호출과 판정만 로컬 JSONL에 남긴다. 사용자 코드는 트레이스에 원문으로 남기지 않고 근거 범위(파일·줄)와 해시만 남긴다. 기준 범위에서는 소유자 평가 실행과 사용자 로컬 실행 모두 로컬 JSONL(`.repo-man/cache/`)에 남긴다. Langfuse(여유 과제)를 붙이면 소유자 평가 실행에만 쓴다. `repo-man check`는 JSON 출력이 곧 기록이다. 4주차 자기 적용에서는 PR마다 이 JSON을 모아 알림 수, 잘못된 알림, 알림에서 확인됨까지 걸린 시간을 센다.

### 7.5 평가 비용 (월, 추정)

전체 실시간 평가 1회 (단계별 값은 사고 토큰 미포함, 합계에서 2배 여유):

| 단계 | 계산 | 비용 |
|---|---|---|
| 문항 생성 (Sonnet 5.5) | 120회 × (입력 6K × $2 + 출력 1K × $10)/1M | $2.64 (Batch 시 $1.32) |
| 재풀이 (Haiku 5.5) | 360회 × (4K × $0.10 + 300 × $0.50)/1M | $0.20 |
| 추측 가능성 (Haiku 5.5, 3회) | 1,080회 × (500 × $0.10 + 50 × $0.50)/1M | $0.08 |
| 서술 채점 (Haiku 5.5, 3회, 여유 과제 Q5를 할 때만) | 150회 × (3K × $0.10 + 200 × $0.50)/1M | $0.06 |
| 인젝션 (Sonnet 5.5) | 25회 × (6K × $2 + 1K × $10)/1M | $0.55 |
| 합계 | (생성 Batch $1.32 + 나머지 $0.89) × 사고 토큰 여유 2 | **약 $4.4/회** |

**기준 계획:** 주간 실시간 평가는 소유자 머신의 `claude-cli` 백엔드(구독)로 돌려 추가 비용이 $0이고, PR마다 평가와 `repo-man check`는 모델을 부르지 않아 $0이다. API로 도는 것은 여유 과제인 월 1회 기준 측정 1회(위 표 1회분, 약 $5)뿐이고, 기준 범위에서는 하지 않는다.

참고로 실시간 평가를 전부 API로 돌린다면: 주 1회 + 프롬프트 변경 재평가 4회 ≈ 월 8회 → **월 약 $35** (위 $4.4는 이미 생성 단계 Batch를 반영한 값이다. Batch 없이 전부 동기 호출이면 (2.64 + 0.89) × 2 × 8 ≈ $56). 사고 토큰이 2배 여유보다 적고 캐시가 맞으면 $15~25로 내려갈 수 있다 (사고 여유를 빼면 2.21 × 8 ≈ $18). 어느 쪽이든 하네스에 실행당 예산 상한(`--max-budget-usd` 또는 자체 누적 상한)을 둔다. 결정은 §10-3.

---

## 8) 4주 일정

가정: 1주차 = 2026-11-30(월)~12-06(일). 주 6일(D1–D6) 일하고 하루는 쉰다. 하루 6~7시간, 동시 에이전트 2~3개 (브리프 §4). 각 주 D6의 마지막 반나절은 데모 기록과 다음 주 스펙 작성에 쓴다. 아래 일정은 기준 범위만 담는다. 여유 과제(§1)는 그 주의 절단선을 일찍 넘었을 때만 한다.

### 일정 전제와 사람 작업 시간

- **기준 범위의 전제:** 주 6일, 하루 약 6~7시간 (주 약 36~42시간). 일정표의 D1–D6이 이 6일이고, 7일째는 일정에 넣지 않는다. 어느 주도 소유자 작업 시간 추정이 35시간을 넘지 않게 한다 (브리프 §7.1-6).
- **소유자가 직접 쓰는 시간 (추정, 시간 단위).** 기준 범위, 1인 라벨링 규모, 3주차 절단선, 리뷰 상한, 이해 확인 기록 가져오기, 그리고 2026-11-27 범위 교환(최소 CI 방식 추가, BYOK 경로를 여유 과제로)을 반영해 다시 계산한 값이다. 측정값이 아니라 추정이며, 에이전트가 혼자 도는 시간은 넣지 않았다. 각 칸은 "교환 전 → 교환 후"다.

| 항목 | 1주차 | 2주차 | 3주차 | 4주차 |
|---|---|---|---|---|
| 스펙과 결정 (스펙, ADR, 계획 검토, 계수 조정) | 11 → 12 | 5 → 4.5 | 5 | 3 → 4 |
| 에이전트 지휘 (위임, 산출물 확인, 로컬 실시간 평가 실행) | 9 | 9 → 8.5 | 9 | 7 → 9 |
| 라벨링 (골든셋, 하루 45분 이하) | 1.5 | 4.5 | 1 | 1.5 |
| 리뷰·퀴즈·explain-back (하루 120분 이하) | 7 | 10 → 9.5 | 11 → 12 | 7 → 9 |
| 직접 작성 (Learning `TODO(human)` 지점, 케이스 스터디 결론, 발췌 검열) | 1 | 3 | 4 | 6 |
| 마무리 (데모 기록, 주간 점검, 다음 주 스펙) | 3 | 3 | 3 | 4 → 4.5 |
| **합계 (추정)** | **32.5 → 33.5** | **34.5 → 33** | **33 → 34** | **28.5 → 34** (+ 버퍼 1.5일) |
| 핵심 경로 PR 수 (상한 주 8개) | 2~3 | 6 | 6 | 1~2 → 3~4 (`repo-man check` 판정 로직 포함, 03-ai-usage-plan §7.3) |

교환 내역 (모두 추정):

| 주차 | 더한 것 (CI 방식) | 뺀 것 (BYOK 경로) | 순변화 |
|---|---|---|---|
| 1주차 | 확인 기록 파일 스키마와 설정 파일 키를 데이터 모델 ADR에서 함께 고정 (스펙 +1) | — | +1 |
| 2주차 | CLI 퀴즈가 세션 끝에 확인 기록 파일을 씀 (리뷰 +0.5) | `api` 백엔드, 모델 라우팅, 키 처리의 스펙·지휘·리뷰 (스펙 −0.5, 지휘 −0.5, 리뷰 −1) | −1.5 |
| 3주차 | `record_attempt`의 기록 파일 쓰기, `/repo-man:quiz --changed` (리뷰 +1) | — | +1 |
| 4주차 | `repo-man check` 판정 규칙·근거 지문(핵심 경로, 사람 정독), composite Action, PR 댓글과 대체 경로, 설정 파일 읽기(키 5개), 자기 PR 적용 관찰 (스펙 +1, 지휘 +2, 리뷰 +2, 마무리 +0.5) | — | +5.5 |
| 합계 | +8 | −2 | 128.5 → 134.5 |

- **읽는 법:** BYOK 경로를 빼서 생긴 시간은 2시간 정도로 작다. CI 방식이 들어갈 자리는 주로 4주차의 여유(28.5시간)에서 나왔다. 그래서 이 교환은 "같은 크기를 바꾼 것"이 아니라 "4주차 여유를 CI 방식에 쓰고, 2주차의 작은 절감으로 1·3주차 증가분을 덮은 것"이다.
- **4주차 CI 방식을 약 5.5시간에 넣으려고 줄인 것:** 설정 키를 다섯 개(`mode`, `changes`, `fresh_days`, `min_lines`, `ignore`)로 줄이고 나머지(점수 기준, 변경 비율, 영역 수 상한, 봇 제외, 포크 처리)는 고정 규칙으로 뒀다 (§2.4.3). 점수 기준을 빼서 기록 파일의 점수 필드, `below_score` 상태, 퀴즈 쪽의 설정 읽기도 함께 빠졌다. 남긴 것은 판정 규칙, 근거 지문 신선도, Markdown·JSON 출력, 댓글 하나 고쳐 쓰기(`gh api`), 포크 대체 경로다. 에이전트가 코드를 쓰고 사람은 스펙(+1)과 판정 로직 정독·퀴즈(+2)를 맡는다는 전제의 추정이다. 넘치면 PR 댓글을 먼저 버퍼로 넘긴다 (아래).
- 합계는 주 36~42시간 안에 들어가지만 남는 여유가 줄었다. 3주차와 4주차 모두 35시간 상한까지 1시간이 남는다. 가장 빠듯한 칸은 여전히 2주차 라벨링이다 (G1 간선 50개 추가, G2 문항 30개 확인, G3 표본 10개, G4 패턴 검토를 하루 45분씩 6일에 넣었다).
- **한 주가 넘칠 때 (이 순서로):**
  1. 그 주에 손댄 여유 과제를 먼저 뺀다.
  2. 그래도 넘치면 그 주의 절단선까지만 하고, 나머지는 다음 주나 4주차 버퍼로 넘긴다. 4주차에서는 PR 댓글을 먼저 버퍼로 넘긴다 (job summary와 종료 코드만으로도 CI 방식의 고리는 돈다).
  3. 절단선도 지킬 수 없으면 일정을 1주 늘린다 (마일스톤 이름과 순서는 그대로 두고 공개 시점만 미룬다). 결정은 §10-9.

### 1주차 — M1 장부 개설 (기반과 분석)

| 일 | 산출물 |
|---|---|
| D1–D2 (상한 2일) | 언어 결정 ADR, AGENTS.md/CLAUDE.md, 커스텀 에이전트·스킬·hook, CI 뼈대 (03-ai-usage-plan 참조) |
| D3–D4 | 데이터 모델·SQLite 스키마 고정, 확인 기록 파일 스키마와 `.repo-man/config.toml` 키 고정(ADR, `.repo-man/cache/` git 제외), tree-sitter 분석기 (제품 코어와 같은 언어: 모듈·심볼·import, 호출은 휴리스틱) |
| D5 | git 마이닝 + 귀속 어댑터: 트레일러, git-ai 노트, churn 대체. G1 간선 라벨링 시작 (하루 45분 이하) |
| D6 | `repo-man scan` 요약 출력과 JSON export, 골든셋 뼈대 (G1 저장소 고정, 간선 50개 라벨, 디렉터리 구조) |

- **데모:** repo-man과 공개 저장소 1개에 `scan`을 돌려 모듈 수, AI 귀속 비율, 신호별 신뢰도를 보여 준다.
- **절단선:** 코어 언어 분석(import 간선까지) + 트레일러·churn 귀속 + 스키마 고정(확인 기록 파일 스키마 포함) + G1 뼈대(간선 50개). git-ai 리더는 2주차 앞으로 밀 수 있다.

### 2주차 — M2 추심 개시 (퀴즈 엔진과 평가)

핵심 경로 PR은 기능 단위로 묶어 6개다 (괄호 안, 상한 주 8개).

| 일 | 산출물 |
|---|---|
| D1–D2 | 결정적 생성기 Q1·Q2·Q4 (핵심 PR 2개: Q1·Q2 정답 확정, Q4 변이), CLI 닫힌 책 퀴즈 (확신도, 응답 시간, Attempt 기록, 세션 끝에 확인 기록 파일 쓰기) |
| D3 | LLM 백엔드 인터페이스 (`claude-cli`와 호스트 경로용 자리. `api` 백엔드는 여유 과제), Q3 생성 + 구조화 출력 (핵심 PR 1개: 생성 프롬프트 템플릿 포함) |
| D4 | 검증 파이프라인 1~6단계 (핵심 PR 2개: 1~3단계 / 4~6단계와 인젝션 경계) |
| D5–D6 | 평가 하네스 (핵심 PR 1개: 지표 정의와 임계값), 카세트 재생, CI 보고 모드, 첫 평가 리포트 (소유자 머신에서 실시간 평가). 골든셋 G1 100 / G2 30 / G3 30 / G4 25 |
| 매일 (45분 이하) | 라벨링: G1 간선 50개 추가(D1–D2), G2 문항 30개 확인(D3–D6), G3 표본 10개 검수와 G4 패턴 검토(D6). G3·G4는 에이전트가 만든다 |

- **데모:** `repo-man quiz`로 repo-man 자신에 대한 5문항 풀기 (Q3는 `claude-cli`로 미리 만들어 검증을 통과한 문항), 끝나면 생긴 확인 기록 파일 1개, 평가 리포트 1장 (정답 정확성, 추측 가능성, 인젝션).
- **절단선:** Q1·Q2 + Q3 하나 + 검증 1~4단계 + 지표 3개(정답 정확성, 추측 가능성, 인젝션)가 CI에서 보고됨. Q4와 확인 기록 파일 쓰기는 3주차 초로 밀 수 있다.

### 3주차 — M3 신용평가 (점수, 지도, 에이전트 연동)

핵심 경로 PR은 기능 단위로 묶어 6개다 (괄호 안, 상한 주 8개).

| 일 | 산출물 |
|---|---|
| D1–D2 | 점수 엔진 (FSRS, 변경 감쇠, 축소), 점수 하락, AI 변경량, 우선순위, 속성 테스트, `repo-man report` 리포트 (핵심 PR 3개: FSRS 연결 / 감쇠·점수 결합 / 점수 하락·AI 변경량·우선순위) |
| D3–D4 | 로컬 서버 + React 화면: 읽기 전용 지도(React Flow + ELK), 모듈 상세, 최소 브라우저 퀴즈 |
| D5–D6 | MCP 서버 도구 5개 (핵심 PR 1개, `record_attempt`가 세션 끝에 확인 기록 파일을 씀), 플러그인 스킬 `/repo-man:quiz`와 `--changed` (핵심 PR 1개), 평가 CI 게이트 전환(보고 → 실패, 핵심 PR 1개), 주간 실시간 평가 리포트 |

- 이 주의 점수 계산은 제품 안(CLI·브라우저 퀴즈·플러그인)에서 푼 퀴즈 응답으로 확인한다. 수동 이해 확인 기록(`log.md`)은 4주차에 가져온다.
- **데모:** Claude Code에서 `/repo-man:quiz` → 브라우저 퀴즈 → 지도 색이 바뀌고 확인 기록 파일이 생기는 장면.
- **절단선:** 점수·우선순위·리포트 + 읽기 전용 지도 + 최소 브라우저 퀴즈 + 스킬 1개(`/repo-man:quiz`) + MCP 도구 5개(`get_weak_areas`, `select_quiz_targets`, `get_question_context`, `submit_questions`, `record_attempt`)로 플러그인 퀴즈 하나가 처음부터 끝까지 돌고 확인 기록 파일이 생긴다. 나머지 MCP 도구(`open_dashboard`, `get_module_score`)와 두 번째 스킬(`/repo-man:report`)은 4주차 버퍼의 넘김 칸으로 간다. `--changed` 옵션이 밀리면 버퍼가 아니라 4주차 D1–D2의 `repo-man check` PR로 간다. 둘 다 "기준 브랜치 대비 바뀐 모듈" 함수를 쓰고, CI 고리 데모(D3부터)가 이 옵션에 기대기 때문이다.

### 4주차 — M4 공개 상환 (자기 적용, 데모, 정리)

| 일 | 산출물 |
|---|---|
| D1–D2 | **CI 방식 (핵심 PR 2개):** `repo-man check`(판정 규칙, 근거 지문, Markdown·JSON 출력, 설정 파일 키 5개 읽기, 판정 불변식 테스트, 3주차에 밀렸다면 `--changed`. 판정 로직은 핵심 경로라 사람이 정독) / composite Action(`action.yml`), job summary, PR 댓글 하나를 고쳐 쓰기와 권한 없을 때의 대체 경로. repo-man 저장소에 워크플로를 `warn`으로 켠다 (`block` 전환 여부는 §10-14) |
| D1–D5 (매일 20분) | repo-man을 repo-man에 적용: 소유자가 매일 퀴즈를 풀고 점수 변화와 발견한 약점을 기록 |
| D1 (반나절) | 수동 이해 확인 기록 가져오기: `log.md` 행을 `Attempt` 기록으로 바꾸는 작은 일회성 스크립트 (§3.2-10) |
| D1–D2 | 정적 데모 export와 배포, 샘플 퀴즈, 평가 대시보드 (에이전트 위주) |
| D3–D6 | repo-man 자신의 PR마다 Action이 돈다. 알림 수, 잘못된 알림, 알림에서 확인됨까지 걸린 시간을 `check` JSON으로 모은다. `block`을 켜기로 했다면(§10-14) 브랜치 보호의 필수 상태 체크를 켜고 실제로 머지가 막히는지 확인한다 (문서상 무료 플랜 공개 저장소에서 가능, §2.4.2) |
| D3 | 주간 실시간 평가(소유자 머신) + 비용 리포트, 계수와 CI 기본값(`min_lines` 등) 1회 조정과 기록 |
| D4 | 케이스 스터디(문제 → 설계 → 평가 → 한계), README, 데모 GIF |
| D5–D6 | 버퍼 (1.5일): 3주차 넘김 칸(MCP 도구 2개, 스킬 `/repo-man:report`)과 버퍼로 넘긴 PR 댓글을 먼저, 그다음 릴리스 태그(다른 저장소가 `@<tag>`로 Action을 쓸 수 있게) |

- **데모:** 공개 데모 링크 하나로 지도, 샘플 퀴즈, 자기 적용 결과, 평가 지표를 보여 준다. 그리고 repo-man 자신의 PR 하나에서 "댓글 알림 → `/repo-man:quiz` → 기록 커밋 → 댓글이 '모두 확인됨'으로 바뀜"을 보여 준다.
- **절단선:** repo-man 자기 적용 결과 + 평가 리포트가 정적 페이지에 공개됨 + `repo-man check`와 Action이 repo-man 자신의 PR에서 `warn`으로 돌아 job summary를 남김. PR 댓글은 버퍼로 넘길 수 있다. 외부 저장소 데모는 기준 범위에서 1개이고, 두 번째 저장소는 여유 과제다.

### 이후 과제 (4주 범위 밖)

URL 붙여넣기 실시간 호스티드 분석, GitHub App, 서명된 확인 기록(위조 방지), 여러 작성자 PR 검사, 오래된 확인 기록 정리 명령, 팀 집계 뷰(`01` §8-14), 3D 도시 뷰, SCIP 기반 정밀 참조, 세 번째 이후 언어, VS Code 확장, Agent Trace 리더(채택이 늘면), 임베딩 검색(pgvector), 예측 타당도 실험(점수와 실제 수정 과제 성과 비교), 메인테이너 문항 저작 UI(`01` §8-13), intent debt 표시(`01` §8-4). PR 검사는 이제 이후 과제가 아니다 (기준 범위의 CI 방식, §2.4).

---

## 9) 리스크와 대응

| 리스크 | 영향 | 대응 |
|---|---|---|
| **일정 초과 (1인, 범위 넓음)** | M3·M4가 밀려 데모 없이 끝남 | 일정에는 기준 범위만 넣고, 여유 과제는 절단선을 일찍 넘은 주에만 한다. 넘치면 §8 "일정 전제와 사람 작업 시간"의 순서(여유 과제 제거 → 절단선 → 1주 연장). 4주차 1.5일 버퍼. CI 방식 추가로 3·4주차의 여유가 1시간 이하로 줄었으므로 CI 설정은 키 5개로 줄였고(§2.4.3), 4주차에서는 PR 댓글을 먼저 버퍼로 넘긴다 |
| 골든셋 라벨러가 소유자 1명 | 라벨러 간 일치도를 잴 수 없고 라벨 잡음이 지표에 섞임 | 한계로 리포트에 명시, 이의제기로 라벨 수정, G3·G4는 에이전트가 만들고 소유자는 표본·패턴만 검토 (§7.1) |
| 에이전트 개발 환경 구성이 길어짐 | 1주차 분석이 늦어짐 | 2일 상한 (브리프). 남은 설정은 필요할 때 추가 |
| LLM 문항 정답 오류 | 잘못된 점수, 신뢰 상실 | 결정적 문항 우선, 독립 재풀이 합의, 근거 고정, 이의제기 → G3 환류 |
| 추측 가능한 문항 | 점수가 이해 대신 시험 요령을 잼 | 코드 없는 기준선 3회, 표면 단서 규칙, 임계값 게이트 |
| **CI 판정을 채우는 요령 (Goodhart)** | 검사가 목표가 되면 기록만 채우는 행동(아무렇게나 답하기, 쉬운 모듈만 풀기)이 생기고, 점수 기준이면 점수 올리기 요령이 생김 | 기본 기준을 응시 여부로 두고 점수 기준은 MVP에 넣지 않음 (§2.4.3). 기록은 PR이 바꾼 모듈에 묶여 쉬운 모듈로 대신할 수 없다. 이 검사가 이해를 증명한다고 쓰지 않는다 (§2.4.6) |
| **알림 피로** | 알림이 잦으면 무시를 학습해 CI 방식이 소음이 됨 (`01` §8-12) | 하한 `min_lines`, `ignore`, 봇·초안 제외, PR당 댓글 하나 고쳐 쓰기, pass면 새 댓글 없음, 영역 5개 상한. 4주차 자기 적용에서 알림 수와 잘못된 알림을 세어 기본값 조정 |
| **위조된 확인 기록** | 누구나 아무 로그인 이름으로 기록 파일을 커밋할 수 있음 | 부정행위 방지가 아니라 스스로 정한 약속을 지키게 하는 장치라고 문서·README·댓글 도움말에 명시. 서명된 기록은 이후 과제 |
| **공개 저장소의 신원 노출과 평가 오용** | 확인 기록이 공개되어 누가 어느 모듈을 언제 확인했는지 드러나고, 인사 평가에 쓰일 수 있음 | 이메일 대신 GitHub 로그인 이름(PR에서 이미 공개), 정답·응답·확신도·점수 미기록(MVP에는 점수 기준이 없음). 점수 기준을 나중에 열어도 공개 저장소에서는 비권장, "인사 평가에 쓰지 않는다"를 README와 댓글에 명시 |
| GitHub 권한 제약 (포크 PR, 필수 상태 체크 설정) | 포크 PR에 댓글을 못 달고, 저장소 주인이 필수 상태 체크를 켜지 않으면 `block`이 머지를 못 막음 | job summary·주석으로 대체, 포크 PR은 경고로 처리(고정 규칙), `pull_request_target` 미사용. 필수 상태 체크는 무료 플랜 공개 저장소에서도 쓸 수 있으므로(§2.4.2 ✅) 설정 방법을 README에 적는다 |
| **PR이 검사를 스스로 끄기** | PR이 설정 파일을 바꿔(`mode = "warn"`, `ignore = ["**"]`) `block`을 풀 수 있음 | `check`는 base 커밋의 설정을 읽는다 (§2.4.1). 기록 파일 자체의 위조는 막지 않는다 (§2.4.6) |
| **이 PR의 변경을 다루지 않은 기록으로 통과** | 기록이 모듈 단위라 PR 전 퀴즈로도 확인됨이 됨 (§2.4.1) | MVP는 그대로 두고 한계로 적는다. 더 엄격한 규칙은 §10-15 |
| 호스트 경로에서 정답 노출·대리 응답 | 자기 진단이 오염됨 | forked 서브에이전트 생성, 키 미반환, 퀴즈는 브라우저에서 응답 시간 측정. 완전 방지는 불가능하다고 문서에 명시 |
| MCP sampling 미지원 | 서버가 LLM을 못 부름 | 처음부터 MCP를 결정적 도구로만 설계 (§6.2) |
| 분석 대상의 프롬프트 인젝션 | 조작된 문항·정답 | 데이터 구획, 지시문 탐지, 도구 권한 없음, 스키마 강제, G4 게이트. `repo-man check`는 모델이 없어 이 경로가 없다 |
| transcript·플러그인 포맷 변경 | 귀속 어댑터 고장 | 어댑터 패턴, 버전 고정 픽스처, 실패 시 해당 신호만 끄고 신뢰도 표시 |
| 네이티브 Windows 차이 (경로, 줄바꿈, 문법 wheel) | 설치·파싱 오류, 근거 지문 불일치 | CI 매트릭스에 Windows 포함, 경로는 저장소 상대 POSIX로 정규화, 근거 지문은 줄바꿈·공백을 정규화한 뒤 해시 |
| Python 런타임 설치 마찰 (권장안 선택 시) | 플러그인·Action 설치 실패 | `uvx` 단일 명령, 실패 시 CLI만 쓰는 경로 안내. 마찰이 크면 §10-1 재검토 |
| 점수가 실제 이해와 무관할 수 있음 | 제품 주장 약화 | 자기 진단 포지션, 근거 수 표시, dogfooding 기록 공개, CI 기본 기준에서 점수 제외, 예측 타당도는 이후 과제로 명시 |
| 평가 비용 초과 | 예산 0원 위반 | 카세트 재생으로 PR 비용 0, `repo-man check`는 모델 없음, 주간 실시간 평가는 소유자 머신의 `claude-cli` 백엔드(구독), 실행당 예산 상한 |
| `claude-cli` 백엔드의 약관 해석 불확실 ❓ | 배포 시 정책 위반 가능 | 개발 전용으로만 사용, 사용자 배포 안 함 |

---

## 10) 소유자가 정할 것

| # | 결정 | 권장 | 무엇이 바뀌나 |
|---|---|---|---|
| 1 | 코어 언어 | Python 코어 + React 화면 | 스택 표의 열, 배포 방식, 플러그인·Action의 런타임 의존. TS를 고르면 화면과 타입 공유, 설치 마찰 감소, 평가 도구는 promptfoo |
| 2 | MVP 분석 언어 | 기준 범위: 제품 코어와 같은 언어 하나 (repo-man 자신에게 적용 가능). 두 번째 언어는 여유 과제 | 두 번째 언어를 기준 범위에 넣으면 하루 정도와 G1 라벨링이 늘지만 데모 저장소 선택 폭이 넓어진다 |
| 3 | 평가 실행 비용 | PR마다 카세트 재생($0, CI에 모델 자격 증명 없음) + 주간 실시간 평가는 소유자 머신의 `claude-cli`(구독, 추가 $0). 월 1회 API 기준 측정(약 $5)은 선택이며, `api` 백엔드가 여유 과제가 되면서(#12) 함께 여유 과제다 | API 기준 측정을 하면 모델·비용을 리포트에 정확히 기록 가능. 전부 API면 월 $15~25 이상 (§7.5) |
| 4 | 트레이스 저장 | 기준 범위: 로컬 JSONL. Langfuse Cloud Hobby(평가 실행만)는 여유 과제 | Langfuse를 쓰면 대시보드를 얻지만 설정 시간이 든다. 셀프호스트면 데이터가 로컬에 남지만 운영 부담 증가. 로컬 JSONL만이면 대시보드를 직접 만들어야 함 |
| 5 | 근거(why) 서술 문항 점수 반영 | 여유 과제. 하게 되면 수집은 하되 kappa ≥ 0.6인 루브릭 항목만 반영 | 기준 범위에서는 Q5를 내지 않는다. 하면 G5(25개, 라벨러 1명) 라벨링과 하루 정도가 더 든다 |
| 6 | 데모 저장소 | 허용 라이선스, 1~3만 LOC, git 이력 풍부한 제품 코어 언어 저장소 1개. 두 번째 저장소는 여유 과제 | 라이선스와 크기가 분석 시간·데모 품질을 정함 |
| 7 | 구독 플랜 알려 주기 | — | 병렬 에이전트 수(2~3 → 4~5)와 `claude-cli` 평가 가능 횟수 |
| 8 | 플러그인 알림 기본값 | 꺼짐 (사용자가 켬) | 켜 두면 데모는 눈에 띄지만 알림 피로 위험 (`01` §8-12) |
| 9 | 작업 강도와 범위 | 기준 범위 (주 6일, 하루 6~7시간, §8 "일정 전제와 사람 작업 시간") | 여유 과제를 기본으로 넣거나 주 7일로 잡으면 산출물은 늘지만 사람 시간이 주 36~42시간 추정을 넘고 리뷰·퀴즈 상한(하루 120분)을 지키기 어려워진다. 넘칠 때는 여유 과제 제거 → 절단선 → 1주 연장 순서 |
| 10 | CI 기본 동작 | `mode = "warn"` (PR에 댓글 하나, 체크는 항상 통과). `block`은 저장소 주인이 설정으로 켬. 포크 PR은 `block`이어도 경고(MVP 고정 규칙). 변경을 세는 기본값은 `changes = "ai"` | `block`을 기본으로 하면 강제력은 커지지만 알림 피로와 요령이 커지고, 브랜치 보호의 필수 상태 체크를 켜야 실제로 머지를 막는다 (§2.4.2). `changes = "ai"`는 AI 귀속 신호가 없는 저장소에서 늘 통과하므로(§2.4.6), 4주차 자기 적용을 본 뒤 `all`을 기본으로 바꿀 수 있다 |
| 11 | CI 판정 기준 | 응시 여부. 점수 기준(`require = "score"`, `min_score`)은 MVP에서 만들지 않고 이후 선택 설정으로 연다 | 점수 기준을 넣으면 타당성이 증명되지 않은 숫자로 사람을 거르게 되고, 기록 파일에 점수가 들어가 공개 저장소에서 공개된다 (§2.4.4, §9). 4주차 작업량도 늘어난다 (§8) |
| 12 | 범위 교환 | 최소 CI 방식(`repo-man check`, Action, PR 댓글, 키 5개짜리 설정 파일)을 4주 기준 범위에 넣고, 사용자 API 키 경로(BYOK)와 월 1회 API 기준 측정을 여유 과제로 내림 | 소유자 시간 추정이 주별 33.5 / 33 / 34 / 34시간이 된다 (§8). 3·4주차 여유가 1시간으로 줄어든다. 플러그인 없는 CLI 사용자는 결정적 문항만 받는다 |
| 13 | 확인 기록의 형태와 신원 | 커밋되는 파일(`.repo-man/records/`, 세션당 새 파일 하나), 신원은 GitHub 로그인 이름 (이메일 아님), 점수는 넣지 않음 | 커밋되는 파일이라 CI가 서버 없이 읽을 수 있지만 공개 저장소에서는 누가 언제 어느 모듈을 확인했는지 공개된다. 이메일을 쓰면 커밋 작성자와 맞추기 쉽지만 공개 저장소에 이메일이 남는다 |
| 14 | repo-man 자기 저장소의 `check` 모드 | 4주차 D1–D2에 `warn`으로 켜고, D3에 기본값을 조정한 뒤 `block`(+ 필수 상태 체크)으로 바꾼다 (03-ai-usage-plan §12 결정 8) | `block`은 제품이 권하는 약속을 가장 엄격하게 지키는 공개 시연이 되지만, 퀴즈 없이는 자기 PR도 머지할 수 없어 여유가 1시간뿐인 마감 주의 속도를 늦출 수 있다. 그 비용도 케이스 스터디에 적는다 |
| 15 | 기록이 이 PR의 변경을 다뤄야 하나 | MVP는 모듈 단위로 인정(§2.4.1). 더 엄격한 안(기록의 `created_at`이 PR의 첫 커밋 시각 이후여야 함, 또는 근거 범위가 바뀐 줄과 겹쳐야 함)은 4주차 자기 적용 결과를 보고 정한다 | 엄격하게 하면 "이 변경을 이해했는가"에 가까워지지만 알림과 퀴즈가 늘고(`01` §8-12), 겹침 조건은 `--changed` 문항 선정이 바뀐 줄을 겨냥해야 해서 작업이 커진다 |

---

## 11) 근거 자료

**이 문서에서 새로 확인한 공식 출처 (2026-11-26 접속)**
- Claude Code MCP (sampling 언급 없음, elicitation·roots·tasks 지원): https://code.claude.com/docs/en/mcp
- MCP sampling 지원 요청 이슈 🔶: https://github.com/anthropics/claude-code/issues/1785
- Claude Code skills (번들 스크립트, `context: fork`, `allowed-tools`, 플러그인 이름공간): https://code.claude.com/docs/en/skills
- 헤드리스 실행 (`-p`, `--json-schema`, `--bare`, `total_cost_usd`): https://code.claude.com/docs/en/headless
- GitHub Actions (`CLAUDE_CODE_OAUTH_TOKEN`, 구독 사용): https://code.claude.com/docs/en/github-actions
- Agent SDK 개요 (제3자 구독 로그인 금지): https://code.claude.com/docs/en/agent-sdk/overview
- Claude 가격 (Haiku 5.5, Sonnet 5.5, Opus 5.5, Batch): https://platform.claude.com/docs/en/about-claude/pricing
- Structured outputs: https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- py-tree-sitter: https://github.com/tree-sitter/py-tree-sitter · https://pypi.org/project/tree-sitter/
- MCP Python SDK: https://github.com/modelcontextprotocol/python-sdk · https://pypi.org/project/mcp/
- py-fsrs: https://github.com/open-spaced-repetition/py-fsrs · https://pypi.org/project/fsrs/
- Inspect AI: https://pypi.org/project/inspect-ai/ · https://inspect.aisi.org.uk/
- promptfoo Python provider: https://www.promptfoo.dev/docs/providers/python/

**CI 방식을 위해 확인한 GitHub 공식 문서 (2026-11-27 접속, 독립 검증자가 다시 열어 대조)**
- ✅ composite action (`using: "composite"`, 같은 저장소는 상대 경로, 다른 저장소는 `OWNER/REPO@SHA`): https://docs.github.com/en/actions/tutorials/create-actions/create-a-composite-action (예전 주소 `.../sharing-automations/creating-actions/creating-a-composite-action`은 이리로 넘어감)
- ✅ 포크 PR의 `GITHUB_TOKEN`은 읽기 전용, `GITHUB_TOKEN` 외 시크릿 미전달, `pull_request_target`은 PR 코드를 빌드·실행해야 하면 피하라는 경고: https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows
- ✅ "모든 PR은 issue", issue·PR 댓글 생성·수정, 목록(GET)·생성(POST)·수정(PATCH `/issues/comments/{comment_id}`) 엔드포인트: https://docs.github.com/en/rest/issues/comments
- ✅ 세 엔드포인트가 Issues 권한과 Pull requests 권한 양쪽에 있음 (POST·PATCH 쓰기, GET 읽기): https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps
- ✅ `permissions` 키, `issues: write`가 issue 댓글을 허용하는 예 (`pull-requests: write`의 예는 라벨 달기): https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
- ✅ job summary (`GITHUB_STEP_SUMMARY`, GitHub 형식 Markdown, 단계당 1 MiB, 잡당 20개 표시)와 `::warning file=…,line=…,title=…::메시지` 형식: https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands (예전 주소 `.../writing-workflows/choosing-what-your-workflow-does/workflow-commands-for-github-actions`는 이리로 넘어감)
- ✅ GitHub CLI는 모든 GitHub 호스티드 러너에 미리 설치됨: https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-github-cli
- ✅ 브랜치 보호의 "Require status checks to pass before merging": https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule
- ✅ 보호된 브랜치는 GitHub Free·GitHub Free for organizations의 공개 저장소에서 쓸 수 있음 ("Who can use this feature?"), 필수 상태 체크는 그 설정의 하나: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
- ✅ rulesets도 GitHub Free·GitHub Free for organizations의 공개 저장소에서 쓸 수 있음 ("Who can use this feature?". 본문 첫 문장에 "for customers on GitHub Team and GitHub Enterprise plans"라는 구절이 있어 이전 표기가 🔶였다. 기능 가용성 표기는 무료 플랜 공개 저장소를 포함한다): https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets
- 참고: 플랜 문서는 무료 플랜 공개 저장소에 "full feature set"이 있다고만 쓰고 보호된 브랜치를 따로 적지 않는다: https://docs.github.com/en/get-started/learning-about-github/githubs-plans

**다시 확인하지 않고 표기만 붙인 것 (🔶)**
- uv: https://docs.astral.sh/uv/ · networkx: https://networkx.org/ · Pydantic: https://docs.pydantic.dev/ · Zod: https://zod.dev/ · hypothesis: https://hypothesis.readthedocs.io/ · GitHub Pages: https://docs.github.com/en/pages · Python `tomllib`: https://docs.python.org/3/library/tomllib.html

**내부 조사 문서**
- `docs/research/00-orchestrator-brief.md` — 고정 조건, 방향, 주차 뼈대, §7 사용 방식 둘과 이름 규칙
- `docs/research/03-tech-landscape.md` — 서빙 형태, 계층별 기술, 아키텍처 3안, 비용 계산, 리스크 (검증 완료). git-ai, Agent Trace, hooks, plugins, ts-fsrs, React Flow, Langfuse, promptfoo 출처는 이 문서 §9
- `docs/research/01-academic.md` §5.2, §6, §7, §8 — 문항 유형, 닫힌 책, 추측 가능성 기준선, 확신도, 결정적 채점 우선, 주장 수위(§6.1 적용 한계), 잦은 알림의 위험(#12), 선택 기능으로서의 이해도 게이트(#15)
- `docs/03-ai-usage-plan.md` — 개발 에이전트 구성과 주간 루틴 (1주차 D1–D2 세부), 이해 확인 기록 `docs/understanding/log.md` (§7.2)
