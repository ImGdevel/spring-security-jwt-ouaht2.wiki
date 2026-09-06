# Refresh와 로그아웃

상위 문서: [토큰 운영](token-operations-index)

## 상태 전이

Access 수명, Refresh 갱신 권한, 서버 폐기 기록을 따로 모델링한다. 쿠키 삭제와 발급된 토큰 전체 무효화는 같은 동작이 아니다.

| 동작 | 바뀌는 상태 | 실패 질문 |
| --- | --- | --- |
| 로그인 | 신규 토큰·세션 계열 | 발급과 응답 사이 실패 |
| 재발급 | access 갱신, 정책에 따라 refresh 교체 | 이전 refresh 재사용 |
| 로그아웃 | 쿠키 제거·서버 폐기 | 복사된 access의 잔여 수명 |
| 계정 정지 | 사용자 상태·권한 | 로컬 JWT 검증에 반영되는 시점 |
| 키 교체 | 발급·검증 키 집합 | 이전 토큰 허용 종료 |

OAuth 토큰 폐기는 인가 서버의 별도 동작이며 관련 토큰 처리 정책도 정해야 한다. [RFC 7009](https://www.rfc-editor.org/rfc/rfc7009.html).

## 심화 문서

- [Refresh Rotation과 원자적 갱신](refresh-rotation-atomicity): 상태 모델·응답 손실·재사용.
- [로그아웃과 폐기](logout-revocation): 세션·토큰·공급자 종료.

## Rotation과 동시성

교체 설계의 “기존 토큰 확인 → 사용 완료 처리 → 새 토큰 발급”에는 경쟁 조건이 생긴다. 동일 refresh 동시 요청의 성공 개수와 재사용 후 정책을 정한다. 재사용 탐지는 정상 요청 재시도와도 만날 수 있다.

OAuth refresh 보호 지침은 sender-constrained token과 rotation 등을 다룬다. [RFC 9700 §4.14](https://www.rfc-editor.org/rfc/rfc9700.html#section-4.14). 사용자 정의 JWT refresh에 적용하려면 token family·저장 상태·원자성을 구체화해야 한다.

## 실증 설계

| 입력 | 확인할 불변 조건 |
| --- | --- |
| 동일 refresh 동시 요청 | 정책상 성공 개수 |
| 갱신 후 이전 refresh 재사용 | 거절과 계열 처리 |
| 갱신 후 응답 손실 | 재시도 경험과 상태 |
| Redis 중단 | 허용/거절 정책과 복구 |
| 로그아웃 후 access 호출 | 즉시 폐기 또는 만료까지 허용 계약 |

이번에는 미실행이다. 현재 구현의 rotation·원자성·폐기는 [프로젝트 연결](project-map)의 서비스와 저장소를 추적하고 테스트로 확정한다.

확장: [JWT](jwt-validation), [브라우저](browser-security), [그래프](study-map).
