# 测试执行顺序

根据设计，JUnit不指定测试方法调用的执行顺序。最初，方法只是按照反射API返回的顺序调用的。然而，使用JVM的顺序是不明智的，因为Java平台不指定任何特定的顺序，实际上，JDK 7返回一个更或多或少是随机的顺序。当然，良好编写的测试代码不会假设任何顺序，但有些测试可能会做出这样的假设，而预测的失败总比在某些平台上发生随机失败要好。

从版本4.11开始，JUnit默认使用确定性但不可预测的顺序。以下几节描述了如何更改方法执行顺序。

## OrderWith注解

从版本4.13开始，可以通过[`@OrderWith`注解](https://junit.org/junit4/javadoc/latest/org/junit/runner/OrderWith.html)指定不同的方法执行顺序。请参见下面的示例。

`@OrderWith`的参数是一个`Ordering.Factory`实例。JUnit在`org.junit.tests.manipulation`中提供了`Ordering.Factory`的实现。用户可以创建自己的`Ordering.Factory`实例，以提供重新排序测试的`Ordering`实现。`Ordering.Factory`的实现应该有一个公共构造函数，它接受一个`Ordering.Context`（有关示例，请参见[Alphanumeric源代码](https://github.com/junit-team/junit4/blob/main/src/main/java/org/junit/runner/manipulation/Alphanumeric.java)）。

`Ordering`类提供了一些静态方法，简化了`Ordering`实例的创建（例如，`Ordering.shuffledBy(Random random)`将使用传入的`Random`实例重新排序测试）。`Request`类已更新为具有`orderWith(Ordering)`方法，该方法与旧的`sortWith(Comparator<Description> comparator)`方法相似。

`@OrderWith`注解适用于实现`Orderable`的任何运行器。`ParentRunner`抽象类已被重新设计以实现`Orderable`，因此JUnit提供的运行器支持`@OrderWith`，并且许多第三方运行器也将支持它。

### 示例
```java
import org.junit.Test;
import org.junit.runner.OrderWith;
import org.junit.runner.manipulation.Alphanumeric;

@OrderWith(Alphanumeric.class)
public class TestMethodOrder {

    @Test
    public void testA() {
        System.out.println("first");
    }
    @Test
    public void testB() {
        System.out.println("second");
    }
    @Test
    public void testC() {
        System.out.println("third");
    }
}
```
上述代码将按照名称的顺序执行测试方法，按升序排序。

## FixMethodOrder注解

从版本4.11开始，您可以通过在测试类上注释使用`@FixMethodOrder`，并指定可用的MethodSorters之一来更改测试执行顺序：

`@FixMethodOrder(MethodSorters.JVM)`: 保留测试方法按照JVM返回的顺序。此顺序可能因运行而异。

`@FixMethodOrder(MethodSorters.NAME_ASCENDING)`: 按方法名称对测试方法进行排序，按字典顺序排列。

如果不指定`@FixMethodOrder`或`@OrderWith`，默认排序等效于`@FixMethodOrder(MethodSorters.DEFAULT)`

### 示例
```java
import org.junit.FixMethodOrder;
import org.junit.Test;
import org.junit.runners.MethodSorters;

@FixMethodOrder(MethodSorters.NAME_ASCENDING)
public class TestMethodOrder {

    @Test
    public void testA() {
        System.out.println("first");
    }
    @Test
    public void testB() {
        System.out.println("second");
    }
    @Test
    public void testC() {
        System.out.println("third");
    }
}
```
上述代码将按照名称的顺序执行测试方法，按升序排序。