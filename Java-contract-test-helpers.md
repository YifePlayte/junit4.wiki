您重写或实现的某些代码应该遵循 Java SDK 中规定的合同。其中一些示例包括：
- equals 方法：http://docs.oracle.com/javase/8/docs/api/java/lang/Object.html#equals(java.lang.Object)
- hashcode 方法：http://docs.oracle.com/javase/8/docs/api/java/lang/Object.html#hashCode()
- Comparable 接口：http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html
- Serializable 接口：http://docs.oracle.com/javase/8/docs/api/java/io/Serializable.html

一个名为 junit-addons 的项目在 SourceForge 上提供了测试超类，用于测试对象是否遵循这些 Java 合同
- http://junit-addons.sourceforge.net/junitx/extensions/package-frame.html

尽管这些测试辅助类可以正常使用，但它们是为早期版本的 Java 设计的，适用于 JUnit 3.x，并且可能对习惯于 JUnit 4.x 注解风格的开发人员产生困惑。

项目 [Equals Verifier](https://github.com/jqno/equalsverifier) 提供了对 `equals` 和 `hashCode` 的测试支持。