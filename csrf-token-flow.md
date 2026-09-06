# CSRF 토큰 저장과 전달

상위 문서: [브라우저 보안](browser-security)

## 세 가지 책임

| 구성 | 책임 | 이번 실습 |
| --- | --- | --- |
| 저장소 | 기대하는 토큰 저장·로드 | CookieCsrfTokenRepository |
| 요청 처리기 | 노출 표현과 제출 값 해석 | XorCsrfTokenRequestAttributeHandler |
| 필터 | 보호 대상 요청의 일치 검사 | CsrfFilter |

Cookie 저장소는 XSRF-TOKEN을 저장하고 X-XSRF-TOKEN 헤더 등을 읽는다. XOR 처리기는 노출 토큰에 무작위 마스킹을 적용하고 제출 값을 해석한다. [Spring CSRF](https://docs.spring.io/spring-security/reference/6.5/servlet/exploits/csrf.html).

## 이번 흐름

1. GET /csrf에서 지연된 토큰을 실제로 읽는다.
2. 쿠키에는 저장 토큰, 응답 body에는 마스킹된 토큰이 나온다.
3. POST에 쿠키와 body에서 받은 토큰을 헤더로 보낸다.
4. 요청 처리기가 해석한 값과 저장 토큰을 비교한다.

[실습](csrf-cors-labs)에서 쿠키만·헤더만·틀린 헤더는 403, 둘이 맞으면 204였다. 쿠키 원문을 헤더에 복사한 경우도 이번 XOR 구성에서는 403이었다. 이 결과를 모든 SPA 처리기 구성에 일반화하지 않는다.

## SPA 방식과 수명 주기

쿠키를 JavaScript로 읽어 raw token을 보내는 방식은 그 표현을 해석하는 SPA 구성이 필요하다. 이번 실습은 HttpOnly 쿠키와 토큰 응답 방식이다.

인증 성공·로그아웃으로 CSRF 토큰이 제거되는 흐름에서는 새 토큰 수신 시점까지 설계해야 한다. 응답 토큰의 값이 바뀌었다는 사실만으로 저장소 토큰도 교체됐다고 보지 않는다. 마스킹과 저장 토큰 수명을 나눠 살핀다.

## 의미의 한계

CSRF 토큰은 사용자 인증이나 일회용 업무 명령 ID가 아니다. 이번 실습의 같은 토큰으로 두 번 성공한 요청은 업무 멱등성을 제공하지 않는다는 관찰이다. 실제 refresh 회전·로그아웃·서브도메인 쿠키 위조·브라우저 XSS는 검증 범위 밖이다.

확장: [쿠키 계약](cookie-transport), [토큰 수명](token-lifecycle), [서버 실습](csrf-cors-labs).
