# Spring 인증 구성 요소와 처리 흐름

상위 문서: [Spring Security 공식 문서 정리](spring-security-reference)

기준: Spring Security 6.5 Servlet Reference, 확인 2026-09-06. 조회한 문서 표시는 6.5.11이며 기존 독립 실습의 6.5.7과 구분한다. 아래 요약의 신규 통합 테스트는 실행하지 않았다.

## 공식 원문

- [Servlet Authentication Architecture](https://docs.spring.io/spring-security/reference/6.5/servlet/authentication/architecture.html): Authentication, ProviderManager, 인증 필터.
- [Servlet Architecture](https://docs.spring.io/spring-security/reference/6.5/servlet/architecture.html): 컨테이너와 보안 필터 체인 연결.

## 요청이 들어오는 위치

컨테이너의 DelegatingFilterProxy가 Spring Bean의 필터로 위임하고, FilterChainProxy가 요청에 맞는 SecurityFilterChain을 선택한다. 인증 방식별 필터가 HTTP에서 자격을 꺼내 인증 처리를 시작한다. 이것은 컨트롤러에서 사용자 ID를 읽는 작업과 구분된다.

```mermaid
flowchart TD
    F["인증 필터·자격 추출"] --> A["Authentication 입력"]
    A --> M["AuthenticationManager"]
    M --> P["ProviderManager·Provider 선택"]
    P --> R["인증된 Authentication"]
    R --> C["SecurityContext"]
    C --> Z["요청·메서드 인가"]
    classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
    class F,A,M,P,R,C,Z primary
```

## 구성 요소

| 구성 요소 | 공식 문서의 책임 | 혼동 방지 |
| --- | --- | --- |
| Authentication | 자격 입력 또는 인증 결과 | 객체 생성 자체가 자격 검증은 아님 |
| principal | 인증 주체 표현 | 반드시 문자열·UserDetails인 것은 아님 |
| credentials | 인증에 사용한 자격 | 성공 뒤 제거될 수 있음 |
| GrantedAuthority | 역할·scope 등 권한 | 객체 소유권 전체를 표현하지 않음 |
| AuthenticationManager | 인증 수행 인터페이스 | HTTP 엔드포인트가 아님 |
| AuthenticationProvider | 특정 인증 종류 처리 | 사용자 조회만 하는 서비스와 다름 |
| SecurityContextHolder | 현재 실행의 SecurityContext 접근 | 요청 간 저장소와 다름 |

## ProviderManager의 위임

ProviderManager는 지원하는 Provider들에 인증을 위임한다. Provider는 성공·실패 또는 판단 불가를 나타낼 수 있다. 지원 가능한 구성이 없으면 ProviderNotFoundException이 발생할 수 있다. 단순히 “첫 Provider만 실행”으로 이해하지 않는다. parent AuthenticationManager도 구성할 수 있다.

성공 결과의 민감 credentials는 기본적으로 제거를 시도한다. 캐시한 UserDetails와 결과 객체가 같은 참조를 공유하면 credentials 제거가 캐시에도 영향을 줄 수 있으므로 복사·캐시 계약을 검토한다.

## 인증 성공과 실패

AbstractAuthenticationProcessingFilter 계열은 성공 시 세션 전략과 SecurityContext, 성공 처리기를 연결한다. 실패 시 context 정리와 실패 처리기가 동작한다. 모든 인증 필터가 이 클래스를 상속하거나 동일한 응답을 내는 것은 아니다. Bearer·폼 로그인·Basic의 경로를 각각 확인한다.

프로젝트의 커스텀 JWT 필터가 context를 직접 설정한다면, ProviderManager를 사용한 것처럼 설명하지 않는다. 실제 조립 위치는 [프로젝트 연결](project-map), 체인 선택은 [필터 문서](servlet-filter-chain)에 있다.

## 확인할 입력

지원되지 않는 Authentication 종류, 잘못된 자격, 성공 결과의 credentials, provider 순서, parent 처리, 실패 후 context 잔존을 대조한다. 기존 [Bearer 실습](filter-chain-labs)은 그중 JWT 경로만 실행했다.
