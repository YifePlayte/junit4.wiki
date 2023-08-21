理想情况下，编写测试的开发人员可以控制可能导致测试失败的所有因素。如果这一开始不太可能，明确说明依赖关系通常可以改善设计。例如，如果在开发人员意图的不同区域设置下运行测试失败，可以通过显式地将区域设置传递给领域代码来修复它。

然而，有时这是不可取或不可能的。可以运行一个针对当前代码编写的测试，包括所有隐含的假设，或编写一个暴露已知缺陷的测试，这是很有用的。为了应对这些情况，JUnit 现在包括了表示“假设”的能力：

```java
import static org.junit.Assume.*;
@Test
public void filenameIncludesUsername() {
    assumeThat(File.separatorChar, is('/'));
    assertThat(new User("optimus").configFileName(), is("configfiles/optimus.cfg"));
}

@Test
public void correctBehaviorWhenFilenameIsNull() {
   assumeTrue(bugFixed("13356"));  // bugFixed is not included in JUnit
   assertThat(parse(null), is(new NullDocument()));
}
```

默认的 JUnit 运行器会将带有失败假设的测试视为已忽略。自定义运行器可能会有不同的行为。

为了方便起见，我们已经包含了 `assumeTrue`，但由于包含了 Hamcrest，我们不需要创建 `assumeEquals`、`assumeSame` 等类似于 `assert*` 方法的假设方法。所有这些功能都包含在了 `assumeThat` 中，使用相应的匹配器。

在 `@Before` 或 `@BeforeClass` 方法中的失败假设将产生与在类的每个 `@Test` 方法中的失败假设相同的效果。