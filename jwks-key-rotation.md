# JWKS와 서명 키 교체

상위 문서: [인증과 프로토콜](security-fundamentals-index) · 선행: [JWT 검증 계약](jwt-validation)

확인: 2026-09-06. RFC 7517, Spring Security 6.5 Servlet Resource Server 문서 기준이다. 원격 키 교체·캐시 장애 실험은 미실행이다.

## 키 표현과 신뢰

| 키워드 | 역할 | 신뢰 경계 |
| --- | --- | --- |
| JWK | 키를 JSON으로 표현 | 공개키와 비밀키 재료를 구분 |
| JWKS | keys 배열에 키 집합 표현 | 공개 검증 엔드포인트에 비밀 재료를 게시하지 않음 |
| kid | 키 선택을 돕는 식별자 | 일치 자체가 발급자 신뢰를 증명하지 않음 |
| kty·alg·use·key_ops | 키 종류·알고리즘·사용 목적 | 수용 알고리즘 정책과 대조 |
| issuer | 토큰 발급 주체 계약 | 신뢰한 설정에서 결정 |

JWK는 공개키만을 표현하는 형식이 아니다. 대칭키나 비밀키 표현도 가능하므로, 공개 JWKS에 무엇을 내보낼지 별도 통제가 필요하다. [RFC 7517 §4·5·9](https://www.rfc-editor.org/rfc/rfc7517.html#section-4).

요청 JWT의 임의 URL이나 kid로 신뢰할 키 서버를 결정하지 않는다. 사전에 정한 issuer와 키 출처에서 후보 키를 찾고, 서명뿐 아니라 claim 수용 정책을 확인한다. [JWT 보안 기준](https://www.rfc-editor.org/rfc/rfc8725.html#section-3).

## Spring 구성 선택

| 구성 | 용도 | 따로 확인할 조건 |
| --- | --- | --- |
| issuer-uri | 발급자 메타데이터로 키 위치 발견 | discovery 접근성과 issuer 검증 |
| issuer-uri와 jwk-set-uri | 키 주소를 명시하면서 issuer 계약 유지 | 키 URL 변경 관리 |
| 커스텀 JwtDecoder | 알고리즘·검증기·HTTP·캐시 정책 제어 | 자동 구성이 해 주던 검증의 보존 |

아래는 Boot Resource Server용 구성 예시다. 주소는 설명용이며 실행하지 않았다. 두 속성을 함께 쓰면 키 주소를 직접 지정하면서 issuer 검증 계약을 유지할 수 있다. 직접 decoder Bean을 등록하는 경우에는 검증기 설정을 별도로 검토한다. [Spring JWT 구성](https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/resource-server/jwt.html).

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://issuer.example.org
          jwk-set-uri: https://issuer.example.org/oauth2/jwks
```

서버가 기동되는 시점과 첫 토큰을 검증하는 시점의 네트워크 접근을 따로 측정한다. 키 캐시와 HTTP timeout은 조정 대상이며, 특정 기본 TTL이나 장애 시 수용을 모든 버전의 계약으로 외우지 않는다. 키를 얻었어도 audience·토큰 용도 정책이 완성되는 것은 아니다.

## 교체 시나리오

다음은 정상 교체를 위한 학습용 운영 설계다. 구현별 캐시 갱신 방식을 측정한 뒤 간격을 정한다.

| 단계 | 발급 | JWKS | 검증 관찰 |
| --- | --- | --- | --- |
| 기존 운영 | K1 | K1 | 기존 토큰 수용 |
| 새 키 공개 | K1 | K1·K2 | K2가 배포·조회되는지 |
| 발급 전환 | K2 | K1·K2 | 두 세대의 유효 토큰 수용 |
| 이전 키 종료 | K2 | K2 | K1 토큰 잔여 수명·캐시 영향 |

이전 키 제거 시점에는 마지막 발급 시각, 토큰 최대 수명, 허용 시간 오차와 검증 서버 캐시를 함께 본다. 키 유출은 정상 교체와 다르게 다룬다. JWKS에서 키를 지워도 모든 검증 서버가 즉시 그 키를 잊는다고 단정할 수 없으므로 긴급 차단 경로를 별도로 설계한다.

## 실패 행렬

| 조건 | 측정할 결과 |
| --- | --- |
| 처음 보는 kid | 재조회 여부·조회 횟수·최종 인증 결과 |
| 알 수 없는 kid 반복 | 요청 폭주·재조회 제한·응답 지연 |
| 키 서버 중단, 캐시 있음 | 캐시 정책에 따른 수용 여부 |
| 키 서버 중단, 캐시 없음 | 실패 응답과 timeout |
| 같은 kid에 다른 키 | 캐시 오염·선택 혼동 여부 |
| K1 제거 직후 | 인스턴스별 캐시 차이 |
| 서명 정상, issuer/audience 오류 | 키 교체와 무관하게 거절되는지 |

## 프로젝트 연결

현재 프로젝트의 HS256은 서명·검증에 대칭 비밀키를 사용한다. 공개 검증키 배포를 학습하려면 RS256 등 비대칭키 발급과 소비자 검증의 책임부터 나누어야 한다. 단순히 현재 secret을 JWKS로 공개하는 전환이 아니다. [프로젝트 코드](project-map).

기존 [필터 실습](filter-chain-labs)의 RS256 검사는 로컬 키를 사용한다. 원격 JWKS 동작을 실행한 증거로 재사용하지 않는다. 폐기 지연을 다른 방식으로 다루는 선택지는 [introspection](token-introspection)에서 비교한다.
