# 세션·쿠키·CSRF·CORS

상위 문서: [개념 연결 그래프](study-map)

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

표는 미실행 설계다. curl은 브라우저의 SameSite·CORS 동작을 재현하지 못하므로 서버 테스트와 브라우저 테스트를 구분한다.

확장: [OAuth2/OIDC](oauth2-oidc), [Refresh](token-lifecycle), [BFF](study-map).
