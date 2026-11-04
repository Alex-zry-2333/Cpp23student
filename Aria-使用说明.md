# Aria 使用说明

> 项目：[github.com/dqsjqian/Aria](https://github.com/dqsjqian/Aria) · MIT · C++23 强制基线（3.0 起）
> 平台：Windows / macOS / Linux / iOS / Android / Web

## 1. 它是什么

面向工业级跨平台软件的现代 C++ MVVM 框架：一套 C++ 核心驱动六大平台。核心理念一句话：**ViewModel 是纯 C++（不认识任何 UI 库），View 是各平台原生控件，中间由 `BindingEngine` 通过 `IViewAdapter` 接口连接——换平台只换适配器。**

响应式内核是 DAG（有向无环图）：

- `Property<T>` —— 可读写的状态节点；
- `Computed<T>` —— 只读派生节点，依赖在**首次求值时自动记录**（读到谁就把谁登记为上游），手写依赖清单是不必要的；
- `Effect` —— 副作用节点，监听一组节点变化后执行业务动作。

## 2. 构建

前置：Python（装 `requirements-build.txt`）。默认 Release + 测试：

```bash
python -m pip install -r requirements-build.txt
python -m forgedeps init /path/to/shared-dependencies
python scripts/build.py --build-dir build/flavors/release --config Release --test
```

纯 CMake 路径（显式选 C++23，其实默认已是 23）：

```bash
cmake -B build/flavors/cxx23 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_STANDARD=23
cmake --build build/flavors/cxx23 -j
ctest --test-dir build/flavors/cxx23 --no-tests=error --output-on-failure
```

依赖模型：无 submodule。首次解析下载最新稳定版，随后锁定在 `dependencies.json` 的版本+SHA256（含 Mira 1.0.0、nlohmann/json 3.12.0、doctest 2.5.3、OpenSSL 4.0.3）。离线/本地源码用 `-DARIA_PIN_MIRA_SOURCE_DIR=/path/to/Mira` 固定。

## 3. 在应用中使用（CMake 组件化）

```cmake
cmake_minimum_required(VERSION 3.21)
project(greeting LANGUAGES CXX)
find_package(aria 3.0 CONFIG REQUIRED COMPONENTS core)
add_executable(greeting main.cpp)
target_link_libraries(greeting PRIVATE aria::core)
```

- 组件按需请求：`COMPONENTS core` 不会拉 Qt / HTTP 依赖；要用适配器就加 `qt6` 或 `http`。
- 伞头文件 `aria/aria.hpp` 含核心 API；async 与平台适配器有各自头文件与 CMake target。
- 安装：`cmake --install build/flavors/release --prefix "$PWD/aria-install"`，消费方用 `CMAKE_PREFIX_PATH` 指向它。

## 4. 最小示例：AA 制账单

**ViewModel（纯 C++，命令行可测，所有平台共用）：**

```cpp
struct BillViewModel {
    aria::Property<double> bill{100.0};
    aria::Property<int>    people{2};

    aria::Computed<double> per_person{[this] {
        return bill.get() / people.get();   // 首次求值自动登记 bill、people 为依赖
    }};
};
```

**View 侧接线（Qt6；界面本身照旧在 Qt Designer 里画，C++ 只负责"把已有控件交给引擎"）：**

```cpp
auto adapter = std::make_shared<aria::adapters::qt6::QtAdapter>();
aria::binding::BindingEngine engine{adapter};

BillViewModel vm;
aria::adapters::qt6::QtView label_view{real_label};   // 包住拖出来的 QLabel
engine.bind_text_projected(vm.per_person, label_view,
    [](double v) { return std::format("¥{:.2f}", v); });
```

三步永远一样：① 造平台适配器 → ② 用它造 `BindingEngine` → ③ 把控件与 Property 绑上。UIKit/AppKit/JNI 适配器同构。

## 5. 异步能力（`aria::async` 模块）

| 组件 | 用途 |
|---|---|
| `Task<T>` | 惰性单次 awaitable（C++20 协程，C++23 基线下运行） |
| `when_all(Task...)` | 并发聚合 |
| `with_timeout(...)` | 超时包裹（可挂父 CancellationToken） |
| `CancellationToken` | 协作式取消 |
| `VirtualTimeExecutor` | 虚拟时钟执行器，异步逻辑的确定性单测 |
| `channel`、`retry`、`race` 组合子、`async_command*` | 异步命令封装、重试、竞速 |

典型场景（cookbook 有完整配方）：表单异步校验规则、下拉刷新+无限滚动、跨字段联动校验、主题/语言热切换、视图销毁时取消未完成任务。

## 6. HTTP/Web 适配器与 Mira

`aria::adapters::http` 是浏览器端适配器：REST + SSE 协议（版本 2），其传输层就是 **Mira**（3.0 从 cpp-httplib 迁来，详见 `docs/rfc/0001-http-adapter.md` 与 `docs/migration-3.0.md`）。迁移后：

- SSE 客户端不再消耗工作线程，`max_sse_clients` 成为唯一并发上限（默认 64）；
- 静态文件由适配器直接服务（`index.html` 默认、按扩展名 Content-Type、拒绝目录穿越）；
- bind 地址必须数字形式，`"localhost"` 映射到 IPv4 环回；
- TLS 需 `ARIA_HTTP_ENABLE_TLS=ON` + OpenSSL 3+，`tls_ca_file` 经 Mira 强制客户端证书校验，无 insecure 旁路。

## 7. 还能做什么（速览）

- **集合管线**：`observable_list` 及派生（sorted/filtered/paged/distinct/mapped/grouped），增量 diff 契约见 `docs/reference/list-diff-contract.md`。
- **表单与验证**：`validator`、同步/异步规则、跨字段规则（cookbook 01/02）。
- **诊断与生命周期**：`docs/reference/diagnostics.md`、`lifecycle.md`；错误模型见 `error-model.md`（注意：不用 `std::expected`，自有四态 `Loadable<T>`，理由见 C++23 特性分析 §3.4）。

## 8. 学习路径（官方资源，质量极高）

| 资源 | 内容 |
|---|---|
| [AriaTutorial](https://github.com/dqsjqian/AriaTutorial) | 20 章中英双语渐进教程，每章配**可编译运行的最小 demo**，代码块与 demo 源文件逐字一致、输出为真实 stdout 并由脚本校验 |
| [AriaTools](https://github.com/dqsjqian/AriaTools) | 旗舰跨平台示例：同一份 C++ ViewModel 驱动 Qt、iOS、Android、Web 四端 |
| `docs/cookbook/` | 8 个实战配方（表单、列表、超时竞速、自定义适配器等） |
| `docs/guide/` | reactive-core / binding / validation / navigation / diagnostics |
| `docs/reference/` | api-style、error-model、lifecycle、performance、list-diff-contract |

## 9. 3.0 迁移要点（2.x 用户）

见 `docs/migration-3.0.md`：C++23 强制（GCC ≥ 14、Clang ≥ 19 / AppleClang 21、MSVC v143）；HTTP 适配器 `native_server()` 逃生舱移除，自定义 REST 路由改 `register_command()`；第三方依赖从 vendored 改为 hash 固定下载。

## 10. 参考

- 架构：`docs/architecture.md` · 入门：`docs/getting-started.md` · C++23 评估史：`docs/cpp23-evaluation.md`（2.0 历史文档）
