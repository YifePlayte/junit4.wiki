# Maven 依赖配置

```xml
<dependency>
  <groupId>junit</groupId>
  <artifactId>junit</artifactId>
  <version>4.12</version>
  <scope>test</scope>
</dependency> 
```

## 执行测试

请参阅 [Maven Surefire 插件](http://maven.apache.org/plugins/maven-surefire-plugin/) 和 [Maven Failsafe 插件](http://maven.apache.org/surefire/maven-failsafe-plugin/)。

## 在 Maven 中使用 JUnit 和 Hamcrest

### 版本 4.11 及更高版本

在此之前，JUnit 有两个 Maven 构件：`junit:junit-dep` 和 `junit:junit`。从 Maven 的角度来看，只有前者是有意义的，因为它不包含 Hamcrest 类，而是声明了对 Hamcrest Maven 构件的依赖。后者包含了 Hamcrest 类，这非常不符合 Maven 的风格。

从 4.11 版本开始，您应该使用 `junit:junit`，它将替代原来的 `junit:junit-dep`。如果您仍然引用了 `junit:junit-dep`，Maven 将自动将您重定向到新的 `junit:junit`，并发出警告，提示您进行修复。

### 版本 4.10 及更早版本

在您的 `pom.xml` 文件中，声明使用 `junit-dep` 作为依赖项，并覆盖传递性依赖项到 `hamcrest-core`，这样您就可以使用 Hamcrest 的完整匹配库：

```xml
<dependency>
  <groupId>org.hamcrest</groupId>
  <artifactId>hamcrest-core</artifactId>
  <version>1.3</version>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>junit</groupId>
  <artifactId>junit-dep</artifactId>
  <version>4.10</version>
  <scope>test</scope>
</dependency>         
<dependency>
  <groupId>org.hamcrest</groupId>
  <artifactId>hamcrest-library</artifactId>
  <version>1.3</version>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>org.mockito</groupId>
  <artifactId>mockito-core</artifactId>
  <version>1.9.0</version>
  <scope>test</scope>
</dependency>
```

## 从 Surefire xml 输出中发现最慢的测试：

以下一行命令在[此处](http://stackoverflow.com/questions/5094410/how-to-list-the-slowest-junit-tests-in-a-multi-module-maven-build)有详细描述。

报告测试时间，最慢的测试排在前面：

```bash
$ grep -h "<testcase" `find . -iname "TEST-*.xml"` | sed 's/<testcase name="\(.*\)" classname="\(.*\)" time="\(.*\)".*/\3\t\2.\1/' | sort -rn | head
```