# 跨屏幕文件传输功能设计方案

## 目录

1. [概述](#1-概述)
2. [现状分析](#2-现状分析)
3. [实现途径评估](#3-实现途径评估)
4. [性能分析](#4-性能分析)
5. [详细设计](#5-详细设计)
6. [交互逻辑与时序图](#6-交互逻辑与时序图)
7. [同主机本地优化](#7-同主机本地优化)
8. [迭代计划](#8-迭代计划)
9. [文件清单](#9-文件清单)
10. [检查清单](#10-检查清单)

---

## 1. 概述

### 1.1 功能目标

在 DeskFlow 现有鼠标键盘共享、剪贴板共享的基础上，增加跨屏幕文件复制粘贴功能。用户可以在一个屏幕上复制文件，移动鼠标到另一个屏幕后粘贴，实现无缝的文件传输体验。

### 1.2 设计原则

1. **渐进增强**: 基于现有的剪贴板共享架构扩展
2. **性能优先**: 同主机场景走系统原生剪贴板，避免不必要的网络传输
3. **用户体验**: 提供进度显示、取消功能、接收确认
4. **安全可控**: 用户可配置是否启用、文件大小限制、默认保存位置
5. **双向传输**: 支持主屏幕到从屏幕、从屏幕到主屏幕、从屏幕到从屏幕

### 1.3 核心特性

| 特性 | 描述 |
|------|------|
| 双向传输 | 主→从、从→主、从→从（经 Server 中转） |
| 分块传输 | 512KB 分块，支持大文件（最高 2GB+） |
| 进度显示 | 大文件显示进度条和预计剩余时间 |
| 取消支持 | 传输过程中可取消，清理临时文件 |
| 本地优化 | 同主机内使用系统原生剪贴板 |
| 配置灵活 | 可配置启用/禁用、文件大小限制、默认保存目录 |

---

## 2. 现状分析

### 2.1 现有架构

DeskFlow 采用主从架构：

```
┌─────────────────────────────────────────────────────────────────┐
│                         DeskFlow 架构                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│         ┌─────────────┐                                         │
│         │   Server    │  Primary Screen (主屏幕)                 │
│         │   (主进程)   │                                         │
│         └──────┬──────┘                                         │
│                │                                                │
│      ┌─────────┼─────────┐                                      │
│      │         │         │                                      │
│      ▼         ▼         ▼                                      │
│  ┌──────┐  ┌──────┐  ┌──────┐                                  │
│  │Client│  │Client│  │Client│  Secondary Screens (从屏幕)        │
│  └──────┘  └──────┘  └──────┘                                  │
│                                                                 │
│  现有功能:                                                       │
│  - 鼠标/键盘事件共享                                             │
│  - 剪贴板文本/HTML/图片共享                                      │
│  - TLS 加密传输                                                  │
│  - Socket 多路复用                                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 现有剪贴板共享流程

```
用户复制 → grabClipboard → Server → setClipboard → 目标屏幕粘贴
```

### 2.3 现有协议支持

协议版本当前为 **1.8**，v1.5 已定义文件传输消息但未实现：

| 消息码 | 方向 | 说明 | 状态 |
|--------|------|------|------|
| `kMsgDFileTransfer` (DFTR) | 双向 | 文件传输数据块 | 已定义，未实现 |
| `kMsgDDragInfo` (DDRG) | 双向 | 拖拽信息 | 已定义，未实现 |

协议定义位置: `src/lib/deskflow/ProtocolTypes.h:10047-10049`

### 2.4 现有代码问题

`ClientProxy1_5.cpp` 中文件传输方法均为空实现：

```cpp
void ClientProxy1_5::sendDragInfo(uint32_t, const char*, size_t) {
    // do nothing
}

void ClientProxy1_5::fileChunkSending(uint8_t, char*, size_t) {
    // do nothing
}

void ClientProxy1_5::fileChunkReceived() const {
    // do nothing
}

void ClientProxy1_5::dragInfoReceived() const {
    // do nothing
}
```

### 2.5 关键代码位置

| 组件 | 文件 |
|------|------|
| 协议定义 | `lib/deskflow/ProtocolTypes.h` |
| 剪贴板接口 | `lib/deskflow/IClipboard.h` |
| 剪贴板分块 | `lib/deskflow/ClipboardChunk.h/cpp` |
| 流分块 | `lib/deskflow/StreamChunker.cpp` |
| 客户端代理 | `lib/server/ClientProxy1_5.cpp` |
| Socket 多路复用 | `lib/net/SocketMultiplexer.h/cpp` |
| 安全传输 | `lib/net/SecureSocket.h/cpp` |

### 2.6 现有协议常量

```cpp
// ProtocolTypes.h
static constexpr uint32_t PROTOCOL_MAX_MESSAGE_LENGTH = 4 * 1024 * 1024;  // 4MB
static constexpr uint32_t PROTOCOL_MAX_STRING_LENGTH = 1024 * 1024;      // 1MB

// StreamChunker.cpp
static const size_t g_chunkSize = 512 * 1024;  // 512KB
```

---

## 3. 实现途径评估

### 3.1 方案对比

#### 方案 A：复用剪贴板架构（推荐）

**实现方式**：
- 定义新的 MIME 类型 `application/x-deskflow-file`
- 扩展 ClipboardChunk 支持文件元数据（文件名、大小）
- 平台层检测文件复制/拖拽事件
- 复用现有分块传输机制

**优点**：
- 可利用现有的剪贴板共享配置和 UI
- 协议成熟，支持断点续传
- 客户端处理逻辑统一
- 实现工作量较小

**缺点**：
- 需要扩展剪贴板格式
- 大文件可能影响剪贴板性能

#### 方案 B：独立文件传输通道

**实现方式**：
- 实现 `sendDragInfo()` 和 `fileChunkSending()` 方法
- 建立独立的传输会话
- 添加文件接收确认机制

**优点**：
- 独立于剪贴板，互不干扰
- 可支持更复杂的传输控制

**缺点**：
- 需要新增协议消息处理
- 重复造轮子（剪贴板已有成熟方案）
- 实现工作量大

### 3.2 推荐方案

**选择方案 A**，理由：
1. 复用现有架构，开发成本低
2. 剪贴板已有分块传输机制，直接可用
3. 用户心智模型一致（复制粘贴）
4. 后续迭代空间大（可随时拆分为独立通道）

### 3.3 实现路径

```
1. 协议层: 扩展消息格式，添加方向、取消等字段
2. 传输层: 复用 StreamChunker/ClipboardChunk
3. 平台层: 检测文件复制/拖拽事件
4. 文件层: 实现文件读写抽象
5. GUI 层: 进度对话框、接收确认
6. 优化层: 同主机本地剪贴板优化
```

---

## 4. 性能分析

### 4.1 网络传输架构

```
┌─────────────────────────────────────────────────────────────────┐
│                    网络传输架构                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────────┐      TLS 加密      ┌──────────────────┐      │
│   │  应用数据     │ ─────────────────▶│  SecureSocket    │      │
│   │  (文件块)     │                   │  (OpenSSL)       │      │
│   └──────────────┘                   └────────┬─────────┘      │
│                                               │                 │
│                                      ┌────────▼─────────┐       │
│                                      │  SocketMultiplxr │       │
│                                      │  (独立线程)       │       │
│                                      └────────┬─────────┘       │
│                                               │                 │
│                                      ┌────────▼─────────┐       │
│                                      │  TCPSocket       │       │
│                                      │  (可靠传输)       │       │
│                                      └──────────────────┘       │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 性能指标对比

| 指标 | 剪贴板（现有） | 文件传输（预计） | 影响分析 |
|------|---------------|-----------------|---------|
| **单条消息大小** | ≤ 32KB | ≤ 4MB（协议上限） | 文件传输单消息大 100 倍 |
| **分块大小** | 512KB | 512KB | 一致 |
| **消息频率** | 低（用户触发） | 高（批量分块） | 频率增加 10-100 倍 |
| **带宽占用** | KB/s 级别 | MB/s 级别 | 带宽增加 100-1000 倍 |
| **TLS 开销** | 可忽略 | 显著 | 加密大文件时 CPU 增加 |
| **内存占用** | 低 | 高（需缓冲） | 需 512KB-1MB 缓冲池 |
| **传输延迟** | < 10ms | 100ms-数秒 | 大文件时延明显增加 |

### 4.3 传输时间预估（千兆网）

| 文件大小 | 预计时间 | 说明 |
|----------|----------|------|
| 1 KB | ~10 ms | 几乎瞬间 |
| 100 KB | ~50 ms | 快速 |
| 1 MB | ~100 ms | 快速 |
| 10 MB | ~800 ms | 不到 1 秒 |
| 100 MB | ~7 秒 | 可接受 |
| 1 GB | ~65 秒 | 需显示进度 |

### 4.4 性能瓶颈分解

```
文件传输性能瓶颈分解：

┌────────────────────────────────────────────────────────────────┐
│  发送端延迟组成                                                 │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  文件读取   │████████│  磁盘 I/O  (机械硬盘: 50-100MB/s)       │
│  缓冲处理   │██│       CPU 拷贝 (内存带宽: 10-50GB/s)          │
│  TLS 加密   │██████│   OpenSSL AES-NI (约 500MB/s per core)    │
│  网络发送   │██│       千兆网: ~100MB/s                        │
│                                                                 │
│  总计: 1GB 文件约 2-5 秒（瓶颈在磁盘和网络）                     │
└────────────────────────────────────────────────────────────────┘
```

### 4.5 对现有功能的影响

| 影响项 | 影响程度 | 缓解措施 |
|--------|---------|---------|
| **鼠标/键盘延迟** | 低 | 独立 SocketMultiplexer 线程，互不阻塞 |
| **剪贴板共享** | 中 | 传输大文件时暂停剪贴板或分级传输 |
| **UI 响应** | 中 | 异步传输，GUI 显示进度条 |
| **内存压力** | 中 | 固定大小缓冲池，限制并发传输数 |
| **网络带宽** | 高 | 用户可配置带宽上限；压缩可选项 |

### 4.6 优先级调度

```
┌─────────────────────────────────────────────────────────────────┐
│  SocketMultiplexer 消息优先级                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  高优先级 (立即处理):                                           │
│    - 键盘/鼠标事件 (DKDN, DKUP, DMMV...)                        │
│    - 屏幕切换 (CINN, COUT)                                      │
│    - Keep-alive (CALV)                                          │
│                                                                 │
│  中优先级 (低负载时处理):                                       │
│    - 剪贴板数据 (DCLP)                                          │
│    - 文件确认 (DFCK)                                            │
│                                                                 │
│  低优先级 (空闲时处理):                                         │
│    - 文件数据块 (DFTR)                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.7 文件大小限制

| 限制项 | 值 | 说明 |
|--------|-----|------|
| **单文件大小** | 2GB | 建议限制，32位系统兼容 |
| **单次传输总大小** | 4GB | 内存缓冲限制 |
| **文件数量** | 100 | DDRG 消息大小限制 |
| **文件名长度** | 255 字符 | 跨平台兼容 |
| **分块大小** | 512KB | 与剪贴板一致 |
| **协议消息上限** | 4MB | PROTOCOL_MAX_MESSAGE_LENGTH |

---

## 5. 详细设计

### 5.1 协议设计

#### 5.1.1 消息类型

| 消息码 | 方向 | 格式 | 说明 |
|--------|------|------|------|
| `DDRG` | 双向 | 见下方 | 拖拽/复制信息 |
| `DFTR` | 双向 | 见下方 | 文件传输数据块 |
| `DCAN` | 双向 | `%1i%s` | 取消传输 |

#### 5.1.2 DDRG 消息（拖拽/复制信息）

```
Format: "%1i%1i%2i%s%s"
Size:   1 + 1 + 2 + 变长 + 变长

字段说明:
┌──────┬──────┬──────┬──────────┬──────────┐
│偏移   │大小   │类型   │名称       │说明       │
├──────┼──────┼──────┼──────────┼──────────┤
│ 0    │ 1    │uint8 │direction │传输方向    │
│ 1    │ 1    │uint8 │initiator │发起方      │
│ 2    │ 2    │uint16│fileCount │文件数量    │
│ 4    │变长  │string│paths     │文件路径列表 │
│变长  │变长  │string│saveDir   │默认保存目录 │
└──────┴──────┴──────┴──────────┴──────────┘

示例: 2 个文件，从主屏幕到从屏幕
"DDRG\x00\x00\x02/path/a.txt\x00/path/b.pdf\x00"
```

#### 5.1.3 DFTR 消息（文件传输数据块）

```
Format: "%1i%4I%4I%1i%1i%s"
Size:   1 + 4 + 4 + 1 + 1 + 变长

字段说明:
┌──────┬──────┬──────┬──────────┬──────────┐
│偏移   │大小   │类型   │名称       │说明       │
├──────┼──────┼──────┼──────────┼──────────┤
│ 0    │ 1    │uint8 │mark      │块类型     │
│ 1    │ 4    │uint32│sequence  │序列号     │
│ 5    │ 4    │uint32│chunkSize │块大小     │
│ 9    │ 1    │uint8 │flags     │标志       │
│ 10   │ 1    │uint8 │direction │传输方向   │
│ 11   │变长  │string│data      │数据       │
└──────┴──────┴──────┴──────────┴──────────┘

mark 块类型:
┌───────────┬───────┬─────────────────────┐
│值         │名称    │说明                 │
├───────────┼───────┼─────────────────────┤
│ 1         │DataStart│开始 (含文件大小)    │
│ 2         │DataChunk│数据块               │
│ 3         │DataEnd │结束                 │
│ 4         │Cancel  │取消请求             │
└───────────┴───────┴─────────────────────┘

flags 标志位:
┌───────┬─────────────────────────────────┐
│位     │说明                             │
├───────┼─────────────────────────────────┤
│ bit 0 │ 压缩 (1=启用)                   │
│ bit 1 │ 校验 (1=启用 MD5)               │
└───────┴─────────────────────────────────┘

示例: 开始传输，文件大小 1048576 字节
"DFTR\x01\x00\x00\x00\x00\x00\x10\x00\x00\x00\x00"
```

#### 5.1.4 DCAN 消息（取消传输）

```
Format: "%1i%s"
Size:   1 + 变长

字段说明:
┌──────┬──────┬──────┬──────────┬──────────┐
│偏移   │大小   │类型   │名称       │说明       │
├──────┼──────┼──────┼──────────┼──────────┤
│ 0    │ 1    │uint8 │reason    │取消原因    │
│ 1    │变长  │string│message   │可选消息    │
└──────┴──────┴──────┴──────────┴──────────┘

reason 取消原因:
┌───────────┬─────────────────────────────┐
│值         │说明                         │
├───────────┼─────────────────────────────┤
│ 0         │用户取消                      │
│ 1         │磁盘空间不足                  │
│ 2         │读取错误                      │
│ 3         │写入错误                      │
│ 4         │协议错误                      │
│ 5         │超时                          │
└───────────┴─────────────────────────────┘
```

#### 5.1.5 枚举定义

```cpp
enum class TransferDirection : uint8_t {
    PrimaryToSecondary = 0,   // 主 → 从
    SecondaryToPrimary = 1,   // 从 → 主
    SecondaryToSecondary = 2  // 从 → 从
};

enum class TransferInitiator : uint8_t {
    Server = 0,   // Server 发起
    Client = 1    // Client 发起
};

enum class TransferMark : uint8_t {
    DataStart = 1,   // 开始 (含文件大小)
    DataChunk = 2,   // 数据块
    DataEnd = 3,     // 结束
    Cancel = 4,      // 取消请求
};

enum class CancelReason : uint8_t {
    UserCanceled = 0,
    DiskFull = 1,
    ReadError = 2,
    WriteError = 3,
    ProtocolError = 4,
    Timeout = 5
};

enum class TransferState : uint8_t {
    Idle = 0,
    Initializing,
    Transferring,
    Completed,
    Canceled,
    Error
};

enum class LocalCopyBehavior {
    AutoDetect,      // 自动检测，优先使用本地剪贴板
    AlwaysLocal,     // 总是使用本地剪贴板（需同主机）
    AlwaysTransfer,  // 总是通过 DeskFlow 传输
    AskUser         // 每次询问用户
};
```

### 5.2 状态机设计

#### 5.2.1 单传输状态机

```
                    ┌─────────────────────────────────────┐
                    │         文件传输状态机               │
                    └─────────────────────────────────────┘

    ┌─────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
    │  空闲   │────▶│  初始化     │────▶│  传输中     │────▶│  完成/错误  │
    │  IDLE   │     │  INIT       │     │  TRANSFER   │     │  DONE/ERR   │
    └─────────┘     └─────────────┘     └─────────────┘     └─────────────┘
         ▲                                          │
         │                                          │
         │              ┌─────────────┐              │
         │              │  取消/错误   │◀─────────────┘
         └──────────────│  CANCEL     │              │
                        └─────────────┘


状态说明:
┌─────────────┬────────────────────────────────────────────────────┐
│ IDLE        │ 等待用户触发，无传输活动                            │
├─────────────┼────────────────────────────────────────────────────┤
│ INIT        │ 已发送 DDRG（文件列表），等待客户端确认              │
├─────────────┼────────────────────────────────────────────────────┤
│ TRANSFER    │ 正在传输 DFTR 消息块                               │
├─────────────┼────────────────────────────────────────────────────┤
│ DONE        │ 所有块传输完成，发送确认                            │
├─────────────┼────────────────────────────────────────────────────┤
│ CANCEL      │ 用户取消或传输错误，清理资源                        │
└─────────────┴────────────────────────────────────────────────────┘
```

#### 5.2.2 取消状态机

```
                              ┌─────────────────────────────────┐
                              │         取消状态机              │
                              └─────────────────────────────────┘

        ┌─────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
        │  空闲   │────▶│  初始化     │────▶│  传输中     │────▶│  完成/错误  │
        │  IDLE   │     │  INIT       │     │  TRANSFER   │     │  DONE/ERR   │
        └─────────┘     └─────────────┘     └─────────────┘     └─────────────┘
             │                  │                  │                   ▲
             │                  │                  │                   │
             │                  │         ┌────────┴────────┐          │
             │                  │         │                 │          │
             │                  │         ▼                 ▼          │
             │                  │   ┌───────────┐   ┌───────────┐      │
             │                  │   │  发送取消  │   │  接收取消  │      │
             │                  │   │CANCEL_SEND│   │CANCEL_RECV│      │
             │                  │   └─────┬─────┘   └─────┬─────┘      │
             │                  │         │               │            │
             │                  │         ▼               ▼            │
             │                  │   ┌───────────────────────────┐      │
             │                  │   │      清理资源             │      │
             │                  │   │      通知用户             │      │
             │                  │   └───────────────────────────┘      │
             │                  │                                        │
             │                  ▼                                        │
             │   ◀──────────────────────────────────────────────────────┘
             │
             ▼
        ┌─────────┐
        │  清理   │
        │  CLEAN  │
        └─────────┘
```

#### 5.2.3 多客户端并发状态管理

```
┌─────────────────────────────────────────────────────────────────┐
│               多客户端并发传输状态                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Server TransferManager:                                        │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │                    TransferManager                        │ │
│  │                                                           │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │  m_activeTransfers: Map<clientId, TransferState>    │  │ │
│  │  │                                                     │  │ │
│  │  │  {                                                   │  │ │
│  │  │    "client-a": { direction: S→C, progress: 45% },   │  │ │
│  │  │    "client-b": { direction: C→S, progress: 12% },   │  │ │
│  │  │    "client-c": { direction: C→C, progress: 0% }     │  │ │
│  │  │  }                                                   │  │ │
│  │  │                                                     │  │ │
│  │  └─────────────────────────────────────────────────────┘  │ │
│  │                                                           │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                 │
│  限制:                                                          │
│  - 单客户端单传输: 1 个                                          │
│  - 全局并发传输: 最多 2 个（避免带宽竞争）                        │
│  - 跨客户端传输: 需等待前一个完成                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.3 核心类设计

#### 5.3.1 FileTransferManager

```cpp
class FileTransferManager : public QObject {
    Q_OBJECT
    
public:
    void sendFiles(const QString &targetScreen, const QStringList &files);
    void sendFilesToAll(const QStringList &files);
    void cancelTransfer(const QString &transferId);
    void cancelAllTransfers();
    
signals:
    void sendStarted(const QString &target, const QStringList &files);
    void sendProgress(const QString &target, qint64 current, qint64 total);
    void sendCompleted(const QString &target);
    void sendFailed(const QString &target, const QString &error);
    void receiveRequested(const QString &sender, const QStringList &files, qint64 totalSize);
    void receiveProgress(const QString &sender, qint64 current, qint64 total);
    void receiveCompleted(const QString &sender, const QStringList &savedPaths);
    
private:
    struct TransferState {
        QString id;
        QString peerName;
        QStringList files;
        TransferDirection direction;
        qint64 totalSize = 0;
        qint64 transferred = 0;
        QString saveDir;
        std::unique_ptr<QFile> currentFile;
    };
    
    QMap<QString, TransferState> m_activeTransfers;
    QMutex m_transferMutex;
};
```

#### 5.3.2 FileReceiver

```cpp
class FileReceiver : public QObject {
    Q_OBJECT
    
public:
    void startReceive(const QString &sender, const QStringList &files, qint64 totalSize);
    void accept(const QString &saveDir);
    void reject();
    void cancel();
    
signals:
    void progress(qint64 current, qint64 total);
    void completed(const QStringList &paths);
    void failed(const QString &error);
    void canceled();
    
private:
    void writeChunk(const QByteArray &data);
    void renameToFinalName();
    void cleanup();
    
    QString m_sender;
    QStringList m_files;
    qint64 m_totalSize = 0;
    qint64 m_receivedBytes = 0;
    QString m_saveDir;
    QString m_tempFilePath;
    std::unique_ptr<QFile> m_tempFile;
};
```

#### 5.3.3 LocalFileDetector

```cpp
class LocalFileDetector {
public:
    static bool isLocalFile(const QString &path) {
        // Windows: 检查盘符 (C:\, D:\, etc.)
        if (QOperatingSystemVersion::currentType() == QOperatingSystemVersion::Windows) {
            static QRegularExpression re("^[A-Za-z]:[/\\\\]");
            return re.match(path).hasMatch();
        }
        
        // macOS: 检查是否在 /Volumes 之外
        if (QSysInfo::productType() == "macos") {
            return !path.startsWith("/Volumes/");
        }
        
        // Linux: 检查常见本地目录
        static QStringList localPrefixes = {
            "/home/", "/tmp/", "/var/", "/usr/", "/opt/"
        };
        
        for (const QString &prefix : localPrefixes) {
            if (path.startsWith(prefix)) {
                return true;
            }
        }
        
        // 检查网络路径
        static QStringList networkPrefixes = {
            "smb://", "nfs://", "ssh://", "//", "\\\\"
        };
        
        for (const QString &prefix : networkPrefixes) {
            if (path.startsWith(prefix)) {
                return false;
            }
        }
        
        return true;
    }
    
    static bool isSameHost(const QString &peerHostname) {
        return getLocalHostname().compare(peerHostname, Qt::CaseInsensitive) == 0;
    }
    
private:
    static QString getLocalHostname();
};
```

### 5.4 配置项设计

```cpp
struct FileTransferSettings {
    bool enableFileTransfer = true;           // 启用文件传输
    LocalCopyBehavior localBehavior = LocalCopyBehavior::AutoDetect;  // 本地行为
    QString defaultSaveDir;                   // 默认保存目录
    bool promptForSaveLocation = true;        // 每次询问保存位置
    int maxConcurrentTransfers = 2;           // 最大并发传输数
    bool enableCompression = true;            // 启用压缩
    bool enableChecksum = false;              // 启用校验
    bool showProgress = true;                 // 显示进度
    bool allowCancel = true;                  // 允许取消
    bool notifyOnComplete = true;             // 完成通知
};
```

---

## 6. 交互逻辑与时序图

### 6.1 场景 A：主屏幕 → 从屏幕（复制粘贴）

```
┌─────────┐      ┌─────────┐      ┌─────────┐      ┌─────────┐
│  用户   │      │  Screen │      │ Server  │      │  Screen │
│         │      │  (Primary)│     │         │      │(Secondary)│
└────┬────┘      └────┬────┘      └────┬────┘      └────┬────┘
     │                │                │                │
     │ 1.选择文件+复制 │                │                │
     │───────────────▶│                │                │
     │                │                │                │
     │                │ 2.grabClipboard()               │
     │                │◀───────────────│                │
     │                │                │                │
     │                │ 3.ClipboardGrabbed               │
     │                │───────────────▶│                │
     │                │                │                │
     │                │                │ 4.检测文件格式  │
     │                │                │                │
     │                │                │ 5.DDRG (文件列表)│
     │                │                │───────────────▶│
     │                │                │                │
     │                │                │                │ 6.解析文件列表
     │                │                │                │
     │                │                │                │ 7.显示接收确认
     │                │                │                │◀───────
     │                │                │                │
     │                │                │                │ 8.用户确认
     │                │                │                │
     │                │                │                │ 9.打开保存路径
     │                │                │                │   对话框
     │                │                │                │ 10.DFCK (确认)
     │                │                │                │◀───────
     │                │                │◀───────────────│
     │                │                │                │
     │                │                │ 11.读取文件    │
     │                │                │ 12.分块        │
     │                │                │                │
     │                │                │ 13.DFTR[开始]  │
     │                │                │───────────────▶│
     │                │                │                │
     │                │                │                │ 14.创建临时文件
     │                │                │                │
     │                │                │ 15.DFTR[块1]   │
     │                │                │───────────────▶│
     │                │                │                │
     │                │                │                │ 16.写入磁盘
     │                │                │                │
     │                │                │ 17.DFTR[块2]   │
     │                │                │───────────────▶│
     │                │                │                │
     │                │                │                │ ... (循环)
     │                │                │                │
     │                │                │ N.DFTR[结束]   │
     │                │                │───────────────▶│
     │                │                │                │
     │                │                │                │ N+1.重命名文件
     │                │                │                │
     │                │                │                │ N+2.更新剪贴板
     │                │                │                │   (文件路径)
     │                │                │                │
     │                │                │ N+3.DFCK(完成) │
     │                │                │◀───────────────│
     │                │                │                │
     │                │                │ 清理资源        │
     │                │                │                │
     │                │                │                │ 通知用户完成
     │                │                │                │◀───────
     │                │                │                │
```

### 6.2 场景 B：从屏幕 → 主屏幕

```
┌─────────┐      ┌─────────┐      ┌─────────┐      ┌─────────┐
│  用户   │      │ Screen  │      │ Server  │      │ Screen  │
│         │      │(Primary)│      │         │      │(Second A)│
└────┬────┘      └────┬────┘      └────┬────┘      └────┬────┘
     │                │                │                │
     │ 1.在从屏幕选择文件+复制          │                │
     │────────────────────────────────▶│                │
     │                │                │                │
     │                │ 2.DDRG (从→主) │
     │                │◀───────────────│                │
     │                │                │                │
     │                │ 3.显示接收确认  │                │
     │◀───────────────│                │                │
     │                │                │                │
     │ 4.确认保存位置  │                │                │
     │───────────────▶│                │                │
     │                │                │                │
     │                │ 5.DFCK[确认]    │                │
     │                │───────────────▶│                │
     │                │                │                │
     │                │                │ 6.读取文件     │
     │                │                │ 7.分块         │
     │                │                │                │
     │                │                │ 8.DFTR[块1]    │
     │                │                │───────────────▶│
     │                │                │                │
     │                │                │ ...           │
     │                │                │                │
     │                │                │ N.DFTR[结束]  │
     │                │                │───────────────▶│
     │                │                │                │
     │                │                │                │ 9.写入磁盘
     │                │                │                │
     │                │                │                │ 10.DFCK[完成]
     │                │                │◀───────────────│
     │                │                │                │
     │                │                │ 11.通知发送方   │
     │                │◀───────────────│                │
     │                │                │                │
     │                │ 12.通知用户完成 │                │
     │◀───────────────│                │                │
```

### 6.3 场景 C：取消传输

```
┌─────────┐      ┌─────────┐      ┌─────────┐
│  用户   │      │  Manager│      │  Server │
└────┬────┘      └────┬────┘      └────┬────┘
     │                │                │
     │ 点击取消        │                │
     │───────────────▶│                │
     │                │                │
     │                │ 1.确认对话框    │
     │◀───────────────│                │
     │                │                │
     │ 确认取消        │                │
     │───────────────▶│                │
     │                │                │
     │                │ 2.发送 DFTR[Cancel]│
     │                │─────────────────▶│
     │                │                │
     │                │                │ 3.清理临时文件
     │                │                │
     │                │                │ 4.发送 DFCK[Ack]
     │                │◀────────────────│
     │                │                │
     │                │ 5.更新状态       │
     │                │                │
     │                │ 6.发送信号       │
     │◀───────────────┤                │
     │                │                │
     │ 7.关闭对话框    │                │
     │◀───────────────│                │
```

### 6.4 场景 D：同主机本地优化

```
┌─────────┐      ┌─────────┐      ┌─────────┐      ┌─────────┐
│  用户   │      │ ScreenA │      │ Server  │      │ ScreenB │
│         │      │(Primary)│      │         │      │(Second) │
└────┬────┘      └────┬────┘      └────┬────┘      └────┬────┘
     │                │                │                │
     │ 1.复制文件      │                │                │
     │───────────────▶│                │                │
     │                │                │                │
     │                │ 2.grabClipboard()               │
     │                │                │                │
     │                │ 3.检测剪贴板类型                 │
     │                │                │                │
     │                │ 4.判定: 本地文件                 │
     │                │                │                │
     │                │ 5.标记为本地剪贴板               │
     │                │                │                │
     │                │ 6.kMsgCLocalClipboard           │
     │                │───────────────▶│                │
     │                │                │                │
     │                │                │ 7.检查所有客户端 │
     │                │                │                │
     │                │                │ 8.发现全在本地   │
     │                │                │                │
     │                │                │ 9.跳过广播       │
     │                │                │                │
     │                │                │                │ 10.系统剪贴板
     │                │                │                │   传递文件
     │                │                │                │◀─────────
     │                │                │                │
     │ 11.粘贴        │                │                │
     │◀───────────────│                │                │
```

---

## 7. 同主机本地优化

### 7.1 核心思路

当复制粘贴发生在同一个物理主机内的多个屏幕时，直接使用系统原生的剪贴板能力，而不通过 DeskFlow 网络传输，从而获得最佳性能。

### 7.2 检测逻辑

```
┌─────────────────────────────────────────────────────────────────┐
│                    复制粘贴决策流程                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  用户在 Screen A 执行复制操作                                    │
│                        │                                        │
│                       ▼                                        │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │                  ClipboardGrabbed 事件                     │ │
│  └─────────────────────────┬─────────────────────────────────┘ │
│                            │                                    │
│                            ▼                                    │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  检测剪贴板数据类型                                        │ │
│  │  - 文件列表 (file-uri / application/x-qio-file-list)      │ │
│  └─────────────────────────┬─────────────────────────────────┘ │
│                            │                                    │
│            ┌───────────────┴───────────────┐                    │
│            ▼                               ▼                    │
│  ┌───────────────────┐         ┌───────────────────────────┐   │
│  │  本地文件 (同主机) │         │  远程/跨主机文件          │   │
│  │                   │         │                           │   │
│  │  → 标记"本地剪贴板"│         │  → 通过 DeskFlow 传输    │   │
│  │  → 不广播到其他屏幕│         │  → 广播到其他屏幕         │   │
│  └───────────────────┘         └───────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 7.3 本地文件检测规则

| 平台 | 本地文件规则 | 网络文件规则 |
|------|-------------|-------------|
| **Windows** | 以盘符开头 (C:\, D:\...) | UNC 路径 (\\server\share) |
| **macOS** | 不以 /Volumes/ 开头 | /Volumes/xxx (网络驱动器) |
| **Linux** | /home/, /tmp/, /var/, /usr/, /opt/ | smb://, nfs://, ssh:// |

### 7.4 主机名比较

```cpp
bool Server::areAllPeersLocal() {
    const QString localHost = getLocalHostname();
    
    for (const auto &client : m_clients) {
        if (client->hostname() != localHost) {
            return false;  // 发现远程客户端
        }
    }
    
    return true;  // 全是本地客户端
}
```

### 7.5 剪贴板标记

```cpp
// 添加自定义 MIME 类型标记
void Screen::addDeskflowClipboardMarker() {
    m_clipboard->add("application/x-deskflow-local", 
                     QByteArray::fromStdString(getLocalHostname()));
}

// 接收端检测
void ClientScreen::onClipboardReceived(const ClipboardData &data) {
    if (data.hasLocalMarker()) {
        QString senderHost = data.localMarker();
        if (isSameHost(senderHost)) {
            // 同主机：文件已经在系统剪贴板中
            LOG_INFO("Same host detected, clipboard already available");
            return;
        }
    }
}
```

### 7.6 性能对比

| 操作 | 优化前 | 优化后 | 提升 |
|------|--------|--------|------|
| 同主机文件复制 | 走网络协议 | 系统剪贴板 | 10-100x |
| CPU 占用 | 高（TLS+传输） | 零 | 100% |
| 网络带宽 | 占用 | 不占用 | 100% |
| 延迟 | 10-100ms | <1ms | 10x+ |

---

## 8. 迭代计划

### Iteration 1: 协议基础和核心传输

**目标**: 实现协议层支持和单方向文件传输

| 类别 | 内容 |
|------|------|
| **协议** | 新增 `kMsgDCancel` 消息，扩展 DDRG/DFTR 消息格式（方向字段、校验） |
| **核心** | `FileTransferManager` 类，分块传输，发送功能，基本错误处理 |
| **依赖** | `ProtocolTypes.h`, `ClientProxy1_5.cpp` |
| **产出** | `lib/deskflow/FileTransferTypes.h`, `FileTransferManager.h/cpp` |

### Iteration 2: 接收端和双向传输

**目标**: 实现接收端支持和双向传输

| 类别 | 内容 |
|------|------|
| **接收** | 文件接收，保存对话框，临时文件，完成后重命名 |
| **双向** | 从→主传输，路由逻辑，并发限制（最多 2 个） |
| **依赖** | Iteration 1 |
| **产出** | `lib/deskflow/FileReceiver.h/cpp`, `lib/gui/dialogs/FileSaveDialog.h/cpp` |

### Iteration 3: 进度显示和取消功能

**目标**: 实现进度显示和用户取消功能

| 类别 | 内容 |
|------|------|
| **进度** | 进度对话框，进度事件，预计剩余时间，传输速率 |
| **取消** | 用户取消，取消协议，清理资源 |
| **依赖** | Iteration 2 |
| **产出** | `lib/gui/dialogs/FileTransferProgressDialog.h/cpp`, `lib/deskflow/FileTransferEvents.h` |

### Iteration 4: 同主机本地优化

**目标**: 同主机内使用系统原生剪贴板，优化性能

| 类别 | 内容 |
|------|------|
| **检测** | 文件路径检测，主机名比较，本地标记 |
| **剪贴板** | 系统剪贴板集成，本地标记格式 `application/x-deskflow-local` |
| **依赖** | Iteration 3 |
| **产出** | `lib/deskflow/LocalFileDetector.h/cpp`, 各平台 Clipboard 增强 |

### Iteration 5: 高级功能和 GUI 完善

**目标**: 配置项、通知和错误处理完善

| 类别 | 内容 |
|------|------|
| **设置** | 启用开关，最大文件大小，默认目录，本地行为选项 |
| **通知** | 传输完成，传输失败，新传输请求 |
| **错误** | 重试逻辑，磁盘满处理，网络错误恢复 |
| **依赖** | Iteration 4 |
| **产出** | 设置页面，通知组件，错误处理增强 |

### Iteration 6 (可选): 跨客户端传输

**目标**: 实现从屏幕到从屏幕的直接传输

| 类别 | 内容 |
|------|------|
| **P2P** | 经 Server 中转，冲突解决，路由表 |
| **依赖** | Iteration 5 |
| **产出** | `lib/deskflow/FileTransferRouter.h/cpp`, Server 路由增强 |

---

## 9. 文件清单

### 迭代 1

```
lib/deskflow/FileTransferTypes.h        - 类型定义和常量
lib/deskflow/FileTransferManager.h/cpp  - 传输管理器
lib/server/ClientProxy1_5.cpp           - 协议处理增强
lib/client/ServerProxy1_5.cpp           - 新增（客户端代理）
```

### 迭代 2

```
lib/deskflow/FileReceiver.h/cpp         - 接收端实现
lib/gui/dialogs/FileSaveDialog.h/cpp    - 保存位置对话框
lib/server/Server.cpp                   - 路由逻辑增强
lib/client/Client.cpp                   - 接收处理
```

### 迭代 3

```
lib/gui/dialogs/FileTransferProgressDialog.h/cpp - 进度对话框
lib/deskflow/FileTransferEvents.h      - 事件类型定义
lib/deskflow/FileTransferManager.cpp   - 进度/取消功能
```

### 迭代 4

```
lib/deskflow/LocalFileDetector.h/cpp   - 本地文件检测
lib/platform/*Clipboard.cpp            - 各平台剪贴板增强
lib/server/Server.cpp                  - 本地检测增强
lib/deskflow/Screen.cpp                - 剪贴板处理增强
```

### 迭代 5

```
lib/common/settings/FileTransferSettings.h - 设置项定义
lib/gui/SettingsDialog.cpp            - 文件传输设置页
lib/gui/notifications/FileTransferNotification.h/cpp - 通知
lib/deskflow/FileTransferManager.cpp  - 错误处理增强
```

### 迭代 6 (可选)

```
lib/deskflow/FileTransferRouter.h/cpp  - 跨客户端路由
lib/server/Server.cpp                  - 路由增强
```

---

## 10. 检查清单

### 协议层
- [ ] 协议定义完成
- [ ] 消息解析完成
- [ ] 分块传输完成

### 核心功能
- [ ] 发送文件完成
- [ ] 接收文件完成
- [ ] 双向传输完成

### 用户体验
- [ ] 进度显示完成
- [ ] 取消功能完成
- [ ] 保存位置选择完成

### 性能优化
- [ ] 本地优化完成
- [ ] 压缩支持完成
- [ ] 带宽限制完成

### 配置
- [ ] 设置页面完成
- [ ] 启用开关完成

---

## 附录 A：关键文件路径参考

| 功能 | 关键文件 |
|------|----------|
| 协议定义 | `src/lib/deskflow/ProtocolTypes.h` |
| 剪贴板接口 | `src/lib/deskflow/IClipboard.h` |
| 剪贴板分块 | `src/lib/deskflow/ClipboardChunk.h/cpp` |
| 流分块 | `src/lib/deskflow/StreamChunker.cpp` |
| 服务器代理 | `src/lib/server/ClientProxy1_5.h/cpp` |
| 客户端代理 | `src/lib/server/ServerProxy.h/cpp` |
| 服务器 | `src/lib/server/Server.h/cpp` |
| Socket 多路复用 | `src/lib/net/SocketMultiplexer.h/cpp` |
| 安全传输 | `src/lib/net/SecureSocket.h/cpp` |

## 附录 B：相关文档

- `docs/FileTransferIterationPlan.md` - 迭代计划摘要
- `AGENTS.md` - 构建命令和代码规范

---

*文档版本: 1.0*
*最后更新: 2026-01-30*
