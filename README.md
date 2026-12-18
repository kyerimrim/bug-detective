# bug-detective

코드 오류의 근본 원인을 분석하고 해결 방법을 제안하는 디버깅 전문가 에이전트입니다.
실행 오류, 예외, 예상과 다른 동작, 테스트 실패가 생겼을 때 호출합니다.
코드를 직접 수정하지 않고 원인과 해결 방법을 설명합니다.

## 설치

Claude Code에서 마켓플레이스를 추가한 뒤 플러그인을 설치합니다.

```
/plugin marketplace add kyerimrim/bug-detective
/plugin install bug-detective@bug-detective
```

설치 후 `/agents`에 `bug-detective`가 보이면 성공입니다.

## 사용

오류가 났을 때 에이전트를 직접 지정해서 부릅니다.

```
bug-detective 에이전트로 이 에러 분석해줘: <에러 메시지>
```

## 응답 형식

① 오류 요약 ② 발생 위치 ③ 발생 원인 ④ 해결 방법 ⑤ 수정 코드 예시 ⑥ 재발 방지 방법

## 권한

`Read`, `Grep`, `Glob`만 사용합니다. 파일을 수정하거나 명령을 실행하지 않습니다.

## 구조

```
.claude-plugin/plugin.json        플러그인 정보
.claude-plugin/marketplace.json   마켓플레이스 정보
agents/bug-detective.md           에이전트 정의
```

## 라이선스

MIT
