使用 `Suite` 作为运行器允许您手动构建一个包含来自多个类的测试套件。这相当于 JUnit 3.8.x 中的 `static Test suite()` 方法的 JUnit 4 等价物。要使用它，将一个类标注为 `@RunWith(Suite.class)`，并使用 `@SuiteClasses(TestClass1.class, ...)`。当您运行这个类时，它将运行所有套件类中的所有测试。

## 示例
下面的类仅作为套件注释的占位符，不需要其他实现。请注意 `@RunWith` 注释，它指定了在运行此特定测试类时要使用的 JUnit 4 测试运行器是 `org.junit.runners.Suite`。这与 `@Suite.SuiteClasses` 注释一起使用，告诉 Suite 运行器要在此套件中包含哪些测试类以及以什么顺序。

```java
import org.junit.runner.RunWith;
import org.junit.runners.Suite;

@RunWith(Suite.class)
@Suite.SuiteClasses({
  TestFeatureLogin.class,
  TestFeatureLogout.class,
  TestFeatureNavigate.class,
  TestFeatureUpdate.class
})

public class FeatureTestSuite {
  // 这个类保持为空，
  // 仅用作上述注释的容器
}
```