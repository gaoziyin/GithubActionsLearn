# 1.3 创建第一个 Workflow

## 📚 概念介绍

本章将带你从零开始创建第一个 GitHub Actions 工作流。通过实际操作，你将理解工作流的完整生命周期。

## 🔧 工作原理

### Workflow 生命周期

```mermaid
flowchart LR
    A[创建 YAML 文件] --> B[推送到仓库]
    B --> C[GitHub 检测事件]
    C --> D[分配 Runner]
    D --> E[执行 Steps]
    E --> F[报告结果]
    F --> G[通知开发者]
    
    style A fill:#e3f2fd
    style B fill:#e3f2fd
    style C fill:#fff3e0
    style D fill:#fff3e0
    style E fill:#e8f5e9
    style F fill:#e8f5e9
    style G fill:#fce4ec
```

### Workflow 文件存放位置

```
your-repository/
├── .github/
│   └── workflows/
│       ├── ci.yml         # CI 工作流
│       ├── deploy.yml     # 部署工作流
│       └── test.yml       # 测试工作流
├── src/
└── README.md
```

> ⚠️ **重要**: Workflow 文件必须存放在 `.github/workflows/` 目录下！

---

## 💻 代码示例

### 示例 1: 最简单的 Workflow

```yaml
# .github/workflows/hello.yml
name: Hello World

on: push

jobs:
  greeting:
    runs-on: ubuntu-latest
    steps:
      - name: Say Hello
        run: echo "Hello, GitHub Actions! 🎉"
```

#### 逐行解析

| 行号 | 代码 | 说明 |
|------|------|------|
| 1 | `name: Hello World` | 工作流名称，显示在 Actions 页面 |
| 3 | `on: push` | 触发事件：代码推送时触发 |
| 5 | `jobs:` | 作业定义开始 |
| 6 | `greeting:` | 作业 ID (自定义名称) |
| 7 | `runs-on: ubuntu-latest` | 运行环境：最新 Ubuntu |
| 8 | `steps:` | 步骤定义开始 |
| 9 | `- name: Say Hello` | 步骤名称 |
| 10 | `run: echo "..."` | 执行的命令 |

---

### 示例 2: 包含多个步骤的 Workflow

```yaml
# .github/workflows/multi-steps.yml
name: Multi-Step Demo

on:
  push:
    branches: [main]

jobs:
  demo:
    runs-on: ubuntu-latest
    
    steps:
      - name: 步骤1 - 显示开始信息
        run: echo "🚀 Workflow 开始执行..."
      
      - name: 步骤2 - 检出代码
        uses: actions/checkout@v4
      
      - name: 步骤3 - 查看文件列表
        run: |
          echo "📁 当前目录文件:"
          ls -la
      
      - name: 步骤4 - 显示系统信息
        run: |
          echo "💻 系统信息:"
          echo "操作系统: $(uname -a)"
          echo "当前用户: $(whoami)"
          echo "当前时间: $(date)"
      
      - name: 步骤5 - 显示完成信息
        run: echo "✅ Workflow 执行完成!"
```

---

### 示例 3: 包含 Node.js 环境的 Workflow

```yaml
# .github/workflows/node-demo.yml
name: Node.js Demo

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    
    steps:
      - name: 检出代码
        uses: actions/checkout@v4
      
      - name: 设置 Node.js 环境
        uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - name: 显示 Node.js 版本
        run: |
          echo "Node.js 版本: $(node --version)"
          echo "npm 版本: $(npm --version)"
      
      - name: 安装依赖
        run: npm install
      
      - name: 运行测试
        run: npm test
```

---

## 📊 执行流程可视化

```mermaid
sequenceDiagram
    participant D as 开发者
    participant G as GitHub
    participant R as Runner
    
    D->>G: git push
    G->>G: 检测 .github/workflows/*.yml
    G->>G: 匹配触发条件 (on: push)
    G->>R: 分配 ubuntu-latest Runner
    
    rect rgb(240, 248, 255)
        Note over R: 执行 Job: demo
        R->>R: Step 1: 显示开始信息
        R->>R: Step 2: checkout 代码
        R->>R: Step 3: 查看文件列表
        R->>R: Step 4: 显示系统信息
        R->>R: Step 5: 显示完成信息
    end
    
    R->>G: 报告执行结果
    G->>D: 显示状态徽章 ✅
```

---

## 🛠️ 实战操作步骤

### Step 1: 创建 Workflow 目录

```bash
# 在仓库根目录执行
mkdir -p .github/workflows
```

### Step 2: 创建 Workflow 文件

```bash
# 创建你的第一个 workflow 文件
touch .github/workflows/first-workflow.yml
```

### Step 3: 编写 Workflow 内容

将以下内容复制到 `first-workflow.yml`:

```yaml
name: My First Workflow

on:
  push:
    branches: [main]
  workflow_dispatch:  # 允许手动触发

jobs:
  welcome:
    runs-on: ubuntu-latest
    
    steps:
      - name: 欢迎信息
        run: |
          echo "=========================================="
          echo "   🎉 欢迎使用 GitHub Actions!"
          echo "=========================================="
          echo ""
          echo "📌 仓库: ${{ github.repository }}"
          echo "👤 触发者: ${{ github.actor }}"
          echo "🌿 分支: ${{ github.ref_name }}"
          echo "📝 提交: ${{ github.sha }}"
          echo ""
          echo "=========================================="
```

### Step 4: 提交并推送

```bash
git add .github/workflows/first-workflow.yml
git commit -m "Add first GitHub Actions workflow"
git push origin main
```

### Step 5: 查看执行结果

1. 打开你的 GitHub 仓库
2. 点击 **Actions** 标签
3. 查看工作流运行状态

---

## 📊 Actions 页面导航

```mermaid
flowchart TB
    subgraph GitHub界面
        A[仓库主页] --> B[Actions 标签]
        B --> C[工作流列表]
        C --> D[运行历史]
        D --> E[运行详情]
        E --> F[Job 日志]
    end
    
    style A fill:#e3f2fd
    style B fill:#fff3e0
    style F fill:#e8f5e9
```

### 运行状态说明

| 状态 | 图标 | 含义 |
|------|------|------|
| Queued | 🟡 | 等待 Runner |
| In Progress | 🔵 | 正在执行 |
| Success | ✅ | 执行成功 |
| Failure | ❌ | 执行失败 |
| Cancelled | ⚫ | 被取消 |
| Skipped | ⏭️ | 被跳过 |

---

## ⚠️ 常见问题

### Q1: Workflow 没有触发？

**检查清单:**
- [ ] 文件路径是否正确？(`.github/workflows/`)
- [ ] 文件扩展名是否正确？(`.yml` 或 `.yaml`)
- [ ] YAML 语法是否正确？
- [ ] 触发事件是否匹配？

```yaml
# ❌ 错误：文件位置
github/workflows/ci.yml    # 缺少点号

# ✅ 正确：文件位置
.github/workflows/ci.yml
```

### Q2: YAML 语法错误？

```yaml
# ❌ 错误：缩进不一致
jobs:
  build:
   runs-on: ubuntu-latest  # 错误缩进
    steps:
      - run: echo "test"

# ✅ 正确：统一使用 2 空格缩进
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "test"
```

### Q3: 权限问题？

```yaml
# 如果需要写入权限，添加 permissions
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4
```

---

## 🎯 练习

### 练习 1: 创建基础 Workflow

创建一个名为 `practice.yml` 的 workflow，要求：
1. 在 push 到 main 分支时触发
2. 包含 3 个步骤
3. 显示当前日期、仓库名称和分支名

<details>
<summary>💡 参考答案</summary>

```yaml
name: Practice Workflow

on:
  push:
    branches: [main]

jobs:
  practice:
    runs-on: ubuntu-latest
    steps:
      - name: 显示日期
        run: echo "当前日期: $(date)"
      
      - name: 显示仓库名
        run: echo "仓库: ${{ github.repository }}"
      
      - name: 显示分支名
        run: echo "分支: ${{ github.ref_name }}"
```
</details>

### 练习 2: 手动触发 Workflow

修改上面的 workflow，添加手动触发功能，并测试：
1. 添加 `workflow_dispatch` 事件
2. 在 GitHub Actions 页面手动运行

### 练习 3: 多 Job Workflow

创建一个包含两个 Job 的 workflow：
1. Job 1: `info` - 显示系统信息
2. Job 2: `greet` - 显示问候语 (需要等 Job 1 完成)

<details>
<summary>💡 参考答案</summary>

```yaml
name: Multi-Job Practice

on: workflow_dispatch

jobs:
  info:
    runs-on: ubuntu-latest
    steps:
      - name: 系统信息
        run: |
          echo "OS: $(uname -s)"
          echo "Arch: $(uname -m)"
  
  greet:
    runs-on: ubuntu-latest
    needs: info
    steps:
      - name: 问候
        run: echo "Hello from Job 2! 👋"
```
</details>

---

## 📝 总结

### 本章要点

| 要点 | 说明 |
|------|------|
| **文件位置** | `.github/workflows/*.yml` |
| **基本结构** | name → on → jobs → steps |
| **触发方式** | push、pull_request、workflow_dispatch 等 |
| **运行环境** | runs-on 指定 Runner 类型 |
| **执行命令** | run 执行 shell 命令 |
| **使用 Action** | uses 引用预定义 Action |

### Workflow 文件基本模板

```yaml
name: [工作流名称]

on:
  [触发事件]

jobs:
  [作业ID]:
    runs-on: [运行环境]
    steps:
      - name: [步骤名称]
        run: [命令]
      
      - name: [步骤名称]
        uses: [action]
```

### 创建 Workflow 检查清单

- [ ] 创建 `.github/workflows/` 目录
- [ ] 创建 `.yml` 文件
- [ ] 定义 `name` (工作流名称)
- [ ] 定义 `on` (触发事件)
- [ ] 定义 `jobs` (作业)
- [ ] 定义 `runs-on` (运行环境)
- [ ] 定义 `steps` (步骤)
- [ ] 提交并推送代码
- [ ] 在 Actions 页面验证

---

**上一章**: [1.2 核心概念与术语](../1.2-core-concepts/)  
**下一章**: [2.1 YAML 基础与 Workflow 结构](../../2-workflow-syntax/2.1-yaml-basics/)
