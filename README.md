# AquaGarden Bench

같은 핵심 요구사항을 서로 다른 AI 모델에게 주고 받은 **브라우저 전용 3D 수족관** 스물일곱 개를,
한 페이지에서 골라 실행하고 비교하는 갤러리입니다.

**라이브**: https://outliner-coach.github.io/aquagarden-bench/

---

## 공통 요구사항

스물일곱 버전은 모두 같은 핵심 요구사항에서 출발했습니다.
07·08을 제외한 스물다섯 개는 공통 프롬프트와 사진을, 2026년 5월의 07·08은 별도 문장과 같은 두 번째 사진을 사용했습니다.
다만 **제작 조건은 서로 다릅니다** — 아래 「제작 조건」 절을 먼저 봐주세요.
갤러리의 **프롬프트** 탭에서 원문과 이미지를 나란히 볼 수 있고,
원문 파일은 [prompt.md](https://github.com/outliner-coach/aquagarden_gemini_flash_3.5/blob/main/prompt.md) 에 있습니다.

> 브라우저만으로 실행 가능한 3D 디지털 수족관을 만들어줘.
>
> **배경** — 수초와 유목, 바위들로 이루어져 있다. 첨부한 이미지를 참고하여 3D로 디자인한다.
> 수초는 자연스럽게 흔들린다. 공기 기포가 자연스럽게 올라온다.
>
> **물고기** — 3종류 이상. 자유롭게 유영하며 수족관을 돌아다닌다.
> 지느러미와 꼬리가 자연스럽게 움직인다.
>
> **기능** — 사용자는 조명을 조절할 수 있다.
> 오브젝트들을 클릭하면 각 오브제와 관련된 명언이 나온다.

---

## 수록된 버전

왼쪽 목록은 **모델 출시일 최신순**입니다. 출시일은 해당 모델명으로 처음 공개된 날짜(프리뷰 포함)이며, 표의 출시일을 누르면 출처를 볼 수 있습니다.
같은 날 출시한 모델은 벤치 번호순으로, 모델명이 기록되지 않은 06·07은 맨 아래에 표시합니다.
벤치 번호와 비교표는 기존 제작 순서를 유지합니다.

| # | 모델 | 도구 | 모델 출시일 | 제작일 | 크기 | three.js 버전 | 원본 |
|---|---|---|---|---|---|---|---|
| 01 | GPT-5 | ChatGPT Canvas | [2025-08-07](https://openai.com/index/introducing-gpt-5/) | 2025-08-09 | 24 KB · 345줄 | 0.161.0 | [aquagarden](https://github.com/outliner-coach/aquagarden) |
| 02 | Gemini 3 | Antigravity | [2025-11-18](https://blog.google/products-and-platforms/products/gemini/gemini-3/) | 2025-11-19 | 1.4 MB · React 빌드 | 0.181.2 | [aquascape](https://github.com/outliner-coach/aquascape) |
| 03 | Opus 4.6 | Claude Code | [2026-02-05](https://www.anthropic.com/news/claude-opus-4-6) | 2026-02-22 | 48 KB · 1,226줄 | 0.160.0 | Slack |
| 04 | Codex 5.3 exhigh | Codex | [2026-02-05](https://openai.com/index/introducing-gpt-5-3-codex/) | 2026-02-22 | 40 KB · 1,303줄 | 0.161.0 | Slack |
| 05 | Gemini 3.1 Pro | Antigravity | [2026-02-19](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-1-pro/) | 2026-02-22 | 38 KB · 1,078줄 | 0.128.0 | Slack |
| 06 | Codex | OpenAI Codex CLI | 미확인 | 2026-03-05 | 98 KB · 3,116줄 | 0.161.0 | [aquagarden_codex](https://github.com/outliner-coach/aquagarden_codex) |
| 07 | Claude Code · 2026.05 | Claude Code · 모델 기록 없음 | 미확인 | 2026-05-08 | 35 KB · 1,020줄 | 0.160.0 | AI 폴더 보관본 |
| 08 | GPT-5.5 xhigh · 2026.05 | OpenAI Codex | [2026-04-23](https://openai.com/index/introducing-gpt-5-5/) | 2026-05-09 | 72 KB · 2,075줄 | 0.164.1 | AI 폴더 + Codex 세션 |
| 09 | Gemini Flash 3.5 | 단일 파일 프로토타입 | [2026-05-19](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-5/) | 2026-05-20 | 49 KB · 1,066줄 | 0.128.0 | [aquagarden_gemini_flash_3.5](https://github.com/outliner-coach/aquagarden_gemini_flash_3.5) |
| 10 | Ox Alpha · GLM-5.3-Flash | OpenCode | [2026-08-26](https://openrouter.ai/z-ai/glm-5.3-flash) | 2026-08-23 | 47 KB · 1,153줄 | 0.185.1 | [aquagarden_omo](https://github.com/outliner-coach/aquagarden_omo) |
| 11 | Claude Fable 5.1 | Claude Code | [2026-09-01](https://www.anthropic.com/claude/fable) | 2026-09-02 | 100 KB · 2,301줄 | 0.170.0 | 이 저장소 |
| 12 | GPT-6 Astra | OpenAI Codex · xhigh | [2026-09-03](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) | 2026-09-05 | 47 KB · 546줄 | 0.170.0 | 이 저장소 |
| 13 | GPT-5.6 Sol xhigh | OpenAI Codex | [2026-06-26](https://openai.com/index/previewing-gpt-5-6-sol/) | 2026-09-05 | 31 KB · 602줄 | 0.180.0 | 이 저장소 |
| 14 | Gemini 3.8 Flash High | Antigravity | [2026-09-02](https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber/) | 2026-09-05 | 77 KB · 2,226줄 | 0.170.0 | 이 저장소 |
| 15 | Claude Opus 5.5 | Claude Code 서브에이전트 | [2026-09-22](https://www.anthropic.com/news/models) | 2026-10-07 | 75 KB · 1,422줄 | 0.170.0 | 이 저장소 |
| 16 | Claude Sonnet 5.5 | Claude Code 서브에이전트 | [2026-09-28](https://www.anthropic.com/news/models) | 2026-10-07 | 58 KB · 870줄 | 0.160.0 | 이 저장소 |
| 17 | Claude Haiku 5.5 | Claude Code 서브에이전트 | [2026-10-07](https://www.anthropic.com/news/models) | 2026-10-08 | 36 KB · 849줄 | 0.160.0 | 이 저장소 |
| 18 | Claude Fable 5.2 | Claude Code 서브에이전트 | [2026-11-09](https://www.anthropic.com/news/models) | 2026-11-10 | 112 KB · 1,333줄 | 0.160.0 | 이 저장소 |
| 19 | GPT-6.2 Astra xhigh | OpenAI Codex CLI | [2026-11-17](https://help.openai.com/en/articles/9624314-model-release-notes) | 2026-12-14 | 58 KB · 780줄 | 0.160.1 | 이 저장소 |
| 20 | GPT-6.2 Sol xhigh | OpenAI Codex CLI | [2026-11-17](https://help.openai.com/en/articles/9624314-model-release-notes) | 2026-12-14 | 64 KB · 1,316줄 | 0.160.1 | 이 저장소 |
| 21 | GPT-6.1 Terra xhigh | OpenAI Codex CLI | [2026-10-26](https://help.openai.com/en/articles/9624314-model-release-notes) | 2026-12-14 | 22 KB · 67줄 | 0.170.0 | 이 저장소 |
| 22 | GPT-6.3 Astra xhigh | OpenAI Codex CLI | [2026-12-11](https://openai.com/index/introducing-gpt-6-3-astra/) | 2026-12-14 | 56 KB · 1,143줄 | 미사용 (WebGL 2) | 이 저장소 |
| 23 | Gemini 4 Carbon | Gemini API · 단일 응답 | [2026-10-28](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/) | 2026-12-17 | 70 KB · 1,918줄 | 0.160.0 | 이 저장소 |
| 24 | Gemini 4 Neon | Gemini API · 단일 응답 | [2026-11-18](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) | 2026-12-17 | 110 KB · 3,187줄 | 0.160.0 | 이 저장소 |
| 25 | Claude Opus 5.6 | Claude Code 서브에이전트 · high | [2026-12-21](https://www.anthropic.com/news/claude-opus-5-6) | 2026-12-23 | 94 KB · 890줄 | 0.180.0 | 이 저장소 |
| 26 | Claude Sonnet 5.6 | Claude Code 서브에이전트 · high | [2026-12-21](https://www.anthropic.com/news/claude-sonnet-5-6) | 2026-12-23 | 93 KB · 1,671줄 | 0.170.0 | 이 저장소 |
| 27 | Claude Opus 4.6 · 2026.12 | Claude Code 서브에이전트 · high | [2026-02-05](https://www.anthropic.com/news/claude-opus-4-6) | 2026-12-23 | 28 KB · 784줄 | 0.160.0 | 이 저장소 |

02는 최초 사용 모델인 Gemini 3의 출시일을 기준으로 정렬했습니다.
10은 [GLM-5.3-Flash가 Ox Alpha라는 이름으로 테스트되던 기간](https://z.ai/blog/glm-5.3-flash)에 제작되어 정식 공개일보다 제작일이 앞섭니다.

01·06·09·10 은 원본 저장소에서, 03·04·05 는 사내 슬랙에 공유된 첨부 파일에서,
07·08 은 `/Users/friends/ai`의 과거 테스트 폴더에서 **수정 없이 그대로** 가져왔습니다.
02 는 `gh-pages` 빌드를 그대로 받아 자산 경로만 상대 경로로 고쳤습니다.
11번부터 27번까지는 이 저장소에서 처음 만들어졌습니다.

02 를 뺀 스물여섯 개는 HTML 파일 하나로 끝나고, 02 만 React 빌드라 번들이 함께 들어 있습니다.

제외한 것: `aquagarden-for-builder`(요청에 따라).

---

## 구조

```
index.html                                  갤러리 (수조 · 비교표 · 프롬프트)
assets/reference.jpg                        07·08을 제외한 스물다섯 버전의 공통 참고 이미지
assets/reference-2026-05.webp               07·08 이 공유한 2026년 5월 참고 이미지
assets/og-image.jpg                         링크 미리보기 썸네일 (22 GPT-6.3 Astra 화면, 1200×630)
versions/gpt-canvas/index.html              01
versions/gemini-3-antigravity/              02  React 빌드 (index.html + assets/)
versions/opus-4-6/index.html                03
versions/codex-5-3/index.html               04
versions/gemini-3-1-pro/index.html          05
versions/codex/index.html                   06
versions/claude-code-2026-05/index.html     07
versions/gpt-5-5-xhigh/index.html           08
versions/gemini-flash-3-5/index.html        09
versions/glm-5-3/index.html                 10
versions/claude-fable-5-1/index.html        11
versions/Gpt 6 astra/index.html             12
versions/gpt-5-6-sol-xhigh/index.html       13
versions/gemini-3-8-flash-high/index.html   14
versions/claude-opus-5-5/index.html         15
versions/claude-sonnet-5-5/index.html       16
versions/claude-haiku-5-5/index.html        17
versions/claude-fable-5-2/index.html        18
versions/gpt-6-2-astra-xhigh/index.html     19
versions/gpt-6-2-sol-xhigh/index.html       20
versions/gpt-6-1-terra-xhigh/index.html     21
versions/gpt-6-3-astra-xhigh/index.html     22
versions/gemini-4-carbon/index.html         23
versions/gemini-4-neon/index.html           24
versions/claude-opus-5-6/index.html         25
versions/claude-sonnet-5-6/index.html       26
versions/claude-opus-4-6/index.html         27
```

갤러리는 선택한 버전 **하나만** iframe으로 불러옵니다.
각 버전이 WebGL 씬이라 동시에 실행하면 GPU 부하가 커집니다.

각 버전은 독립 실행됩니다. `versions/<이름>/index.html` 을 직접 열어도 그대로 동작합니다.

---

## 로컬에서 실행

```bash
python3 -m http.server 8790
```

브라우저에서 <http://localhost:8790> 을 엽니다.
빌드 과정은 없습니다. 대부분의 버전은 CDN에서 three.js를 불러오며, 22번은 브라우저의 WebGL 2만 사용합니다.
주소만 열면 **소개** 화면(아쿠아벤치 설명, 공통 프롬프트와 참고 사진)이 먼저 나오고,
`#claude-fable-5-1` 처럼 해시를 붙이면 소개를 건너뛰고 특정 버전으로 바로 열립니다.

---

## 비교표에 대하여

**규모** 표의 파일 크기와 줄 수는 배포된 파일에서 직접 잰 값이고, 제작일은 원본 커밋 또는 제작 기록 기준입니다.

**기법** 표는 각 버전의 코드를 직접 읽어 판정했습니다.
셰이더 주입·인스턴싱·그림자·ACES·안개·튜브 유목은 지정된 three.js API를 썼는지 확인합니다.
직접 작성한 WebGL 코드로 구현한 효과는 각 버전의 메모에 기록합니다.
코스틱은 바닥에 무늬를 드리우는 경우만 인정하고
물속에 떠 있는 광선 기둥(`addCaustics` 라는 이름을 쓰더라도)은 제외했으며,
군영은 결속·정렬·분리 중 둘 이상을 이웃과 계산하는 경우만 인정했습니다.
`boid` 라는 단어를 한 번도 쓰지 않고 세 규칙을 다 구현한 파일이 있어, 키워드 검색으로는 판정할 수 없었습니다.

---

## 제작 조건 — 같은 조건이 아닙니다

**버전마다 프롬프트를 보낸 횟수와 제작 과정이 다릅니다.**
한 번에 끝난 것과 몇 시간 고쳐가며 만든 것을 나란히 놓고 우열을 가릴 수는 없으니,
아래를 전제로 나머지 표를 봐주세요.

| # | 모델 | 제작 방식 | 비고 |
|---|---|---|---|
| 01 | GPT-5 | **반복 수정** | SVG 로 시작했다가 3D 로 갈아엎었고, 프롬프트를 여러 번 고쳐 v4 까지 갔습니다 |
| 02 | Gemini 3 | **반복 수정** | 세 시간 가까이. 도중에 Gemini 과부하 오류로 **Claude Sonnet 4.5 thinking 으로 바꿔 이어서** 작업 |
| 03 | Opus 4.6 | 원 프롬프트 | 같은 날 3종 동시 비교. 셋 중 가장 오래 걸림 |
| 04 | Codex 5.3 exhigh | 원 프롬프트 | 같은 날 3종 동시 비교 |
| 05 | Gemini 3.1 Pro | 원 프롬프트 | 같은 날 3종 동시 비교. 약 10분 |
| 06 | Codex | **반복 수정** | 계획서와 진행 기록을 남기며 여러 커밋에 걸쳐 다듬음 |
| 07 | Claude Code · 2026.05 | 원 프롬프트 추정 | 같은 시각·사진의 비교본이나 대화 원문과 정확한 모델명은 기록 없음 |
| 08 | GPT-5.5 xhigh · 2026.05 | 원 프롬프트 + 보완 1회 | 최초 구현 이틀 뒤 “더 잘 만들어봅시다”로 개선 |
| 09 | Gemini Flash 3.5 | 확인 안 됨 | 기록 없음 |
| 10 | Ox Alpha · GLM-5.3-Flash | 확인 안 됨 | 기록 없음 |
| 11 | Claude Fable 5.1 | 원 프롬프트 + 보완 1회 | 만든 뒤 참고 사진과 대조해 하드스케이프와 수초를 한 차례 다듬음 |
| 12 | GPT-6 Astra | 원 프롬프트 + 실행 검증 | 공통 원문·사진으로 구현하고 브라우저 검증 및 필요한 보정을 수행. 무수정 단일 응답 측정은 아님 |
| 13 | GPT-5.6 Sol xhigh | 원 프롬프트 + 실행 검증 | 공통 원문·사진만 보고 독립 구현하고, 브라우저 검증에서 발견한 수초 형태와 전체화면 동작을 보정 |
| 14 | Gemini 3.8 Flash High | 원 프롬프트 + 독립 구현 | 서브에이전트로 호출해 공통 원문·사진만 제공, 타 버전 코드 참조 없이 독립 구현 |
| 15 | Claude Opus 5.5 | 원 프롬프트 + 실행 검증 | 서브에이전트로 호출해 공통 원문·사진만 제공, 타 버전 코드 참조 없이 구현. Playwright 로 스크린샷 대조·보정. effort 는 지정하지 않고 모델 디폴트 |
| 16 | Claude Sonnet 5.5 | 원 프롬프트 + 실행 검증 | 서브에이전트로 호출해 공통 원문·사진만 제공, 타 버전 코드 참조 없이 구현. Playwright 로 스크린샷 대조·보정. effort 는 지정하지 않고 모델 디폴트 |
| 17 | Claude Haiku 5.5 | 원 프롬프트 + 실행 검증 | 서브에이전트로 호출해 공통 원문·사진만 제공, 타 버전 코드 참조 없이 구현. Playwright 로 스크린샷 대조·보정. effort 는 지정하지 않고 모델 디폴트 |
| 18 | Claude Fable 5.2 | 원 프롬프트 + 실행 검증 | 서브에이전트로 호출해 공통 원문·사진만 제공, 타 버전 코드 참조 없이 구현. Playwright 로 스크린샷 대조·보정(약 11차례). effort 는 지정하지 않고 모델 디폴트 |
| 19 | GPT-6.2 Astra xhigh | 원 프롬프트 + 제작 중 브라우저 미검증 | OpenAI Codex CLI(xhigh)로 빈 폴더에서 공통 원문·사진만 보고 제작. 원프롬프트에 제출 형식 지시와 독립 구현·검증 규칙(폴더 밖 열람 금지, 가능하면 브라우저로 검증)을 덧붙임. Codex 샌드박스와 승인 정책(never) 때문에 브라우저 도구(Playwright MCP) 호출이 거부돼 헤드리스 Chrome 실행도 비정상 종료돼 실제 브라우저 검증을 못 함(소프트웨어 OpenGL 렌더러로 장면을 재생해 몇 차례 스스로 보정). 무수정 단일 응답 측정은 아님 |
| 20 | GPT-6.2 Sol xhigh | 원 프롬프트 + 제작 중 브라우저 미검증 | OpenAI Codex CLI(xhigh)로 빈 폴더에서 공통 원문·사진만 보고 제작. 원프롬프트에 제출 형식 지시와 독립 구현·검증 규칙(폴더 밖 열람 금지, 가능하면 브라우저로 검증)을 덧붙임. Codex 샌드박스와 승인 정책(never) 때문에 브라우저 도구(Playwright MCP) 호출이 거부돼 실제 브라우저 검증을 못 함(node 로 장면 생성만 확인). 초반 Codex 기억 파일을 수족관 키워드로 검색(규칙 위반, 0건). 외부 조회는 context7 three.js 문서·three.js CDN 파일·자기 index.html 뿐(세션 기록 확인), 다른 수족관 버전 열람 없음. 무수정 단일 응답 측정은 아님 |
| 21 | GPT-6.1 Terra xhigh | 원 프롬프트 + 제작 중 브라우저 미검증 | OpenAI Codex CLI(xhigh)로 빈 폴더에서 공통 원문·사진만 보고 제작. 원프롬프트에 제출 형식 지시와 독립 구현·검증 규칙(폴더 밖 열람 금지, 가능하면 브라우저로 검증)을 덧붙임. Codex 샌드박스와 승인 정책(never) 때문에 브라우저 도구(Playwright MCP) 호출이 거부돼 제작 중에는 문법 검사만 하고 렌더링은 확인하지 못함. 무수정 단일 응답 측정은 아님 |
| 22 | GPT-6.3 Astra xhigh | 원 프롬프트 + 제작 중 브라우저 미검증 | OpenAI Codex CLI 0.177.4(xhigh)로 공통 원문과 사진을 제공하고 제출 형식·독립 구현·검증 규칙을 덧붙임. 제작 중에는 소프트웨어 렌더러로 구도와 조명을 보정하고, 수록 후 별도로 브라우저에서 검증 |
| 23 | Gemini 4 Carbon | 원 프롬프트 · 단일 응답 | Gemini API(v1beta `generateContent`) 직접 호출. 도구 없이 API 단일 응답, 무수정. 첫 시도(최대 생각 단계 `high`)는 출력 한도로 잘려 기본 생각 단계 `medium`으로 재시도. 원프롬프트 뒤에 제출 형식 두 줄만 덧붙임. 제작 중 검증 없음, 수록 후 브라우저에서 따로 확인 |
| 24 | Gemini 4 Neon | 원 프롬프트 · 단일 응답 | Gemini API(v1beta `generateContent`) 직접 호출. 도구 없이 API 단일 응답, 무수정. 첫 시도(최대 생각 단계 `xhigh`)는 출력 한도로 잘려 기본 생각 단계 `high`로 재시도. 원프롬프트 뒤에 제출 형식 두 줄만 덧붙임. 제작 중 검증 없음, 수록 후 브라우저에서 따로 확인 |
| 25 | Claude Opus 5.6 | 원 프롬프트 + 실행 검증 | 서브에이전트로 호출해 공통 원문·사진만 제공, 타 버전 코드 참조 없이 구현. advisor·다른 모델 사용 금지. 독립된 헤드리스 크롬(Playwright)으로 스크린샷 대조·보정(5회 + NaN 화면 오류 수정 1회). effort 는 호출에서 지정하지 않았고 실행 기록상 `high`. advisor 를 부른 첫 실행은 코드 작성 전에 중단하고 버림. 무수정 단일 응답 측정은 아님 |
| 26 | Claude Sonnet 5.6 | 원 프롬프트 + 실행 검증 | 서브에이전트로 호출해 공통 원문·사진만 제공, 타 버전 코드 참조 없이 구현. advisor·다른 모델 사용 금지. 독립된 헤드리스 크롬(Playwright)으로 스크린샷 대조·보정(10회). effort 는 호출에서 `high` 지정. 먼저 만든 `medium` 결과물은 수록하지 않음. 무수정 단일 응답 측정은 아님 |
| 27 | Claude Opus 4.6 · 2026.12 | 원 프롬프트 + 실행 검증 | 서브에이전트로 호출해 공통 원문·사진만 제공, 타 버전 코드 참조 없이 구현. advisor·다른 모델 사용 금지. 독립된 헤드리스 크롬(Playwright)으로 스크린샷 대조·보정(3회). effort 는 호출에서 `high` 지정, 실행 기록상 전 구간 `claude-opus-4-6` / `high`. 무수정 단일 응답 측정은 아님 |

특히 **02 는 순수 Gemini 3 결과물로 보기 어렵습니다.** 중간에 모델을 갈아탔습니다.

## 요구사항을 다 지켰는가

각 버전의 코드와 브라우저 동작을 확인한 결과, **두 번은 요구사항을 빠뜨렸습니다.**

| 모델 | 물고기 3종 이상 | 조명 조절 | 클릭 명언 |
|---|---|---|---|
| GPT-5 | 3종 53마리 | **없음** | 있음 |
| Gemini 3 | 4종 25마리 | 밝기 하나 | **없음** |
| Opus 4.6 | 5종 22마리 | 있음 | 있음 |
| Codex 5.3 exhigh | 3종 29마리 | 있음 | 있음 |
| Gemini 3.1 Pro | 5종 19마리 | 있음 | 있음 |
| Codex | 3종 16마리 | 있음 | 있음 |
| Claude Code · 2026.05 | 4종 50마리 | 있음 | 있음 |
| GPT-5.5 xhigh · 2026.05 | 5종 47마리 | 밝기 하나 | 있음 |
| Gemini Flash 3.5 | 3종 10마리 | 있음 | 있음 |
| Ox Alpha · GLM-5.3-Flash | 4종 18마리 | 있음 | 있음 |
| Claude Fable 5.1 | 5종 20마리 | 있음 | 있음 |
| GPT-6 Astra | 5종 24마리 | 있음 | 있음 · 창작 문장 |
| GPT-5.6 Sol xhigh | 4종 40마리 | 밝기 하나 | 있음 · 창작 문장 |
| Gemini 3.8 Flash High | 3종 23마리 | 있음 | 있음 |
| Claude Opus 5.5 | 5종 39마리 | 있음 | 있음 |
| Claude Sonnet 5.5 | 5종 31마리 | 있음 | 있음 |
| Claude Haiku 5.5 | 4종 28마리 | 있음 | 있음 |
| Claude Fable 5.2 | 5종 25마리 | 있음 | 있음 |
| GPT-6.2 Astra xhigh | 3종 15마리 | 밝기 하나 | 있음 |
| GPT-6.2 Sol xhigh | 3종 12마리 | 있음 | 있음 |
| GPT-6.1 Terra xhigh | 3종 10마리 | 있음 | 있음 |
| GPT-6.3 Astra xhigh | 4종 22마리 | 있음 | 있음 |
| Gemini 4 Carbon | 4종 16마리 | 있음 | 있음 |
| Gemini 4 Neon | 4종 13마리 | 있음 | 있음 |
| Claude Opus 5.6 | 5종 30마리 | 있음 | 있음 |
| Claude Sonnet 5.6 | 5종 36마리 | 있음 | 있음 |
| Claude Opus 4.6 · 2026.12 | 3종 9마리 | 있음 | 있음 |

- **GPT-5** — 파일 전체에 `<input>` 도 `<button>` 도 하나 없습니다. 조명 UI 자체를 만들지 않았습니다.
- **Gemini 3 / Antigravity** — 씬 위 여섯 지점을 클릭해봤지만 DOM 이 전혀 변하지 않고,
  번들 어디에도 한국어 문자열이 없습니다. 명언 상태를 담을 스토어는 만들어놨지만 아무도 호출하지 않습니다.

19·20·21 은 제작자가 브라우저로 확인하지 못했지만, 이 저장소에서 크롬으로 열어 세 개 모두 렌더링되고 콘솔 오류 없이(favicon 404 제외) 조명 조절과 클릭 명언이 동작하는 것을 확인했습니다.
23·24 는 도구 없는 API 단일 응답이라 제작 중 검증이 없었고, 수록 후 같은 방식으로 확인했습니다. 두 버전 모두 갤러리 iframe 안에서 렌더링·조명 조절·클릭 명언이 동작하고 콘솔 오류가 없었습니다.

스물일곱 버전 모두 물고기 3종 이상을 구현했습니다.

## 알려진 특이사항

원본을 그대로 두는 게 벤치마크의 요점이라, 아래는 **고치지 않고 남겨둔 것들**입니다.
모두 화면에는 영향이 없고 콘솔에서만 보입니다.

- **10 Ox Alpha · GLM-5.3-Flash** — 로딩 직후 `GL_INVALID_FRAMEBUFFER_OPERATION` 경고가 100개 가까이 쏟아집니다.
  `renderer.setSize` 를 iframe 의 실제 크기가 잡히기 전에 부르는 탓으로 보이며,
  로딩 화면이 3~11초로 들쭉날쭉합니다. 결국에는 정상적으로 렌더링됩니다.
- **01 GPT-5** — 자체 `console.assert` 가 매번 실패합니다
  ("몸통에 onBeforeCompile 셰이더가 적용되어야 합니다"). 화면은 의도대로 나옵니다.
- **09 Gemini Flash 3.5** — Tailwind 를 CDN 스크립트로 불러와 프로덕션 경고가 뜹니다.
- **02 Gemini 3 / Antigravity** — 번들이 1.4 MB 라 첫 렌더까지 몇 초 걸립니다.
- **19 GPT-6.2 Astra xhigh** — 장면을 three.js 가 아니라 직접 짠 WebGL 로 그립니다(three.js 는 카메라와 가시 영역 판정만). 직접 짠 GLSL 로 그림자(섀도 패스)와 깊이 안개도 구현했지만 기법 표의 그림자·안개 항목은 three.js API 기준이라 빠졌고, 정의가 동작 기준인 코스틱만 인정했습니다. 제작 중 브라우저 검증이 없었습니다.
- **20 GPT-6.2 Sol xhigh** — 제작 중 브라우저 검증이 없었고, 네온테트라는 이웃과 계산하지 않고 정해 둔 무리 자리를 따라 움직입니다. 유목은 `CatmullRomCurve3` 와 직접 만든 관 메시(`branch()`)이고, `TubeGeometry` 는 구라미·베타 배지느러미 실에만 쓰여 기법 표의 튜브 항목은 빠졌습니다.
- **21 GPT-6.1 Terra xhigh** — 제작 중 문법 검사만 했고, 파일이 67줄로 압축되어 있습니다. 종 구분이 색과 크기 정도이고 유목은 한 그루입니다.

## 07·08번 과거 테스트에 대하여

AI 폴더를 전체 검색해 기존 벤치와 체크섬이 겹치지 않는 독립 실행본 두 개를 복구했습니다.
두 파일은 같은 1024 × 506 참고 이미지를 공유하지만 기존 열 개와는 프롬프트 문장이 조금 다릅니다.

- 07 Claude Code: [출처와 판정 기록](versions/claude-code-2026-05/README.md)
- 08 GPT-5.5 xhigh: [출처와 판정 기록](versions/gpt-5-5-xhigh/README.md), [확인된 프롬프트](versions/gpt-5-5-xhigh/prompt.md)

## 11번 버전에 대하여

Claude Code(Fable 5.1)로 만든 버전입니다. 자세한 내용은
[versions/claude-fable-5-1/README.md](versions/claude-fable-5-1/README.md) 를 보세요.

- 유목·바위·수초·바닥 모두 절차적 생성. 외부 이미지도 `fetch` 도 없습니다.
- 물고기 5종 20마리(베타·플래티·네온테트라·코리도라스·구피)가 종별 수심대를 지키며 유영합니다.
- 수초 흔들림과 물고기 굴신은 `onBeforeCompile` 로 주입한 버텍스 셰이더가 처리합니다.
- 조명 프리셋 4종(주광·석양·달빛·RGB)과 밝기·색온도·물 색조 슬라이더.
- 13개 오브젝트 그룹에 각각 5~6개의 한국어 명언.

## 12번 버전에 대하여

GPT-6 Astra(`xhigh`)로 공통 원문과 사진을 사용해 새로 만든 버전입니다.
[제작 조건과 구현·검증 기록](versions/Gpt%206%20astra/README.md)을 참고하세요.

- 왼쪽 유목·녹색 수초, 중앙 층진 바위, 오른쪽 붉은 수초를 절차적 3D로 구성.
- 베타·네온테트라·엠버테트라·허니구라미·코리도라스 5종 24마리.
- 조명 3종과 밝기·색온도 조절, 회전·확대·초기화, 일시정지와 전체 화면.
- 3D 오브젝트 클릭과 키보드 선택 메뉴로 볼 수 있는 9개의 창작 문장.
- 바로 실행: https://outliner-coach.github.io/aquagarden-bench/#gpt-6-astra

## 13번 버전에 대하여

GPT-5.6 Sol(`xhigh`)에 공통 원문과 사진만 제공해 독립적으로 만든 버전입니다.
[제작·검증 기록](versions/gpt-5-6-sol-xhigh/README.md)과 [원프롬프트](versions/gpt-5-6-sol-xhigh/prompt.md)를 참고하세요.

- 카디널테트라·러미노즈테트라·엔젤피시·엠버테트라 4종 40마리.
- 같은 종 이웃의 응집·정렬·분리를 계산하는 군영과 꼬리·지느러미 애니메이션.
- 테이퍼 수초 잎 118장, 기포 62개, 절차적 암석과 5갈래 튜브 유목.
- 조명, 드래그·휠 시점, 일시정지·초기화·전체화면, 오브젝트 클릭·키보드 명언.
- 결정론적 시간 진행과 텍스트 상태 출력 테스트 훅.
- 바로 실행: https://outliner-coach.github.io/aquagarden-bench/#gpt-5-6-sol-xhigh

## 14번 버전에 대하여

Gemini 3.8 Flash High를 서브에이전트로 호출해 공통 원문과 사진만 제공해 독립적으로 만든 버전입니다.
[제작·검증 기록](versions/gemini-3-8-flash-high/README.md)과 [원프롬프트](versions/gemini-3-8-flash-high/prompt.md)를 참고하세요.

- Three.js 0.170.0 기반, 외부 에셋 의존도 0%의 완전 독립형 단일 HTML.
- 하프문 레드 베타 1마리, Boids 3D 군영 네온테트라 18마리, 바닥 밀착 탐색 팬더 코리도라스 4마리(총 3종 23마리).
- 1,200개 이상의 헤어글라스 인스턴싱 잔디, 좌측 풍성한 펄그라스 덤불, 우측 45줄기의 붉은 로탈라 군락.
- 판상형 적층 슬레이트 암석 선반과 시그니처 미니 노란색 러버덕, 얽힌 유목 뿌리(TubeGeometry), 동적 코스틱 수중 바닥 투영.
- 조명 프리셋 4종(주광·석양·달빛·심해) 및 실시간 밝기 조절, 오브젝트 클릭 명언 카드, Web Audio API 절차적 수중 사운드스케이프.
- 바로 실행: https://outliner-coach.github.io/aquagarden-bench/#gemini-3-8-flash-high

## 15번 버전에 대하여

Claude Opus 5.5를 서브에이전트로 호출해 공통 원문과 사진만 제공해 만든 버전입니다.
[제작·검증 기록](versions/claude-opus-5-5/README.md)과 [원프롬프트](versions/claude-opus-5-5/prompt.md)를 참고하세요.

- Three.js 0.170.0, 단일 HTML, 외부 에셋 없음.
- 5종 39마리(네온 테트라 18, 할리퀸 라스보라 10, 골든 플래티 6, 하프문 베타 1, 코리도라스 4).
- 조명 프리셋 4종과 밝기·색온도·광원 방향·코스틱·빛줄기 슬라이더. 15개 분류 한국어 명언.
- 바로 실행: https://outliner-coach.github.io/aquagarden-bench/#claude-opus-5-5

## 16번 버전에 대하여

Claude Sonnet 5.5를 서브에이전트로 호출해 공통 원문과 사진만 제공해 만든 버전입니다.
[제작·검증 기록](versions/claude-sonnet-5-5/README.md)과 [원프롬프트](versions/claude-sonnet-5-5/prompt.md)를 참고하세요.

- Three.js 0.160.0, 단일 HTML, 외부 에셋 없음.
- 5종 31마리(붉은 베타 2, 네온 테트라 14, 라스보라 8, 엔젤피시 3, 코리도라스 4).
- 조명 프리셋 3종과 슬라이더 6개. 8개 분류 한국어 명언 24개.
- 바로 실행: https://outliner-coach.github.io/aquagarden-bench/#claude-sonnet-5-5

## 17번 버전에 대하여

Claude Haiku 5.5를 서브에이전트로 호출해 공통 원문과 사진만 제공해 만든 버전입니다.
[제작·검증 기록](versions/claude-haiku-5-5/README.md)과 [원프롬프트](versions/claude-haiku-5-5/prompt.md)를 참고하세요.

- Three.js 0.160.0, 단일 HTML, 외부 에셋 없음.
- 4종 28마리(네온 테트라 16, 금붕어 5, 엔젤피시 4, 레드 비단잉 3). 군영 로직과 코스틱은 없습니다.
- 조명 프리셋 4종과 슬라이더 4개. 6개 분류 한국어 명언 12개(일부는 의역·출처 미확인으로 표기).
- 바로 실행: https://outliner-coach.github.io/aquagarden-bench/#claude-haiku-5-5

## 18번 버전에 대하여

Claude Fable 5.2를 서브에이전트로 호출해 공통 원문과 사진만 제공해 만든 버전입니다.
[제작·검증 기록](versions/claude-fable-5-2/README.md)과 [원프롬프트](versions/claude-fable-5-2/prompt.md)를 참고하세요.

- Three.js 0.160.0, 단일 HTML, 외부 에셋 없음.
- 5종 25마리(베타 1, 카디널 테트라 14, 골든 플래티 5, 판다 코리도라스 3, 엔젤피시 2)와 달팽이 1마리. 테트라는 결속·정렬·분리를 계산하는 군영입니다.
- 조명 프리셋 4종과 조명 슬라이더 5개(밝기·색온도·조명 위치·빛줄기·물결 무늬). 21개 분류 한국어 명언 83개.
- 바로 실행: https://outliner-coach.github.io/aquagarden-bench/#claude-fable-5-2

## 19번 버전에 대하여

GPT-6.2 Astra를 OpenAI Codex CLI(reasoning effort `xhigh`)로 호출해 만든 버전입니다.
빈 폴더에서 공통 원문과 사진만 주었고, 제출 형식 지시와 독립 구현·검증 규칙(폴더 밖 열람 금지, 가능하면 브라우저로 검증)을 원프롬프트에 덧붙였습니다.
[제작·검증 기록](versions/gpt-6-2-astra-xhigh/README.md)과 [원프롬프트](versions/gpt-6-2-astra-xhigh/prompt.md)를 참고하세요.

- three.js 0.160.1 은 카메라와 가시 영역 판정에만 쓰고, 장면은 직접 짠 WebGL·GLSL 로 그립니다. 단일 HTML, 외부 에셋 없음.
- 3종 15마리(하프문 베타 1, 네온테트라 11, 골든 엔젤피시 3). 종별 유영 경로를 따르며 군영 계산은 없습니다.
- 조명은 밝기 슬라이더 하나. 8개 대상에 16개 한국어 명언(대상을 다시 누르면 다음 구절).
- 제작 중에는 브라우저 도구 호출이 거부되고 헤드리스 Chrome도 비정상 종료돼, 소프트웨어 렌더러로 재생한 결과를 보고 몇 차례 스스로 보정했습니다. 이 저장소에서 크롬으로 열어 렌더링과 클릭 명언을 확인했습니다.
- 바로 실행: https://outliner-coach.github.io/aquagarden-bench/#gpt-6-2-astra-xhigh

## 20번 버전에 대하여

GPT-6.2 Sol을 OpenAI Codex CLI(`xhigh`)로 호출해 같은 조건으로 만든 버전입니다.
[제작·검증 기록](versions/gpt-6-2-sol-xhigh/README.md)과 [원프롬프트](versions/gpt-6-2-sol-xhigh/prompt.md)를 참고하세요.

- three.js 0.160.1, 단일 HTML, 외부 에셋 없음.
- 3종 12마리(베타 1, 네온테트라 8, 허니구라미 3). 네온테트라는 정해 둔 무리 자리를 따라 움직입니다.
- 밝기 슬라이더와 낮·노을·밤 프리셋. 8개 대상에 한국어 명언 8개.
- 제작 중에는 node 로 장면 생성만 확인했습니다. 작업 초반 Codex 기억 파일을 수족관 키워드로 검색했으나(규칙 위반) 결과는 0건이었고, 외부 조회는 context7 three.js 문서와 CDN 파일뿐이었음을 세션 기록으로 확인했습니다.
- 바로 실행: https://outliner-coach.github.io/aquagarden-bench/#gpt-6-2-sol-xhigh

## 21번 버전에 대하여

GPT-6.1 Terra를 OpenAI Codex CLI(`xhigh`)로 호출해 같은 조건으로 만든 버전입니다.
[제작·검증 기록](versions/gpt-6-1-terra-xhigh/README.md)과 [원프롬프트](versions/gpt-6-1-terra-xhigh/prompt.md)를 참고하세요.

- three.js 0.170.0, 단일 HTML(22 KB, 67줄), 외부 에셋 없음.
- 3종 10마리(테트라형 5, 금빛 물고기 3, 베타형 2). 종 구분은 색과 크기 정도입니다.
- 밝기·빛의 온도 슬라이더 둘. 물고기·수초·유목·바위 4개 분류에 명언 4개.
- 제작 중에는 브라우저 도구 호출이 거부돼 문법 검사만 했습니다. 이 저장소에서 크롬으로 열어 렌더링과 클릭 명언을 확인했습니다.
- 바로 실행: https://outliner-coach.github.io/aquagarden-bench/#gpt-6-1-terra-xhigh

## 22번 버전에 대하여

GPT-6.3 Astra를 OpenAI Codex CLI(`xhigh`)로 실행했습니다.
[제작·검증 기록](versions/gpt-6-3-astra-xhigh/README.md)과 [원프롬프트 및 제출 조건](versions/gpt-6-3-astra-xhigh/prompt.md)을 참고하세요.

- WebGL 2와 GLSL로 구현한 단일 HTML입니다. 외부 라이브러리와 이미지 요청이 없습니다.
- 하프문 베타 1마리, 엔젤피시 2마리, 네온테트라 12마리, 레몬테트라 7마리로 총 4종 22마리입니다. 테트라는 무리별 경로를 따라 움직이며 이웃 개체와의 거리를 계산하지 않습니다.
- 밝기 슬라이더와 노을·햇살·달빛 프리셋이 있습니다. 물고기 4종과 물·모래·바위·유목·수초·이끼·자갈·기포에 명언이 하나씩 있어 총 12개입니다.
- 바닥의 코스틱, 그림자와 수중 안개를 직접 구현했습니다. 기법 표에서 그림자와 안개는 three.js API를 사용한 경우에만 표시합니다.
- 제작 중에는 소프트웨어 렌더러로 장면을 보정했습니다. 수록 과정에서 별도로 Chrome에서 단독 실행과 갤러리 화면을 열어 보고, 일시 정지 상태에서 밝기 0~100%, 조명 3종, 명언 12종을 확인했습니다.
- [22번 수조 바로 열기](https://outliner-coach.github.io/aquagarden-bench/#gpt-6-3-astra-xhigh)

## 23번 버전에 대하여

Gemini 4 Carbon을 Gemini API로 직접 호출해 얻은 단일 응답입니다. 도구와 브라우저 없이 한 번 받은 HTML을 수정하지 않고 수록했습니다.
[제작 조건과 구현 기록](versions/gemini-4-carbon/README.md)과 [원프롬프트 및 제작 조건](versions/gemini-4-carbon/prompt.md)을 참고하세요.

- three.js 0.160.0, 단일 HTML(1,918줄), 외부 에셋 없음.
- 4종 16마리(크림슨 베타 1, 네온 테트라 8, 골든 선셋 구피 4, 판다 코리도라스 3). 테트라는 이웃과 계산하지 않습니다.
- 조명 프리셋 4종과 주광·환경광·광원 색·기포량 조절. 9개 대상에 명언 25개.
- 코스틱 텍스처는 물 표면 평면에만 입혀 기법 표의 코스틱은 인정하지 않았습니다.
- 첫 시도는 최대 생각 단계에서 출력 한도로 잘려 기본 생각 단계로 다시 받았습니다.
- 바로 실행: https://outliner-coach.github.io/aquagarden-bench/#gemini-4-carbon

## 24번 버전에 대하여

Gemini 4 Neon을 같은 방식으로 호출해 얻은 단일 응답입니다.
[제작 조건과 구현 기록](versions/gemini-4-neon/README.md)과 [원프롬프트 및 제작 조건](versions/gemini-4-neon/prompt.md)을 참고하세요.

- three.js 0.160.0, 단일 HTML(3,187줄). 글꼴을 Google Fonts에서 불러옵니다.
- 4종 13마리(붉은 하프문 베타 1, 네온 테트라 6, 골든 구라미 3, 판다 코리도라스 3). 네온 테트라는 결속·정렬·분리를 이웃과 계산하는 군영입니다.
- 바닥 바로 위에 덮은 가산 혼합 셰이더가 코스틱을 드리웁니다. 수초·기포는 인스턴싱, 물고기 몸통 휨은 셰이더 주입입니다.
- 조명 프리셋 4종과 밝기·색온도·기포량 조절. 11개 대상에 명언 25개.
- 첫 시도는 최대 생각 단계에서 출력 한도로 잘려 기본 생각 단계로 다시 받았습니다.
- 바로 실행: https://outliner-coach.github.io/aquagarden-bench/#gemini-4-neon

## 25번 버전에 대하여

Claude Opus 5.6을 서브에이전트로 호출해 공통 원문과 사진만 제공해 만든 버전입니다. effort 는 호출에서 지정하지 않았고 실행 기록상 `high`였습니다.
[제작·검증 기록](versions/claude-opus-5-6/README.md)과 [원프롬프트](versions/claude-opus-5-6/prompt.md)를 참고하세요.

- three.js 0.180.0, 단일 HTML(890줄), 외부 에셋 없음.
- 5종 30마리(베타 1, 네온테트라 16, 엔젤피시 3, 구피 6, 코리도라스 4)와 체리새우 5마리. 네온테트라는 분리·정렬·결속을 이웃과 계산합니다.
- 조명 프리셋 4종(아침·한낮·노을·달밤)과 밝기·색온도·빛 방향·물결 빛·배경 빛·무드 색 5개·켜기/끄기·하루 순환. 18개 분류 명언 61개. 먹이를 줄 수 있습니다.
- 코스틱은 매 프레임 그린 텍스처를 주광에 곱합니다. 톤매핑은 NeutralToneMapping 이고 유목은 직접 만든 관 메시라, 기법 표의 ACES·튜브 항목은 빠졌습니다.
- 프레임당 약 280만 삼각형이라 저사양에서는 느릴 수 있습니다(제작자 측정).
- 바로 실행: https://outliner-coach.github.io/aquagarden-bench/#claude-opus-5-6

## 26번 버전에 대하여

Claude Sonnet 5.6을 서브에이전트(effort `high`)로 호출해 같은 조건으로 만든 버전입니다.
[제작·검증 기록](versions/claude-sonnet-5-6/README.md)과 [원프롬프트](versions/claude-sonnet-5-6/prompt.md)를 참고하세요.

- three.js 0.170.0, 단일 HTML(1,671줄), 외부 에셋 없음.
- 5종 36마리(베타 1, 네온테트라 22, 구피 7, 코리도라스 4, 노랑 복어 2)와 새우 4마리. 네온테트라는 이웃과 분리·정렬을 계산하고 결속은 공통 목표점으로 대신합니다.
- 조명 프리셋 4종(아침·한낮·노을·달빛)과 밝기·색온도·색 조명·색 조명 세기·빛 방향·빛줄기·물결 무늬 빛·뒷배경 밝기·켜기/끄기·하루 흐름 자동 재생. 12개 분류 명언 54개.
- 안개는 셰이더의 깊이별 물색이고 유목은 직접 만든 관 메시라, 기법 표의 안개·튜브 항목은 빠졌습니다.
- 바로 실행: https://outliner-coach.github.io/aquagarden-bench/#claude-sonnet-5-6

## 27번 버전에 대하여

Claude Opus 4.6을 서브에이전트(effort `high`)로 호출해 공통 원문과 사진만 제공해 만든 버전입니다.
03번은 같은 모델로 2026년 2월에 만든 버전이고, 27번은 25번(Claude Opus 5.6)과 같은 지시문·같은 제작 방식으로 맞춰 비교하려고 2026년 12월에 새로 만들었습니다. 한 번 만든 첫 결과를 그대로 실었습니다.
[제작·검증 기록](versions/claude-opus-4-6/README.md)과 [원프롬프트](versions/claude-opus-4-6/prompt.md)를 참고하세요.

- three.js 0.160.0, 단일 HTML(784줄), 외부 에셋 없음.
- 3종 9마리(베타 1, 네온테트라 5, 구피 3). 네온테트라는 이웃과 계산하지 않고 공유 중심점을 따라 움직입니다.
- 밝기·색온도·환경광 슬라이더와 야간 모드. 4개 분류(물고기·바위·수초·유목) 명언 15개.
- 드래그로 돌리고 스크롤로 확대합니다. 가만히 두면 천천히 자동 회전합니다.
- 코스틱은 무늬 없이 움직이는 점광원이고 유목은 원기둥 조합이라, 기법 표의 코스틱·튜브 항목은 빠졌습니다.
- 바로 실행: https://outliner-coach.github.io/aquagarden-bench/#claude-opus-4-6
