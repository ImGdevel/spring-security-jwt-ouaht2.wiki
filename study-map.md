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
    class A,B,C,D,E,F primary
    class G,L,M,N accent
    class H,I,J,K note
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
| JWT → JWKS | 키 분배·교체·캐시·장애 | 심화 예정 |
| OAuth2/OIDC → PKCE·state·nonce | 서로 다른 요청 결합 조건 | 기초 작성, 실습 예정 |
| Refresh → 원자성·재사용 탐지 | 동시에 두 번 사용한 토큰의 처리 | 설계만 |
| 브라우저 → BFF | 토큰 보관 책임 재배치 | 심화 예정 |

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
