# 인증과 프로토콜 목차

상위 문서: [Home](Home)

| 문서 | 핵심 질문 | 실증 |
| --- | --- | --- |
| [인증과 인가](authentication-authorization) | 주체 확인과 동작 허용을 어디서 나누는가 | 독립 필터 실습, 객체 소유권 미검증 |
| [Servlet 필터 체인](servlet-filter-chain) | 어떤 체인과 규칙이 적용되는가 | [17개 요청](filter-chain-labs) |
| [JWT 검증 계약](jwt-validation) | 유효한 서명 외에 무엇을 확인하는가 | [JJWT 13개](jwt-validation-labs) |
| [OAuth2와 OIDC](oauth2-oidc) | 로그인·자원 접근·토큰 형식을 어떻게 구분하는가 | 공식 근거·코드 확인 |
| [Refresh와 로그아웃](token-lifecycle) | 갱신과 폐기 상태를 어떻게 관리하는가 | 설계, 동시성 미검증 |

## 영역별 목차

| 목차 | 내용 |
| --- | --- |
| [OAuth 로그인과 계정](oauth-login-index) | 요청 결합·외부 식별·계정 연결 |
| [토큰 검증과 운영](token-operations-index) | JWKS·rotation·폐기·다중 issuer |
| [인가와 실행 경계](authorization-execution-index) | 프록시·데이터·비동기 주체 |

## 연결 경로

인증·인가에서 필터 체인으로 구현 위치를 찾고, JWT에서 토큰 수용 조건을 확인한다. OAuth2/OIDC에서는 외부 서버와의 계약을 추가하고, Refresh에서는 시간·폐기·경쟁 조건으로 확장한다.

브라우저가 토큰을 보관·전송하는 조건은 [브라우저 보안 목차](browser-security)로 분리한다. 실행 코드와 환경은 [실습 목록](security-labs)에 모은다. 전체 연결 이유는 [학습 그래프](study-map)에 둔다.
