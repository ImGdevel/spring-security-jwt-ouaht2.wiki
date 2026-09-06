# Origin·Site와 CORS

상위 문서: [브라우저 보안](browser-security)

## Origin과 Site

일반적인 HTTP(S) origin은 scheme·host·port로 구분한다. Site는 등록 가능 도메인과 scheme을 기준으로 비교하므로, 서로 다른 origin이 같은 site일 수 있다. [HTML origin 정의](https://html.spec.whatwg.org/multipage/browsers.html#origin), [Mozilla site 설명](https://developer.mozilla.org/en-US/docs/Glossary/Site).

| 비교 | Origin | Schemeful site |
| --- | --- | --- |
| https://app.example.com ↔ https://api.example.com | 다름 | 같음 |
| https://app.example.com ↔ https://app.example.com:8443 | 다름 | 같음 |
| http://app.example.com ↔ https://app.example.com | 다름 | 다름 |
| https://app.example.com ↔ https://other.example.org | 다름 | 다름 |

일반 HTTP(S) 예시이며 opaque origin이나 public suffix 예외를 생략했다.

## Preflight와 실제 요청

브라우저는 조건에 따라 OPTIONS로 메서드·헤더 허용 여부를 먼저 확인한다. credentials를 포함하는 응답 접근에는 구체적인 허용 origin과 credentials 정책이 필요하며 단순한 별표 허용으로 대체할 수 없다. [Fetch CORS 프로토콜](https://fetch.spec.whatwg.org/#http-cors-protocol).

CORS 실패가 항상 서버에 요청 자체가 도착하지 않았다는 뜻은 아니다. preflight 없는 요청은 서버에 도달한 뒤 브라우저에서 응답 접근이 막힐 수 있다. 서버의 인증·인가·CSRF를 따로 유지한다.

Spring에서는 preflight가 인증 쿠키를 포함하지 않는 상황을 고려해 CORS 처리가 보안 인증보다 먼저 이뤄지도록 구성한다. [Spring CORS](https://docs.spring.io/spring-security/reference/6.5/servlet/integrations/cors.html).

## 실행과 한계

[서버 실습](csrf-cors-labs)은 허용 preflight 200, 미허용 origin·method 403을 확인했다. 실제 POST는 허용 origin이어도 CSRF가 없으면 403이었다. 해당 응답에는 허용 origin 헤더가 남아 있어 CORS 통과와 업무 요청 수용이 다름을 보여준다.

이 결과는 Spring 서버 동작이다. 별도의 [브라우저 실습](cookie-browser-labs)에서는 preflight 발생·응답 접근·쿠키 첨부를 로컬 HTTP 환경에서 확인했다. 단순 POST는 CORS 응답 접근이 실패해도 서버 상태를 바꿨고, 거절된 preflight 뒤에는 POST가 없었다. preflight 캐시와 프로젝트 통합은 미검증이다.

확장: [쿠키](cookie-transport), [CSRF](csrf-token-flow), [실습 목록](security-labs).
