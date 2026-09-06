# 메서드 인가와 객체 소유권

상위 문서: [인증과 프로토콜](security-fundamentals-index) · 선행: [인증과 인가](authentication-authorization)

확인: 2026-09-06. Spring Security 6.5와 Spring AOP 공식 문서 기준이다. 이 페이지의 객체 소유권 시나리오는 미실행이다.

## 판정 단위

| 판정 | 질문 | 예 |
| --- | --- | --- |
| 요청 경로 | 이 API에 접근 가능한가 | 인증된 사용자의 주문 API |
| 역할·권한 | 이 동작을 허용하는가 | 주문 조회 권한 |
| 객체 관계 | 이 주문이 해당 사용자의 것인가 | 주문 소유자 ID 비교 |
| 속성·상태 | 현재 조건에서도 가능한가 | 같은 tenant, 취소 가능한 상태 |

USER 권한이 있다는 사실은 모든 USER의 주문을 읽을 권한과 다르다. 여기서는 역할 기반 판정을 RBAC, 주체·자원·환경 속성을 이용한 판정을 ABAC 학습 축으로 사용한다. 실제 정책은 서비스의 소유권·위임·관리자 범위를 명시해야 한다.

## Spring 적용 위치

Spring Boot 보안 starter만으로 메서드 인가가 활성화되지는 않는다. 구성에서 `@EnableMethodSecurity`를 활성화하고 Spring이 관리하는 객체의 호출 경로를 확인한다. [Method Security](https://docs.spring.io/spring-security/reference/6.5/servlet/authorization/method-security.html).

| 기능 | 시점 | 적용 판단 |
| --- | --- | --- |
| PreAuthorize | 메서드 실행 전 | 권한·입력·소유권 확인 |
| PostAuthorize | 실행 후 반환 전 | 반환 객체에 대한 판정 |
| PreFilter·PostFilter | 인자·결과 컬렉션 | 항목 필터링, DB 조회 범위와 구분 |

표현식 예시는 `hasAuthority('orders:read')`와 `@orderAccess.canRead(authentication, #orderId)`의 논리곱이다. orderAccess는 애플리케이션이 구현할 정책 Bean이며 Spring 내장 기능이 아니다. 메서드 인자 이름을 표현식에서 사용하면 파라미터 이름 탐색 조건도 확인한다. 이 예시는 완성된 실행 코드가 아니다.

기본 hasRole('USER')는 ROLE_USER authority를 찾는 편의 규칙이다. OAuth scope로 생긴 SCOPE_orders.read와 임의 role claim은 자동으로 같은 권한이 되지 않는다. 인증 단계의 권한 변환과 메서드 표현식을 대조한다. [권한 매핑](https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/resource-server/opaque-token.html).

## 객체 조회 계약

다음은 애플리케이션 설계 예시다. 입력 ownerId를 그대로 신뢰하지 않고 검증된 principal의 내부 사용자 ID를 소유권 기준으로 사용한다.

1. subject를 내부 사용자 ID로 매핑한다. 여러 issuer를 수용하면 subject 단독 충돌도 고려한다.
2. 주문 ID와 현재 사용자·tenant 조건으로 조회 범위를 제한한다.
3. 권한이 없거나 객체가 없을 때의 외부 응답 계약을 정한다. 내부 감사 기록에서는 이유를 구분한다.
4. 쓰기 작업은 권한 확인과 변경 사이의 상태 변화도 검사한다. 필요한 경우 트랜잭션 안의 조건부 갱신으로 성공 행 수를 확인한다.

목록을 전부 읽은 후 결과만 필터링하면 페이지 크기·전체 개수·집계가 의도와 어긋날 수 있다. 조회 조건과 메서드 인가를 함께 설계한다. PostAuthorize 거절은 이미 발생한 외부 메시지 발송을 취소하는 장치가 아니다.

## 프록시 경계

기본 프록시 방식에서는 같은 객체의 `this` 호출이 프록시를 통과하지 않는다. 직접 생성한 객체나 잘못된 호출 경로에 어노테이션만 붙여도 기대한 검사가 실행되지 않을 수 있다. 별도 Bean으로 책임을 나누고 실제 주입된 객체를 호출하는 테스트를 만든다. [Spring AOP self invocation](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html#UnderstandingAopProxies).

## 반례와 관찰

| 조건 | 확인할 결과 |
| --- | --- |
| 같은 역할, 본인 주문 | 허용·정확한 결과 |
| 같은 역할, 타인 주문 | 거절·정보 노출 없음 |
| 권한 없음, 본인 주문 | 객체 소유만으로 권한을 우회하지 않음 |
| 다른 tenant, 같은 로컬 ID | tenant 경계 유지 |
| 관리자 예외 | 정책에 명시된 범위만 허용 |
| 서비스 Bean 직접 호출 | HTTP 필터 없이도 메서드 정책 적용 |
| self invocation | 검사 누락 경로 탐지 |
| 인가 직후 소유권 변경 | 쓰기 시점 경쟁 조건 검사 |

기존 [필터 체인 실습](filter-chain-labs)은 URL·authority 경계를 확인했다. 이 표의 서비스 프록시·DB 소유권을 검사한 것은 아니다. 프로젝트 적용 전에는 [코드 연결](project-map)의 인가 구성과 실제 서비스 진입점을 함께 추적한다.
