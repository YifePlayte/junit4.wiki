### 图形界面运行器的 IDE 支持
NetBeans、Eclipse 和 IntelliJ IDEA 都内置了本机图形界面测试运行器。

### 基于控制台的测试运行器
JUnit 提供了定义要运行的测试套件并显示其结果的工具。要在控制台上运行测试并查看结果，可以从 Java 程序中运行以下代码：
```java
    org.junit.runner.JUnitCore.runClasses(TestClass1.class, ...);
```
或者从命令行中运行以下代码，将您的测试类和 junit 都放在类路径上：
```java
    java org.junit.runner.JUnitCore TestClass1 [...其他测试类...]
```
这种用法在这里有进一步的文档：http://junit.org/javadoc/latest/org/junit/runner/JUnitCore.html

### 使用适配器与旧版运行器
`JUnit4TestAdapter` 可以使用 JUnit-3 风格的测试运行器运行 JUnit-4 风格的测试。要使用它，请将以下内容添加到测试类中：
```java
      public static Test suite() {
            return new JUnit4TestAdapter('YourJUnit4TestClass'.class);
      }
```
注意：关于包含一个包含 JUnit-3 风格套件的 JUnit-4 风格套件的问题，请参阅 [#1189](https://github.com/junit-team/junit4/issues/1189)。

## @RunWith 注解
当一个类被注解为 `@RunWith` 或者扩展了被 `@RunWith` 注解的类时，JUnit 将调用它引用的类来运行该类中的测试，而不是使用内置于 JUnit 中的运行器。
- `@RunWith` 的 JavaDoc http://junit.org/javadoc/latest/org/junit/runner/RunWith.html
- 默认的运行器是 `BlockJUnit4ClassRunner`，它取代了旧的 `JUnit4ClassRunner`
- 用 `@RunWith(JUnit4.class)` 注解一个类将始终在当前版本的 JUnit 中调用默认的 JUnit 4 类运行器，该类为当前默认的 JUnit 4 类运行器提供了别名。

## 特殊的运行器 ##
### Suite ###
- `Suite` 是一个标准的运行器，允许您手动构建包含来自多个类的测试套件。
 - 更多信息在 [[在套件中聚合测试|Aggregating tests in Suites]] 页面。
 - JavaDoc: http://junit.org/javadoc/latest/org/junit/runners/Suite.html

### Parameterized ###
- `Parameterized` 是一个标准的运行器，它实现了参数化测试。当运行参数化测试类时，会为测试方法和测试数据元素的笛卡尔积创建实例。
 - 更多信息在 [[参数化测试|Parameterized Tests]] 页面。
 - JavaDoc: http://junit.org/javadoc/latest/org/junit/runners/Parameterized.html

### Categories ###
您可以使用 `Categories` 运行器指定要排除或包含的测试组。一旦您用 `@Category(MyCategory.class)` 注解了某些方法，您可以使用 `--filter` 选项来限制要运行的测试：

    java org.junit.runner.JUnitCore --filter=org.junit.experimental.categories.IncludeCategories=MyCat1,MyCat2 --filter=org.junit.experimental.categories.ExcludeCategories=MyCat3,MyCat4

您可以根据 `FilterFactory` 的任何实例来过滤测试。`--filter` 选项采用以下一般形式：
   
    java [Runner] --filter=[FilterFactory]=[Categories,]

- `Categories` 是一个标准的运行器，允许对带有特定类别标签的测试子集执行/排除。
 - 更多信息在 [[类别|Categories]] 页面。

## 实验性的运行器 ##
### Enclosed ###
- `Enclosed` - 如果您将测试放在内部类中，例如 Ant，将找不到它们。通过使用 Enclosed 运行外部类，内部类中的测试将会运行。您可能会将测试放在内部类中以便于组织，或者共享常量。
- JavaDoc: http://junit.org/javadoc/latest/org/junit/experimental/runners/Enclosed.html
- 在 [['Enclosed'-test-runner-example]] 页面上有用法的工作示例

## 第三方运行器 ##
用于 `@RunWith` 的第三方运行器的一些流行实现包括：
- [SpringJUnit4ClassRunner](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/test/context/junit4/SpringJUnit4ClassRunner.html)
- [MockitoJUnitRunner](http://site.mockito.org/mockito/docs/current/org/mockito/runners/MockitoJUnitRunner.html)
- [HierarchicalContextRunner](https://github.com/bechte/junit-hierarchicalcontextrunner/wiki)
- [Avh4's Nested](https://github.com/avh4/junit-nested)
- [NitorCreation's NestedRunner](https://github.com/NitorCreations/CoreComponents/tree/master/junit-runners)
- [[其他...|Custom-runners]]