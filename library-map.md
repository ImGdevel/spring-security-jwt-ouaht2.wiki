# 공식 문서와 라이브러리

상위 문서: [Home](Home)

확인: 2026-09-06. 명세·프레임워크·라이브러리·프로젝트 코드를 다른 근거로 취급한다.

공식 절별 요약은 [Spring Security 전용 목차](spring-security-reference)에 정리한다. 이 페이지는 출처와 라이브러리 목록이다.

## 공식 근거

| 근거 | 범위 | 연결 |
| --- | --- | --- |
| [Spring Security 6.5](https://docs.spring.io/spring-security/reference/6.5/index.html) | 인증·인가·보호·OAuth2 | [필터](servlet-filter-chain) |
| [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519.html) | JWT 표현·claim | [JWT](jwt-validation) |
| [RFC 8725](https://www.rfc-editor.org/rfc/rfc8725.html) | JWT 수용 규칙 | [JWT](jwt-validation) |
| [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html) | OAuth 보안 기준 | [OAuth2](oauth2-oidc) |
| [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636.html) | PKCE | [OAuth2](oauth2-oidc) |
| [OIDC Core](https://openid.net/specs/openid-connect-core-1_0.html) | 인증·ID Token | [OIDC](oauth2-oidc) |
| [RFC 7009](https://www.rfc-editor.org/rfc/rfc7009.html) | 토큰 폐기 | [수명](token-lifecycle) |
| [Fetch 표준](https://fetch.spec.whatwg.org/#http-cors-protocol) | CORS·credentials·preflight | [Origin·Site](cors-origin-site) |
| [HTML 표준](https://html.spec.whatwg.org/multipage/browsers.html#origin) | origin 정의 | [Origin·Site](cors-origin-site) |
| [Mozilla 쿠키 문서](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie) | 쿠키 속성·전송 | [쿠키 계약](cookie-transport) |

## 구현 선택지

| 라이브러리·모듈 | 책임 | 상태 |
| --- | --- | --- |
| [JJWT 0.12.6](https://github.com/jwtk/jjwt/tree/0.12.6) | JOSE/JWT 생성·검증 | 저장소 사용, 13개 실습 |
| [Spring OAuth2 Client](https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/login/core.html) | 외부 로그인과 클라이언트 흐름 | 저장소 사용, 연동 미실행 |
| [Spring Resource Server](https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/resource-server/jwt.html) | Bearer 인증·decoder·권한 변환 | [독립 구성 17개 시나리오](filter-chain-labs), 프로젝트 전환 없음 |

Resource Server의 JWT 처리에는 resource-server와 jose 모듈이 필요하다. 기본 scope 권한 매핑과 서비스의 role claim은 같지 않으므로 변환 계약을 확인한다. JJWT를 추가했다고 OAuth2 Login 전체가 구현되는 것도 아니다.

## 심화 근거

| 근거·구현 | 연결 |
| --- | --- |
| [RFC 7517](https://www.rfc-editor.org/rfc/rfc7517.html) · Spring JwtDecoder | [JWKS·키 교체](jwks-key-rotation) |
| [RFC 7662](https://www.rfc-editor.org/rfc/rfc7662.html) · Spring OpaqueTokenIntrospector | [Introspection](token-introspection) |
| [Spring Method Security](https://docs.spring.io/spring-security/reference/6.5/servlet/authorization/method-security.html) · [AOP](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html) | [객체 소유권](method-security-ownership) |
| RFC 7636·9700 · OIDC Core · Spring OAuth2 Client | [요청 결합](oauth-request-binding) |

## 확장 근거

| 근거·구현 | 연결 |
| --- | --- |
| [RFC 10017](https://datatracker.ietf.org/doc/rfc10017/) · Spring OAuth2 Client | [BFF](bff-session-architecture) |
| OIDC Claim Stability · RP-Initiated Logout | [계정 연결](oauth-account-linking), [종료 범위](logout-revocation) |
| Spring Concurrency · Multitenancy | [비동기 컨텍스트](security-context-async), [issuer 격리](multi-issuer-tenancy) |

## 버전 구분

프로젝트는 Boot 3.5.9, Java 21, JJWT 0.12.6을 선언한다. Spring 6.5 문서 경로는 확인 시 패치 버전이 바뀔 수 있어 프로젝트의 resolved 버전과 동일하다고 단정하지 않는다.

실습은 JJWT 0.12.6과 Jackson 2.19.4를 별도 고정했다. 프로젝트 전체 BOM이나 배포 권장 버전을 정한 것이 아니다. [실습 환경](jwt-validation-labs), [프로젝트 스냅샷](project-map).

필터 실습은 Boot 3.5.9 BOM을 사용하고 resolved 결과로 Security 6.5.7, Framework 6.2.15를 확인했다. 전체 빌드 파일은 [요청 실습](filter-chain-labs)에 수록했다.

## 연구와 기술 사례

| 근거 | 읽을 문제 | 연결 |
| --- | --- | --- |
| [Zanzibar 논문](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/) · [Authzed 기술 글](https://authzed.com/blog/new-enemies) | 권한과 데이터의 인과 순서 | [권한 신선도](permission-freshness) |
| [Stripe 멱등성 글](https://stripe.com/blog/idempotency) | 완료 여부 불확실·중복 요청 | [Refresh 응답](refresh-response-ordering) |
| [OWASP Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) | 감사 증거와 민감 정보 | [감사](security-audit-investigation) |
| [OWASP 인가 테스트](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Testing_Automation_Cheat_Sheet.html) | 사용자·자원·동작 행렬 | [정책 배포](authorization-policy-rollout) |

사례를 참고해 만든 정책은 [서비스 설계](service-security-design-index)에 자체 설계로 표시한다. 해당 제품 도입이나 성능 재현을 뜻하지 않는다.
