# 개념 연결 그래프

상위 문서: [Home](Home)

## 핵심 연결

```mermaid
flowchart TD
    A["인증과 인가"] --> B["Servlet 필터 체인"]
    B --> C["JWT 검증 계약"]
    B --> D["OAuth2와 OIDC"]
    C --> E["Refresh와 로그아웃"]
    D --> F["세션·쿠키·CSRF"]
    E --> F
    C --> G["JJWT 검증 실습"]
    B --> L["필터 체인 요청 검증"]
    C --> H["JWKS와 키 교체"]
    D --> I["PKCE·state·nonce"]
    E --> J["원자성·재사용 탐지"]
    F --> K["BFF·브라우저 통합"]
    F --> M["CSRF·CORS 서버 실습"]
    F --> N["실제 브라우저 쿠키 실습"]
    classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
    classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
    A --> O["메서드 인가·객체 소유권"]
    C --> P["토큰 Introspection"]
    class A,B,C,D,E,F,H,I,O,P primary
    class G,L,M,N accent
    B --> Q["비동기 컨텍스트 실습"]
    class Q accent
    class J,K primary
```

일반 노드는 작성된 개념·설계, 강조 노드는 실행 실습이다. 강조 표시도 해당 실습의 한정된 범위만 뜻한다. 실제 링크와 연결 이유는 아래 표에 둔다.

| 출발 → 도착 | 연결 이유 | 상태 |
| --- | --- | --- |
| [인증·인가](authentication-authorization) → [필터 체인](servlet-filter-chain) | 판정을 HTTP 요청에 배치 | 문서 |
| [필터 체인](servlet-filter-chain) → [JWT](jwt-validation) | 인증 재료로 principal 구성 | 문서·코드 |
| [필터 체인](servlet-filter-chain) → [OAuth2/OIDC](oauth2-oidc) | 로그인 콜백과 API 인증 구분 | 문서 |
| [JWT](jwt-validation) → [Refresh·로그아웃](token-lifecycle) | 유효한 토큰의 수명과 폐기 | 문서 |
| [Refresh](token-lifecycle) → [브라우저 보안](browser-security) | 쿠키 자동 전송 조건 | 문서 |
| [JWT](jwt-validation) → [실습](jwt-validation-labs) | 서명과 claim 정책을 반례로 확인 | 13개 실행 |
| [필터 체인](servlet-filter-chain) → [요청 실습](filter-chain-labs) | 실제 Bearer 검증과 인가·MVC 응답 연결 | MockMvc 17개 시나리오 |
| [브라우저 보안](browser-security) → [CSRF·CORS 실습](csrf-cors-labs) | 전송 조건과 서버 수용 조건 구분 | 서버 13개 시나리오 |
| [쿠키·CORS](browser-security) → [브라우저 실습](cookie-browser-labs) | 브라우저 자동 전송과 서버 상태 변경을 대조 | 로컬 HTTP 9개 검사·이동 1건 |
| [실행 주체](security-context-async) → [executor 실습](security-context-labs) | 전파와 작업 후 잔존 상태를 직접 검사 | JUnit 3개, 큐 통합 미실행 |
| [JWT](jwt-validation) → [JWKS](jwks-key-rotation) | 키 분배·교체·캐시·장애 | 심화 작성, 실습 예정 |
| [OAuth2/OIDC](oauth2-oidc) → [요청 결합](oauth-request-binding) | 서로 다른 요청 결합 조건 | 심화 작성, 실습 예정 |
| [인가](authentication-authorization) → [객체 소유권](method-security-ownership) | 역할과 자원 관계 구분 | 심화 작성, 실습 예정 |
| [JWT](jwt-validation) → [Introspection](token-introspection) | 로컬 검증과 활성 상태 질의 비교 | 심화 작성, 실습 예정 |
| [Refresh](token-lifecycle) → [원자성](refresh-rotation-atomicity) | 동시에 두 번 사용한 토큰의 처리 | 심화 작성·실험 예정 |
| [브라우저](browser-security) → [BFF](bff-session-architecture) | 토큰 보관 책임 재배치 | 심화 작성·실험 예정 |

## 학습 진행

작성된 문서 목록은 [인증과 프로토콜](security-fundamentals-index), [브라우저 보안](browser-security), [서비스 설계](service-security-design-index)에서 관리한다. 다음 실행 우선순위와 완료 기준은 [실습 목록](security-labs)에 둔다. 그래프에서 동일한 작성 상태 표를 반복하지 않는다.

아직 독립 문서가 없는 프로토콜 심화 주제는 DPoP·mTLS, Passkeys/WebAuthn·MFA·계정 복구다. 세부 명세 조사와 검증 환경 확보 전에는 작성·실행 완료로 표시하지 않는다.

## 영역 간 심화 연결

| 출발 | 도착 | 연결 이유 |
| --- | --- | --- |
| [OAuth 요청](oauth-request-binding) | [계정 연결](oauth-account-linking) | 인증 완료와 내부 계정 귀속을 구분 |
| [JWKS](jwks-key-rotation) | [캐시 운영](jwks-cache-operations) | 신뢰 구성에서 교체·장애로 확장 |
| [메서드 인가](method-security-ownership) | [데이터 인가](object-authorization-data) | 호출 허용에서 객체·집계 범위로 확장 |
| [컨텍스트 전파](security-context-async) | [다중 issuer](multi-issuer-tenancy) | 비동기 주체·tenant 격리 |
| [원자적 갱신](refresh-rotation-atomicity) | [로그아웃](logout-revocation) | 폐기와 갱신의 경쟁 조건 |

영역별 전체 문서는 [OAuth 로그인](oauth-login-index), [토큰 운영](token-operations-index), [인가 실행](authorization-execution-index)에 정리한다.

## 서비스 정책으로 확장

```mermaid
flowchart LR
    A["객체 인가"] --> B["권한 회수 일관성"]
    C["Refresh 원자성"] --> D["응답 역전·재시도"]
    E["메서드 인가"] --> F["정책 배포·대리 접근"]
    B --> G["감사·사고 재구성"]
    D --> G
    F --> G
    classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
    class A,B,C,D,E,F,G primary
```

작성한 6개와 후속 후보 12개를 합친 총 18개 주제는 [서비스 보안 설계 목차](service-security-design-index)에서 관리한다. 그래프는 작성된 설계 관계이며 실행 완료를 뜻하지 않는다.

프레임워크 자체의 구성 요소·기본 동작은 [Spring Security 공식 문서 정리](spring-security-reference)에서 먼저 확인한다. 주변 정책 설계와 공식 요약을 구분한다.
