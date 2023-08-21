在多线程情况下，Java 代码很难进行线程安全性测试。

这篇文章（http://www.planetgeek.ch/2009/08/25/how-to-find-a-concurrency-bug-with-java/）描述了一种方法，用于暴露并发错误，其中引入了一个新的断言方法 `assertConcurrent`。

要使用这个方法，您需要传入一个包含多个 Runnable 的集合，这些 Runnable 代表您的 SUT（被测系统）上的排列、操作和断言测试。它们会同时在 `assertConcurrent` 方法中运行；触发多线程代码错误并因此导致某些断言失败的可能性大大增加：

文章中的 `assertConcurrent` 方法如下：
```java
public static void assertConcurrent(final String message, final List<? extends Runnable> runnables, final int maxTimeoutSeconds) throws InterruptedException {
    final int numThreads = runnables.size();
    final List<Throwable> exceptions = Collections.synchronizedList(new ArrayList<Throwable>());
    final ExecutorService threadPool = Executors.newFixedThreadPool(numThreads);
    try {
        final CountDownLatch allExecutorThreadsReady = new CountDownLatch(numThreads);
        final CountDownLatch afterInitBlocker = new CountDownLatch(1);
        final CountDownLatch allDone = new CountDownLatch(numThreads);
        for (final Runnable submittedTestRunnable : runnables) {
            threadPool.submit(new Runnable() {
                public void run() {
                    allExecutorThreadsReady.countDown();
                    try {
                        afterInitBlocker.await();
                        submittedTestRunnable.run();
                    } catch (final Throwable e) {
                        exceptions.add(e);
                    } finally {
                        allDone.countDown();
                    }
                }
            });
        }
        // wait until all threads are ready
        assertTrue("Timeout initializing threads! Perform long lasting initializations before passing runnables to assertConcurrent", allExecutorThreadsReady.await(runnables.size() * 10, TimeUnit.MILLISECONDS));
        // start all test runners
        afterInitBlocker.countDown();
        assertTrue(message +" timeout! More than" + maxTimeoutSeconds + "seconds", allDone.await(maxTimeoutSeconds, TimeUnit.SECONDS));
    } finally {
        threadPool.shutdownNow();
    }
    assertTrue(message + "failed with exception(s)" + exceptions, exceptions.isEmpty());
}
```

一个将此模式泛化为库的 JUnit 扩展是 [ConcurrentUnit](https://github.com/jhalterman/concurrentunit)。

另一篇文章提供了一些替代策略的概述，可能也会有所帮助：[http://tempusfugitlibrary.org/recipes/2012/05/20/testing-concurrent-code/](http://tempusfugitlibrary.org/recipes/2012/05/20/testing-concurrent-code/)。

### Java 并发书籍推荐

- Java 内存模型和线程规范 [JSR-133](http://jcp.org/en/jsr/detail?id=133)
- 线程和锁，[Java 虚拟机规范](http://docs.oracle.com/javase/specs/jvms/se5.0/html/Threads.doc.html)
- 书籍 [Java Concurrency in Practice](http://www.javaconcurrencyinpractice.com)，作者是 Brian Goetz ([Amazon UK](http://tinyurl.com/a98yue3)).
- [Double Checked Locking 文章](http://www.cs.umd.edu/~pugh/java/memoryModel/DoubleCheckedLocking.html)，作者是 Doug Lea
- [Doug Lea 的主页](http://g.oswego.edu)