# 실습과 검증 목록

상위 문서: [Home](Home)

## 실행 완료

| 실습 | 환경 | 결과 | 포함하지 않은 경계 |
| --- | --- | --- | --- |
| [JJWT 검증](jwt-validation-labs) | JJWT 0.12.6, 고정 시계 | 13개 검사 | HTTP, 프로젝트 필터 |
| [필터 체인 요청](filter-chain-labs) | Security 6.5.7, MockMvc, RS256 | 17개 요청 시나리오, JUnit 1개 | 네트워크·프로젝트 커스텀 필터 |
| [CSRF와 CORS 서버 경계](csrf-cors-labs) | Security 6.5.7, 실제 쿠키 저장소·MockMvc | 13개 시나리오, JUnit 1개 | 실제 브라우저의 쿠키 전송 |
| [실제 브라우저 쿠키·CORS](cookie-browser-labs) | Chromium, 로컬 HTTP 두 포트·두 host | 버튼 검사 9개·링크 이동 1건 | HTTPS·OAuth·프로젝트 refresh |
| [비동기 인증 컨텍스트](security-context-labs) | Security 6.5.7, 실제 단일 worker | JUnit 3개 통과 | @Async·큐·프로젝트 실행 경로 |

개수는 각 실습의 검사 단위를 따른다. 서로 다른 단위를 합쳐 전체 테스트 수로 표시하지 않는다.

## 후속 실증

새로 분리한 [JWKS 운영](jwks-cache-operations), [데이터 인가](object-authorization-data), [Refresh 원자성](refresh-rotation-atomicity), [계정 연결](oauth-account-linking), [BFF](bff-session-architecture), [다중 issuer](multi-issuer-tenancy), [로그아웃](logout-revocation)은 통합 미실행이다. 각 문서의 행렬을 다음 실험 입력으로 사용한다. 비동기 컨텍스트는 [executor 실습](security-context-labs)만 실행했으며 @Async·큐 통합은 남아 있다.

| 출발 문서 | 남은 질문 | 필요한 환경 |
| --- | --- | --- |
| [쿠키 전송](cookie-transport) | 로컬 HTTP에서 확인한 조건이 HTTPS·Secure·None에서도 어떻게 적용되는가 | HTTPS 브라우저·서로 다른 origin/site |
| [CSRF 토큰 흐름](csrf-token-flow) | 로그인·로그아웃 뒤 토큰을 언제 다시 받는가 | 실제 인증 수명 주기 |
| [OAuth2/OIDC](oauth2-oidc) | code·state·PKCE·nonce의 불일치를 거절하는가 | 로컬 인가 서버 |
| [토큰 수명](token-lifecycle) | 동시 refresh와 재사용 탐지가 원자적인가 | Redis와 실패 주입 |
| [JWKS 운영](jwks-cache-operations) | 교체·알 수 없는 kid·키 서버 중단 시 어떻게 되는가 | 원격 키 서버·캐시 계측 |
| [객체 소유권](object-authorization-data) | 같은 역할의 타인·다른 tenant를 거절하는가 | 실제 서비스 프록시·DB |
| [Introspection](token-introspection) | 캐시와 장애가 폐기 반영에 미치는 영향은 무엇인가 | 상태 서버·실패 주입 |
| [프로젝트 연결](project-map) | 커스텀 필터가 표준 경로와 어떻게 다른가 | 프로젝트 HTTP 통합 |

각 결과에는 버전·입력·관찰·실행 범위를 남긴다. 문서의 예제·설계를 실제 검증으로 바꾸는 기준은 [학습 방식](study-method)을 따른다.

[서비스 설계 6편](service-security-design-index)의 시간축·장애 주입·정책 배포 행렬도 통합 미실행이다. 가상 반례와 실제 실행 보고서를 혼동하지 않는다.

## 다음 실험의 완료 기준

| 우선 | 실험 | 통과 판정 | 남길 증거 |
| --- | --- | --- | --- |
| 1 | 프로젝트 커스텀 필터 | 정상·누락·오류 토큰의 응답과 principal 계약 | 고정 커밋·resolved 버전·HTTP 결과 |
| 2 | Refresh 경쟁 | 전이 성공 수·최종 family 상태가 선택한 재사용 정책과 일치 | 동시 요청 순서·저장 상태·응답 |
| 3 | 객체 인가 | 타인·다른 tenant 차단, 본인 접근 유지 | 실제 Bean·DB 결과·거절 경로 |
| 4 | JWKS 교체 | 두 키 세대·cold/warm cache·중단 결과의 계약 일치 | 키 endpoint 조회 로그·decoder 결과 |
| 5 | HTTPS 쿠키·CSRF | 쿠키 조건과 서버 요청 수용을 각각 확인 | 브라우저 요청·서버 변경 기록 |

미실행 항목을 모두 충족했다는 총괄 점수는 부여하지 않는다. 결과는 실험별 경계와 실패 입력을 포함해야 한다.

[공식 문서 정리](spring-security-reference)의 Provider·비밀번호 인증·요청 간 context 저장·세션 전략·응답 헤더 전체는 신규 실행하지 않았다. 기존 테스트의 성공을 이 영역 전체로 확대하지 않는다.
