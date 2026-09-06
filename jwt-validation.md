# JWT 검증 계약

상위 문서: [인증과 프로토콜](security-fundamentals-index)

## 표현과 신뢰

JWT는 claim을 담는 형식이다. 서명된 JWS의 payload는 암호화된 비밀 저장소가 아니다. Base64url 디코딩과 검증 성공을 구분한다. JWT를 OAuth2 프로토콜이나 로그인 방식 자체로 보지 않는다. [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519.html).

## 수용 조건

| 조건 | 확인 |
| --- | --- |
| 서명·알고리즘 | 신뢰한 키와 허용한 알고리즘 |
| iss | 발급 주체 |
| aud | 이 API가 발급 대상인지 |
| exp·nbf | 만료·시작 시각과 clock skew |
| sub | 업무 주체 식별 규칙 |
| 토큰 용도 | access·refresh·ID Token 혼용 방지 |
| 업무 상태 | 정지·권한 변경·폐기 반영 정책 |

헤더의 alg·kid를 신뢰 정책의 출처로 삼지 않는다. 발급자·대상·토큰 종류별 수용 규칙을 정한다. [RFC 8725 §3](https://www.rfc-editor.org/rfc/rfc8725.html#section-3).

서명은 내용이 바뀌지 않았다는 근거다. 현재 요청에서 받아도 되는지는 나머지 조건까지 판단한다.

## 라이브러리와 정책

[JJWT 실습](jwt-validation-labs)은 서명·만료·nbf·issuer·audience 불일치를 거절했다. 반면 exp가 없는 서명 토큰은 parser가 받아들였다. exp 존재를 요구하는 정책을 추가하자 거절했다.

모든 JWT에 exp가 의무라는 뜻은 아니다. 서비스 계약을 라이브러리 기본값으로 착각하지 않는다는 뜻이다.

## 프로젝트 연결

현재 provider는 HS256 발급·서명 검증을 사용하며 access/refresh를 사용자 정의 claim으로 구분한다. 조회한 validateToken에는 issuer·audience 요구가 없다. 실습의 정책은 독립 예제이며 운영 코드 변경이 아니다. [고정 커밋 코드](project-map).

확장: [토큰 수명](token-lifecycle), [JWKS·키 교체](jwks-key-rotation), [Introspection](token-introspection), [라이브러리](library-map).
