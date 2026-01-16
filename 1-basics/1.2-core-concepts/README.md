# 1.2 核心概念与术语

## 📚 概念介绍

在使用 GitHub Actions 之前，理解其核心概念和术语至关重要。本章将深入讲解 GitHub Actions 的五大核心组件。

## 🔧 核心术语详解

### 组件层级关系

```mermaid
graph TB
    subgraph Repository[仓库 Repository]
        subgraph Workflow[Workflow 工作流]
            subgraph Job1[Job 作业1]
                S1[Step 步骤1]
                S2[Step 步骤2]
                S3[Step 步骤3]
            end
            subgraph Job2[Job 作业2]
                S4[Step 步骤4]
                S5[Step 步骤5]
            end
        end
    end
    
    Event[Event 事件] -->|触发| Workflow
    Runner1[Runner] -.执行.-> Job1
    Runner2[Runner] -.执行.-> Job2
    
    style Event fill:#ffcdd2
    style Workflow fill:#c8e6c9
    style Job1 fill:#bbdefb
    style Job2 fill:#bbdefb
```

---

### 1️⃣ Workflow (工作流)

**定义**: 可配置的自动化流程，由一个或多个 Job 组成。

| 属性 | 说明 |
|------|------|
| **存储位置** | `.github/workflows/` 目录 |
| **文件格式** | YAML (`.yml` 或 `.yaml`) |
| **触发方式** | 事件触发、定时触发、手动触发 |
| **数量限制** | 每个仓库可有多个工作流 |

```yaml
# .github/workflows/ci.yml - 这是一个 Workflow
name: CI Pipeline

on: push

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building..."
```

---

### 2️⃣ Event (事件)

**定义**: 触发工作流运行的特定活动。

```mermaid
mindmap
  root((Events 事件))
    代码相关
      push
      pull_request
      create
      delete
    Issue相关
      issues
      issue_comment
    发布相关
      release
      deployment
    调度相关
      schedule
      workflow_dispatch
    外部触发
      repository_dispatch
      webhook
```

#### 常用事件一览

| 事件 | 触发时机 | 使用场景 |
|------|----------|----------|
| `push` | 推送代码到仓库 | 持续集成 |
| `pull_request` | PR 创建/更新 | 代码审查检查 |
| `schedule` | 定时触发 (cron) | 每日构建、清理任务 |
| `workflow_dispatch` | 手动触发 | 按需部署 |
| `release` | 发布版本 | 版本发布自动化 |

```yaml
# 多事件触发示例
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 0 * * *'  # 每天午夜
  workflow_dispatch:  # 允许手动触发
```

---

### 3️⃣ Job (作业)

**定义**: 工作流中的一组 Steps，在同一个 Runner 上执行。

```mermaid
flowchart LR
    subgraph 并行执行
        Job1[Job: build]
        Job2[Job: test]
    end
    
    subgraph 依赖执行
        Job3[Job: deploy]
    end
    
    Job1 --> Job3
    Job2 --> Job3
    
    style Job1 fill:#bbdefb
    style Job2 fill:#bbdefb
    style Job3 fill:#c8e6c9
```

#### Job 的关键特性

| 特性 | 说明 |
|------|------|
| **并行执行** | 默认情况下，多个 Job 并行运行 |
| **依赖关系** | 使用 `needs` 关键字定义依赖 |
| **独立环境** | 每个 Job 在独立的 Runner 上运行 |
| **数据传递** | 通过 artifacts 或 outputs 传递数据 |

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building..."
  
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Testing..."
  
  deploy:
    runs-on: ubuntu-latest
    needs: [build, test]  # 等待 build 和 test 完成
    steps:
      - run: echo "Deploying..."
```

---

### 4️⃣ Step (步骤)

**定义**: Job 中的单个任务，可以执行命令或使用 Action。

#### Step 的两种类型

```mermaid
flowchart TB
    Step[Step 步骤]
    Step --> Run[run: 执行命令]
    Step --> Uses[uses: 使用Action]
    
    Run --> Shell[Shell命令]
    Run --> Script[脚本文件]
    
    Uses --> Official[官方Action]
    Uses --> Community[社区Action]
    Uses --> Custom[自定义Action]
    
    style Step fill:#fff9c4
    style Run fill:#c8e6c9
    style Uses fill:#bbdefb
```

```yaml
steps:
  # 类型1: 使用 run 执行命令
  - name: 执行 Shell 命令
    run: echo "Hello World"
  
  # 类型2: 使用 uses 引用 Action
  - name: 检出代码
    uses: actions/checkout@v4
  
  # 多行命令
  - name: 多行脚本
    run: |
      echo "第一行"
      echo "第二行"
      npm install
```

#### Step 执行顺序

```mermaid
sequenceDiagram
    participant J as Job
    participant S1 as Step 1
    participant S2 as Step 2
    participant S3 as Step 3
    
    J->>S1: 执行
    S1-->>J: 成功 ✓
    J->>S2: 执行
    S2-->>J: 成功 ✓
    J->>S3: 执行
    S3-->>J: 成功 ✓
    
    Note over J,S3: Steps 按顺序串行执行
```

---

### 5️⃣ Action (动作)

**定义**: 可复用的代码单元，是 GitHub Actions 的最小构建块。

#### Action 来源

| 来源 | 示例 | 说明 |
|------|------|------|
| **官方** | `actions/checkout` | GitHub 官方维护 |
| **社区** | `docker/build-push-action` | 第三方开发者 |
| **私有** | `./.github/actions/my-action` | 仓库内自定义 |

```yaml
steps:
  # 使用版本标签 (推荐)
  - uses: actions/checkout@v4
  
  # 使用完整 SHA (最安全)
  - uses: actions/setup-node@5e21ff4d9bc1a8cf6de233a3057d20ec6b3fb69d
  
  # 使用分支 (不推荐)
  - uses: actions/checkout@main
  
  # 使用本地 Action
  - uses: ./.github/actions/my-action
```

---

### 6️⃣ Runner (运行器)

**定义**: 执行 Workflow 的服务器环境。

```mermaid
flowchart TB
    subgraph GitHub托管[GitHub-hosted Runners]
        Ubuntu[ubuntu-latest]
        Windows[windows-latest]
        MacOS[macos-latest]
    end
    
    subgraph 自托管[Self-hosted Runners]
        Custom1[自定义Linux]
        Custom2[自定义Windows]
        Custom3[特殊硬件]
    end
    
    Workflow[Workflow] --> GitHub托管
    Workflow --> 自托管
    
    style GitHub托管 fill:#c8e6c9
    style 自托管 fill:#bbdefb
```

#### Runner 类型对比

| 特性 | GitHub 托管 | 自托管 |
|------|------------|--------|
| **维护** | GitHub 负责 | 用户负责 |
| **成本** | 按分钟计费 | 自行承担硬件成本 |
| **环境** | 标准化环境 | 完全自定义 |
| **网络** | 公网访问 | 可访问内网 |
| **持久化** | 每次运行后重置 | 可保留状态 |

```yaml
jobs:
  # 使用 GitHub 托管 Runner
  build-on-github:
    runs-on: ubuntu-latest
    
  # 使用自托管 Runner
  build-on-self-hosted:
    runs-on: self-hosted
    
  # 使用特定标签的 Runner
  build-on-custom:
    runs-on: [self-hosted, linux, x64, gpu]
```

---

## 📊 完整架构图

```mermaid
flowchart TB
    subgraph Trigger[触发层]
        E1[Push Event]
        E2[PR Event]
        E3[Schedule]
        E4[Manual]
    end
    
    subgraph Config[配置层]
        W1[Workflow 1]
        W2[Workflow 2]
    end
    
    subgraph Execution[执行层]
        subgraph J1[Job: Build]
            S1[Checkout]
            S2[Install]
            S3[Build]
        end
        subgraph J2[Job: Test]
            S4[Checkout]
            S5[Test]
        end
        subgraph J3[Job: Deploy]
            S6[Deploy]
        end
    end
    
    subgraph Runners[运行器层]
        R1[Ubuntu Runner]
        R2[Windows Runner]
    end
    
    E1 & E2 & E3 & E4 --> W1 & W2
    W1 --> J1 & J2
    W2 --> J3
    J1 -.-> R1
    J2 -.-> R1
    J3 -.-> R2
    J1 & J2 --> J3
    
    style Trigger fill:#ffcdd2
    style Config fill:#c8e6c9
    style Execution fill:#bbdefb
    style Runners fill:#fff9c4
```

---

## 💻 代码示例

### 完整的多 Job 工作流

```yaml
name: Complete CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  # Job 1: 代码检查
  lint:
    name: 代码质量检查
    runs-on: ubuntu-latest
    steps:
      - name: 检出代码
        uses: actions/checkout@v4
      
      - name: 运行 ESLint
        run: npm run lint

  # Job 2: 单元测试
  test:
    name: 运行测试
    runs-on: ubuntu-latest
    steps:
      - name: 检出代码
        uses: actions/checkout@v4
      
      - name: 安装依赖
        run: npm install
      
      - name: 运行测试
        run: npm test

  # Job 3: 构建
  build:
    name: 构建项目
    runs-on: ubuntu-latest
    needs: [lint, test]  # 依赖 lint 和 test
    steps:
      - name: 检出代码
        uses: actions/checkout@v4
      
      - name: 构建
        run: npm run build

  # Job 4: 部署 (仅 main 分支)
  deploy:
    name: 部署到生产
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/main'
    steps:
      - name: 部署
        run: echo "Deploying to production..."
```

---

## 🎯 练习

### 练习 1: 概念理解
回答以下问题：
1. Workflow 和 Job 的区别是什么？
2. Step 可以通过哪两种方式定义？
3. 为什么需要使用 `needs` 关键字？

### 练习 2: 画出关系图
使用纸笔或工具画出一个包含以下内容的工作流结构：
- 1 个 Workflow
- 3 个 Jobs (build, test, deploy)
- 每个 Job 有 2-3 个 Steps
- deploy 依赖 build 和 test

### 练习 3: 阅读真实配置
找一个开源项目的 workflow 文件，标记出：
- [ ] 事件类型
- [ ] 所有的 Jobs
- [ ] Job 之间的依赖关系
- [ ] 使用的 Actions

---

## 📝 总结

### 六大核心概念

| 概念 | 英文 | 作用 | 比喻 |
|------|------|------|------|
| 工作流 | Workflow | 自动化流程定义 | 工厂生产线 |
| 事件 | Event | 触发工作流 | 生产订单 |
| 作业 | Job | 一组相关步骤 | 工作站 |
| 步骤 | Step | 单个任务 | 具体操作 |
| 动作 | Action | 可复用组件 | 标准化工具 |
| 运行器 | Runner | 执行环境 | 工人 |

### 关键要点

```mermaid
flowchart LR
    A[Event] -->|触发| B[Workflow]
    B -->|包含| C[Jobs]
    C -->|包含| D[Steps]
    D -->|执行| E[Actions/Commands]
    F[Runner] -.执行.-> C
    
    style A fill:#ffcdd2
    style B fill:#c8e6c9
    style C fill:#bbdefb
    style D fill:#fff9c4
    style E fill:#e1bee7
    style F fill:#f5f5f5
```

> 💡 **记忆技巧**: Event → Workflow → Job → Step → Action，就像俄罗斯套娃，一层包含一层。

---

**上一章**: [1.1 什么是 GitHub Actions](../1.1-introduction/)  
**下一章**: [1.3 第一个 Workflow](../1.3-first-workflow/)
