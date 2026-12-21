---
name: full-workflow
description: write-spec → grill-me → spec-to-plan → feature-design → sync-issues를 순서대로 실행해 기능 하나의 Spec, ADR·Tasks, 설계 문서를 만들고 작업 트래커에 이슈로 반영한다.
argument-hint: "[기능명 또는 관련 기획 문서 경로]"
disable-model-invocation: true
---

# Full Workflow

입력: $ARGUMENTS

기능 하나를 아래 다섯 단계로 순서대로 진행한다. 단계를 건너뛰거나 순서를 바꾸지 않는다.

1. **write-spec** `[입력]` — Spec 작성
2. **grill-me** `[생성된 Spec 문서]` — Spec 검증 인터뷰
3. **spec-to-plan** `[생성된 Spec 문서]` — ADR·Tasks 작성
4. **feature-design** `[FEATURE]` — 설계 문서 작성
5. **sync-issues** `[생성된 Spec 문서]` — 트래커 이슈 반영

## 실행 방법

write-spec, spec-to-plan, sync-issues, grill-me는 `disable-model-invocation: true`라 Skill 도구로 부를 수 없다. 다음처럼 실행한다.

- **write-spec, spec-to-plan, sync-issues:** `${CLAUDE_SKILL_DIR}/../write-spec/SKILL.md`, `${CLAUDE_SKILL_DIR}/../spec-to-plan/SKILL.md`, `${CLAUDE_SKILL_DIR}/../sync-issues/SKILL.md`를 Read로 읽고, 그 지시를 이 대화에서 그대로 따른다. 문서 안의 `$ARGUMENTS`는 아래 각 단계에서 넘기는 값으로 바꿔 읽는다. 경로가 열리지 않으면 플러그인 폴더(`feature-workflow/skills/`)를 Glob으로 찾는다.
- **grill-me:** grill-me는 grilling을 부르는 래퍼이므로 Skill 도구로 `grilling`을 직접 호출한다.
- **feature-design:** Skill 도구로 `feature-workflow:feature-design`을 호출한다.

각 하위 Skill의 승인 절차(요구사항 확정, 문서 저장 승인, 설계 요약 승인, 이슈 반영 승인 등)는 생략하지 않는다. 이 워크플로를 실행했다는 사실을 하위 단계의 승인으로 간주하지 않는다.

## 단계

### 1. write-spec

입력(`$ARGUMENTS`)을 대상으로 write-spec을 실행한다. 입력이 비어 있으면 현재 대화에서 논의 중인 기능을 대상으로 한다.

Spec이 저장되면 **실제 저장된 경로**를 기록한다. 이후 단계의 `[생성된 Spec 문서]`는 이 경로다. 사용자가 저장을 거절해 Spec 파일이 없으면 워크플로를 멈추고 알린다.

### 2. grill-me

`grilling`을 호출하며 인자로 1단계의 Spec 경로를 넘긴다. 인터뷰 대상은 그 Spec의 요구사항·동작 규칙·예외·완료 조건이다.

인터뷰에서 Spec 내용과 달라진 결정이 나오면, 3단계로 가기 전에 write-spec의 수정 원칙(기존 요구사항 ID 유지, 삭제 ID 재사용 금지, 신규 ID 부여)에 따라 Spec에 반영할 변경을 사용자에게 보고하고, 승인받은 뒤 반영한다. 달라진 결정이 없으면 Spec을 건드리지 않는다.

### 3. spec-to-plan

1단계의 Spec 경로를 `$ARGUMENTS`로 삼아 spec-to-plan을 실행한다. ADR·Tasks가 저장되면 경로를 기록한다.

### 4. feature-design

`feature-workflow:feature-design`을 호출하며 인자로 기능 이름(`FEATURE`)을 넘긴다. 기능 이름은 Spec의 `{FeatureName}`을 쓰고, 1·3단계에서 기록한 Spec·ADR·Tasks 경로를 함께 넘긴다. Tasks에 수직 슬라이스가 여럿이면 feature-design의 규칙대로 VS마다 문서를 작성한다.

### 5. sync-issues

1단계의 Spec 경로를 `$ARGUMENTS`로 삼아 sync-issues를 실행한다. 같은 기능의 Tasks는 3단계에서 기록한 경로를 쓴다. Spec Out of Scope에 따른 기존 이슈 수정·새 이슈와 Tasks에 따른 하위 이슈를 계획으로 보고하고, 승인받은 항목만 트래커에 반영한다. 트래커에 접근할 수 없으면 이 단계만 건너뛰고 종료 보고에 그 사실을 적는다.

## 진행 규칙

- 각 단계가 끝나면 산출물 경로를 한 줄로 알리고 다음 단계로 넘어간다.
- 사용자가 중단을 요청하면 그 자리에서 멈추고, 완료된 단계와 남은 단계를 알린다. 나중에 남은 단계만 개별 Skill로 이어서 실행할 수 있다.
- 한 단계가 차단 요소(미확정 필수 요구사항, 결정되지 않은 ADR 등)로 끝나면 다음 단계로 넘어가기 전에 사용자에게 계속할지 묻는다.

## 종료 보고

마지막에 다음을 요약한다.

- 생성·수정된 문서 경로: Spec, ADR, Tasks, Design
- 생성·수정된 이슈 키와 제목, 보고만 한 이슈 항목
- grill-me에서 바뀐 결정과 Spec 반영 여부
- 남은 미해결 사항
