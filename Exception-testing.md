您可以使用以下多种方法在JUnit中验证代码是否按预期抛出异常：

### 使用 `assertThrows` 方法

在4.13版本中，已经在`Assert`类中添加了`assertThrows`方法。使用此方法，您可以断言给定的函数调用（例如，使用lambda表达式或方法引用指定）会导致抛出特定类型的异常。此外，它会返回被抛出的异常，以便进行进一步的断言（例如，验证消息和原因是否正确）。此外，您还可以在异常被抛出后对域对象的状态进行断言：

```java
import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertThrows;
import static org.junit.Assert.assertTrue;

import java.util.ArrayList;
import java.util.List;
import org.junit.Test;

@Test
public void testExceptionAndState() {
  List<Object> list = new ArrayList<>();

  IndexOutOfBoundsException thrown = assertThrows(
      IndexOutOfBoundsException.class,
      () -> list.add(1, new Object()));

  // 对被抛出的异常进行断言
  assertEquals("Index: 1, Size: 0", thrown.getMessage());
  // 在异常被抛出后对域对象的状态进行断言
  assertTrue(list.isEmpty());
}
```

### 使用 Try/Catch 习惯用法

如果您的项目尚未使用JUnit 4.13，或者您的代码库不支持lambda表达式，您可以使用在JUnit 3.x中流行的try/catch习惯用法：

```java
@Test
public void testExceptionMessage() {
  List<Object> list = new ArrayList<>();
    
  try {
    list.get(0);
    fail("预期会抛出 IndexOutOfBoundsException 异常");
  } catch (IndexOutOfBoundsException anIndexOutOfBoundsException) {
    assertThat(anIndexOutOfBoundsException.getMessage(), is("Index: 0, Size: 0"));
  }
}
```

请注意，`fail()`会抛出`AssertionError`，因此您不能使用上述习惯用法来验证方法调用是否应该抛出`AssertionError`。

### 通过在 `@Test` 注解中指定 `expected` 注解

`@Test` 注解有一个可选参数 "`expected`"，其值可以是`Throwable`的子类。如果我们想要验证`ArrayList`是否会抛出正确的异常，可以编写如下代码：

```java
@Test(expected = IndexOutOfBoundsException.class) 
public void empty() { 
  new ArrayList<Object>().get(0); 
}
```

`expected` 参数应谨慎使用。上面的测试如果在方法中的*任何*代码抛出`IndexOutOfBoundsException`都将通过。使用该方法也不能测试异常中的消息值，或者在异常被抛出后域对象的状态。

出于这些原因，建议使用前面的方法。

### ExpectedException 规则

另一种测试异常的方法是 `ExpectedException` 规则，但在JUnit 4.13中已经被弃用。该规则允许您不仅指示您期望的异常是什么，还可以指定您期望的异常消息：

```java    
@Rule
public ExpectedException thrown = ExpectedException.none();

@Test
public void shouldTestExceptionMessage() throws IndexOutOfBoundsException {
  List<Object> list = new ArrayList<Object>();
 
  thrown.expect(IndexOutOfBoundsException.class);
  thrown.expectMessage("Index: 0, Size: 0");
  list.get(0); // 执行永远不会超过此行
}
``` 

`expectMessage` 也允许您使用 Matchers，这在测试中更具灵活性。例如：

```java
thrown.expectMessage(CoreMatchers.containsString("Size: 0"));
```

此外，您可以使用 Matchers 检查异常，如果异常中有您希望验证的嵌入状态，则非常有用。例如：

```java
import static org.hamcrest.Matchers.hasProperty;
import static org.hamcrest.Matchers.is;
import static org.hamcrest.Matchers.startsWith;

import javax.ws.rs.NotFoundException;
import javax.ws.rs.core.Response;
import javax.ws.rs.core.Response.Status;

import org.junit.Rule;
import org.junit.Test;
import org.junit.rules.ExpectedException;

public class TestExy {
  @Rule
  public ExpectedException thrown = ExpectedException.none();

  @Test
  public void shouldThrow() {
    TestThing testThing = new TestThing();
    thrown.expect(NotFoundException.class);
    thrown.expectMessage(startsWith("some Message"));
    thrown.expect(hasProperty("response", hasProperty("status", is(404))));
    testThing.chuck();
  }

  private class TestThing {
    public void chuck() {
      Response response = Response.status(Status.NOT_FOUND).entity("Resource not found").build();
      throw new NotFoundException("some Message", response);
    }
  }
}

```
有关 `ExpectedException` 规则的扩展讨论，请参阅这篇 [博客文章](http://baddotrobot.com/blog/2012/03/27/expecting-exception-with-junit-rule/index.html)。

请注意，当测试调用抛出异常的方法时，方法下面的测试代码不会执行（因为被测试的方法正在抛出异常）。这可能会导致混淆，这也是为什么 `ExpectedException.none()` 已被弃用的原因之一。