# 한태경

AI 서비스를 기획하고 만듭니다. AI가 틀리거나 답의 근거가 부족하면 다시 묻거나 담당자에게 넘기도록 흐름을 짜고, 그대로 움직이는지 시험으로 확인합니다.

**관심 직무** AI 서비스 개발 · 서비스 기획 · 업무 자동화<br>
**먼저 볼 것** [포크스팟 써 보기](https://htk0810.github.io/matjip-map/) (회원가입 없이 바로 열립니다)<br>
**기록** [네이버 블로그](https://blog.naver.com/taeklog-) (주간 회고와 프로젝트 정리)

## 프로젝트

| 프로젝트 | 어떤 서비스인가 | 맡은 일 | 기간 · 인원 |
| --- | --- | --- | --- |
| [포크스팟](#포크스팟) | 가 본 곳과 가고 싶은 곳을 모으는 맛집 지도 | 기획부터 배포까지 전체 | 2026.12~ · 개인 |
| [놀다가](#놀다가) | 축제를 찾고 안전하게 귀가하도록 돕는 서비스 | 품질 시험, 장애 복구 시험, 축제 현장 기능 | 2026.11~ (진행 중) · 5명 |
| [두바퀴](#두바퀴) | 공공자전거 문의를 안내하거나 담당자에게 넘기는 자동화 | 문의 처리 흐름 설계 | 2026.11 · 5명 |
| [생활 민원 길잡이](#생활-민원-길잡이) | 동네 불편의 신고 창구와 신고문 초안을 알려 주는 서비스 | 민원 분류·신고문 작성 API | 2026.10 · 5명 |
| [베베온](#베베온) | 아기 월령에 맞는 육아 정보를 찾아 주는 도우미 | 병원·육아 정보 검색 서버 | 2026.09 · 4명 |
| [Airport](#airport) | 항공권 예약과 운영 관리 서비스 | 관리자 화면 | 2026.08 · 4명 |

### 포크스팟

[써 보기](https://htk0810.github.io/matjip-map/) · [코드](https://github.com/htk0810/matjip-map) · [기획 문서](https://github.com/htk0810/matjip-map/blob/main/docs/planning.md)

<a href="https://htk0810.github.io/matjip-map/"><img src="https://raw.githubusercontent.com/htk0810/matjip-map/main/docs/images/desktop.jpg" alt="포크스팟 화면: 왼쪽에 맛집 목록, 오른쪽에 핀이 꽂힌 지도" width="640"></a>

- 써 보기 전에 가입부터 시키지 않으려고, 맛집을 브라우저에 먼저 저장하고 여러 기기에서 쓰려는 사람만 로그인하게 했습니다.
- 두 기기에서 같은 가게를 고쳐도 양쪽 메모와 방문 날짜가 남도록, 바뀐 칸만 합치는 동기화를 구현했습니다. 저장 충돌은 자동 테스트로 재현해 확인했고, 실제 기기 두 대로 하는 확인은 남아 있습니다. ([재현 사례](https://github.com/htk0810/matjip-map/blob/main/docs/sync-case.md))
- 기능과 정책은 직접 정했고, 코드는 AI 코딩 도구인 Claude Code와 함께 작성했습니다.

`React` `Vite` `Supabase` `Playwright` `GitHub Actions`

### 놀다가

[팀 저장소](https://github.com/yubeenjjang/Final3team) · [복구 시험 결과](https://github.com/yubeenjjang/Final3team/blob/e518253e65f3e7a22447d852ed9efea3248d3805/Docs/Step%204/evidence/w51/b1/README.md) · [챗봇 입력 시험 결과](https://github.com/yubeenjjang/Final3team/blob/e518253e65f3e7a22447d852ed9efea3248d3805/Docs/Step%204/evidence/jbb/README.md)

- 축제가 끝나면 집에 가는 길을 찾는 요청이 한꺼번에 몰려 서비스가 느려질 수 있습니다. 이 상황을 재현하는 도구를 만들어, 한 번에 처리하는 요청 수를 제한하는 자동 복구가 효과가 있는지 쟀습니다. 10초 안에 길 안내를 받은 요청이 자동 복구를 껐을 때 16.6%, 켰을 때 82.7%였습니다. 노트북 한 대에서 잰 값이라 실제 운영 성능과는 다를 수 있습니다.
- 챗봇에 위험한 내용을 묻는 유해 요청 115건과 정상 요청 120건을 넣어, 정상 요청 43건이 잘못 거절되는 문제를 찾았습니다. 팀원이 지시문을 고친 뒤 다시 시험하니 유해 요청은 모두 막혔고 잘못 거절된 정상 요청은 없었습니다.
- 축제 현장에서 쓰는 빙고와 응원봉 기능을 제안하고 구현했습니다.

`Python` `FastAPI` `PostgreSQL` `Redis` `Docker`

### 두바퀴

[팀 저장소](https://github.com/ik-e/dubakwi-ttareungi-support) · [흐름 설계서](https://github.com/ik-e/dubakwi-ttareungi-support/blob/97848c112fa1aeb854a3f2e8fb9f8797d1432a8d/docs/project/WORKFLOW-DESIGN.md) · [작성한 코드 변경](https://github.com/ik-e/dubakwi-ttareungi-support/pull/16)

- 답할 수 있는 문의는 안내하고, 정보가 부족하면 되묻고, 급하거나 근거가 없으면 담당자에게 넘기도록 흐름을 나눴습니다.
- 답변을 검토하는 AI가 통과시켜도 숫자와 처리 약속을 근거와 다시 대조하게 했습니다. 근거에 없는 환불 완료를 약속하는 답변은 담당자에게 넘어갑니다.
- 멀쩡한 답을 막던 검토 기준을 고쳤습니다. 같은 문의를 20번 넣었을 때 담당자에게 넘기지 않고 답변까지 마친 횟수가 12번에서 20번으로 늘었습니다. 표현을 다르게 쓴 문의 20개로 따로 시험했을 때는 13개만 답변까지 마쳐 과제로 남았습니다. 두 시험 모두 티켓과 저장 기능은 시험용으로 대신했습니다.

`n8n` `JavaScript` `LLM` `Jira`

### 생활 민원 길잡이

[팀 저장소](https://github.com/encore-ai-campus/aio-01-p3-team4) · [장애 시험 기록](https://github.com/encore-ai-campus/aio-01-p3-team4/blob/652f226dc603a6814e3327c7c334a3394fcc0feb/docs/reports/deploy_and_recovery.md)

- AI의 답이 깨지면 다른 모델을 부르고, 그것도 실패하면 정해 둔 규칙으로 처리를 이어 가게 했습니다. 팀 배포 시험에서 깨진 응답을 한 번씩 넣은 10건이 모두 이어졌습니다. 응답 지연을 세 번 연속 넣은 5건은 재시도 한도에 걸려 실패했습니다.
- "가로등은 정상입니다"를 AI가 고장 신고로 분류해도 그대로 믿지 않고, 어떤 불편인지 다시 묻게 했습니다.

`Python` `FastAPI` `Redis` `PostgreSQL` `Docker`

### 베베온

[팀 저장소](https://github.com/jyeyeyej/team3_AI_Baby_Care_Assistant) · [검색 코드](https://github.com/jyeyeyej/team3_AI_Baby_Care_Assistant/blob/535d1dd61094701a5d09d0a3ac65d1c8d6f1912f/mcp_servers/baby_info_server/services/rag_service.py)

- 병원 검색 2개와 육아 지식 검색 5개를 AI가 불러 쓸 수 있는 도구(MCP)로 만들었습니다.
- 주제와 월령에 맞는 자료만 찾아 출처와 함께 돌려주고, 맞는 자료가 없으면 답을 만들지 않습니다.

`Python` `FastMCP` `PostgreSQL/pgvector`

### Airport

[팀 저장소](https://github.com/encore-ai-campus/aio-01-p1-team5) · [모니터 화면 코드](https://github.com/encore-ai-campus/aio-01-p1-team5/blob/8019bb682e098390dba9f3c7e6fdb95c6ee4a97c/frontend_admin/app_pages/07_realtime_monitor.py)

- 예약, 좌석, 사용자, 항공편을 관리하는 화면을 만들고, 예약과 좌석 변경을 3초마다 확인하게 했습니다.
- 로그인 정보와 오류 처리를 한곳에 모아, 운영자가 권한 문제와 연결 문제를 구분할 수 있게 했습니다.

`Python` `Streamlit`

## 다뤄 본 기술

| 분야 | 기술 |
| --- | --- |
| 서버 | Python, FastAPI, PostgreSQL, Redis |
| AI | LLM API, 자료 검색 기반 답변(RAG), MCP 도구 서버, pgvector |
| 자동화 | n8n, GitHub Actions |
| 화면 | React, Streamlit |
| 시험과 배포 | pytest, Playwright, Docker |
