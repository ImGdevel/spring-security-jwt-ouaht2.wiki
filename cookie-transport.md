# 쿠키 전송과 보관 계약

상위 문서: [브라우저 보안](browser-security)

## 판단 축

| 속성 | 담당 범위 | 구분할 점 |
| --- | --- | --- |
| Domain 생략 | 발급 host 범위 | 서브도메인 전체 공유와 다름 |
| Path | 요청 경로 선택 | 강한 보안 격리 경계가 아님 |
| Secure | HTTPS 전송 조건 | 토큰 내용의 암호화와 다름 |
| HttpOnly | 스크립트 쿠키 읽기 제한 | 스크립트가 요청을 보내는 것까지 막지 않음 |
| SameSite | site 관계에 따른 첨부 조건 | CORS의 origin과 기준이 다름 |
| Max-Age·Expires | 브라우저 보관 수명 | 서버 토큰 폐기와 다름 |

SameSite=None은 Secure와 함께 사용해야 한다. Lax·Strict를 선택해도 요청 종류와 로그인 콜백 방식에 따른 영향을 확인한다. 쿠키 삭제는 생성 때의 Domain·Path 범위도 맞춰야 한다. [Mozilla 쿠키 문서](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie).

## Refresh와 CSRF 쿠키

refresh 쿠키는 갱신 자격을 보관한다. CSRF 쿠키는 요청 위조 방어의 토큰 저장에 사용한다. 이름이 둘 다 token이어도 같은 역할이 아니며 HttpOnly 정책을 일괄 적용하지 않는다.

이번 [서버 실습](csrf-cors-labs)은 CSRF 쿠키를 HttpOnly로 두고, 읽을 토큰을 /csrf 응답으로 받는다. 브라우저에서 쿠키 원문을 읽어 헤더로 보내는 SPA 방식과 다르다. 어떤 표현을 보낼지는 [CSRF 처리기](csrf-token-flow)와 맞춰야 한다.

## 브라우저 검증 설계

| 조건 | 관찰 |
| --- | --- |
| 동일 host, 다른 path | 쿠키가 붙는 경로 |
| app과 api 서브도메인 | 다른 origin·같은 site 조건 |
| 다른 site | SameSite 정책별 첨부 여부 |
| fetch credentials 변화 | 요청 쿠키와 응답 접근 |
| 발급·삭제·재발급 | 실제 cookie jar의 잔여 항목 |
| 인증 콜백 | 리다이렉트·메서드별 쿠키 전달 |

[실제 브라우저 실습](cookie-browser-labs)에서 localhost의 포트 차이, localhost와 127.0.0.1의 site 차이, credentials, Lax·Strict와 HttpOnly를 확인했다. 표의 서브도메인·Path·재발급·인증 콜백은 미실행이다. MockMvc에 쿠키를 수동으로 넣은 성공 결과는 브라우저의 자동 전송 증거가 아니다.

확장: [Origin과 CORS](cors-origin-site), [CSRF](csrf-token-flow), [Refresh](token-lifecycle).
