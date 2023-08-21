_我希望我没有触碰到任何人的敏感地带，通过为如此重要和庞大的主题创建一个新页面，但我确实认为推动这个主题非常重要，而这个页面是我推动进展的尝试。_

# 初衷

根据[这篇和其他在邮件列表上的讨论](https://groups.yahoo.com/neo/groups/junit/conversations/messages/24156)，许多人似乎对在JUnit中以更灵活的方式编写测试感兴趣。一个灵感来自于[ScalaTest](http://www.scalatest.org/getting_started_with_fun_suite)，但其他类似的方法也适用于各种语言，包括TestRunners，例如https://github.com/stefanbirkner/talkative-junit-tests/blob/master/src/test/java/com/github/stefanbirkner/junit/talkative/ExampleTest.java

在2014年10月的德国XP-Days会议上，包括Marc和Stefan在内的一些开发人员讨论了JUnit的发展方向。这是该讨论的结果，旨在作为进一步讨论和行动的起点。

# 愿景

如果JUnit能够提供一种以闭包形式注册测试的方法，同时提供名称，这将允许以更灵活的方式创建、操作和执行测试。因此，也许在将来的某个时候，标准的JUnit测试可能会像这样：

```java
public class SomeTest extends JUnitTest {{
    test ("Test something", () -> {
            assertEquals(1, 1);
    });
     
    test ("Test something else", () -> {
            assertEquals(2, 2);
    });
}}
```

# 挑战

许多工具，如IDE，期望测试是方法，会进行一些奇怪的操作，比如解析堆栈跟踪以找到那些方法。这反过来用于允许从测试失败导航到测试代码和执行单个测试。当使用Parameterized等其他TestRunners时，这些功能已经失败。虽然这在某些情况下可能是可以接受的，但对于任何有望成为默认编写测试方式的事物，这肯定是不可接受的。以下是我们可能需要考虑的想法、关注点和主题的集合，这些是在我们能够认真考虑被命名为JUnit 5的东西之前的必要步骤。

# 主题、想法、关注点

终极测试用例：使用SpringJUnitRunner的参数化测试应该能够执行单个测试并在IDE中跳转到测试代码

* 测试名称

* 多重执行/级联名称。像JBehave这样的工具使故事中的每个步骤都成为一个测试。这导致了在某些情况下重复执行测试，从而造成问题（我认为Marc可以为此提供更多输入）。也许可以通过包含它们所属的测试套件名称来避免这种情况？

* 全局规则，即可添加到测试中而不改变测试的类似规则的事物。

* 查找测试，当前每个工具（IDE、构建工具等）都有自己的方式来查找目录或文件系统中的所有测试。这也应该允许使用工具的现有知识，以提供必要的性能。

* 跳转到源代码。JUnit应该提供一种标准化的方式来标识资源（源代码、故事文件或某些测试管理工具的URL）

* 过滤：需要一种标准的方法来过滤要执行的测试。

* 测试顺序：我们都同意良好的单元测试不依赖于其执行顺序。但是，对于集成测试，如果想要实现可接受的性能，通常没有其他选择。

# 下一步

我认为下一步是开始一些讨论，目标是制定出需要完成的计划。我认为完美的结果将是共同的理解和一系列开发人员可以开始工作的问题。

在JUnit邮件列表上的[初始讨论](https://groups.yahoo.com/neo/groups/junit/conversations/topics/24605)之后，[Testing Java 8](https://groups.google.com/forum/#!forum/testing-java-8) Google Group 被创建出来，用于继续讨论这个和相关的问题。

# 更新：JUnit Lambda

从2015年10月开始，将通过[众筹活动](https://www.indiegogo.com/projects/junit-lambda/x/9569627#/story)来开发JUnit的新版本。
关于新实现的讨论将在[JUnit Lambda的项目维基](https://github.com/junit-team/junit-lambda/wiki)上进行。