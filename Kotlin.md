## 什么是Kotlin

Kotlin是一种在Java虚拟机上执行的静态类型编程语言，它也可以被编译成为JavaScript源代码。

它主要是由俄罗斯圣彼得堡的JetBrains开发团队所发展出来的编程语言，其名称来自于圣彼得堡附近的科特林岛。

Kotlin v1.0版本于2016年2月15日发布。

在2107年Google I/O大会，Google正式宣布Kotlin成为Android官方支持开发语言。

在2019年Google I/O 大会上，Google宣布今后将优先采用Kotlin进行Android开发。

> Kotlin官网：https://kotlinlang.org/  
中文站：https://www.kotlincn.net/


## 为什么要用Kotlin
https://developer.android.com/kotlin/first?hl=zh-cn

1. 现代语言，写法更简洁，减少开发、维护成本；
> Java、C++等高级语言，需要大量代码来完成任务，会使编写简洁、优雅的代码变得更加困难，并且可能需要更多精力来维护大型代码库。
2. 更安全，彻底解决空指针问题；
> 根据谷歌应用市场数据，包含 Kotlin 代码的 Android 应用发生崩溃的可能性降低了 20%。
3. 可互操作；
> 和Java语言可互操作，基于JVM，能兼容现有Java库，并且可以在Kotlin代码中调用Java代码，或者在Java代码中调用Kotlin代码。
4. 谷歌官方使用Android开发语言
> 提供AndroidX Kotlin特有API（KTX、协程等）、支持Jetpack Compose(全新UI框架)、编译器插件支持(显著提升编译速度)

目前有超过 70 款 Google 应用都是使用 Kotlin 构建的。这包括 Google 地图、Google Home、Play、Google 云端硬盘和 Google 信息等应用。
其中一个成功案例来自 [Google Home 团队]，他们将新功能开发工作迁移到 Kotlin 后，代码库大小减少了 33%，NPE 崩溃次数减少了 30%。

## 如何使用Kotlin
https://book.kotlincn.net/

### Kotlin协程
https://book.kotlincn.net/text/coroutines-guide.html

什么是协程  

马尔文·康威于1958年发明了术语“coroutine”并用于构建汇编程序 ，关于协程的最初解说在1963年发表，明确了协程的概念“可以暂停和恢复执行”的函数。
从操作系统层面理解，协程本身不是线程，只是一个特殊的函数，它不能被操作系统感知到（操作系统只能感知到进程和内核级线程）。

协程切换  
首先要了解用户级线程和内核级线程的区别。
内核级线程是对cpu执行的时间分片，而用户级线程是对内核级线程在用户态的执行的时间分片。
Java从JDK1.3起，商用Java虚拟机的线程模型普遍都被替换为基于操作系统原生原生线程模型来实现，即采用1:1的线程模型。

协程的使用
* 计算型的操作，利用协程来回切换执行，没有任何意义，来回切换并保存状态 反倒会降低性能。
* IO型的操作，利用协程在IO等待时间就去切换执行其他任务，当IO操作结束后再自动回调，那么就会大大节省资源并提供性能，从而实现异步编程（不等待任务结束就可以去执行其他代码）。
协程不是什么银弹，要注意使用场景。
  

Kotlin协程  
其实就是一套由Kotlin官方提供的线程API，就像Java的Executor和Android的AsyncTask。
Kotlin的协程也对Thread相关的API做了一套封装（launch、withContext），让我们不用过多关心线程也可以方便地写出并发操作。
它可以用看起来同步的方式写出异步代码，既非阻塞式挂起。它改变了并发操作的难度，消除了地狱回调，对我们的开发工作带来质变。即使网络请求很复杂，用协程写出来依然是清晰的上下行代码结构。这些才是协程的优势所在。


