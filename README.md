# verifier-team-loop

OpenCode용 스킬과 에이전트 2개로 구성된 검증 팀 루프입니다.

메인 에이전트는 파일을 전혀 쓰지 않고, 진행 상황을 OpenCode 내부 TODO 목록으로만 관리합니다. 실제 파일 작업은 하위 에이전트에게 위임하고, 사용자가 준 조건마다 검증 에이전트를 1명씩 붙여 적대적으로 검증합니다. 모든 조건이 PASS일 때만 완료를 보고합니다.

## 구성

```text
.opencode/agents/Verifier-Team-Lead.md      메인 에이전트 (primary)
.opencode/agents/Verifier-Team-Member.md    검증 에이전트 (subagent)
.opencode/skills/verifier-team-loop/SKILL.md  절차서
```

## 사전 요구 사항

- OpenCode 1.19 이상 (`permission.edit` 경로 패턴 지원)
- `task` 도구로 하위 에이전트를 실행할 수 있는 환경
- OpenCode 내부 TODO 도구(`todowrite`) 사용 가능

## 설치

아래 두 위치의 내용을 OpenCode 전역 설정 폴더에 복사한 뒤 OpenCode를 재시작합니다.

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

1. `Verifier-Team-Lead` 에이전트로 세션을 시작합니다.
2. `verifier-team-loop` 스킬을 로드합니다.
3. 작업과 조건을 아래 형식으로 전달합니다.

```text
TASK: <한 문장으로 무엇을 만들거나 해야 하는지>
COND: <합격 조건 1>
COND: <합격 조건 2>
```

- `COND`는 0개부터 N개까지 자유롭게 지정할 수 있습니다.
- **검증 에이전트 수 = `COND` 개수**입니다.
- `COND`가 0개면 검증을 생략합니다.

## 동작 규칙

- 메인 에이전트(리드)는 **어떤 파일도 생성·수정하지 않습니다.** `write`/`edit` 도구가 없고 `permission.edit`도 거부입니다.
- 진행 기록은 OpenCode 내부 TODO 목록(`todowrite`)만 사용합니다. TODO 파일을 만들지 않습니다.
- 모든 파일 작업은 하위 에이전트가 수행합니다.
- 검증 에이전트 1명은 조건 1개만 담당합니다.
- 검증 에이전트는 결과를 신뢰하지 않고 직접 확인하며, 자신의 체크리스트 파일(`verify-NN.md`)만 수정합니다.
- 조건이 모두 PASS여야 완료를 보고합니다. 실패하면 최대 3라운드까지 수정·재검증합니다.
- 고칠 수 없는 실패(조건이 서로 모순되거나 TASK와 충돌)는 즉시 FAIL로 보고합니다.

## 산출물

검증 체크리스트는 아래 경로에 파일로 남습니다.

```text
.opencode/state/verifier-team-<YYYYMMDD-HHmmss>/
  verify-01.md
  verify-02.md
```

## 검증 기록

- 정상 경로: 리드의 `write`/`edit` 호출 0회, `todowrite` 4회(등록 → 진행 → 완료 → 클리어), 워커 2명 + 검증자 2명 병렬, 두 조건 모두 PASS
- 실패 경로: `VERDICT: FAIL` 기록, 거짓 완료 보고 없음, TODO 목록 `cancelled` 후 클리어
