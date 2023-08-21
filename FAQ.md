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

6. **如何向测试执行传递命令行参数？**

您可以使用以下方式使用JVM命令行选项来传递参数：

```sh
-DparameterName=parameterValue
```

如果命令行上的参数数量变得复杂，您可以传递一个属性文件的位置，该文件定义了一组参数。另外，JUnit-addons包中包含XMLPropertyManager和PropertyManager类，允许您定义一个包含测试参数的属性文件（或XML文件）。

7. **为什么在我的测试中使用XML接口时会出现LinkageError？**

（由Scott Stirling提交）

截至JUnit 3.7版本，解决方法是将org.w3c.dom.*和org.xml.sax.*添加到您的excluded.properties文件中。

目前，这个修复方法已经被纳入了JUnit发布版本的excluded.properties中，因为JAXP是JDK 1.4的标准组成部分。这就像排除org.omg.*一样。顺便说一下，如果您从Sourceforge的CVS下载JUnit源代码，您会发现这些模式已经被添加到默认的excluded.properties中，还有一个用于JINI的模式。事实上，下面是CVS中的当前版本，演示了如何将排除添加到列表中：

```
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
```

这是最常见的情况，需要修改默认的excluded.properties列表。LinkageError的原因与在测试用例中使用JAXP有关。在此指的是整个javax.xml.*类集以及支持的org.w3c.dom.*和org.xml.sax.*类。

如上所述，JUnit GUI TestRunners的类加载器依赖于excluded.properties，以决定应将哪些类委派给系统类加载器。JAXP是一个不寻常的情况，因为它是一个依赖于包名（org.w3c.dom.*和org.xml.sax.*）不以标准Java或Sun前缀开头的类的标准Java扩展库。这类似于javax.rmi.*与org.omg.*类之间的关系，这些类在JUnit的excluded.properties中已经默认排除了一段时间。

当在JUnit Swing或AWT UI中使用引用、使用或依赖于JAXP类（例如Log4J、Apache SOAP、Axis、Cocoon等）的测试用例时，经常会出现以下情况：JUnit类加载器会将它“看到”的javax.xml.*类委派给系统加载器。然后，系统加载器在初始化和加载JAXP类的过程中，链接和加载一堆org.w3c.dom/org.xml.sax类。在这个过程中，JUnit自定义类加载器根本不参与，因为系统类加载器从不向下委托或检查自定义类加载器，以查看类是否已加载。在此之后的任何时候，如果要求JUnit加载一个它从未见过的org.w3c.dom/org.xml.sax类，它将尝试加载它，因为该类的名称与默认排除列表中的任何模式都不匹配。这就是LinkageError发生的时候。这实际上是JUnit类加载器设计上的一个缺陷，但上面提供了解决方法。

Java 2 JVM将类（请记住，类和对象虽然相关，但在JVM中是不同的实体 - 我在这里谈论的是类，而不是对象实例）保存在命名空间中，通过其完全限定的类名加上其定义（不是启动）加载器的实例来识别它们。JVM将尝试将已定义和加载的类引用的所有未加载类分配给该类的定义加载器。JVM的类解析器例程（在JVM源代码中实现为C函数）跟踪所有这些类加载事件，并“看到”如果另一个类加载器（如JUnit自定义加载器）试图定义已由系统加载器定义的类。根据Java 2加载器约束的规则，如果类已由系统加载器定义，任何加载类的尝试应首先委派给系统加载器。JUnit以“正确”的方式处理此功能的方法将是从与系统类加载器无关的CLASSPATH以外的存储库加载类。然后JUnit自定义类加载器可以遵循标准的Java 2委派模型，即始终将类加载委派给系统加载器，只有在加载失败时才尝试加载。由于它们都从当前模型的CLASSPATH中加载，如果JUnit加载器像它应该的那样委派，它永远不会加载任何类，因为系统加载器总是会找到它们。

您可以尝试在TestCaseClassLoader的loadClass()方法中捕获LinkageError，然后在违规被捕获后对findSystemClass()进行恢复调用 - 从而在违规被捕获后委托给系统加载器。但是这种方法只在某些情况下有效，因为现在您可能会遇到反向问题，即JUnit加载器将加载一堆org.w3c.dom/org.xml.sax类，然后系统加载器在尝试使用JAXP执行我上面描述的操作时，在某些时候违反了加载器约束，因为它从不委派给其逻辑子加载器（JUnit加载器）。不论您做什么，不可避免地，如果您的测试用例使用许多JAXP和相关的XML类，其中一个类加载器会违反约束。

8. **为什么在运行我的测试时会出现警告"AssertionFailedError: No tests found in XXX"？**

请确保您的方法中有一个或多个使用@Test注解标注的方法。

例如：

```java
@Test
public void testSomething() {
}
```

9. **为什么在测试失败的堆栈跟踪中看到"Unknown Source"，而不是源文件的行号？**

在堆栈跟踪中看到源文件和行号信息，需要启用Java编译器的调试选项。

在从命令行调用Java编译器时，使用-g选项生成所有调试信息。

在从Ant任务中调用Java编译器时，使用debug="on"属性。例如：

```xml
<javac srcdir="${src}" destdir="${build}" debug="on" />
```

在使用旧的JVM（JDK 1.1和大多数/全部1.2之前的版本）时，使用-JAVA_COMPILER=none JVM命令行参数运行JUnit，以防止运行时JIT编译遮挡行号信息。

使用启用调试的方式编译测试源代码将显示断言失败的行。使用启用调试的方式编译非测试源代码将显示在被测试类中引发异常的行。

10. **如何自动将所有测试类组织成一个TestSuite，而不需要显式地使用或管理TestSuite？**

有多种方法可以实现这个目标。在Ant中，可以使用junit任务和batchtest元素：

```xml
<junit printsummary="yes" haltonfailure="yes">
  ...
  <batchtest fork="yes">
    <fileset dir="${src.dir}">
      <include name="**/*Test.java" />
      <include name="**/Test*.java" />
    </fileset>
  </batchtest>
</junit>
```

单元测试的惯用命名模式是`Test*.java`和`*Test.java`。相关的文档和示例可以在 http://ant.apache.org/manual/Tasks/junit.html 找到。

您还可以使用JUnit-addons项目提供的DirectorySuiteBuilder和ArchiveSuiteBuilder（用于jar/zip文件）类：

```java
DirectorySuiteBuilder builder = new DirectorySuiteBuilder();
builder.setSuffix("Test");
Test suite = builder.suite("/home/project/myproject/tests");
```

相关的文档和示例可以在 http://junit-addons.sourceforge.net 找到。

您也可以编写自己的自定义测试套件构建器。

您可以让您的测试类实现一个接口，并编写一个树遍历器来加载目录中的每个类，检查类，并将实现接口的任何类添加到一个TestSuite中。

只有当您对使用测试类的命名约定非常不舒服时，才可能需要采取这种方法。除了对于更大的测试套件来说速度较慢之外，最终是否花费更多的精力遵循命名约定，还是让测试类实现一个接口，是值得商榷的！

这种方法的示例可以在 http://www.javaworld.com/javaworld/jw-12-2000/jw-1221-junit_p.html 找到。

### 最佳实践

1. **什么时候应该编写测试？**

测试应该在编写代码之前编写。测试优先的编程方式是只有在自动化测试失败时才编写新代码。

良好的测试告诉您如何为预期的用途最佳地设计系统。它们以可执行的格式有效地传达了如何使用软件。它们还防止了基于猜测的过度构建系统的趋势。当所有测试都通过时，您就知道完成了！

每当客户测试失败或报告了错误时，首先编写必要的单元测试来暴露错误，然后修复它们。这几乎使得特定的错误无法在以后重新出现。

测试驱动开发比在代码似乎工作正常后编写测试要有趣得多。不妨试一试！

2. **我是否需要为所有东西编写测试？**

不需要，只需测试一切可能会出现问题的内容。

要实际并最大化您的测试投资。请记住，测试投资与设计投资相等。如果没有报告缺陷，并且您的设计对变化有良好的响应，那么您可能已经足够测试了。如果您花费了大量时间来修复缺陷，并且您的设计难以扩展，那么您应该编写更多的测试。

如果某些内容难以测试，通常这是改进设计的机会。尝试改进设计，使其更易于测试，通过这样做，通常会出现更好的设计。

3. **“太简单以至于不会出错”的标准有多简单？**

（由J. B. Rainsberger提交）

一般的哲学观点是：如果它无法自行出错，那么它就太简单以至于不会出错。

首先举个getX()方法的例子。假设getX()方法只返回实例变量的值。在这种情况下，getX()除非编译器或解释器也出错，否则不会出错。因此，不需要测试getX()；这没有任何好处。setX()方法也是如此，尽管如果您的setX()方法执行参数验证或具有任何副作用，您可能需要测试它。

接下来的例子：假设您编写了一个方法，它只是将参数转发到另一个对象上调用的方法。这个方法太简单，不会出错。

```java
public void myMethod(final int a, final String b) {
    myCollaborator.anotherMethod(a, b);
}
```

myMethod几乎不可能出错，因为它什么都不做：它将其输入转发到另一个对象，仅此而已。

这个方法的唯一前提条件是“myCollaborator != null”，但通常是构造函数的责任，而不是myMethod的责任。如果您担心，可以添加一个测试来验证每个构造函数始终将myCollaborator设置为非null的值。

myMethod唯一可能出错的方式是myCollaborator.anotherMethod()出错。在这种情况下，测试myCollaborator，而不是当前类。

当然，即使对这些简单的方法添加测试，也可以防止有人进行重构，使方法“不再那么简单”。不过，在这种情况下，重构者需要意识到该方法现在足够复杂，有可能出错，并且应该为其编写测试 - 最好是在重构之前。

另一个例子：假设您有一个JSP，就像一个好的程序员一样，您已将其中的所有业务逻辑移除。它所做的只是为一些JavaBean提供布局，永远不会执行任何可能改变任何对象值的操作。这个JSP太简单，不会出错，由于JSP通常很难测试，您应该努力使所有JSP太简单而不会出错。

测试的方法如下：

```plaintext
变得谨慎并测试一切() {
    while 重复编写相同的内容 {
        变得更加积极();
        编写更少的测试();
        为更有趣的情况编写测试();
        if (因为愚蠢的缺陷而受伤) {
            感到愚蠢();
            变得谨慎并测试一切();
        }
    }
}
```

如您所见，循环永远不会终止。

4. **我应该多频繁运行我的测试？**

尽可能经常运行所有单元测试，最好在每次更改代码时都运行。确保所有单元测试始终达到100%的覆盖率。频繁的测试使您确信您的更改不会破坏任何内容，通常减轻了在黑暗中进行编程的压力。

对于较大的系统，您可以只运行与您正在处理的代码相关的特定测试套件。

每天（或每夜）至少运行一次所有的验收测试、集成测试、压力测试和单元测试。

如果您正在使用Eclipse，请务必查看David Saff的持续测试插件。

5. **当报告一个缺陷时我该怎么做？**

测试驱动开发通常会降低软件的缺陷密度。但是，我们都会犯错误，所以有时候缺陷会被漏掉。当发生这种情况时，请编写一个会暴露缺陷的失败测试。当测试通过时，您就知道缺陷被修复了！

不要忘记将其视为一个学习机会。也许通过更积极地测试一切可能会出错的内容，可以预防缺陷的发生。

6. **为什么不直接使用System.out.println()？**

在代码中插入调试语句是一种低技术的方法来调试代码。通常需要手动扫描每次运行程序时的输出，以确保代码按预期工作。

从长远来看，通过自动化的JUnit测试来编码预期结果通常需要更少的时间，并且其价值随时间保持不变。如果很难编写一个断言预期结果的测试，那么这些测试可能在告诉您较短和更内聚的方法将会改进您的设计。

7. **为什么不直接使用调试器？**

调试器通常用于逐步执行代码并检查沿途的变量是否包含预期的值。但是，在调试器中逐步执行程序是一个手动的过程，需要进行繁琐的视觉检查。本质上，调试会话只是一个手动检查预期与实际结果的过程。此外，每次程序发生变化，我们都必须手动在调试器中回溯程序，以确保没有出现问题。

通过自动化的JUnit测试来编码预期结果通常需要更少的时间，并且其价值随时间保持不变。如果很难编写一个测试来断言预期值，那么这些测试可能在告诉您较短和更内聚的方法将会改进您的设计。

### 杂项

1. **如何将JUnit与我的集成开发环境（IDE）集成？**

JUnit官网维护了一份IDE集成说明的列表。

2. **在测试失败时如何启动调试器？**

在调试器下启动TestRunner，并配置调试器以捕获junit.framework.AssertionFailedError异常。

如何配置取决于您喜欢使用的调试器。大多数Java调试器都提供了在引发特定异常时停止程序的支持。

请注意，这只会在发生预期失败时启动调试器。

3. **我在哪里可以找到类似于JUnit的其他语言的单元测试框架？**

XProgramming.com维护了一份所有可用的xUnit测试框架的完整列表。
