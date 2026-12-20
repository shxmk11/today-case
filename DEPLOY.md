# 배포 안내 (Render + TiDB Cloud)

화면과 서버를 Node 서버 하나로 묶어 Render 무료 웹 서비스에 배포, DB는 MySQL 호환인 TiDB Cloud 무료 플랜 사용.

## 1. DB 생성 (TiDB Cloud)
1. tidbcloud.com 가입 후 Starter(무료) 클러스터 생성
2. 클러스터의 Connect 화면에서 Host, Port(4000), User, Password 확인
3. MySQL Workbench에서 새 연결 생성, SSL을 "Require"로 설정해 접속
4. `db/schema.sql` 실행 (`today_case` DB 생성)

## 2. 서버 배포 (Render)
1. render.com 가입 후 New → Blueprint → GitHub 저장소 `today-case` 연결
2. `render.yaml`로 서비스가 만들어지면 환경 변수 입력:
   `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `GROQ_API_KEY`
3. 배포 완료 후 `https://<서비스이름>.onrender.com` 에서 플레이

## 참고 사항
- 무료 웹 서비스는 15분 동안 접속이 없으면 잠들고, 다음 접속 시 깨어나는 데 1분 정도 소요
- main에 머지하면 Render가 자동으로 재배포
- 심문(AI 호출)은 IP마다 분당 10회, 하루 200회로 제한. `RATE_PER_MINUTE`, `RATE_PER_DAY`로 조정 가능
- 스키마 변경 시 TiDB에서 `db/schema.sql` 재실행 필요 (계정과 로그인 정보는 유지, 플레이 기록은 초기화)
- 키와 DB 비밀번호는 Render 대시보드에만 입력, 저장소에는 올리지 않음
