---
description: usage-teams-notify 클라우드 routine의 현재 상태(스케줄·다음 실행)를 보여주고, 원하면 지금 즉시 테스트 발송합니다.
argument-hint: "[test]"
allowed-tools: [Bash, Read, ToolSearch, RemoteTrigger]
---

usage-teams-notify 클라우드 routine의 상태를 확인합니다. 인자에 `test`가 있으면 즉시 1회 테스트 발송까지 합니다.

인자: $ARGUMENTS

## 1단계 — 트리거 조회

`ToolSearch({query: "select:RemoteTrigger", max_results: 1})`로 도구를 로드한 뒤 `RemoteTrigger({action: "list"})` 실행. `name`이 `"usage-teams-notify"`로 시작하는 트리거를 찾습니다.

- 없으면: "설정된 알림이 없습니다. `/usage-teams-notify:setup`으로 먼저 설정하세요."라고 안내하고 종료.
- (참고: `.claude/usage-teams-notify.local.md`에 저장된 `trigger_id`가 있으면 그것으로 `RemoteTrigger({action:"get", trigger_id:...})`를 써도 됩니다.)

## 2단계 — 상태 보고

찾은 트리거에서 다음을 사람이 읽기 쉽게 보고합니다:

- 이름, `enabled` 여부
- `cron_expression`(UTC) → KST 스케줄로 해석해서 함께 표기 (예: `0 9 * * 1-5` = 평일 18:00 KST)
- `next_run_at`(UTC) → KST로 변환해 "다음 실행: MM/DD(요일) HH:MM KST"
- `last_fired_at`(있으면) → KST로

## 3단계 — 테스트 발송 (인자에 `test`가 있을 때만)

인자에 `test`가 포함되어 있으면 `RemoteTrigger({action: "run", trigger_id: <id>})`로 즉시 1회 실행합니다. 그런 다음 사용자에게 "1~2분 뒤 Teams 채널에서 카드를 확인하세요. 실제 사용량 카드가 오면 정상, ⚠️ 에러 카드가 오면 클라우드 인증 일시 실패일 수 있으니 한 번 더 실행해 보세요."라고 안내합니다.

(클라우드 실행 출력은 이 세션에서 직접 볼 수 없으므로, 결과 확인은 Teams 채널에서 이뤄집니다.)
