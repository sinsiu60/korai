# 인계 문서 — 현태의 시골버스 (claude.ai → Claude Code)

> 마지막 갱신: 2026-11-29 · Claude Code (5단계 휠·FFB)
> 이 문서는 단계가 끝날 때마다 Claude Code가 "1. 현재 상태"와 "3. 결정 기록"을 갱신한다.

---

## 1. 현재 상태

| 항목 | 상태 |
|---|---|
| HTML 버전 | 완성 · 배포됨 (`index.html`, 커밋 `cb00217`) |
| Unity 이전 1단계 (HTML 분석) | **완료** — `docs/01-html-analysis.md` (커밋 `3f441f9`) |
| 1단계 사용자 OK | 받음 (2026-11-20) |
| 2단계 (Unity 프로젝트 세팅) | **완료** — 저장소 `sinsiu60/hyuntae-bus-unity` (비공개), 커밋 `16b87d4` |
| 2단계 추가 작업: 키 배치 화면 | **완료** — Unity 커밋 `5734403` |
| 2단계 사용자 OK | 받음 (2026-11-29, "키 홀드 판정 넣고 다음으로") |
| 키 배치: 길게 누르기(홀드) 판정 | **완료** — Unity 커밋 `1b60a4a` |
| 3단계 (버스 주행 이전) | **완료** — `docs/03-bus-driving.md`. 사용자 OK 받음 (휠 데드존 수정 후 "테스트 완료") |
| 4단계 설계도 | `docs/04-map-design.md` — 사용자 승인 ("철도 건널목도 넣되 길을 망가뜨리지 않는 선에서, 바로 진행") |
| 4단계 (시골 읍내 맵) | **완료** — `docs/04-town-map.md`, Unity 커밋 `9a4ee71`. 사용자 OK 받음 ("좋다 다음") |
| 5단계 (휠 입력 + 포스피드백) | **완료** — `docs/05-wheel-ffb.md`. **사용자 OK 대기 중** (실제 힘 체감·방향 확인 필요) |

### Unity 프로젝트 요약 (2단계 결과)

| 항목 | 값 |
|---|---|
| 위치 | `C:\Users\siwoo\hyuntae-bus-unity` (korai 옆), GitHub `sinsiu60/hyuntae-bus-unity` (private, Git LFS) |
| Unity | **6000.3.29f1 (6.3 LTS)** — 에디터 `Z:\unity\Unity Hub\6000.3.29f1\Editor\Unity.exe` (C 드라이브 공간 부족으로 Z:에 설치) |
| 패키지 | URP 17.3.0, Input System 1.20.1, Splines 2.9.2, uGUI 2.0.0, Test Framework 1.6.0 |
| 씬 | Boot(시우 공방 로고) → MainMenu → Management(본사 4탭) → Drive(**구불군 읍내 맵** + 버스 + HUD + 일시정지). TestTrack(3단계 시험 주행로, 빌드 밖) |
| 어셈블리 | Core / Input / Vehicle(버스·카메라·정차) / World(도로·지형·신호·철도·AI 차량·노선 운행·규칙) / **Wheel(DirectInput FFB)** / UI / Editor / Tests.EditMode / Tests.PlayMode |
| 주행 수치 | `Settings/Buses/*.asset`(BusSpec 4종), `Settings/Vehicle/`(VehicleTuning·DriveCameraSettings·StopSettings). 운전 방식(변속·클러치·시험 버스)은 `persistentDataPath/drive.json` |
| 입력 | `Settings/Input/BusControls.inputactions` (프로젝트 전체 액션, Drive/Menu 맵) — HTML 키 배치 그대로 |
| FFB | `FfbService`(자동 생성)가 `GameServices.SafeStopRequested` 구독. DirectInput을 C#에서 직접 호출(`dinput8.dll`). 수치 `Settings/Input/Resources/WheelSettings.asset`, 사용자 값 `persistentDataPath/wheel.json`(세기·데드존·페달 커브) |
| 자동 생성 도구 | 메뉴 `Hyuntae/Setup/1·2·3·4·5`, `Hyuntae/맵/미리보기 사진 찍기`, `Hyuntae/Build/Windows (exe)`. batchmode: `ProjectSetup.RunStep1` → `RunStep2` → `RunStep3`(TestTrack) → `RunStep4`(읍내 맵 Drive 씬 + TestTrack) → `RunStep5`(WheelSettings + MainMenu + RunStep4). 이미 있는 설정 에셋은 덮어쓰지 않음 |
| 맵 수치 | `Settings/World/`(WorldSettings·SignalSettings·RailSettings·TrafficSettings·RouteRunSettings·PassengerKinds, `Roads/` 도로 종류 10개), `Settings/Routes/`(노선 5개) |
| 키 배치 | 타이틀 → 설정 → 키 배치. 칸 3개(키보드/패드/휠). 휠 칸: 핸들 방향·페달 범위 자동 보정. 저장 `persistentDataPath/controls.json`. 수치 `Settings/Input/RebindSettings.asset` |
| 검증 | batchmode 컴파일 오류·경고 0, EditMode 53/53, PlayMode 8/8 (5단계 후). Windows 빌드는 2단계 때만 해 봄(102 MB) |
| batchmode 검증 방법 | 사용자가 에디터를 열어 두면 프로젝트가 잠김 → `Z:\unity\verify\hyuntae-bus-unity`에 사본(robocopy, Library 포함)을 만들어 거기서 컴파일·테스트. 생성된 에셋·.meta는 새 파일만 원본으로 복사 |

### 바로 다음에 할 일

1. 사용자가 실제 R3로 FFB를 느껴 보고 5단계 OK 받기. 확인 못 한 것: 실제로 힘이 나가는 경로(Acquire·값 보내기), 힘 방향, 기본 세기 체감, Pit House와 함께 쓸 때 (`docs/05-wheel-ffb.md` 3절).
2. OK 받으면 6단계 (경영 시스템 이전 + 저장/불러오기). "기사 고용"은 HTML에 없는 신규 기능 (1단계에서 확인).
3. 4단계에서 미뤄 둔 비(우천)는 아직 안 함.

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

### 키 배치: 길게 누르기(홀드) 판정 (2026-11-29)

| 항목 | 결정·사실 |
|---|---|
| 요청 | "키 홀드도 감지해서 홀드 판정도 넣어 주고 다음으로" |
| 동작 | 키 배치 때 버튼을 `RebindSettings.holdSeconds`(0.6초) 이상 누르고 있으면 그 칸 = "길게"(Hold 상호작용). 같은 맵에 같은 버튼의 길게 바인딩이 있으면 보통 바인딩은 자동으로 "짧게"(Tap) → 한 버튼에 짧게/길게 두 기능 |
| 게임 쪽 | 버튼은 `WasPerformedThisFrame`으로 읽는다 (`BusInput.WasPressed`). `WasPressedThisFrame`은 상호작용을 무시함 |
| 감지 안 함 | 축, 경적, H패턴 1~7단, 후진 (계속 누르고 있는 조작) |
| 바꾼 것 | 재할당 때 이벤트 억제(`WithMatchingEventsBeingSuppressed`)를 뺐다 — 억제하면 장치 상태가 갱신되지 않아 누른 시간을 잴 수 없음. 기다리는 동안 메뉴·게임 맵을 꺼 두므로 입력이 새지 않음 |
| 확인 출처 | Input System 1.20.1 소스: `InputAction.cs`(WasPressedThisFrame 주석), `InputActionRebindingExtensions.cs`(억제 = `eventPtr.handled`), `InputActionMap.cs`(덮어쓰기 JSON에 interactions 저장), `HoldInteraction.cs`·`TapInteraction.cs` |

### 3단계에서 정한 것 (2026-11-29)

| 질문 | 결정 |
|---|---|
| WheelCollider vs 커스텀 | **커스텀 레이캐스트 바퀴 + Rigidbody**. 이유: HTML 가속 수식을 힘으로 그대로 재사용, 언덕 정차, FFB용 바퀴 힘·노면을 직접 가짐 (`docs/03-bus-driving.md` 1절) |
| 질량 (HTML에 없음, 추정치) | 현태 1호 9.5t, 꼬마 2호 6t, 저상 3호 11t, 번개 4호 12.5t. 승객 65kg/명. HTML 가속도는 "빈 차 기준"으로 봄 → 만차면 느려짐 |
| 조향비 | 900° 휠 기준 12.7 → 앞바퀴 ±35.5° (HTML 최대각). 휠은 속도 감응 없이 1:1, 키보드·패드만 HTML 속도 감응 |
| 수동 변속 | 시프터(휠 장치)로 넣은 단은 손을 빼면 N. 키보드·패드로 넣은 단은 유지. 전기버스는 수동 없음 |
| 클러치 | 기본 자동 클러치. "클러치 페달"은 일시정지 메뉴에서 고름. 페달이 배치돼 있지 않으면 자동으로 되돌림 |
| 맵 | 3단계는 시험 주행로(직선·턱·비포장·시멘트·커브·언덕·정류장 3곳·벽). 4단계 읍내로 교체 |
| 소리 | 3단계 범위 밖 — 아직 없음 |

### 3단계 피드백: 휠 데드존 (2026-11-29, Unity `ce4c287`)

- 사용자: "휠 데드존이 너무 큼, 1800°로 씀" → 회전각을 조절할 수 있게 해 달라.
- 원인 둘:
  - Input System은 HID 축(휠 X축 포함)에 `axisDeadzone`을 붙이고, 기본 min이 0.125다. 1800° 휠이면 가운데 ±112°에서 입력이 안 들어온다. 출처: Input System 1.20.1 `HID.cs`, `AxisDeadzoneProcessor.cs`.
  - 회전각을 900°로 고정해 둬서 1800° 휠은 절반만 반영됐다.
- 고친 것:
  - 프로젝트 입력 설정 에셋 `Settings/Input/InputSystem.inputsettings.asset`의 기본 데드존을 0으로. 게임패드 스틱(둘러보기·메뉴)에는 바인딩에 `stickDeadzone`을 따로 적었다.
  - 일시정지 메뉴 −/+ 두 줄:
    - **휠 회전각**: 180~2880°, 90° 단위.
    - **앞바퀴 끝까지 핸들 각도**: 작게 하면 더 예민해진다. 회전각 절반을 넘지 않는다.
  - 두 값은 drive.json에 저장된다. 단위·범위는 VehicleTuning에서 정한다.
  - 휠 조향 감지 임계값: 2% → 0.2%.
  - HUD에 조향 입력 원값을 보여 준다.
- 사용자 장비 기준: 회전각은 Pit House와 같은 1800°로 맞춘다.

### 4단계에서 정한 것 (2026-11-29)

| 항목 | 결정·사실 |
|---|---|
| 철도 건널목 | 사용자: "넣되 저 길을 굳이 망가뜨리지 않는 선에서". 서쪽 국도를 끊지 않고 도로의 `railCrossings` 지점만 시멘트 판 + 레일을 도로면 높이로. 철길은 남북 직선, 양 끝 터널 |
| 도로 방식 | Splines 컨테이너 하나 = 도로 하나 (`RoadSpline` + `RoadProfile`). 교차로는 따로 놓는 `Junction`(사거리/회차 광장)에 도로 끝을 붙임. 메시·지형은 저장하지 않고 열 때 만듦 (점 옮기면 0.6초 뒤 자동) |
| 지형 | Unity Terrain 대신 메시 덩어리 (가볍고, 도로에 맞춰 깎고 메우기 쉬움) |
| 1번 노선 방향 | 설계도와 정류장 7곳은 같고 도는 순서가 다름(①→⑦→⑤→②→③→④→⑥→①, 설계도는 ⑤ 뒤 학교길 먼저). ⑤농협 위치도 중앙로가 아니라 농협로. 사용자에게 보고하고 원하면 `TownMapBuilder.RoutePaths`의 A 순서만 바꾸면 됨 |
| AI 차량 | 12대 (설계도 6~10대보다 조금 많음, `TrafficSettings`에서 조절). 산길·비포장·마을길은 안 다님 |
| 비 | 아직 안 함 → 5단계 FFB 노면 진동과 같이 |

### 5단계에서 정한 것 (2026-11-29)

| 항목 | 결정·사실 |
|---|---|
| FFB 라이브러리 | Unity-DirectInput(MrTimcakes) 확인 결과: LGPL-3.0-only, 릴리스 없음, 마지막 커밋 2023-07-05, 사인 효과 없음, 에디터 크래시 이슈. 소스에서 창 훅 미해제·COM 미해제·사라진 메모리 읽기를 찾음 → **쓰지 않고** `dinput8.dll`을 C#에서 직접 호출 (출처: Wine `include/dinput.h`) |
| 효과 구성 | 복원력 = 스프링(세기만 속도로 바꿈), 저속 = 댐퍼, 노면·아이들링 = 사인 2개, 충돌·턱·자갈·이음매 = 상수 힘 하나에 합침 |
| 사용자 휠 | DirectInput 이름 "R3 Racing Wheel and Pedals", 종류 0x18(1STPERSON — DRIVING 0x16이 아님). 상수 힘·스프링·댐퍼·사인 지원 확인 (장치를 잡지 않고 효과를 만들어 봄) |
| 회전각 설정 위치 | 일시정지 메뉴의 −/+ 두 줄 → "휠 · 페달 · 포스피드백" 화면으로 옮김 (타이틀에서도 열림) |
| 페달 커브 적용 | 휠 쪽 장치에만. 패드 트리거는 그대로 |
| 자동 테스트 | batchmode에서는 진짜 휠에 힘을 내지 않음 (꽂혀 있어도) |

### 5단계 작업 중 알게 된 것

| 문제 | 교훈 |
|---|---|
| `Get-PnpDevice`에 MOZA가 안 보였는데 DirectInput은 찾음 | 장치 확인은 DirectInput 열거로 할 것 |
| `DIEFFECTINFOW`에 `CharSet.Unicode`를 빠뜨려 292바이트(원래 552) | 네이티브 구조체는 크기 테스트로 x64 헤더와 맞춰 볼 것 |
| 실제 힘 없이 호출 확인 | 장치를 잡지(Acquire) 않으면 효과를 만들어도 장치에 내려가지 않는다 → batchmode에서도 안전하게 확인 가능 |
| batchmode 화면 사진에서 파일 경로를 빈 문자열로 넘겨 드라이브 맨 위(Z:\)에 저장됨 | 사진 경로는 절대 경로로 |

### 4단계 작업 중 알게 된 것

| 문제 | 교훈 |
|---|---|
| 교차로 없이 두 도로를 이으면 이음매 단면이 서로 달라 쐐기 틈 | 끝 방향을 평균해서 맞춤. **교차로 없는 이음매는 곧은 데에만** (60° 꺾인 데서 나누면 평균으로도 안 메워짐) |
| 높이가 다른 두 길이 가까우면 지형 맞춤 영역이 겹쳐 아래 길이 묻힘 | 길 사이를 (도로 반폭 + flatMargin 9m) × 2 이상 띄울 것 |
| 노선 길 검증 | 2m 간격으로 내려 쏴서 맞은 콜라이더의 `SurfaceTag`가 풀이면 실패 — 이 테스트가 위 문제를 다 찾음 |
| batchmode에서 `WaitForEndOfFrame`·`ScreenCapture`가 안 됨 | 화면 확인은 캔버스를 ScreenSpaceCamera로 바꾸고 카메라를 RenderTexture에 렌더해서 PNG로 |

### 3단계 작업 중 알게 된 것

| 문제 | 교훈 |
|---|---|
| batchmode `-nographics`로 PlayMode를 돌리면 미러 RenderTexture 생성이 실패해 테스트가 실패 | PlayMode 테스트는 `-nographics` 없이 실행 |
| 에디터 코드에서 에셋을 만든 뒤 `NewScene`을 부르면 씬의 ScriptableObject 참조가 비어서 저장됨 (머티리얼은 멀쩡) | 새 씬을 먼저 열고, 에셋은 만든 뒤 경로로 다시 읽어서 연결 |
| 실행 중 프리미티브 콜라이더를 `Destroy`로 지우면 프레임 끝까지 남아 버스 Rigidbody에 붙음 (Quad 메시 콜라이더 오류) | `DestroyImmediate` |
| batchmode PlayMode 테스트에서 가상 키보드 입력이 안 먹음 | 창 포커스가 없어서. 테스트에서 `InputSystem.settings.backgroundBehavior = IgnoreFocus` |
| InputTestFixture를 쓰는 테스트가 먼저 돌면 `InputSystem.actions`가 비어 다른 테스트가 실패 | 필요한 테스트에서 프로젝트 액션 에셋을 다시 넣어 줌 |
| 바인딩 덮어쓰기 JSON은 바인딩 id로 찾음 | 다른 에셋 사본에 불러오려면 `FromJson(ToJson())`로 id를 유지 |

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
| 3단계 결과 | `docs/03-bus-driving.md` |
| 4단계 설계도 / 결과 | `docs/04-map-design.md` / `docs/04-town-map.md` |
| 5단계 결과 | `docs/05-wheel-ffb.md` |
