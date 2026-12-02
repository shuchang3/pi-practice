1.S1-显示当前环境依赖的各个版本

![S1](image/S1-显示当前环境依赖的各个版本.png)

2.S2-显示当前目录、远端地址、分支和提交编号

![S2](image/S2-显示当前目录、远端地址、分支和提交编号.png)

3.

问题：Node.js 版本要求在哪里？

回答：
项目根目录的 package.json 中，`engines` 字段声明了 Node.js 的版本要求：

"engines": {
  "node": ">=22.19.0"
}


问题：npm run build 实际从哪里读取命令？

回答：

它从当前包的 package.json 中读取 scripts.build。

本次在项目根目录运行，所以先读取根目录 package.json 的构建命令。该命令会依次进入以下模块，执行各模块自己的 build：

telemetry → schema → chord → tui → codemode → mcp
→ ai → durable → env → agent → coding-agent


4.S4-显示安装结束的输出结果

![S4](image/S4-显示安装结束的输出结果.png)

5.S5-完整构建

![S5](image/S5-完整构建.png)

6.S6-Pi界面自己的提示词和实际模型回复

问题：本次如何确保运行的是本地源码？

回答：

本次在项目目录中使用以下命令启动：
.\pi-test.bat
根据项目代码，它的启动过程是：

pi-test.bat
    ↓ 调用
pi-test.ps1
    ↓ 使用 Node.js 运行
packages/coding-agent/src/cli.ts

因此，实际运行的是当前仓库中的源码入口。


问题：源码入口与 dist/bundle/cli.js 入口分别适合什么场景？

回答：

| 入口 | 适用场景 | 通俗解释 |
|---|---|---|
| `packages/coding-agent/src/cli.ts`，通过 `.\pi-test.bat` 启动 | 阅读代码、开发、调试、验证源码修改 | 直接运行正在编辑的代码，修改后重启即可观察效果 |
| `packages/coding-agent/dist/bundle/cli.js` | 验证构建结果、发布和安装后的使用 | 运行已经编译、打包好的程序；源码修改后，需要重新构建才能反映到这里 |

当前包的 package.json 将 pi 命令指向了 dist/bundle/cli.js，所以它也是正式安装后使用的命令入口。

![S6](image/S6-Pi界面自己的提示词和实际模型回复.png)

![S6](image/S6-启动命令.png)

