# BFF와 브라우저 세션 구조

상위 문서: [브라우저 보안](browser-security)

확인: 2026-09-06. 공식 근거와 학습용 설계를 구분한다. 이 페이지의 통합 시나리오는 미실행이다.

## 토큰 보관 위치

브라우저 애플리케이션의 BFF는 OAuth 토큰을 백엔드에서 관리하고 브라우저 요청을 자원 서버로 중계하는 구조다. 브라우저는 BFF와의 세션 쿠키를 사용한다. 토큰을 서버에서 받더라도 access token을 다시 브라우저에 전달하는 token-mediating backend와 구분한다. [RFC 10017 §6](https://datatracker.ietf.org/doc/rfc10017/).

| 구조 | 브라우저 보관 | 서버 책임 |
| --- | --- | --- |
| BFF | 세션 식별 쿠키 | OAuth client·토큰·API 중계 |
| 토큰 중개 백엔드 | access token | 교환·refresh 관리, API 직접 호출 가능 |
| 브라우저 OAuth client | 토큰 | 자원 서버 검증, public client 보호 |

## 요청 흐름

```mermaid
flowchart LR
    B["브라우저·세션 쿠키"] --> F["BFF·OAuth Client"]
    F --> I["인가 서버"]
    F --> R["자원 서버·Access Token 검증"]
    F --> S["세션·토큰 저장소"]
    classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
    class B,F,I,R,S primary
```

BFF를 사용해도 악성 스크립트가 현재 브라우저를 통해 요청하는 위험은 남는다. 토큰 탈취 노출 범위를 줄이는 것과 모든 XSS 영향을 제거하는 것은 다르다. 쿠키 기반 상태 변경에는 CSRF 방어가 필요하다. [RFC 10017의 BFF 위협 분석](https://datatracker.ietf.org/doc/rfc10017/), [CSRF 흐름](csrf-token-flow).

## Spring 책임 분리

OAuth2AuthorizedClient는 클라이언트 등록·사용자와 access/refresh를 연결하는 모델이다. 저장·로드와 인가·재인가를 담당하는 서비스를 분리해서 읽는다. 이 지원만으로 임의 API 프록시의 접근 통제까지 완성되지는 않는다. [OAuth2 Client 핵심 인터페이스](https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/client/core.html).

아래는 구현 전 결정할 설계 항목이다.

| 경계 | 결정할 내용 |
| --- | --- |
| 브라우저 → BFF | 세션 만료·쿠키 범위·CSRF·로그인 재개 |
| BFF → API | 허용 목적지·경로·메서드·토큰 audience |
| 헤더 전달 | 외부 입력 Authorization과 내부 토큰의 혼동 방지 |
| 동시 갱신 | 한 사용자의 여러 요청이 refresh를 동시에 쓰는 경우 |
| 사용자별 캐시 | 응답 캐시에서 세션·tenant 격리 |
| 로그아웃 | BFF 세션·저장 토큰·공급자 세션의 처리 순서 |

사용자가 지정한 임의 URL로 토큰을 붙여 중계하지 않는다. 허용 자원 서버와 사용자 권한을 연결하고, 실패 응답·리다이렉트 처리 중에도 토큰이 다른 목적지로 전달되지 않도록 설계한다.

## 검증 행렬

브라우저에 OAuth 토큰이 노출되는지, 세션 없는 중계가 거절되는지, CSRF 없는 쓰기가 거절되는지, 다른 사용자 캐시가 섞이지 않는지, 갱신 실패 시 로그인으로 복구되는지 확인한다. 한 서버의 세션 삭제 후 다른 인스턴스 요청도 검사한다.

현재 프로젝트는 이 구조로 전환하지 않았다. 기존 [쿠키 실습](cookie-browser-labs)은 자동 전송 조건만 확인했다. 연결: [Refresh 원자성](refresh-rotation-atomicity), [로그아웃](logout-revocation).
