测试装置（Test Fixture）是一组对象的固定状态，作为运行测试的基准。测试装置的目的是确保在运行测试时存在一个已知的和固定的环境，以便结果是可重复的。测试装置的示例包括：
- 准备输入数据和设置/创建伪造或模拟对象
- 使用特定已知数据集加载数据库
- 复制特定已知文件集
创建测试装置将创建一组对象，这些对象被初始化为特定状态。

JUnit提供了注解，以便测试类可以在每个测试之前或之后运行装置，或者一次性装置，仅在类中的所有测试方法之前和之后运行一次。

有四个装置注解：两个用于类级装置，两个用于方法级装置。在类级别，您有`@BeforeClass`和`@AfterClass`，在方法（或测试）级别，您有`@Before`和`@After`。

关于测试装置的更深入解释，以及如何使用`Rules`来实现它们，可以在[这里](https://garygregory.wordpress.com/2011/09/25/understaning-junit-method-order-execution/)找到。

以下是一个使用示例：

```java
package test;

import java.io.Closeable;
import java.io.IOException;

import org.junit.After;
import org.junit.AfterClass;
import org.junit.Before;
import org.junit.BeforeClass;
import org.junit.Test;

public class TestFixturesExample {
  static class ExpensiveManagedResource implements Closeable {
    @Override
    public void close() throws IOException {}
  }

  static class ManagedResource implements Closeable {
    @Override
    public void close() throws IOException {}
  }

  @BeforeClass
  public static void setUpClass() {
    System.out.println("@BeforeClass setUpClass");
    myExpensiveManagedResource = new ExpensiveManagedResource();
  }

  @AfterClass
  public static void tearDownClass() throws IOException {
    System.out.println("@AfterClass tearDownClass");
    myExpensiveManagedResource.close();
    myExpensiveManagedResource = null;
  }

  private ManagedResource myManagedResource;
  private static ExpensiveManagedResource myExpensiveManagedResource;

  private void println(String string) {
    System.out.println(string);
  }

  @Before
  public void setUp() {
    this.println("@Before setUp");
    this.myManagedResource = new ManagedResource();
  }

  @After
  public void tearDown() throws IOException {
    this.println("@After tearDown");
    this.myManagedResource.close();
    this.myManagedResource = null;
  }

  @Test
  public void test1() {
    this.println("@Test test1()");
  }

  @Test
  public void test2() {
    this.println("@Test test2()");
  }
}
```

上述代码的输出类似于以下内容：

```text
@BeforeClass setUpClass
@Before setUp
@Test test2()
@After tearDown
@Before setUp
@Test test1()
@After tearDown
@AfterClass tearDownClass
```