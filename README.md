# 노코드 자동화 미션 - 구글폼 설문 자동 분류 및 알림 시스템

## 프로젝트 개요

구글폼으로 수집한 설문 응답(이름, 연락처, 이메일, 연령대)을
연령대 기준(40세 미만 / 40세 이상)으로 자동 분류하여
각각 다른 구글시트에 저장하고, 동시에 디스코드 채널로 응답 내용을 실시간 알림하는 자동화 워크플로우입니다.

반복적으로 발생하는 "응답 확인 → 수기 분류 → 시트 정리 → 팀 공유" 과정을
사람의 개입 없이 자동으로 처리하도록 설계했습니다.

---

## 핵심 개념 정의 (Trigger & Action) 

자동화 워크플로우는 **Trigger(방아쇠)** 와 **Action(동작)** 의 조합으로 구성됩니다.

### Trigger (트리거)
- **정의**: 워크플로우 실행을 **시작시키는 조건이 되는 이벤트**입니다. "이런 일이 발생하면 자동화를 시작하라"는 신호 역할을 합니다.
- **특징**: 하나의 워크플로우에는 원칙적으로 1개의 Trigger가 존재하며, 이 이벤트가 감지될 때까지 워크플로우는 대기 상태입니다.
- **본 프로젝트 예시**: `구글폼에 새로운 응답이 제출됨` → 이 이벤트가 감지되면 워크플로우가 시작됩니다.

### Action (액션)
- **정의**: Trigger가 발생한 후 **실제로 수행되는 작업(처리)** 입니다. "그러면 이 일을 하라"에 해당하는 실행 단계입니다.
- **특징**: 하나의 워크플로우에 여러 개의 Action을 연결할 수 있으며, 순차 또는 조건 분기에 따라 실행됩니다.
- **본 프로젝트 예시**: 
  - `40세 미만 시트에 행 추가` 
  - `40세 이상 시트에 행 추가` 
  - `디스코드 채널에 메시지 발송`

> 요약: **Trigger는 "언제(When)"**, **Action은 "무엇을(What to do)"** 을 정의합니다.

---


## 워크플로우 구조
[Trigger] 구글폼 새 응답 제출
|
v
[조건 분기] 연령대 판별
|-- 40세 미만 --> [Action] "40세 미만" 시트에 행 추가
|
|-- 40세 이상 --> [Action] "40세 이상" 시트에 행 추가
|
v
[Action] 디스코드 일반 채널로 응답 내용 메시지 발송


- Trigger (1개): 구글폼 새 응답 감지
- Action (3개): 시트 저장 2개 + 디스코드 메시지 1개
- 조건 분기 (1개): 연령대 기준 Router(Make) / Filter, Path(Zapier)

---

# 프로젝트 1 - Make vs Zapier 비교 구현

동일한 워크플로우를 Make와 Zapier 두 도구로 각각 구현하고 비교했습니다.

## 1. Make 구현

| 단계 | 모듈 | 설명 |
|------|------|------|
| Trigger | Google Forms - Watch Responses | 새 응답 감지 |
| Router | 연령대 분기 | 40세 미만 / 40세 이상 두 경로 |
| Action 1 | Google Sheets - Add a Row | "40세 미만" 시트 저장 |
| Action 2 | Google Sheets - Add a Row | "40세 이상" 시트 저장 |
| Action 3 | Discord - Send a Message | 일반 채널 알림 |



Make 워크플로우 구성 화면


<img width="1548" height="693" alt="Screenshot 2026-08-04 172046" src="https://github.com/user-attachments/assets/c44abbec-6e4a-43b1-80a3-e5513d65cc40" />



Make 실행 결과 화면


<img width="906" height="888" alt="image" src="https://github.com/user-attachments/assets/509feaad-a0f9-4eea-81e4-4fd9780630c4" />


<img width="742" height="818" alt="Screenshot 2026-08-04 172326" src="https://github.com/user-attachments/assets/e60edead-baae-43c9-aa5d-c6335078b2c5" />


<img width="688" height="819" alt="Screenshot 2026-08-04 172354" src="https://github.com/user-attachments/assets/d2c6657a-63b9-4df1-b0b9-9efe2b1e8073" />


<img width="928" height="865" alt="Screenshot 2026-08-04 172244" src="https://github.com/user-attachments/assets/3bb8185d-dbc1-4423-9790-492434fc3cc1" />



## 2. Zapier 구현

| 단계 | 모듈 | 설명 |
|------|------|------|
| Trigger | Google Forms - New Response in Spreadsheet | 새 응답 감지 |
| Filter / Path | 연령대 조건 분기 | 40세 미만 / 40세 이상 |
| Action 1 | Google Sheets - Create Spreadsheet Row | "40세 미만" 시트 저장 |
| Action 2 | Google Sheets - Create Spreadsheet Row | "40세 이상" 시트 저장 |
| Action 3 | Discord - Send Channel Message | 일반 채널 알림 |


Zapier 워크플로우 구성 화면


<img width="908" height="792" alt="Screenshot 2026-08-04 172654" src="https://github.com/user-attachments/assets/4185850f-316c-4ea7-84ca-2d2d1317929e" />


Zapier 실행 결과 화면


<img width="983" height="869" alt="Screenshot 2026-08-04 173609" src="https://github.com/user-attachments/assets/66adea76-dac7-41ee-82b0-8bfe2884ee41" />


Zapier의 Paths는 유료 전용이라 무료 Filter로 조건 로직만 검증했고, 다중 경로 동시 실행이 필요한 이번 미션에는 무료로 가능한 Make의 Router가 더 적합했습니다.

---

## 3. Make vs Zapier 비교 분석

| 비교 항목 | Make | Zapier |
|-----------|------|--------|
| UI/UX | 시각적 노드(블록) 기반, 데이터 흐름을 한눈에 파악 | 위에서 아래로 이어지는 리스트 단계형, 단순 직관적 |
| 설정 난이도 | 초기 학습 곡선 있음 (모듈, 매핑 개념 필요) | 초보자 친화적, 안내가 친절함 |
| 조건 분기 방식 | Router 1개로 다중 경로 동시 처리 가능 | Filter 또는 Paths(유료 요소)로 분기 |
| 무료 플랜 범위 | 월 1,000 Operations, 최소 15분 간격 | 월 100 Tasks, 15분 폴링 간격 |
| 실행 로그 확인 | 실행 히스토리에서 모듈별 입출력 데이터 상세 확인 | Task History로 성공/실패 및 데이터 확인 |
| 가격 구조 | Operation(모듈 실행) 단위 과금 | Task(Action 실행) 단위 과금 |



### 각 도구 장단점

Make

- 장점: Router로 다중 분기를 깔끔하게 처리, 실행 로그가 상세해 디버깅 편리, 동일 작업 대비 무료 실행량이 넉넉함
- 단점: 모듈 및 데이터 매핑 개념을 익히는 초기 진입 장벽

Zapier

- 장점: 설정이 빠르고 직관적, 연동 앱 안내 문서가 풍부해 입문자에게 적합
- 단점: 무료 플랜 Task 제한이 빠듯하고, 다중 경로(Paths)는 유료 플랜 필요

### 어떤 상황에 적합한가

- Make: 조건 분기가 여러 갈래이고 데이터 가공이 복잡하며, 무료 범위 내에서 실행량을 아껴야 할 때 적합
- Zapier: 단순한 일대일 자동화를 빠르게 세팅하거나, 다양한 앱 연동을 직관적으로 구성할 때 적합
- 이번 미션처럼 연령대 다중 분기가 필요한 경우 Make의 Router가 더 효율적이었습니다.

---

# 프로젝트 2 - 자유 주제 자동화 설계 및 구현

## 1. 반복 업무 정의

설문으로 참가자를 모집할 때, 응답을 하나씩 확인해
연령대별로 분류하고 정리하여 팀에 공유하는 작업을 매번 수동으로 반복하고 있었습니다.
응답이 늘어날수록 소요 시간이 늘고 분류 실수 가능성도 커집니다.

## 2. 선정 도구 및 이유

- 선정 도구: Make
- 선정 이유:
  - 연령대 기준 다중 분기(Router) 설계가 직관적이고 관리가 쉬움
  - Google Sheets, Discord 커넥터를 무료 플랜(월 1,000 ops) 내에서 사용 가능
  - 실행 로그에서 모듈별 데이터를 확인할 수 있어 오류 추적이 편리

## 3. 워크플로우 흐름 설명

1. Trigger: 구글폼에 새 응답이 제출되면 자동 감지
2. 조건 분기(Router): 응답의 연령대 값 기준으로 경로 분리
   - 40세 미만 -> 3번 경로
   - 40세 이상 -> 4번 경로
3. Action: "40세 미만" 구글시트에 응답 행 추가
4. Action: "40세 이상" 구글시트에 응답 행 추가
5. Action: 디스코드 일반 채널에 응답 메시지 발송

## 4. 구현 및 실행 결과

Make 워크플로우 구현 화면


<img width="867" height="861" alt="image" src="https://github.com/user-attachments/assets/7d84dca0-4320-4226-9ad4-d4c6dc528eb1" />



<img width="1184" height="632" alt="Screenshot 2026-08-04 174253" src="https://github.com/user-attachments/assets/f4630836-a5e5-4079-af46-c5b4fe7d4e04" />


40세 미만 응답 실행 결과 (시트 저장 + 디스코드 알림)

<img width="584" height="933" alt="Screenshot 2026-08-04 174426" src="https://github.com/user-attachments/assets/d874dbad-5ea9-4416-a15a-74fca9963109" />


<img width="879" height="691" alt="Screenshot 2026-08-04 174514" src="https://github.com/user-attachments/assets/27ad2106-7fa8-4e8f-9e65-0dcb685243fd" />



40세 이상 응답 실행 결과 (시트 저장 + 디스코드 알림)

<img width="667" height="938" alt="Screenshot 2026-08-04 174617" src="https://github.com/user-attachments/assets/cfb7237a-f366-4ebe-a686-11f3373a0684" />


<img width="911" height="702" alt="Screenshot 2026-08-04 174654" src="https://github.com/user-attachments/assets/6bccafe6-27a4-4158-a0ae-5b14bf005788" />



두 분기 경로가 각각 1회 이상 실행된 결과를 확인할 수 있습니다.
Trigger(폼 제출) 발생 시 자동으로 실행됨을 확인했습니다.

---

## 보안 처리 안내

응답자 정보(이름, 연락처, 이메일)는 워크플로우 테스트를 위해
사전에 설정한 가상 인물의 더미 데이터를 사용했습니다.
실제 개인정보가 포함되어 있지 않으므로 별도의 마스킹 처리 없이 공개합니다.

---

## 회고

- Trigger와 Action의 역할, 조건 분기(Router/Filter)의 동작 원리를 직접 구현하며 이해했습니다.
- 같은 워크플로우라도 Make는 Router로 다중 경로를, Zapier는 Paths로 조건을 처리하는 등 도구별 접근 방식이 다르다는 점을 체감했습니다.
- Make가 다중 분기와 무료 실행량 측면에서 이번 미션에 더 적합하다는 근거 있는 결론을 얻었습니다.

---

