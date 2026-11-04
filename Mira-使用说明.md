# Mira 使用说明

> 项目：[github.com/dqsjqian/Mira](https://github.com/dqsjqian/Mira) · MIT · C++23 强制基线
> 平台：Windows / macOS / Linux / iOS / Android

## 1. 它是什么

C++23 协程原生网络库。核心世界观一句话：**你 `co_await` 一个完成，库负责跨平台**。底层把 kqueue（macOS/iOS/BSD）、epoll（Linux/Android）、IOCP（Windows）三种异构 I/O 模型统一成一套完成式（completion-shaped）接口——协议代码不感知平台差异，甚至不感知套接字。

设计四原则（README 原文提炼）：

| 原则 | 含义 |
|---|---|
| 网络库，而非兼容层 | 独立设计，不以对齐任何既有 HTTP 库 API 为目标 |
| 等待完成，而非等待就绪 | `co_await read_some(buffer)` 返回读取结果；就绪/完成差异留在后端 |
| 组合，而非绑定 | 协议只认 `AsyncStream` 概念；TLS 不硬编码 HTTP，HTTP 不依赖 OpenSSL |
| 错误与边界说清楚 | `Result<T>` = `std::expected<T, std::error_code>`；取消、截止时间、资源上限是设计标准 |

## 2. 架构分层

```
composition       client / client_tls          应用驱动
                      │                              │
protocol  HTTP/1.1 · HTTP/2 · WS · SOCKS5      HTTP/3 / QUIC
          DNS/DoH · MQTT
                      │                              │
adapter          optional TLS                  path-aware datagrams
                      │                              │
transport          TCP / local                      UDP
                      └──────────────┬───────────────┘
core       EventLoop · Buffer · Task · TaskScope · Executor · LoopGroup
                              │
backend                kqueue · epoll · IOCP
```

四条依赖不变量由 `scripts/ci/check_layering.py` 静态检查：依赖只能向下；不许依赖宿主框架（不含 `aria/…`）；平台检测只有 `platform.hpp` 一个家（其余代码用 `MIRA_*` 宏）；协议模块不许 include OS 头文件。

## 3. 构建

要求 CMake ≥ 3.21 级别、`CMAKE_CXX_STANDARD=23`（配置期强制，低于 23 直接 `FATAL_ERROR`）。主要开关（详见仓库 `CMakeLists.txt` 与 `docs/RELEASES.md`）：

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DMIRA_ENABLE_TLS=ON
cmake --build build -j
ctest --test-dir build --output-on-failure
```

- `MIRA_ENABLE_TLS=ON`：启用 TLS 组件（链接 OpenSSL），产出 `client_tls`。
- 安装组件为 `client` / `client_tls`；基础版消费者不会发现 OpenSSL。
- 依赖：发布版通过 hash 固定的源码压缩包消费（见 `THIRD_PARTY_NOTICES.md`），HTTP/2、HTTP/3 走可选引擎（nghttp2、ngtcp2+nghttp3）。

## 4. 最小示例

### 4.1 TCP echo（整个库的世界观）

```cpp
Mira::Task<Mira::Result<void>>
echo_tcp(Mira::transport::tcp::Socket& socket) {
    std::array<std::byte, 4096> buffer{};
    for (;;) {
        auto read = co_await socket.read_some(buffer);   // kqueue/epoll/IOCP 都长这样
        if (!read) {
            if (read.error() == Mira::Errc::eof) co_return Mira::Result<void>{};
            co_return Mira::fail(read.error());
        }
        auto written = co_await Mira::write_all(
            socket, std::span<const std::byte>{buffer}.first(*read));
        if (!written) co_return Mira::fail(written.error());
    }
}
```

### 4.2 HTTP 服务（处理函数是模板自由函数，换 TLS 流代码不改）

```cpp
template<Mira::AsyncStream Stream>
Mira::Task<Mira::Result<void>> hello(
    const Mira::http::Request&,
    Mira::http::ResponseWriter<Stream>& writer,
    std::span<const std::byte>) {
    Mira::http::Response response;
    response.status = 200;
    response.headers.append("Content-Type", "text/plain; charset=utf-8");
    std::string_view body = "hello, Mira\n";
    co_return co_await writer.send(response, {
        reinterpret_cast<const std::byte*>(body.data()), body.size()});
}

// TCP： co_await Mira::http::serve_connection(socket, &hello<Mira::transport::tcp::Socket>);
// TLS：  co_await Mira::http::serve_connection(tls_stream, &hello<Mira::tls::Stream<tcp::Socket>>);
```

### 4.3 现成的例子程序

`examples/` 目录 26 个可直接编译运行的程序，是学习路径最省力的入口：

| 想看什么 | 跑这个 |
|---|---|
| 第一个连接 | `tcp_client.cpp` / `echo_server.cpp` |
| HTTP/1.1 服务端/客户端 | `hello_world_server.cpp` / `http1_client.cpp` / `tiny_file_server.cpp` |
| HTTPS | `https_managed_server.cpp` |
| HTTP/2 / HTTP/3 | `h2_prior_knowledge_server.cpp`、`h3_server.cpp`（及配套 client） |
| WebSocket | `ws_client.cpp` / `ws_autobahn_server.cpp`（Autobahn 兼容性报告在 CI） |
| SOCKS5 代理 | `socks5_client.cpp` / `socks5_server.cpp` |
| DNS over HTTPS | `doh_client.cpp` / `doh_server.cpp` |
| MQTT | `mqtt_client.cpp` |
| 多线程 loop | `loop_group_server.cpp` |

## 5. 错误模型

- `Result<T>` 就是 `std::expected<T, Mira::Error>`（`modules/core/include/mira/core/error.hpp:47`），错误侧携带 `std::error_code` 风格错误。
- 常用错误码 `Mira::Errc::eof`、`Mira::Errc::timed_out` 等；构造失败值用 `Mira::fail(err)`。
- 风格约定：返回值一律 `[[nodiscard]]` 风格的显式判断，`if (!read) { … }`。

## 6. 取消与截止时间

核心/TCP/HTTP 操作接受 `OperationOptions`（`modules/core/include/mira/core/operation.hpp:40`）：

```cpp
struct OperationOptions {
    std::stop_token stop{};      // 协作式取消；可在任意线程 request，取消投递回 loop 线程
    // + 绝对截止时间（超过即报 Errc::timed_out，选绝对时间而非时长，理由见源码注释）
};
```

注意语义边界：`stop()` 只是"停止泵送"的请求，不等于 I/O 取消；IOCP 上被取消的 read 可能丢字节，该连接不可复用。详见 `docs/ARCHITECTURE.md` 的验收标准表。

## 7. 模块地图

| 模块 | 职责 |
|---|---|
| `core` | EventLoop、Buffer、Task、TaskScope、Executor、LoopGroup、平台抽象 |
| `transport` | TCP / UDP / local 流的完成式实现 |
| `tls` | TLS 流（可选，`MIRA_ENABLE_TLS`），独立 loop 定时器，不绑 HTTP |
| `dns` | 系统 getaddrinfo（有界）+ DoH 映射 |
| `http` / `http2` / `http3` | HTTP/1.1 自研；H2 走 nghttp2；H3 走 ngtcp2+nghttp3 |
| `http_common` | 共享 HTTP 字段与 core-only 会话调度 |
| `ws` | WebSocket（含 Autobahn 报告） |
| `socks` | SOCKS5，只依赖 core，可跑在任意有界流上 |
| `mqtt` | MQTT 3.1.1/5.0 客户端 |
| `quic` | QUIC 传输（供 H3） |
| `client` / `client_tls` | 组合目标：HTTP + SOCKS5 + transport（+TLS） |

## 8. 和 Aria 的关系

Aria 的 HTTP/Web 适配器（`aria::adapters::http`）传输层就是 Mira：REST + SSE 服务由 Mira 托底，SSE 客户端不再消耗工作线程。Mira 侧保证永远不许 include `aria/…`，保持可独立使用。

## 9. 参考

- 架构与验收标准：`docs/ARCHITECTURE.md`
- 版本与发布消费：`docs/RELEASES.md`
- 协议依赖：`docs/PROTOCOL-DEPENDENCIES.md`
- 审计快照：`docs/AUDIT-2026-09-30.md`
