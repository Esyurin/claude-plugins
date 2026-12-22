---
name: unity-script-organizer
description: Unity C# 스크립트의 클래스 멤버 선언 순서와 공백을 정리한다. 기존 동작, 초기화 순서, Unity 직렬화 값을 보존하며 단일 파일 또는 지정 디렉터리를 검사하거나 정리할 때 사용한다.
argument-hint: "[파일/디렉터리 또는 --changed / --all] [--check]"
disable-model-invocation: true
---

# Unity Script Organizer

## 1. 목적

C# 스크립트의 클래스 멤버 선언 순서를 통일하고 가독성을 개선한다. 이 작업은 구조적 포맷팅이며 기능 수정이나 리팩터링이 아니다. 선언 위치만 바꾸고 기존 코드의 의미와 동작을 보존한다. 정렬 규칙보다 안전성과 프로젝트의 명시적 규칙을 우선한다.

## 2. 실행 범위와 모드

입력: `$ARGUMENTS`

- 파일 경로: 해당 `.cs` 파일만 처리한다.
- 디렉터리 경로: 그 내부의 대상 `.cs` 파일을 재귀적으로 처리한다.
- `--changed`: 현재 Git 작업 트리에서 추가·수정된 사용자 작성 C# 파일만 처리한다(스테이징/미스테이징/미추적 포함).
- `--all`: 현재 Unity 프로젝트 내 사용자 작성 C# 스크립트를 처리한다. `Assets/` 및 프로젝트가 직접 관리하는 로컬 패키지의 소스만 포함한다.
- `--check`: 읽기 전용 검사. 파일을 수정하지 않고 위반 사항, 안전 예외, 정리 대상 목록을 보고한다. 다른 범위 옵션과 조합할 수 있다.
- 범위가 없다면 `--changed`를 기본으로 한다. Git을 사용할 수 없거나 범위가 불명확하면 경로를 요청한다. `--all`을 암묵적으로 적용하지 않는다.
- 경로가 없거나 유효하지 않으면 임의의 다른 경로로 대체하지 않는다. 충돌하는 범위 옵션은 사용자에게 확인한다.

정상적으로 지정한 범위에서는 `--check`가 없는 경우 안전한 변경을 실제 적용한다. 수정 전 사용자에게 별도 승인을 반복 요청하지 않는다. 단, 프로젝트 규칙과 충돌하거나 범위를 확정할 수 없으면 진행하지 않는다.

## 3. 사전 조사

1. Unity 프로젝트 루트, `ProjectSettings/ProjectVersion.txt`, 관련 `CLAUDE.md`, `AGENTS.md`, `.editorconfig`, Rider/ReSharper File Layout 설정 및 저장소의 코드 스타일 규칙을 확인한다.
2. Git 상태와 대상 파일의 기존 diff를 확인한다. 사용자가 수정 중인 내용, 스테이징 상태 및 기존 변경사항을 보존한다.
3. 외부 라이브러리, 자동 생성 코드, 읽기 전용 파일 및 제외 경로를 식별한다.
4. 프로젝트에 명시된 규칙이 이 스킬과 충돌하면 프로젝트 규칙을 우선 적용하고 최종 보고에 명시한다. 단, 안전 규칙은 완화하지 않는다.

기본 제외 대상: `Library/`, `Temp/`, `Obj/`, `obj/`, `Logs/`, `Build/`, `Builds/`, `.git/`, `PackageCache/`, 외부 패키지 및 서드파티 소스, 생성 코드(`*.g.cs`, `*.generated.cs`, `*.Designer.cs`, auto-generated 헤더 등), 심볼릭 링크를 통해 범위를 벗어나는 파일. `Assets/Plugins/` 등은 외부 코드로 확인되면 제외한다. 직접 관리하는 코드인지 불확실하면 제외하고 보고한다.

## 4. 클래스 멤버 선언 순서

클래스별로 다음 순서를 적용한다. 일반 클래스, MonoBehaviour, ScriptableObject 및 안전한 중첩 클래스에 동일한 기준을 적용한다.

| 순서 | 멤버 유형 |
|---:|---|
| 1 | `const` 필드 |
| 2 | `static readonly` 필드 |
| 3 | 일반 `static` 필드 |
| 4 | Unity 직렬화/Inspector 노출 인스턴스 필드(직렬화 필드 → 비직렬화 표시 필드) |
| 5 | 런타임 상태 인스턴스 필드(`readonly` 포함, 4.2절) |
| 6 | 프로퍼티 및 인덱서 |
| 7 | 이벤트 |
| 8 | 생성자(정적 생성자, 인스턴스 생성자 순서) |
| 9 | Unity 생명주기 및 메시지 메서드 |
| 10 | 일반 메서드(의미 단위 묶음, 4.1절) |
| 11 | 중첩 타입(class, struct, enum, interface, record, delegate) |

### 4.1 일반 메서드의 의미 단위 정렬

Unity 메시지가 아닌 메서드는 접근 제한자(`public`/`protected`/`internal`/`private`)로 나누지 않고, 같은 기능이나 책임을 가진 메서드끼리 묶어 정렬한다.

묶음은 두 단계로 만든다. 먼저 기능 묶음을 정하고, 그 안에서 호출 흐름 순서로 배치한다.

- **기능 묶음**: 같은 기능을 다루는 메서드를 하나의 기능 묶음으로 본다. 다음 중 하나가 분명할 때만 같은 기능으로 판정한다.
  - 같은 타입의 메서드를 직접 호출한다(호출 관계).
  - 같은 상태 필드나 외부 상태를 **바꾼다**(예: `LockCursor`와 `UnlockCursor`가 모두 `_isCursorLocked`와 `Cursor.lockState`에 대입). 그 필드를 읽기만 하는 메서드는 이 조건으로 묶지 않는다(예: `_isCursorLocked`를 분기 조건으로 읽기만 하는 입력 처리 메서드).
  - 이름이 같은 대상을 가리키고(예: `LockCursor`, `UnlockCursor`, `RelockCursorOnClick`의 `Cursor`) 다루는 상태나 API도 겹친다. 이름만 비슷한 경우는 같은 기능으로 보지 않는다.
  - 어느 조건도 분명하지 않은 메서드는 혼자 하나의 묶음(단독 묶음)이 된다.
- **Unity 메시지 흐름 묶음**: 단독 묶음의 진입점 둘 이상이 같은 Unity 메시지에서 호출되면, 이들을 하나의 흐름 묶음으로 보고 그 메시지 본문의 호출 순서대로 둔다. 사이에 다른 기능 묶음의 메서드 호출이 끼어 있어도 단독 묶음끼리만 이어 붙인다. 이미 기능 묶음에 속한 메서드는 흐름 묶음으로 옮기지 않는다. 여러 Unity 메시지에서 호출되는 진입점은 생명주기 순서(5절)상 가장 먼저 오는 메시지를 기준으로 한다.
- **짝 메서드**: 같은 대상에 반대 동작을 하는 짝(`Lock`/`Unlock`, `Show`/`Hide`, `Open`/`Close`, `Enable`/`Disable`, `Add`/`Remove`, `Register`/`Unregister`, `Subscribe`/`Unsubscribe`, `Begin`/`End`, `Push`/`Pop` 등)이 같은 기능 묶음에 있으면 하나의 단위로 붙여 둔다. 짝 안의 순서는 원래 순서를 따르고, 짝 단위는 두 메서드 중 먼저 나타난 쪽을 진입점 위치로 삼는다. 이 규칙은 아래 "진입점이 헬퍼이기도 한 경우"보다 우선한다. 대상 이름이 다르면(예: `LockCursor`/`UnlockInput`) 짝으로 보지 않는다.
- **진입점**: 외부에서 호출되는 메서드(`public`, `protected`, `internal`, 인터페이스 구현, 이벤트·입력 콜백 등) 또는 Unity 메시지에서 직접 호출되는 메서드다.
- **진입점이 헬퍼이기도 한 경우**: 같은 기능 묶음 안의 다른 메서드가 호출하는 진입점은 헬퍼로 취급해, 그 메서드를 처음 호출하는 메서드 아래에 둔다(예: `Start`에서도 불리는 `Spawn`을 같은 묶음의 `Respawn` 아래에 둔다). 단, 짝 메서드에 속한 진입점은 짝 단위를 유지한다(예: `LockCursor`는 `RelockCursorOnClick` 아래로 가지 않고 `UnlockCursor`와 붙어 있다). 상호 호출이면 원래 상대 순서를 유지한다.
- **테스트·디버그용 메서드 예외**: Inspector 버튼이나 에디터 전용 진입점(Odin `[Button]`, `[ContextMenu]`, `[MenuItem]`, 이름이 `*ForTesting`/`*ForDebug`/`Debug*`인 메서드 등)이 호출하는 진입점은 헬퍼로 끌어오지 않는다. 호출되는 진입점은 진입점 자리를 유지하고, 테스트·디버그용 메서드는 자기 묶음 안에서 원래 진입점 순서대로 놓인다(예: `TeleportForTesting`이 `public Teleport`를 호출해도 `Teleport`는 `TeleportForTesting` 아래로 내려가지 않는다).
- **묶음 안의 순서**: 남은 진입점을 원래 순서대로 두고, 각 진입점 바로 아래에 그 메서드가 호출하는 헬퍼를 처음 호출되는 순서대로 둔다. 헬퍼가 다시 호출하는 헬퍼도 같은 방식으로 이어 붙인다(깊이 우선). 위에서 아래로 읽으면 호출 흐름이 이어져야 한다.
- **묶음 사이의 순서**: 각 기능 묶음은 그 묶음의 멤버 중 원래 파일에서 가장 먼저 나타난 메서드의 위치를 기준으로 원래 순서를 유지한다(안정 정렬).
- **`--check`에서의 보고**: 상태 필드나 이름으로 판정한 기능 묶음, 흐름 묶음, 짝 메서드는 근거(변경하는 필드, 공통 대상 이름, 호출한 Unity 메시지)를 함께 보고한다.
- **공용 헬퍼**: 여러 묶음에서 호출되는 헬퍼는 처음 호출하는 묶음에 둔다. 묶음 대부분이 공유하는 유틸리티성 헬퍼는 일반 메서드 맨 끝에 원래 순서대로 모은다.
- **호출 관계 판별**: 메서드 본문에서 같은 타입의 메서드를 직접 호출하는지로 판단한다. 델리게이트 등록(`+=`), 메서드 그룹 전달, `nameof`, reflection, `SendMessage`/`Invoke` 문자열 호출은 호출 관계로 보지 않는다. 재귀나 상호 호출은 원래 상대 순서를 유지한다.
- **애매한 경우**: 어느 묶음에 속하는지 판단하기 어렵거나 호출되지 않는 메서드는 원래 위치(바로 앞에 있던 메서드 뒤)를 유지한다. 의미 단위를 추측해서 크게 옮기지 않는다.
- **오버로드**: 인접한 오버로드는 하나의 단위로 함께 옮긴다.
- 메서드 이름, 접근 제한자, 본문은 바꾸지 않는다. 묶음을 표시하는 주석이나 `#region`을 새로 추가하지 않는다.

### 4.2 필드 정렬

필드는 위 표의 유형 순서(1~5번)를 그대로 유지하고, 같은 유형 안에서만 책임 묶음으로 정리한다. 아래 기준은 모든 필드 유형에 적용하며, 초기화·직렬화 안전 규칙(7절)과 충돌하면 옮기지 않는다.

- **사용처 분석 먼저**: 옮기기 전에 각 필드를 읽고 쓰는 메서드, 함께 쓰이는 다른 필드, 초기화와 사용 순서를 확인한다. 이름이나 타입만 보고 묶지 않는다.
- **책임 묶음**: 같은 기능을 위해 함께 쓰이는 필드를 하나의 묶음으로 본다. 같은 메서드들이 함께 바꾸거나 함께 읽는 필드, 공통 대상 이름을 가지면서 사용처도 겹치는 필드(예: `_dashDirection`, `_dashTimeRemaining`, `_isDashStartedWithMove`)가 해당한다. 판정이 분명할 때만 묶고, 어느 묶음에도 분명히 속하지 않는 필드는 원래 위치를 유지한다.
- **직렬화 필드의 묶음**: Inspector에서 함께 설정하고 조정하는 값끼리 묶는다(예: 이동 속도·가속·회전 속도, 대시 거리·시간·쿨다운). 여러 묶음이 함께 쓰는 참조(예: 여러 기능이 쓰는 `Animator`, `Rigidbody`)는 공통 묶음으로 직렬화 필드 맨 앞에 둔다.
- **묶음 안의 순서**: 초기화나 처리 흐름에서 쓰이는 순서가 분명하면 그 순서를 따른다. 그렇지 않으면 대상 참조 → 설정값, 공통·기본값 → 세부·보정값 순으로 둔다(예: `_moveTarget` → `_walkSpeed` → `_runSpeed` → `_waterSpeedMultiplier`). 어느 쪽도 분명하지 않으면 원래 순서를 유지한다.
- **묶음 사이의 순서**: 공통 묶음을 제외하면, 사용 순서가 분명할 때 그 순서를 따르고, 아니면 묶음 멤버 중 원래 가장 먼저 나타난 필드의 위치를 기준으로 원래 순서를 유지한다(안정 정렬).
- **빈 줄**: 묶음 사이에는 빈 줄 하나를 두고, 묶음 안에는 빈 줄을 두지 않는다. 기존 빈 줄로 나뉜 필드는 작성자가 의도한 묶음으로 보고, 분석상 책임이 분명히 섞여 있거나 갈라져 있을 때만 나누거나 합친다.
- **비직렬화 표시 필드**: 직렬화되지 않지만 Inspector에 표시만 되는 필드(Odin `[ShowInInspector]` 등의 런타임 상태 디버그 표시)는 직렬화 필드 뒤에 둔다. 직렬화 필드 사이에 섞여 있으면 직렬화 필드 뒤로 옮긴다.
- **런타임 상태 필드(5번)**: `readonly` 여부로 나누지 않고 같은 기준으로 묶는다.
- **Inspector 표시 순서**: Unity는 직렬화 값을 필드 이름으로 저장하므로 선언 순서를 바꿔도 씬·프리팹·에셋 값은 유지된다. 바뀌는 것은 Inspector 표시 순서이며, 의도한 변경으로 보고 결과 보고에 전후 순서를 적는다.
- **옮기지 않는 경우**:
  - `[Header]`, `[Space]`, Odin `BoxGroup`/`FoldoutGroup`/`TabGroup` 등 그룹 attribute의 경계를 넘겨 옮기지 않는다. `[Header]`/`[Space]`가 붙은 필드는 그룹의 첫 자리를 유지한다. Odin `PropertyOrder`가 있는 필드는 옮기지 않는다.
  - 타입에 `[field: SerializeField]` 프로퍼티가 있거나, 그 타입용 커스텀 에디터·`PropertyDrawer`가 `SerializedProperty` 순회 순서에 의존할 수 있으면 직렬화 필드는 옮기지 않고 보고만 한다.
  - 초기화 식이 있는 필드 사이의 상대 순서를 보존할 수 없으면 옮기지 않는다.
- **`--check`에서의 보고**: 묶음 판정 근거(함께 쓰는 메서드, 공통 대상 이름, 사용 순서)를 함께 보고한다.

### 세부 규칙

- 필드 분류 우선순위: const → static readonly → static → Unity 직렬화/Inspector 노출 → 런타임 상태 인스턴스 필드.
- `[SerializeField]`, `[SerializeReference]`, Unity가 직렬화하는 public 인스턴스 필드, 기존 Odin의 표시/직렬화 그룹을 고려한다. `public`이라고 무조건 직렬화되는 것은 아니다. `[NonSerialized]`, `[HideInInspector]` 등 기존 특성을 그대로 유지한다. 모호하면 원래 위치를 유지한다.
- 자동 프로퍼티는 프로퍼티 그룹에 속하지만 초기화 안전 규칙을 우선한다. `[field: SerializeField]`가 적용된 프로퍼티와 직렬화 필드 사이의 Inspector 순서 역시 보존한다.
- Unity 메시지는 접근 제한자보다 메시지 분류가 우선한다. 실제 Unity 메시지인지 타입과 시그니처를 확인한다. 이름만 비슷한 일반 메서드는 메시지로 취급하지 않는다.
- Unity 메시지 메서드는 일반 메서드의 의미 단위 묶음에 섞지 않고 9번 그룹에 둔다. 연산자, finalizer 및 기타 특수 멤버는 프로젝트 규칙을 따르거나 원래 위치를 보존한다.
- static/instance, 이름, 반환형, 접근 제한자에 따른 추가 정렬은 하지 않는다. 같은 그룹 내에서는 원래 순서를 유지하는 안정 정렬을 기본으로 한다. 오버로드가 인접해 있으면 함께 유지한다.
- 타입 선언을 파일 간 이동하지 않는다. 구조체, record, 인터페이스는 레이아웃 및 의미를 보존할 수 있을 때만 정리한다. enum 멤버 순서는 변경하지 않는다.

## 5. Unity 메시지 정렬 순서

아래 순서는 선언 위치에 대한 컨벤션일 뿐 Unity 실행 순서를 변경하거나 보장하지 않는다.

1. `Reset`
2. `OnValidate`
3. `Awake`
4. `OnEnable`
5. `Start`
6. `FixedUpdate`
7. `Update`
8. `LateUpdate`
9. 물리 및 충돌/트리거 메시지(`OnCollision*`, `OnTrigger*`, 2D 포함)
10. 기타 실제 Unity 메시지(렌더링, 입력, UI 메시지 등)
11. `OnDrawGizmos`, `OnDrawGizmosSelected`
12. `OnApplicationFocus`, `OnApplicationPause`, `OnApplicationQuit`
13. `OnDisable`
14. `OnDestroy`

같은 소그룹 내에서는 원래 순서를 유지한다. `OnGUI` 등 나머지 실제 메시지는 기타 메시지 그룹에 둔다. 프레임워크 인터페이스 콜백은 프로젝트 규칙이 없다면 일반 메서드로 분류한다.

## 6. 공백 및 주석

- 기존 `.editorconfig`와 저장소의 들여쓰기, 인코딩(BOM 포함), 줄바꿈(LF/CRLF), 파일 마지막 줄 규칙을 따른다.
- 규칙이 없다면 기존 파일의 스타일을 유지한다. 서로 다른 멤버 그룹 사이에는 빈 줄 하나, 메서드와 여러 줄 프로퍼티 사이에도 빈 줄 하나를 사용한다. 필드 묶음 사이의 빈 줄은 4.2절을 따른다.
- 선언에 붙은 XML 문서 주석, 일반 설명 주석, attribute 및 trailing comment를 해당 멤버와 함께 이동한다.
- 묶음은 위치와 빈 줄로만 나타낸다. 묶음을 표시하려고 그룹 주석, `#region`, `[Header]`·`[Space]`·Odin 그룹 attribute를 새로 추가하지 않는다.
- 기존 region을 제거하지 않고, 기존 region 및 헤더 주석의 경계를 보존한다. 의미가 불명확한 주석을 임의로 이동하지 않는다.
- using 정렬, namespace 변경, 중괄호 스타일 변경 등 멤버 정렬과 무관한 포맷팅은 하지 않는다(별도 요청 제외).
- 불필요한 주석과 공백 변경을 최소화한다.

## 7. 안전 규칙 (정렬보다 우선)

### 초기화 및 런타임 동작

- C#의 static 및 instance 초기화는 선언 순서에 영향을 받는다. 필드뿐 아니라 자동 프로퍼티와 필드형 이벤트 등의 초기화도 고려한다.
- 같은 타입의 정적 초기화 식들 사이의 상대 순서와 인스턴스 초기화 식들 사이의 상대 순서를 각각 보존한다. 호출, 객체 생성, 참조, 상태 변경 등 효과가 있는 초기화 식은 임의로 재배치하지 않는다.
- 참조되는 필드의 초기화 시점, partial 타입의 초기화, reflection/메타데이터 순서, CallerLineNumber, 줄 번호 의존 코드 등 선언 이동의 부작용이 의심되면 관련 멤버 또는 타입을 건너뛴다.
- `StructLayout`(Sequential/Explicit), `FieldOffset`, interop, unsafe/fixed buffer 등 메모리 레이아웃에 민감한 타입에서는 필드 순서를 변경하지 않는다. 보존을 증명할 수 없으면 타입 전체를 제외한다.

### Unity 직렬화와 Inspector

- 직렬화 필드의 순서는 4.2절 규칙으로만 바꾼다. 그 밖의 이유로 직렬화 필드와 `[field: SerializeField]` 등의 상대 순서를 바꾸지 않는다. 4.2절로 바뀐 Inspector 표시 순서는 결과 보고에 적는다.
- `[Header]`, `[Space]`, `[Tooltip]`, `[Range]`, `[FormerlySerializedAs]`, `[SerializeReference]`, Odin의 `PropertyOrder`, `FoldoutGroup`, `BoxGroup`, `TabGroup`, `ShowIf` 등 기존 attribute와 그룹의 의미를 보존한다.
- 필드 이름, 타입, 접근 제한자, attribute, 기본값 및 serialized backing field를 변경하지 않는다. 씬, 프리팹, ScriptableObject 에셋, `.meta`, `.asmdef` 및 프로젝트 설정을 수정하지 않는다.
- Inspector 배치나 serialization callback 순서 등 프로젝트 고유의 의존성이 불확실하면 해당 그룹을 그대로 둔다.

### 전처리 및 코드 구조

- `#if/#elif/#else/#endif`, `#pragma`, `#nullable`, `#line`, `#region` 등의 경계를 넘겨 멤버를 이동하지 않는다. 조건부 컴파일 구조를 손상시키지 않는다.
- partial 타입의 선언을 합치거나 다른 파일로 옮기지 않는다. 위험한 초기화나 멤버 의존성은 원래 순서를 유지한다.
- 메서드 및 프로퍼티 내부 코드, 시그니처, 이름, 제네릭 제약, 기본 인수, 접근 제한자, attribute 순서를 변경하지 않는다.
- 변수명 수정, 접근 제한자 변경, `var` 적용, 주석 번역, using 제거, 메서드 추출, 리팩터링, 코드 최적화, 버그 수정, 기능 추가는 금지한다.
- 코드 파싱에 실패하거나 멤버 범위와 연결 주석을 확실히 판별할 수 없으면 수정하지 않는다. 정규식만으로 중괄호나 멤버 경계를 해석하지 않는다. 사용 가능한 Roslyn 등 구문 분석 도구를 우선하되 이 스킬을 위해 새 패키지를 설치하지 않는다.

## 8. 실행 절차

1. 인수에 따라 대상 파일을 확정하고 제외 대상을 제거한다.
2. 대상 파일의 타입 및 멤버 구조, 주석, attribute, 전처리 경계를 읽고 기존 초기화/직렬화 순서를 기록한다. 필드마다 사용처(읽고 쓰는 메서드, 함께 쓰이는 필드, 사용 순서)를 분석해 4.2절의 묶음을 정한다.
3. 각 타입에 권장 그룹 순서와 필드 묶음을 적용하되, 안전 제약으로 이동할 수 없는 멤버는 고정한다. 안전 제약을 위반하면서까지 정렬하지 않는다.
4. `--check`이면 위반 사항과 안전 예외만 보고하고 종료한다.
5. 안전하게 이동할 수 있는 멤버 전체(선언과 본문, 관련 주석 및 attribute)를 단위로 재배치한다. 변경이 필요한 파일에만 최소 diff를 적용한다.
6. 변경 전후의 멤버 수, 시그니처, 초기화 식과 순서, 직렬화 멤버의 집합과 attribute(순서는 4.2절에 따른 변경만 허용), 메서드 본문, 주석 및 attribute를 비교한다. 지원되는 경우 구문 트리 수준에서 비교한다. 의미 변경이 의심되면 해당 변경만 취소한다.
7. 기존 Git diff와 비교하여 사용자의 변경사항이 유지되었는지 확인한다. `git diff --check`를 사용할 수 있으면 실행한다. 기존 경고와 이번 변경에서 생긴 경고를 구분한다.
8. Unity MCP, 프로젝트의 검증 스크립트, Unity Console 등 실제 사용 가능한 방식으로 컴파일을 확인한다. 적절한 기존 Edit Mode/Play Mode 테스트가 있으면 실행한다. 검사 때문에 실행 중인 Unity 인스턴스를 강제 종료하거나 패키지를 추가하지 않는다.
9. 동일 규칙으로 다시 검사하여 추가 정리할 부분이 없는지 확인한다(안전 예외 제외). 검사 자체가 불가능하면 보고한다.
10. 실패 시 이번 스킬이 적용한 변경만 복원한다. `git reset --hard`, `git clean`, `git checkout --` 등으로 기존 사용자 변경을 되돌리지 않는다. Git add, commit, push는 별도 요청 없이 실행하지 않는다.

## 9. 정렬 예시

```csharp
public sealed class Enemy : MonoBehaviour
{
    private const int MaxHealth = 100;

    private static readonly int s_attackHash = Animator.StringToHash("Attack");

    private static int s_enemyCount;

    [SerializeField] private float _moveSpeed;

    [SerializeField] private Animator _animator;

    private int _currentHealth;

    public int CurrentHealth => _currentHealth;

    public event Action Died;

    private void Awake()
    {
        _currentHealth = MaxHealth;
    }

    private void OnEnable()
    {
        s_enemyCount++;
    }

    private void Update()
    {
        Move();
    }

    private void OnDisable()
    {
        s_enemyCount--;
    }

    // 이동 묶음: Update에서 호출되는 진입점
    private void Move()
    {
        transform.Translate(Vector3.forward * (_moveSpeed * Time.deltaTime));
    }

    // 체력 묶음(_currentHealth를 바꿈): 진입점 다음에 그 메서드가 호출하는 헬퍼
    public void TakeDamage(int damage)
    {
        _currentHealth -= damage;
        if (_currentHealth <= 0)
            Die();
    }

    private void Die()
    {
        _animator.SetTrigger(s_attackHash);
        Died?.Invoke();
    }

    // 체력 묶음의 두 번째 진입점
    public void Heal(int amount)
    {
        _currentHealth = ClampHealth(_currentHealth + amount);
    }

    private int ClampHealth(int value)
    {
        return Mathf.Clamp(value, 0, MaxHealth);
    }
}
```

`_moveSpeed`는 이동에서만, `_animator`는 사망 연출에서만 쓰여 Inspector에서 함께 조정하는 값이 아니므로 빈 줄로 나뉜 별도 묶음이다. 묶음 사이에는 원래 순서를 유지한다.

`public`인 `TakeDamage`와 `Heal` 사이에 `private`인 `Die`가 오는 것처럼, 메서드는 접근 제한자가 아니라 묶음 단위로 놓인다. `TakeDamage`와 `Heal`은 둘 다 `_currentHealth`를 바꾸므로 한 기능 묶음이고, 묶음 안에서는 진입점의 원래 순서를 따르며 각 진입점 아래에 그 헬퍼가 온다. 예시의 `//` 주석은 설명용이며 실제 정리 때 추가하지 않는다.

이 예시는 선언 순서를 설명하기 위한 것이다. 실제 파일에 예시의 코드를 추가하거나 로직을 이 형태로 변경하지 않는다.

## 10. 결과 보고

한국어로 간결하게 보고한다.

- 실행 범위 및 모드
- 검사 파일 수, 정리 파일 수, 변경 불필요 파일 수, 제외/실패 파일 수
- 주요 변경 파일 및 위반 유형(파일 경로 포함)
- Inspector 표시 순서가 바뀐 타입과 직렬화 필드의 전후 순서
- 안전 예외로 보존한 멤버 및 사유
- 프로젝트 규칙과의 충돌 여부
- diff 검사, 재검사, Unity 컴파일 및 테스트 결과(각각 성공/실패/미실행)

실행하지 못한 검증을 성공으로 보고하지 않는다. 모든 정렬 규칙을 적용할 수 없었더라도 동작 보존을 우선하여 예외를 명확히 설명한다.
