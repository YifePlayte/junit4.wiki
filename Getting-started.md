这个小例子展示了如何编写一个单元测试。您需要安装JDK和一个文本编辑器。（通常建议使用构建工具来构建您的软件并运行测试。）

## 准备工作

创建一个名为`junit-example`的新文件夹，并从JUnit的[发布页面](https://github.com/junit-team/junit4/releases)下载当前的`junit-4.XX.jar`和[Hamcrest](http://search.maven.org/remotecontent?filepath=org/hamcrest/hamcrest-core/1.3/hamcrest-core-1.3.jar)到此文件夹中。切换到`junit-example`文件夹。所有的文件都将在此文件夹中创建，所有的命令也将在此处执行。

## 创建待测试的类

创建一个名为`Calculator.java`的新文件，并将以下代码复制到此文件中。

```java
public class Calculator {
  public int evaluate(String expression) {
    int sum = 0;
    for (String summand: expression.split("\\+"))
      sum += Integer.valueOf(summand);
    return sum;
  }
}
```

现在编译这个类：

```shell
javac Calculator.java
```

Java编译器会创建一个名为`Calculator.class`的文件。

## 创建测试

创建一个名为`CalculatorTest.java`的文件，并将以下代码复制到此文件中。

```java
import static org.junit.Assert.assertEquals;
import org.junit.Test;

public class CalculatorTest {
  @Test
  public void evaluatesExpression() {
    Calculator calculator = new Calculator();
    int sum = calculator.evaluate("1+2+3");
    assertEquals(6, sum);
  }
}
```

编译测试。在Linux或MacOS上：

```shell
javac -cp .:junit-4.XX.jar:hamcrest-core-1.3.jar CalculatorTest.java
```

在Windows上：

```shell
javac -cp .;junit-4.XX.jar;hamcrest-core-1.3.jar CalculatorTest.java
```

Java编译器会创建一个名为`CalculatorTest.class`的文件。

## 运行测试

从命令行运行测试。在Linux或MacOS上：

```shell
java -cp .:junit-4.XX.jar:hamcrest-core-1.3.jar org.junit.runner.JUnitCore CalculatorTest
```

在Windows上：

```shell
java -cp .;junit-4.XX.jar;hamcrest-core-1.3.jar org.junit.runner.JUnitCore CalculatorTest
```

输出结果是：

```plaintext
JUnit version 4.12
.
Time: 0,006

OK (1 test)
```

最后一行的单个`.`表示已经运行了一个测试，末尾的`OK`表示测试成功。

## 让测试失败

修改`Calculator.java`以引发一个失败的测试。将这行代码：

```java
sum += Integer.valueOf(summand);
```

替换为：

```java
sum -= Integer.valueOf(summand);
```

然后重新编译这个类：

```shell
javac Calculator.java
```

再次运行测试。在Linux或MacOS上：

```shell
java -cp .:junit-4.XX.jar:hamcrest-core-1.3.jar org.junit.runner.JUnitCore CalculatorTest
```

在Windows上：

```shell
java -cp .;junit-4.XX.jar;hamcrest-core-1.3.jar org.junit.runner.JUnitCore CalculatorTest
```

现在测试失败，输出结果是：

```plaintext
JUnit version 4.12
.E
Time: 0,007
There was 1 failure:
1) evaluatesExpression(CalculatorTest)
java.lang.AssertionError: expected:<6> but was:<-6>
  at org.junit.Assert.fail(Assert.java:88)
  ...
  
FAILURES!!!
Tests run: 1,  Failures: 1
```

JUnit告诉您哪个测试失败了（`evaluatesExpression(CalculatorTest)`）以及出了什么问题：

```plaintext
java.lang.AssertionError: expected:<6> but was:<-6>
```