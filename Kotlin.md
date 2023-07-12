## 什么是Kotlin

Kotlin是一种在Java虚拟机上执行的静态类型编程语言，它也可以被编译成为JavaScript源代码。

它主要是由俄罗斯圣彼得堡的JetBrains开发团队所发展出来的编程语言，其名称来自于圣彼得堡附近的科特林岛。

Kotlin v1.0版本于2016年2月15日发布。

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
