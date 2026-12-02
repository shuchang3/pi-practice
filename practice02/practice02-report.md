\# Practice02：构建流程与子模块依赖分析

1.实际 clone 地址：https://github.com/liushuchang1/pi-hunnu-2026.git
![S1](image/S1-组织仓库截图.png)


2. 根目录与子模块的构建流程
| 子文件夹 | 代码主要实现什么功能 | 本模块 build 执行什么、生成什么 | 直接依赖的内部模块 |
|---|---|---|---|
| telemetry | 给各模块统一的运行记录接口：操作耗时、调用关系、计数等；提供空实现和内存实现，具体接哪个监控平台由应用决定 | 普通编译，输出 `dist` | 无 |
| schema | 定义数据结构并校验输入，例如工具参数是否缺字段、类型是否正确；校验器不依赖 `eval` | 普通编译，输出 `dist` | 无 |
| chord | 跨进程应用运行基础：契约、文档、状态、存储、通信，以及插件、HTTP、客户端等接口 | 普通编译，输出 `dist`，包含多个子路径入口 | schema、telemetry |
| tui | 在终端里绘制输入框、编辑器、Markdown、列表等组件，并处理输入；只更新变化部分以减少闪烁 | 普通编译，输出 `dist`；默认 build 不执行单独的原生扩展构建命令 | 无 |
| codemode | 在隔离的 JavaScript 环境中运行代码，通过注入的工具提供能力；支持代码一次组织多个工具调用 | 普通编译，输出 `dist`；配置另包含 Cloudflare 环境声明 | 无 |
| mcp | MCP 客户端，让应用连接外部工具服务器，发现和调用工具；支持标准输入输出和 HTTP 等传输 | 普通编译，输出 `dist` | 无 |
| ai | 统一不同模型厂商的访问方式，提供模型信息、认证、消息和流式调用等能力 | 先生成模型目录，再检查模型数据、编译，最后复制模型数据至 `dist/providers/data` | schema、telemetry |
| durable | 将会话、模型调用、工具调用及状态写入存储，支持进程中断后恢复工作 | 普通编译，输出 `dist` | chord、ai、codemode、schema、telemetry |
| env | 给 durable 提供执行环境，让文件操作和命令可以在远程机器上执行；包含客户端与 Rust 守护进程 | 默认 build 只编译 TypeScript 到 `dist`；Rust 守护进程用单独的 `build:daemon` 构建 | chord、durable |
| agent | 通用智能体循环：请求模型、执行模型要求的工具、回传结果，继续下一轮；提供消息状态和事件 | 普通编译，输出 `dist` | ai、schema |
| coding-agent | 把模型、智能体循环、文件和命令工具、会话、扩展及终端交互组合成可用的编程助手 | 先编译、设置命令入口执行权限并复制资源，再用 esbuild 生成 `dist/bundle` 中的命令、库、RPC 及相关 worker 等文件 | agent、ai、codemode、mcp、tui |

![S2](image/S2-本人 clone 后的仓库信息.png)
![S2](image/S2-本人 clone 后的源码目录.png)

3.
问题 1：根目录和子模块的 npm run build 分别读取什么配置、执行什么工作？
回答：根目录负责安排顺序，根 build按照telemetry → schema → chord → tui → codemode → mcp
→ ai → durable → env → agent → coding-agent的顺序，逐个进入各个包，执行各自的 npm run build。

而子模块负责自己的具体构建，编译生成本包的 dist。

依据：[根 package.json](C:/Users/123/Desktop/2026-2027-acdamic/pi-practice/pi-hunnu-2026/package.json)、[基础编译配置](C:/Users/123/Desktop/2026-2027-acdamic/pi-practice/pi-hunnu-2026/tsconfig.base.json)、[coding-agent 打包脚本](C:/Users/123/Desktop/2026-2027-acdamic/pi-practice/pi-hunnu-2026/scripts/build-coding-agent-bundle.mjs)

4.问题 2：构建顺序与依赖是什么关系？相邻构建是否一定互相依赖？

回答：被依赖的包通常需要先构建，但相邻构建不代表存在依赖，也不代表互相依赖。

依据：[agent 构建配置](C:/Users/123/Desktop/2026-2027-acdamic/pi-practice/pi-hunnu-2026/packages/agent/tsconfig.build.json)。

5.问题 3：选择至少三个模块的依赖路径，说明如何分工。

回答：比如说：coding-agent → agent → ai 这个路径，(箭头表示依赖关系)
用“让助手读取文件并解释内容”举例：
1. coding-agent 提供用户入口、会话和读文件工具，把用户要求交给智能体。
2. agent 管理循环：请求模型；如果模型要求调用读文件工具，就执行工具并把结果交回模型。
3. ai 负责与选定的模型服务通信，把请求和流式响应接入统一接口。

本人重点分析的也是这个模块。我认为这个模块就是pi-agent的核心。由coding-agent包与用户交互，接受用户的信息，然后拆分给下一个包，也就是agent去做接下来的执行。而agent这个包，也就是pi项目的核心（agent core）。说的简单些就是条件判断语句加一个循环。顺序执行以下步骤：初始化上下文->transform压缩->LLM处理，在这一步加入循环，由agent判断需不需要使用工具，需要的话就调用工具模块（也就是ai包负责的功能），循环处理。如果不需要使用工具，就直接给出回复。
![S3](image/S3-显示当前目录、远端地址、分支和提交编号.png)

