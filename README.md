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

## 프로젝트에 설치

프로젝트의 `.claude/settings.json`에 다음을 넣고 커밋합니다. 저장소를 받은 사람이 프로젝트 폴더를 신뢰하면 Claude Code가 마켓플레이스 추가와 플러그인 설치를 안내합니다.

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
    "feature-workflow@esyurin-plugins": true
  }
}
```

직접 설치하려면 다음 명령을 실행합니다.

```bash
claude plugin marketplace add Esyurin/claude-plugins
claude plugin install feature-workflow@esyurin-plugins
```

## 업데이트

스킬은 이 저장소에서만 고칩니다. 고친 뒤 `plugins/<플러그인>/.claude-plugin/plugin.json`의 `version`을 올리고, 각 PC에서 다음 명령으로 받습니다.

```bash
claude plugin marketplace update esyurin-plugins
claude plugin update feature-workflow@esyurin-plugins
```
