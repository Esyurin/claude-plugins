# claude-plugins

Esyurin의 Claude Code 플러그인 마켓플레이스입니다. 마켓플레이스 이름은 `esyurin-plugins`입니다.

## 플러그인

### feature-workflow

Unity/C# 프로젝트의 기능 하나를 명세 → 계획 → 설계 순서로 문서화하고, 작업 트래커에 이슈로 옮기는 스킬 모음입니다.

| 스킬 | 하는 일 | 호출 |
|---|---|---|
| `write-spec` | 요구사항, 기획 문서, 기존 코드를 분석해 기능 명세를 작성합니다. | `/feature-workflow:write-spec <기능명 또는 기획 문서 경로>` |
| `spec-to-plan` | 명세와 기존 코드를 분석해 ADR과 수직 슬라이스 기반 Tasks 문서를 만듭니다. | `/feature-workflow:spec-to-plan <Spec 문서 경로>` |
| `feature-design` | 주요 설계를 사용자와 협의해 승인받은 뒤 설계 문서를 작성하거나 갱신합니다. | 요청에 맞으면 자동 호출, 또는 `/feature-workflow:feature-design` |
| `sync-issues` | 작성 완료된 Spec과 Tasks를 작업 트래커(Jira, Linear, GitHub, Notion 등)에 반영합니다. Spec의 Out of Scope 항목으로 기존 이슈를 고치거나 새 이슈를 만들고, Tasks의 수직 슬라이스(VS)와 공통 기반 작업(EN)을 기능 이슈의 하위 이슈로 추가합니다. | `/feature-workflow:sync-issues <Spec·Tasks 경로 또는 기능명>` |
| `full-workflow` | `write-spec` → `grill-me` → `spec-to-plan` → `feature-design` → `sync-issues`를 순서대로 실행합니다. | `/feature-workflow:full-workflow <기능명 또는 기획 문서 경로>` |

`feature-design` 말고는 문서나 이슈를 새로 만드는 작업이라, 슬래시 명령으로 부를 때만 실행됩니다.

#### sync-issues

- 트래커와 프로젝트 키는 프로젝트의 CLAUDE.md·AGENTS.md나 연결된 커넥터에서 찾습니다. 찾지 못하면 사용자에게 묻습니다.
- 이슈 제목, 설명 구성, 라벨은 그 프로젝트의 기존 이슈를 읽어 같은 형식으로 맞춥니다. 프로젝트 문서에 이슈 작성 규칙이 있으면 그 규칙이 우선합니다.
- 만들거나 고칠 이슈 목록을 먼저 보여주고, 승인받은 항목만 트래커에 반영합니다.
- 이슈를 삭제하거나 상태·담당자를 바꾸지 않습니다. 완료된 이슈와 Tasks에서 사라진 슬라이스는 보고만 합니다.
- 다시 실행해도 VS·EN ID로 기존 하위 이슈를 찾아 비교하므로, 이슈가 중복으로 만들어지지 않습니다.

#### full-workflow

- 각 스킬의 승인 절차는 그대로 거칩니다. 중간에 멈추면 남은 단계만 개별 스킬로 이어서 실행할 수 있습니다.
- `grill-me` 인터뷰에서 Spec과 다른 결정이 나오면, 승인받아 Spec에 반영한 뒤 다음 단계로 넘어갑니다.
- `grill-me` 단계는 개인 스킬 `grilling`(`~/.claude/skills/grilling`)을 호출합니다. 이 스킬이 없는 환경에서는 그 단계가 동작하지 않습니다.
- 트래커에 접근할 수 없으면 `sync-issues` 단계만 건너뜁니다.

#### 프로젝트 폴더 규칙

스킬은 저장소 루트의 `Docs/` 아래에 문서를 씁니다.

| 경로 | 내용 |
|---|---|
| `Docs/Specs/` | 기능 명세 (write-spec) |
| `Docs/ADR/` | 설계 결정 기록 (spec-to-plan) |
| `Docs/Tasks/` | 수직 슬라이스 작업 목록 (spec-to-plan) |
| `Docs/Designs/` | 기능 설계 문서 (feature-design) |

### unity-code-style

Unity C# 스크립트의 동작, 초기화 순서, 직렬화와 Inspector 구성을 보존하면서 코드 구조를 정리하는 스킬 모음입니다.

| 스킬 | 하는 일 | 호출 |
|---|---|---|
| `unity-script-organizer` | 클래스 멤버 선언 순서(필드 → 프로퍼티 → 이벤트 → 생성자 → Unity 메시지 → 메서드 → 중첩 타입)와 멤버 사이 공백을 정리합니다. 초기화 순서, Inspector 그룹 attribute, 전처리 경계처럼 위치를 바꾸면 위험한 멤버는 그대로 둡니다. | `/unity-code-style:unity-script-organizer [파일/디렉터리 또는 --changed / --all] [--check]` |

- 범위를 주지 않으면 Git 작업 트리에서 바뀐 C# 파일(`--changed`)만 처리합니다.
- 필드는 선언 유형 순서를 유지하면서, 같은 유형 안에서 같은 대상이나 개념을 나타내는 것, 함께 초기화하거나 바꾸는 것끼리 묶고 빈 줄로 구분합니다. 묶음 안에서는 핵심 필드를 먼저, 딸린 값을 뒤에 둡니다.
- 프로퍼티는 대응하는 필드 묶음과 같은 순서로 둡니다.
- 직렬화 필드를 옮기면 Inspector 표시 순서가 바뀝니다. 씬과 프리팹에 저장된 값은 유지되며, 바뀐 순서는 결과 보고에 적습니다.
- 묶음을 표시하는 주석, `#region`, `[Header]` 같은 attribute는 새로 추가하지 않습니다.
- `--check`를 붙이면 파일을 고치지 않고 정리할 곳과 안전 예외만 보고합니다.
- 슬래시 명령으로 부를 때만 실행됩니다.

## 프로젝트에 설치

프로젝트의 `.claude/settings.json`에 다음을 넣고 커밋합니다. 저장소를 받은 사람이 프로젝트 폴더를 신뢰하면 Claude Code가 마켓플레이스 추가와 플러그인 설치를 안내합니다. `enabledPlugins`에는 그 프로젝트에서 쓸 플러그인만 넣습니다.

```json
{
  "extraKnownMarketplaces": {
    "esyurin-plugins": {
      "source": {
        "source": "github",
        "repo": "Esyurin/claude-plugins"
      }
    }
  },
  "enabledPlugins": {
    "feature-workflow@esyurin-plugins": true,
    "unity-code-style@esyurin-plugins": true
  }
}
```

직접 설치하려면 다음 명령을 실행합니다.

```bash
claude plugin marketplace add Esyurin/claude-plugins
claude plugin install feature-workflow@esyurin-plugins
claude plugin install unity-code-style@esyurin-plugins
```

## 업데이트

스킬은 이 저장소에서만 고칩니다. 고친 뒤 `plugins/<플러그인>/.claude-plugin/plugin.json`의 `version`을 올리고, 각 PC에서 다음 명령으로 받습니다.

```bash
claude plugin marketplace update esyurin-plugins
claude plugin update feature-workflow@esyurin-plugins
```
