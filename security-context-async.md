# 비동기 작업과 인증 컨텍스트

상위 문서: [인가와 실행 경계](authorization-execution-index)

확인: 2026-09-06. 공식 근거와 학습용 설계를 구분한다. [독립 executor 실습](security-context-labs)의 JUnit 3개를 통과했다. 프로젝트·@Async·큐 통합은 미실행이다.

## 요청 스레드 밖의 인증

SecurityContextHolder의 기본 ThreadLocal 저장은 현재 스레드의 인증을 표현한다. 다른 스레드에서 같은 사용자가 자동으로 보인다고 가정하지 않는다. Spring은 실행 작업을 감싸 컨텍스트를 설정하고 종료 시 정리하는 동시성 지원을 제공한다. [Spring Concurrency](https://docs.spring.io/spring-security/reference/6.5/servlet/integrations/concurrency.html).

| 실행 경로 | 검사할 값 | 위험 |
| --- | --- | --- |
| 요청 스레드 | 요청에서 검증된 Authentication | 정상 종료·예외 후 정리 |
| 스레드 풀 작업 | 제출 시 의도한 주체 | 이전 작업 사용자 잔존 |
| 예약 작업 | 시스템·서비스 주체 정책 | 우연히 포착한 사용자 사용 |
| 외부 큐 소비 | 메시지의 신뢰·실행 권한 | 토큰 전달만으로 위임을 가정 |

## Spring 구현 선택

DelegatingSecurityContextRunnable은 작업 실행 동안 컨텍스트를 적용한다. Executor 계열 wrapper는 작업별 적용을 조립한다. 고정 컨텍스트를 넘기는 경우와 제출 시 현재 컨텍스트를 사용하는 경우는 실행 주체가 다르다. 예외·정상 완료 뒤 실행 스레드에 남는 상태까지 확인한다. [공식 실행 흐름](https://docs.spring.io/spring-security/reference/6.5/features/integrations/concurrency.html).

@Async를 사용한다는 사실만으로 모든 커스텀 executor·CompletableFuture 경로가 같은 정책을 따르는 것은 아니다. 실제 사용하는 executor Bean과 작업 제출 경로를 확인한다. 스레드 생성 시의 상속과 풀의 반복 재사용도 다른 문제다.

## 캡처 시점과 권한 시점

다음은 비동기 업무 설계다. 요청 시점에 허용한 다운로드가 30분 뒤 실행된다면 계정 정지·소유권 변경을 언제 다시 확인할지 정한다. 컨텍스트 전파는 최신 업무 상태 재검증을 대신하지 않는다.

작업 데이터에는 내부 actor ID, tenant, 요청 목적과 추적 ID를 명시할 수 있다. 이 값들은 감사 정보이며 외부 입력을 그대로 권한으로 승격하지 않는다. 장기 큐에 전체 SecurityContext나 사용자 토큰을 직렬화하는 대신 소비자가 신뢰·권한을 재구성할 계약을 정한다.

## 검증 상태

단일 worker의 호출자별 전파, 정상 종료·예외 후 잔존 인증 없음은 [실행 코드와 결과](security-context-labs)에서 확인했다. 아래 목록의 계정 정지·권한 변경은 미검증이다.

## 검증 순서

1. 단일 worker 풀에서 사용자 A 작업과 사용자 B 작업을 순서대로 실행한다.
2. 각 작업이 의도한 principal만 보는지 확인한다.
3. A 작업에서 예외를 발생시킨 뒤 B 작업을 반복한다.
4. 인증 없는 작업이 이전 사용자로 실행되지 않는지 확인한다.
5. 큐 대기 중 계정 정지·권한 변경을 넣고 실행 시 정책을 검증한다.

요청 로그의 사용자와 작업 로그의 사용자를 함께 비교한다. 메서드 인가 성공 여부만 보면 잘못 전달된 권한으로 우연히 성공한 경우를 놓칠 수 있다.

프로젝트의 비동기 실행 구성은 아직 조사·실행하지 않았다. 연결: [메서드 인가](method-security-ownership), [객체 인가](object-authorization-data), [다중 issuer](multi-issuer-tenancy).

Spring 공식 문서 정리: [핵심 동작과 구성](spring-context-session).
