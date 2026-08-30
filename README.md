# OpenCode Game Meta — Standalone

Standalone evidence-driven primary agent for OpenCode that designs, builds, tests, and improves games without external skills, templates, commands, or plugins.

필수 설치 파일은 `game-meta.md` 하나뿐입니다. `AGENTS.md`는 선택 사항이며 게임 전용이 아닌 범용 언어·실행 규칙입니다.

## 권장 설정

장시간 자율 개발과 안정성의 균형을 위해 기본값은 다음과 같습니다.

```yaml
temperature: 0.5
steps: 1000
```

## game-meta.md 설치

### Windows

```text
%USERPROFILE%\.config\opencode\agents\game-meta.md
```

### macOS / Linux

```text
~/.config/opencode/agents/game-meta.md
```

특정 프로젝트에만 적용하려면:

```text
<게임 프로젝트>/.opencode/agents/game-meta.md
```

OpenCode를 다시 열고 `Tab`으로 `game-meta` primary agent를 선택한 뒤 평소 언어로 요청하면 됩니다. 이후 수정도 같은 대화에서 계속 지시하면 됩니다.

예:

```text
Three.js로 마우스 조준형 뱀서라이크를 만들어. 먼저 실제로 플레이 가능한 전투 루프부터 완성해.
```

스택을 명시하면 해당 엔진/프레임워크/라이브러리를 요구사항으로 취급합니다. 스택을 지정하지 않으면 에이전트가 게임, 플랫폼, 렌더링, 물리, 검증 요구에 맞춰 자율적으로 선택합니다.

## AGENTS.md — 선택 사항

루트의 `AGENTS.md`는 게임 전용이 아니라 모든 작업에 적용 가능한 범용 언어·실행·안전 정책입니다.

전역 공통 규칙으로 사용하려면:

```text
~/.config/opencode/AGENTS.md
```

이미 프로젝트에 `AGENTS.md`가 있다면 새 파일을 하나 더 만들기보다 필요한 규칙만 기존 파일에 병합하는 것을 권장합니다.

`game-meta.md`는 `AGENTS.md` 없이도 독립적으로 동작합니다.

## game-meta가 자동으로 하는 일

- 게임에 필요한 개발 루프와 현재 병목을 동적으로 판단
- 필요한 최소 상태 파일을 직접 생성
- 첫 runnable과 vertical slice를 부모 에이전트가 직접 구현
- 필요할 때만 OpenCode 내장 subagent에 작업 위임
- 테스트 도구가 부족하면 최소 검증 자동화를 직접 생성
- 실제 실행, 입력, 오류, 상태 변화, 스크린샷을 기반으로 검증
- 진행이 막히면 진단과 개발 루프를 수정
- 충분한 증거가 없으면 완료를 날조하지 않고 부분 완료로 보고

## 설계 원칙

- Evidence over self-report
- Runnable vertical slice before broad polish
- One highest-impact bottleneck per verified cycle
- User-specified stack is a requirement, not a suggestion
- No engine or framework is categorically banned
- Missing local tooling does not justify silently changing the requested production stack
- Intentionally input-free games are supported, but broken controls cannot be reclassified as input-free
- Requirements are never weakened merely to obtain a pass

## Files

- `game-meta.md` — 필수 standalone OpenCode primary agent
- `AGENTS.md` — 선택 범용 언어·실행·안전 정책
- `README.md` — 설치 및 사용 설명
