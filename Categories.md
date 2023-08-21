在给定的一组测试类中，`Categories` 运行器只运行那些使用 `@IncludeCategory` 注解指定的类和方法，或者那些类别的子类型。类或接口都可以用作类别。子类型也有效，因此如果您使用 `@IncludeCategory(SuperClass.class)`，则标记为 `@Category({SubClass.class})` 的测试将会运行。

您还可以使用 `@ExcludeCategory` 注解来排除类别。

示例：

```java
public interface FastTests { /* 类别标记 */ }
public interface SlowTests { /* 类别标记 */ }

public class A {
  @Test
  public void a() {
    fail();
  }

  @Category(SlowTests.class)
  @Test
  public void b() {
  }
}

@Category({SlowTests.class, FastTests.class})
public class B {
  @Test
  public void c() {

  }
}

@RunWith(Categories.class)
@IncludeCategory(SlowTests.class)
@SuiteClasses( { A.class, B.class }) // 注意，Categories 是一种 Suite
public class SlowTestSuite {
  // 将运行 A.b 和 B.c，但不运行 A.a
}

@RunWith(Categories.class)
@IncludeCategory(SlowTests.class)
@ExcludeCategory(FastTests.class)
@SuiteClasses( { A.class, B.class }) // 注意，Categories 是一种 Suite
public class SlowTestSuite {
  // 将运行 A.b，但不运行 A.a 或 B.c
}
```

## 在 Maven 中使用类别

您可以使用 [maven-surefire-plugin][surefire]（用于单元测试）或 [maven-failsafe-plugin][failsafe]（用于集成测试）来使用类别。使用这两个插件，您可以配置要包含或排除的类别列表。如果不使用任何选项，默认情况下将执行所有测试。

```xml
<build>
  <plugins>
    <plugin>
      <artifactId>maven-surefire-plugin</artifactId>
      <configuration>
        <groups>com.example.FastTests,com.example.RegressionTests</groups>
      </configuration>
    </plugin>
  </plugins>
</build>
```

类似地，要排除一定列表的类别，您将使用 `<excludedGroups/>` 配置元素。

## 在 Gradle 中使用类别

Gradle 的测试任务允许指定要包含和排除的 JUnit 类别。

```
test {
    useJUnit {
        includeCategories 'org.gradle.junit.CategoryA'
        excludeCategories 'org.gradle.junit.CategoryB'
    }
}
```

## 在 SBT 中使用类别

SBT 的 [junit-interface](https://github.com/sbt/junit-interface) 允许通过 `--include-categories=<CLASSES>` 和 `--exclude-categories=<CLASSES>` 来指定 JUnit 类别。

[surefire]: http://maven.apache.org/surefire/maven-surefire-plugin/examples/junit.html
[failsafe]: http://maven.apache.org/surefire/maven-failsafe-plugin/examples/junit.html

## 类别的典型用途

类别用于为测试添加元数据。

常见的类别用法包括：
* 自动化测试的类型：UnitTests、IntegrationTests、SmokeTests、RegressionTests、PerformanceTests 等等。
* 测试的执行速度：SlowTests、QuickTests
* 测试应该在 CI 构建的哪个部分执行：NightlyBuildTests
* 测试的状态：UnstableTests、InProgressTests

这也用于添加项目特定的元数据，例如测试覆盖了项目的哪个特性。

[查看在 GitHub 托管项目中使用 Junit 类别的用法](https://github.com/search?o=asc&p=11&q=%22import+org.junit.experimental.categories.Category%22+%22%40Category%22&ref=searchresults&s=indexed&type=Code&utf8=%E2%9C%93)。