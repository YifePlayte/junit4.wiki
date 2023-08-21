更灵活和表达力更强的断言，再加上能够明确陈述假设的能力，导致了一种我们称之为 "Theory" 的新类型的意图陈述。一个测试捕捉了一个特定场景中的预期行为。而一个 theory 则捕捉了预期行为的某个方面，可能涵盖无限多个潜在场景。例如：
```java
@RunWith(Theories.class)
public class UserTest {
    @DataPoint
    public static String GOOD_USERNAME = "optimus";
    @DataPoint
    public static String USERNAME_WITH_SLASH = "optimus/prime";

    @Theory
    public void filenameIncludesUsername(String username) {
        assumeThat(username, not(containsString("/")));
        assertThat(new User(username).configFileName(), containsString(username));
    }
}
```

这使得清楚地表明用户的用户名应该包含在配置文件名中，但仅当它不包含斜杠时。另一个测试或者 theory 可能定义了当用户名包含斜杠时会发生什么。

`UserTest` 将尝试在类中的每个兼容的 `DataPoint` 上运行 `filenameIncludesUsername`。如果任何假设失败，数据点将被静默忽略。如果所有假设都通过，但断言失败，测试将失败。

对 Theory 的支持已经从 Popper 项目中吸收，更完整的文档可以在该项目的文档中找到：http://web.archive.org/web/20071012143326/popper.tigris.org/tutorial.html
（也在下面重现）。

一篇关于 theories 的论文在这里：http://web.archive.org/web/20110608210825/http://shareandenjoy.saff.net/tdd-specifications.pdf

通过这种方式定义一般性的陈述可以提醒开发人员记起其他可能的数据点和测试，还允许自动化工具搜索新的、意外的数据点来揭示漏洞。

## 已废弃的 Popper 项目的文档
Popper 扩展了 JUnit，允许您指定关于您的代码行为的一般性陈述，这些陈述可能在无限的输入值集合上成立。有关为什么要这样做的详细说明，请参见我们的论文。如果您只想尝试并开始使用它，请继续阅读。

首先，如果您还没有，请下载最新版本的 Popper。Popper 应该适用于 JUnit 4.0 到 4.3 之间的任何版本，以及 Java 5 及以上版本。

将 Popper 和 JUnit 添加到类路径中。

现在，让我们从一个简单的测试类开始，测试一种对美元数值进行算术运算的类型：
```java
public class DollarTest {
    @Test
    public void multiplyByAnInteger() {
        assertThat(new Dollar(5).times(2).getAmount(), is(10));
    }
}
```

这演示了使用 Popper 的 `assertThat` 语法编写的 JUnit 4 测试的语法，这是从 Hamcrest 借用的。如果 `@Test` 语法对您来说是新的，您可能想快速了解一下 JUnit 4。如果方便的 `assertThat` 断言语法是新的，您可能需要了解一下 Hamcrest。（您需要添加一些导入语句。Eclipse 可以为您处理大部分内容，但这里是全部列表）

继续让上面的测试通过。我特别建议您通过始终从 `getAmount` 返回 10 来作弊。

现在，我们将看到 Popper 如何扩展 JUnit，允许指定和验证一般性属性。首先，给 `DollarTest` 添加一个新的超类：
```java
import net.saff.theories.api.TheoryContainer;

public class DollarTest extends TheoryContainer {
    // ...
    // 接下来，向测试类中添加一个 theory：

    @Theory
    public void multiplyIsInverseOfDivide(int amount, int m) {
        assumeThat(m, not(0));
        assertThat(new Dollar(amount).times(m).divideBy(m).getAmount(), is(amount));
    }
```
您需要为 Dollar 添加一个 `divideBy` 方法，以使类能够编译通过。这个 theory 表达了有关货币乘法和除法的一般性真理：一个是另一个的反操作。通过向方法添加两个参数，并添加 m 不为零的假设，您指定了该 theory 应该对任何 amount 的值以及所有非零的 m 值都成立。

继续运行测试，您会注意到两件事：

- 您的 `multiplyByAnInteger` 测试仍然像之前一样通过。
- `multiplyIsInverseOfDivide` 失败，消息为 "Never found parameters that satisfied method."（从未找到满足方法的参数）。

Popper 运行程序不会自动提供一个 theory 的潜在值。在能够断言一个一般性原则成立和使其在任何可想象的输入上工作之间可能会花费很长时间。因此，Popper 期望只在一组被接受的数据点上运行 theory，这允许您逐步建立一个输入集，您知道在这些输入上该 theory 是成立的，直到您确信该理论是普遍成立的。

默认情况下，Popper 假设测试类的所有公共字段都是被接受的数据点。例如，向 `DollarTest` 添加以下常量：
```java
public static int TWO = 2;
public static int FIVE = 5;
public static int TEN = 10;
```

现在，该 theory 可能会失败，告诉您哪些输入导致了失败。修复您的 `times` 和 `divideBy` 实现，这个 theory 应该会通过。

要自定义 Popper 如何找到被接受的数据点，您可以使用参数供应器（parameter suppliers）。Popper 默认附带了一个参数供应器，它允许您在一个 theory 中内联地指定一组可接受的整数输入：
```java
@Theory
public void multiplyIsInverseOfDivideWithInlineDataPoints(
        @TestedOn(ints = {0, 5, 10}) int amount,
        @TestedOn(ints = {0, 1, 2}) int m
) {
    assumeThat(m, not(0));
    assertThat(new Dollar(amount).times(m).divideBy(m).getAmount(), is(amount));
}
```

这个 theory 忽略了 `DollarTest` 的公共字段，并测试了每个 0、5 和 10 组合的 amount，以及每个 0、1 和 2 组合的 m。请注意，即使 0 作为 m 的值尝试了，它也不会触发算术异常或失败：违反假设的值会被静默忽略。

您可以通过提供自己的参数供应器来扩展 Popper。例如，下面是一个供应器，用于在两个整数之间的值，并且有一个引用它的注解：
```java
@Retention(RetentionPolicy.RUNTIME)
@ParametersSuppliedBy(BetweenSupplier.class)
public @interface Between {
    int first();

    int last();
}

public static class BetweenSupplier extends ParameterSupplier {
    @Override
    public List getValues(Object test, ParameterSignature sig) {
        Between annotation = (Between) sig.getSupplierAnnotation();

        ArrayList list = new ArrayList();
        for (int i = annotation.first(); i <= annotation.last(); i++)
            list.add(i);
        return list;
    }
}
```

使用这个供应器，您可以接受作为范围的数据点：
```java
@Theory
public void multiplyIsInverseOfDivideWithInlineDataPoints(
        @Between(first = -100, last = 100) int amount,
        @Between(first = -100, last = 100) int m
) {
    assumeThat(m, not(0));
    assertThat(new Dollar(amount).times(m).divideBy(m).getAmount(), is(amount));
}
```

该论文还提到了一种能够自动生成用作对象参数传递给 theories 的存根的能力。