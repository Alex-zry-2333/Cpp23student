# Mira & Aria 项目分析

> 分析对象：[dqsjqian/Mira](https://github.com/dqsjqian/Mira) 与 [dqsjqian/Aria](https://github.com/dqsjqian/Aria)（MIT，C++23 基线）。
> 源码快照：`repos/Mira`、`repos/Aria`（shallow clone，分析日期 2026-11-04）。
> 两者关系：**Mira 是协程网络库，Aria 的 HTTP/Web 适配器以 Mira 为传输层**；Mira 可独立使用，不依赖 Aria。

## 文档索引

| 文档 | 内容 |
|---|---|
| [Mira-使用说明.md](Mira-使用说明.md) | Mira 网络库：定位、架构、构建、TCP/HTTP 最小示例、错误模型、取消机制、模块地图 |
| [Mira-C++23特性分析.md](Mira-C++23特性分析.md) | Mira 的 C++23 特性使用清单与代码证据（协程/`std::expected`/concepts/`stop_token` 等） |
| [Aria-使用说明.md](Aria-使用说明.md) | Aria MVVM 框架：响应式核心、绑定引擎、六大平台适配器、异步模块、构建与消费方式 |
| [Aria-C++23特性分析.md](Aria-C++23特性分析.md) | Aria 的 C++23 采用策略（含 2.0→3.0 评估史）、特性清单、与 Mira 的策略对比 |

## 30 秒总览

**Mira** — "传输为基，协议其上"：一套完成式 I/O 接口统一 kqueue / epoll / IOCP，协议族覆盖 TCP、UDP、TLS、WebSocket、HTTP/1.1、HTTP/2、QUIC/HTTP/3、SOCKS5、DoH、MQTT。协议只认 `AsyncStream` 概念，可随意组合（TLS 不硬编码 HTTP，HTTP 不依赖 OpenSSL）。

**Aria** — "一套 C++ 核心，六大平台"（Windows / macOS / Linux / iOS / Android / Web）：ViewModel 是纯 C++ 响应式 DAG（`Property` / `Computed` / `Effect`），View 用各平台原生控件编写，`BindingEngine` 通过 `IViewAdapter` 接口接线——换平台只换适配器，ViewModel 一行不改。

## 如何更新本分析

```bash
cd repos/Mira && git pull --ff-only && cd ../..
cd repos/Aria && git pull --ff-only && cd ../..
```

然后按各文档末尾的"统计口径"章节重新跑 grep 即可复核数据。
