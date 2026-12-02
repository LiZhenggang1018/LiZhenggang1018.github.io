## 背景
相机HAL与后处理算法使用C++编程，常见代码一般运行的环境（主要）有以下两种：
- CPU：（大部分代码场景）常规代码控制逻辑、数据处理等任务。
- GPU：高度并行的像素级操作，通过异构计算+专用硬件加速+kernel函数实现更高效率（不讨论NPU、DSP及其他硬件）。

本文讨论case 1下（基于最新C++语言标准实现）的一种性能优化方法。

## 结论
采用C++20（支持协程）与[stdexec](https://github.com/NVIDIA/stdexec)开源库（C++26 [std::execution](https://en.cppreference.com/w/cpp/experimental/execution.html)）的结构化并发框架，可优化运行在CPU上的C++代码性能。
## C++语言并发特性发展
C++编程语言的并发/并行能力历经了从基础线程支持到高级抽象的重大演进，从手动管理线程 (std::thread) 到任务级抽象 (std::async/future/promise)，再到协程Coroutines和结构化并发 (std::execution)，如下：

| **序号** | **发展阶段**      | **引入标准** | **核心特性**                                     | **主要优势**                          |
| ------ | ------------- | -------- | -------------------------------------------- | --------------------------------- |
| **1**  | **线程与同步基础**   | C++11    | std::thread, std::mutex, std::atomic, 内存模型   | 提供了标准化的、可移植的线程操作与同步原语。            |
| **2**  | **异步与高级并发**   | C++11/14 | std::future, std::promise, std::async        | 提供了任务级异步操作的封装，简化了结果的获取与线程间通信。     |
| **3**  | **执行策略与并行算法** | C++17/20 | 执行策略 (seq, par, par_unseq, unseq)            | 允许为STL算法指定并行、向量化等执行方式，提升数据并行处理性能。 |
| **4**  | **协程与结构化并发**  | C++20    | 协程Coroutines (co_await, co_yield, co_return) | 同步代码风格编写高性能异步程序，大幅降低IO密集型应用开发复杂度。 |
| **5**  | **执行器**       | C++26    | std::execution (Senders/Receivers模型)         | 现代化、统一、可扩展的异步与并行编程基础设施&最佳实践。      |

### 1. 线程与同步基础 (C++11)

C++11首次在语言层面基于先行发生（**happens-before**：如果操作 A happens-before 操作 B，那么 A 的所有副作用都对 B 可见，且不会被乱序到 B 之后观察。）关系定义了内存模型（在一个有着**多核、缓存、推测执行、指令重排乱序**等的世界里精确地规定访问内存的规则），并为多线程编程提供了标准化支持，结束了依赖平台扩展（如Linux/Unix OS下的POSIX Threads、Win32 线程库）的历史。

- 线程管理：通过 std::**thread** 创建线程，执行函数或可调用对象。
- 数据同步：提供了互斥锁 (std::**mutex**)、条件变量 (std::**condition_variable**用于系统中线程间进行事件通信) 等工具保护共享数据，避免数据竞争（数据竞争条件定义：两个线程如果访问同一内存地址，且至少一个是写（不全是读），且它们之间没有 happens-before 关系（即没有用互斥锁、原子操作等同步机制建立顺序））。 **DRF-SC** / Data Race Free - Sequential Consistency 无数据竞争条件即顺序一致性。
- 底层原子操作：std::**atomic** 及相关操作为实现**无锁数据结构**、高性能计数器等提供了保障。

*“我认为**线程和锁**级别的并发是应用程序使用并发**最差的模型**，但是对于 C++ 这样的语言来说，它仍然必不可少。不管它还是别的什么，C++ 一直是一种能够与操作系统直接交互的系统编程语言，可用于内核代码和设备驱动程序。因此，它必须**支持系统最底层支持的东西。在此基础上，我们可以建立各种更适合特定应用的并发模型。就我个人而言，我特别喜欢基于消息的系统**，因为它们可以消除数据竞争，而数据竞争可能产生极为隐晦的并发错误。”*  
——**《**[**HOPL4**](https://github.com/Cpp-Club/Cxx_HOPL4_zh)》 Bjarne Stroustrup Chapter 4.1.2

### 2. 异步与高级并发模型 (C++11/14)

在基础线程之上，C++提供了更高级的抽象来管理异步任务。

- future/promise模式：std::future 和 std::promise 构成了异步操作的结果通道。通过std::**packaged_task**设置一个函数在线程上异步执行，生产者线程通过 std::**promise** 设置结果，消费者线程通过 std::**future** 获取（可能需等待）。
- async便捷启动：std::**async** 能便捷地启动一个异步任务并返回 future，其启动策略可配置。

### 3. 执行策略与并行算法 (C++17/20)

C++17/20通过执行策略将并发能力直接集成到STL算法中，是数据并行编程的重大进步。  
执行策略类型：共有四种策略，用于指定算法的执行方式。许多STL算法（如 std::sort, std::for_each, std::transform）的重载版本将执行策略作为第一个参数。

- std::**execution::seq**：强制顺序执行。
- std::**execution::par**：允许跨多个线程并行执行，是最常用的并行策略。（多个线程可以同时运行，但同一个线程内的迭代是顺序进行的（不会交叉执行））
- std::**execution::par_unseq**：在par基础上，允许在单个线程内进一步向量化（使用SIMD指令）和无序执行（同一个线程内的多个迭代可能以交错/非顺序的方式执行（例如同时处理 N个元素，且它们的指令可以交织））。（par_unseq相比par有额外限制，par_unseq不允许使用thread_local变量，且不允许调用任何可能导致阻塞的函数（如mutex、condition_variable、sleep()等函数））
- std::**execution::unseq** (C++20)：（不启用多线程）允许在单个线程内进行向量化（编译器使用如 AVX、SSE 等 SIMD 指令）和无序执行（相当于par_unseq 去掉并行的版本）。

C++20继续修复了std::thread中遗留的部分设计问题，包括：

- RAII式析构自动join()的std::**jthread**，
- 线程的取消操作&停止令牌std::**stop_token**。（当用户不再对线程运行结果感兴趣时，可以取消此线程执行）

C++20同时引入了一些重要的同步原语用于协调多个线程间的同步：

- std::**latch**：一个**倒计时锁存器**，它是一种**一次性使用**的同步机制，允许线程等待直到计数器减为零（用于实现类似stdexec::when_all()语义）。适用于一次性的等待（如所有子线程跑完）场景，如初始化、任务完成等。
- std::**barrier**：一个**可重复使用的屏障**，用于协调多个线程在（多阶段的）某个执行点的同步，支持多阶段重复使用+自定义回调。允许多个（一般是含有多个阶段的）线程在**某个执行点同步（如 所有线程都到达了阶段A，并（可选地、可分离地）等其他线程到达阶段A）**，然后继续执行下一阶段。适用于需要多次同步的复杂并行算法。
- std::**counting_semaphore**：用于控制并发访问共享资源的线程数量。它允许多个线程同时访问一个资源（相对比std::mutex仅允许单个线程访问），但限制最大并发数（至少支持 `LeastMaxValue` 个并发访问者。）。
- std::**atomic_ref**: 用于为满足std::is_trivially_copyable的T类型对象提供 原子型API的引用语义。

部分三方库在上述标准库并发工具之上，基于**任务及依赖关系**描述进一步完善了并行框架，  
Task-parallel Programming - 《[**Dynamic_Asynchronous_Tasking_with_Dependencies**](https://github.com/CppCon/CppCon2025/blob/main/Presentations/Dynamic_Asynchronous_Tasking_with_Dependencies.pptx)》 CppCon2025  

<div align="center"><img src="/images/src/C%2B%2B%E5%8D%8F%E7%A8%8B%26%E6%89%A7%E8%A1%8C%E5%99%A8%E4%BC%98%E5%8C%96%E7%9B%B8%E6%9C%BAHAL%E6%80%A7%E8%83%BD/Task-parallel%20Programming.png" alt="Task-parallel Programming" style="max-width:100%;height:auto" /></div>

如： [**Taskflow**](https://github.com/taskflow/taskflow)**：**

三方库**Taskflow**基于任务的依赖关系，通过taskGraph/有向无环图 ([DAG](https://github.com/ChunelFeng/CGraph)，节点表示任务，有向边表示依赖关系) 来管理任务依赖（内置通过 precede()/succeed() 等方法建立**声明式依赖关系**），并内置高性能的**工作窃取（work-stealing）调度器**（线程池中的空闲线程去别的线程的列表尾部窃取任务来执行，便于动态负载均衡），对 C++ 标准库并发工具进行补充和高级抽象。（C++17, header-only, MIT license）

Taskflow核心流程

菱形任务管线示例：先A，再并行B/C;最后D

<div align="center"><img src="/images/src/C%2B%2B%E5%8D%8F%E7%A8%8B%26%E6%89%A7%E8%A1%8C%E5%99%A8%E4%BC%98%E5%8C%96%E7%9B%B8%E6%9C%BAHAL%E6%80%A7%E8%83%BD/%E8%8F%B1%E5%BD%A2%E4%BB%BB%E5%8A%A1%E7%AE%A1%E7%BA%BF%E7%A4%BA%E4%BE%8B.png" alt="菱形任务管线示例" style="max-width:100%;height:auto" /></div>

4种代码实现上述菱形任务示例：1. taskflow   2. OpenMP   3.TBB   4. Kokkos  

<div align="center"><img src="/images/src/C%2B%2B%E5%8D%8F%E7%A8%8B%26%E6%89%A7%E8%A1%8C%E5%99%A8%E4%BC%98%E5%8C%96%E7%9B%B8%E6%9C%BAHAL%E6%80%A7%E8%83%BD/4%E4%B8%AD%E4%BB%A3%E7%A0%81%E5%AE%9E%E7%8E%B0%E4%B8%8A%E8%BF%B0%E8%8F%B1%E5%BD%A2%E4%BB%BB%E5%8A%A1%E7%A4%BA%E4%BE%8B%EF%BC%9A1.%20taskflow%20%20%202.%20OpenMP%20%20%203.TBB%20%20%204.%20Kokkos.png" alt="4中代码实现上述菱形任务示例：1. taskflow   2. OpenMP   3.TBB   4. Kokkos" style="max-width:100%;height:auto" /></div>

注：1~3在已有的相机HAL代码（C++17及之前代码常用的）较常见，参考《C++ Concurrency in Action》

### 4. 协程：异步编程的革新 (C++20)

协程Coroutines是可以暂停执行以便稍后恢复的函数。  
C++20引入的**无栈协程（stackless coroutine）**，它允许函数在传统函数**调用**和**返回**（抛异常在这里被归类为返回）的这2个操作的基础上，在执行中被[挂起、恢复、销毁](https://lewissbaker.github.io/2017/09/25/coroutine-theory)：使得控制流可以主动让出和恢复。  
有栈、无栈协程：

- **有栈协程**（如 Boost.Fiber）：
  - 每个协程拥有一个独立的、完整的栈（通常在堆上分配）。当协程挂起时，它的整个CPU上下文（寄存器、栈指针、指令指针等）被保存到该栈中；恢复时再从保存的状态中恢复上下文，从而无缝跳回挂起点。
  - 这种机制使得协程可以在任意嵌套函数深处挂起，但代价是**每个协程都需要预分配栈空间**，切换开销较大。

- **无栈协程**：
  - 协程本身不持有独立的栈，它**运行在所在线程的栈上**。当协程挂起时，它不会保存整个CPU上下文，而是将**挂起时必要的状态**（如局部变量的值、当前执行到的位置）存储在编译器生成的一个对象中（即**协程帧**）。协程帧在堆上分配（除非编译器优化掉），本质上是一个结构体，包含了所有需要在挂起后保留的信息。**协程的切换**本质上是**状态机的跳转**（切换开销非常低，几乎等同于一次函数调用）。
  - 由于没有独立栈，无栈协程的**挂起深度是受限的**，只能在协程函数的最外层挂起，也导致无栈协程有**传染性**：如果一个函数内部使用了 `co_await`，它本身必须是一个协程，并且其调用者也必须处理协程返回的对象（通常通过 `co_await` 等待）。这导致异步代码中协程的“向上传播”。

进程、线程、协程：

- **进程**：系统分配资源的最小单元（完整的虚拟内存地址空间）
- **线程**：内核态实现调度的最小单元（独立的TCB结构体和栈空间）
- **协程**：为了解决线程调度繁琐耗时而发明的轻量级用户态调度单元。

简单理解为：内核调度的多任务是**线程**。而用户线程调度的多任务就是**协程。**  

<div align="center"><img src="/images/src/C%2B%2B%E5%8D%8F%E7%A8%8B%26%E6%89%A7%E8%A1%8C%E5%99%A8%E4%BC%98%E5%8C%96%E7%9B%B8%E6%9C%BAHAL%E6%80%A7%E8%83%BD/%E5%8D%8F%E7%A8%8B.png" alt="协程" style="max-width:100%;height:auto" /></div>

[协程函数的操作：](https://itnext.io/c-20-coroutines-complete-guide-7c3fc08db89d)

- **调用Call：**
  - 调用者在栈上分配一个新的栈帧StackFrame（LIFO，生命周期严格嵌套，OS管理，约~MB），将函数特定调用时的当前状态信息（含：传递给函数的参数的值、任何局部变量的值、返回地址、调用函数的栈帧地址）写入栈帧，（这部分与调用普通函数完全相同。）
  - 协程首先由编译器在（一般）堆上分配一个***协程帧/CoroutineFrame***（or 协程状态/Coroutine State）），协程帧包含了协程在挂起后需要保留的所有信息。除了将函数参数从栈帧复制/移动到协程帧（值传递参数被移动或复制，引用传递参数保持为引用），还包括编译器为协程生成的元数据如：当前挂起点的索引（程序计数器）、promise对象、临时对象（`co_await` 表达式产生的 awaitable 对象）、异常处理信息等。以便参数的生命周期延续到第一个挂起点之后。
  - 与函数执行完成后才返回给调用者不同，协程在达到**第一个挂起点时会恢复**调用者的执行。

- **挂起Suspend**：挂起操作在函数的当前点（挂起点通过使用 co_await 或 co_yield 关键字来识别）暂停协程的执行，并将执行转回给调用者或恢复者，而**不销毁激活帧**。在挂起点范围内的任何对象在协程执行暂停后仍然保持有效。
- **恢复Resume**：恢复操作在协程被挂起的点恢复执行。这会重新激活协程的激活帧。
- **返回Return：**
  - 将返回值存储在某个地方，然后销毁任何作用域内的局部变量（但不包括参数）。
  - （可选）执行额外操作：发布返回值，或者可能会恢复另一个等待结果的协程。
  - 然后执行挂起操作（保持协程帧存活）或销毁操作（销毁协程帧）。
  - 执行随后根据挂起/销毁操作的语义转移回调用者/恢复者，弹出激活帧的栈帧组件。

- **销毁Destroy**：销毁操作在不恢复协程执行的情况下销毁激活帧。在挂起点范围内的任何对象将被销毁。用于存储激活帧的内存将被释放。

协程适合场景：  
网络服务（海量连接）、文件IO密集、高并发轻量等场景。在这些场景中，协程提供了一种协作式多任务模型，比使用线程或进程要高效得多。  
核心关键字（函数体内使用如下关键字时，会触发编译器将该函数编译为协程）：

- **co_await**：暂停协程，等待异步操作完成。
- **co_yield**：向调用者返回一个值并暂停。
- **co_return**：结束协程执行并返回值。

[协程核心原理](https://lewissbaker.github.io/)

- 编译器生成状态机，将[协程转换为switch-case结构](https://lewissbaker.github.io/2022/08/27/understanding-the-compiler-transform)。使其能够在函数内的特定点暂停执行，然后再恢复执行。
- 协程的激活帧activation frame视为由两部分组成：
  - 协程帧coroutine frame：（可以分配在堆上）保存了协程在挂起时持续存在的部分激活帧，如：局部变量、挂起点等。
  - 栈帧stack frame（栈上分配）：部分仅在协程执行时存在，并在协程挂起并将执行权转回调用者/恢复者时被释放。

- Promise类型控制行为，决定初始/最终挂起、返回值等
- Awaitable对象管理挂起/恢复，提供异步操作接口

三大核心组件：

- **Promise**对象：协程的“控制中心”，决定其开始、结束、返回值及异常处理行为。
- 协程句柄 (std::**coroutine_handle**)：用于从外部手动恢复或销毁一个已暂停的协程。
- **Awaitable**对象：co_await 右侧的对象，决定等待时的具体行为（如是否立即恢复、如何挂起）。

|           | **线程**                                                                                                                                                  | **无栈协程**                                                                                                                                                   |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **任务模型**  | **抢占式**多任务：<br/>由**操作系统**（而非程序员）**控制**任务切换的时机，可以/可能在任何时间点（如：时间片用尽、更高优先级任务就绪时）中断（依赖硬件支持，如定时器中断）当前任务，转而执行其他任务。                                            | **协作式**多任务：<br/>**任务主动让出**控制权（程序中显式co_await co_yield让出，否则的话会一直运行），只有在当前任务自愿放弃CPU时，其他任务才能执行。（无需硬件中断，实现简单）。                                                  |
| **创建销毁**  | 线程独立栈空间（每个线程约**MB**级栈空间）<br/>（部分场景）限制单个进程中的总线程数在**~~百到~~千**<br/>创建（**ms级别**）/销毁线程成本高，最好通过**线程池复用**。                                                     | 堆上（除非优化到栈上分配）分配协程帧（**KB**级别且动态增长）<br/>单进程可**百万**级协程<br/>创建（**ns级别**）/销毁成本极低，可动态创建大量短期任务。                                                                   |
| **上下文切换** | 高开销。<br/>上下文切换需**用户态-内核态切换**，<br/>需保存**完整的CPU状态**（完整寄存器+栈指针）<br/>线程的创建、销毁和切换都需要进入内核态，开销较大。                                                              | 低开销。<br/>协程切换本质是函数调用。<br/>协程的创建、销毁、上下文切换无需切换内核态（**纯用户态**）。<br/>仅保存最小必要状态（挂起点局部变量）。                                                                         |
| **缓存友好性** | 差。<br/>每次线程切换导致如下：<br/>1. L1/L2/L3缓存全部失效（非优化场景：不同线程访问不同内存区域）<br/>2. TLB（地址转换缓存）（局部）刷新/失效；分支预测器历史清空<br/>3、（当数据布局在不显式执行缓存行对齐、填充、数据分离等优化时）伪共享/FalseSharing | 好。<br/>连续执行相似任务（可能访问相似内存区域），缓存热度高&命中率高。<br/>1、协程B复用A的CPU缓存， L1/L2/L3缓存保持热度。<br/>2、无TLB抖动（协程不切换地址空间，共享代码和数据页）<br/>3、**较少伪共享**（不同协程帧在堆上独立分配、内存地址较远，一般不共享缓存行） |
| **同步**    | 线程同步原语（锁、条件变量、原子类型等），编程复杂度高。<br/>需考虑适当颗粒度的加锁解锁，规避死锁等。                                                                                                   | co_await、co_yield等关键字进行挂起和恢复，编程复杂度低。<br/>（无需锁、条件变量等，因为不会在临界区被中断，天然无竞争条件）                                                                                   |
| **代码风格**  | 回调/异步（**回调地狱或复杂future链**）<br/>同步+多线程管理                                                                                                                  | 顺序编写，编译器转换为状态机（co_await 嵌套自动组合）<br/>协程的同步代码风格比回调地狱或复杂并发原语更易维护                                                                                              |
| **适用场景**  | **CPU密集型**计算<br/>需要真正并行                                                                                                                                 | **I/O密集型**高并发（如：需要大量并发I/O操作但每个任务执行时间短的场景）<br/>网络服务器<br/>异步任务链                                                                                              |

线程&协程 简单对比

注：C++20只是实现了协程语言机制，但**没有**提供便于普通开发者使用的协程库。普通业务较难使用。

**[结构化并发Structured Concurrency](https://ericniebler.com/2020/11/08/structured-concurrency/)**

定义：一种编程模式，它确保**并发操作具有明确的结构和生命周期**，使得并发任务能够以类似于**结构化编程**的方式组织和管理。在结构化并发中，并发任务的生命周期被限制在一个明确的作用域内（[异步作用域与词法作用域重合](https://ericniebler.com/2021/08/29/asynchronous-stacks-and-scopes/)），**子任务的生存期不应超过其父任务的生存期**，确保并发操作有明确的开始和结束点。当作用域退出时，所有并发任务都必须已经完成（确保子操作在父操作之前完成的方式）。这有助于避免诸如任务泄漏、未定义行为以及复杂的生命周期管理等问题。  
**典型应用**：C++20协程  
**优势**（相比异步回调）：

- 资源安全：自动清理并发资源
- 异常安全：异常传播更可靠
- 可读性：并发结构更清晰
- 调试友好：调用栈更易理解

对比传统同步、异步、结构化并发代码：

- 传统同步代码（不使用goto，通过条件分支、循环、函数调用等结构化编程的方式）（默认）都是结构化编程：对象的生命周期由严格嵌套的作用域指定。函数激活嵌套，作用域嵌套，对象生命周期也嵌套。
- 异步代码（不使用结构化并发时）中使用**异步回调**，带来坏处：业务逻辑与对象生命周期的非局部的不连续性。需手动维护状态（异步回调闭包捕获的变量，需要通过智能指针或值语义捕获，否则容易发生生命周期问题），难以阅读（逻辑跨越多个函数和几个对象，控制和数据流并不明显）。
- 结构化并发，用同步编程风格表达异步操作，协程保证了编写过程中的思维连贯性，使得函数（闭包）体本身就无缝保持了程序状态。逻辑紧凑，可读性高，不易写出错的代码，可调试性强。

添加 co_await 使得同步函数变为异步，而**不干扰计算的结构**（可以继续使用我们熟悉的所有习惯用法：使用异常处理错误，状态保存在局部变量中，使用析构函数释放资源，按值或按引用传递参数，以及所有其他良好、安全和符合现代 C++习惯的特征）  
被等待的异步操作**必然**在调用函数之前完成，就像普通的函数调用一样。**作用域和生命周期仍然像往常一样嵌套**，只是现在作用域在时间上是不连续的。  
但假如使用原始回调和future，这种结构就会丧失。

```cpp
// 1：同步代码，OK
void computeResult(State & s);
int doThing() {
    State s;
    computeResult(s);
    return s.result;
}

// 2.1：异步回调，捕获裸指针导致悬挂引用，不OK
boost::future computeResult(State & s);
boost::future doThing() {
    State s;
    auto fut = computeResult(s);
    // 逻辑和生命周期分散在多个线程中时，程序的层次结构
    // 就会丧失。特别是与嵌套作用域相关的嵌套生命周期
    return fut.then([&](auto&&) { return s.result; }); // OOPS
}

// 2.2：异步回调，捕获智能指针，OK
// 异步回调函数所访问的任何数据都必须满足以下条件之一：全局变量、线程局部变量，或使用引用计数，因为这两个操作的激活过程并不嵌套。——《Working_with_Asynchrony_Generically_Parts_1_2_Eric_Niebler_1》
boost::future computeResult(shared_ptr s); // addref the state
boost::future doThing() {
    auto s = std::make_shared();
    auto fut = computeResult(s);
    return fut.then([s](auto&&) { return s.result; }); // addref the state
}

// 2.3：异步+结构化并发，OK
cppcoro::task<> computeResult(State & s);
cppcoro::task doThing() {
    State s;
    co_await computeResult(s);
    // 协程是对回调的语法糖；在协程中的 co_await 之后的所有内容都是回调。编译器就是这样处理的。
    co_return s.result;
}
```

*"The popular concurrency primitives – **go statements, thread spawning functions, callbacks, futures, promises**, ... they're all variants on **goto**, in theory and in practice. And not even the modern domesticated goto, but the old-testament fire-and-brimstone goto, that could leap across function boundaries. These primitives are dangerous even if we don't use them directly, because they undermine our ability to reason about control flow and compose complex systems out of abstract modular parts, and they interfere with useful language features like automatic resource cleanup and error propagation. Therefore, like goto, they have no place in a modern high-level language."*  
*"流行的并发原语 – **go 语句、线程生成函数、回调、futures, promises** ... 它们在理论和实践中都是**goto的变体**。甚至不是现代驯化的 goto ，而是旧约中的火与硫磺 goto ，能够跨越函数边界。这些原语是危险的，即使我们不直接使用它们，因为它们削弱了我们对控制流的推理能力，并使我们无法将复杂系统组合成抽象的模块化部分，同时它们还干扰了有用的语言特性，如**自动资源清理和错误传播**。因此，像 goto 一样，它们在现代高级语言中没有立足之地。"*  
——《[Notes on structured concurrency, or: Go statement considered harmful](https://vorpus.org/blog/notes-on-structured-concurrency-or-go-statement-considered-harmful/)》

### 5. 执行器std::execution（C++26）

*“虽然C++标准库拥有丰富的并发原语（std::atomic / std::mutex / std::counting_semaphore等）和更低级的构建块（std::thread 等），但我们**缺乏** C++程序员迫切需要的**异步和并行的标准词汇和框架**。std::async / std::future / std::promise，C++11 对**异步的预期暴露效率低下，难以正确使用，并且在通用性方面严重不足**，使其在许多上下文中无法使用。我们在 C++17 中将并行算法引入 C++标准库，尽管它们是一个很好的开始，但它们本质上都是同步的，且不可组合。”*  
——《[**P2300R10**](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2300r10.html)》 **std::execution提案**  
C++26引入（Nvidia支持主导的）的 **std::execution**（或称**Senders/Receivers**模型）是对C++异步与并行编程的一次根本性重构，旨在建立一套统一、可组合、声明式的任务编排与执行框架。**高度组合、无数据竞争**的异步操作模型，是C++标准的未来方向。  
它让开发者从手动管理线程、锁和回调的繁琐中解放出来，转向声明“做什么”以及任务间的依赖关系，而将“如何做”、“在哪儿执行”等复杂调度问题交给标准库和编译器优化。是C++迈向**结构化并发**和**高性能异构计算**的关键一步。

该模型的核心工作流程如下：

- **描述工作**：用户通过组合**Sender**来声明式地描述异步任务链，例如“在某个线程池执行A，完成后在GPU执行B”。
- **连接与启动**：将最终的**Sender**和一个**Receiver**通过connect连接起来，形成一个 **Operation State**。调用start()后，异步操作才真正开始执行。
- **异步完成**：操作完成后，运行时通过 Receiver 的三个通道之一回调，通知结果。

std::execution模块协作关系

<div align="center"><img src="/images/src/C%2B%2B%E5%8D%8F%E7%A8%8B%26%E6%89%A7%E8%A1%8C%E5%99%A8%E4%BC%98%E5%8C%96%E7%9B%B8%E6%9C%BAHAL%E6%80%A7%E8%83%BD/stdexecution%E6%A8%A1%E5%9D%97%E5%8D%8F%E4%BD%9C%E5%85%B3%E7%B3%BB.png" alt="stdexecution模块协作关系" style="max-width:100%;height:auto" /></div>

核心关键字：

- **sender/receiver**：异步操作的基本抽象单元。sender描述一个惰性的、尚未执行的异步操作（如一次计算、一次I/O），而receiver是其完成信号（成功的结果、错误或停止请求）的接收者（处理其结果的回调）。整个框架围绕组合sender展开。
- **scheduler**：执行资源的抽象句柄。它代表一个执行上下文（如特定的线程池、GPU队列），用于生成在特定位置执行的sender。它是任务执行位置的“导航仪”。 将任务调度到具体执行资源（如CPU线程、GPU流）。
- **operation state**：连接sender和receiver后生成的可启动对象。它内部封装了执行异步操作所需的所有状态和资源，调用start()方法后，操作才真正开始执行。
- 适配器与算法：如**then,let_value,transfer,bulk**等。它们是用于组合与变换sender的函数，通过管道符|连接，形成清晰的任务流水线。
- **execution context**：异步操作的执行环境。这是一个可定制、可查询的上下文对象，用于在任务执行链中传递和访问全局或局部资源（如分配器、停止令牌）。
- **async_scope**：结构化并发作用域。它用于安全地管理一批“发后即忘”的异步任务，确保在作用域销毁前，其管辖的所有任务都已完成，是避免资源泄漏和实现生命周期管理的关键工具。

[**stdexec官方资料**](https://github.com/NVIDIA/stdexec)  
[**std::execution资料**](https://en.cppreference.com/w/cpp/experimental/execution.html)  

《Cpp_Parallel_Programming_Models》

<div align="center"><img src="/images/src/C%2B%2B%E5%8D%8F%E7%A8%8B%26%E6%89%A7%E8%A1%8C%E5%99%A8%E4%BC%98%E5%8C%96%E7%9B%B8%E6%9C%BAHAL%E6%80%A7%E8%83%BD/Cpp%20Parallel%20programming%20models.png" alt="Cpp Parallel programming models" style="max-width:100%;height:auto" /></div>

<div align="center"><img src="/images/src/C%2B%2B%E5%8D%8F%E7%A8%8B%26%E6%89%A7%E8%A1%8C%E5%99%A8%E4%BC%98%E5%8C%96%E7%9B%B8%E6%9C%BAHAL%E6%80%A7%E8%83%BD/Cpp%20Parallel%20programming%20models%20summary.png" alt="Cpp Parallel programming models summary" style="max-width:100%;height:auto" /></div>

<div align="center"><img src="/images/src/C%2B%2B%E5%8D%8F%E7%A8%8B%26%E6%89%A7%E8%A1%8C%E5%99%A8%E4%BC%98%E5%8C%96%E7%9B%B8%E6%9C%BAHAL%E6%80%A7%E8%83%BD/Cpp%20Parallel%20programming%20facilities.png" alt="Cpp Parallel programming facilities" style="max-width:100%;height:auto" /></div>

## stdexec代码示例

### 1.    简例

基于stdexec，实现如下表达式的结构化并发计算：  
(F1() + F2() + F3()) * (F4() + F5())

简例 结构化并发示意图

<div align="center"><img src="/images/src/C%2B%2B%E5%8D%8F%E7%A8%8B%26%E6%89%A7%E8%A1%8C%E5%99%A8%E4%BC%98%E5%8C%96%E7%9B%B8%E6%9C%BAHAL%E6%80%A7%E8%83%BD/%E7%AE%80%E4%BE%8B%20%E7%BB%93%E6%9E%84%E5%8C%96%E5%B9%B6%E5%8F%91%E7%A4%BA%E6%84%8F%E5%9B%BE.png" alt="简例 结构化并发示意图" style="max-width:100%;height:auto" /></div>

<div align="center"><img src="/images/src/C%2B%2B%E5%8D%8F%E7%A8%8B%26%E6%89%A7%E8%A1%8C%E5%99%A8%E4%BC%98%E5%8C%96%E7%9B%B8%E6%9C%BAHAL%E6%80%A7%E8%83%BD/%E7%AE%80%E4%BE%8B%20%E4%BB%A3%E7%A0%81%E7%9A%84%E6%89%A7%E8%A1%8C%E9%80%BB%E8%BE%91%E5%9B%BE.png" alt="简例 代码的执行逻辑图" style="max-width:100%;height:auto" /></div>

粗版代码示例

精简版代码示例（auto推导+折叠表达式）

上述代码使用了exec::static_thread_pool，它是一个与C++并发编程提案 std::execution 紧密相关的静态线程池实现。  
exec::static_thread_pool可以理解为：一个在程序启动时创建固定数量工作线程，并利用工作窃取（Work Stealing）算法来高效执行并行任务的线程池。能够无缝地与其他类型的调度器（如用于GPU计算的流上下文）组合，构建异构计算流水线。  
代码特点：

- 异步代码写起来跟同步代码一样**简单**。或者说同步代码改造成异步代码也很简单：

1. 普通函数**T Foo()**中的{**return T{};**}改成协程函数**exec::task** **CoroFoo**()中的{**co_return T{};**}，
2. 阻塞返回一个异步任务的值则{**co_await** **CoroFoo**();}。

- **声明式与可组合性**：像拼乐高一样通过管道操作符组合异步操作，代码更清晰。
- **结构化并发**：异步任务链具有明确的开始和结束，生命周期易于管理，有助于避免资源泄漏。

代码的执行逻辑图

### 2.    实例

#### 普通拍照配准结构化并发

以手机拍照算法中的RAW域多帧网络融合降噪算法为例，拍照算法的前处理模块中的图像配准算法，包含：多帧raw收集、解压、校验、参考帧选择、灰度化、配准、H矩阵(传导)计算、warp。（参考：[手机拍照RAW域多帧融合算法中的图像配准](https://github.com/LiZhenggang1018/LiZhenggang1018.github.io/blob/master/_posts/RAW%E5%9F%9F%E5%A4%9A%E5%B8%A7%E8%9E%8D%E5%90%88%E6%8B%8D%E7%85%A7%E7%AE%97%E6%B3%95%E4%B8%AD%E7%9A%84%E5%9B%BE%E5%83%8F%E9%85%8D%E5%87%86.md) ）  
将此前处理模块做结构化并发的框架如下：

普通拍照算法多帧raw域图像配准-结构化并发示意图

<div align="center"><img src="/images/src/C%2B%2B%E5%8D%8F%E7%A8%8B%26%E6%89%A7%E8%A1%8C%E5%99%A8%E4%BC%98%E5%8C%96%E7%9B%B8%E6%9C%BAHAL%E6%80%A7%E8%83%BD/%E6%99%AE%E9%80%9A%E6%8B%8D%E7%85%A7%E7%AE%97%E6%B3%95%E5%A4%9A%E5%B8%A7raw%E5%9F%9F%E5%9B%BE%E5%83%8F%E9%85%8D%E5%87%86-%E7%BB%93%E6%9E%84%E5%8C%96%E5%B9%B6%E5%8F%91%E7%A4%BA%E6%84%8F%E5%9B%BE.png" alt="普通拍照算法多帧raw域图像配准-结构化并发示意图" style="max-width:100%;height:auto" /></div>

上文中，粗略理解（非精确, using namespace stdexec;）为：

- 不同起始点（从左到右）的平行竖线箭头表示不同的协程函数（跑在未知的（由调度器自行调度分配的）不同的线程中），互相间并发/不阻塞/不相关。
- 同一（从上到下）链路上的箭头表示管道符|+**then**()：顺序执行。在异步操作完成后，顺序执行下一个任务。
- 黑色横向粗线表示**sync_wait**()：同步等待。触发一个Sender工作流的执行，并阻塞当前线程直到其完成，最终以optional<tuple<...>>形式返回结果。
- 黑色横向粗线上方的各个（箭头落在该黑线上）箭头表示**when_all**()：并行聚合，并行启动多个Sender，并等待所有任务完成后，将它们的返回值聚合（如tuple）后向下传递。

其中，配准业务逻辑中的任务显式依赖为：

- 参考帧一般在第0帧与第1帧决策出，需要等0帧与1帧收到后才能决策参考帧（固定的参考帧）。
- 参考帧做完预处理后，非参考帧才能与参考帧做特征点匹配。
- 所有非参考帧都warp到参考帧之后，按照业务逻辑&权重merge到同一张图上。

#### EDOF拍照配准结构化并发

不同的配准业务逻辑，由于其任务显式依赖不一样，结构化并发的数据图也不一样，以长焦微距拍照模式下EDOF算法的多帧配准为例。  
背景：  
长焦微距拍照模式，由于长焦微距镜头的景深较浅导致成片前后景不清晰，使用EDOF/多帧融合景深拓展算法，来融合不同对焦距离/景深的N帧，进而保证成片前后景清晰，但EDOF的出帧策略及配准逻辑与一般普通拍照略有不同。如下所示：  
EDOF场景下，出79个N帧（不涉及变曝光帧，出帧过程中不断推对焦马达往前景和后景对焦，获取不同景深平面的拍照融合帧），其中所有帧的对焦马达vcmCode/对焦距离均不相同（一般是0（数字表示出帧帧号）对应当前(预览界面对焦位置帧)，1、2帧对应前景，36或者3~8对应后景），其配准逻辑为：

- 第N帧做配准时，选取的参考帧是在[0, N-1]帧中选取abs(cur_vcmCode – ref_vcmCode)最小的帧作为参考帧（即取vmcCode最接近、对焦面最相近的历史帧作为参考帧，原因是这样配准效果好）；
- 由于EDOF场景下用于配准的参考帧帧号一直在变化（与之相比，普通拍照的参考帧帧号一般是固定的，一般是第0帧或第1帧），计算完H矩阵（表征的是待配准帧相对于不断变化的参考帧的位姿变化）后需要做传导计算，将H矩阵归一到相对于同一帧（一般是第0帧）
- 如果第N帧配准失败，由于H矩阵的传导特性，则后续[N, MAX]帧的H矩阵也认为无效，只送[0, N-1]帧到后续的warp与多帧融合，[N, MAX]帧drop不再往后送。

EDOF拍照算法多帧raw域图像配准-结构化并发示意图

<div align="center"><img src="/images/src/C%2B%2B%E5%8D%8F%E7%A8%8B%26%E6%89%A7%E8%A1%8C%E5%99%A8%E4%BC%98%E5%8C%96%E7%9B%B8%E6%9C%BAHAL%E6%80%A7%E8%83%BD/EDOF%E6%8B%8D%E7%85%A7%E7%AE%97%E6%B3%95%E5%A4%9A%E5%B8%A7raw%E5%9F%9F%E5%9B%BE%E5%83%8F%E9%85%8D%E5%87%86-%E7%BB%93%E6%9E%84%E5%8C%96%E5%B9%B6%E5%8F%91%E7%A4%BA%E6%84%8F%E5%9B%BE.png" alt="EDOF拍照算法多帧raw域图像配准-结构化并发示意图" style="max-width:100%;height:auto" /></div>

### 3.    注意事项（TBD）

- 明确任务间的数据流，使用**依赖图**表达清晰的**模块接口**、**依赖关系、执行顺序**，最小化任务间通信。
- 数据竞争条件的消除：（几乎）不允许单例/全局变量等被不同协程函数读写，尽量将各个子协程拆分成（原子化的）**纯函数**形式（只依赖确定的**值语义**（含强引用语义，如std::shared_ptr std::unique_ptr,不含裸指针、引用）的输入输出，不依赖全局变量）。
- 业务逻辑不复杂时：

	- 协程仅涉及co_await/co_return,不涉及co_yield;
	- std::exectuion中，仅涉及sender+static_thread_pool，（大部分代码）不涉及receiver

## 其他

C++20协程&C++26 std::execution相比传统thread是有部分优势的，如下：

- 协程+执行器的方案有C++标准委员会加Nvidia官方背书，进入了std标准库，后续有（较大）概率成为（统一CPU+GPU编程范式）并发编程的基础框架设施。
- 结构化并发的各种同步原语（stdexec中的sender&receiver模型+函数）可以非常方便地描述任务执行依赖（以stdexec::when_all()为例，（可以思考下）仅凭std::thread（且不使用C++20 std::latch std::barrier时）如何表述等N个并行的结果算出来之后合并汇总？同理stdexec::transfer从一个执行上下文（如一个线程池或调度器）切换到另一个，也很难在std::thread中找到类似的），异步代码写起来（跟同步代码一样）很简单。

```cpp
// 尝试不借助stdexec实现如下语义？？
sender auto composed_cancellation_example(auto query) {
  return stop_when( // 等待2个事件timeout()跟on_click()，任何一个事件完成则取消另一个
    timeout( // 设置5s超时，超过5s则取消
      when_all( // 等first_successful 和 load_file都跑完。一个操作失败时立即取消其他操作
        first_successful( // query_server_a(query) 成功完成时发送停止请求
          query_server_a(query),
          query_server_b(query)),
        load_file("some_file.jpg")),
      5s),
    cancelButton.on_click());
}
```

- 后处理算法比HAL更适合做这样的结构化并发，原因：算法（复杂的数学计算+简单的软件设计）天然容易拆分成输入输出依赖关系明确的原子化纯函数且收益显著，HAL（复杂的依赖关系+软件逻辑）等软件侧则拆分要稍复杂些。

## 更多资料

- [Using Senders/Receivers](https://accu.org/journals/overload/33/185/teodorescu/)  
- [overload185_sr_examples](https://github.com/lucteo/overload185_sr_examples)  
- [Concurrency Approaches: Past, Present, and Future](https://accu.org/conf-docs/PDFs_2023/XConcurrencyapproachespastpresentandfuture.pdf)  
- [Senders/Receivers: An Introduction](https://accu.org/journals/overload/32/184/teodorescu/)
 - cppcon_20_Taskflow_Parallel and Heterogeneous Task Programming in Modern C++.pdf
