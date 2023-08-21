# assertThat

Joe Walnes 在当时的 JMock 1 的基础上构建了一种新的断言机制。这个方法叫做 `assertThat`，语法如下：

```java
assertThat(x, is(3));
assertThat(x, is(not(4)));
assertThat(responseString, either(containsString("color")).or(containsString("colour")));
assertThat(myList, hasItem("3"));
```

更一般地说：

```java
assertThat([value], [matcher statement]);
```

这种断言语法的优点包括：

更易读和易输入：这种语法允许您按照主语、谓词、宾语的方式思考（断言 "x 是 3"），而不是使用 `assertEquals`，后者使用谓词、宾语、主语的方式（断言 "x 等于 3"）

组合：任何匹配器语句 s 都可以被否定（`not(s)`），组合（`either(s).or(t)`），映射到集合（`each(s)`），或在自定义组合中使用（`afterFiveSeconds(s)`）

可读性强的失败消息。比较：

```java
assertTrue(responseString.contains("color") || responseString.contains("colour"));
// ==> 失败消息: 
// java.lang.AssertionError:

assertThat(responseString, anyOf(containsString("color"), containsString("colour")));
// ==> 失败消息:
// java.lang.AssertionError: 
// 期望值: (包含 "color" 的字符串 或 包含 "colour" 的字符串)
//      实际值: "Please choose a font"
```

自定义匹配器。通过自己实现 Matcher 接口，您可以为自己的自定义断言获得上述所有优点。

有关这些观点的更详细描述，请参阅 Joe Walnes 的原始帖子。

我们决定将此 API 直接包含在 JUnit 中。这是一种可扩展和可读性强的语法，它还支持新功能，如假设（assumptions）和理论（theories）。

一些注意事项：

旧的断言方法永远不会消失。开发人员可以继续使用旧的 assertEquals、assertTrue 等方法。
`assertThat` 语句的第二个参数是一个 Matcher。我们通过静态导入方式包含所需的 Matchers，如下所示：

```java
import static org.hamcrest.CoreMatchers.is;
```

或者：

```java
import static org.hamcrest.CoreMatchers.*;
```

手动导入 Matcher 方法可能会很繁琐。Eclipse 3.3 支持定义“喜爱的”类，以导入静态方法，这会让操作更加便捷（在首选项对话框中搜索“Favorites”）。我们预计未来所有 Java IDE 都会提供对静态导入的支持。

为了兼容各种可能的匹配器，我们决定将 Hamcrest 项目的 `hamcrest-core` 类包含在内。这是第一次在 JUnit 中包含第三方类。

JUnit 当前附带了一些匹配器，定义在 `org.hamcrest.CoreMatchers` 和 `org.junit.matchers.JUnitMatchers` 中。

要使用更多的匹配器，请考虑下载完整的 hamcrest 包：
* Hamcrest 页面 http://code.google.com/p/hamcrest/wiki/Tutorial
* Hamcrest Java 在 GitHub 上: https://github.com/hamcrest/JavaHamcrest

JUnit 特别支持比较字符串和数组值，提供有关它们如何不同的具体信息。尽管还不支持使用 `assertThat` 语法，但我们希望在将来的版本中将这两种断言方法更加紧密地结合起来。

# JUnit Matchers
JUnit 包含可用于 `assertThat` 方法的有用匹配器，但它们当前尚未包含在 hamcrest 的基本 CoreMatchers 类中。
- Javadoc JUnitMatchers [http://junit.org/junit4/javadoc/latest/org/junit/matchers/JUnitMatchers.html](http://junit.org/junit4/javadoc/latest/org/junit/matchers/JUnitMatchers.html)

# Hamcrest CoreMatchers
JUnit 分发中包含有用的 Hamcrest CoreMatchers
- JavaDoc Hamcrest CoreMatchers [http://junit.org/junit4/javadoc/latest/org/hamcrest/CoreMatchers.html](http://junit.org/junit4/javadoc/latest/org/hamcrest/CoreMatchers.html)

# 第三方 Matchers
其他可能的 Matchers 包括
- [Excel 表格匹配器](https://github.com/tobyweston/simple-excel)
- [JSON 匹配器](https://github.com/hertzsprung/hamcrest-json)
- [XML/XPath 匹配器](https://github.com/davidehringer/xml-matchers)