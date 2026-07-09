---
description: Claude 사용량(5시간·주간 한도)을 매일 지정 시각에 MS Teams로 자동 알림하는 claude.ai 클라우드 routine을 생성하거나 갱신합니다. 세션·PC가 꺼져 있어도 발동합니다.
argument-hint: "[url=<teams-webhook>] [time=HH:MM] [name=<표시이름>]"
allowed-tools: [Bash, Read, Write, ToolSearch, RemoteTrigger]
---

Claude Code 구독 사용량을 매일 지정 시각에 MS Teams로 자동 전송하는 클라우드 routine을 설정합니다. 이 routine은 claude.ai 클라우드에서 실행되므로 로컬 세션·PC가 꺼져 있어도 정시에 발동합니다.

인자: $ARGUMENTS

동작 원리(요약): 클라우드 routine이 haiku로 `max_tokens=1` 최소 호출을 1회 보내고, 그 응답의 `anthropic-ratelimit-unified-5h/7d-utilization` 헤더에서 5시간·7일 사용량을 읽어 예쁜 AdaptiveCard로 Teams webhook에 POST합니다. (`/usage` 슬래시 명령은 클라우드 워커 OAuth 토큰에 `user:profile` 스코프가 없어 쓸 수 없으므로 헤더 방식을 사용합니다.)

## 1단계 — 설정값 확보

다음 값이 필요합니다. 우선순위: (a) `$ARGUMENTS`의 `url=`/`time=`/`name=`, (b) 설정파일 `.claude/usage-teams-notify.local.md` frontmatter, (c) 사용자에게 질문.

- **teams_webhook_url** — MS Teams "Workflows"(Power Automate) incoming webhook URL. **이 플로우는 `{"type":"message","attachments":[{"contentType":"application/vnd.microsoft.card.adaptive","content":{...}}]}` 형태로 감싼 AdaptiveCard를 받아야 합니다**(표준 "Post card in a channel" 템플릿). 베어 카드나 `{"text":...}`는 "null"로 표시되어 실패합니다.
- **notify_time** — KST 기준 알림 시각 `HH:MM` (기본 `18:00`).
- **schedule_days** — 요일 (기본: 평일 = 월~금).
- **user_name** — 카드에 표시할 이름.

없는 값은 사용자에게 물어보세요. URL은 붙여넣기가 필요하니 평문으로 요청합니다.

## 2단계 — cron 계산 (KST → UTC)

클라우드 routine의 `cron_expression`은 **UTC 기준**입니다. `bash date`로 오늘 날짜를 확인해도 됩니다.

- `UTC_hour = (KST_hour - 9 + 24) % 24`, 분은 동일.
- 평일이면 요일 필드 `1-5`.
- 예: KST 18:00 평일 → UTC 09:00 → `0 9 * * 1-5`.
- **주의**: KST 00:00~08:59는 UTC로는 **전날**이 되어 요일이 하루 밀립니다(예: KST 평일 08:00 → UTC 전날 23:00 → 일~목 `0 23 * * 0-4`). 애매하면 사용자에게 확인하세요.
- 서버가 정각(:00/:30)에 소량 지터를 더하므로 정확히 그 분에 안 와도 정상입니다.

## 3단계 — routine 프롬프트 생성

`${CLAUDE_PLUGIN_ROOT}/templates/routine-prompt.md`를 Read하고, placeholder를 치환합니다:

- `{{USER_NAME}}` → user_name
- `{{TEAMS_URL}}` → teams_webhook_url
- `{{SCHEDULE_LABEL}}` → 사람이 읽을 라벨(예: `평일 18:00`)

치환 결과 **전체 문자열**이 routine의 message content가 됩니다. 템플릿 안의 python 스크립트 본문은 **절대 변형하지 마세요**(색상/바/파싱 로직이 검증돼 있음).

## 4단계 — RemoteTrigger로 생성 또는 갱신 (idempotent)

`ToolSearch({query: "select:RemoteTrigger", max_results: 1})`로 도구를 로드한 뒤:

1. `RemoteTrigger({action: "list"})` 실행.
2. 반환된 triggers 중 `name`이 `"usage-teams-notify"`로 시작하는 것을 찾습니다.
3. **있으면** → 그 `id`로 `update` (새로 만들지 않고 시간·URL·내용만 갱신):
   `RemoteTrigger({action: "update", trigger_id: <id>, body: <아래 body>})`
4. **없으면** → `create`:
   `RemoteTrigger({action: "create", body: <아래 body>})`

**body 형식** (생성/갱신 공통):

```json
{
  "name": "usage-teams-notify (<user_name>)",
  "cron_expression": "<2단계에서 계산한 UTC cron>",
  "enabled": true,
  "job_config": { "ccr": {
    "environment_id": "<환경 id>",
    "events": [ { "data": { "message": { "content": "<3단계 치환 결과 전체>", "role": "user" }, "type": "user" } } ],
    "session_context": { "allowed_tools": ["Bash"], "model": "claude-sonnet-4-6" }
  } }
}
```

- **`sources`는 넣지 마세요** — 레포가 불필요하고, 넣으면 GitHub 권한 오류(`github_repo_access_denied`)가 납니다.
- **`environment_id`**: `list` 결과에 있는 아무 기존 트리거의 `job_config.ccr.environment_id`를 재사용하세요. 계정에 트리거가 하나도 없어 얻을 수 없으면, 사용자에게 "claude.ai/code에서 아무 routine이나 1회 만들어 환경을 프로비저닝한 뒤 다시 실행"하도록 안내하거나 `environment_id` 없이 `create`를 시도해 봅니다.

## 5단계 — 설정 저장

`.claude/usage-teams-notify.local.md`에 저장(다음 실행 때 재사용):

```
---
teams_webhook_url: <url>
notify_time: <HH:MM> KST
schedule_days: <평일 등>
user_name: <이름>
trigger_id: <생성/갱신된 id>
cron_expression: <cron>
---
Claude 사용량 → MS Teams 일일 알림 설정. `/usage-teams-notify:setup`으로 갱신, `/usage-teams-notify:status`로 상태 확인·즉시 테스트.
```

## 6단계 — 보고

- 생성인지 갱신인지, `trigger_id`, 그리고 응답의 `next_run_at`(UTC)를 KST로 변환해 **"다음 실행: MM/DD(요일) HH:MM KST"** 로 보고합니다.
- "지금 바로 테스트 발송하려면 `/usage-teams-notify:status`에서 실행하거나 `RemoteTrigger({action:'run', trigger_id:...})` 하시겠어요?" 라고 제안합니다.
