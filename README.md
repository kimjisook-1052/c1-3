노코드 자동화 기초: Make & Zapier로 Google Form 자동화하기


📋 전체 흐름 미리보기
code
📋 복사
Google Form 제출
    ↓
[조건 분기] 나이 50살 미만 / 이상
    ↓                    ↓
Google Sheets      Google Sheets
(20대~40대)        (50대~)
    ↓                    ↓
Discord 알림       Discord 알림
(다른 메시지)      (다른 메시지)
🔧 1단계: 준비물 확인
시작하기 전에 다음을 준비하세요:

항목	필요 여부	설명
Google 계정	✅ 필수	Gmail, Google Form, Google Sheets 사용
Discord 서버	✅ 필수	테스트용 채널 1개 필요
Make 계정	✅ 필수	make.com 무료 가입
Zapier 계정	✅ 필수	zapier.com 무료 가입
계정 생성 팁:

Make, Zapier 모두 Google 계정으로 빠르게 가입 가능합니다
Discord는 이미 있다면 기존 서버 사용, 없으면 테스트용 새 서버 1개 만들기
📝 2단계: Google Form 만들기
2-1) Google Form 생성
Google Forms 접속
"+" 버튼 클릭 → 새 양식 만들기
제목: 설문조사 - 나이 성별 이메일
2-2) 질문 3개 추가
질문 1: 나이

질문: 나이를 입력해주세요
유형: 단답형 (숫자만 입력)
질문 2: 성별

질문: 성별을 선택해주세요
유형: 객관식
선택지: 남성, 여성
질문 3: 이메일

질문: 이메일을 입력해주세요
유형: 단답형
2-3) 응답 수집 설정
상단 "응답" 탭 클릭
Google Sheets 아이콘 클릭 → "새 스프레드시트 만들기"
스프레드시트 이름: 설문조사_응답
✅ 결과: Google Sheets에 자동으로 응답이 기록됩니다

🔗 3단계: Discord Webhook 설정
Make와 Zapier에서 Discord로 메시지를 보내려면 Webhook URL이 필요합니다.

3-1) Discord 서버에서 Webhook 생성
Discord 서버 진입
왼쪽 채널 목록에서 테스트 채널 우클릭
"채널 수정" → "연동" → "웹훅"
"새 웹훅" 클릭
이름: Make_Zapier_Test
"웹훅 URL 복사"
code
📋 복사
예시: https://discordapp.com/api/webhooks/123456789/abcdefg...
⚠️ 중요: 이 URL을 안전한 곳에 메모해두세요 (나중에 사용)

⚙️ 4단계: Make에서 워크플로우 만들기
4-1) Make 로그인 및 시나리오 생성
make.com 접속 → 로그인
"Create a new scenario" 클릭
이름: Google Form to Sheets & Discord (Make)
4-2) Trigger 설정: Google Form 응답 감지
빈 박스 클릭 (첫 번째 모듈)
"Google Forms" 검색 → 선택
"Watch Responses" 선택
"Create a connection" 클릭 → Google 계정 로그인
Form 선택: 위에서 만든 설문조사 - 나이 성별 이메일 선택
"OK" 저장
✅ 확인: Trigger가 설정되었습니다

4-3) 조건 분기 추가: 나이 50살 기준
Trigger 오른쪽 "+" 버튼 클릭
"Router" 검색 → 선택 (분기를 만드는 모듈)
"OK" 클릭
Router 설정:

기본 경로(Default route)는 자동 생성됨
"Add a route" 클릭 → 첫 번째 분기 추가
첫 번째 분기: 50살 미만

조건 설정:
왼쪽: 나이 (Form의 나이 필드)
중간: < (작음)
오른쪽: 50
두 번째 분기: 50살 이상 (자동 생성됨)

조건: 첫 번째 분기가 아닌 경우 (자동)
4-4) Action 1: Google Sheets에 기록
첫 번째 분기 (50살 미만):

첫 번째 분기 아래 "+" 클릭
"Google Sheets" 검색 → "Add a Row" 선택
Connection: Google 계정 선택
Spreadsheet: 설문조사_응답 선택
Sheet: Form Responses 1 선택
매핑 설정:
나이: Age (Form 필드)
성별: Gender
이메일: Email
분류: 20대~40대 (직접 입력)
두 번째 분기 (50살 이상):

두 번째 분기 아래 "+" 클릭
동일하게 "Google Sheets" → "Add a Row"
동일한 설정하되, 분류는 50대 이상 입력
4-5) Action 2: Discord 알림 보내기
첫 번째 분기 (50살 미만):

Google Sheets 모듈 오른쪽 "+" 클릭
"HTTP" 검색 → "Make a request" 선택
설정:
URL: 위에서 복사한 Discord Webhook URL
Method: POST
Headers: 추가 안 함
Body type: JSON
Request content:
json
📋 복사
{
  "content": "✅ 20대~40대 응답자 등록됨\n이름: [성별]\n이메일: [Email]"
}
두 번째 분기 (50살 이상):

동일하게 HTTP 모듈 추가
Request content:
json
📋 복사
{
  "content": "🎯 50대 이상 응답자 등록됨\n이름: [성별]\n이메일: [Email]"
}
4-6) 저장 및 활성화
왼쪽 상단 "Save" 클릭
"Turn on" 토글 활성화
✅ Make 워크플로우 완성!

⚙️ 5단계: Zapier에서 워크플로우 만들기
5-1) Zapier 로그인 및 Zap 생성
zapier.com 접속 → 로그인
"Create Zap" 클릭
이름: Google Form to Sheets & Discord (Zapier)
5-2) Trigger 설정
"Trigger" 섹션
"Google Forms" 검색 → 선택
"New Response in Spreadsheet" 선택
Account: Google 계정 연결
Spreadsheet: 설문조사_응답 선택
Worksheet: Form Responses 1 선택
"Continue"
5-3) 조건 분기 추가
"+" 버튼 → "Filter" 추가
조건 설정:
Field: 나이 선택
Condition: Less than (작음)
Value: 50
"Continue"
⚠️ 주의: Zapier의 Filter는 조건을 만족하는 경우만 진행합니다.
50살 이상인 경우를 처리하려면 별도의 Zap 2개를 만들어야 합니다.

5-4) Action 1: Google Sheets 기록 (50살 미만)
"Action" 섹션
"Google Sheets" → "Create Spreadsheet Row"
Spreadsheet: 설문조사_응답
Worksheet: Form Responses 1
매핑:
나이: Age
성별: Gender
이메일: Email
분류: 20대~40대 (직접 입력)
"Continue"
5-5) Action 2: Discord 알림 (50살 미만)
"+" → "Webhooks by Zapier" 검색
"POST" 선택
설정:
URL: Discord Webhook URL
Payload Type: JSON
Data:
json
📋 복사
{
  "content": "✅ 20대~40대 응답자 등록됨\n이메일: [Email]"
}
"Continue" → "Publish"
✅ Zap 1 (50살 미만) 완성!

5-6) Zap 2 만들기: 50살 이상
다시 "Create Zap"
이름: Google Form to Sheets & Discord - 50+ (Zapier)
Trigger: 동일 (Google Forms)
Filter 조건:
Field: 나이
Condition: Greater than or equal to
Value: 50
Action 1: Google Sheets (분류: 50대 이상)
Action 2: Discord (다른 메시지)
"Publish"
✅ Zapier 워크플로우 완성!

🧪 6단계: 테스트하기
6-1) Google Form 제출
Google Form 링크 공유 (또는 본인이 직접 제출)
테스트 데이터 1: 나이 35, 성별 남성, 이메일 test1@gmail.com
테스트 데이터 2: 나이 55, 성별 여성, 이메일 test2@gmail.com
6-2) 결과 확인
Make:

시나리오 페이지 → "Execution history" 확인
각 분기가 실행되었는지 확인
Zapier:

Zap 페이지 → "Task history" 확인
각 Zap이 실행되었는지 확인
Google Sheets:

응답 시트에 2개 행이 추가되었는지 확인
Discord:

채널에 2개의 다른 메시지가 도착했는지 확인
📊 7단계: 비교 분석 보고서 작성
다음 항목을 비교해서 Markdown 문서로 작성하세요:

markdown
📋 복사
# Make vs Zapier 비교 분석

## 1. UI/UX
- **Make:** 시각적 노드 기반, 드래그 앤 드롭
- **Zapier:** 리스트 기반, 단계별 설정

## 2. 설정 난이도
- **Make:** 초기 학습 곡선 있음, 라우터 개념 이해 필요
- **Zapier:** 더 직관적, 필터 개념이 간단함

## 3. 조건 분기 처리
- **Make:** Router로 여러 분기 동시 처리 가능
- **Zapier:** Filter는 조건 만족 시만 진행 (50+ 처리 위해 Zap 2개 필요)

## 4. 연동 서비스
- **Make:** Google Forms, Sheets, Discord 모두 지원
- **Zapier:** 동일하게 모두 지원

## 5. 무료 플랜
- **Make:** 1,000 Operations/월
- **Zapier:** 100 Tasks/월 (더 제한적)

## 6. 실행 로그
- **Make:** 단계별 데이터 확인 가능, 디버깅 용이
- **Zapier:** Task History에서 기본 정보만 확인

## 결론
- **Make:** 복잡한 분기 처리가 필요한 경우 추천
- **Zapier:** 간단한 선형 워크플로우에 추천


디스코드 웹후크 https://discord.com/api/webhooks/1529049211319095387/i07Hwwby0vv21ojwLhW01EX9XHVj8ZHEfOzTRgKV6OpLDBxNfUVQoyAu8dZ8kZKI8HKO
