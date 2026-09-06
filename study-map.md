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
    classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2
    A --> O["메서드 인가·객체 소유권"]
    C --> P["토큰 Introspection"]
    class A,B,C,D,E,F,H,I,O,P primary
    class G,L,M,N accent
    class J,K primary
```

실선 테두리는 작성 주제, 강조 노드는 실행 실습, 점선 테두리는 후속 심화 키워드다. 실제 링크와 연결 이유는 아래 표에 둔다.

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
| [JWT](jwt-validation) → [JWKS](jwks-key-rotation) | 키 분배·교체·캐시·장애 | 심화 작성, 실습 예정 |
| [OAuth2/OIDC](oauth2-oidc) → [요청 결합](oauth-request-binding) | 서로 다른 요청 결합 조건 | 심화 작성, 실습 예정 |
| [인가](authentication-authorization) → [객체 소유권](method-security-ownership) | 역할과 자원 관계 구분 | 심화 작성, 실습 예정 |
| [JWT](jwt-validation) → [Introspection](token-introspection) | 로컬 검증과 활성 상태 질의 비교 | 심화 작성, 실습 예정 |
| [Refresh](token-lifecycle) → [원자성](refresh-rotation-atomicity) | 동시에 두 번 사용한 토큰의 처리 | 심화 작성·실험 예정 |
| [브라우저](browser-security) → [BFF](bff-session-architecture) | 토큰 보관 책임 재배치 | 심화 작성·실험 예정 |

## 확장 우선순위

| 순위 | 키워드 | 질문 | 필요한 실증 |
| --- | --- | --- | --- |
| 1 | FilterChain, EntryPoint, DeniedHandler | 익명과 권한 부족을 어떻게 구분하는가 | [표준 경로 17개 실행](filter-chain-labs), 프로젝트 커스텀 경로 비교는 남음 |
| 2 | CSRF, SameSite, CORS, Origin | refresh 쿠키가 언제 전송되는가 | [서버 경계 실행](csrf-cors-labs)·[로컬 HTTP 브라우저 실행](cookie-browser-labs), 실제 HTTPS 브라우저와 refresh 연결은 남음 |
| 3 | PKCE, state, nonce, redirect URI | 콜백과 시작 요청을 어떻게 연결하는가 | 로컬 인가 서버의 불일치·재사용 거절 |
| 4 | Rotation, token family, 원자적 갱신 | 같은 refresh를 동시에 쓰면 무엇이 남는가 | Redis 동시 요청·장애·재시도 |
| 5 | JWK, JWKS, kid, 키 교체 | 새 키와 이전 키를 언제 신뢰하는가 | 교체·캐시 만료·원격 서버 중단 |
| 6 | Method Security, RBAC, ABAC, 소유권 | USER가 다른 사용자의 데이터를 볼 수 있는가 | 객체 단위 접근 테스트 |
| 7 | BFF, 세션, opaque token, introspection | JWT 로컬 검증 외 선택지는 무엇인가 | 비용·폐기 반영·저장 비교 |
| 8 | Passkeys/WebAuthn, MFA, 감사 이벤트 | 로그인 수단과 계정 복구를 어떻게 확장하는가 | 별도 공식 조사부터 진행 |

예정 키워드는 구현·검증 완료를 뜻하지 않는다. 근거와 실행 결과가 쌓이면 문서로 분리하고 그래프 상태도 갱신한다.

## 추가 문서 목록

기존 기초·실습을 반복하지 않는 확장 목록이다. 이번 추가 문서는 공식 근거와 설계 단계이며 신규 통합 실습 통과를 의미하지 않는다.

| 우선순위 | 주제·문서 | 작성할 내용 | 근거 출발점·검증 경계 | 상태 |
| --- | --- | --- | --- | --- |
| 1 | [OAuth 요청 결합](oauth-request-binding) | PKCE·state·nonce, 병렬 로그인, 재사용 | RFC 7636·9700, OIDC; 로컬 인가 서버 | 작성 |
| 1 | [JWKS와 키 교체](jwks-key-rotation) | 키 선택, 두 세대 공존, 캐시, 중단 | RFC 7517, Spring decoder; 원격 키 서버 | 작성 |
| 1 | [메서드 인가와 소유권](method-security-ownership) | RBAC·ABAC, tenant, 프록시, 경쟁 조건 | Spring Method Security; 서비스·DB | 작성 |
| 1 | [Introspection](token-introspection) | active, scope, 캐시, 폐기 지연 | RFC 7662, Spring introspector; 상태 서버 | 작성 |
| 2 | [Refresh 원자성](refresh-rotation-atomicity) | token family, 원자적 교환, 재시도, 장애 복구 | [수명 문서](token-lifecycle), RFC 9700; Redis 동시 요청 | 작성·실험 예정 |
| 2 | [OAuth 계정 연결](oauth-account-linking) | issuer·subject, 이메일 변경, 기존 계정 결합·해제 | [OIDC Core](https://openid.net/specs/openid-connect-core-1_0.html); 공급자 두 개 | 작성·실험 예정 |
| 2 | [BFF와 세션 구조](bff-session-architecture) | 브라우저·서버 보관 책임, CSRF, 프록시 호출 | [브라우저 목차](browser-security); 브라우저·서버 통합 | 작성·실험 예정 |
| 2 | [인증 컨텍스트 전파](security-context-async) | 비동기·스레드 풀, context 정리, 작업 주체 | [Spring Security](https://docs.spring.io/spring-security/reference/6.5/index.html); 비동기 실행 | 작성·실험 예정 |
| 3 | [다중 issuer·tenant](multi-issuer-tenancy) | 신뢰 목록, decoder 선택, subject 충돌 | [JWKS](jwks-key-rotation); 격리 실패 사례 | 작성·실험 예정 |
| 3 | Sender constrained token | DPoP·mTLS, proof와 Bearer 차이, 재전송 | [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html); 세부 명세 조사부터 | 신규 예정 |
| 3 | [보안 관찰과 감사](security-audit-investigation) | 실패 분류, 상관관계, 토큰 마스킹, 감사 접근 | OWASP·자체 설계; 로그 유출·추적 검사 | 상세 작성·실험 예정 |
| 3 | Passkeys·MFA·계정 복구 | 등록·인증·분실, 복구 경로와 재인증 | [Spring Security](https://docs.spring.io/spring-security/reference/6.5/index.html); 전용 명세 조사부터 | 신규 예정 |

후속 문서는 선행 개념, 담당 컴포넌트, 실패 조건, 구현 선택지, 반례 행렬을 포함한다. 근거가 확보되기 전에는 빈 페이지를 만들지 않는다. 주제의 목록은 여기서 관리하고, 실제 문서는 [인증 목차](security-fundamentals-index)와 [브라우저 목차](browser-security)에 배치한다.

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
