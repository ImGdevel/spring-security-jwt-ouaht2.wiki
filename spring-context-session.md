# SecurityContext 저장과 세션 관리

상위 문서: [Spring Security 공식 문서 정리](spring-security-reference)

기준: Spring Security 6.5 Servlet Reference, 확인 2026-09-06. 조회한 문서 표시는 6.5.11이며 기존 독립 실습의 6.5.7과 구분한다. 아래 요약의 신규 통합 테스트는 실행하지 않았다.

## 공식 원문

- [Persisting Authentication](https://docs.spring.io/spring-security/reference/6.5/servlet/authentication/persistence.html): 저장소·로드·명시적 저장.
- [Authentication Persistence and Session Management](https://docs.spring.io/spring-security/reference/6.5/servlet/authentication/session-management.html): 세션 생성·고정 공격 방어·동시 세션.

## 현재 요청과 다음 요청

SecurityContextHolder에 인증 결과를 넣는 것은 현재 실행에 인증을 제공하는 동작이다. 다음 요청에서도 복원하려면 적절한 SecurityContextRepository에 저장해야 한다. SecurityContextHolderFilter는 읽기와 context 설정을 담당하며 변경을 자동 저장하는 필터로 취급하지 않는다.

| 저장소 | 범위 | 사용 의미 |
| --- | --- | --- |
| RequestAttributeSecurityContextRepository | 같은 요청의 dispatch 사이 | 오류 dispatch 등에서 인증 유지 |
| HttpSessionSecurityContextRepository | HTTP 세션 | 다음 요청에 인증 복원 |
| DelegatingSecurityContextRepository | 여러 저장소 위임 | 요청 속성·세션 조합 |
| NullSecurityContextRepository | 저장하지 않음 | 매 요청 자격 재검증 경로 |

6.x 기본 구성을 설명하는 공식 문서는 RequestAttribute와 HttpSession 저장소의 위임 조합을 다룬다. 실제 애플리케이션이 이를 바꾸었는지는 설정에서 확인한다. 커스텀 로그인에서 holder만 변경하고 다음 요청이 익명이라면 명시적 saveContext와 사용한 저장소를 먼저 확인한다.

## 세션 생성 정책

| 정책 | Spring Security의 의미 |
| --- | --- |
| ALWAYS | 항상 세션 생성 |
| IF_REQUIRED | 필요한 경우 생성 |
| NEVER | 새 세션은 만들지 않지만 기존 세션 사용 가능 |
| STATELESS | 인증 context를 얻기 위해 세션을 만들거나 사용하지 않음 |

STATELESS는 다른 애플리케이션 코드까지 HttpSession 생성이 불가능해진다는 뜻이 아니다. 쿠키가 없거나 CSRF가 불필요하다는 의미도 아니다. RequestCache가 원 요청을 보관하는 경로와 인증 저장소를 구분해 확인한다.

## 로그인 수명 주기

SessionAuthenticationStrategy는 로그인에 따른 세션 처리의 확장 지점이다. 세션 고정 공격 방어는 로그인 전후 세션 식별을 다루고, 동시 세션 제어는 사용자별 활성 세션 수를 다룬다. JWT refresh family의 개수 제한과 같은 기능으로 간주하지 않는다.

커스텀 인증 경로에서는 context 저장만 추가했다고 세션 전략까지 실행되는지 단정하지 않는다. 사용하는 필터가 전략을 호출하는지, 직접 인증하는 코드가 어떤 처리를 생략하는지 대조한다.

## 재현할 반례

| 입력 | 관찰 |
| --- | --- |
| holder만 설정 후 새 요청 | 인증 복원 여부 |
| 저장 후 새 요청 | 같은 저장소·세션을 통한 복원 |
| 로그인 후 오류 dispatch | 요청 범위 인증 유지 |
| NEVER와 기존 세션 | 저장된 인증 사용 여부 |
| 로그인 전 세션과 로그인 후 | fixation 방어 결과 |
| 동시 로그인 상한 초과 | 기존·신규 세션의 처리 |

위 행렬은 미실행이다. [비동기 컨텍스트 실습](security-context-labs)은 스레드 전파를 확인했으며 요청 간 저장을 확인한 것이 아니다. 연결: [로그아웃](logout-revocation), [CSRF](csrf-token-flow).
