# 인증과 인가의 경계

상위 문서: [인증과 프로토콜](security-fundamentals-index)

## 책임

인증은 요청을 어떤 주체로 취급할지 결정하고, 인가는 그 주체가 특정 동작을 수행할 수 있는지 판단한다.

| 개념 | 질문 | 반례 |
| --- | --- | --- |
| Principal | 누구를 나타내는가 | 사용자 ID와 변경 가능한 이메일 혼동 |
| Credentials | 무엇으로 증명하는가 | 비밀번호·토큰을 로그에 기록 |
| Authority | 어떤 권한인가 | role과 scope 문자열 규칙 혼동 |
| 소유권 | 이 데이터에 접근 가능한가 | USER인 다른 사람의 주문 조회 |

Spring의 Authentication은 인증 전 요청 정보와 인증 후 결과를 표현할 수 있고 SecurityContext는 인증 정보를 담는다. AuthenticationManager와 Provider는 인증 처리를 분담한다. [인증 아키텍처](https://docs.spring.io/spring-security/reference/6.5/servlet/authentication/architecture.html).

## 응답과 검증

API에서는 인증 없음·실패와 인증 후 권한 부족을 나눠 401/403 계약을 정한다. 폼 로그인은 리다이렉트할 수 있고 CSRF 거절도 403일 수 있으므로 코드만 보고 원인을 단정하지 않는다.

| 입력 | 독립 표준 구성의 결과 | 프로젝트 검증 |
| --- | --- | --- |
| 보호 API, 자격 없음 | [401 확인](filter-chain-labs) | 미실행 |
| 정상 토큰, 권한 부족 | [scope 부족 403](filter-chain-labs) | 미실행 |
| 정상 USER, 남의 자원 | 객체 소유권 미검증 | 미실행 |
| 공개 API | [무자격 200, 잘못된 Bearer는 체인별 차이](filter-chain-labs) | 미실행 |

표의 독립 구성과 대상 프로젝트를 구분한다. 대상 저장소의 HTTP 실행 결과는 아직 없다. 토큰 role을 principal로 바꾸는 것과 데이터 소유권 검사는 별개다.

독립 표준 구성의 [요청 실습](filter-chain-labs)에서는 인증 없음·JWT 실패 401, scope 부족 403, 정상 주체 200을 확인했다. 표의 대상 프로젝트 동작과 객체 소유권 검사는 여전히 미실행이다.

확장: [프로젝트 연결](project-map), [JWT 검증](jwt-validation), [메서드 인가](method-security-ownership), [객체 소유권](object-authorization-data).

Spring 공식 문서 정리: [핵심 동작과 구성](spring-authentication-core).
