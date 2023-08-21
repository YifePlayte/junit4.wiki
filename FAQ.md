_JUnit是一个简单的、开源的框架，用于编写和运行可重复的测试。它是xUnit架构的一个实例，用于单元测试框架。_

由[Mike Clark](mailto:mike@clarkware.com)（http://clarkware.com）编辑

上次修改于2006年2月20日

### 目录

1. 常见问题解答信息
 1. 谁负责这个FAQ？
 2. 我如何为这个FAQ做出贡献？
 3. 我在哪里可以获取最新版本的这个FAQ？

2. 概述
 1. 什么是JUnit？
 2. JUnit的主页在哪里？
 3. JUnit的邮件列表和论坛在哪里？
 4. JUnit的文档在哪里？
 5. 我在哪里可以找到关于JUnit的文章？
 6. 关于JUnit的最新消息是什么？
 7. JUnit的许可是什么？
 8. JUnit获得了哪些奖项？

3. 入门指南
 1. 我在哪里可以下载JUnit？
 2. 我如何安装JUnit？
 3. 我如何卸载JUnit？
 4. 我如何提问？
 5. 我如何提交错误、补丁或功能请求？

4. 编写测试
 1. 我如何编写和运行一个简单的测试？
 2. 我如何使用测试夹具？
 3. 我如何测试不返回任何内容的方法？
 4. 在什么条件下应该测试get()和set()方法？
 5. 在什么条件下不应该测试get()和set()方法？
 6. 我如何编写一个在抛出预期异常时通过的测试？
 7. 我如何编写一个在抛出意外异常时失败的测试？
 8. 我如何测试受保护的方法？
 9. 我如何测试私有方法？
 10. 为什么JUnit只报告单个测试中的第一个失败？
 11. 在Java 1.4中，“assert”是一个关键字。这不会与JUnit的assert()方法冲突吗？
 12. 我如何测试必须在J2EE容器中运行的事物（例如servlet、EJB）？
 13. 我需要为每个需要测试的类编写一个测试类吗？
 14. 是否有一个基本的模板可用于创建测试？
 15. 我如何为抽象类编写测试？
 16. 何时回收测试？

5. 组织测试
 1. 我应该把我的测试文件放在哪里？
 2. 如何为所有测试运行一次setUp()和tearDown()代码？

6. 运行测试
 1. 运行JUnit需要哪些CLASSPATH设置？
 2. 在测试JUnit或运行示例时，为什么会出现NoClassDefFoundError？
 3. 如何从命令窗口运行JUnit？
 4. 如何使用Ant运行JUnit？
 5. 如何使用Ant创建HTML测试报告？
 6. 如何将命令行参数传递给测试执行？
 7. 在使用XML接口的测试类中，为什么会出现LinkageError警告？
 8. 当我运行测试时，为什么会看到“Unknown Source”而不是源文件的行号的堆栈跟踪？
 9. 如何自动将所有测试类组织到一个TestSuite中，而不使用或管理显式的TestSuite？

7. 最佳实践
 1. 什么时候应该编写测试？
 2. 是否必须为每一项编写测试？
 3. “太简单而不会出错”的定义是什么？
 4. 我应该多久运行一次我的测试？
 5. 当有缺陷报告时，我该怎么办？
 6. 为什么不直接使用System.out.println()？
 7. 为什么不直接使用调试器？

8. 其他
 1. 我如何将JUnit集成到我的IDE中？
 2. 当测试失败时，我如何启动调试器？
 3. 在其他语言中，我可以找到类似于JUnit的单元测试框架在哪里？

### FAQ 信息
1. **谁负责这个FAQ？**

    当前版本的这个FAQ由[Mike Clark](mailto:mike@clarkware.com)维护。

    这个FAQ中的大部分智慧来自于许多在JUnit邮件列表和JUnit社区广泛参与的人们的集体见解和宝贵经验。

    如果你在这个FAQ的任何地方看到了你的创意，并且没有正确给予你信用，请发邮件给我，我会纠正这个问题。

2. **我如何为这个FAQ做出贡献？**

    对于这个FAQ的您的贡献非常受欢迎！JUnit社区提前感谢您。

    要为这个FAQ做出贡献，只需编写一个与JUnit相关的问题和答案，然后将未格式化的文本发送给[Mike Clark](mailto:mike@clarkware.com)。对于这个FAQ的任何修正也都会被欢迎。

    不会拒绝任何合理的贡献。您的名字将始终与您的贡献一同显示。

3. **我在哪里可以获取最新版本的这个FAQ？**

    这个FAQ的主要副本可以在 <http://junit.sourceforge.net/doc/faq/faq.htm> 找到。

    JUnit发行版还将这个FAQ包含在doc目录中。

### 概述

1. **什么是JUnit？**

    JUnit是一个简单的、开源的框架，用于编写和运行可重复的测试。它是xUnit架构的一个实例，用于单元测试框架。JUnit的特点包括：
        用于测试预期结果的断言
        用于共享常见测试数据的测试夹具
        用于运行测试的测试运行器

    JUnit最初是由Erich Gamma和Kent Beck编写的。

2. **JUnit的主页在哪里？**

    官方的JUnit主页位于 <http://junit.org>。

3. **JUnit的邮件列表和论坛在哪里？**

    有三个专门关于JUnit的邮件列表：

* [JUnit用户列表](http://groups.yahoo.com/group/junit/)。（在其中搜索以获取这里没有包含的常见问题的答案。）
* JUnit公告列表（链接： <http://lists.sourceforge.net/lists/listinfo/junit-announce>）
* JUnit开发者列表（链接： <http://lists.sourceforge.net/lists/listinfo/junit-devel>）

4. **JUnit的文档在哪里？**

    以下文档包含在JUnit发行版的doc目录中：

* JUnit测试受感染的：程序员喜欢编写测试（旧链接： <http://junit.sourceforge.net/doc/testinfected/testing.htm>）
* JUnit烹饪书（旧链接： <http://junit.sourceforge.net/doc/cookbook/cookbook.htm>）
* JUnit - A Cook's Tour（旧链接： <http://junit.sourceforge.net/doc/cookstour/cookstour.htm>）
* JUnit常见问题解答（旧链接： <http://junit.sourceforge.net/doc/faq/faq.htm>）

5. **我在哪里可以找到关于JUnit的文章？**

    JUnit主页维护了一个关于JUnit文章的列表。（链接已失效：<http://www.junit.org/news/article/index.htm>）

6. **关于JUnit的最新消息是什么？**

    JUnit主页发布了关于JUnit的最新消息。（链接已失效：<http://www.junit.org/news/index.htm>）

7. **JUnit的许可是什么？**

    JUnit是[开源软件](http://www.opensource.org/)，根据[Eclipse Public License Version 1.0](http://opensource.org/licenses/eclipse-1.0.html)发布，并托管在[GitHub](https://github.com/junit-team/junit4/)上。

8. **JUnit获得了哪些奖项？**

* [2002年JavaWorld编辑选择奖（ECA）](http://www.javaworld.com/javaworld/jw-03-2002/jw-0326-awards.html)
        最佳Java性能监控/测试工具

* [2001年JavaWorld编辑选择奖（ECA）](http://www.javaworld.com/javaworld/jw-06-2001/j1-01-awards.html)
        最佳Java性能监控/测试工具

### 入门指南

1. **我在哪里可以下载JUnit？**

    最新版本的JUnit可在SourceForge上获取。 (旧链接: <http://sourceforge.net/project/showfiles.php?group_id=15278>) (需要链接: <https://github.com/junit-team/junit4/wiki/Download-and-Install>)

2. **我如何安装JUnit？**

        首先，_下载_ (需要链接: <https://github.com/junit-team/junit4/wiki/Download-and-Install>) 最新版本的JUnit，下面称为'junit.zip'。

        然后在您选择的平台上安装JUnit：

        Windows

        在Windows上安装JUnit，请按照以下步骤进行：

            将junit.zip分发文件解压缩到一个称为%JUNIT_HOME%的目录中。
            将JUnit添加到类路径：

            set CLASSPATH=%CLASSPATH%;%JUNIT_HOME%\junit.jar

        Unix（bash）

        在Unix上安装JUnit，请按照以下步骤进行：

            将junit.zip分发文件解压缩到一个称为$JUNIT_HOME的目录中。
            将JUnit添加到类路径：

            export CLASSPATH=$CLASSPATH:$JUNIT_HOME/junit.jar

        （可选）解压缩$JUNIT_HOME/src.jar文件。

        通过运行JUnit附带的示例测试来测试安装。请注意，示例测试位于安装目录中，而不是junit.jar文件中。因此，请确保JUnit安装目录位于您的CLASSPATH上。然后只需键入：

            java org.junit.runner.JUnitCore org.junit.tests.AllTests 

        所有测试都应该通过，并显示"OK"消息。

        如果测试未通过，请验证junit.jar是否在CLASSPATH中。

        最后，阅读文档。

3. **我如何卸载JUnit？**

        删除您解压缩JUnit分发的目录结构。

        从CLASSPATH中删除junit.jar。

    JUnit不会修改注册表，因此只需删除所有文件即可完全卸载它。

4. **我如何提问？**

    如果FAQ或文档中没有回答的问题，请在jGuru讨论论坛或JUnit用户邮件列表上发布问题。

    在讨论论坛和邮件列表上请限制问题在技术范围内。请记住这些是公开的，因此请勿在问题中包含任何机密信息！

    在参与讨论论坛和邮件列表之前，请先阅读Eric Raymond的“How to ask questions the smart way”。

    注意：
    请不要将错误、补丁或功能请求提交到讨论论坛或邮件列表中。
    请参考“我如何提交错误、补丁或功能请求？”。

5. **我如何提交错误、补丁或功能请求？**

    JUnit鼓励程序员测试自己的软件。秉承这一精神，包含JUnit测试的错误、补丁和功能请求有更大的机会得到解决，而没有测试的则可能不那么容易。

    JUnit托管在SourceForge上。请使用SourceForge提供的工具提交您的反馈。

### 编写测试

1. **我如何编写和运行简单的测试？**

	创建一个类：

		package junitfaq;

		import org.junit.*;
		import static org.junit.Assert.*;

		import java.util.*;

		public class SimpleTest {

	编写一个测试方法（用`@Test`注解标记），在被测试对象上断言预期结果：

		@Test
		public void testEmptyCollection() {
			Collection collection = new ArrayList();
			assertTrue(collection.isEmpty());
		}

	如果你使用JUnit 3.x运行器运行JUnit 4测试，在`suite()`方法中使用JUnit4TestAdapter类编写一个方法，以创建包含所有测试方法的测试套件：

		public static junit.framework.Test suite() {
			return new junit.framework.JUnit4TestAdapter(SimpleTest.class);
		}

	尽管随着IDE运行器的出现，编写一个`main()`方法来运行测试已经不那么重要了，但仍然是可能的：

		public static void main(String args[]) {
		  org.junit.runner.JUnitCore.main("junitfaq.SimpleTest");
		}
	  }

	运行测试：

	要从控制台运行测试，请键入：

		java org.junit.runner.JUnitCore junitfaq.SimpleTest

	要使用`main()`中使用的测试运行器运行测试，请键入：

		java junitfaq.SimpleTest

	通过以下文本输出可看到测试通过的结果：

				.
		Time: 0

		OK (1 tests)


2. **我如何使用测试夹具？**

    （由Jeff Nielsen提交）

    如果您对一组共同的对象有两个或多个测试，那么测试夹具非常有用。使用测试夹具可以避免重复编写初始化（和清理）共同对象所需的代码。

    测试可以使用测试夹具中的对象（变量），每个测试在夹具中调用不同的对象方法，并断言不同的预期结果。每个测试在自己的测试夹具中运行，以将测试与其他测试所做的更改隔离开。也就是说，测试不共享测试夹具中对象的状态。由于测试是隔离的，因此它们可以以任何顺序运行。

    要创建一个测试夹具，为共同的对象声明实例变量。在一个带有`@Before`注解的公共void方法中初始化这些对象。JUnit框架在运行每个测试之前自动调用任何`@Before`方法。

    下面的示例展示了一个带有共同Collection对象的测试夹具。

        package junitfaq;

        import org.junit.*;
        import static org.junit.Assert.*;
        import java.util.*;

        public class SimpleTest {

            private Collection<Object> collection;

            @Before
            public void setUp() {
                collection = new ArrayList<Object>();
            }

            @Test
            public void testEmptyCollection() {
                assertTrue(collection.isEmpty());
            }

            @Test
            public void testOneItemCollection() {
                collection.add("itemA");
                assertEquals(1, collection.size());
            }
        }

    对于这个测试，方法可能按以下顺序执行：

        setUp()
        testEmptyCollection()
        setUp()
        testOneItemCollection()

    测试方法调用的顺序是不保证的，所以`testOneItemCollection()`可能在`testEmptyCollection()`之前执行。但是这没关系，因为每个方法都获得自己的collection实例。

    尽管JUnit为每个测试方法提供了夹具对象的新实例，但如果您在`@Before`方法中分配了任何外部资源，您应该通过在一个带有`@After`注解的方法中释放它们，来在测试运行后释放它们。JUnit框架在每次测试运行后自动调用任何`@After`方法。例如：

        package junitfaq;

        import org.junit.*;
        import static org.junit.Assert.*;
        import java.io.*;

        public class OutputTest {

            private File output;

            @Before
            public void createOutputFile() {
                output = new File(...);
            }

            @After
            public void deleteOutputFile() {
                output.delete();
            }

            @Test
            public void testSomethingWithFile() {
                ...
            }
        }

    对于这个测试，方法将按以下顺序执行：

        createOutputFile()
        testSomethingWithFile()
        deleteOutputFile()
                

3. **我如何测试不返回任何内容的方法？**

    （由Dave Astels提交）

    很多时候，如果一个方法不返回值，它可能会有一些副作用。实际上，如果它既不返回值又没有副作用，那么它就什么都没做。

    可能有一种方法来验证副作用是否按预期发生。例如，考虑Collection类中的add()方法。有一些方法可以验证副作用是否发生（即对象已添加）。您可以检查大小并断言它是否符合预期：

        @Test
        public void testCollectionAdd() {
            Collection collection = new ArrayList();
            assertEquals(0, collection.size());
            collection.add("itemA");
            assertEquals(1, collection.size());
            collection.add("itemB");
            assertEquals(2, collection.size());
        }

    另一种方法是使用MockObjects。

    一个相关的问题是进行测试设计。例如，如果您有一个用于输出到文件的方法，请不要传入文件名，甚至不要传入FileWriter。相反，传入一个Writer。这样，您可以传入一个StringWriter来捕获输出以进行测试。然后，您可以添加一个方法（例如writeToFileNamed(String filename)）来封装FileWriter的创建。

4. **在什么条件下应该测试get()和set()方法？**

    单元测试的目的是减少可能引发问题的恐惧感。如果您认为get()或set()方法可能会出现问题，或者实际上已经导致了缺陷，那么无论如何都应该编写测试。

    简而言之，测试直到您感到自信为止。您选择要测试的内容是主观的，基于您的经验和信心水平。请记住要务实并最大化您的测试投入。

    还请参考“多简单才会不容易出错？”。

5. **在什么条件下不应该测试get()和set()方法？**

    （由J. B. Rainsberger提交）

    大部分情况下，get/set方法几乎不会出错，如果它们几乎不会出错，那么为什么要测试它们呢？尽管通常情况下测试越多越好，但测试工作量与“代码覆盖率”之间存在明显的递减回报曲线。请记住这个格言：“测试直到恐惧变成无聊为止。”

    假设getX()方法只执行“return x;”，而setX()方法只执行“this.x = x;”。如果您编写以下测试：

        @Test
        public void testGetSetX() {
            setX(23);
            assertEquals(23, getX());
        }

    那么您在测试等同于以下内容：

        @Test
        public void testGetSetX() {
            x = 23;
            assertEquals(23, x);
        }

    或者，如果您愿意：

        @Test
        public void testGetSetX() {
            assertEquals(23, 23);
        }

    在这一点上，您正在测试Java编译器，或可能是解释器，而不是您的组件或应用程序。通常情况下，您不需要为Java做测试。

    如果您关心在调用getX()方法的时候属性是否已经设置过，那么您应该测试构造函数，而不是getX()方法。如果有多个构造函数，这种类型的测试特别有用：

        @Test
        public void testCreate() {
            assertEquals(23, new MyClass(23).getX());
        }

6. **我如何编写一个在抛出预期异常时通过的测试？**

    在`@Test`注解中添加可选的`expected`属性。以下是一个示例测试，当抛出预期的`IndexOutOfBoundsException`时会通过：

        @Test(expected = IndexOutOfBoundsException.class)
        public void testIndexOutOfBoundsException() {
            ArrayList emptyList = new ArrayList();
            Object o = emptyList.get(0);
        }

7. **我如何编写一个在抛出意外异常时失败的测试？**

    在测试方法的`throws`子句中声明异常，并且不要在测试方法内部捕获异常。未捕获的异常会导致测试失败并显示错误。

    以下是一个示例测试，当抛出`IndexOutOfBoundsException`时会失败：

        @Test
        public void testIndexOutOfBoundsExceptionNotRaised() 
            throws IndexOutOfBoundsException {
        
            ArrayList emptyList = new ArrayList();
            Object o = emptyList.get(0);
        }

8. **我如何测试受保护的方法？**

    将测试放在与被测试类相同的包中。

    参考“我应该把测试文件放在哪里？”以获取有关如何组织受保护方法访问测试的示例。

9. **我如何测试私有方法？**

    测试私有方法可能表明这些方法应该移到另一个类中，以促进可重用性。

    但是如果您必须...

    如果您使用的是JDK 1.3或更高版本，您可以使用反射来绕过访问控制机制，借助`PrivilegedAccessor`。有关如何使用它的详细信息，请阅读这篇文章。

10. **为什么JUnit在单个测试中只报告第一个失败？**

    （由J. B. Rainsberger提交）

    在单个测试中报告多个失败通常是测试做得过多的一个迹象，与单元测试应该做的内容相比。通常这意味着测试实际上是一个功能/验收/客户测试，或者如果它是一个单元测试，那么它就是一个太大的单元测试。

    JUnit 最适合使用许多小测试。它在测试类的不同实例中执行每个测试，并对每个测试报告失败。共享的设置代码在共享测试之间是最自然的。这是贯穿JUnit的设计决策，当您决定在每个测试中报告多个失败时，您就开始与JUnit对抗。这是不推荐的。

    长时间的测试是一个设计问题的征兆，表明可能存在设计问题。在这种情况下，肯特·贝克（Kent Beck）喜欢说“这是一个了解设计的机会。”我们希望在这些问题周围形成一种模式语言，但它尚未写下来。

    最后，请注意，具有多个断言的单个测试与具有多个测试的测试用例是同构的：

    一个测试方法，三个断言：

        public class MyTestCase {
            @Test
            public void testSomething() {
                // 为测试设置，操作本地变量
                assertTrue(condition1);
                assertTrue(condition2);
                assertTrue(condition3);
            }
        }

    三个测试方法，每个一个断言：

        public class MyTestCase {
            // 本地变量变为实例变量

            @Before
            public void setUp() {
                // 为测试设置，操作实例变量
            }
            
            @Test
            public void testCondition1() {
                assertTrue(condition1);
            }

            @Test
            public void testCondition2() {
                assertTrue(condition2);
            }

            @Test
            public void testCondition3() {
                assertTrue(condition3);
            }
        }

    得到的测试使用了JUnit的自然执行和报告机制，并且一个测试的失败不会影响其他测试的执行。通常情况下，您希望对于任何给定的错误，只有一个测试会失败，如果您可以管理的话。

11. **在Java 1.4中，assert是一个关键字。这不会与JUnit的assert()方法冲突吗？**

    JUnit 3.7弃用了`assert()`方法，并将其替换为`assertTrue()`方法，其工作方式完全相同。

    JUnit 4与`assert`关键字兼容。如果使用 `-ea` JVM开关运行，失败的断言将由JUnit报告。

12. **如何测试必须在J2EE容器中运行的组件（例如servlet，EJB）？**

    将J2EE组件重构为委派功能给不必在J2EE容器中运行的其他对象，将会改善软件的设计和可测试性。

    Cactus是一个开源的JUnit扩展，可用于在其自然环境中测试J2EE组件。

13. **我需要为每个需要测试的类编写一个测试类吗？**

    （由J. B. Rainsberger提交）

    不需要。起初，每个被测试类通常会对应一个测试类，但这并非必须。

    测试类只是提供了一种组织测试的方式，不再有其他作用。通常，您会为每个被测试类创建一个测试类，但后来您可能会发现一小组测试彼此之间具有共同的测试装置而应该放在一起。在这种情况下，您可以将这些测试移到一个新的测试类中。这是一个简单的面向对象的重构：分离做太多事情的对象的职责。

    另一个需要考虑的问题是，TestSuite是JUnit中的最小执行单位：如果不更改源代码，您无法一次执行比TestSuite更小的内容。在这种情况下，除非这些测试彼此之间“属于一起”，否则可能不希望将测试放在同一个测试类中。如果您有两组测试，您认为希望将它们分别执行，那么将它们放在不同的测试类中是明智的。

14. **是否有一个基本的模板可用于创建测试？**

    （由Eric Armstrong提交）

    以下模板是一个很好的起点。复制/粘贴并根据您的编码风格编辑这些模板。

    SampleTest 是一个基本的测试模板：

        import org.junit.*;
        import static org.junit.Assert.*;

        public class SampleTest {

            private java.util.List emptyList;

            /**
             * 设置测试装置。
             * （在每个测试用例方法之前调用。）
             */
            @Before
            public void setUp() {
                emptyList = new java.util.ArrayList();
            }

            /**
             * 拆除测试装置。
             * （在每个测试用例方法之后调用。）
             */
            @After
            public void tearDown() {
                emptyList = null;
            }
            
            @Test
            public void testSomeBehavior() {
                assertEquals("空列表应该有0个元素", 0, emptyList.size());
            }

            @Test(expected=IndexOutOfBoundsException.class)
            public void testForException() {
                Object o = emptyList.get(0);
            }
        }

15. **如何为抽象类编写测试？**

    参考http://c2.com/cgi/wiki?AbstractTestCases。

16. **测试何时进行垃圾回收？**

    （由Timothy Wall和Kent Beck提交）

    根据设计，Test实例的树在第一遍构建，然后在第二遍执行测试。测试运行器在整个测试执行期间都会持有对所有Test实例的强引用。这意味着在拥有许多Test实例的长时间测试运行中，直到整个测试运行结束之前，可能没有一个测试可以被垃圾回收。

    因此，如果在测试中分配了外部或有限的资源，您需要负责释放这些资源。例如，在tearDown()方法中显式地将对象设置为null，可以使其在整个测试运行结束之前进行垃圾回收。

### 组织测试

1. **我应该把测试文件放在哪里？**

   您可以将测试文件放置在与被测试类相同的包和目录中。

   例如：

        src
           com
              xyz
                 SomeClass.java
                 SomeClassTest.java

   虽然这对于小型项目来说已经足够，但许多开发人员认为这种方法会让源代码目录变得杂乱，而且在不包含不必要的测试代码或者编写不必要复杂的打包任务的情况下，很难将客户交付成果进行打包。

   更好的方法可能是将测试放置在一个单独的并行目录结构中，并进行包对齐。

   例如：

        src
           com
              xyz
                 SomeClass.java
        test
           com
              xyz
                 SomeClassTest.java

   这两种方法都允许测试代码访问被测试类的所有公共和包内可见方法。

   有些开发人员提议将测试放置在被测试类的子包中（例如com.xyz.test）。不过本FAQ的作者认为，这种做法并没有明显的优势，而且他认为那些提议这样做的开发人员可能在代码中的花括号上下错位了。 :-)

2. **如何为所有测试运行一次的setUp()和tearDown()代码？**

   对于所有测试运行一次的setUp()和tearDown()代码的需求通常意味着设计存在过度耦合。如果两个或多个测试必须共享相同的测试环境状态，那么这可能表明被测试类存在一些不合理的依赖关系。

   通过重构设计，进一步减少被测试类的耦合，并消除代码冗余，通常比共享测试环境更有价值。

   但是如果您确实需要...

   您可以在方法上添加@BeforeClass注解，以便在类中的所有测试之前运行一次，也可以在方法上添加@AfterClass注解，以便在类中的所有测试之后运行一次。以下是一个示例：

        package junitfaq;

        import org.junit.*;
        import static org.junit.Assert.*;
        import java.util.*;
        
        public class SimpleTest {
        
            private Collection collection;
    	
            @BeforeClass
            public static void oneTimeSetUp() {
                // 一次性初始化代码        
            }

            @AfterClass
            public static void oneTimeTearDown() {
                // 一次性清理代码
            }

            @Before
            public void setUp() {
                collection = new ArrayList();
            }
    	
            @After
            public void tearDown() {
                collection.clear();
            }

            @Test
            public void testEmptyCollection() {
                assertTrue(collection.isEmpty());
            }
    	
            @Test
            public void testOneItemCollection() {
                collection.add("itemA");
                assertEquals(1, collection.size());
            }
        }
        
   给定这个测试，方法将按以下顺序执行：

        oneTimeSetUp()
        setUp()
        testEmptyCollection()
        tearDown()
        setUp()
        testOneItemCollection()
        tearDown()
        oneTimeTearDown()


### 运行测试

1. **运行 JUnit 需要哪些 CLASSPATH 设置？**

   要运行您的 JUnit 测试，您的 CLASSPATH 需要包含以下元素：
        JUnit 类文件
        您的类文件，包括 JUnit 测试类
        您的类文件所依赖的库

   如果尝试运行测试导致 NoClassDefFoundError 错误，则可能是您的 CLASSPATH 缺少了某些内容。

   Windows 示例：

        set CLASSPATH=%JUNIT_HOME%\junit.jar;c:\myproject\classes;c:\myproject\lib\something.jar

   Unix（bash）示例：

        export CLASSPATH=$JUNIT_HOME/junit.jar:/myproject/classes:/myproject/lib/something.jar

2. **在尝试测试 JUnit 或运行示例时为什么会出现 NoClassDefFoundError 错误？**

   最可能的原因是您的 CLASSPATH 中不包含 JUnit 安装目录。

   有关更多指导，请参阅“运行 JUnit 需要哪些 CLASSPATH 设置？”。

   还可以考虑运行 WhichJunit 来打印运行和测试 JUnit 及其示例所需的 JUnit 类文件的绝对位置。

   如果 CLASSPATH 看起来很神秘，阅读此内容！

3. **如何从命令窗口运行 JUnit？**

   - 设置您的 CLASSPATH
   - 调用运行器：

        java org.junit.runner.JUnitCore <测试类名>

4. **如何使用 Ant 运行 JUnit？**

   - 定义所需的 Ant 属性：

        <property name="src" value="./src" />
        <property name="lib" value="./lib" />
        <property name="classes" value="./classes" />
        <property name="test.class.name" value="com.xyz.MyTestSuite" />
        	  

   - 设置要由 JUnit 使用的 CLASSPATH：

        <path id="test.classpath">
          <pathelement location="${classes}" />
          <pathelement location="/path/to/junit.jar" />
          <fileset dir="${lib}">
            <include name="**/*.jar"/>
          </fileset>
        </path>
        	  

   - 定义用于运行 JUnit 的 Ant 任务：

        <target name="test">
          <junit fork="yes" haltonfailure="yes">
            <test name="${test.class.name}" />
            <formatter type="plain" usefile="false" />
            <classpath refid="test.classpath" />
          </junit>
        </target>
        	  

   - 运行测试：
   
        ant test

   有关更多信息，请参阅 JUnit Ant 任务。

5. **如何使用Ant生成HTML测试报告？**

（由Eric Armstrong和Steffen Gemkow提交）

确保Ant的optional.jar文件要么在您的CLASSPATH中，要么存在于$ANT_HOME/lib目录中。

添加一个ANT属性，用于指定包含HTML报告的目录：
```xml
<property name="test.reports" value="./reports" />
```

定义运行JUnit和生成报告的Ant任务：

```xml
<target name="test-html">
  <junit fork="yes" printsummary="no" haltonfailure="no">
    <batchtest fork="yes" todir="${test.reports}" >
      <fileset dir="${classes}">
        <include name="**/*Test.class" />
      </fileset>
    </batchtest>
    <formatter type="xml" />
    <classpath refid="test.classpath" />
  </junit>

  <junitreport todir="${test.reports}">
    <fileset dir="${test.reports}">
      <include name="TEST-*.xml" />
    </fileset>
    <report todir="${test.reports}" />
  </junitreport>
</target>
```

运行测试：
```sh
ant test-html
```

有关更多信息，请参阅JUnit Ant任务。

6. **How do I pass command-line arguments to a test execution?**

    Use the -D JVM command-line options, as in:

        -DparameterName=parameterValue 

    If the number of parameters on the command line gets unweildy, pass in the location of a property file that defines a set of parameters. Alternatively, the JUnit-addons package contains the XMLPropertyManager and PropertyManager classes that allow you to define a property file (or XML file) containing test parameters.

7. **Why do I get a LinkageError when using XML interfaces in my test?**

    (Submitted by: Scott Stirling)

    The workaround as of JUnit 3.7 is to add org.w3c.dom.* and org.xml.sax.* to your excluded.properties.

    It's just a matter of time before this fix becomes incorporated into the released version of JUnit's excluded.properties, since JAXP is a standard part of JDK 1.4. It will be just like excluding org.omg.*. By the way, if you download the JUnit source from its Sourceforge CVS, you will find that these patterns have already been added to the default excluded.properties and so has a pattern for JINI. In fact, here is the current version in CVS, which demonstrates how to add exclusions to the list too:

        #
        # The list of excluded package paths for the TestCaseClassLoader
        #
        excluded.0=sun.*
        excluded.1=com.sun.*
        excluded.2=org.omg.*
        excluded.3=javax.*
        excluded.4=sunw.*
        excluded.5=java.*
        excluded.6=org.w3c.dom.*
        excluded.7=org.xml.sax.*
        excluded.8=net.jini.*
              

    This is the most common case where the default excluded.properties list needs modification. The cause of the LinkageError is related to using JAXP in your test cases. By JAXP I mean the whole set of javax.xml.* classes and the supporting org.w3c.dom.* and org.xml.sax.* classes.

    As stated above, the JUnit GUI TestRunners' classloader relies on the excluded.properties for classes it should delegate to the system classloader. JAXP is an unusual case because it is a standard Java extension library dependent on classes whose package names (org.w3c.dom.* and org.xml.sax.*) do not begin with a standard Java or Sun prefix. This is similar to the relationship between javax.rmi.* and the org.omg.* classes, which have been excluded by default in JUnit'ss excluded.properties for a while.

    What can happen, and frequently does when using the JUnit Swing or AWT UI with test cases that reference, use or depend on JAXP classes, such as Log4J, Apache SOAP, Axis, Cocoon, etc., is that the JUnit class loader (properly) delegates javax.xml.* classes it "sees" to the system loader. But then the system loader, in the process of initializing and loading that JAXP class, links and loads up a bunch of org.w3c.dom/org.xml.sax classes. When it does so, the JUnit custom classloader is not involved at all because the system classloader never delegates "down" or checks with custom classloaders to see if a class is already loaded. At any point after this, if the JUnit loader is asked to load an org.w3c.dom/org.xml.sax class that it's never seen before, it will try to load it because the class' name doesn't match any of the patterns in the default exclude list. That's when a LinkageError occurs. This is really a flaw in the JUnit classloader design, but there is the workaround given above.

    Java 2 JVMs keep classes (remember, classes and objects, though related, are different entities to the JVM - I'm talking about classes here, not object instances) in namespaces, identifying them by their fully qualified classname plus the instance of their defining (not initiating) loader. The JVM will attempt to assign all unloaded classes referenced by an already defined and loaded class to that class's defining loader. The JVM's classresolver routine (implemented as a C function in the JVM source code) keeps track of all these class loading events and "sees" if another classloader (such as the JUnit custom loader) attempts to define a class that has already been defined by the system loader. According to the rules of Java 2 loader constraints, in case a class has already been defined by the system loader, any attempts to load a class should first be delegated to the system loader. A "proper" way for JUnit to handle this feature would be to load classes from a repository other than the CLASSPATH that the system classloader knows nothing about. And then the JUnit custom classloader could follow the standard Java 2 delegation model, which is to always delegate class loading to the system loader, and only attempt to load if that fails. Since they both load from the CLASSPATH in the current model, if the JUnit loader delegated like it's supposed to, it would never get to load any classes since the system loader would always find them.

    You could try to hack around this in the JUnit source by catching the LinkageError in TestCaseClassLoader's loadClass() method and then making a recovery call to findSystemClass() -- thereby delegating to the system loader after the violation has been caught. But this hack only works some of the time, because now you can have the reverse problem where the JUnit loader will load a host of org.w3c.dom/org.xml.sax classes, and then the system loader violates the loader contraints at some point when it tries to do exactly what I described above with JAXP because it doesn't ever delegate to its logical child (the JUnit loader). Inevitably, if your test cases use many JAXP and related XML classes, one or the other classloader will end up violating the constraints whatever you do.

8. **Why do I get the warning "AssertionFailedError: No tests found in XXX" when I run my test?**

    Make sure you have more or more method annotated with @Test.

    For example:

        @Test
        public void testSomething() {
        }
              

9. **Why do I see "Unknown Source" in the stack trace of a test failure, rather than the source file's line number?**

    The debug option for the Java compiler must be enabled in order to see source file and line number information in a stack trace.

    When invoking the Java compiler from the command line, use the -g option to generate all debugging info.

    When invoking the Java compiler from an Ant task, use the debug="on" attribute. For example:

        <javac srcdir="${src}" destdir="${build}" debug="on" /> 

    When using older JVMs pre-Hotspot (JDK 1.1 and most/all 1.2), run JUnit with the -DJAVA_COMPILER=none JMV command line argument to prevent runtime JIT compilation from obscuring line number info.

    Compiling the test source with debug enabled will show the line where the assertion failed. Compiling the non-test source with debug enabled will show the line where an exception was raised in the class under test.

10. **How do I organize all test classes in a TestSuite automatically and not use or manage a TestSuite explicitly?**

    There are a number of ways to do this. In Ant, use the junit task and the batchtest element:
    
        <junit printsummary="yes" haltonfailure="yes">
          ...
          <batchtest fork="yes">
            <fileset dir="${src.dir}">
               <include name="**/*Test.java" />
               <include name="**/Test*.java" />
            </fileset>
          </batchtest>
        </junit> 

    Idiomatic naming patterns for unit tests are `Test*.java` and `*Test.java`. Documentation and examples are at http://ant.apache.org/manual/Tasks/junit.html.

    Use the DirectorySuiteBuilder and ArchiveSuiteBuilder (for jar/zip files) classes provided by JUnit-addons project:

            DirectorySuiteBuilder builder = new DirectorySuiteBuilder();
            builder.setSuffix("Test");
            Test suite = builer.suite("/home/project/myproject/tests"); 

    Documentation and examples are at http://junit-addons.sourceforge.net.

    Write your own custom suite builder.

    Have your test classes implement an interface and write a treewalker to load each class in a directory, inspect the class, and add any classes that implement the interface to a TestSuite.

    You might only want to do this if you are very uncomfortable with using a naming convention for test classes. Aside from being slow for larger suites, ultimately it's arguable whether it's more effort to follow a naming convention that have test classes implement an interface!

    An example of this approach is at http://www.javaworld.com/javaworld/jw-12-2000/jw-1221-junit_p.html.

### Best Practices

1. **When should tests be written?**

    Tests should be written before the code. Test-first programming is practiced by only writing new code when an automated test is failing.

    Good tests tell you how to best design the system for its intended use. They effectively communicate in an executable format how to use the software. They also prevent tendencies to over-build the system based on speculation. When all the tests pass, you know you're done!

    Whenever a customer test fails or a bug is reported, first write the necessary unit test(s) to expose the bug(s), then fix them. This makes it almost impossible for that particular bug to resurface later.

    Test-driven development is a lot more fun than writing tests after the code seems to be working. Give it a try!

2. **Do I have to write a test for everything?**

    No, just test everything that could reasonably break.

    Be practical and maximize your testing investment. Remember that investments in testing are equal investments in design. If defects aren't being reported and your design responds well to change, then you're probably testing enough. If you're spending a lot of time fixing defects and your design is difficult to grow, you should write more tests.

    If something is difficult to test, it's usually an opportunity for a design improvement. Look to improve the design so that it's easier to test, and by doing so a better design will usually emerge.

3. **How simple is 'too simple to break'?**

    (Submitted by: J. B. Rainsberger)

    The general philosophy is this: if it can't break on its own, it's too simple to break.

    First example is the getX() method. Suppose the getX() method only answers the value of an instance variable. In that case, getX() cannot break unless either the compiler or the interpreter is also broken. For that reason, don't test getX(); there is no benefit. The same is true of the setX() method, although if your setX() method does any parameter validation or has any side effects, you likely need to test it.

    Next example: suppose you have written a method that does nothing but forward parameters into a method called on another object. That method is too simple to break.

        public void myMethod(final int a, final String b) {
            myCollaborator.anotherMethod(a, b);
        }
              

    myMethod cannot possibly break because it does nothing: it forwards its input to another object and that's all.

    The only precondition for this method is "myCollaborator != null", but that is generally the responsibility of the constructor, and not of myMethod. If you are concerned, add a test to verify that myCollaborator is always set to something non-null by every constructor.

    The only way myMethod could break would be if myCollaborator.anotherMethod() were broken. In that case, test myCollaborator, and not the current class.

    It is true that adding tests for even these simple methods guards against the possibility that someone refactors and makes the methods "not-so-simple" anymore. In that case, though, the refactorer needs to be aware that the method is now complex enough to break, and should write tests for it -- and preferably before the refactoring.

    Another example: suppose you have a JSP and, like a good programmer, you have removed all business logic from it. All it does is provide a layout for a number of JavaBeans and never does anything that could change the value of any object. That JSP is too simple to break, and since JSPs are notoriously annoying to test, you should strive to make all your JSPs too simple to break.

    Here's the way testing goes:

        becomeTimidAndTestEverything
        while writingTheSameThingOverAndOverAgain
            becomeMoreAggressive
            writeFewerTests
            writeTestsForMoreInterestingCases
            if getBurnedByStupidDefect
                feelStupid
                becomeTimidAndTestEverything
            end
        end
              

    The loop, as you can see, never terminates.

4. **How often should I run my tests?**

    Run all your unit tests as often as possible, ideally every time the code is changed. Make sure all your unit tests always run at 100%. Frequent testing gives you confidence that your changes didn't break anything and generally lowers the stress of programming in the dark.

    For larger systems, you may just run specific test suites that are relevant to the code you're working on.

    Run all your acceptance, integration, stress, and unit tests at least once per day (or night).

    If you're using Eclipse, be sure to check out David Saff's continuous testing plug-in.

5. **What do I do when a defect is reported?**

    Test-driven development generally lowers the defect density of software. But we're all fallible, so sometimes a defect will slip through. When this happens, write a failing test that exposes the defect. When the test passes, you know the defect is fixed!

    Don't forget to use this as a learning opportunity. Perhaps the defect could have been prevented by being more aggressive about testing everything that could reasonably break.

6. **Why not just use System.out.println()?**

    Inserting debug statements into code is a low-tech method for debugging it. It usually requires that output be scanned manually every time the program is run to ensure that the code is doing what's expected.

    It generally takes less time in the long run to codify expectations in the form of an automated JUnit test that retains its value over time. If it's difficult to write a test to assert expectations, the tests may be telling you that shorter and more cohesive methods would improve your design.

7. **Why not just use a debugger?**

    Debuggers are commonly used to step through code and inspect that the variables along the way contain the expected values. But stepping through a program in a debugger is a manual process that requires tedious visual inspections. In essence, the debugging session is nothing more than a manual check of expected vs. actual results. Moreover, every time the program changes we must manually step back through the program in the debugger to ensure that nothing broke.

    It generally takes less time to codify expectations in the form of an automated JUnit test that retains its value over time. If it's difficult to write a test to assert expected values, the tests may be telling you that shorter and more cohesive methods would improve your design.

### Miscellaneous

1. **How do I integrate JUnit with my IDE?**

    The JUnit home page maintains a list of IDE integration instructions.

2. **How do I launch a debugger when a test fails?**

    Start the TestRunner under the debugger and configure the debugger so that it catches the junit.framework.AssertionFailedError.

    How you configure this depends on the debugger you prefer to use. Most Java debuggers provide support to stop the program when a specific exception is raised.

    Notice that this will only launch the debugger when an expected failure occurs.

3. **Where can I find unit testing frameworks similar to JUnit for other languages?**

    XProgramming.com maintains a complete list of available xUnit testing frameworks.

