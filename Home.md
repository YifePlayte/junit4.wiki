欢迎来到 JUnit Wiki！
* [[Download and Install]]
* [[Getting Started]]
* Release Notes
  * [4.13](https://github.com/junit-team/junit4/blob/HEAD/doc/ReleaseNotes4.13.md)
  * [4.12](https://github.com/junit-team/junit4/blob/HEAD/doc/ReleaseNotes4.12.md)
  * [4.11](https://github.com/junit-team/junit4/blob/HEAD/doc/ReleaseNotes4.11.md)
  * [4.10](https://github.com/junit-team/junit4/blob/HEAD/doc/ReleaseNotes4.10.md)
  * [4.9.1](https://github.com/junit-team/junit4/blob/HEAD/doc/ReleaseNotes4.9.1.md)
  * [4.9](https://github.com/junit-team/junit4/blob/HEAD/doc/ReleaseNotes4.9.md)
* [[Maintainer Documentation]]
* [[Deprecation Policy]]
* [[I want to help!]]
* [Latest JUnit Questions on StackOverflow](https://stackoverflow.com/questions/tagged/junit)
* [Latest JUnit API JavaDocs](http://junit.org/javadoc/latest/)

## JUnit 使用和惯例
* [[Assertions]] - 您的单元测试基础
* [[Test Runners]] - 如何执行测试
* [[Aggregating tests in Suites]] - 如何将多个相关测试合并为测试套件
* [[Test Execution Order]] - 指定运行单元测试的顺序
* [[Exception Testing]] - 如何在单元测试中指定预期异常
* [[Matchers and assertThat]] - 如何使用 Hamcrest 匹配器和更具描述性的断言
* [[Ignoring Tests]] - 如何禁用测试方法或类
* [[Timeout for Tests]] - 如何指定测试的最长执行时间
* [[Parameterized Tests]] - 编写可多次使用不同参数值执行的测试
* [[Assumptions with Assume]] - 类似于断言，但不会导致测试失败
* [[Rules]] - 停止扩展抽象测试类，开始编写测试规则
* [[Theories]] - 使用随机生成的数据编写更类似科学实验的测试
* [[Test Fixtures]] - 在每个方法和每个类上指定设置和清理方法
* [[Categories]] - 将测试分组以便更轻松地进行测试过滤
* [[Use with Maven]] - 如何在 Maven 构建中使用 JUnit
* [[Use with Gradle]] - 如何在 Gradle 构建中使用 JUnit
* [[Multithreaded code and Concurrency]] - 测试并发代码背后的基本思想
* [[Java contract test helpers]]
* [[Continuous Testing]]

## 第三方扩展
* [[Custom Runners]]
* [github.com/trajano/commons-testing 用于 UtilityClassTestUtil 的工具](https://github.com/trajano/commons-testing) 根据 #646
* [System Rules](http://stefanbirkner.github.io/system-rules) – 用于测试使用 java.lang.System 的代码的一系列 JUnit 规则。
* [JUnit Toolbox](https://github.com/michaeltamm/junit-toolbox) – 提供用于并行测试的运行器，一个 `PoolingWait` 类以简化异步测试，以及一个 `WildcardPatternSuite`，允许您在创建套件类时使用通配符模式而不是显式列出所有类。
* [junit-dataprovider](https://github.com/TNG/junit-dataprovider) – 用于 JUnit 的类似 TestNG 的 dataprovider（参见[此处](http://testng.org/doc/documentation-main.html#parameters-dataproviders)）运行器。
* [junit-quickcheck](https://github.com/pholser/junit-quickcheck) – QuickCheck 风格的参数供应商，适用于 JUnit 理论。使用 [junit.contrib 版本的理论机制](https://github.com/junit-team/junit.contrib/tree/master/theories)，该版本尊重理论参数上的泛型。
* [JGiven](http://jgiven.org) - 面向 JUnit 的行为驱动开发（BDD）。