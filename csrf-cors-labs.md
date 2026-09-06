# CSRF와 CORS 서버 경계 실습

상위 문서: [브라우저 보안](browser-security) · 실행 목록: [실습과 검증](security-labs)

실행: 2026-09-06 · Spring Security 6.5.7 · Spring Framework 6.2.15 · Gradle 8.14.3 · Corretto 24.0.2.

**13개 시나리오 통과.** 한 JUnit 메서드가 요청 결과·응답 헤더·쿠키 속성과 상태 변경 횟수를 검사했다. MockMvc의 실제 Spring 보안 필터를 사용하고 csrf() postprocessor로 토큰을 대신 주입하지 않았다.

## 실험 구성

GET /csrf에서 발급한 쿠키와 응답 토큰을 POST /change에 전달한다. /change는 카운터를 증가시키는 실습용 공개 엔드포인트다. 로그인·refresh 발급 기능이 아니며, permitAll 상태에서도 CSRF가 따로 적용되는지 검사한다.

| 설정 | 값 |
| --- | --- |
| 인증·인가 | 모든 요청 permitAll, STATELESS |
| CSRF 저장소 | CookieCsrfTokenRepository |
| 요청 처리기 | XOR 마스킹 처리기 |
| 쿠키 | Secure, HttpOnly, SameSite=Lax, Path=/ |
| 응답 토큰 | /csrf body의 마스킹된 값 |
| CORS origin | https://app.example.test |
| CORS method | GET, POST |
| CORS header | X-XSRF-TOKEN, Content-Type |
| Credentials | 허용 |

쿠키는 테스트가 직접 다시 넣는다. 브라우저가 자동으로 보낸 것이 아니며 SameSite·Secure의 실제 전송 제한은 확인하지 않았다. 구성 근거: [Spring CSRF](https://docs.spring.io/spring-security/reference/6.5/servlet/exploits/csrf.html), [CORS 통합](https://docs.spring.io/spring-security/reference/6.5/servlet/integrations/cors.html).

## 관찰

| 번호 | 입력 | 결과 | 변경 횟수 |
| --- | --- | --- | --- |
| 1 | GET /csrf | 200, 쿠키·마스킹 토큰, 세션 없음 | 0 |
| 2 | POST, 쿠키·헤더 없음 | 403 | 0 |
| 3 | 쿠키만 | 403 | 0 |
| 4 | 헤더만 | 403 | 0 |
| 5 | 쿠키와 틀린 헤더 | 403 | 0 |
| 6 | 쿠키 원문을 헤더에 전달 | 403, XOR 표현과 불일치 | 0 |
| 7 | 쿠키와 마스킹 헤더 | 204 | 1 |
| 8 | 같은 값과 허용 Origin | 204, allow-origin·credentials 응답 | 2 |
| 9 | 같은 값과 미허용 Origin | 403 | 2 |
| 10 | 허용 preflight, CSRF 없음 | 200, 허용 메서드·헤더 확인 | 2 |
| 11 | 미허용 Origin preflight | 403 | 2 |
| 12 | 미허용 DELETE preflight | 403 | 2 |
| 13 | 허용 Origin POST, CSRF 없음 | 403, allow-origin은 있음 | 2 |

HTTP 상태뿐 아니라 거절된 요청이 컨트롤러를 실행하지 않았는지 확인했다. CORS가 허용돼도 CSRF가 필요한 요청을 수용하지 않았고, 같은 CSRF 값으로 두 요청은 성공했다. CSRF 토큰을 업무 명령의 일회용 ID로 해석하지 않는다.

## 재현

[필터 체인 실습의 build.gradle·settings.gradle·wrapper 준비](filter-chain-labs)를 사용한다. 아래 코드를 src/test/java/study/BrowserBoundaryTest.java로 저장한다. 기존 FilterChainTest와 클래스 이름이 다르므로 같은 실습 폴더에 함께 둘 수 있다.

```powershell
.\gradlew.bat test --tests study.BrowserBoundaryTest --no-daemon --console=plain
if ($LASTEXITCODE -ne 0) { throw 'Tests failed' }
```

## 전체 코드

```java
package study;

import jakarta.servlet.http.Cookie;
import java.util.List;
import java.util.concurrent.atomic.AtomicInteger;
import org.junit.jupiter.api.Test;
import org.springframework.context.annotation.*;
import org.springframework.http.HttpStatus;
import org.springframework.mock.web.*;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.csrf.*;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.request.MockHttpServletRequestBuilder;
import org.springframework.test.web.servlet.setup.MockMvcBuilders;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.context.support.AnnotationConfigWebApplicationContext;
import org.springframework.web.cors.*;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;
import static org.junit.jupiter.api.Assertions.*;
import static org.springframework.security.test.web.servlet.setup.SecurityMockMvcConfigurers.springSecurity;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;

class BrowserBoundaryTest {
    static final String APP = "https://app.example.test";
    static final AtomicInteger CHANGES = new AtomicInteger();
    @Configuration @EnableWebSecurity @EnableWebMvc
    static class Config {
        @Bean SecurityFilterChain chain(HttpSecurity http) throws Exception {
            CookieCsrfTokenRepository repository = new CookieCsrfTokenRepository();
            repository.setCookieCustomizer(c -> c.secure(true).httpOnly(true).sameSite("Lax").path("/"));
            return http.sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .cors(c -> c.configurationSource(corsSource()))
                .csrf(c -> c.csrfTokenRepository(repository)
                    .csrfTokenRequestHandler(new XorCsrfTokenRequestAttributeHandler()))
                .authorizeHttpRequests(a -> a.anyRequest().permitAll()).build();
        }
        @Bean CorsConfigurationSource corsSource() {
            CorsConfiguration c = new CorsConfiguration();
            c.setAllowedOrigins(List.of(APP));
            c.setAllowedMethods(List.of("GET", "POST"));
            c.setAllowedHeaders(List.of("X-XSRF-TOKEN", "Content-Type"));
            c.setAllowCredentials(true);
            UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
            source.registerCorsConfiguration("/**", c);
            return source;
        }
        @Bean Endpoints endpoints() { return new Endpoints(); }
    }
    @RestController static class Endpoints {
        @GetMapping("/csrf") String token(CsrfToken token) { return token.getToken(); }
        @PostMapping("/change") @ResponseStatus(HttpStatus.NO_CONTENT)
        void change() { CHANGES.incrementAndGet(); }
    }
    int passed;
    void result(String name) { System.out.println("PASS " + (++passed) + " " + name); }
    MockHttpServletResponse request(MockMvc mvc, String name, MockHttpServletRequestBuilder input,
                                   int status, int changes) throws Exception {
        var response = mvc.perform(input.secure(true)).andReturn().getResponse();
        assertEquals(status, response.getStatus(), name);
        assertEquals(changes, CHANGES.get(), name + " side effects");
        result(name);
        return response;
    }
    MockHttpServletRequestBuilder preflight(String origin, String method) {
        return options("/change").header("Origin", origin)
            .header("Access-Control-Request-Method", method)
            .header("Access-Control-Request-Headers", "X-XSRF-TOKEN");
    }
    @Test void csrfAndCorsBoundaries() throws Exception {
        CHANGES.set(0);
        try (var context = new AnnotationConfigWebApplicationContext()) {
            context.setServletContext(new MockServletContext());
            context.register(Config.class);
            context.refresh();
            MockMvc mvc = MockMvcBuilders.webAppContextSetup(context).apply(springSecurity()).build();
            var issued = mvc.perform(get("/csrf").secure(true)).andReturn();
            assertEquals(200, issued.getResponse().getStatus());
            Cookie cookie = issued.getResponse().getCookie("XSRF-TOKEN");
            assertNotNull(cookie);
            assertTrue(cookie.getSecure());
            assertTrue(cookie.isHttpOnly());
            assertEquals("Lax", cookie.getAttribute("SameSite"));
            String masked = issued.getResponse().getContentAsString();
            assertFalse(masked.isBlank());
            assertNotEquals(cookie.getValue(), masked);
            assertNull(issued.getRequest().getSession(false));
            result("issued-cookie-and-masked-token-without-session");
            request(mvc, "missing-cookie-and-header", post("/change"), 403, 0);
            request(mvc, "cookie-alone", post("/change").cookie(cookie), 403, 0);
            request(mvc, "header-alone", post("/change").header("X-XSRF-TOKEN", masked), 403, 0);
            request(mvc, "wrong-header", post("/change").cookie(cookie).header("X-XSRF-TOKEN", "wrong"), 403, 0);
            request(mvc, "raw-cookie-is-not-xor-header", post("/change").cookie(cookie)
                .header("X-XSRF-TOKEN", cookie.getValue()), 403, 0);
            request(mvc, "cookie-plus-masked-header", post("/change").cookie(cookie)
                .header("X-XSRF-TOKEN", masked), 204, 1);
            var accepted = request(mvc, "allowed-origin-with-csrf", post("/change").cookie(cookie)
                .header("X-XSRF-TOKEN", masked).header("Origin", APP), 204, 2);
            assertEquals(APP, accepted.getHeader("Access-Control-Allow-Origin"));
            assertEquals("true", accepted.getHeader("Access-Control-Allow-Credentials"));
            request(mvc, "denied-origin-with-valid-csrf", post("/change").cookie(cookie)
                .header("X-XSRF-TOKEN", masked).header("Origin", "https://other.example.test"), 403, 2);
            var preflight = request(mvc, "allowed-preflight-without-csrf", preflight(APP, "POST"), 200, 2);
            assertEquals(APP, preflight.getHeader("Access-Control-Allow-Origin"));
            assertTrue(preflight.getHeader("Access-Control-Allow-Methods").contains("POST"));
            assertTrue(preflight.getHeader("Access-Control-Allow-Headers").contains("X-XSRF-TOKEN"));
            assertEquals("true", preflight.getHeader("Access-Control-Allow-Credentials"));
            request(mvc, "denied-preflight-origin", preflight("https://other.example.test", "POST"), 403, 2);
            request(mvc, "denied-preflight-method", preflight(APP, "DELETE"), 403, 2);
            var rejected = request(mvc, "cors-allow-does-not-satisfy-csrf", post("/change")
                .header("Origin", APP), 403, 2);
            assertEquals(APP, rejected.getHeader("Access-Control-Allow-Origin"));
            System.out.println("ALL " + passed + " SCENARIOS PASSED");
        }
    }
}
```

## 실행 기록

```text
PASS 1 issued-cookie-and-masked-token-without-session
PASS 2 missing-cookie-and-header
PASS 3 cookie-alone
PASS 4 header-alone
PASS 5 wrong-header
PASS 6 raw-cookie-is-not-xor-header
PASS 7 cookie-plus-masked-header
PASS 8 allowed-origin-with-csrf
PASS 9 denied-origin-with-valid-csrf
PASS 10 allowed-preflight-without-csrf
PASS 11 denied-preflight-origin
PASS 12 denied-preflight-method
PASS 13 cors-allow-does-not-satisfy-csrf
ALL 13 SCENARIOS PASSED
```

JUnit 결과: tests=1, failures=0, errors=0.

## SameSite 관찰의 한계

처음에는 Set-Cookie 문자열에 SameSite=Lax가 들어가는지 검사해 실패했다. 소스 대조 결과 Security의 쿠키 저장소는 쿠키 속성을 설정하지만, Framework 6.2.15의 Mock 응답은 SameSite 문자열 직렬화를 MockCookie 분기에서 처리한다. 이번 일반 Cookie 경로에서는 속성은 존재하고 문자열에는 나타나지 않았다.

따라서 최종 검사는 Cookie의 SameSite 속성을 확인한다. 실제 Servlet 서버가 보낸 헤더나 브라우저 동작의 증거로 사용하지 않는다. [Security 6.5.7 저장소 소스](https://github.com/spring-projects/spring-security/blob/6.5.7/web/src/main/java/org/springframework/security/web/csrf/CookieCsrfTokenRepository.java), [Framework 6.2.15 Mock 응답 소스](https://github.com/spring-projects/spring-framework/blob/v6.2.15/spring-test/src/main/java/org/springframework/mock/web/MockHttpServletResponse.java).

## 다음 검증

- 실제 HTTPS 서버의 Set-Cookie와 브라우저 cookie jar.
- 같은 site의 다른 origin과 다른 site에서의 자동 쿠키 전송.
- credentials와 preflight 캐시, 응답 접근.
- 인증 성공·로그아웃 후 CSRF 재발급.
- 프로젝트의 refresh·OAuth 콜백과 연결한 통합 요청.

관련: [쿠키 전송](cookie-transport), [Origin·Site](cors-origin-site), [CSRF 토큰 흐름](csrf-token-flow).
