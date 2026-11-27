# 🤖 LLM 기반 자율 로봇 에이전트 개발 프로젝트

> 2026 한성대학교 AI·SW 산학연계 프로젝트 해외연수 · Menlo Research 산학 프로젝트 · 4팀 **사파리**<br>
> 🏆 최종발표 **3위**

---

<p align="center">
  <img width="800" src="./docs/images/levels.jpg" alt="Level 0, 1, 2 도전 결과">
</p>

---

## 📋 작품 설명

### 💬 개발 개요
#### 1. 개발 배경 및 필요성

&nbsp;&nbsp;AI 기술은 텍스트·이미지 생성을 넘어 실제 물리 환경에서 행동하는 피지컬 AI로 확장되고 있다. 물류 창고처럼 물건을 정해진 위치로 반복해서 옮기는 작업은 자동화 효과가 크지만, 실제 로봇은 같은 명령을 줘도 장애물에 막히거나 목표를 잘못 인식하는 등 결과가 매번 다르다. 그래서 명령을 그대로 실행하는 코드보다 **관찰 → 판단 → 실행 → 검증**을 반복하며 실패에서 복구하는 에이전트 구조가 필요했다.

#### 2. 개발 목표

> 시뮬레이션 창고에서 로봇이 자연어 명령 *"Find and sort cubes from the source area into their matching destination pads."* 를 받아, 큐브를 찾아 색상에 맞는 목적지 패드로 옮기는 LLM 기반 자율 에이전트를 구현하는 것을 목표로 한다.

* 큐브 색상별 목적지: **빨강 → B, 초록 → C, 파랑 → D, 노랑 → E**
* 큐브 색상 순서나 로봇 시작 위치가 바뀌어도 **코드 수정 없이** 동작
* 고정 스크립트가 아니라 **LLM이 상위 결정을 내리는 루프**를 반드시 포함
* 10분 시뮬레이션 동안 옮긴 큐브 수로 평가

#### 3. 레벨별 과제와 결과

| Level | 조건 | 결과 (10분당 배송 큐브 수) |
| --- | --- | --- |
| **Level 0** · Full State | `scene_state`, 정확한 entity ID, entity 대상 `go_to` 사용 가능 | **12개** |
| **Level 1** · Adaptive Navigation | entity ID 없이 카메라 관찰 + `robot_status`로 목적지 좌표 추정 | 최대 **9개** |
| **Level 2** · Autonomous Vision | 카메라만 사용하는 vision 에이전트 | **1개** |

---

### 👥 역할 분담

4명이 레벨을 나눠 구현했으며, 팀의 최종 제출 레벨은 **Level 1**이다.

| 이름 | 담당 |
| --- | --- |
| 장수정 (팀장) | Level 2 구조 정리, Level 1 개선 방향 제안, 프로젝트 일정 관리 |
| **정동오** | **Level 0 코드 구현, LLM 기반 batch delivery 구조 구현** |
| 김준호 | Level 2 코드 구현, VLM 기반 접근 시도, 이미지 압축 문제 공유 |
| 변정원 | Level 1 최종 구조 정리 및 코드 구현 |

> 이 저장소의 워크숍 노트북과 `menlo_runner` 지원 패키지는 Menlo Research에서 제공한 워크숍 자료이고, 본인 코드는 [`menlo_runner/programs/project/ko/level_0_project.py`](./menlo_runner/programs/project/ko/level_0_project.py)(starter의 지원 코드 포함 약 900줄)이다. Level 1·2 팀 코드는 저장소에 포함되어 있지 않다.

---

### ⚙️ Level 0 에이전트 (본인 구현)
#### 1. 설계 방향 — LLM은 판단, 코드는 실행

<p align="center">
  <img width="700" src="./docs/images/level0-flow.jpg" alt="Level 0 기본 동작 흐름">
</p>

&nbsp;&nbsp;처음에는 매 사이클마다 LLM에게 "다음에 할 행동 하나"를 물었는데, 큐브 하나를 옮기는 데도 LLM 왕복이 여러 번 생겼다. 그래서 LLM은 **전략·복구 판단**(`next_action`, `batch_limit`)만 JSON으로 내리고, 실제 이동·집기·놓기·검증은 코드(executor)가 배치 단위로 반복하도록 역할을 나눴다.

```mermaid
flowchart LR
    O["Observe<br/>scene_state"] --> R{"직전 결정 재사용 가능?<br/>navigate_to_cube + 남은 큐브"}
    R -- 예 --> E
    R -- 아니오 --> LLM["LLM 결정<br/>JSON"] --> V{"parse · validate"}
    V -- 재시도 초과 --> FB["fallback_decision"] --> E
    V -- 통과 --> E["Executor batch<br/>navigate → pick → place → verify"]
    E --> M["AgentMemory 갱신"] --> O
```

#### 2. 동작 흐름

1) `scene_state`로 보이는 큐브, 들고 있는 큐브, 배송 완료 큐브를 관찰
2) 직전 결정이 `navigate_to_cube`이고 큐브가 남아 있으면 **LLM 호출 없이** 같은 결정을 재사용
3) 아니면 관찰 결과·메모리·직전 결과를 압축한 JSON을 LLM에 보내 다음 결정을 받음
4) `parse_agent_decision` → `validate_decision`으로 허용된 action인지, 대상 큐브가 실제로 있는지, `batch_limit`이 범위 안인지 확인
5) 응답이 계속 잘못되면(최대 2회 재시도) 가장 가까운 큐브부터 배송하는 `fallback_decision`으로 전환
6) executor가 최대 30개까지 연속 배송하며 각 큐브마다 `navigate → pick → place → verify` 수행
7) 결과를 `AgentMemory`(완료 · 실패 · skip 목록, 로그)에 반영하고 다시 관찰

#### 3. 안정성 처리

- **허용 action 제한** — `search_cube`, `navigate_to_cube`, `pick_cube`, `place_cube`, `recover`, `skip_target`, `stop` 등 9개만 허용
- **실패 큐브 skip** — 같은 큐브에서 2회 실패하면 skip 목록에 넣어 다른 큐브부터 처리
- **배송 완료 재검증** — 놓은 뒤 다시 관찰해서 큐브가 시야에서 사라졌을 때만 완료로 인정
- **넘어짐 감지** — 로봇 상태가 `fallen`이면 즉시 루프 종료
- **실행 로그** — `llm_decision_count`, `batch_cycles`, 이벤트 로그를 남겨 실행 후 확인

---

### 🧭 팀 최종 구조 (Level 1)
#### 1. 초기 설계의 문제와 최종 구조

&nbsp;&nbsp;초기에는 상태 판단부터 객체 확인까지 LLM/VLM에 맡겼지만, 색상 오분류(blue → green)나 긴 프롬프트로 인한 불완전한 응답, 잦은 VLM 호출로 인한 지연 때문에 로봇 제어가 불안정했다. 최종 구조에서는 **LLM은 통솔, OpenCV와 코드는 실행**을 맡도록 역할을 나눴다.

<p align="center">
  <img width="700" src="./docs/images/level1-architecture.jpg" alt="Level 1 최종 구조">
</p>

<p align="center">
  <img width="700" src="./docs/images/level1-diagram.jpg" alt="Level 1 로봇 에이전트 동작 다이어그램">
</p>

#### 2. OpenCV 기반 목적지 좌표 추정

1) **표지판 감지** — 글자 템플릿 매칭과 배경색 검증으로 A~E 표지판 감지, bounding box 추출
2) **거리 추정** — `distance ≈ K / sign_size` (K는 사전 캘리브레이션 값)
3) **방향 계산** — 화면 중심 오프셋으로 bearing을 구하고 `theta = robot_yaw + bearing`
4) **좌표 변환** — `target_x = robot_x + cos(θ) × dist`, `target_y = robot_y + sin(θ) × dist`로 월드 좌표를 계산해 메모리에 저장·재사용

<p align="center">
  <img width="700" src="./docs/images/coordinate-estimation.jpg" alt="OpenCV 기반 목적지 좌표 추정">
</p>

#### 3. 주요 트러블슈팅

- **기본 회전·이동 방향 정의** — 앞으로 회전보다 뒤로 회전이 더 안정적이어서 기본 동작으로 사용
- **목적지 보정 이동** — 이동 후 같은 방향으로 한 번 더 보정해 로봇이 목적지를 바라보게 함
- **반복 스캔 지연** — 이미지 캐싱과 메모리 활용으로 중복 스캔 제거
- **장애물로 인한 `go_to` 정체** — 1.5초 동안 움직이지 않으면 이동을 취소하고, 현재 카메라 이미지를 VLM에 보내 후진·회전·재시도 등 복구 행동을 추천받은 뒤 검증해서 실행

<p align="center">
  <img width="700" src="./docs/images/troubleshooting.jpg" alt="Level 1 주요 트러블슈팅">
</p>

---

### 📊 최종 결과

<p align="center">
  <img width="700" src="./docs/images/results.jpg" alt="최종 결과">
</p>

* **Level 0** — 관찰·실행·검증 루프를 안정적으로 실행, 10분에 큐브 12개 배송
* **Level 1** — 10분 내 최대 9개 배송
* **Level 2** — 카메라만 사용하는 에이전트 구조 구현, 1개 배송
* **핵심** — LLM / VLM / OpenCV / Memory의 역할 분리

---

### 📝 개발 프로그램 설명
#### 1. 파일 구성

<details>
<summary><b>프로젝트 코드</b></summary><br>

- `menlo_runner/programs/project/ko/level_0_project.py` — **본인 구현** Level 0 LLM 보조 에이전트
- `menlo_runner/programs/project/{en,ko}/level_*_starter*.py` — 레벨별 starter
- `notebooks/project/{en,ko}/` — 레벨별 starter 노트북
</details>

<details>
<summary><b>워크숍 지원 패키지 (제공 자료)</b></summary><br>

- `menlo_runner/basics.py` — 기본 SDK action wrapper
- `menlo_runner/perception.py` — HSV color blob 인식, 각도 추정
- `menlo_runner/navigation.py` — 전역 좌표 · 시각 기반 이동
- `menlo_runner/agents.py` · `llm.py` — tool-calling LLM 에이전트, LLM 호출
- `menlo_runner/completion.py` — 10분 채점 · 배송 수 집계
- `menlo_runner/cli.py` — 데모 · 세션 실행 CLI
- `notebooks/student/{en,ko}/` — Workshop 1~4 노트북
- `tests/` — 지원 패키지 테스트
</details>

#### 2. 실행 방법

```powershell
# 패키지 설치
py -m pip install -e .

# .env 파일에 API 키 설정
# MENLO_API_KEY=...
# TOKAMAK_API_KEY=...

# 세션 실행 후 Level 0 에이전트 실행
py -m menlo_runner.cli session
> custom menlo_runner.programs.project.ko.level_0_project
```

출력되는 viewer URL을 Chrome에서 열면 시뮬레이션을 볼 수 있다. 워크숍 노트북과 데모 실행 방법은 [워크숍 안내 문서](./docs/workshop/README.ko.md)([English](./docs/workshop/README.md))에 정리되어 있다.

---

## 🏆 수상

2026 AI·SW 산학연계 프로젝트 해외연수 최종발표 **3등** — 4팀 사파리 (장수정, 정동오, 김준호, 변정원)

<p align="center">
  <img width="560" src="./docs/images/award.jpg" alt="2026 AI·SW 산학연계 프로젝트 해외연수 3등 상장">
</p>

---

## 🖥️ 개발 언어
<span>
  <img src="https://img.shields.io/badge/python-%233776AB.svg?&style=for-the-badge&logo=python&logoColor=white" />
</span>

## 🖥️ 개발 도구 / 라이브러리
<span>
  <img src="https://img.shields.io/badge/opencv-%235C3EE8.svg?&style=for-the-badge&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/numpy-%23013243.svg?&style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/jupyter-%23F37626.svg?&style=for-the-badge&logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/google_colab-%23F9AB00.svg?&style=for-the-badge&logo=googlecolab&logoColor=white" />
  <img src="https://img.shields.io/badge/llm_agent-%23555555.svg?&style=for-the-badge&logoColor=white" />
</span>
