# 비동기 인증 컨텍스트 검증 실습

상위 문서: [비동기 컨텍스트](security-context-async) · 실행 목록: [실습과 검증](security-labs)

## 실행 환경

2026-09-06 실행. 기존 [필터 실습의 Gradle 구성](filter-chain-labs)을 재사용했다. Boot 3.5.9 BOM, Spring Security 6.5.7, Gradle 8.14.3, Java 21 대상 컴파일이다. 별도 애플리케이션 기동 없이 실제 단일 worker와 Spring의 DelegatingSecurityContextExecutorService를 실행했다.

기본 ThreadLocal 전략을 변경하지 않았으며, 직접 만든 Authentication은 컨텍스트 전파의 입력이다. 로그인·JWT 검증·메서드 인가 성공을 입증하는 테스트가 아니다. [Spring 동시성 지원](https://docs.spring.io/spring-security/reference/6.5/servlet/integrations/concurrency.html).

## 관찰 결과

| JUnit 테스트 | 입력 | 실제 관찰 |
| --- | --- | --- |
| plainExecutorDoesNotPropagateCaller | 호출자는 alice, 일반 executor | worker 인증 없음, 호출자 alice 유지 |
| wrapperCapturesEachSubmitterAndCleansWorker | 같은 worker에 alice·bob·익명 순서 | 제출자별 인증 적용, 작업 사이 일반 제출에서 인증 없음 |
| exceptionDoesNotLeakIdentityToNextTask | alice 작업 예외 뒤 일반 작업·bob | 기대 예외 전달, 잔존 인증 없음, bob 적용 |

각 Future는 최대 5초 안에 완료하도록 제한했다. 임의 sleep으로 실행 순서를 추측하지 않는다. 작업 후 일반 executor로 직접 검사해 wrapper가 이전 인증을 덮어쓴 덕분에 우연히 성공한 경우와 구분한다. 테스트마다 worker를 종료하고 호출 스레드의 컨텍스트도 정리한다.

## 재현

[필터 실습](filter-chain-labs)의 build.gradle·settings.gradle·Gradle wrapper 준비 절차를 사용하고 아래 파일을 src/test/java/study/ContextPropagationTest.java로 저장한다. 해당 의존성 중 이 실험의 핵심은 Spring Security core와 JUnit이며 HTTP·JJWT 경로는 호출하지 않는다.

```powershell
.\gradlew.bat test --tests study.ContextPropagationTest --no-daemon
```

결과 파일은 build/test-results/test/TEST-study.ContextPropagationTest.xml이다. tests=3, failures=0, errors=0을 확인했다. 다른 선택 실행으로 보고서가 교체될 수 있으므로 필요한 원본은 실행별 폴더에 복사해 보관한다.

## 실행한 코드

```java
package study;

import java.util.List;
import java.util.concurrent.*;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.Test;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.concurrent.DelegatingSecurityContextExecutorService;
import org.springframework.security.core.context.SecurityContextHolder;
import static org.junit.jupiter.api.Assertions.*;

class ContextPropagationTest {
    private final ExecutorService worker = Executors.newSingleThreadExecutor();

    private static void login(String name) {
        var context = SecurityContextHolder.createEmptyContext();
        context.setAuthentication(
            new UsernamePasswordAuthenticationToken(name, null, List.of()));
        SecurityContextHolder.setContext(context);
    }

    private static String principal() {
        var authentication = SecurityContextHolder.getContext().getAuthentication();
        return authentication == null ? null : authentication.getName();
    }

    @AfterEach
    void cleanup() throws InterruptedException {
        SecurityContextHolder.clearContext();
        worker.shutdownNow();
        assertTrue(worker.awaitTermination(5, TimeUnit.SECONDS));
    }

    @Test
    void plainExecutorDoesNotPropagateCaller() throws Exception {
        login("alice");
        assertNull(worker.submit(ContextPropagationTest::principal).get(5, TimeUnit.SECONDS));
        assertEquals("alice", principal());
    }

    @Test
    void wrapperCapturesEachSubmitterAndCleansWorker() throws Exception {
        var secured = new DelegatingSecurityContextExecutorService(worker);
        login("alice");
        assertEquals("alice", secured.submit(ContextPropagationTest::principal).get(5, TimeUnit.SECONDS));
        assertNull(worker.submit(ContextPropagationTest::principal).get(5, TimeUnit.SECONDS));
        login("bob");
        assertEquals("bob", secured.submit(ContextPropagationTest::principal).get(5, TimeUnit.SECONDS));
        assertNull(worker.submit(ContextPropagationTest::principal).get(5, TimeUnit.SECONDS));
        assertEquals("bob", principal());
        SecurityContextHolder.clearContext();
        assertNull(secured.submit(ContextPropagationTest::principal).get(5, TimeUnit.SECONDS));
    }

    @Test
    void exceptionDoesNotLeakIdentityToNextTask() throws Exception {
        var secured = new DelegatingSecurityContextExecutorService(worker);
        login("alice");
        Future<String> failure = secured.submit(() -> {
            assertEquals("alice", principal());
            throw new IllegalStateException("expected failure");
        });
        var error = assertThrows(ExecutionException.class, () -> failure.get(5, TimeUnit.SECONDS));
        assertInstanceOf(IllegalStateException.class, error.getCause());
        assertNull(worker.submit(ContextPropagationTest::principal).get(5, TimeUnit.SECONDS));
        login("bob");
        assertEquals("bob", secured.submit(ContextPropagationTest::principal).get(5, TimeUnit.SECONDS));
    }
}
```

## 미검증 경계

@Async의 실제 executor 조립, 컨텍스트 캡처 뒤 객체 변경, 기존 인증이 있는 worker의 복원, 큐·프로세스 간 전달, 계정 정지 반영, tenant 데이터 접근은 검증하지 않았다. 이 테스트의 성공을 프로젝트 비동기 경로 전체의 보장으로 확대하지 않는다.

연결: [실행 주체 설계](security-context-async), [객체 인가](object-authorization-data), [감사](security-audit-investigation).
