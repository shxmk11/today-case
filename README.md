# 오늘의 사건

AI가 연기하는 용의자를 심문하고, 현장을 조사해 모은 단서로 범인을 지목하는 웹 머더미스터리 게임.

- 플레이: https://today-case.onrender.com (무료 서버라 첫 접속 시 깨어나는 데 1분 정도 소요)
- 데이터베이스 설계 과제에서 만든 MySQL 스키마(`db/schema.sql`)를 실제 게임 DB로 사용

## 주요 기능

- **사건 4개**: 겨울 별장(클로즈드 서클), 마지막 여름(연애 리얼리티), 가장 완벽한 결혼식(블랙코미디), 동기끼리 왜 이래(블랙코미디). 모든 사용자가 같은 사건을 공유하고, 사건마다 범인 고정
- **현장 조사**: 장소별 일러스트에서 조사 지점을 골라 단서 획득. 조사 횟수 제한이 있고, 다 쓰면 「조사 무제한」 선택 가능. 일부 지점은 특정 단서나 추론을 얻어야 열림
- **단서 연결과 추론**: 단서 2개를 골라 맞는 조합이면 추론 획득. 연결은 조사 횟수를 쓰지 않음. 추론에 다 쓰인 단서는 목록에서 정리
- **AI 심문**: iMessage 형태의 채팅으로 용의자 심문. 기본 질문 4개(알리바이, 관계, 목격, 마지막으로 본 시각)는 미리 써 둔 답으로 즉시 응답하고, 자유 질문은 인물당 3회까지 LLM이 인물 설정에 맞춰 답변
- **증거 제시**: 찾은 단서를 사진처럼 첨부해 제시. 거짓말은 범인만 하고, 증거에 막히면 한 걸음 물러난 이야기로 수정. 증거별 반응은 DB에 고정해 매번 같은 답 유지
- **인물 관계도**: 단서와 추론을 얻을수록 관계선(원한, 관계, 불확실)이 드러나는 그래프
- **자동 타임라인과 메모**: 진술과 단서의 시각을 시간순으로 자동 정렬, 사건별 메모 저장
- **범인 지목과 진상 공개**: 범인과 근거 추론 2개(알리바이를 깨는 추론, 범인과 범행을 잇는 추론)로 지목. 맞히면 진상과 전체 타임라인 공개, 진상에 대한 AI 질문 10회 제공
- **기록**: 로그인 없이 게스트로 바로 플레이, 가입하면 게스트 기록을 계정으로 이전. 진행 중인 사건 이어하기, 실패한 사건은 지목 직전부터 재도전

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 프론트엔드 | React, TypeScript, Vite |
| 백엔드 | Node.js, Express, TypeScript |
| DB | MySQL (배포는 MySQL 호환 TiDB Cloud) |
| LLM | Groq `openai/gpt-oss-120b` 기본, 환경 변수로 제공자 전환 가능 |
| 배포 | Render 웹 서비스 (main 머지 시 자동 배포) |

## 폴더 구성

| 폴더 | 내용 |
|---|---|
| `client/` | 사건 선택, 현장 조사, 단서 보드, 심문 채팅, 관계도, 범인 지목, 결과 화면 |
| `client/public/` | 현장 일러스트, 평면도, 인물 얼굴, 파비콘 |
| `server/src/` | REST API(`routes.ts`), DB 연결, LLM 프롬프트 구성(`llm.ts`), 게스트·로그인 인증, 요청 제한 |
| `server/scenarios/` | 범인 대사 회귀 테스트용 심문 시나리오 |
| `db/schema.sql` | 테이블 30개, 뷰 2개, 사건 4개 데이터 |

## DB 설계

| 영역 | 테이블 |
|---|---|
| 사건 정의 | `case_file`, `autopsy`, `scene`, `spot`, `fact` |
| 인물 | `game_character`, `character_relation`, `character_fact`(숨긴 사실), `alibi`(거짓 여부, 거짓은 범인만), `relation_stage` |
| 단서와 추론 | `clue`, `deduction`, `deduction_clue`, `hint`(범인의 변명 계획) |
| 미리 쓴 답변 | `basic_answer`(기본 질문), `evidence_answer`(증거 제시 반응) |
| 플레이 기록 | `member`, `login_session`, `play`, `participant`, `spot_search`, `clue_discovery`, `link_attempt`, `interrogation`, `memo`, `timeline_entry`, `suspect_mark`, `truth_question` |
| 지목 | `accusation`, `accusation_evidence` |
| 뷰 | `vw_Suspect`(용의자 목록), `vw_Record`(전적) |

범인 여부, 진상, 숨긴 사실은 지목 전까지 클라이언트로 보내지 않음.

## 게임 흐름과 DB

| 행동 | 쓰는 테이블 |
|---|---|
| 수사 시작 | `member`(게스트 또는 회원), `play`, `participant` |
| 현장 조사 | 조사 지점(`spot`)을 열 때마다 `spot_search`에 조사 1회 기록, 그곳의 단서를 `clue_discovery`에 추가. 조사 횟수는 `case_file.investigation_limit` |
| 단서 연결 | 고른 단서 2개가 `deduction_clue`의 재료와 같으면 `deduction` 획득, 시도는 `link_attempt`에 저장 |
| 심문 | 기본 질문은 `basic_answer`에서 바로 응답. 자유 질문은 `game_character`, `character_relation`, `character_fact`, `alibi`로 프롬프트를 구성해 LLM 호출 후 `interrogation`에 저장 |
| 증거 제시 | `evidence_answer`에 저장된 반응을 우선 사용. 범인은 `hint`에서 해당 증거의 변명만 받아 답변 |
| 증언 단서 | `clue.character_id`가 있는 단서. 인물이 답변에서 실제로 털어놓았을 때만 `clue_discovery`에 추가 |
| 범인 지목 | `accusation`, `accusation_evidence`, `play.result` 저장 후 진상(`case_file.truth`)과 `fact` 타임라인 공개 |

## 로컬 실행

1. MySQL Workbench(또는 `mysql` 명령)로 `db/schema.sql`을 실행해 `today_case` DB 생성
2. 서버 환경 변수 설정
   ```bash
   cp server/.env.example server/.env
   # DB_PASSWORD, GROQ_API_KEY 입력 (무료 키는 console.groq.com/keys, 키가 없으면 모의 모드로 동작)
   ```
3. 설치 후 실행
   ```bash
   npm install
   npm run dev
   ```
   브라우저에서 http://localhost:5173 접속. 서버는 3001번 포트 사용

배포 방법은 [DEPLOY.md](DEPLOY.md) 참고.

## 앞으로 할 일

- 힌트 버튼
- 1인 범인 모드: 플레이어가 범인 역, AI 탐정이 심문
- 사건 추가
