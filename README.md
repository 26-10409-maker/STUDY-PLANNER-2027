# STUDY PLANNER 2027

2027년 고등학생용 한국어 학습 플래너입니다. HTML/CSS/JavaScript로 구현된 정적 웹앱으로, 서버 없이 동작합니다.

## 실행

저장소를 내려받은 뒤 `index.html`을 열거나, 폴더에서 `python -m http.server 8000`을 실행하고 http://localhost:8000 에 접속합니다. GitHub Pages에서는 main 브랜치의 루트 디렉터리를 배포 대상으로 사용할 수 있습니다.

## 주요 기능

- 월간/주간/일간 캘린더, 일정 추가/수정/삭제
- 과목별 체크리스트, 학습 달성률, 시험 D-day
- 브라우저 로컬 저장, JSON 백업 및 ICS 내보내기
- Google Calendar 개별 일정 내보내기 및 OAuth 인증 후 일정 가져오기

## Google Calendar

Google Cloud에서 Calendar API를 활성화하고 웹 OAuth 클라이언트를 설정한 뒤 설정 메뉴에 클라이언트 ID를 입력하세요. 승인된 JavaScript 원본에는 배포 사이트의 origin을 등록해야 합니다. 비밀키를 입력하거나 저장소에 커밋하지 마세요. 읽기 권한만 요청하며 토큰은 메모리에 유지됩니다. 학교/감독 계정 정책에 따라 인증이 제한될 수 있습니다. 자동 양방향 동기화는 지원하지 않습니다. 초기 일정은 공식 학사 일정이 아닌 예시입니다.

Google 공식 문서: https://developers.google.com/identity/oauth2/web/guides/use-token-model
