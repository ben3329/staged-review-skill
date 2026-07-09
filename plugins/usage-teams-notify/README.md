# usage-teams-notify

Claude Code 구독 사용량(**5시간 세션** · **7일 주간** 한도)을 매일 지정 시각에 **MS Teams**로 자동 알림하는 플러그인입니다.

claude.ai **클라우드 routine**(RemoteTrigger)으로 동작하므로 **로컬 세션·PC가 꺼져 있어도** 정시에 발동합니다. "퇴근 시간에 오늘 사용량 리포트" 같은 용도.

## 무엇을 보내나

예쁜 AdaptiveCard로:

- 🕐 **5시간 한도** — 사용률 % + 프로그레스바 + 리셋 시각(KST)
- 📅 **7일 한도 (주간)** — 사용률 % + 프로그레스바 + 리셋 시각(KST)
- 색상: 초록(<50%) / 노랑(50~79%) / 빨강(≥80%), 7일 ≥80%면 경고 배너

## 어떻게 동작하나 (핵심 트릭)

클라우드 routine 안에서는 `/usage` 슬래시 명령을 쓸 수 없습니다 — 워커 OAuth 토큰에 `user:profile` 스코프가 없어 `/api/oauth/usage` 호출이 막혀 있기 때문입니다.

대신 **haiku로 `max_tokens=1` 최소 API 호출을 1회** 보내고, 그 응답의 **rate-limit 응답 헤더**에서 사용량을 읽습니다:

| 헤더 | 의미 |
|---|---|
| `anthropic-ratelimit-unified-5h-utilization` | 5시간 창 소진율 (0~1) |
| `anthropic-ratelimit-unified-7d-utilization` | 7일 창 소진율 (0~1) |
| `anthropic-ratelimit-unified-5h-reset` / `-7d-reset` | 창 리셋 UNIX 타임스탬프 |

> ⚠️ 이 `anthropic-ratelimit-unified-*` 헤더는 **공식 문서에 없는 내부 헤더**입니다(커뮤니티 리버스엔지니어링 + `/usage`와의 교차검증으로 확인). Anthropic이 예고 없이 바꿀 수 있습니다. 헤더를 못 읽으면 routine은 조용히 끝내지 않고 **에러 카드**를 전송합니다.
>
> ℹ️ **Weekly Fable** 개별 한도는 이 헤더에 없어 알림에 포함되지 않습니다(통합 5시간·7일 전체 모델만 제공).

## 설치

이 마켓플레이스(`ben3329-plugins`)에서 `usage-teams-notify`를 설치합니다.

## 사용법

### 1. MS Teams Workflow 준비
Teams에서 **Workflows(Power Automate)**의 "**Post to a channel when a webhook request is received**" 템플릿으로 흐름을 만들고 webhook URL을 복사합니다. (이 템플릿은 `message`+`attachments`로 감싼 AdaptiveCard를 받습니다.)

### 2. 설정
```
/usage-teams-notify:setup
```
Teams webhook URL · 알림 시각(KST) · 표시 이름을 입력하면, 클라우드 routine을 **생성하거나(이미 있으면) 갱신**합니다. 인자로 바로 줄 수도 있습니다:
```
/usage-teams-notify:setup url=https://... time=18:00 name=지원혁
```

### 3. 상태 확인 / 즉시 테스트
```
/usage-teams-notify:status        # 스케줄·다음 실행 확인
/usage-teams-notify:status test   # 지금 즉시 1회 테스트 발송
```

## 명령

| 명령 | 설명 |
|---|---|
| `/usage-teams-notify:setup` | routine 생성/갱신 (idempotent — 기존 있으면 시간·URL만 갱신) |
| `/usage-teams-notify:status [test]` | 상태 확인, `test` 시 즉시 발송 |

## 설정 파일

`.claude/usage-teams-notify.local.md`에 webhook URL·시각·이름·트리거 ID가 저장되어 다음 `setup`/`status`에서 재사용됩니다. (개인 URL이 담기므로 커밋에 주의하세요.)

## 스케줄 참고

- routine의 `cron_expression`은 **UTC** 기준입니다. `setup`이 KST→UTC 변환을 처리합니다(예: 평일 KST 18:00 → `0 9 * * 1-5`).
- 서버가 정각에 소량 지터(수 분)를 더하므로 정확한 분에 안 와도 정상입니다.

## 알려진 한계

- **인증 비결정성**: routine이 매 실행 시 클라우드 인증으로 haiku 호출을 하는데, 드물게 일시적으로 401이 나 에러 카드가 뜰 수 있습니다("재시도해 200" 지시로 완화). 실패해도 graceful합니다.
- **내부 헤더 의존**: 위 참고 — 공식 API가 아니라 변경될 수 있습니다.
- **Fable 개별 한도 미포함**.
