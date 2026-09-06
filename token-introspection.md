# Opaque Token과 Introspection

상위 문서: [인증과 프로토콜](security-fundamentals-index) · 선행: [JWT 검증](jwt-validation), [토큰 수명](token-lifecycle)

확인: 2026-09-06. RFC 7662와 Spring Security 6.5 Servlet Resource Server 문서 기준이다. introspection 서버 연동은 미실행이다.

## 표현과 검증 방식

Opaque는 소비자가 토큰 내부 형식을 해석하지 않는 취급 방식이다. introspection은 서버에 토큰 상태를 질의하는 프로토콜이다. JWT 형식의 토큰도 introspection 대상으로 삼을 수 있다. [Spring Opaque Token](https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/resource-server/opaque-token.html).

| 선택 | 검증 경로 | 시간·장애 조건 |
| --- | --- | --- |
| JWT 로컬 검증 | 신뢰한 키와 claim 정책 | 키 조회·캐시, 토큰에 담긴 상태의 수명 |
| introspection | 신뢰한 서버의 활성 상태 응답 | 요청 지연·서버 가용성·응답 캐시 |
| JWT와 별도 폐기 상태 조회 | 서명 검증 후 애플리케이션 상태 확인 | 두 검사의 계약·저장소 비용 |

표는 설계 비교다. JWT는 항상 폐기 불가능하고 introspection은 항상 즉시 폐기된다는 이분법으로 선택하지 않는다. 어느 상태를 어디서 조회하고 얼마나 캐시하는지가 실제 지연을 결정한다.

## 요청과 응답

자원 서버는 토큰을 introspection 엔드포인트에 전달하고 그 엔드포인트에 접근할 자격을 증명한다. 응답의 active는 활성 여부를 나타내며 scope·client_id·sub·exp·aud 등의 메타데이터가 추가될 수 있다. [RFC 7662 §2](https://www.rfc-editor.org/rfc/rfc7662.html#section-2).

```json
{
  "active": true,
  "sub": "user-42",
  "scope": "orders.read",
  "aud": "orders-api"
}
```

위 JSON은 응답 모양을 설명하는 예시다. active=true가 모든 업무 권한을 허용한다는 뜻은 아니다. 자원 서버는 필요한 scope와 서비스의 대상·소유권 정책을 이어서 판단한다. inactive 결과와 엔드포인트 인증 실패·timeout도 운영 기록에서 구분한다.

## Spring 연결

Boot의 resourceserver.opaquetoken 아래에 introspection-uri·client-id·client-secret을 설정하는 경로와 커스텀 OpaqueTokenIntrospector 경로가 있다. 실제 자격은 소스나 Wiki에 넣지 않고 실행 환경에서 공급한다. 기본 scope 변환은 SCOPE_ 접두 authority를 만든다. 커스텀 변환을 추가하면 인가 규칙과 함께 확인한다. [Servlet 구성과 변환](https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/resource-server/opaque-token.html).

현재 프로젝트의 JJWT parser에 introspection URL 하나를 넣어 전환하는 구조는 아니다. Bearer 인증 처리, 인증 결과 principal, 권한 변환, 서버 접근 자격의 책임을 구성해야 한다. 여기서는 라이브러리 선택지로 비교하며 프로젝트 코드를 변경하지 않았다. [구현 현황](project-map).

## 캐시와 폐기

다음은 학습용 설계 항목이다. 활성 응답 캐시는 네트워크 비용을 줄이지만 그 기간만큼 폐기 반영이 늦어질 수 있다. exp가 있으면 남은 수명과 TTL을 대조한다. 만료 정보가 없을 때의 정책도 정한다. RFC는 캐시로 인해 상태가 낡을 수 있는 보안·성능 절충을 다룬다. [RFC 7662 §4](https://www.rfc-editor.org/rfc/rfc7662.html#section-4).

| 사건 | 설계·검증 항목 |
| --- | --- |
| active=false | 인증 거절, 임의 principal 생성 금지 |
| 정상 응답이지만 scope 부족 | 인증 성공과 업무 인가 실패 구분 |
| endpoint timeout | 검증 실패를 성공으로 바꾸지 않는 오류 정책 |
| introspection 자격 오류 | 사용자 토큰 오류와 운영 원인 구분 |
| 활성 캐시 중 토큰 폐기 | 재질의까지 허용되는 시간 측정 |
| 캐시 만료 동시 발생 | 요청 집중·timeout·재시도 상한 측정 |

관찰 지표는 처리 지연, 상태별 실패 수, 캐시 적중률, 폐기 반영 지연이다. 토큰 원문·client secret은 로그 값으로 사용하지 않는다.

## 학습 연결

개별 토큰 상태를 묻는 introspection과 공개키를 가져오는 [JWKS](jwks-key-rotation)는 조회 대상이 다르다. 어느 쪽을 택해도 [객체 소유권](method-security-ownership)은 별도다. [Refresh·로그아웃](token-lifecycle)에서는 갱신 토큰 폐기와 access 요청 거절 시점을 연결한다.
