# Unity Attribute 및 Odin Inspector·Serializer 사용 기준

이 문서의 절 번호는 `../SKILL.md`의 절을 가리킨다.

**기본 Attribute는 선택적으로 사용한다.** `[SerializeField]` 등 실제 직렬화·편집에 필요한 Attribute를 우선하고, `[Header]`, `[Space]`, `[Range]`, `[Min]`, `[RequireComponent]` 등은 실제 설정 구분, 값 제약, 컴포넌트 계약이 있을 때만 사용한다. **`[Tooltip]`은 사용하지 않는다.** 필드의 역할·값 단위·설정 조건은 명확한 이름과 설계 문서로 설명한다.

**Odin Inspector는 설치 여부와 호환성을 확인한 뒤 적극적으로 활용한다.** Unity 기본 Inspector로 충분한 단순 항목에는 적용하지 않되, 조건부 표시(`[ShowIf]`, `[HideIf]`), 그룹화, 편집 보조 버튼(`[Button]`), 에셋 참조 제한(`[AssetsOnly]`), 검색 가능한 목록 등으로 실제 설정·편집·디버깅 효율이 개선되면 적합한 기능을 선택한다. 시각적 장식이나 기능 없는 중복 Attribute는 추가하지 않는다. 에디터 전용 표시와 실행 로직의 책임을 혼동하지 않는다.

**런타임 내부 상태 표시는 선별한다.** 현재 단계, 실행 여부, 활성 대상처럼 디버깅 가치가 명확한 소수의 상태에만 `[ShowInInspector]`, `[ReadOnly]` 등 읽기 전용 표시를 고려한다. Inspector 표시를 위해 런타임 전용 필드를 불필요하게 직렬화하지 않는다. `[ReadOnly]`는 Inspector 편집만 제한하며 코드상 불변성을 보장하지 않는다.

**에디터 단계 유효성 검증을 활용한다.** 실제 제약이 있을 때 `[Required]`, `[ValidateInput]`, `[MinValue]`, `[MaxValue]` 등으로 설정 오류를 조기에 드러낸다. 같은 제약을 중복 적용하지 않는다. 에디터 검증이 런타임의 잘못된 데이터 유입까지 막는다고 가정하지 않으며, 런타임 검증은 6.4절을 따른다.

**직렬화는 Unity 기본 기능을 우선한다.** Unity가 지원하는 데이터는 `[SerializeField]`, 필요 시 `[SerializeReference]`로 처리한다. Dictionary나 복잡한 구조를 실제로 영속화해야 할 때만 `[OdinSerialize]`, `SerializedMonoBehaviour` 등 Odin Serializer를 검토한다. Inspector 표시만을 위해 직렬화 방식을 바꾸지 않고, 런타임 전용 자료구조에는 직렬화를 강제하지 않는다. 기존 씬·프리팹 데이터 저장 형식이나 주요 의존성이 바뀌면 사용자와 협의한다. Odin Inspector의 표시 기능과 Odin Serializer의 저장 기능은 별개로 판단한다.

**Attribute와 선언은 같은 줄에 배치한다.** 여러 Attribute도 하나의 대괄호 목록에 묶어 선언과 같은 줄에 작성한다. 단, `[Header]`는 예외로, 다른 Attribute와 묶지 않고 선언 바로 윗줄에 따로 쓴다. 선언이 길면 장식·중복 Attribute부터 제거하되, 기능상 필요한 Attribute는 짧게 보이기 위해 제거하지 않는다.

```csharp
[Header("이동")]
[SerializeField] private float _moveSpeed = 5f;
[SerializeField, Min(0f)] private float _attackCooldown = 1f;
[ShowInInspector, ReadOnly] private bool _isRunning;
```

이 예시는 형식의 예시이며, 모든 상태 필드에 Inspector 표시를 추가하라는 의미가 아니다.
