# claude-plugins

Esyurin의 Claude Code 플러그인 마켓플레이스입니다. 마켓플레이스 이름은 `esyurin-plugins`입니다.

## 플러그인

### feature-workflow

Unity/C# 프로젝트의 기능 하나를 명세 → 계획 → 설계 순서로 문서화하는 스킬 모음입니다.

| 스킬 | 하는 일 | 호출 |
|---|---|---|
| `write-spec` | 요구사항, 기획 문서, 기존 코드를 분석해 기능 명세를 작성합니다. | `/feature-workflow:write-spec <기능명 또는 기획 문서 경로>` |
| `spec-to-plan` | 명세와 기존 코드를 분석해 ADR과 수직 슬라이스 기반 Tasks 문서를 만듭니다. | `/feature-workflow:spec-to-plan <Spec 문서 경로>` |
| `feature-design` | 주요 설계를 사용자와 협의해 승인받은 뒤 설계 문서를 작성하거나 갱신합니다. | 요청에 맞으면 자동 호출, 또는 `/feature-workflow:feature-design` |

`write-spec`과 `spec-to-plan`은 문서를 새로 만드는 작업이라, 슬래시 명령으로 부를 때만 실행됩니다.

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
| `unity-script-organizer` | 클래스 멤버 선언 순서(필드 → 프로퍼티 → 이벤트 → 생성자 → Unity 메시지 → 메서드 → 중첩 타입)와 멤버 사이 공백을 정리합니다. 초기화 순서, 직렬화 필드 순서, 전처리 경계처럼 위치를 바꾸면 위험한 멤버는 그대로 둡니다. | `/unity-code-style:unity-script-organizer [파일/디렉터리 또는 --changed / --all] [--check]` |

- 범위를 주지 않으면 Git 작업 트리에서 바뀐 C# 파일(`--changed`)만 처리합니다.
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
