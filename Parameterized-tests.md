自定义运行器 `Parameterized` 实现了参数化测试。当运行一个参数化测试类时，会为测试方法和测试数据元素的笛卡尔积创建实例。

例如，要测试一个斐波那契函数，可以这样写：
```java
import static org.junit.Assert.assertEquals;

import java.util.Arrays;
import java.util.Collection;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.junit.runners.Parameterized;
import org.junit.runners.Parameterized.Parameters;

@RunWith(Parameterized.class)
public class FibonacciTest {
    @Parameters
    public static Collection<Object[]> data() {
        return Arrays.asList(new Object[][] {     
                 { 0, 0 }, { 1, 1 }, { 2, 1 }, { 3, 2 }, { 4, 3 }, { 5, 5 }, { 6, 8 }  
           });
    }

    private int fInput;

    private int fExpected;

    public FibonacciTest(int input, int expected) {
        this.fInput = input;
        this.fExpected = expected;
    }

    @Test
    public void test() {
        assertEquals(fExpected, Fibonacci.compute(fInput));
    }
}
```

```java
public class Fibonacci {
    public static int compute(int n) {
    	int result = 0;
    	
        if (n <= 1) { 
        	result = n; 
        } else { 
        	result = compute(n - 1) + compute(n - 2); 
        }
        
        return result;
    }
}
```

每个 FibonacciTest 的实例将使用两个参数构造函数和 `@Parameters` 方法中的数据值创建。

## 使用 @Parameter 进行字段注入，而不是构造函数

还可以使用 `@Parameter` 注解，将数据值直接注入字段中，而无需使用构造函数，示例如下：

```java
import static org.junit.Assert.assertEquals;

import java.util.Arrays;
import java.util.Collection;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.junit.runners.Parameterized;
import org.junit.runners.Parameterized.Parameter;
import org.junit.runners.Parameterized.Parameters;

@RunWith(Parameterized.class)
public class FibonacciTest {
    @Parameters
    public static Collection<Object[]> data() {
        return Arrays.asList(new Object[][] {
                 { 0, 0 }, { 1, 1 }, { 2, 1 }, { 3, 2 }, { 4, 3 }, { 5, 5 }, { 6, 8 }  
           });
    }

    @Parameter // 第一个数据值（0）是默认值
    public /* NOT private */ int fInput;

    @Parameter(1)
    public /* NOT private */ int fExpected;

    @Test
    public void test() {
        assertEquals(fExpected, Fibonacci.compute(fInput));
    }
}

public class Fibonacci {
    ...
}
```

目前，这仅适用于公共字段（参见 https://github.com/junit-team/junit4/pull/737）。

## 单一参数的测试

（从 4.12-beta-3 版本开始）

如果您的测试只需要一个参数，您无需将其包装在数组中。您可以提供 Iterable 或对象数组。

```java
@Parameters
public static Iterable<? extends Object> data() {
    return Arrays.asList("first test", "second test");
}
```

或者

```java
@Parameters
public static Object[] data() {
    return new Object[] { "first test", "second test" };
}
```

## 标识单独的测试用例

为了方便地在参数化测试中标识出单独的测试用例，您可以使用 `@Parameters` 注解提供一个名称。这个名称可以包含在运行时替换的占位符：

- `{index}`: 当前参数索引
- `{0}, {1}, …`: 第一个、第二个等参数值。注意：单引号 `'` 需要转义为两个单引号 `''`。

## 示例
```java
import static org.junit.Assert.assertEquals;

import java.util.Arrays;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.junit.runners.Parameterized;
import org.junit.runners.Parameterized.Parameters;

@RunWith(Parameterized.class)
public class FibonacciTest {

    @Parameters(name = "{index}: fib({0})={1}")
    public static Iterable<Object[]> data() {
        return Arrays.asList(new Object[][] { 
                 { 0, 0 }, { 1, 1 }, { 2, 1 }, { 3, 2 }, { 4, 3 }, { 5, 5 }, { 6, 8 }
           });
    }

    private int input;
    private int expected;

    public FibonacciTest(int input, int expected) {
        this.input = input;
        this.expected = expected;
    }

    @Test
    public void test() {
        assertEquals(expected, Fibonacci.compute(input));
    }
}

public class Fibonacci {
    ...
}
```

在上面的示例中，Parameterized 运行器会创建像 [3: fib(3)=2] 这样的名称。如果不指定名称，将默认使用当前参数索引。

## IDE Bug（Eclipse）
如果使用 `name` 注解参数，并且其中一个输入包含圆括号，例如 `@Parameters(name = "test({index})")`，那么在 4.4 版本（Luna）之前的 Eclipse 版本中，名称会被截断。参见 https://bugs.eclipse.org/bugs/show_bug.cgi?id=102512。

在 Mars M4 版本之前，Eclipse 无法运行单独的测试子树，比如 Parameterized 运行器创建的子树。
参见 http://blog.moritz.eysholdt.de/2014/11/new-eclipse-junit-feature-run-subtrees.html 和 https://bugs.eclipse.org/bugs/show_bug.cgi?id=443498。

## 另请参阅
* 作为参数化测试的替代方案，您还可以使用插件 [JUnitParams](https://github.com/Pragmatists/JUnitParams)
* 如果想要在测试套件的 `Suite` 中为测试定义参数，可以使用 [ParameterizedSuite](https://github.com/PeterWippermann/parameterized-suite) 中可用的 `ParameterizedSuite` 运行器。