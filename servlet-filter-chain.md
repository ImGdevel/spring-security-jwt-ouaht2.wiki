# Servlet 필터 체인

상위 문서: [인증과 프로토콜](security-fundamentals-index)

## 요청 경로

FilterChainProxy로 들어온 요청은 일치하는 SecurityFilterChain을 선택한다. 여러 체인 중 우선순위상 처음 일치하는 체인이 적용된다. 체인 선택과 그 안의 URL 인가 규칙은 역할이 다르다. [공식 아키텍처](https://docs.spring.io/spring-security/reference/6.5/servlet/architecture.html).

| 구분 | 역할 | 관찰 |
| --- | --- | --- |
| securityMatcher | 체인 선택 범위 | 선택된 체인 |
| requestMatchers | 체인 안의 인가 조건 | 먼저 맞는 규칙 |
| 인증 필터 | 자격 검증·인증 정보 설정 | 토큰 없음·실패·성공 |
| 인가 처리 | 동작 허용 | 권한·자원 규칙 |
| 예외 처리 | 진입점·접근 거절 응답 | 상태·헤더·body |

아무 체인에도 맞지 않는 경로는 Spring Security 보호가 적용되지 않을 수 있다. 공개 경로 명시와 체인 밖으로 빠지는 것을 구분한다. [다중 체인 구성](https://docs.spring.io/spring-security/reference/6.5/servlet/configuration/java.html).

## 커스텀 필터와 표준 경로

직접 구현하면 Bearer 추출·파싱 오류·context·권한 변환·실패 응답을 연결해야 한다. Resource Server는 decoder와 인증 변환기를 연결하는 표준 경로를 제공한다. [라이브러리 역할](library-map).

프로젝트 JwtAuthenticationFilter는 헤더를 읽고 provider의 여러 메서드로 검증·claim 추출을 수행한다. 예외를 로깅한 뒤 체인을 계속 진행한다. 최종 응답은 이후 인가와 핸들러까지 실행해야 확인된다. [코드 연결](project-map).

## 검증 설계

공개·보호·존재하지 않는 경로, 잘못된 서명, refresh의 access 사용, 권한 부족을 나눠 검사한다. principal을 직접 주입한 테스트는 토큰 검증을 우회할 수 있으므로 실제 서명 토큰 검사와 구분한다.

[필터 체인 요청 실습](filter-chain-labs)에서 표준 Resource Server의 17개 시나리오를 실행했다. permitAll 경로의 잘못된 Bearer는 401, scope 부족은 403, 인증 후 없는 경로는 404를 확인했다. 별도 공개 체인에서는 decoder가 호출되지 않았다. 대상 프로젝트의 커스텀 필터는 이 실습에 포함하지 않았다. [JJWT 실습](jwt-validation-labs)은 별도의 라이브러리 검사다.

확장: [인증과 인가](authentication-authorization), [브라우저 보안](browser-security).

Spring 공식 문서 정리: [핵심 동작과 구성](spring-request-authorization).
