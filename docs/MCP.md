# Cinematic Unity Explorer MCP

本文说明 Cinematic Unity Explorer（CUE）的 Agent/MCP 集成：架构、启动方式、客户端配置、工具发现、安全开关、运行时限制与故障排查。安全设计与威胁模型见 [MCP_SECURITY.md](MCP_SECURITY.md)。

> MCP 能力直接操作正在运行的游戏。先在离线、可恢复的测试存档中验证；不要对不受信任的游戏、服务器或 MCP 客户端开放写权限。

## 1. 架构

```text
MCP 客户端 / Agent
        │ SSE 或 Streamable HTTP（JSON-RPC 2.0）
        ▼
CUE DLL 内置 MCP Server ── 请求队列 ── Unity 主线程 Pump
        │
        ├─ 场景、GameObject、Component、Transform
        ├─ 反射字段/属性读取与受控写入、方法调用
        └─ CUE 的相机、灯光、动画、截图等能力（按构建和运行时提供）
```

MCP Server、协议处理和游戏能力执行器均位于 CUE DLL 内，不需要启动 Node.js、stdio 适配器或其他外部转发进程。

各层职责：

- **MCP 客户端**：通过 SSE 或 Streamable HTTP 调用标准 MCP 方法 `initialize`、`tools/list`、`tools/call`，并负责向用户展示工具审批。
- **DLL 内置 MCP Server**：只监听回环地址，处理 MCP 会话和 JSON-RPC，校验 token、请求大小、队列容量与安全模式，然后把请求排队。
- **Unity 主线程执行器**：在 Unity `Update`/主线程钩子中泵出请求。任何 UnityEngine 对象访问、场景操作和多数反射调用都必须在这里执行，不能在网络工作线程执行。
- **MCP UI**：配置启停、传输模式、端口、token、只读模式和危险操作开关；显示监听状态、最近错误、连接地址以及可复制的客户端配置。UI 中显示的实际值高于本文示例值。

传输模式：

- **SSE**：兼容使用旧版 HTTP+SSE MCP 传输的客户端。客户端对 MCP 地址建立事件流，并通过服务端公布的消息端点发送请求。
- **Streamable HTTP**：使用同一 MCP 地址完成标准 HTTP 请求；当前 DLL 实现采用无状态模式，JSON-RPC request 直接返回 JSON，notification 返回 `202 Accepted`，不会强制生成 `Mcp-Session-Id`。

两种模式都使用 JSON-RPC 2.0，且任一时刻由 MCP UI 选择一种模式。切换后应停止并重新启动 MCP Server，再让客户端重连。对象引用通常只在当前进程/场景期间有效；切换场景、销毁对象或 Domain Reload 后，客户端必须重新查询对象，不能长期缓存旧句柄。

## 2. 前置条件与启动

1. 按项目原有方式安装并启动包含 MCP 功能的 CUE DLL。
2. 打开 CUE 的 **MCP 设置 UI**，选择传输模式：
   - 客户端标注为 `SSE` 时选择 **SSE**；
   - 客户端标注为 `Streamable HTTP`、`HTTP` 或新版远程 MCP 时选择 **Streamable HTTP**。
3. 首次使用保持：
   - 监听地址：`127.0.0.1`；
   - **只读模式：开启**；
   - **危险操作：关闭**；
   - token：使用 UI 生成的高熵随机值；
   - 端口与路径：以 UI 显示值为准，默认示例为 `http://127.0.0.1:17891/mcp`。
4. 启动 MCP Server；如果修改了传输模式、端口、路径或 token，先重启 Server，再重连客户端。
5. 在 MCP 客户端中直接填写 UI 提供的 URL 和鉴权头。**不需要安装 Node.js、stdio 适配器或其他外部转发程序。**

不要把真实 token 提交到 Git、聊天记录、截图或公开日志。客户端请求使用：

```http
Authorization: Bearer REPLACE_WITH_TOKEN_FROM_CUE_UI
```

## 3. 配置 MCP 客户端

优先使用 MCP UI 的“复制配置”结果，因为它会反映当前传输模式、端口、路径和 token。以下示例假定地址为 `http://127.0.0.1:17891/mcp`。

### 3.1 Trae：SSE

在 CUE MCP UI 中选择 **SSE**，启动或重启 Server，然后在 Trae 的用户级或项目级 MCP 配置中直接添加 URL：

```json
{
  "mcpServers": {
    "cue-mcp": {
      "type": "sse",
      "url": "http://127.0.0.1:17891/mcp",
      "headers": {
        "Authorization": "Bearer REPLACE_WITH_TOKEN_FROM_CUE_UI"
      }
    }
  }
}
```

Trae 日志显示 `sse type` 时，CUE UI 也必须选择 **SSE**。成功连接时，`GET /mcp` 应返回 `200 OK` 和 `Content-Type: text/event-stream`，而不是 `405 Method Not Allowed`。

### 3.2 Trae：Streamable HTTP

如果当前 Trae 版本支持 Streamable HTTP，在 CUE MCP UI 中选择 **Streamable HTTP**，重启 Server，并在 Trae 中选择对应的传输类型。支持显式 `type` 字段的配置可写为：

```json
{
  "mcpServers": {
    "cue-mcp": {
      "type": "streamableHttp",
      "url": "http://127.0.0.1:17891/mcp",
      "headers": {
        "Authorization": "Bearer REPLACE_WITH_TOKEN_FROM_CUE_UI"
      }
    }
  }
}
```

不同 Trae 版本可能由 UI 保存传输类型，而不接受手写 `type`。这种情况下，在 Trae 的“添加 MCP”界面选择 **Streamable HTTP**，只填写 URL 和请求头即可；以 Trae 实际生成的配置格式及 CUE MCP UI 的复制结果为准。

当前实现是协议允许的无状态 Streamable HTTP：`POST /mcp` 处理请求；`GET /mcp` 与 `DELETE /mcp` 返回 `405`；初始化响应可以不包含 `Mcp-Session-Id`。客户端不得把缺少 session header 当作连接失败。

### 3.3 切换传输

切换流程：停止 MCP Server → 在滚动布局的 MCP 设置 UI 中切换 **SSE / Streamable HTTP** → 重新启动 Server → 在 Trae 中使用匹配的传输类型重连。客户端与 DLL 模式不匹配时，常见表现为 HTTP `405`、连接立即关闭或初始化超时。



## 4. 工具清单与发现

`tools/list` 的返回值是**唯一权威清单**。可用工具会因 CUE 构建、Mono/IL2CPP、当前场景、已加载程序集、安全模式及游戏组件而变化。Agent 在会话开始、切换场景后，以及安全设置变化后都应重新调用 `tools/list`。

标准 MCP 层至少使用：

| MCP 方法 | 用途 | 是否修改游戏 |
|---|---|---:|
| `initialize` | 协商协议版本和服务能力 | 否 |
| `notifications/initialized` | 完成初始化通知 | 否 |
| `tools/list` | 动态取得名称、说明与 JSON Schema | 否 |
| `tools/call` | 调用一个已发现工具 | 取决于工具 |

当前通用工具集如下；最终以 Agent 实际收到的 `tools/list` 为准：

| 工具/能力 | 作用 | 权限级别 |
|---|---|---|
| `get_status` | 读取 Bridge、游戏、Unity、场景和 capability 元数据 | R0，只读、幂等 |
| `list_scenes` | 列出当前已加载场景 | R1，只读、幂等 |
| `search_objects` | 按名称、路径、类型和场景搜索，返回会话内对象句柄 | R1，只读、幂等 |
| `get_object` | 读取对象快照、成员和 Unity 对象摘要 | R1，只读；getter 仍可能有副作用 |
| `get_member` / `game.get_member` | 读取字段、属性以及 `items[0].value` 形式的嵌套路径 | R1，只读 |
| `list_methods` / `game.list_methods` | 枚举可调用方法、签名、参数和返回类型 | R1，只读 |
| `set_member` | 设置字段、属性或嵌套 member path，并执行 JSON 到 CLR/Unity 类型转换 | W1；要求关闭只读模式 |
| `set_transform` / `game.set_transform` | 修改位置、旋转、缩放或父对象 | W1；要求关闭只读模式 |
| `set_enabled` / `game.set_enabled` | 启用/禁用 GameObject 或支持 `enabled` 的组件 | W1；要求关闭只读模式 |
| `invoke_method` | 调用实例/静态方法并解析参数和重载 | D2；要求关闭只读并开启危险操作 |
| `create_object` / `game.create` | 创建 GameObject、Primitive 或添加组件 | D1/D2；要求关闭只读并开启危险操作 |
| `destroy_object` / `game.destroy` | 销毁对象，可包含立即销毁 | D1；要求关闭只读并开启危险操作 |
| `execute_batch` | 按顺序执行多项查询或修改；每个子操作独立做权限检查 | 取决于最危险的子操作 |
| `game.execute` | 游戏内通用命令入口；供高级客户端转发 Runtime 命令 | 取决于内部命令；不能绕过策略 |

部分高级命令可能仅作为游戏内 Bridge 方法存在，而未作为独立的标准 MCP tool 发布；普通 Agent 不应猜测名称，应只调用 `tools/list` 返回的工具。扩展能力（相机、灯光、动画、截图等）同样只有在实际出现在 `tools/list` 时才可用。

### 4.1 权限矩阵

| 操作 | 只读开启 | 只读关闭、危险关闭 | 只读关闭、危险开启 |
|---|---:|---:|---:|
| 状态、场景、搜索、对象/成员读取 | 允许 | 允许 | 允许 |
| 字段/属性、Transform、enabled 修改 | 拒绝 | 允许 | 允许 |
| 方法调用、创建、销毁 | 拒绝 | 拒绝 | 允许 |
| 批处理 | 仅允许全部为只读子操作 | 允许只读与普通写入 | 允许全部，但仍逐项校验 |

MCP annotation 只是给 Agent 的提示，真正权限由游戏内 Runtime 强制检查。将工具加入客户端 allowlist、关闭客户端审批或通过 `execute_batch` 包装，都不能绕过 `MCP_Read_Only` 与 `MCP_Allow_Dangerous_Operations`。

### 4.2 批处理不是事务

`execute_batch` 默认是**有序、非原子**执行：前面的操作成功后，后面的操作可能失败。`stop_on_error=true` 只停止尚未开始的后续项，不会撤销已完成项；`stop_on_error=false` 则继续并返回逐项结果。即使 schema 接受 `atomic=true`，它也只是请求 Bridge 提供事务语义；当前 Unity 对象修改、方法调用、创建/销毁和场景副作用通常无法可靠回滚，客户端必须按“不保证原子”处理。

因此危险批处理应先查询并展示计划，执行后逐项读取验证。请求超时也不代表尚未执行，禁止自动重试包含调用、创建或销毁的批次。

建议 Agent 的调用流程：

1. `tools/list`，只选择当前返回的工具。
2. 先用查询工具缩小范围，显示对象名称、类型、场景和稳定标识。
3. 写操作前重新读取目标并展示差异。
4. 对销毁、移除组件、加载场景、任意反射调用、文件写入等操作取得用户明确批准。
5. 写后读取验证；失败时不要盲目重试非幂等操作。

## 5. 安全设置

### 5.1 localhost 是强制边界

Bridge 应只绑定 `127.0.0.1`（必要时同时绑定 `::1`），不能绑定 `0.0.0.0`、局域网地址或公网地址。回环限制并不等于鉴权：本机其他进程、浏览器扩展、恶意模组和同一用户会话仍可能访问端口，因此必须同时使用 token。

如确需跨机器控制，应在 Bridge 保持回环监听，并使用具有身份认证与加密的隧道把远端端口映射到本机；不要直接开放游戏端口。远端 MCP 客户端会显著放大 token 泄露、重放和延迟超时风险。

### 5.2 token

- 每次安装或敏感会话生成至少 128 bit 随机 token；不要使用游戏名、端口或短密码。
- 推荐使用 `Authorization: Bearer <token>`；实际头名必须和 MCP UI/Bridge 配置一致。
- token 校验应覆盖 RPC 端点；健康端点也可配置为要求 token。
- token 不应出现在 URL、命令行参数、stdout、普通日志、崩溃报告或版本库中。
- 怀疑泄露时立即停止 MCP Server、轮换 token，并重新连接客户端。

### 5.3 只读模式

只读模式开启时，只允许纯查询和序列化。以下行为即使表面上是“读取”也应拒绝：

- 属性 getter、`ToString()` 或方法调用可能执行用户代码并产生副作用；
- 自动加载资源、场景或程序集；
- 触发惰性集合枚举、网络请求、保存、截图或文件导出；
- 通过反射取得可变对象后进行间接写入。

因此只读执行器应使用显式 allowlist，而不是仅按工具名称中是否有 `get/list` 判断。

### 5.4 危险操作

建议使用两级开关：

- **写入允许**：可设置经过 schema 校验的简单字段/属性和 Transform 等可恢复状态。
- **危险操作允许**：方法调用、对象/组件销毁、场景加载卸载、任意类型实例化、静态成员写入、文件访问、执行代码或影响全局游戏状态。

危险开关默认关闭，并在每次启动时恢复关闭。UI 应醒目显示当前状态。客户端允许调用不代表用户已同意具体操作；Agent 仍应逐次解释目标、影响和恢复方法，并请求确认。

## 6. 运行时限制

### IL2CPP

- IL2CPP 已裁剪或未生成包装的类型、泛型实例、方法和元数据可能无法发现或调用。
- 某些反射 API 与 Mono 表现不同；参数封送、枚举、值类型、委托、重载选择和异常信息可能不完整。
- Native 对象已销毁但托管包装仍存在时，会出现“假非空”对象；执行前后都要校验 Unity 对象存活状态。
- 不要承诺“任意内容都能改”。原生插件、GPU/Shader 内部状态、反作弊保护、未暴露或被裁剪代码可能不可访问。

### 反射

- 字段读取通常比属性 getter 和方法调用安全；getter/`ToString()` 也可能改变游戏状态或卡死。
- 重载解析必须使用完整类型信息，避免仅按方法名选择。
- 循环对象图、超大集合和递归属性会造成响应爆炸；需要深度、数量、字符串长度和响应体上限。
- 静态状态、单例和跨场景对象影响范围更大，应按危险操作处理。
- 反射黑名单和游戏自身的崩溃规避规则仍然适用，MCP 不应绕过它们。

### Unity 主线程

- UnityEngine API 通常不是线程安全的。网络线程只能解析、鉴权和排队；实际查询/修改必须在 Unity 主线程执行。
- 游戏暂停、加载画面、低帧率或主线程阻塞会导致超时。客户端超时不表示操作一定未执行，尤其不能自动重试创建、销毁、调用方法等非幂等请求。
- 每帧应限制处理数量；大批量编辑要分批，并允许取消或在步骤间验证。
- 场景切换会使对象句柄失效；切换后重新发现对象。

## 7. 协议 smoke test

最直接的只读 smoke test 是让 Trae 连接 DLL 内置 MCP Server，并依次完成 `initialize`、`tools/list`、`get_status`。测试期间保持只读模式开启、危险操作关闭。

### SSE

1. 在 MCP UI 选择 **SSE** 并重启 Server。
2. 在 Trae 选择 SSE，配置 UI 显示的 URL 和 `Authorization: Bearer ...`。
3. 确认事件流握手返回 `200 OK`、`Content-Type: text/event-stream`，随后初始化和 `tools/list` 成功。
4. 断开并重连一次，确认旧会话不会接收新响应。

### Streamable HTTP

1. 在 MCP UI 选择 **Streamable HTTP** 并重启 Server。
2. 在 Trae 选择 Streamable HTTP，使用同一 URL 与鉴权头。
3. 确认 `initialize`、`tools/list` 和 `get_status` 返回合法 JSON-RPC 响应；如果服务器分配会话 ID，后续请求应沿用该会话。
4. 发送只读 notification 或断开重连，确认客户端不会把无响应通知误判为失败，也不会重复执行请求。

仓库中的 `scripts/Test-McpBridge.ps1` 与 `scripts/Test-McpReadOnlyFlow.ps1` 可继续作为低层只读诊断工具，但它们是否覆盖当前传输模式取决于脚本版本。若脚本只实现普通 HTTP POST，它不能代替 SSE 握手测试。最终应以真实 MCP 客户端完成的 `initialize`、`tools/list` 和只读工具调用为准。

## 8. 故障排查

| 现象 | 检查与处理 |
|---|---|
| `ECONNREFUSED` / 无法连接 | 游戏是否运行、Bridge 是否启用；URL、端口、`/mcp` 路径是否与 UI 一致；是否被防火墙或安全软件阻止。 |
| HTTP 401/403 | token 或鉴权头不一致；token 是否含多余空格；轮换 token 后是否重启了 DLL 内置 MCP Server 并更新客户端配置。 |
| HTTP 404/405 | URL/路径错误，或客户端传输类型与 CUE UI 不一致。SSE 模式需要允许事件流 GET；Streamable HTTP 按该模式处理 MCP HTTP 请求。 |
| HTTP 413 / 响应过大 | 请求体或响应超过限制；缩小查询范围、分页、降低序列化深度，不要简单提高到无限。 |
| HTTP 429/503 / 队列已满 | Agent 并发过高或 Unity 主线程未泵；降低并发、等待游戏恢复，不要并发执行写操作。 |
| 超时但游戏随后变化 | 主线程在加载或卡顿，请先读取验证；不要自动重试非幂等调用。 |
| `Method not found` / 工具消失 | 重新调用 `tools/list`；确认当前构建、场景、运行时和安全模式支持该工具。 |
| 对象不存在 / stale handle | 对象被销毁或场景已变化；重新搜索，使用场景、层级路径和类型再次确认。 |
| Mono 可用、IL2CPP 失败 | 检查类型是否被裁剪、包装是否生成、参数是否可封送；改用较简单的字段/组件 API。 |
| 游戏卡顿 | 减少枚举范围、深度和每帧请求数；避免 getter、`ToString()`、大纹理/网格序列化。 |
| MCP 客户端报告协议解析错误 | 确认 Trae 选择的 SSE/Streamable HTTP 与 CUE UI 一致；重启 DLL 内置 MCP Server；检查响应 Content-Type、URL、token 和协议版本。 |
| 只读模式仍拒绝 getter | 这是预期的保守策略；getter 可能有副作用。只使用工具清单中明确标记为只读的能力。 |

诊断时优先记录：CUE 版本、加载器与版本、Mono/IL2CPP、Unity 版本、活动场景、MCP 传输模式、安全模式、MCP URL（遮盖 token）、请求 `id`、错误码和时间。不要上传存档、token、完整对象转储或含隐私的游戏日志。
