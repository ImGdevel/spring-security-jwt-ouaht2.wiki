# Spring Security 공식 문서 정리

상위 문서: [Home](Home) · 공식 원문: [Spring Security Reference 6.5](https://docs.spring.io/spring-security/reference/6.5/index.html)

## 범위와 버전

이 영역은 Spring Security 공식 문서의 구성 요소·기본 동작·설정 책임을 정리한다. 서비스 정책 사례는 [별도 목차](service-security-design-index)에 있다. 기존 Wiki는 필터·JWT·CSRF 관련 내용이 흩어져 있었으며, 아래에서 원문 절과 실제 작성 페이지를 연결한다.

2026-09-06 조회한 6.5 문서는 6.5.11로 표시된다. 프로젝트의 Boot 선언은 3.5.9, 기존 독립 실습의 resolved Security는 6.5.7이다. 6.5 계열 문서 URL은 패치 버전 고정 링크가 아니며 최신 주요 버전 전체를 다루는 것도 아니다.

## 공식 절과 Wiki 대응

| 공식 문서 영역 | 정리 문서 | 현재 범위 |
| --- | --- | --- |
| Servlet Architecture | [필터 체인](servlet-filter-chain), [인증 구성 요소](spring-authentication-core) | 체인 선택·인증 위임 |
| Authentication Architecture | [인증 구성 요소](spring-authentication-core) | Authentication·Manager·Provider |
| Username/Password·Password Storage | [비밀번호 인증](spring-password-authentication) | UserDetails·DAO·encoder |
| Persisting Authentication·Session Management | [컨텍스트·세션](spring-context-session) | 명시적 저장·세션 정책·전략 |
| Authorize HttpServletRequests | [HTTP 인가](spring-request-authorization) | AuthorizationFilter·규칙·예외·dispatch |
| Method Security | [메서드 인가](method-security-ownership) | Pre/Post·표현식·프록시, 일부 요약 |
| Exploit Protection | [CSRF·CORS·헤더](spring-exploit-protection) | 주요 보호 기능·기본 헤더 |
| OAuth2 Login | [OAuth2/OIDC](oauth2-oidc), [요청 결합](oauth-request-binding) | 개념·PKCE, DSL 전체 요약 아님 |
| OAuth2 Client | [BFF와 Client 책임](bff-session-architecture) | AuthorizedClient 개요, 일부 요약 |
| Resource Server JWT | [JWT](jwt-validation), [JWKS 구성](jwks-key-rotation) | 검증·키 출처·교체 |
| Resource Server Opaque Token | [Introspection](token-introspection) | 활성 상태·권한 변환 |
| Resource Server Multitenancy | [다중 issuer](multi-issuer-tenancy) | 신뢰 목록·격리 |
| Logout·OIDC Logout | [로그아웃](logout-revocation) | 로컬·공급자·폐기 구분 |
| Concurrency | [컨텍스트 전파](security-context-async) | executor 전파·정리 |
| Testing | [실습 목록](security-labs) | 실행한 경계별 코드·결과 |

“일부 요약”은 공식 절의 모든 API와 확장 지점을 다뤘다는 뜻이 아니다. 각 문서 첫 부분에 원문 링크를 둔다.

## 아직 정리하지 않은 범위

| 영역 | 빠진 상세 내용 |
| --- | --- |
| 로그인 메커니즘 | Form Login·HTTP Basic 개별 필터·성공/실패 처리 DSL |
| OAuth2 Client | AuthorizedClientManager·Provider·저장소 전체 수명 주기 |
| 기타 인증 | Remember-me·Anonymous·Pre-auth·X.509·LDAP·SAML2 |
| 심화 세션 | 동시 세션 등록·이벤트·커스텀 전략별 구성 |
| Reactive | SecurityWebFilterChain·Reactor Context·WebFlux 테스트 |
| 기타 보호·통합 | Firewall·WebSocket·관찰성·이벤트의 개별 구성 |

위 항목은 링크만으로 작성 완료 처리하지 않는다. Servlet 설명을 Reactive 구성에 그대로 적용하지 않는다.

## 읽는 연결

[인증 구성](spring-authentication-core) → [비밀번호 인증](spring-password-authentication) → [context 저장](spring-context-session) → [HTTP 인가](spring-request-authorization) → [보호 기능](spring-exploit-protection) 순서로 요청 수명 주기를 연결한다. 토큰 방식은 이후 [OAuth 목차](oauth-login-index)와 [토큰 운영](token-operations-index)에서 확장한다.
