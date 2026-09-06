# 필터 체인과 JWT 요청 검증 실습

상위 문서: [Servlet 필터 체인](servlet-filter-chain)

실행: 2026-09-06 · Gradle 8.14.3 · Corretto 24.0.2 · Java 21 대상 컴파일.

Boot 3.5.9 BOM을 사용한 독립 구성에서 **17개 요청 시나리오를 통과**했다. 의존성 보고서에서 Spring Security 6.5.7, Spring Framework 6.2.15, Jackson 2.19.4를 확인했다. JWT 생성은 JJWT 0.12.6, 검증은 Spring의 NimbusJwtDecoder를 사용한다.

## 실행 계획과 범위

| 단계 | 수행 내용 | 결과 |
| --- | --- | --- |
| 범위 확정 | 저장소 설정과 기존 개념 문서 확인 | 커스텀 구현과 독립 표준 경로 구분 |
| 계약 정의 | 체인 선택·인증·인가·엔드포인트 결과 분리 | 17개 입력 시나리오 |
| 실행 | 서명 토큰을 Authorization 헤더로 전달 | 상태·challenge·body 검사 통과 |
| 근거 대조 | 공식 문서, resolved 의존성, JUnit 결과 | 버전과 범위 기록 |
| 문서 연결 | 그래프·목차·기존 설명 연결 | 본 실습 링크 추가 |

MockMvc 안에서 실제 FilterChainProxy, Bearer 인증 필터, JWT decoder, 인가와 MVC 컨트롤러가 실행된다. 네트워크 포트를 연 서버나 브라우저 실험은 아니다.

공식 설정에 따라 webAppContextSetup에 springSecurity를 적용했다. [MockMvc 설정](https://docs.spring.io/spring-security/reference/6.5/servlet/test/mockmvc/setup.html). 인증 결과를 만드는 jwt() postprocessor나 WithMockUser는 사용하지 않는다. 이 도구들은 다른 테스트에 유용하지만 이번 서명 검증 경로를 대신하지 않는다. [OAuth2 테스트 지원](https://docs.spring.io/spring-security/reference/6.5/servlet/test/mockmvc/oauth2.html).

## 구성과 수용 정책

| 구성 | 정책 |
| --- | --- |
| 첫 체인 | /api/**, Resource Server JWT 인증 |
| /api/public | 인가 permitAll |
| /api/orders | SCOPE_orders.read 필요 |
| 나머지 /api/** | 인증 필요 |
| 두 번째 체인 | /public 허용, 나머지 denyAll, 인증 진입점 401 |
| 검증 키 | 실행 시 생성한 RSA 키 쌍, RS256 |
| claim | issuer, audience, token_use=access, exp·sub 필수 |
| 시계 | 2026-09-06T00:00:00Z 고정, skew 0 |

검증기는 시간·issuer·앱 계약을 조합한다. setJwtValidator로 정책을 교체했으므로 필요한 시간 검사를 명시적으로 유지했다. scope는 기본 권한 변환을 사용한다. [Resource Server JWT](https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/resource-server/jwt.html).

모든 요청은 GET이며 CSRF 설정을 비활성화하지 않았다. 이 실습으로 변경 요청이나 refresh 쿠키의 CSRF 보호를 입증하지 않는다.

## 관찰 결과

| 번호 | 경로·입력 | 상태 | 추가 확인 |
| --- | --- | --- | --- |
| 1 | /public, 토큰 없음 | 200 | public body |
| 2 | /public, 잘못된 Bearer | 200 | decoder 호출 없음 |
| 3 | /api/public, 토큰 없음 | 200 | public body |
| 4 | /api/public, 잘못된 Bearer | 401 | invalid_token, decoder 호출 |
| 5 | /api/orders, 토큰 없음 | 401 | Bearer challenge |
| 6 | 정상 토큰·scope | 200 | member-7 principal |
| 7 | 다른 scope | 403 | insufficient_scope |
| 8 | scope 없이 role=USER | 403 | role이 scope로 자동 변환되지 않음 |
| 9 | 만료 토큰 | 401 | invalid_token |
| 10 | issuer 불일치 | 401 | invalid_token |
| 11 | audience 불일치 | 401 | invalid_token |
| 12 | refresh 용도 | 401 | invalid_token |
| 13 | 다른 키의 서명 | 401 | invalid_token |
| 14 | exp 누락 | 401 | 앱의 필수 claim 계약 |
| 15 | 없는 /api/unknown, 익명 | 401 | MVC 도달 전 인증 요구 |
| 16 | 같은 경로, 정상 토큰 | 404 | MVC에서 엔드포인트 없음 |
| 17 | /private, 익명 | 401 | fallback deny와 설정한 진입점 |

permitAll은 해당 인가 규칙을 허용한다. 앞선 Bearer 인증 필터가 잘못된 토큰을 수용하도록 만드는 설정은 아니다. 반대로 두 번째 체인에는 Resource Server를 구성하지 않아 /public의 Bearer를 decoder가 해석하지 않았다. 체인 선택은 처음 일치한 체인 기준이다. [Servlet 아키텍처](https://docs.spring.io/spring-security/reference/6.5/servlet/architecture.html).

401/403/404를 상태 코드만 외우지 않고 어느 처리 단계에서 나왔는지 함께 본다. 다른 entry point나 폼 로그인 구성에서는 응답 방식이 달라질 수 있다.

## 재현

빈 실습 폴더에 settings.gradle, build.gradle, src/test/java/study/FilterChainTest.java를 아래 내용으로 저장한다. Gradle 8.14.3과 JDK 21 이상을 사용한다. 실행 환경에서는 저장소의 8.14.3 wrapper를 복사해 사용했다.

settings.gradle:

```groovy
rootProject.name = 'security-filter-lab'
```

build.gradle:

```groovy
plugins { id 'java' }
repositories { mavenCentral() }
dependencies {
    testImplementation platform('org.springframework.boot:spring-boot-dependencies:3.5.9')
    testImplementation 'org.springframework:spring-webmvc'
    testImplementation 'org.springframework:spring-test'
    testImplementation 'org.springframework.security:spring-security-config'
    testImplementation 'org.springframework.security:spring-security-web'
    testImplementation 'org.springframework.security:spring-security-oauth2-resource-server'
    testImplementation 'org.springframework.security:spring-security-oauth2-jose'
    testImplementation 'org.springframework.security:spring-security-test'
    testImplementation 'jakarta.servlet:jakarta.servlet-api'
    testImplementation 'org.junit.jupiter:junit-jupiter'
    testImplementation 'io.jsonwebtoken:jjwt-api:0.12.6'
    testRuntimeOnly 'io.jsonwebtoken:jjwt-impl:0.12.6'
    testRuntimeOnly 'io.jsonwebtoken:jjwt-jackson:0.12.6'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}
tasks.withType(JavaCompile).configureEach { options.release = 21 }
test {
    useJUnitPlatform()
    testLogging { events 'passed', 'failed'; showStandardStreams = true }
}
```

Gradle 8.14.3이 설치돼 있다면 해당 폴더에서 gradle test --no-daemon을 실행한다. 같은 wrapper를 준비하려면 다음 PowerShell 명령을 사용한다. 다운로드 출처는 프로젝트의 고정 커밋이며 원본 Gradle 설정과 분리한다.

```powershell
$ErrorActionPreference = 'Stop'
$source = 'https://raw.githubusercontent.com/ImGdevel/spring-security-jwt-ouaht2/928a728ef94d6b3e2ab30a3256cd908561d5ad27'
New-Item -ItemType Directory -Force gradle/wrapper | Out-Null
foreach ($file in @('gradlew.bat', 'gradle/wrapper/gradle-wrapper.jar', 'gradle/wrapper/gradle-wrapper.properties')) {
    Invoke-WebRequest "$source/$file" -OutFile $file
}
.\gradlew.bat test --no-daemon --console=plain
if ($LASTEXITCODE -ne 0) { throw 'Tests failed' }
.\gradlew.bat dependencies --configuration testRuntimeClasspath --no-daemon --console=plain
if ($LASTEXITCODE -ne 0) { throw 'Dependency report failed' }
```

## 전체 테스트 코드

```java
package study;

import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.JwtBuilder;
import java.security.KeyPair;
import java.security.interfaces.RSAPublicKey;
import java.time.*;
import java.util.Date;
import java.util.concurrent.atomic.AtomicInteger;
import org.junit.jupiter.api.Test;
import org.springframework.context.annotation.*;
import org.springframework.core.annotation.Order;
import org.springframework.http.HttpStatus;
import org.springframework.mock.web.MockServletContext;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.oauth2.core.*;
import org.springframework.security.oauth2.jwt.*;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.HttpStatusEntryPoint;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.setup.MockMvcBuilders;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.context.support.AnnotationConfigWebApplicationContext;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;
import static org.junit.jupiter.api.Assertions.*;
import static org.springframework.security.test.web.servlet.setup.SecurityMockMvcConfigurers.springSecurity;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;

class FilterChainTest {
    static final Instant NOW = Instant.parse("2026-09-06T00:00:00Z");
    static final KeyPair KEYS = Jwts.SIG.RS256.keyPair().build();
    static final AtomicInteger DECODES = new AtomicInteger();
    static JwtBuilder token() {
        return Jwts.builder().subject("member-7").issuer("https://issuer.example")
            .audience().add("orders-api").and().claim("token_use", "access")
            .claim("scope", "orders.read").issuedAt(Date.from(NOW.minusSeconds(10)))
            .expiration(Date.from(NOW.plusSeconds(60)));
    }
    static String sign(JwtBuilder b) { return b.signWith(KEYS.getPrivate(), Jwts.SIG.RS256).compact(); }

    @Configuration @EnableWebSecurity @EnableWebMvc
    static class Config {
        @Bean JwtDecoder decoder() {
            NimbusJwtDecoder decoder = NimbusJwtDecoder.withPublicKey((RSAPublicKey) KEYS.getPublic()).build();
            JwtTimestampValidator time = new JwtTimestampValidator(Duration.ZERO);
            time.setClock(Clock.fixed(NOW, ZoneOffset.UTC));
            OAuth2TokenValidator<Jwt> contract = jwt -> {
                boolean valid = jwt.getAudience() != null && jwt.getAudience().contains("orders-api")
                    && "access".equals(jwt.getClaimAsString("token_use"))
                    && jwt.getExpiresAt() != null && jwt.getSubject() != null && !jwt.getSubject().isBlank();
                return valid ? OAuth2TokenValidatorResult.success() : OAuth2TokenValidatorResult.failure(
                    new OAuth2Error("invalid_token", "Token contract rejected", null));
            };
            decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(time,
                new JwtIssuerValidator("https://issuer.example"), contract));
            return compact -> { DECODES.incrementAndGet(); return decoder.decode(compact); };
        }
        @Bean @Order(1) SecurityFilterChain api(HttpSecurity http, JwtDecoder decoder) throws Exception {
            return http.securityMatcher("/api/**")
                .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(a -> a.requestMatchers("/api/public").permitAll()
                    .requestMatchers("/api/orders").hasAuthority("SCOPE_orders.read")
                    .anyRequest().authenticated())
                .oauth2ResourceServer(o -> o.jwt(j -> j.decoder(decoder))).build();
        }
        @Bean @Order(2) SecurityFilterChain fallback(HttpSecurity http) throws Exception {
            return http.authorizeHttpRequests(a -> a.requestMatchers("/public").permitAll().anyRequest().denyAll())
                .exceptionHandling(e -> e.authenticationEntryPoint(new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED)))
                .build();
        }
        @Bean Endpoints endpoints() { return new Endpoints(); }
    }
    @RestController
    static class Endpoints {
        @GetMapping({"/public", "/api/public"}) String publicPage() { return "public"; }
        @GetMapping("/api/orders") String orders(java.security.Principal principal) { return principal.getName(); }
    }

    int passed;
    void request(MockMvc mvc, String name, String path, String token, int expected,
                 String challenge, String body) throws Exception {
        var request = get(path);
        if (token != null) request.header("Authorization", "Bearer " + token);
        var response = mvc.perform(request).andReturn().getResponse();
        assertEquals(expected, response.getStatus(), name);
        if (challenge != null) {
            String header = response.getHeader("WWW-Authenticate");
            assertNotNull(header, name);
            assertTrue(header.contains(challenge), name + ": " + header);
        }
        if (body != null) assertEquals(body, response.getContentAsString(), name);
        System.out.println("PASS " + (++passed) + " " + name + " status=" + expected);
    }
    @Test void realBearerFilterScenarios() throws Exception {
        DECODES.set(0);
        try (var context = new AnnotationConfigWebApplicationContext()) {
            context.setServletContext(new MockServletContext());
            context.register(Config.class);
            context.refresh();
            MockMvc mvc = MockMvcBuilders.webAppContextSetup(context).apply(springSecurity()).build();
            request(mvc, "fallback-public", "/public", null, 200, null, "public");
            request(mvc, "fallback-does-not-decode", "/public", "broken", 200, null, "public");
            assertEquals(0, DECODES.get(), "fallback must not invoke decoder");
            request(mvc, "api-public-no-token", "/api/public", null, 200, null, "public");
            request(mvc, "permitAll-still-authenticates-bearer", "/api/public", "broken", 401, "invalid_token", null);
            assertEquals(1, DECODES.get(), "API bearer must invoke decoder");
            request(mvc, "missing-token", "/api/orders", null, 401, "Bearer", null);
            request(mvc, "valid-scope-and-principal", "/api/orders", sign(token()), 200, null, "member-7");
            request(mvc, "insufficient-scope", "/api/orders", sign(token().claim("scope", "profile")), 403, "insufficient_scope", null);
            request(mvc, "role-is-not-scope", "/api/orders", sign(token().claim("scope", null).claim("role", "USER")), 403, "insufficient_scope", null);
            request(mvc, "expired-token", "/api/orders", sign(token().expiration(Date.from(NOW.minusSeconds(5)))), 401, "invalid_token", null);
            request(mvc, "wrong-issuer", "/api/orders", sign(token().issuer("https://other.example")), 401, "invalid_token", null);
            request(mvc, "wrong-audience", "/api/orders", sign(token().audience().clear().add("other-api").and()), 401, "invalid_token", null);
            request(mvc, "refresh-token-rejected", "/api/orders", sign(token().claim("token_use", "refresh")), 401, "invalid_token", null);
            request(mvc, "wrong-signature", "/api/orders", token().signWith(Jwts.SIG.RS256.keyPair().build().getPrivate(), Jwts.SIG.RS256).compact(), 401, "invalid_token", null);
            request(mvc, "missing-exp-rejected", "/api/orders", sign(token().expiration(null)), 401, "invalid_token", null);
            request(mvc, "unknown-api-anonymous", "/api/unknown", null, 401, "Bearer", null);
            request(mvc, "unknown-api-authenticated", "/api/unknown", sign(token()), 404, null, null);
            request(mvc, "fallback-deny", "/private", null, 401, null, null);
            System.out.println("ALL " + passed + " SCENARIOS PASSED");
        }
    }
}
```

## 실행 기록

```text
PASS 1 fallback-public status=200
PASS 2 fallback-does-not-decode status=200
PASS 3 api-public-no-token status=200
PASS 4 permitAll-still-authenticates-bearer status=401
PASS 5 missing-token status=401
PASS 6 valid-scope-and-principal status=200
PASS 7 insufficient-scope status=403
PASS 8 role-is-not-scope status=403
PASS 9 expired-token status=401
PASS 10 wrong-issuer status=401
PASS 11 wrong-audience status=401
PASS 12 refresh-token-rejected status=401
PASS 13 wrong-signature status=401
PASS 14 missing-exp-rejected status=401
PASS 15 unknown-api-anonymous status=401
PASS 16 unknown-api-authenticated status=404
PASS 17 fallback-deny status=401
ALL 17 SCENARIOS PASSED
```

JUnit 보고서는 tests=1, failures=0, errors=0이다. 한 테스트 메서드가 17개 요청 시나리오와 decoder 호출 횟수를 검사했다. 이를 JUnit 테스트 17개라고 세지 않는다. /api/unknown에는 실제 컨트롤러가 없어 MVC의 no mapping 경고를 관찰했다.

## 프로젝트와 차이

이 실습은 표준 Resource Server 비교 경로다. 대상 저장소의 커스텀 JwtAuthenticationFilter, HS256 키, role 정책, OAuth2 Login, Redis·DB를 불러오지 않았다. 따라서 대상 애플리케이션의 HTTP 동작이 이 결과와 동일하다고 주장하지 않는다.

다음 비교는 같은 입력 행렬을 대상 커스텀 필터에 적용해 공개 경로의 잘못된 토큰 처리, 반복 파싱, 실패 응답과 권한 변환을 대조하는 것이다. 브라우저·쿠키·CSRF는 별도 실습으로 연결한다.

관련: [인증과 인가](authentication-authorization), [JJWT 단위 실습](jwt-validation-labs), [브라우저 보안](browser-security), [학습 그래프](study-map).
