# 로그아웃·토큰 폐기·공급자 세션

상위 문서: [토큰 운영](token-operations-index)

확인: 2026-09-06. 공식 근거와 학습용 설계를 구분한다. 이 페이지의 통합 시나리오는 미실행이다.

## 제거할 상태

| 대상 | 동작 | 자동으로 해결되지 않는 상태 |
| --- | --- | --- |
| 브라우저 쿠키 | 발급 범위와 맞춰 삭제 | 이미 복사한 토큰 |
| 애플리케이션 세션 | 세션·SecurityContext 정리 | 공급자 SSO 세션 |
| 서비스 refresh 계열 | 서버 갱신 권한 폐기 | access 잔여 수명 |
| OAuth 토큰 | 발급 서버 폐기 요청 | 모든 서비스 캐시의 즉시 갱신 |
| OIDC 공급자 세션 | 지원하는 로그아웃 프로토콜 | 다른 앱 세션의 처리 보장 |

Spring LogoutHandler와 LogoutSuccessHandler는 상태 정리와 후속 응답을 나누는 구현 지점이다. 커스텀 컨트롤러에서 성공 응답만 보내는 것과 기본 정리 경로를 수행하는 것은 다르다. [Spring Logout](https://docs.spring.io/spring-security/reference/6.5/servlet/authentication/logout.html).

## OAuth 폐기

RFC 7009는 폐기 엔드포인트의 요청과 응답을 정의한다. 유효하지 않은 토큰의 폐기 요청에도 성공 응답을 사용할 수 있으므로 HTTP 성공만으로 특정 토큰이 이전에 활성 상태였다고 추론하지 않는다. 관련 access·refresh 처리 범위는 서버 정책과 명세를 함께 확인한다. [RFC 7009 §2](https://www.rfc-editor.org/rfc/rfc7009.html#section-2).

서비스가 자체 발급한 JWT와 공급자의 토큰은 폐기 책임자가 다르다. 자체 refresh 저장소를 지웠다는 사실로 공급자 토큰까지 폐기했다고 기록하지 않는다.

## OIDC 공급자 로그아웃

RP-Initiated Logout은 클라이언트가 공급자 로그아웃을 요청하는 프로토콜이다. post_logout_redirect_uri는 허용된 반환 위치와 결합해야 한다. 요청 전송, 공급자 처리, 로컬 상태 정리를 나누어 관찰한다. [OIDC RP-Initiated Logout](https://openid.net/specs/openid-connect-rpinitiated-1_0.html).

Spring Servlet의 OidcClientInitiatedLogoutSuccessHandler가 해당 연동 지점이다. 공급자 메타데이터·로그아웃 지원과 등록값을 확인해야 하며 일반 OAuth 공급자 모두에 동일하게 적용하지 않는다. [Spring OIDC Logout](https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/login/logout.html).

## 부분 실패 설계

다음은 애플리케이션 설계다. 로컬 로그아웃은 완료했지만 공급자 폐기 호출이 실패할 수 있다. 외부 호출 실패를 기록하고 재시도 정책을 정하되, 사용자에게 모든 장치·공급자에서 종료되었다고 표시하지 않는다. 갱신과 로그아웃이 경합할 때 폐기한 family가 다시 활성화되지 않도록 상태 전이 조건을 정한다.

| 실험 | 확인 |
| --- | --- |
| 로그아웃 뒤 기존 세션 요청 | 인증 상태 소멸 |
| 복사한 access로 재호출 | 즉시 차단 또는 잔여 수명 계약 |
| 기존 refresh 재사용 | 후속 세대 발급 거절 |
| 공급자 폐기 timeout | 로컬 결과·재시도·사용자 표시 |
| 두 인스턴스 동시 갱신·로그아웃 | 폐기 이후 family 부활 없음 |
| 조작된 로그아웃 반환 URL | 등록되지 않은 외부 이동 거절 |

연결: [Refresh 원자성](refresh-rotation-atomicity), [Introspection](token-introspection), [쿠키 삭제 범위](cookie-transport), [BFF](bff-session-architecture).

서비스 설계 심화: [감사와 사고 재구성](security-audit-investigation).
