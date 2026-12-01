# 🫧 DongleDrop – 동글 합치기 퍼즐

> 수박게임(Suika Game)에서 영감을 받은 Unity 2D 물리 퍼즐 · 1인 개발 포트폴리오 프로젝트


**▶ 플레이하기 (웹 브라우저):** [khb39.itch.io/dongledrop](https://khb39.itch.io/dongledrop)

<br>

## 📌 프로젝트 소개

같은 레벨의 동글끼리 부딪히면 한 단계 큰 동글로 합쳐지는 물리 기반 퍼즐 게임입니다.
동글이 상단 데드라인을 넘은 채로 일정 시간이 지나면 게임오버됩니다.

| 항목 | 내용 |
|---|---|
| 개발 인원 | 1인 |
| 개발 기간 | 2026.11 ~ 진행 중 |
| 엔진 | Unity 2022.3.62f2 (URP 2D) |
| 언어 | C# |
| 플랫폼 | WebGL (PC 브라우저, 마우스) |

<br>

## 🎮 조작법

| 입력 | 동작 |
|---|---|
| 마우스 좌우 이동 | 동글 위치 이동 (벽 밖으로 나가지 않음) |
| 왼쪽 클릭 후 떼기 | 동글 떨어뜨리기 |

<br>

## ✨ 주요 기능

- **동글 드롭** – 마우스를 따라 이동하며, 동글 크기(반지름)에 맞춰 벽 안쪽으로 이동 범위 제한
- **동글 합치기** – 같은 레벨끼리 충돌하면 두 동글의 중간 위치에 다음 레벨 동글 생성 (총 11단계)
- **랜덤 스폰** – 새 동글은 0~4 레벨 중 랜덤 생성, 드롭 후 0.5초 쿨타임
- **데드라인 게임오버** – 떨어진 동글이 선에 2초 이상 걸쳐 있으면 게임오버
- **재시작** – 게임오버 화면의 버튼으로 씬 재시작

<br>

## 🧩 스크립트 구조

```mermaid
flowchart LR
    Dropper[DongleDropper<br/>조작·드롭] -->|SpawnNewDongle| GM[GameManager<br/>생성·게임오버·재시작]
    Merge[DongleMerge<br/>합치기 판정] -->|CreateMergedDongle| GM
    DeadLine[DeadLine<br/>선 넘음 감지] -->|GameOver| GM
    GM -->|Instantiate| Dongle[Dongle<br/>상태·데이터]
    Merge --- Dongle
```

| 스크립트 | 부착 위치 | 역할 |
|---|---|---|
| `GameManager` | 빈 오브젝트 | 동글 생성(신규/합성), 게임오버, 재시작 (싱글톤) |
| `Dongle` | 동글 프리팹 | 레벨, 드롭 여부, 드롭 시각, 합치는 중 여부 등 상태 보관 |
| `DongleMerge` | 동글 프리팹 | 충돌 시 합치기 조건 검사 → 합치기 실행 |
| `DongleDropper` | 스폰 포인터 | 마우스 추적, 경계 제한, 드롭, 다음 동글 스폰 |
| `DeadLine` | 데드라인 (Trigger) | 선에 걸친 동글 추적, 시간 초과 시 게임오버 |

각 스크립트가 **한 가지 역할만** 담당하도록 나누어, 문제가 생겼을 때 수정할 위치를 바로 찾을 수 있게 설계했습니다.

<br>

## 🛠 트러블슈팅

### 1. 두 동글이 동시에 합치기를 시도하는 문제
**문제** 충돌 이벤트는 부딪힌 두 동글 모두에서 호출되기 때문에, 한 번의 충돌로 합치기가 두 번 실행될 수 있었습니다.

**해결**
- `GetInstanceID()`를 비교해 ID가 작은 쪽에서만 합치기를 처리
- 합치기 시작 시 두 동글에 `IsMerg` 플래그를 세워 다른 동글과의 중복 처리 차단

```csharp
if (myDongle.GetInstanceID() > otherDongle.GetInstanceID()) return;
```

### 2. 떨어지는 동글이 데드라인에 걸려 게임오버 판정되는 문제
**문제** 동글은 위에서 떨어지기 때문에 드롭 직후 반드시 데드라인을 통과하며, 이때도 "선에 걸쳐 있음"으로 판정되었습니다.

**해결** 동글이 떨어진 시각(`DropTime`)을 기록하고, 떨어진 지 1초(`graceTime`)가 지나지 않은 동글은 판정에서 제외했습니다.

```csharp
float timeSinceDrop = Time.time - dongle.DropTime;
if (timeSinceDrop > graceTime) return true;
```

### 3. 재시작하자마자 다시 게임오버되는 문제
**문제** 재시작 버튼을 누르면 새 게임이 시작되자마자 멈춰버렸습니다.

**원인**
- `SceneManager.LoadScene()`은 즉시가 아니라 **다음 프레임에** 씬을 교체함
- 재시작 시 `isGameOver = false`로 되돌렸기 때문에, 남은 한 프레임 동안 기존 `DeadLine`이 다시 `GameOver()`를 호출
- `GameOver()`가 `Time.timeScale = 0`으로 설정 → `timeScale`은 **씬이 바뀌어도 유지되는 전역 값**이라 새 씬도 정지 상태로 시작

**해결** 재시작 시 `isGameOver`를 되돌리지 않아 남은 프레임의 게임오버 재호출을 막고, `Time.timeScale = 1`로 복구한 뒤 씬을 다시 불러오도록 수정했습니다.

### 4. OnCollisionEnter2D와 OnCollisionStay2D를 함께 사용한 이유
`Enter`는 처음 닿는 순간 한 번만 호출됩니다. 닿는 순간에는 합치기 조건이 맞지 않다가(예: 합치는 중) 붙어 있는 동안 조건이 맞게 되는 경우를 놓치지 않기 위해 `Stay`에서도 같은 검사를 수행합니다.

<br>

## 📁 폴더 구조

```
Assets
├─ Image      # 배경, 벽, 바닥, 데드라인, 동글 스프라이트
├─ Prefab     # 동글 프리팹 (No.0 ~ No.10, 레벨 순서)
├─ Scenes     # Dongle Drop.unity
└─ Scripts    # 게임 로직 스크립트 5종
```

<br>

## 🚀 실행 방법

**웹에서 바로 플레이:** https://khb39.itch.io/dongledrop

**프로젝트로 실행:**

1. 저장소 클론
   ```bash
   git clone https://github.com/khb39/WaterMelon.git
   ```
2. Unity Hub에서 **Unity 2022.3.62f2**로 프로젝트 열기
3. `Assets/Scenes/Dongle Drop.unity` 열고 ▶ Play

<br>

## 📝 개선 예정

- [ ] 점수 시스템 및 최고 점수 저장
- [ ] 다음 동글 미리보기
- [ ] 합치기 이펙트 · 사운드
- [ ] 오브젝트 풀링으로 생성/삭제 비용 최적화

<br>

## 🙏 Credits

- **그래픽 리소스** – 배경, 벽, 바닥, 데드라인, 동글 이미지는 AI(Claude)를 활용해 제작했습니다.
- **개발 과정** – 스크립트 구조 설계와 디버깅에 AI를 참고 도구로 활용했으며, 모든 코드는 직접 작성·수정하며 동작 원리를 이해한 뒤 적용했습니다.