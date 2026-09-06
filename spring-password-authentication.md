# 사용자 조회와 비밀번호 인증

상위 문서: [Spring Security 공식 문서 정리](spring-security-reference)

기준: Spring Security 6.5 Servlet Reference, 확인 2026-09-06. 조회한 문서 표시는 6.5.11이며 기존 독립 실습의 6.5.7과 구분한다. 아래 요약의 신규 통합 테스트는 실행하지 않았다.

## 공식 원문

- [DaoAuthenticationProvider](https://docs.spring.io/spring-security/reference/6.5/servlet/authentication/passwords/dao-authentication-provider.html): 사용자 조회와 비밀번호 비교.
- [Password Storage](https://docs.spring.io/spring-security/reference/6.5/features/authentication/password-storage.html): 단방향 인코딩·위임·업그레이드.
- [Authentication Architecture](https://docs.spring.io/spring-security/reference/6.5/servlet/authentication/architecture.html): 인증 결과 처리.

## 책임 분리

| 구성 요소 | 하는 일 | 하지 않는 일 |
| --- | --- | --- |
| UserDetailsService | 사용자별 저장 정보 조회 | 그 자체로 제출 비밀번호 인증 완료 |
| UserDetails | 비밀번호 표현·권한·계정 상태 제공 | HTTP 성공 응답 |
| PasswordEncoder | 저장 표현 생성·일치 검사 | 사용자 검색·로그인 세션 생성 |
| DaoAuthenticationProvider | 조회 결과와 자격으로 인증 | 모든 OAuth·JWT 방식 처리 |

사용자명·비밀번호 입력은 인증 필터에서 UsernamePasswordAuthenticationToken으로 전달된다. DaoAuthenticationProvider가 UserDetailsService에서 사용자를 읽고 PasswordEncoder로 비밀번호를 검사한다. 성공 결과의 principal은 이 흐름에서 UserDetails가 될 수 있다.

## 비밀번호 저장 계약

PasswordEncoder는 복호화용 암호화를 제공하는 인터페이스가 아니다. 저장한 표현과 제출 원문을 matches로 대조한다. salt를 사용하는 구현에서는 같은 원문을 다시 encode한 문자열과 저장 문자열을 단순 비교하는 방식이 맞지 않는다.

DelegatingPasswordEncoder의 저장 형식은 `{id}encodedPassword`이며 id로 비교에 사용할 인코더를 선택한다. 현재 인코더로 새 값을 저장하면서 과거 표현의 검증을 지원할 수 있다. 접두사 누락·알 수 없는 id는 저장 데이터와 인코더 매핑의 계약 문제로 조사한다.

| 기능 | 용도 | 별도 결정 |
| --- | --- | --- |
| encode | 새 비밀번호 저장 표현 | 선택 알고리즘·비용 |
| matches | 원문과 저장값 대조 | 잘못된 자격 응답 |
| upgradeEncoding | 더 강한 저장 표현 필요 여부 | 언제 저장소를 갱신할지 |

문서는 adaptive one-way function의 비용 조정을 설명한다. 개발 장비의 처리 시간을 운영 로그인 용량으로 일반화하지 않는다. 저장 표현 업그레이드도 검증 성공과 저장 갱신의 경계를 구분한다.

## 계정 상태와 오류

UserDetails의 disabled·locked·계정 만료·credentials 만료 같은 상태를 읽는 흐름을 확인한다. 비밀번호가 맞는지만 검사하는 자체 코드로 표준 계정 상태 검사를 빠뜨리지 않는다. 사용자 부재와 자격 오류의 외부 표시, 내부 진단은 서비스 정책으로 분리한다.

## 검증 항목

정상·오류 비밀번호, 없는 사용자, 잠긴 계정, 알 수 없는 encoder id, 과거 해시의 로그인, 업그레이드 저장 실패를 입력으로 둔다. 반환 principal·권한·credentials 정리와 저장 변경을 관찰한다.

이 Wiki의 JJWT 검사는 비밀번호 인증 실습이 아니다. 프로젝트가 실제 어떤 UserDetailsService·PasswordEncoder를 조립하는지는 [고정 커밋 코드](project-map)에서 추가 추적해야 한다.
