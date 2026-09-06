# 저장소 구현 연결

상위 문서: [Home](Home)

코드 확인: [928a728](https://github.com/ImGdevel/spring-security-jwt-ouaht2/commit/928a728ef94d6b3e2ab30a3256cd908561d5ad27), 2026-09-06. Wiki 작성과 독립 실습이며 애플리케이션 코드는 수정하지 않았다.

## 선언과 구성

[build.gradle](https://github.com/ImGdevel/spring-security-jwt-ouaht2/blob/928a728ef94d6b3e2ab30a3256cd908561d5ad27/build.gradle)은 Boot 3.5.9, Java 21, JJWT 0.12.6, OAuth2 Client, JPA, Redis를 선언한다. 전체 애플리케이션 기동·테스트는 하지 않았다.

| 코드 | 확인한 역할 | 연결 |
| --- | --- | --- |
| [SecurityConfig](https://github.com/ImGdevel/spring-security-jwt-ouaht2/blob/928a728ef94d6b3e2ab30a3256cd908561d5ad27/src/main/java/com/study/security/application/security/config/SecurityConfig.java) | CORS·CSRF·STATELESS·인가·조립 | [필터](servlet-filter-chain) |
| [JwtTokenProvider](https://github.com/ImGdevel/spring-security-jwt-ouaht2/blob/928a728ef94d6b3e2ab30a3256cd908561d5ad27/src/main/java/com/study/security/application/security/jwt/provider/JwtTokenProvider.java) | HS256 생성·파싱·claim 추출 | [JWT](jwt-validation) |
| [JwtAuthenticationFilter](https://github.com/ImGdevel/spring-security-jwt-ouaht2/blob/928a728ef94d6b3e2ab30a3256cd908561d5ad27/src/main/java/com/study/security/application/security/jwt/filter/JwtAuthenticationFilter.java) | Bearer 추출과 context | [인증](authentication-authorization) |
| [OAuth2SecurityConfig](https://github.com/ImGdevel/spring-security-jwt-ouaht2/blob/928a728ef94d6b3e2ab30a3256cd908561d5ad27/src/main/java/com/study/security/application/security/oauth/config/OAuth2SecurityConfig.java) | Login·user service·요청 저장소 | [OAuth2](oauth2-oidc) |
| [인가 요청 쿠키 저장소](https://github.com/ImGdevel/spring-security-jwt-ouaht2/blob/928a728ef94d6b3e2ab30a3256cd908561d5ad27/src/main/java/com/study/security/application/security/oauth/repository/HttpCookieOAuth2AuthorizationRequestRepository.java) | 직렬화 저장·로드와 제거 메서드 | [브라우저](browser-security) |
| [SerializationUtil](https://github.com/ImGdevel/spring-security-jwt-ouaht2/blob/928a728ef94d6b3e2ab30a3256cd908561d5ad27/src/main/java/com/study/security/common/utils/SerializationUtil.java) | JSON과 Base64url | [브라우저](browser-security) |

## 후속 탐색

[TokenRefreshService](https://github.com/ImGdevel/spring-security-jwt-ouaht2/blob/928a728ef94d6b3e2ab30a3256cd908561d5ad27/src/main/java/com/study/security/application/security/jwt/service/TokenRefreshService.java)와 [README](https://github.com/ImGdevel/spring-security-jwt-ouaht2/blob/928a728ef94d6b3e2ab30a3256cd908561d5ad27/README.md)를 시작점으로 재발급·저장소·로그아웃 경로를 읽는다. 이번 단계에서 동시성·rotation·폐기를 검증한 것으로 표시하지 않는다.

## 코드에서 분리한 질문

- 서명 외 issuer·audience·필수 claim을 어디서 요구할 것인가.
- 반복 파싱과 오류 응답 계약을 어떻게 검사할 것인가.
- refresh 쿠키의 CSRF 조건을 어떻게 검증할 것인가.
- 인가 요청 쿠키의 인코딩과 무결성을 어디서 구분할 것인가.

실행으로 확정한 취약점 목록이 아니다. [학습 방식](study-method)에 따라 공식 근거와 반례로 확인할 탐색 지점이다.
