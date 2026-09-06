# 브라우저 보안 목차

상위 문서: [Home](Home)

## 주제별 문서

| 문서 | 내용 | 상태 |
| --- | --- | --- |
| [BFF와 세션 구조](bff-session-architecture) | 보관 책임·중계·CSRF | 공식 근거·설계 |
| [쿠키 전송과 보관](cookie-transport) | 속성, refresh·CSRF 쿠키, 전송 행렬 | 공식 근거·로컬 HTTP 브라우저 실습 |
| [Origin·Site와 CORS](cors-origin-site) | origin/site 비교, preflight, credentials | 공식 근거·서버 실습 |
| [CSRF 토큰 저장과 전달](csrf-token-flow) | 저장소, XOR 표현, SPA와 토큰 수명 | 공식 근거·서버 실습 |
| [실제 브라우저 쿠키·CORS 실습](cookie-browser-labs) | credentials, SameSite, 단순 POST·preflight | 버튼 검사 9개·링크 이동 1건 확인 |
| [CSRF와 CORS 서버 실습](csrf-cors-labs) | 쿠키·헤더·Origin과 상태 변경 대조 | 13개 시나리오 통과 |

## 서로 다른 축

| 개념 | 결정하는 것 | 결정하지 않는 것 |
| --- | --- | --- |
| 세션 | 서버 상태와 요청의 연결 | 쿠키 사용 여부 전체 |
| HttpOnly | 스크립트의 쿠키 읽기 제한 | 브라우저 요청 전송 차단 |
| Secure | 쿠키 전송의 HTTPS 조건 | 업무 인가 |
| SameSite | 사이트 관계별 쿠키 전송 조건 | 모든 CSRF 방어 |
| CORS | 브라우저의 교차 origin 접근 정책 | 서버 인증·인가 대체 |
| CSRF 방어 | 자동 첨부 자격을 악용한 요청 방어 | XSS 해결 |

브라우저가 쿠키를 자동으로 보내는 경로는 서버 세션이 없어도 CSRF 관점에서 살핀다. 헤더 access API와 refresh 쿠키 엔드포인트의 조건은 다르다. [Spring CSRF](https://docs.spring.io/spring-security/reference/6.5/servlet/exploits/csrf.html).

## 저장소에서 나온 질문

SecurityConfig는 CSRF를 전체 비활성화하며 stateless를 이유로 설명한다. 동시에 refresh는 쿠키로 전달한다. “stateless이면 CSRF가 불필요”를 학습 규칙으로 일반화하지 않는다. 쿠키 속성·HTTP 메서드·Origin 처리·엔드포인트 동작을 함께 검사해야 한다. [구현 연결](project-map).

인가 요청 쿠키의 Base64url JSON 표현은 인코딩이다. 그 표현만으로 무결성이 보장되지는 않는다. 시작 요청과 콜백의 결합을 어디서 검증하는지 추적한다.

## 실험 행렬

| 요청 | 바꿀 조건 | 관찰 |
| --- | --- | --- |
| refresh POST | 동일 origin·다른 origin·다른 site | 쿠키 전송·서버 수용 |
| 보호 API | Bearer 없음·오류·정상 | 인증 응답 |
| preflight | 허용·미허용 origin | CORS 헤더·실제 요청 |
| OAuth callback | 시작 쿠키 없음·변조·재사용 | 요청 결합 검증 |
| logout | 인증·CSRF 조건 | 폐기와 쿠키 삭제 |

표의 프로젝트 refresh·OAuth 요청은 미실행이다. 독립 로컬 HTTP 환경의 실제 쿠키 전송과 CORS는 [브라우저 실습](cookie-browser-labs)에서 확인했다. 독립 공개 엔드포인트의 CSRF·CORS 서버 경계는 [13개 실습](csrf-cors-labs)으로 확인했다. MockMvc나 curl은 브라우저의 SameSite·CORS 동작을 대신하지 않는다.

확장: [OAuth2/OIDC](oauth2-oidc), [Refresh](token-lifecycle), [BFF](study-map).

Spring 공식 문서 정리: [핵심 동작과 구성](spring-exploit-protection).
