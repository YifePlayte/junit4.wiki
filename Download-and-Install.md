要下载和安装JUnit，您目前有以下几种选择。

# 普通JAR包

下载以下JAR包并将它们添加到您的测试类路径中：

* [`junit.jar`](https://search.maven.org/search?q=g:junit%20AND%20a:junit)
* [`hamcrest-core.jar`](https://search.maven.org/artifact/org.hamcrest/hamcrest-core/1.3/jar)

# Maven

在`test`范围中添加对`junit:junit`的依赖。（注意：4.13是本页面最新编辑时的稳定版本。）

```xml
<dependency>
  <groupId>junit</groupId>
  <artifactId>junit</artifactId>
  <version>4.13</version>
  <scope>test</scope>
</dependency>
```

# Gradle

请参阅[[使用Gradle]]页面。