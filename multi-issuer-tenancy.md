# 다중 Issuer와 Tenant 격리

상위 문서: [토큰 운영](token-operations-index)

확인: 2026-09-06. 공식 근거와 학습용 설계를 구분한다. 이 페이지의 통합 시나리오는 미실행이다.

## 두 종류의 분류

토큰을 어느 발급자의 규칙으로 검증할지와, 검증된 사용자가 어느 tenant 데이터에 접근할지는 별도 판정이다. 한 issuer가 여러 tenant를 담당할 수도 있다. issuer 개수를 업무 tenant 개수로 그대로 치환하지 않는다.

Spring Resource Server는 JwtIssuerAuthenticationManagerResolver로 신뢰한 issuer별 인증 처리를 선택할 수 있다. `fromTrustedIssuers`는 허용 발급자를 명시하는 진입점이다. 임의 iss에서 인증 관리자를 만들지 말라는 공식 지침을 따른다. [Spring Multi-tenancy](https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/resource-server/multitenancy.html).

## 판정 파이프라인

1. 아직 검증하지 않은 iss는 허용 목록에서 후보 구성을 찾는 용도로만 사용한다.
2. 해당 구성의 신뢰한 키와 알고리즘으로 서명·issuer·시간·대상 정책을 검증한다.
3. 검증된 식별자를 내부 사용자·tenant 관계로 매핑한다.
4. URL·헤더로 요청한 tenant와 실제 접근 권한을 대조한다.
5. 조회·캐시·후속 호출에도 확정한 tenant 범위를 적용한다.

| 입력 | 처리 계약 |
| --- | --- |
| 모르는 issuer | 임의 discovery·키 조회로 확장하지 않음 |
| 신뢰한 issuer, 서명 오류 | 후보 선택 이후 인증 거절 |
| 신뢰한 issuer, 다른 audience | 해당 API 정책으로 거절 |
| tenant 헤더와 권한 불일치 | 헤더를 권한의 근거로 사용하지 않음 |

## 식별·캐시 설계

다음은 애플리케이션 설계 항목이다. 사용자 캐시를 sub 단독으로 키잉하면 두 issuer의 같은 sub가 충돌할 수 있다. 키 캐시도 kid 단독의 전역 공간으로 합치지 않는다. issuer와 키 출처의 경계를 보존한다. 업무 응답 캐시는 tenant·사용자·권한 변화 조건을 검토한다.

동적 tenant 등록은 신뢰 목록 변경 작업이다. 등록 승인, 키 출처, issuer 제거, 기존 캐시 처리, 감사 기록을 함께 관리한다. 한 발급자의 장애가 다른 발급자 인증 지연으로 번지는지 측정한다.

## 반례 행렬

| 조합 | 관찰 |
| --- | --- |
| issuer A·B의 동일 sub | 내부 계정이 섞이지 않음 |
| issuer A·B의 동일 kid | 올바른 키 출처 선택 |
| A 사용자로 B tenant URL | 객체·목록·집계 모두 격리 |
| B issuer 중단 | A 요청의 지연·성공률 |
| issuer 등록 취소 | 캐시된 인증 처리와 새 요청의 정책 |
| 비동기 작업 전달 | 확정 tenant가 다음 worker에 남지 않음 |

프로젝트가 현재 다중 issuer를 수용한다는 뜻은 아니다. 연결: [JWKS 운영](jwks-cache-operations), [계정 식별](oauth-account-linking), [객체 인가](object-authorization-data), [컨텍스트 전파](security-context-async).
