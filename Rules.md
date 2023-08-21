### 规则 ###

- 规则允许在测试类中的每个测试方法的行为非常灵活的添加或重新定义。测试人员可以重复使用或扩展下面提供的规则之一，或者编写自己的规则。

### 示例 ###

以下是使用TemporaryFolder和ExpectedException规则的测试示例：

```java
public class DigitalAssetManagerTest {
  @Rule
  public final TemporaryFolder tempFolder = new TemporaryFolder();

  @Rule
  public final ExpectedException exception = ExpectedException.none();

  @Test
  public void countsAssets() throws IOException {
    File icon = tempFolder.newFile("icon.png");
    File assets = tempFolder.newFolder("assets");
    createAssets(assets, 3);

    DigitalAssetManager dam = new DigitalAssetManager(icon, assets);
    assertEquals(3, dam.getAssetCount());
  }

  private void createAssets(File assets, int numberOfAssets) throws IOException {
    for (int index = 0; index < numberOfAssets; index++) {
      File asset = new File(assets, String.format("asset-%d.mpg", index));
      Assert.assertTrue("Asset couldn't be created.", asset.createNewFile());
    }
  }

  @Test
  public void throwsIllegalArgumentExceptionIfIconIsNull() {
    exception.expect(IllegalArgumentException.class);
    exception.expectMessage("Icon is null, not a file, or doesn't exist.");
    new DigitalAssetManager(null, null);
  }
}
```

# 在发行版中提供的基本规则 #

## TemporaryFolder规则

- TemporaryFolder规则允许创建在测试方法完成时（无论测试是否通过或失败）被删除的文件和文件夹。默认情况下，如果无法删除资源，不会抛出异常：

```java
public static class HasTempFolder {
  @Rule
  public final TemporaryFolder folder = new TemporaryFolder();

  @Test
  public void testUsingTempFolder() throws IOException {
    File createdFile = folder.newFile("myfile.txt");
    File createdFolder = folder.newFolder("subfolder");
    // ...
  }
} 
```

- `TemporaryFolder#newFolder(String... folderNames)` 递归地创建临时文件夹
- `TemporaryFolder#newFile()` 创建一个随机命名的新文件，`#newFolder()` 创建一个随机命名的新文件夹
- 从版本4.13开始，`TemporaryFolder`还可以选择严格验证已删除的资源，如果无法删除资源，则会使用`AssertionError`使测试失败。此功能只能通过使用`#builder()`方法来选择。默认情况下，严格验证是禁用的，这保持了向后兼容性。

```java
@Rule 
public TemporaryFolder folder = TemporaryFolder.builder().assureDeletion().build();
```

## ExternalResource规则

- ExternalResource是规则（如TemporaryFolder）的基类，可在测试之前（文件、套接字、服务器、数据库连接等）设置外部资源，并保证在测试结束后将其关闭：

```java
public static class UsesExternalResource {
  Server myServer = new Server();
  
  @Rule
  public final ExternalResource resource = new ExternalResource() {
    @Override
    protected void before() throws Throwable {
      myServer.connect();
    };
    
    @Override
    protected void after() {
      myServer.disconnect();
    };
  };
  
  @Test
  public void testFoo() {
    new Client().run(myServer);
  }
}
```

## ErrorCollector规则

- ErrorCollector规则允许在找到第一个问题后继续执行测试（例如，收集表中所有不正确的行，并一次报告所有问题）：

```java
public static class UsesErrorCollectorTwice {
  @Rule
  public final ErrorCollector collector = new ErrorCollector();
  
  @Test
  public void example() {
    collector.addError(new Throwable("first thing went wrong"));
    collector.addError(new Throwable("second thing went wrong"));
  }
}
```

## Verifier规则

- Verifier是Rule的基类，如ErrorCollector，可以将原本通过的测试方法转换为失败的测试，如果验证检查失败。

```java

public static class UsesVerifier {
  
  private static String sequence;
  
  @Rule
  public final Verifier collector = new Verifier() {
    @Override
    protected void verify() {
      sequence += "verify ";
    }
  };

  @Test
  public void example() {
    sequence += "test ";
  }
  
  @Test
  public void verifierRunsAfterTest() {
    sequence = "";
    assertThat(testResult(UsesVerifier.class), isSuccessful());
    assertEquals("test verify ", sequence);
  }

}
```

## TestWatchman/TestWatcher规则

- TestWatcher从版本4.9开始替代TestWatchman。它实现了TestRule，而不是MethodRule。
-- http://junit.org/javadoc/latest/org/junit/rules/TestWatcher.html
- TestWatchman在JUnit 4.7中引入，它使用MethodRule，现在已弃用。
-- http://junit.org/javadoc/latest/org/junit/rules/TestWatchman.html
- TestWatcher（和已弃用的TestWatchman）是用于获取测试操作信息的基类，而不修改测试操作。例如，此类将保留每个通过和失败的测试的日志：

```java
import static org.junit.Assert.fail; 
import org.junit.AssumptionViolatedException; 
import org.junit.Rule;
import org.junit.Test;
import org.junit.rules.TestRule;
import org.junit.rules.TestWatcher;
import org.junit.runner.Description;
import org.junit.runners.model.Statement;

public class WatchmanTest {
  private static String watchedLog;

  @Rule
  public final TestRule watchman = new TestWatcher() {
    @Override
    public Statement apply(Statement base, Description description) {
      return super.apply(base, description);
    }

    @Override
    protected void succeeded(Description description) {
      watchedLog += description.getDisplayName() + " " + "success!\n";
    }

    @Override
    protected void failed(Throwable e, Description description) {
      watchedLog += description.getDisplayName() + " " + e.getClass().getSimpleName() + "\n";
    }

    @Override
    protected void skipped(AssumptionViolatedException e, Description description) {
      watchedLog += description.getDisplayName() + " " + e.getClass().getSimpleName() + "\n";
    }

    @Override
    protected void starting(Description description) {
      super.starting(description);
    }

    @Override
    protected void finished(Description description) {
      super.finished(description);
    }
  };

  @Test
  public void fails() {
    fail();
  }

  @Test
  public void succeeds() {
  }
}
```

## TestName规则

- TestName规则使当前测试名称在测试方法内部可用：

```java
public class NameRuleTest {
  @Rule
  public final TestName name = new TestName();
  
  @Test
  public void testA() {
    assertEquals("testA", name.getMethodName());
  }
  
  @Test
  public void testB() {
    assertEquals("testB", name.getMethodName());
  }
}
```

## Timeout规则

- Timeout规则将相同的超时应用于类中的所有测试方法：

```java
public static class HasGlobalTimeout {
  public static String log;
  
  @Rule
  public final TestRule globalTimeout = Timeout.millis(20);
  
  @Test
  public void testInfiniteLoop1() {
    log += "ran1";
    for(;;) {}
  }
  
  @Test
  public void testInfiniteLoop2() {
    log += "ran2";
    for(;;) {}
  }
}
```

## ExpectedException规则

- ExpectedException规则允许在测试内部指定预期的异常类型和消息：
    
```java
public static class HasExpectedException {
  @Rule
  public final ExpectedException thrown = ExpectedException.none();

  @Test
  public void throwsNothing() {

  }

  @Test
  public void throwsNullPointerException() {
    thrown.expect(NullPointerException.class);
    throw new NullPointerException();
  }

  @Test
  public void throwsNullPointerExceptionWithMessage() {
    thrown.expect(NullPointerException.class);
    thrown.expectMessage("happened?");
    thrown.expectMessage(startsWith("What"));
    throw new NullPointerException("What happened?");
  }
}
```

## ClassRule ##

- `ClassRule`注解扩展了方法级别的规则的概念，添加了可以影响整个类的操作的静态字段。任何`ParentRunner`的子类，包括标准的`BlockJUnit4ClassRunner`和`Suite`类，都将支持`ClassRule`。

例如，以下是一个测试套件，它在所有测试类运行之前连接到服务器一次，并在它们完成后断开连接：

```java
@RunWith(Suite.class)
@SuiteClasses({A.class, B.class, C.class})
public class UsesExternalResource {
  public static final Server myServer = new Server();

  @ClassRule
  public static final ExternalResource resource = new ExternalResource() {
    @Override
    protected void before() throws Throwable {
      myServer.connect();
    };

    @Override
    protected void after() {
      myServer.disconnect();
    };
  };
}
```

## RuleChain ##

RuleChain规则允许对TestRules进行排序：

```java
public static class UseRuleChain {
    @Rule
    public final TestRule chain = RuleChain
                           .outerRule(new LoggingRule("outer rule"))
                           .around(new LoggingRule("middle rule"))
                           .around(new LoggingRule("inner rule"));

    @Test
    public void example() {
        assertTrue(true);
    }
}
```

将写入日志

```
starting outer rule
starting middle rule
starting inner rule
finished inner rule
finished middle rule
finished outer rule
```

# 自定义规则 #

大多数自定义规则可以实现为`ExternalResource`规则的扩展。但是，如果您需要有关所讨论的测试类或方法的更多信息，您将需要实现`TestRule`接口。

```java
import org.junit.rules.TestRule;
import org.junit.runner.Description;
import org.junit.runners.model.Statement;

public class IdentityRule implements TestRule {
  @Override
  public Statement apply(final Statement base, final Description description) {
    return base;
  }
}
```

当然，通过使用自定义构造函数，为测试添加方法并将提供的`Statement`包装在新的`Statement`中来实现`TestRule`的功能。例如，考虑以下为每个测试提供命名日志记录器的测试规则：

```java
package org.example.junit;

import java.util.logging.Logger;

import org.junit.rules.TestRule;
import org.junit.runner.Description;
import org.junit.runners.model.Statement;

public class TestLogger implements TestRule {
  private Logger logger;

  public Logger getLogger() {
    return this.logger;
  }

  @Override
  public Statement apply(final Statement base, final Description description) {
    return new Statement() {
      @Override
      public void evaluate() throws Throwable {
        logger = Logger.getLogger(description.getTestClass().getName() + '.' + description.getDisplayName());
        base.evaluate();
      }
    };
  }
}
```

然后，该规则可以像这样应用：

```java
import java.util.logging.Logger;

import org.example.junit.TestLogger;
import org.junit.Rule;
import org.junit.Test;

public class MyLoggerTest {

  @Rule
  public final TestLogger logger = new TestLogger();

  @Test
  public void checkOutMyLogger() {
    final Logger log = logger.getLogger();
    log.warn("Your test is showing!");
  }

}
```