测试运行时间过长或者无法停止的情况下，可以自动失败。有两种实现这种行为的选项：

### 在 @Test 注解上设置 Timeout 参数（适用于测试方法）
您可以选择在测试方法上指定超时时间（以毫秒为单位），如果测试方法的执行时间超过该时间，将会导致测试方法失败。如果超时限制被超过，失败将通过抛出异常来触发：

```java
@Test(timeout=1000)
public void testWithTimeout() {
  ...
}
```

这是通过在单独的线程中运行测试方法来实现的。如果测试运行时间超过了指定的超时时间，测试将失败，并且JUnit将中断运行测试的线程。如果测试在执行可中断操作时超时，运行测试的线程将退出（如果测试处于无限循环中，运行测试的线程将永远运行，而其他测试将继续执行）。

### Timeout 规则（适用于测试类中的所有测试用例）
Timeout 规则将相同的超时时间应用于测试类中的所有测试方法，并且将会[目前](https://github.com/junit-team/junit4/issues/1126)与在单独的 Test 注解上指定的 timeout 参数一起执行。

```java
import org.junit.Rule;
import org.junit.Test;
import org.junit.rules.Timeout;

public class HasGlobalTimeout {
    public static String log;
    private final CountDownLatch latch = new CountDownLatch(1);

    @Rule
    public Timeout globalTimeout = Timeout.seconds(10); // 每个测试方法最多执行10秒

    @Test
    public void testSleepForTooLong() throws Exception {
        log += "ran1";
        TimeUnit.SECONDS.sleep(100); // 休眠100秒
    }

    @Test
    public void testBlockForever() throws Exception {
        log += "ran2";
        latch.await(); // 将会阻塞
    }
}
```

在 Timeout 规则中指定的超时时间适用于整个测试夹具，包括任何 @Before 或 @After 方法。如果测试方法进入了无限循环（或者以其他方式无法响应中断），则不会调用 @After 方法。

### 使用 JUnit Foundation 进行全局超时管理

[JUnit Foundation](https://github.com/Nordstrom/JUnit-Foundation) 提供了一个超时管理功能，使您可以指定一个可配置的全局超时时间间隔。通过 **`@Test`** 注解的 **`timeout`** 参数，**JUnit** 框架提供超时行为。如果未指定 **`timeout`** 参数，或者配置的全局超时指定了更长的时间间隔，则 **JUnit Foundation** 会使用可变的替代项来覆盖 **`@Test`** 注解，其中指定了配置的 **`timeout`** 参数。

超时管理会由 **JUnit Foundation** Java 代理自动应用，通过将 `TEST_TIMEOUT` 配置选项设置为所需的默认测试超时时间间隔（以毫秒为单位）来激活。这个超时规范适用于没有显式指定更长时间间隔的每个测试方法。