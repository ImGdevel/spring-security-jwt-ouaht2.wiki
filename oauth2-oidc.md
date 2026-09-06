# OAuth2와 OIDC

상위 문서: [인증과 프로토콜](security-fundamentals-index)

## 역할과 토큰

| 구분 | 목적 | 구분점 |
| --- | --- | --- |
| OAuth2 Client | 인가를 받아 자원 호출 | Resource Server와 역할이 다름 |
| Authorization Server | 인가·토큰 발급 | JWT 생성 함수만으로 완성되지 않음 |
| Resource Server | Access Token으로 자원 보호 | ID Token을 API 토큰으로 대체하지 않음 |
| OIDC | OAuth2 위의 사용자 인증 정보 | 모든 OAuth 연동이 OIDC인 것은 아님 |

ID Token은 클라이언트에 전달하는 인증 결과로 issuer·audience·서명·시간 등의 검증을 따른다. Access Token은 자원 접근용이며 항상 JWT일 필요는 없다. [OIDC Core](https://openid.net/specs/openid-connect-core-1_0.html).

## 요청 결합

| 장치 | 결합 대상 | 실패 실험 |
| --- | --- | --- |
| state | 시작 요청과 돌아온 응답 | 누락·불일치·재사용 |
| PKCE | 인가 code와 교환 요청의 verifier | 잘못된 verifier |
| nonce | 인증 요청과 ID Token | 불일치 nonce |
| redirect URI | 등록한 콜백 위치 | 변형된 URI |

PKCE는 code challenge를 보내고 교환 시 verifier를 증명한다. client secret과 같은 역할이 아니며 confidential client에서도 검토한다. [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636.html). 보안 기준은 redirect URI 검증·code 흐름 보호·피해야 할 grant를 함께 다룬다. [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html).

## 저장소 연결

프로젝트는 OAuth2 Login과 인가 요청 쿠키 저장소를 연결한다. 쿠키 저장은 요청 상태를 없앤 것이 아니라 위치를 바꾼 것이다. 직렬화·무결성·일회 사용·성공/실패 시 제거를 구분해 검증한다. [구현 연결](project-map).

공급자의 토큰·ID Token·서비스가 새로 발급한 JWT는 다른 계약이다. provider user-info를 로컬 사용자로 연결하는 단계도 따로 본다. [Spring OAuth2 Login](https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/login/core.html).

## 검증 상태

공식 근거와 설정 코드 확인 단계다. 공급자 로그인·로컬 인가 서버는 미실행이다. 다음 실습은 state·PKCE·redirect URI의 단일 조건 실패부터 구성한다.

심화: [PKCE·state·nonce의 요청 결합](oauth-request-binding).

확장: [브라우저 보안](browser-security), [토큰 수명](token-lifecycle), [라이브러리](library-map).
