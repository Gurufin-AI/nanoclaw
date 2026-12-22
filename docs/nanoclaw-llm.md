# `nanoclaw-llm` 운영 및 장애 대응 가이드

## 개요

`nanoclaw-llm`은 NanoClaw(Alice)의 LLM 백엔드를 **OpenRouter**와 **로컬 llama.cpp 서버** 사이에서 전환하고 현재 상태를 점검하는 로컬 운영 스크립트다.

- 설치 경로: `~/.local/bin/nanoclaw-llm` (호스트 로컬 도구, Git 추적 대상 아님)
- 대상 서비스: `nanoclaw.service` (systemd user unit)

## 주요 명령어

```bash
# 현재 백엔드, ANTHROPIC_BASE_URL, Alice DB 모델, 서비스/OneCLI 상태 확인
nanoclaw-llm status

# OpenRouter로 전환 (기본 모델 또는 지정 모델)
nanoclaw-llm openrouter
nanoclaw-llm openrouter google/gemini-3.8-flash

# 로컬 llama.cpp 서버로 전환 (/v1/models 자동 감지, 실패 시 fallback 모델 사용)
nanoclaw-llm local
nanoclaw-llm local <model> --url http://<host>:<port>
```

## 전환 동작 순서

`openrouter` / `local` 실행 시 스크립트는 다음 순서로 동작한다.

1. (`openrouter`일 때) OneCLI 컨테이너 실행 여부 및 Alice 에이전트의 `openrouter.ai` 시크릿 grant 확인
2. `./bin/ncl groups config update`로 Alice의 DB 모델 변경
3. `./bin/ncl groups restart`로 기존 Alice 컨테이너 정리 (오래된 컨테이너 재채택 방지)
4. `.env`의 `ANTHROPIC_BASE_URL` 갱신
5. `systemctl --user restart nanoclaw.service` 실행
6. 최대 20초 동안 `data/ncl.sock` 응답 대기 후 `status` 출력

## 자동 장애 진단 기능

다음 상황에서 NanoClaw 호스트가 응답하지 않으면 `nanoclaw-llm`이 `diagnose_startup_failure()`를 자동 실행한다.

- `nanoclaw-llm status`에서 호스트가 미기동(`unreachable — host not running`)일 때
- 전환 중 `./bin/ncl groups config update`가 호스트에 연결하지 못할 때
- `systemctl --user restart nanoclaw.service` 이후 20초 내 `data/ncl.sock`이 열리지 않을 때

진단 항목:
- 현재 Git `HEAD` 커밋/트리 및 `package.json` 버전과 `data/upgrade-state.json` 일치 여부
- `data/circuit-breaker.json` 존재 여부 및 연속 실패 횟수(`attempt`)

업그레이드 트립와이어 불일치가 감지되면 현재 `HEAD`와 기록된 커밋을 함께 출력하고 복구 명령을 안내한다. 마커는 일치하지만 서킷 브레이커 백오프(`attempt >= 3`)가 걸린 경우에는 로그 확인 및 백오프 해제 명령을 안내한다.

## 로컬 커밋 시 주의사항 (업그레이드 트립와이어)

NanoClaw는 기동 시 현재 체크아웃의 **버전·Git 커밋·트리 해시**를 `data/upgrade-state.json`과 비교한다. 자세한 메커니즘은 [upgrade-recovery.md](upgrade-recovery.md)를 참고한다.

- **문서 수정만 포함한 커밋이라도** `my-development`에 새 커밋이 생기면 `HEAD` 커밋/트리 해시가 달라진다.
- `data/upgrade-state.json`을 갱신하지 않은 상태에서 `nanoclaw.service`가 재시작되면(예: `nanoclaw-llm` 전환 실행) 업그레이드 트립와이어가 기동을 차단한다.
- 재시작이 반복되면 `data/circuit-breaker.json` 백오프(최대 15분)가 누적되어 `data/ncl.sock`이 열리지 않는다.

### 로컬 커밋 후 권장 절차

의도한 로컬 커밋을 추가한 뒤에는 서비스 재시작 전에 마커를 함께 갱신한다.

```bash
cd /home/kaswan/nanoclaw
pnpm run build                           # 코드 변경이 있을 때
pnpm exec tsx scripts/upgrade-state.ts set
```

이미 트립와이어에 걸려 백오프 상태에 들어갔다면 아래 순서로 복구한다.

```bash
cd /home/kaswan/nanoclaw
pnpm run build
pnpm exec tsx scripts/upgrade-state.ts set
rm -f data/circuit-breaker.json
systemctl --user restart nanoclaw.service
nanoclaw-llm status
```
