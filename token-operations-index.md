# 토큰 검증과 운영 목차

상위 문서: [인증과 프로토콜](security-fundamentals-index)

| 문서 | 범위 |
| --- | --- |
| [JWT 검증 계약](jwt-validation) | claim·수용 정책 |
| [JWK와 검증 구성](jwks-key-rotation) | 키 표현·신뢰 출처 |
| [JWKS 캐시와 장애](jwks-cache-operations) | 교체·계층·실패 측정 |
| [Introspection](token-introspection) | 활성 상태·폐기 지연 |
| [Refresh와 로그아웃 개요](token-lifecycle) | 수명·상태 |
| [Refresh 원자성](refresh-rotation-atomicity) | 계열·재사용·응답 손실 |
| [로그아웃과 폐기](logout-revocation) | 상태별 제거·부분 실패 |
| [다중 Issuer](multi-issuer-tenancy) | 신뢰 목록·tenant 격리 |

심화 문서는 공식 근거·설계 단계다. 실행 완료 항목과 미검증 경계는 [실습 목록](security-labs)에서 구분한다. 인접 영역: [OAuth 로그인](oauth-login-index), [토큰 운영](token-operations-index), [인가 실행](authorization-execution-index), [브라우저 보안](browser-security).
