这个小例子展示了如何使用[Ant](http://ant.apache.org/)编写和运行单元测试。您需要安装Ant和一个文本编辑器。

## 准备工作

创建一个名为`junit-example`的新文件夹，以及一个子文件夹`lib`。将当前的[JUnit](https://github.com/junit-team/junit4/releases/download/r4.12/junit-4.12.jar)和[Hamcrest](http://search.maven.org/remotecontent?filepath=org/hamcrest/hamcrest-core/1.3/hamcrest-core-1.3.jar)下载到`lib`子文件夹中。

## 构建文件

在`junit-example`文件夹中创建构建文件`build.xml`。

```xml
<project name="junit-example">
  <property name="main.build.dir" value="build/main"/>
  <property name="main.src.dir" value="src/main/java"/>
  <property name="test.build.dir" value="build/test"/>
  <property name="test.src.dir" value="src/test/java"/>

  <path id="classpath.test">
    <pathelement location="lib/junit-4.12.jar"/>
    <pathelement location="lib/hamcrest-core-1.3.jar"/>
    <pathelement location="${main.build.dir}"/>
  </path>

  <target name="compile">
    <mkdir dir="${main.build.dir}"/>
    <javac srcdir="${main.src.dir}" destdir="${main.build.dir}" includeantruntime="false"/>
  </target>

  <target name="test-compile" depends="compile">
    <mkdir dir="${test.build.dir}"/>
    <javac srcdir="${test.src.dir}" destdir="${test.build.dir}" includeantruntime="false">
        <classpath refid="classpath.test"/>
    </javac>
  </target>

  <target name="test" depends="test-compile">
    <junit printsummary="on" haltonfailure="yes" fork="true">
        <classpath>
          <path refid="classpath.test"/>
          <pathelement location="${test.build.dir}"/>
        </classpath>
        <formatter type="brief" usefile="false" />
        <batchtest>
            <fileset dir="${test.src.dir}" includes="**/*Test.java" />
        </batchtest>
    </junit>
  </target>
</project>
```

## 创建待测试的类

在`junit-example`文件夹下创建一个子文件夹`src/main/java`，在其中创建一个名为`Calculator.java`的新文件。将以下代码复制到此文件中。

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

## 创建测试

在`junit-example`文件夹下创建一个子文件夹`src/test/java`，在其中创建一个名为`CalculatorTest.java`的新文件。将以下代码复制到此文件中。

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

## 运行测试

从命令行运行测试。

```shell
ant test
```

输出结果是：

```plaintext
Buildfile: /home/kent/junit-example/build.xml

compile:
    [mkdir] Created dir: /home/kent/junit-example/build/main
    [javac] Compiling 1 source file to /home/kent/junit-example/build/main

test-compile:
    [mkdir] Created dir: /home/kent/junit-example/build/test
    [javac] Compiling 1 source file to /home/kent/junit-example/build/test

test:
    [junit] Running CalculatorTest
    [junit] Testsuite: CalculatorTest
    [junit] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0,014 sec
    [junit] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0,014 sec
    [junit] 

BUILD SUCCESSFUL
Total time: 0 seconds
```

倒数第二行告诉您测试成功。

## 让测试失败

修改`Calculator.java`以引发一个失败的测试。将这行代码：

```java
sum += Integer.valueOf(summand);
```

替换为：

```java
sum -= Integer.valueOf(summand);
```

然后再次运行测试。

```shell
ant test
```

现在测试失败，输出结果的最后几行是：

```plaintext
[junit] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0,017 sec
[junit] 
[junit] Testcase: evaluatesExpression(CalculatorTest):	FAILED
[junit] expected:<6> but was:<-6>
[junit] junit.framework.AssertionFailedError: expected:<6> but was:<-6>
[junit] 	at CalculatorTest.evaluatesExpression(Unknown Source)
[junit] 
[junit] 

BUILD FAILED
/home/kent/junit-example/build.xml:26: Test CalculatorTest failed
```

JUnit告诉您哪个测试失败了（`CalculatorTest.evaluatesExpression`）以及出了什么问题：

```plaintext
expected:<6> but was:<-6>
```