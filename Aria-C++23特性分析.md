# Aria C++23 特性分析

> 统计口径：对 `repos/Aria` 的 `modules/` 与 `tests/` 下 `*.hpp/*.cpp` grep（2026-11-04 快照，3.0 时代代码）。
> 核心矛盾：Aria 把 C++23 抬为强制基线，但**全库 0 处 `std::expected`**。这不是落后，而是一套完整的采用哲学（§3.4）。

## 1. 基线策略：一次教科书式的"渐进→收网"

**3.0（当前）**：每个模块、每个消费者都以 C++23 编译。`CMakeLists.txt:61-67` 默认 23，配置期拒绝更低。最低工具链（`docs/migration-3.0.md`）：

| 工具链 | 最低版本 |
|---|---|
| GCC | 14 |
| Clang / AppleClang | 19 / 21 |
| MSVC | Visual Studio 2022 (v143) |

**2.0（历史，2026-09-13 评估）**：`docs/cpp23-evaluation.md` 记录了当时"支持但不默认"的决策。那份文档的价值在于它**逐特性做了编译+链接+运行探针**，而不是看标准符合性表拍脑袋：

- Apple Clang 21 / macOS arm64：`expected`、`to_underlying`、显式对象参数 Pass；`move_only_function`、`generator` **Unavailable**（Apple 区分编译器支持与部署 OS 的 `libc++.dylib` 支持）；
- Android NDK r29 (Clang 21)：`expected` 等 Pass；`move_only_function`、`generator` Unavailable；
- Android NDK r25b (Clang 14)：**全部 Unavailable**。

结论链条：2.0 保持 C++20 默认 → 但探针已经把每个特性的真实可用性摸清了 → 3.0 时机成熟（工具链最低版本抬上去）→ 收网到 C++23 单轨。此外 2.0 时代有一条 ABI 纪律值得记住：**不随语言模式条件改变公共类型布局或导出签名**——同一个二进制，消费者用 C++20 还是 C++23 编译，看到的 ABI 必须一致。

## 2. 特性使用总表

| 特性 | 命中量 | 用法定性 |
|---|---|---|
| 协程（`co_await`/`co_return`） | 395 处 | 自有 `aria::async::Task<T>` + 组合子 |
| `requires` 子句 | 78 处 | 集中在概念目录上消费 |
| 命名 `concept` | 36 个 | **中心化目录** `aria/concepts.hpp` |
| `std::stop_token` 系 | 15 处 | 取消语义（`CancellationToken` 之下） |
| `std::ranges` / `std::views` | 9 处 | 少量内部使用 |
| `std::span` | 13 处 | 少量接口 |
| `std::format` / `std::print` | 0 | 未用（README 示例里的 `std::format` 是消费者代码风格示意） |
| `std::expected` / `std::unexpected` | **0** | 刻意不用，自有错误模型（§3.4） |
| `std::move_only_function` | 0 | 用 `inplace_function` 固定容量契约（§3.5） |
| `std::generator` | 0 | 自研 `aria/async/generator.hpp`（§3.5） |
| deducing this / `if consteval` / `[[assume]]` / `std::mdspan` / `std::byteswap` / `std::unreachable` | 0 | 未采用 |
| C++20 模块 | 0 | 同 Mira，头文件时代 |

## 3. 重点深描

### 3.1 Concepts：一个目录统治全库

`modules/core/include/aria/concepts.hpp` 的头部注释写明了规范（源自 `docs/api-style.md` S-30）：

> 每个模板化公共入口都应优先使用这里命名的 concept，而不是内联 `requires` 子句——IDE 和编译器才能给出"constraint not satisfied"一行诊断，而不是多屏 SFINAE 爆炸。

实际形态（节选）：

```cpp
template<typename T>
concept EqualityComparable = requires(const T& a, const T& b) {
    { a == b } -> std::convertible_to<bool>;
    { a != b } -> std::convertible_to<bool>;
};

template<typename F, typename Ret, typename... Args>
concept InvocableR = std::invocable<F, Args...>
                  && std::convertible_to<std::invoke_result_t<F, Args...>, Ret>;

template<typename T>
concept Observable = requires(T t) { /* .get() / value_type */ };
```

36 个概念集中在 `aria::` 命名空间（用户无需记忆实现命名空间），`Computed` 的构造函数上能看到典型消费：`requires std::convertible_to<std::invoke_result_t<Fn>, T>`，再加 static_assert 给出人类可读的错误信息（"Computed<T> requires T to be copyable…"）。

> 启示：concepts 的真正收益是**诊断质量**。把 concept 命名并集中，等于给编译器错误信息写了一份词汇表。

### 3.2 协程：自有 Task + 组合子，不为用新而用新

`modules/async/include/aria/async/task.hpp` 是自研惰性单次 `Task<T>`（异常存 promise，await 时重抛）。其上是组合子层：`when_all`、`with_timeout`（支持挂父 CancellationToken）、race/channel/retry、`VirtualTimeExecutor`（虚拟时钟——异步逻辑可确定性单测，这是框架级关怀）。

395 处协程使用 vs Mira 的 3809 处：量级差一个数量级，角色也不同——Aria 的协程是**应用编排工具**（表单异步校验、竞速、超时），Mira 的协程是**协议实现本体**。

### 3.3 `std::stop_token`：少量但关键

15 处。作为 `CancellationToken` 的底层语义来源之一，出现在超时/竞速/视图销毁取消链路上（cookbook 06/07 的两个配方就是围绕它设计的）。

### 3.4 为什么 0 处 `std::expected`：Loadable 四态是设计，不是妥协

2.0 评估文档的原文：

> `std::expected<T, Error>`：对**新的同步 API** 显式成功/失败有用。但既有 `Loadable<T>` 还表示 idle、loading、refreshing、stale 数据；它不能被两态结果替代。

一句话：UI 数据天然是多态状态机（空闲/加载中/刷新/过期/就绪），不是"成功或失败"二元。把错误模型硬塞进 `expected` 反而丢语义。配套设计见 `docs/reference/error-model.md`。**这是"标准库有≠该用"的决策样本**——评估表每个特性都问了同一个问题："它解决的是不是我们被证明存在的问题？"

### 3.5 为什么 0 处 `std::move_only_function` / `std::generator`：契约不同 + 工具链现实

- **`move_only_function`**：评估原文指出两点——Apple/Android 标准库不可用（2.0 时代）；且它**不提供 `inplace_function` 的固定容量、零堆分配契约**。Aria 需要后者（回调数量大、分配路径敏感），所以保留 `inplace_function`。
- **`generator`**：libc++ 缺口 + "它不替代异步 Task/执行器/取消"。Aria 有自己的 `generator.hpp` 同步生成器。
- **`function_ref`**：非拥有回调。其标准库对应物是 **C++26** 的 `std::function_ref`——所以 C++23 升级也消不掉这个自研组件（`function_ref.hpp` 头注释有同款说明）。

### 3.6 没采用的与没必要的

`std::format/print` 全库 0（框架不替消费者做日志/格式化选择）；deducing this、`if consteval`、`[[assume]]`、`std::mdspan` 等 0——领域不需要。同 Mira：无 C++20 模块。

## 4. Mira vs Aria：同一作者的两种 C++23 策略

这两个库放一起读，是理解"基线决策"的最佳对照组：

| 维度 | Mira（网络库） | Aria（应用框架） |
|---|---|---|
| 公共 API 暴露标准库新类型 | 激进：`Result=std::expected`、`AsyncStream` concept、`stop_token` 全进签名 | 保守：自有 `Loadable`/`inplace_function`/`function_ref`，签名不外泄新标准类型 |
| 下游是谁 | 协议/服务端开发者，可要求新工具链 | 六平台 App 开发者，工具链碎片化（尤其 Apple/NDK） |
| ABI 责任 | 库自洽，破坏可随主版本走 | 公共类型布局必须跨语言模式稳定 |
| `move_only_function` | 自研单实现（连 `std::` 版都不信任 feature 宏） | 自研 `inplace_function`（契约不同，非工具链问题） |
| 采用判据 | "能否让接口更诚实" | "是否解决被证明存在的问题 + 全目标工具链探针通过" |

**共同点**：都把概念命名、把决策写进文档（ARCHITECTURE.md / cpp23-evaluation.md），拒绝"为升级而升级"。

## 5. 工程启示

1. **特性探针 > 符合性表格**。Aria 2.0 那几张"实际编译+链接+运行"的探针表（含 Apple libc++.dylib 部署目标这种坑），比任何官方 status 页都接近真相。
2. **feature-test 宏可能撒谎**（NDK 宣称有 `move_only_function` 实际没有）。Mira 的答案是"单实现"，Aria 的答案是"等基线"。
3. **"标准库提供了"不等于"你该用"**。`expected` 在 Mira 是地基，在 Aria 被 `Loadable` 四态拒绝——分歧来自问题域，不来自品味。
4. **框架升级语言基线时，ABI 纪律先行**（2.0 评估第 2 条），公共头文件暴露的每个新类型都要想清楚"消费者用旧标准编译时看到什么"。
5. 文档即决策记录：两份设计授权文档（Mira 2026-09-23、Aria 2026-09-13）都把"为什么"钉在了时间线上，后人不用考古。
