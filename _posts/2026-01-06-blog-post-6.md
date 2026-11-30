---
title: 'CppCon2025 笔记'
date: 2026-01-06
author: 李正刚
permalink: /posts/2026/01/blog-post-6/
tags:
  - C++
  - C++26
  - C++20
---


## Back_To_Basics_Code_Review

微软Edge浏览器开发人员讲述利用clang-tidy 静态检查项 可以在编译期 方便识别 代码中不规范。
**-Wswitch -Wswitch-enum -Wrange-loop-construct -Wpessimizing-move**
**-Wunused-variable -Wunused-parameter -Wunused-private-field -Wreorder-ctor -Wreturn-type**

## Back_To_Basics_Concepts

auto 搭配Concept在编译期 约定类型支持的操作
使用Concpet多复用标准库已经封装好的type_traits

## Back_To_Basics_Friendship

友元函数用法

## Cpp_Parallel_Programming_Models

对比 非结构式（thread mutex atomics，底层的语言特性）、任务并行式（async, std::execution中的sender，函数解构，用sender会好很多）、任务协作式（c++20协程，对异步IO有效）、数据并行式（execution::par等STL算法策略） 4种并行编程模型

## Back_to_the_Standard：From CUDA and Pragmas to GPU-Accelerated Parallel C++

GPU编程简介、cuda语法
C++17中引入的STL执行策略的**std::execution::par_unseq** 使用了GPU并行计算
使用执行策略也需要考虑数据竞争条件的规避：**std::atomic_ref** (C++20)

## Building_Secure_Cpp_Applications

C++安全漏洞应通过对**类型Type、边界bounds、初始化initialization和生命周期语言安全lifetime language safety**的已知规则进行更严格的执行来发现。
标准化 **span、string_view、concepts 和边界感知的ranges**。

## Concept-based Generic Programming

Bjarne Stroustrup 讲述：Concept设计原则、语义、使用指南、用于解决实际问题（以使用Concept消除窄化转换为例）、requires子句使用、泛型编程与面向对象编程区别

## Could_We_Handle_An_ABI_Break_Today

C++编译产物的ABI兼容问题（如：C++26编译产物想link到另一个C++23编译二进制文件）。
参考abseil，用**cpp版本宏（__cplusplus）**、**预定义特性宏**、**__has_include** 来在选择不同版本API，这样可以保证不同编译环境 共用一套头文件 是安全的。
其他方法：三方包管理器如vcpkg connan, 或者直接build from source

## Cache_Friendly_Cpp

遍历查找速度benchmark时，sorted std::vector为何总是比 unordered_set  set unsorted std::vector 快？原因：Cache友好。
CPU L1 L2 L3 Cache、CPU预取 Prefetch，设计数据应考虑：**可预测的内存访问模式+高度的locality。**
多线程的false sharing规避：1）单个线程访问的（共享的、涉及数据竞争的）数据对齐到cacheline；2）单个线程访问（不共享的、不涉及数据竞争的）局部变量
总结：**线性顺序访问数据，减少数据大小（尤其优化Padding bits）。避免长分支，避免间接跳转，减少热点代码（频繁执行的代码）size。**

## Dynamic_Asynchronous_Tasking_with_Dependencies

taskflow库作者讲述：基于任务并行Task-Parallel Programming思想的一种Taskflow并发库新接口设计，对比了std::asyc、std::execution、tbb、OpenMP OpenClik taskflow的：1) 关于简单DAG任务依赖关系图的代码写法。 2)性能测试benchmark。

## C++ Performance Tips: Cutting Down on Unnecessary Objects

**原位构造** 优于 std::move 优于 拷贝；
使用引用、视图（std::string_view std::span）
数据移到编译期处理
通过如下编译器检查项+ ClangTidy check是否有**多余拷贝**：
**-Wexit-time-destructors -Wglobal-constructors -Wpessimizing-move -Wrange-loop-construct -Wall performance-unnecessary-value-param performance-unnecessary-copy-initialization performance-for-range-copy performance-inefficient-vector-operation performance-noexcept-move-constructor modernize-pass-by-value modernize-use-emplace**|

## Implement_Standard_Library

libc++作者讲libc++实现语言特性时踩的一些坑
[[no_unique_address]] 帮助std::expected实现size从12减少到8；
混用[[no_unique_address]] 与 union、std::construct_at placement_new导致的bug
最终通过Concept偏特化模板来分别重载带与不带[[no_unique_address]]的模板类来最终解决
慎用union，规避混用[[no_unique_address]] 与 union、std::construct_at placement_new导致的bug

## Sanitize_It_Before_You_Ship_It

TSAN(ThreadSantinizer)作者讲述TSAN实现原理，检测范围与代价。
**TSAN + ASAN + UBSAN** 建议联合使用。

## CTRACK

一行代码宏打印函数（多次）耗时，类似于我们代码中ScopedUtils.h的SCOPED_TIMER宏，但写得更专业。

## Shadow_Stack

用 **-fstack-protector** 检查栈溢出，但有局限性。推荐自己开发的shadow stack技术

## stdexecution_in_Asio_Codebases

部分asio（网络和底层I/O编程的跨平台异步I/O模型C++库）旧代码整改为std::execution。

## Enhancing_Exception_Handling_and_Debugging_Using_Cpp23

cpptrace使用C++23中的 **std::source_location  std::stacktrace** 更方便地跟踪异常抛出的堆栈打印
