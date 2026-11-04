# Mira C++23 特性分析

> 统计口径：对 `repos/Mira` 的 `modules/` 与 `examples/` 下 `*.hpp/*.cpp` grep（2026-11-04 快照）。
> Mira 的基线声明（`CMakeLists.txt:13-17`）：`CMAKE_CXX_STANDARD` 默认 23，低于 23 直接配置失败——**C++23 是入场券，不是可选增强**。

## 1. 特性使用总表

| C++23 特性 | 命中量 | 用法定性 |
|---|---|---|
| 协程（`co_await`/`co_return`/`co_yield`） | 3809 处 | 全库骨架；自有 `Task<T>` |
| `std::span` | 746 处 | 缓冲区一等公民，替代裸指针+长度 |
| `std::stop_token` / `stop_source` / `jthread` | 189 处 | 协作式取消贯穿操作层 |
| `std::format` | 60 处 | 日志/示例输出（`std::print` 未见使用） |
| `requires` 子句 | 76 处 | 约束模板入口 |
| 命名 `concept` | 26 个 | `AsyncStream` 等流概念 |
| `std::unexpected` | 140 处 | 配合 `std::expected` 构造错误值 |
| `std::source_location` | 17 处 | 错误报告定位 |
| `std::expected` | 5 处直接用 | **核心别名**：`Result<T> = std::expected<T, Error>` |
| deducing this（显式对象参数） | 3 处 | 消除 const/ref 重载重复 |
| `std::move_only_function` | 0 处直接用 | **自研 `mira::move_only_function` 代替**（见 §3.7） |
| `std::generator` / `if consteval` / `[[assume]]` / `std::mdspan` / `std::byteswap` / `std::unreachable` | 0 | 未采用 |
| C++20 模块（`.ixx/.cppm`） | 0 | 未采用，仍是传统头文件+include |

## 2. 基线策略

`docs/ARCHITECTURE.md` 写明（2026-09-23 设计授权，09-28 更新）：

> C++23 is the minimum baseline. … C++20 compatibility is removed; each target toolchain still needs explicit validation.

对比姊妹项目 Aria（框架，要照顾下游工具链，2.0 时代长期 C++20/23 双轨），Mira 作为**基础设施库**选择了干净利落地砍历史包袱——这决定了它敢把 `std::expected`、concepts、`stop_token` 当成公共 API 的一部分直接暴露。

## 3. 重点特性深描

### 3.1 协程：`Mira::Task<T>`——惰性、move-only、常量栈

全库 3809 处 `co_await/co_return`，核心类型在 `modules/core/include/mira/core/task.hpp`。几个区别于"教科书协程"的工程决策，每个都有注释里的血泪史：

1. **惰性启动**：函数体直到被 `co_await`（或被 `sync_get()` 驱动）才执行。
2. **move-only 所有权**：`Task` 拥有协程帧；`operator co_await() &&` 把句柄移入 awaiter——这防止了"临时 Task 销毁正在运行的帧"这一经典事故。
3. **常量栈 inline 完成**：同步完成的 await 通过 `await_suspend` 返回 false 让调用帧继续，**不依赖编译器把对称转移优化成尾调用**——注释明说：GCC 在 -O0/-O1 下不这么做，曾经每 await 一对 resume 帧叠加直到 I/O 密集循环爆栈。对称转移只保留在异步路径（静态 await 嵌套深度有界）。
4. **销毁即终止契约**：销毁一个"已启动未完成"的帧是契约违规，直接 `std::terminate`（和 joinable 的 `std::thread` 同规则）。想提前停一个操作，正确姿势是传 `OperationOptions{.stop = token}`，而不是销毁 Task。理由：事件循环可能还拿着帧句柄、结果槽、借用缓冲区的指针，析构函数无从得知。

> 启示：协程库的难点不在 promise_type 怎么写，而在**所有权与取消语义**。Mira 把这两件事写进了类型契约，而不是文档口头约定。

### 3.2 `std::expected` → `Result<T>`：错误是类型系统的一部分

`error.hpp:47`：

```cpp
using Result = std::expected<T, Error>;
```

`Mira::fail(err)` 内部就是构造 `std::unexpected`。全库 140 处 `std::unexpected` 使用，风格高度统一：所有可能失败的调用点都是 `if (!r) return Mira::fail(r.error());`。配合 `Mira::Errc::eof / timed_out`，错误处理没有例外路径，没有"返回 -1 检查 errno"。

### 3.3 Concepts：`AsyncStream` 是组合性的基石

README 的核心承诺"换成 TLS 流，HTTP 代码一个字不用改"靠的就是它：

```cpp
template<Mira::AsyncStream Stream>
Mira::Task<Mira::Result<void>> hello(const Mira::http::Request&,
    Mira::http::ResponseWriter<Stream>&, std::span<const std::byte>);
```

26 个命名 concept、76 处 requires 约束。这与架构不变量互为表里：协议模块不认识 TCP/TLS 具体类型，只认概念——于是同一个 HTTP 处理器可以跑在裸 TCP、TLS、内存管道（测试用）之上。

### 3.4 `std::span`：缓冲区参数的正确姿势

746 处使用。所有 I/O 接口以 `std::span<std::byte>` / `std::span<const std::byte>` 传缓冲区，长度信息随类型走，杜绝裸指针+长度参数对。读多少用 `std::span::first(n)` 裁切视图，零拷贝。

### 3.5 `std::stop_token`：协作式取消

189 处。核心入口是 `OperationOptions.stop`：可在任意线程 `request_stop()`，取消被**投递回 loop 线程**后再恢复协程—— Resume 位置永远可预期，无跨线程续体地狱。这套设计支撑了 TLS 每条应用请求的独立定时器、`BoundedStream` 的取消暴露等。

### 3.6 `std::format` 与 `std::source_location`

- `std::format` 60 处，用于日志与示例输出（未发现 `std::print`）。
- `std::source_location` 17 处，错误上报带源码位置，调试体验远好于手工 `__FILE__:__LINE__`。

### 3.7 `mira::move_only_function`：一个"为什么不用标准库"的完整案例

`modules/core/include/mira/core/functional.hpp` 的文件头注释值得全文读。要点：

- `std::move_only_function` 形状是对的（事件循环投递的 work 常捕获 move-only 状态，如 Task、socket，`std::function` 拒收）。
- 但它**出货不均**：Apple Clang 和 Android NDK 的 clang 根本没有这个类型；**且 NDK 的 feature-test 宏照样宣称它有**——`__cpp_lib_move_only_function` 不可信。
- "宏门控分支"就是"桌面能编译、手机上暴毙"的标准配方，该库 CI 恰好踩过这条线。
- 结论：全平台只说一个名字 `mira::move_only_function`，单实现、无特性探测、无工具链分叉。且刻意不做成通用 `std::function` 替代品——只提供 `post()` 需要的：独占所有权、一个 `operator()`、move-out 时销毁目标。

### 3.8 deducing this（显式对象参数）

3 处使用。用于消除 const/ref 限定重载的样板，属于"够用就好"的克制采用。

## 4. 明确未采用的特性

| 特性 | 状态 | 推断原因（库内证据/定位） |
|---|---|---|
| `std::generator` | 0 | 流式协议用 `RequestBodyReader` 等专用抽象；无同步生成器需求 |
| C++20 模块 | 无 `.ixx/.cppm` | 生态/构建系统成熟度未达基线；头文件+include 仍是跨平台唯一稳态 |
| `std::print` | 0 | 已用 `std::format` 满足；无强需求 |
| `std::mdspan`、`std::byteswap`、`[[assume]]`、`std::unreachable`、`if consteval` | 0 | 领域不需要，不为用而用 |

## 5. 工程启示

1. **基线提升是产品决策**：砍 C++20 兼容不是技术炫耀，而是让 `Result`/concepts/`stop_token` 能写进公共 API 签名。
2. **特性探测宏不可信时，单实现优于分支**——`move_only_function` 的注释是本库最有价值的文档之一。
3. 协程库的竞争点在**取消、截止、所有权**，不是 promise 技巧。Mira 把"销毁即 terminate"写成契约并配了 `std::set_terminate` 可测的退出码，这是验收思维。
4. 统计上协程 3809 处 vs `std::expected` 直接出现仅 5 处——因为后者被别名遮蔽进了 `Result`。**别名即采用**：一个 using 声明比一百处显式 `std::expected` 更能说明采纳深度。
