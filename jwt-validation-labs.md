# JJWT 검증 실습

상위 문서: [JWT 검증 계약](jwt-validation)

실행: 2026-09-06 · JJWT 0.12.6 · Jackson 2.19.4 · Windows / Amazon Corretto 24.0.2 · Java 21 대상 컴파일.

고정 시계와 실행 시 생성한 임시 HMAC 키로 **13개 검사를 통과**했다. 실제 서비스 키·사용자 토큰·외부 계정은 사용하지 않았다. 대상 저장소와 같은 JJWT 버전의 독립 실습이며 Spring HTTP 통합 검증은 아니다.

## 입력과 결과

| 번호 | 입력·정책 | 실제 결과 |
| --- | --- | --- |
| 1 | 정상 access | subject 확인 |
| 2 | 다른 키의 서명 | SignatureException |
| 3 | 5초 전 만료 | ExpiredJwtException |
| 4 | 30초 후 nbf | PrematureJwtException |
| 5 | 다른 issuer | IncorrectClaimException |
| 6 | 다른 audience | IncorrectClaimException |
| 7 | refresh를 access 경로에 제출 | IncorrectClaimException |
| 8 | 필수 issuer 누락 | MissingClaimException |
| 9 | 서명 없는 토큰 | UnsupportedJwtException |
| 10 | exp 없는 토큰, parser만 사용 | 허용 |
| 11 | 같은 토큰, 앱의 exp 필수 정책 | IllegalArgumentException |
| 12 | 5초 전 만료, skew 10초 | 허용 |
| 13 | 16바이트 HMAC 키 | WeakKeyException |

예외 종류를 assertion으로 비교했다. 잘못된 입력이 단순히 어떤 예외로든 실패하면 통과하는 방식이 아니다.

## 정책 경계

parser에 issuer·audience·token_use를 명시했다. token_use는 이번 예제의 사용자 정의 claim이며, 대상 프로젝트의 claim 이름과 같다고 가정하지 않는다. 검증 뒤의 애플리케이션 정책은 HS256, exp 존재, 비어 있지 않은 sub를 요구한다.

exp가 없는 토큰이 허용된 것은 서명 검증 실패가 아니다. 유효 시간의 존재 요구를 별도로 정해야 한다는 관찰이다. [공식 JJWT 0.12.6 문서](https://github.com/jwtk/jjwt/tree/0.12.6), [JWT 계약](jwt-validation).

시계는 2026-09-06T00:00:00Z로 고정했다. 실제 실행 날짜나 sleep에 의존하지 않는다. 정확히 exp와 같은 순간의 경계는 검사하지 않았으며, 허용 skew는 업무 정책에 맞춰 정해야 한다.

## 재현

빈 폴더에 아래 소스를 JwtChecks.java로 저장한 뒤 PowerShell에서 실행한다. JDK 21 이상이 필요하다. 라이브러리와 직렬화 의존성은 이번 실습용으로 고정했다.

```powershell
$ErrorActionPreference = 'Stop'
New-Item -ItemType Directory -Force libs | Out-Null
$artifacts = @(
    'io/jsonwebtoken/jjwt-api/0.12.6/jjwt-api-0.12.6',
    'io/jsonwebtoken/jjwt-impl/0.12.6/jjwt-impl-0.12.6',
    'io/jsonwebtoken/jjwt-jackson/0.12.6/jjwt-jackson-0.12.6',
    'com/fasterxml/jackson/core/jackson-databind/2.19.4/jackson-databind-2.19.4',
    'com/fasterxml/jackson/core/jackson-core/2.19.4/jackson-core-2.19.4',
    'com/fasterxml/jackson/core/jackson-annotations/2.19.4/jackson-annotations-2.19.4'
)
foreach ($artifact in $artifacts) {
    $file = ($artifact.Split('/')[-1]) + '.jar'
    Invoke-WebRequest "https://repo.maven.apache.org/maven2/$artifact.jar" -OutFile "libs/$file"
}
javac --release 21 -cp 'libs/*' JwtChecks.java
if ($LASTEXITCODE -ne 0) { throw 'Compilation failed' }
java -cp '.;libs/*' JwtChecks
if ($LASTEXITCODE -ne 0) { throw 'Checks failed' }
```

## 전체 코드

```java
import io.jsonwebtoken.*;
import io.jsonwebtoken.security.Keys;
import javax.crypto.SecretKey;
import java.time.Instant;
import java.util.Date;
import java.util.Objects;

public class JwtChecks {
    static final Instant NOW = Instant.parse("2026-09-06T00:00:00Z");
    static final SecretKey KEY = Jwts.SIG.HS256.key().build();
    static int passed;
    static JwtBuilder token() {
        return Jwts.builder().issuer("https://issuer.example")
            .audience().add("orders-api").and().subject("member-7")
            .claim("token_use", "access").issuedAt(Date.from(NOW.minusSeconds(10)))
            .expiration(Date.from(NOW.plusSeconds(60)));
    }
    static JwtParser parser(long skew) {
        return Jwts.parser().verifyWith(KEY)
            .requireIssuer("https://issuer.example").requireAudience("orders-api")
            .require("token_use", "access").clock(() -> Date.from(NOW))
            .clockSkewSeconds(skew).build();
    }
    static String sign(JwtBuilder b) { return b.signWith(KEY, Jwts.SIG.HS256).compact(); }
    static void check(String name, boolean ok) {
        if (!ok) throw new AssertionError(name);
        System.out.println("PASS " + (++passed) + " " + name);
    }
    static void rejects(String name, Class<? extends Throwable> type, Runnable action) {
        try { action.run(); }
        catch (Throwable e) {
            if (!type.isInstance(e)) throw new AssertionError(name + " wrong exception", e);
            check(name, true);
            return;
        }
        throw new AssertionError(name + " unexpectedly accepted");
    }
    static Claims applicationPolicy(String compact) {
        Jws<Claims> verified = parser(0).parseSignedClaims(compact);
        if (!"HS256".equals(verified.getHeader().getAlgorithm()))
            throw new IllegalArgumentException("Unexpected algorithm");
        Claims claims = verified.getPayload();
        if (claims.getExpiration() == null || claims.getSubject() == null
                || claims.getSubject().isBlank()) throw new IllegalArgumentException("Required claims missing");
        return claims;
    }
    public static void main(String[] args) {
        String valid = sign(token());
        check("valid-access", Objects.equals("member-7", applicationPolicy(valid).getSubject()));
        rejects("wrong-signing-key", io.jsonwebtoken.security.SignatureException.class,
            () -> parser(0).parseSignedClaims(token().signWith(Jwts.SIG.HS256.key().build()).compact()));
        rejects("expired", ExpiredJwtException.class,
            () -> parser(0).parseSignedClaims(sign(token().expiration(Date.from(NOW.minusSeconds(5))))));
        rejects("not-yet-valid", PrematureJwtException.class,
            () -> parser(0).parseSignedClaims(sign(token().notBefore(Date.from(NOW.plusSeconds(30))))));
        rejects("wrong-issuer", IncorrectClaimException.class,
            () -> parser(0).parseSignedClaims(sign(token().issuer("https://other.example"))));
        rejects("wrong-audience", IncorrectClaimException.class,
            () -> parser(0).parseSignedClaims(sign(token().audience().clear().add("billing-api").and())));
        rejects("refresh-in-access-path", IncorrectClaimException.class,
            () -> parser(0).parseSignedClaims(sign(token().claim("token_use", "refresh"))));
        rejects("missing-required-issuer", MissingClaimException.class,
            () -> parser(0).parseSignedClaims(sign(token().issuer(null))));
        rejects("unsigned-token", UnsupportedJwtException.class,
            () -> parser(0).parseSignedClaims(token().compact()));
        String noExpiry = sign(token().expiration(null));
        check("parser-allows-absent-exp", parser(0).parseSignedClaims(noExpiry).getPayload().getExpiration() == null);
        rejects("application-requires-exp", IllegalArgumentException.class, () -> applicationPolicy(noExpiry));
        check("skew-allows-five-seconds", parser(10).parseSignedClaims(
            sign(token().expiration(Date.from(NOW.minusSeconds(5))))).getPayload() != null);
        rejects("weak-hmac-key", io.jsonwebtoken.security.WeakKeyException.class,
            () -> Keys.hmacShaKeyFor(new byte[16]));
        System.out.println("ALL " + passed + " CHECKS PASSED");
    }
}
```

## 실행 기록

```text
PASS 1 valid-access
PASS 2 wrong-signing-key
PASS 3 expired
PASS 4 not-yet-valid
PASS 5 wrong-issuer
PASS 6 wrong-audience
PASS 7 refresh-in-access-path
PASS 8 missing-required-issuer
PASS 9 unsigned-token
PASS 10 parser-allows-absent-exp
PASS 11 application-requires-exp
PASS 12 skew-allows-five-seconds
PASS 13 weak-hmac-key
ALL 13 CHECKS PASSED
```

## 범위와 확장

검사한 것은 라이브러리의 파싱·서명·claim 조건과 작은 애플리케이션 정책이다. 대상 프로젝트의 JwtAuthenticationFilter, HTTP 401/403, OAuth 콜백, Redis 폐기, 쿠키·CSRF, 원격 JWKS는 미검증이다.

현재 예제의 키는 HS256용이며 다른 서명 알고리즘 조합을 통한 혼동 테스트도 포함하지 않았다. 후속 [필터 체인 요청 실습](filter-chain-labs)에서는 RS256 토큰과 표준 Resource Server를 사용해 인가·MVC 응답까지 17개 시나리오를 검사했다.

관련: [JWT 검증](jwt-validation), [구현 연결](project-map), [학습 그래프](study-map).
