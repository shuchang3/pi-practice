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

&#x20;   actor U as 用户

&#x20;   participant S as 交互与会话层

&#x20;   participant A as Agent 执行层

&#x20;   participant M as 模型请求层

&#x20;   participant R as read 工具



&#x20;   U->>S: 输入读取 handoff.txt 的请求

&#x20;   S->>S: editor.onSubmit → AgentSession.prompt()

&#x20;   S->>A: Agent.prompt()

&#x20;   A->>A: agentLoop() → runLoop()

&#x20;   loop 存在工具调用时继续请求模型

&#x20;       A->>M: streamAssistantResponse() → streamFunction()

&#x20;       M->>M: Provider 适配器向远端模型发送请求

&#x20;       M->>M: 接收远端模型的流式响应

&#x20;       M-->>A: assistant message

&#x20;       opt 返回 read 工具调用

&#x20;           A->>A: executeToolCalls()

&#x20;           A->>R: prepared.tool.execute()

&#x20;           R->>R: resolveReadPathAsync() → ops.access()

&#x20;           R->>R: selectLinesFromStream() / ops.createReadStream()

&#x20;           Note right of R: readLocalFileChunks(): fsOpen → handle.createReadStream()

&#x20;           R-->>A: 文件文本 content

&#x20;           A->>A: createToolResultMessage()，加入上下文

&#x20;       end

&#x20;       A-->>S: message\_update / message\_end

&#x20;       S-->>U: 更新终端回复

&#x20;   end

&#x20;   A-->>S: agent\_end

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

&#x20;   A\["A 阶段结束：Pi 已读取并回答启动命令"]

&#x20;   A --> B\["退出 Pi，使用 -c 重启"]

&#x20;   A --> C\["输入 /new"]

&#x20;   B --> D\["打开原 JSONL 会话文件"]

&#x20;   D --> E\["SessionManager 恢复历史消息"]

&#x20;   C --> F\["创建新会话，聊天历史为空"]

&#x20;   E --> G\["输入 README 启动说明请求"]

&#x20;   F --> H\["输入相同请求"]

&#x20;   G --> I\["历史消息 + 本次提问"]

&#x20;   H --> J\["仅本次聊天提问，不含 A 阶段历史"]

&#x20;   I --> K\["请求模型：可利用原启动命令"]

&#x20;   J --> L\["请求模型：缺少原启动命令"]

```



`session-manager.ts` 中的 `continueRecent()` 用于继续最近的会话，`buildSessionContext()` 或 `buildSessionProjection()` 用于构造会话上下文。新建会话不会继承之前的聊天消息。两种请求仍可包含系统提示等基础上下文。



\## 三、总结



Pi 通过 Agent 循环完成模型请求、工具执行和结果回传，一次用户输入可能对应多次模型请求。旧会话能否恢复信息，取决于保存的会话消息是否被重新加入模型上下文，而不是模型本身记住了之前的对话。



