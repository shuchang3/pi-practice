\# 实践 05：Pi Agent 源码泛读与功能定位



\## 一、单轮交互与工具调用



在 Pi 的工作目录中创建 `handoff.txt`，内容如下：



```text

待办：补充 README 的启动说明

启动命令：npm run demo -- --profile 007

```



启动本地 Pi，在新会话中要求它使用 `read` 工具读取文件，并原样返回待办和启动命令。

![单轮工具调用](image/S1.png)



\### 图 1：单轮工具调用的代码级时序图



以下为一次成功读取的典型调用路径。



```mermaid
sequenceDiagram
    participant U as 用户
    participant S as AgentSession
    participant A as Agent
    participant M as Model
    participant R as ReadTool
    participant F as FileSystem

    U->>S: 输入读取文件的请求
    S->>A: Agent.prompt()
    A->>A: agentLoop()
    A->>M: streamAssistantResponse()
    M-->>A: 返回 read 工具调用
    A->>A: executeToolCalls()
    A->>R: tool.execute()
    R->>R: resolveReadPathAsync()
    R->>F: ops.createReadStream()
    F-->>R: 返回文件内容
    R-->>A: 返回工具执行结果
    A->>A: createToolResultMessage()
    A->>M: 携带工具结果再次请求模型
    M-->>A: 返回最终回答
    A-->>S: 发送消息事件
    S-->>U: 显示最终回复
```



主要源码位于：



\- `interactive-mode.ts`：接收用户输入、订阅事件并显示回复。

\- `agent-session.ts`：组织会话消息，调用 `Agent.prompt()`。

\- `agent.ts`、`agent-loop.ts`：执行模型请求与工具调用循环。

\- `read.ts`：读取文件。课程仓库当前默认的普通文本读取采用流式读取，也保留 `ops.readFile()` 的缓冲区读取分支。




\## 二、会话恢复与新建会话



退出 Pi 后，在原项目目录执行：



```powershell

node .\\packages\\coding-agent\\dist\\cli.js -c

```



在恢复的会话中输入：



> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。



随后使用 `/new` 创建新会话，保持项目目录和模型不变，再输入同样的问题。


![恢复会话](image/S2.png)


![新建会话](image/S3.png)



\### 图 2：恢复旧会话与新建会话的对照图



```mermaid
flowchart TD
    A["A 阶段结束：Pi 已读取并回答启动命令"]
    A --> B["退出 Pi，使用 -c 重启"]
    A --> C["输入 /new"]
    B --> D["打开原 JSONL 会话文件"]
    D --> E["SessionManager 恢复历史消息"]
    C --> F["创建新会话，聊天历史为空"]
    E --> G["输入 README 启动说明请求"]
    F --> H["输入相同请求"]
    G --> I["历史消息 + 本次提问"]
    H --> J["仅本次聊天提问，不含 A 阶段历史"]
    I --> K["请求模型：可利用原启动命令"]
    J --> L["请求模型：缺少原启动命令"]
```



`session-manager.ts` 中的 `continueRecent()` 用于继续最近的会话，`buildSessionContext()` 或 `buildSessionProjection()` 用于构造会话上下文。新建会话不会继承之前的聊天消息。两种请求仍可包含系统提示等基础上下文。



\## 三、总结



Pi 通过 Agent 循环完成模型请求、工具执行和结果回传，一次用户输入可能对应多次模型请求。旧会话能否恢复信息，取决于保存的会话消息是否被重新加入模型上下文，而不是模型本身记住了之前的对话。



