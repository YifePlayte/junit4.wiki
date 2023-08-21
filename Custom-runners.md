## 第三方运行器 ##

一些常用的用于 `@RunWith` 的第三方运行器实现包括：

- Spring Framework
  - [Spring TestContext Framework](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/testing.html#testcontext-framework) 参考手册
  - [SpringJUnit4ClassRunner](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/test/context/junit4/SpringJUnit4ClassRunner.html) Javadoc API
- Mockito
  - [MockitoJUnitRunner](http://javadoc.io/page/org.mockito/mockito-core/latest/org/mockito/junit/MockitoJUnitRunner.html)
- JMockit  
  - http://jmockit.org/api1x/mockit/integration/junit4/JMockit.html
- 并发 / 测试辅助工具
  - [Parallel Test Runner](https://github.com/diva-e/parallel-test-runner)
  - [ConcurrentTestRunner](http://tempusfugitlibrary.org/apidocs/com/google/code/tempusfugit/concurrency/ConcurrentTestRunner.html)（以 [并行方式运行](http://tempusfugitlibrary.org/documentation/junit/parallel/)）
  - [JUnit Toolbox](https://code.google.com/p/junit-toolbox/)（以并行方式运行测试；还支持 Suite 和 Categories 与 Patterns，异步）
  - [IntermittentTestRunner](http://tempusfugitlibrary.org/apidocs/com/google/code/tempusfugit/concurrency/IntermittentTestRunner.html)（[重复运行以暴露间歇性故障](http://tempusfugitlibrary.org/documentation/junit/intermittent/)）
- [Hierarchical Context Runner](https://github.com/bechte/junit-hierarchicalcontextrunner/wiki) – 支持 JUnit 中的上下文层次结构的运行器实现。
- 参数化和数据驱动测试
  - [junit-dataprovider](https://github.com/TNG/junit-dataprovider/wiki) – 一个类似于 [TestNG](http://testng.org/doc/index.html) 的 dataprovider（参见 [这里](http://testng.org/doc/documentation-main.html#parameters-dataproviders)）运行器，适用于 [JUnit](https://github.com/junit-team/junit4)。
  - [JUnitParams](https://github.com/Pragmatists/JUnitParams) - JUnit 的 `Parameterized` 运行器的替代方案，支持每个方法的测试数据
  - [ParameterizedSuite](https://github.com/PeterWippermann/parameterized-suite) - 允许为测试套件定义参数。
  - [TestParameterInjector](https://github.com/google/TestParameterInjector) - 由 Google 开发的一个简单但功能强大的参数化测试运行器
- [HookInstallingRunner](https://github.com/Nordstrom/JUnit-Foundation/blob/master/src/main/java/com/nordstrom/automation/junit/HookInstallingRunner.java) - 此 JUnit 测试运行器实现了四个重要特性：
  - 用于测试和配置方法的调用钩子
  - 测试方法超时管理
  - 自动重试失败的测试
  - 安装关机钩子
- BDD 测试 - 这些集成了流行的 BDD/ATDD 方法
  - [Cucumber Runner](https://github.com/cucumber/cucumber-jvm/blob/master/junit/src/main/java/cucumber/api/junit/Cucumber.java) - Cucumber JVM 与 JUnit 集成，基于 Gherkin 规范，以 feature 文件编写
  - JBehave - [JBehave JUnit runner](https://github.com/codecentric/jbehave-junit-runner) - 基于 Gherkin 规范的框架
  - FitNesse - [FitNesse Runner](http://fitnesse.org/FitNesse.UserGuide.WritingAcceptanceTests.RunningFromJunit)
  - [ConcordionRunner](https://github.com/concordion/concordion/blob/master/src/main/java/org/concordion/integration/junit4/ConcordionRunner.java) - 基于 Gherkin 规范的 Concordion BDD 框架
  - [Spectrum](https://github.com/greghaskins/spectrum) - 支持 Jasmine/Mocha/Gherkin 语法的 Specs（需要 Java 8）
  - [Oleaster](https://github.com/mscharhag/oleaster) - 支持 Jasmine/Mocha 语法的 Specs
  - [Ginkgo4jRunner](https://github.com/paulcwarren/ginkgo4j) - 支持 Jasmine/Mocha 语法的 Specs
  - Cola 测试 - 实际上是测试的预编译器 - [Cola 文档](http://bmsantos.github.io/cola-maven-plugin/)
- [JICUnit](https://github.com/Lucas3oo/jicunit) - 在 JEE 容器中运行的 JUnit 运行器，用于类似于 JUnitEE 和 Jakarta Cactus 的容器内测试，但后两者都不再开发。
- [JUnit Browser Runner](https://github.com/dukescript/junit-browser-runner) - 一个 JUnit 运行器，在浏览器中使用 [bck2brwsr](http://wiki.apidesign.org/wiki/Bck2Brwsr) 执行测试。