# 인계 문서 — 현태의 시골버스 (claude.ai → Claude Code)

> 마지막 갱신: 2026-11-21 · Claude Code (2단계 + 키 배치 화면 추가)
> 이 문서는 단계가 끝날 때마다 Claude Code가 "1. 현재 상태"와 "3. 결정 기록"을 갱신한다.

---

## 1. 현재 상태

| 항목 | 상태 |
|---|---|
| HTML 버전 | 완성 · 배포됨 (`index.html`, 커밋 `cb00217`) |
| Unity 이전 1단계 (HTML 분석) | **완료** — `docs/01-html-analysis.md` (커밋 `3f441f9`) |
| 1단계 사용자 OK | 받음 (2026-11-20) |
| 2단계 (Unity 프로젝트 세팅) | **완료** — 저장소 `sinsiu60/hyuntae-bus-unity` (비공개), 커밋 `16b87d4`. **사용자 OK 대기 중** |
| 2단계 추가 작업: 키 배치 화면 | **완료** — 사용자 요청(휠 자동 배치 안 됨), Unity 커밋 `5734403`. **사용자 휠 테스트 대기 중** |
| 3단계 (버스 주행 이전) | 시작 전 |

### Unity 프로젝트 요약 (2단계 결과)

| 항목 | 값 |
|---|---|
| 위치 | `C:\Users\siwoo\hyuntae-bus-unity` (korai 옆), GitHub `sinsiu60/hyuntae-bus-unity` (private, Git LFS) |
| Unity | **6000.3.29f1 (6.3 LTS)** — 에디터 `Z:\unity\Unity Hub\6000.3.29f1\Editor\Unity.exe` (C 드라이브 공간 부족으로 Z:에 설치) |
| 패키지 | URP 17.3.0, Input System 1.20.1, Splines 2.9.2, uGUI 2.0.0, Test Framework 1.6.0 |
| 씬 | Boot(시우 공방 로고) → MainMenu → Management(본사 4탭) → Drive(빈 테스트 씬 + 일시정지) |
| 입력 | `Settings/Input/BusControls.inputactions` (프로젝트 전체 액션, Drive/Menu 맵) — HTML 키 배치 그대로 |
| FFB 안전 정지 훅 | `GameServices.SafeStopRequested` — 일시정지·씬 이동·포커스 잃음·종료 때 발생. 5단계 FFB가 구독할 것 |
| 자동 생성 도구 | 메뉴 `Hyuntae/Setup/1·2`, `Hyuntae/Build/Windows (exe)`. batchmode: `ProjectSetup.RunStep1` → `RunStep2` |
| 키 배치 | 타이틀 → 설정 → 키 배치. 칸 3개(키보드/패드/휠). 휠 칸: 핸들 방향·페달 범위 자동 보정. 저장 `persistentDataPath/controls.json`. 수치 `Settings/Input/RebindSettings.asset` |
| 검증 | batchmode 컴파일 오류 0, EditMode 테스트 15/15 통과 (키 배치 후), Windows 빌드 성공(102 MB), 빌드 exe 헤드리스 실행 시 Boot→MainMenu 로드 확인 |

### 바로 다음에 할 일

1. 사용자가 Unity Hub로 프로젝트를 열어 2단계 + 키 배치 화면을 MOZA 휠·페달·TH8S로 확인 → OK 받기. (휠이 '연결된 장치'에 안 보이면 HID 인식 문제 → 그때 조사)
2. OK 받으면 3단계: 버스 주행 이전 (WheelCollider vs 커스텀 물리를 근거와 함께 결정, `BusSpec` SO 4종, 자동 변속 + H패턴 모드, 운전석 카메라·계기판·좌우 미러·문·정차 판정).

---

## 2. 사용자 장비 (테스트 기준)

| 장비 | 모델 | 비고 |
|---|---|---|
| PC | Ryzen 5 7500F / RTX 4060 Ti, Windows | 목표 60fps 이상 |
| 휠 | MOZA R3 (다이렉트 드라이브) | DirectInput FFB 지원, 조향각은 MOZA Pit House에서 설정 |
| 페달 | MOZA SR-P Lite 2페달 | 나중에 클러치 추가 가능 |
| 시프터 | Thrustmaster TH8S | H패턴 7단+R, USB |
| 게임패드 | 엑스박스 배치 | 유로트럭 시뮬레이터 2 조작감에 익숙함 |

---

## 3. 결정 기록 (시간순)

### HTML 버전 만들 때 사용자가 정한 것

| 질문 | 사용자 답 |
|---|---|
| 시점 | 3D 운전석 1인칭 |
| 변속 | 자동 변속 + 실감 기능 (도어 브레이크, 주차 브레이크, 닐링, 깜빡이 자동 취소 등) |
| 게임 구조 | 운행 + 회사 경영 |
| 배경 | 새로운 시골 동네 (계란리와 무관) → "구불군" |

### HTML 플레이 후 사용자 피드백 → 반영함

| 피드백 | 반영 내용 |
|---|---|
| 패드 키를 **유로트럭 시뮬레이터 2 방식**으로 | 십자 ←/→ 깜빡이, **LB 누른 채 오른쪽 스틱 ↑/↓ 기어 올림/내림**, X 전조등, 왼쪽 스틱 조향(묵직하게, 속도 감응, 비선형) |
| 앞으로 갈 때 버스가 덜덜 떨림 | 원인: 운전석 카메라가 버스 위치를 한 프레임 늦게 따라감 → 같은 프레임 위치 사용으로 수정. **Unity에서도 카메라는 차량 물리 갱신 후(LateUpdate / 보간된 Rigidbody 위치) 따라가게 할 것** |

### Unity 이전 지시서 (`docs/00-spec.md`)

- 사용자가 직접 쓴 7단계 지시서. 이전 이유: 맵이 단조로움(평지 순환도로), 브라우저는 포스피드백 불가.
- 가장 중요하다고 한 단계: **4단계 시골 읍내 맵** (맵 설계도를 먼저 보여 주고 OK 받은 뒤 제작).

### 1단계에서 정리된 사실 (사용자에게 보고함)

- 지시서 6단계의 **"기사 고용"은 HTML에 없는 신규 기능**이다. 이전이 아니라 새로 설계해야 함.
- HTML 물리는 운동학 자전거 모델(질량·경사·노면 없음) → Unity에서는 다시 짜야 함. 변속·제동 수식과 수치는 재사용.
- HTML 화면 핸들은 최대 ±249°라 900° 휠과 1:1 불가 → 핸들 각도와 앞바퀴 각도를 조향비로 분리해야 함 (900° 기준 약 12.7:1이면 앞바퀴 ±35°).

### 2단계에서 정한 것 (2026-11-20)

| 질문 | 결정 |
|---|---|
| 저장소 이름 | `hyuntae-bus-unity`, korai 옆 폴더, GitHub **비공개** |
| Unity 버전 | PC에 6.6(6000.6.5f1, Supported — LTS 아님)만 있었음 → 공식 릴리스 API로 최신 LTS 확인 → **6000.3.29f1 (6.3 LTS, 2027-12까지 지원)** 설치. 6.0 LTS는 2026-10 지원 종료라 제외, 6.7 LTS는 아직 미출시 |
| 폴더·씬 구성 | 제안안 그대로 승인. 요청한 3씬(메인메뉴/운행/경영)에 **Boot 씬 추가** (로고 + FFB 안전 정지를 한 곳에) |
| 한글 폰트 | Noto Sans KR Regular (notofonts/noto-cjk SubsetOTF, OFL 1.1) |

### 2단계 추가: 키 배치 화면 (2026-11-21)

| 항목 | 결정·사실 |
|---|---|
| 이유 | 사용자: "레이싱휠로 해야 되는데 자동 배치가 안 돼서 키 배치를 직접 할 수 있게" (지시서상 5단계 일부를 앞당김) |
| 구조 | 액션마다 칸 3개 = 그룹 `Keyboard&Mouse` / `Gamepad` / `Wheel`의 첫 바인딩. 없는 칸은 inputactions에 빈 바인딩으로 미리 만듦 |
| 버튼 | Unity `RebindingOperation` (Esc 취소, Backspace 비우기, Delete 기본값) |
| 축 | 직접 구현 `AxisRebinder` — Unity HID는 휠 축을 대부분 -1~1로 정규화(`HID.cs`)하고 페달 뗀 값이 -1/+1 제각각이라, 끝까지 밟았다 떼게 해서 `normalize(min=뗌,max=끝,zero=뗌),clamp(0,1)` 처리기로 저장. 핸들은 오른쪽으로 돌리게 해서 반대면 `invert` |
| 휠 경로 | `<HID::제조사 제품명>/축` (장치 레이아웃 이름). 패드는 `<Gamepad>/…`로 일반화 |
| 추가 액션 | `Drive/Clutch`(축), `Drive/Gear1~7`(H패턴용, 후진은 `GearReverse`) — 3단계 수동 변속에서 사용 |
| 확인 출처 | Input System 1.20.1 패키지 소스(`Library/PackageCache`): `HIDSupport.cs`(Joystick·Gamepad·MultiAxis 기본 지원), `HID.cs`(레이아웃 이름·정규화), `NormalizeProcessor.cs`, `InputActionMap.cs`(덮어쓰기 JSON에 processors 포함), `InputActionRebindingExtensions.cs` |

### 2단계 작업 중 알게 된 것

| 문제 | 교훈 |
|---|---|
| Unity Hub가 설치 실패(디스크 부족, 오류 코드 2)인데도 "설치 완료"로 표시 | 설치 확인은 Hub 표시가 아니라 폴더 크기·`PlaybackEngines`·Hub 로그(`%APPDATA%\UnityHub\logs\info-log.json`)로 |
| batchmode에서 `AssetDatabase.ImportPackage`가 끝나기 전에 `-quit`로 종료됨 | TMP Essential Resources는 `.unitypackage`(tar.gz)를 직접 풀어 넣었다 (GUID 유지) |
| 설치 경로 | 에디터는 `Z:\unity\Unity Hub\` (Hub 설정의 설치 위치) |
| 셸 heredoc로 python에 한글을 넘기면 cp949로 깨짐 | 한글이 든 편집 스크립트는 UTF-8 파일로 써서 실행 |

---

## 4. HTML 버전에서 겪은 문제와 교훈 (Unity에서 같은 실수 방지)

| 문제 | 교훈 |
|---|---|
| 마지막 정류장(종점)을 놓치면 운행이 끝나지 않고 버스가 경로 끝을 넘어감 | 운행 종료는 "종점 승하차 완료" 외에 "다음 정류장 없음" / "경로 끝 도달"에서도 반드시 처리 |
| 같은 도로를 두 번 지나는 노선(왕복)에서 정류장 위치를 잘못 찾음 | 정류장은 노선 순서대로, 직전 정류장 이후 구간에서만 찾을 것 |
| 회전 교차로처럼 급커브에서 자동 주행 테스트봇이 경로를 이탈 | 경로 추종 lookahead는 곡률에 따라 줄일 것 |
| 정차 칸에 대지 않고 문 열면 승객이 안 타는데 이유를 몰라 답답함 | 정차 판정 실패 시 "표지판에 더 가까이 / 오른쪽에 붙여" 같은 안내를 띄울 것 |
| 키보드로 메뉴 조작 불가였음 | 메뉴는 처음부터 키보드·패드·마우스 모두 지원 |
| 시간표보다 일찍 출발 벌금이 너무 빡빡했음 | 30초 여유 + HUD에 "출발까지" 카운트다운 |
| 승급 비용이 너무 높아 지루함 | 1번 노선 ★5 1회 ≈ 순이익 30만 원 기준으로 노선 2~7백만, 버스 4백만~2.5천만으로 낮춤 |

---

## 5. 참고 링크

| 항목 | 위치 |
|---|---|
| HTML 버전 (claude.ai 아티팩트) | https://claude.ai/artifact/Mtn7tBus75U9D2czJCFhN8 |
| 저장소 | https://github.com/sinsiu60/korai (`bus/` 폴더) |
| Unity 저장소 | https://github.com/sinsiu60/hyuntae-bus-unity (비공개) |
| 원본 지시서 | `docs/00-spec.md` |
| 1단계 분석 | `docs/01-html-analysis.md` |
