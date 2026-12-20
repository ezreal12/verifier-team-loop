# verifier-team-loop

OpenCode용 스킬과 에이전트 2개로 구성된 검증 팀 루프입니다.

Last updated: 2026-12-20

메인 에이전트(리드)는 파일을 전혀 쓰지 않고 진행 상황을 OpenCode 내부 TODO 목록으로만 관리합니다. 실제 파일 작업은 하위 에이전트에게 위임하고, 사용자가 준 조건마다 검증 에이전트를 1명씩 붙여 적대적으로 검증합니다. 모든 조건이 PASS일 때만 완료를 보고합니다.

## 주요 기능

- **리드 무파일 원칙**: `Verifier-Team-Lead`는 `write`/`edit` 도구가 비활성이고 `permission.edit: deny`입니다. TODO 파일을 포함해 어떤 파일도 만들거나 고치지 않습니다.
- **스킬 강제 로드**: 리드는 세션의 첫 동작으로 `verifier-team-loop` 스킬을 무조건 로드합니다.
- **조건당 검증자 1명**: `TASK`와 0개 이상의 `COND`를 입력받고, `COND` 개수만큼 `Verifier-Team-Member`를 파견합니다. `COND`가 0개면 검증을 생략하고 리드가 결과를 직접 확인합니다.
- **병렬 실행**: 워커와 검증자 `task(...)` 호출을 한 메시지에 모아 병렬로 실행합니다(`run_in_background: false`).
- **적대적 검증**: 검증자는 워커의 보고를 신뢰하지 않고 직접 파일과 명령 출력을 확인합니다. 자신의 체크리스트 파일만 수정합니다.
- **FAIL 루프**: 실패한 조건은 수정 워커를 파견한 뒤 같은 체크리스트 경로에서 재검증합니다. 최대 3라운드까지 반복하고, 조건 모순처럼 고칠 수 없는 실패는 즉시 미해결로 보고합니다.
- **리드 결정 게이트**: 조건을 정하거나 바꿀 때 `PURPOSE`/`PAIN` 확인, 기본 조건 상한 5개(초과 시 사용자 승인), 답변 계약(`DECISION`/`COST`/`NEXT`), "계속"을 범위 승인으로 보지 않는 규칙을 적용합니다.

## 저장소 구조

```text
.opencode/agents/Verifier-Team-Lead.md          메인 에이전트 (primary)
.opencode/agents/Verifier-Team-Member.md        검증 에이전트 (subagent)
.opencode/skills/verifier-team-loop/SKILL.md    절차서
.gitignore
```

## 요구사항

- OpenCode 1.19 이상 (`permission.edit` 경로 패턴 지원)
- `task` 도구로 하위 에이전트를 실행할 수 있는 환경
- OpenCode 내부 TODO 도구(`todowrite`) 사용 가능
- `Verifier-Team-Lead`와 `Verifier-Team-Member` 에이전트가 전역 또는 프로젝트에 설치되어 있어야 함. 스킬은 시작 시 두 에이전트 파일을 확인하고, 없으면 설치하라고 안내한 뒤 중단합니다.

## 설치

`.opencode/` 아래 파일을 OpenCode 전역 설정 폴더 또는 프로젝트의 `.opencode/`에 같은 경로로 두고 OpenCode를 재시작합니다.

```text
복사 원본:
  .opencode/agents/Verifier-Team-Lead.md
  .opencode/agents/Verifier-Team-Member.md
  .opencode/skills/verifier-team-loop/SKILL.md

복사 대상:
  ~/.config/opencode/agents/
  ~/.config/opencode/skills/verifier-team-loop/

Windows 예:
  C:\Users\<사용자>\.config\opencode\agents\
  C:\Users\<사용자>\.config\opencode\skills\verifier-team-loop\
```

## 사용 방법

1. `Verifier-Team-Lead` 에이전트로 세션을 시작합니다. 리드가 `verifier-team-loop` 스킬을 로드합니다.
2. 작업과 조건을 아래 형식으로 전달합니다.

```text
TASK: <한 문장으로 무엇을 만들거나 해야 하는지>
COND: <합격 조건 1>
COND: <합격 조건 2>
```

- `TASK`는 필수입니다. 없으면 리드가 한 번 질문하고 기다립니다.
- `COND`는 0개부터 N개까지 지정할 수 있습니다. 조건 1개당 검증자 1명입니다.
- 리드는 조건을 스스로 제안할 때 기본 상한 5개를 적용하고, 5개를 넘기면 `DEFERRED` 목록과 함께 사용자 승인을 요청합니다.
- `COND`가 0개면 검증 단계를 건너뜁니다.

### 절차 요약

1. 입력(`TASK`, `COND`)을 정리합니다.
2. `todowrite`로 조건별 항목과 작업 단위별 항목을 `[R1]` 접두어와 함께 등록합니다.
3. `TASK`를 독립 단위로 나누어 워커 `task(...)` 호출을 한 메시지로 병렬 파견합니다.
4. `N > 0`이면 조건마다 검증자 1명을 한 메시지로 병렬 파견합니다.
5. FAIL이 있으면 TODO를 갱신하고 수정 워커를 파견한 뒤 다시 검증합니다(최대 3라운드).
6. 조건 표와 체크리스트 경로를 보고한 뒤 TODO 목록을 비웁니다. 최종 FAIL이면 남은 항목을 `cancelled`로 바꾸고 미해결 조건을 보고합니다.

## 산출물

검증 체크리스트는 아래 경로에 파일로 남습니다. `.opencode/state/`는 `.gitignore`에 포함되어 커밋되지 않습니다.

```text
.opencode/state/verifier-team-<YYYYMMDD-HHmmss>/
  verify-01.md
  verify-02.md
```

- `<id>`는 `YYYYMMDD-HHmmss` 형식입니다. 기존 디렉터리는 재사용하지 않고 `-2`, `-3`을 붙입니다.
- 체크리스트에는 조건 원문, `VERDICT: PASS | FAIL`, 라운드 번호, 체크 항목별 증거가 기록됩니다.

## 동작 규칙과 주의사항

- 리드는 `edit`/`write`가 불가능하고, `bash`도 `rg`, `git status/diff/log/show/ls-files`, `Get-ChildItem`, `Get-Content`, `Select-String`, `Get-Date`, `date +*` 같은 읽기 전용 명령만 허용됩니다.
- 검증자는 `edit` 권한이 `.opencode/state/**`와 `**/.opencode/state/**`로 제한됩니다. `rm`, `del`, `Remove-Item`, `Move-Item`, `Copy-Item`, `git push/commit/reset/checkout/clean`, `npm publish` 명령은 거부됩니다.
- 검증자는 프로젝트 파일이나 다른 검증자의 체크리스트를 고치지 않고, 자신의 `verify-<kk>.md`만 수정합니다.
- 증거가 없으면 FAIL로 판정합니다. 검증자는 조건이 모호하면 엄격하게 해석해 체크리스트에 기록하고 진행합니다.
- 모든 `task(...)` 호출은 동기(`run_in_background: false`)로 실행합니다.
- 보고는 한국어로 하며, 파일 내용과 명령은 원문 그대로 둡니다.
