# OAuth 요청 결합: PKCE·state·nonce

상위 문서: [인증과 프로토콜](security-fundamentals-index) · 선행: [OAuth2와 OIDC](oauth2-oidc)

확인: 2026-09-06. RFC 7636·9700, OIDC Core, Spring Security 6.5 문서 기준이다. 프로토콜 통합은 미실행이다.

## 결합 대상

| 값 | 보관·전달 | 확인 주체 | 막으려는 혼동 |
| --- | --- | --- | --- |
| state | 클라이언트가 시작 요청과 연결해 보관, 인가 응답으로 돌아옴 | 클라이언트 | 다른 브라우저 흐름의 응답 수용 |
| code_verifier | 요청별 임의값을 클라이언트에 보관, 토큰 교환에서 전달 | 인가 서버 | code만 획득한 주체의 교환 |
| code_challenge | verifier에서 계산, 인가 요청에서 전달 | 인가 서버 | 교환 단계의 verifier를 code에 결합 |
| nonce | OIDC 요청에 전달, ID Token claim과 비교 | OIDC 클라이언트 | 다른 인증 요청의 ID Token 수용 |
| redirect_uri | 등록값과 요청값, 교환 시 필요한 값의 일관성 | 인가 서버 | code를 다른 목적지로 전달 |

세 값의 이름을 한 종류의 CSRF 토큰으로 묶지 않는다. RFC 9700은 PKCE나 OIDC nonce를 CSRF 방어로 활용할 수 있는 조건도 다루지만, 해당 지원과 요청 결합이 실제로 보장되는지 확인해야 한다. state 제거를 일괄 규칙으로 적용하지 않는다. [OAuth 보안 기준 §2.1](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.1).

## Code 흐름

1. 클라이언트가 요청별 verifier·state를 생성하고, OIDC에서 사용할 nonce도 준비한다.
2. S256 challenge와 state·redirect URI·scope를 인가 요청에 넣는다. verifier 자체는 이 단계에 노출하지 않는다.
3. 콜백에서 시작 요청을 복원하고 응답 결합을 검증한다. 모르는 state를 새 로그인으로 받아들이지 않는다.
4. 클라이언트가 code와 verifier를 토큰 엔드포인트에 전달한다. 인가 서버는 code에 결합된 challenge와 대조한다.
5. OIDC 클라이언트는 ID Token의 서명·issuer·audience·시간과 요청한 nonce를 확인한다.
6. 완료·실패한 요청의 저장 상태를 정리한다. 병렬 로그인 요청을 하나의 공유 값으로 덮어쓰지 않는지 확인한다.

PKCE S256은 verifier의 ASCII 바이트를 SHA-256으로 해시하고 패딩 없는 Base64url로 표현한다. verifier는 요청별 고엔트로피 값이어야 하며 RFC의 길이는 43~128자다. client secret은 클라이언트 인증, verifier는 code와 교환 요청의 결합을 담당한다. [RFC 7636 §4](https://www.rfc-editor.org/rfc/rfc7636.html#section-4).

nonce는 일반 OAuth access token의 필수 claim이 아니다. OIDC 인증 요청에서 보낸 nonce와 ID Token을 대조하며, 그것만 맞는다고 토큰 전체 검증을 생략할 수 없다. [OIDC ID Token Validation](https://openid.net/specs/openid-connect-core-1_0.html#IDTokenValidation).

## Spring 구현 연결

Spring OAuth2 Client의 인가 요청 resolver와 요청 저장소, 토큰 교환 처리를 나누어 읽는다. 6.5 문서는 public client의 PKCE 적용 조건과 `OAuth2AuthorizationRequestCustomizers.withPkce()`를 통한 명시적 적용을 설명한다. 모든 등록에 PKCE가 자동 적용된다고 가정하지 않고 실제 인가 요청의 challenge와 교환 요청을 확인한다. [Authorization Grant Support](https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/client/authorization-grants.html).

프로젝트는 인가 요청을 쿠키 저장소에 연결한다. 검토 대상은 직렬화 필드뿐 아니라 무결성, 만료, 제거, 요청별 격리다. Base64url 변환은 변조 검증이 아니다. 실제 쿠키 저장소와 콜백 조립 위치는 [고정 커밋 구현](project-map)에서 추적한다. 이 페이지는 해당 구현의 취약점을 실행으로 확정한 결과가 아니다.

## 반례와 검증 항목

| 입력 | 기대 계약 | 확인할 기록 |
| --- | --- | --- |
| code 정상, verifier 변경 | 토큰 교환 거절 | 인가 서버 오류, 토큰 미발급 |
| 다른 로그인 요청의 state | 콜백 거절 | 요청 저장소 매칭·인증 미완료 |
| ID Token의 nonce 불일치 | OIDC 인증 거절 | nonce 검증 실패 |
| code 재사용 | 재교환 거절 | 두 번째 요청의 실패 |
| 두 탭에서 순서가 바뀐 콜백 | 다른 요청 상태와 섞이지 않음 | 요청별 저장·정리 |
| 허용되지 않은 redirect URI | 인가 서버 거절 | code가 외부로 전달되지 않음 |
| 콜백 쿠키 미전송 | 새 요청으로 묵인하지 않음 | SameSite·메서드·저장소 로드 |

표는 실행할 항목이다. 실패 응답의 정확한 코드와 예외 이름은 공급자·Spring 구성에 따라 실험으로 고정한다.

연결: [쿠키 전송](cookie-transport), [브라우저 실습](cookie-browser-labs), [JWT 검증](jwt-validation), [확장 목록](study-map).
