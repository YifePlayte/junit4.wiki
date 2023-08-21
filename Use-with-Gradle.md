# Gradle 依赖配置

请确保以下内容包含在您的 build.gradle 文件中：

```gradle
plugins {
    java
}

dependencies {
    testImplementation('junit:junit:4.13')
}
```

# 执行测试

有关配置信息，请参阅[Gradle Java 测试](http://www.gradle.org/docs/current/userguide/java_plugin.html#sec:java_test)。简而言之：

    ./gradlew test

# 使用 Hamcrest

## JUnit 4.11 及更高版本

为了使用特定版本的 Hamcrest，不需要额外的步骤。过去有两个 JUnit 的 Maven 构件：`junit:junit` 和 `junit:junit-dep`，后者不包括捆绑的 `org.hamcrest:hamcrest-core` 副本，而是声明了对 Hamcrest 的传递性依赖。为了更像 Maven，从 4.11 版本开始，只有 `junit:junit` 构件，它使用对 `hamcrest-core` 的传递性依赖。

## JUnit 4.10 及更早版本

而不是使用 `junit:junit` 作为测试依赖，您应该使用 `junit:junit-dep`，并在之前指定特定的 Hamcrest 库依赖。例如：

```groovy
dependencies {
  testCompile group: 'org.hamcrest', name: 'hamcrest-core', version: '1.3'
  testCompile group: 'junit', name: 'junit-dep', version: '4.10'
  testCompile group: 'org.hamcrest', name: 'hamcrest-library', version: '1.3'
  testCompile group: 'org.mockito', name: 'mockito-core', version: '1.9.+'
}
```