# Claude Code 使用说明

## 1. 什么是 Claude Code

Claude Code 是 Anthropic 推出的 AI 编程助手 CLI（命令行工具）。

它可以直接在终端中：

- 理解整个项目
- 阅读/修改代码
- 自动生成文件
- 修复 Bug
- 重构代码
- 编写脚本
- 分析报错
- 执行 Git 操作
- 辅助开发大型项目

---

# 2. 安装 Claude Code

## 2.1 安装 Node.js

官方下载：

https://nodejs.org/en/download

安装后检查：

```bash
node -v
npm -v
```

---

## 2.2 安装 Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

检查是否成功：

```bash
claude --version
```

---

# 3. 启动 Claude Code

## 3.1 进入项目目录

```bash
cd D:\your-project
```

---

## 3.2 启动 Claude

```bash
claude
```

第一次启动：

- 会打开浏览器
- 登录 Claude 账号
- 完成授权

---

# 4. 基础使用

## 4.1 分析项目

```text
帮我分析这个项目结构
```

```text
解释这个项目的运行流程
```

---

## 4.2 修复 Bug

```text
帮我修复这个报错
```

```text
检查整个项目中的潜在问题
```

---

## 4.3 生成功能

```text
帮我实现用户登录功能
```

```text
帮我增加 JWT 鉴权
```

---

## 4.4 自动重构

```text
重构这个文件
```

```text
优化代码结构
```

---

# 5. Claude Code 常用命令

## 查看帮助

```text
/help
```

## 退出

```text
/exit
```

## 切换模型

```text
/model deepseek-v4-pro
```

```text
/model deepseek-v4-flash
```

---

# 6. 推荐工作流

```bash
cd D:\project
claude
```

进入后：

```text
分析整个项目
```

然后：

```text
帮我增加登录功能
```

---

# 7. Claude Code 能做什么

## 代码理解

```text
解释这个类
```

```text
解释这个函数
```

---

## 项目分析

```text
分析架构
```

```text
找出项目入口
```

---

## 自动生成

```text
生成 React 页面
```

```text
生成 Python API
```

---

## Debug

```text
修复报错
```

```text
分析日志
```

---

# 8. Windows 常见问题

## 命令不存在

重启 PowerShell。

---

## npm 权限问题

管理员运行：

```powershell
Set-ExecutionPolicy RemoteSigned
```

---

## 网络问题

```bash
npm config set registry https://registry.npmmirror.com
```

---

# 9. 推荐开发环境

## 编辑器

推荐：

- VSCode

官网：

https://code.visualstudio.com

---

# 10. 官方资源

## Claude 官网

https://claude.ai

## Claude Code 文档

https://docs.anthropic.com/en/docs/claude-code

---

# 11. 总结

Claude Code 非常适合：

- Python
- JavaScript
- TypeScript
- React
- Node.js
- AI 工程
- 自动化开发

推荐开发模式：

```text
Claude Code + VSCode + Git
```
