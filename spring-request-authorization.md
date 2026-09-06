# HTTP 요청 인가와 예외 처리

상위 문서: [Spring Security 공식 문서 정리](spring-security-reference)

기준: Spring Security 6.5 Servlet Reference, 확인 2026-09-06. 조회한 문서 표시는 6.5.11이며 기존 독립 실습의 6.5.7과 구분한다. 아래 요약의 신규 통합 테스트는 실행하지 않았다.

## 공식 원문

- [Authorize HttpServletRequests](https://docs.spring.io/spring-security/reference/6.5/servlet/authorization/authorize-http-requests.html): AuthorizationFilter·규칙 순서·dispatch.
- [Servlet Architecture](https://docs.spring.io/spring-security/reference/6.5/servlet/architecture.html): ExceptionTranslationFilter의 처리 경계.

## 인가 흐름

AuthorizationFilter는 Authentication을 공급하는 Supplier와 요청을 AuthorizationManager에 전달한다. authorizeHttpRequests에 나열한 패턴·규칙 중 처음 일치하는 규칙을 적용한다. 범용 규칙을 먼저 두면 뒤의 구체적 규칙에 도달하지 않을 수 있다.

securityMatcher는 어떤 SecurityFilterChain을 선택할지, requestMatchers는 선택된 체인 안에서 어떤 인가 규칙을 적용할지 정한다. 체인 밖으로 빠진 경로를 anyRequest 규칙이 다시 보호해 주는 것은 아니다.

| 규칙 | 의미 | 별도 검사 |
| --- | --- | --- |
| permitAll | 해당 인가를 허용 | 앞선 인증·CSRF 처리 |
| authenticated | 인증 상태 요구 | 객체 소유권 |
| hasAuthority | 지정 authority 요구 | claim 변환 규칙 |
| hasRole | 기본 ROLE_ 접두 규칙 사용 | scope와 혼용 여부 |
| denyAll | 해당 인가 거절 | 어떤 체인에 속하는가 |

## PermitAll과 필터 제외

정적 자원을 permitAll로 두면 보안 체인 내 헤더 처리 등을 유지할 수 있다. ignoring으로 체인을 제외하는 것과 다르다. permitAll 경로에 잘못된 Bearer를 보냈을 때 인증 필터가 먼저 실패할 수 있다는 반례는 [기존 실습](filter-chain-labs)에서 확인했다.

## 예외의 처리 위치

| 상황 | 처리 지점 | 응답 의미 |
| --- | --- | --- |
| 인증 필요 | AuthenticationEntryPoint | challenge·로그인 이동 등 |
| 인증된 주체의 권한 부족 | AccessDeniedHandler | 접근 거절 응답 |
| 로그인 시도 실패 | AuthenticationFailureHandler | 해당 인증 메커니즘의 실패 |
| CSRF 거절 | CSRF의 거절 처리 | 인가 부족과 같은 403일 수 있음 |

ExceptionTranslationFilter는 자신이 감싼 아래쪽 체인에서 발생한 인증·접근 거절 예외를 처리한다. 그보다 앞에서 커스텀 필터가 던진 모든 예외까지 자동으로 잡는다고 가정하지 않는다. 인증 필터가 자기 실패 경로를 처리하는 방식도 따로 확인한다.

## Dispatch와 오류 경로

인가 대상은 최초 REQUEST뿐 아니라 FORWARD·ERROR 같은 dispatch에도 걸릴 수 있다. 정상 컨트롤러 요청 뒤 오류 처리 경로에서 추가 거절이 나오는지 확인한다. 공식 예제의 dispatch 허용을 복사하기 전에 앱의 오류·뷰 경로를 확인한다.

## 검증 연결

기존 [17개 요청 실습](filter-chain-labs)은 체인·scope·JWT·401/403/404를 검사했다. ERROR/FORWARD dispatch, 커스텀 JSON 실패 처리기, 모든 메서드별 matcher 조합까지 실행하지 않았다. 객체 인가는 [메서드 인가](method-security-ownership)와 [데이터 범위](object-authorization-data)에서 이어진다.
