# 2.2 触发器 (Triggers) 详解

## 📚 概念介绍

触发器定义了什么情况下工作流会被执行。GitHub Actions 支持多种触发机制，从代码事件到定时任务，再到手动触发。

## 🔧 触发器分类

```mermaid
mindmap
  root((触发器类型))
    代码事件
      push
      pull_request
      create
      delete
    仓库事件
      issues
      issue_comment
      release
      fork
      star
    调度事件
      schedule
    手动触发
      workflow_dispatch
      repository_dispatch
    工作流事件
      workflow_run
      workflow_call
```

---

## 📋 常用触发器详解

### 1️⃣ push - 代码推送

```yaml
on:
  push:
    # 分支过滤
    branches:
      - main
      - 'releases/**'      # 通配符
      - '!releases/**-beta' # 排除
    
    # 标签过滤
    tags:
      - v*                 # 以 v 开头的标签
      - '!v*-rc*'          # 排除 rc 版本
    
    # 路径过滤
    paths:
      - 'src/**'
      - '**.js'
      - '!docs/**'         # 排除 docs 目录
    
    # 路径忽略（与 paths 互斥）
    paths-ignore:
      - '**.md'
      - 'docs/**'
```

#### 分支和标签过滤规则

```mermaid
flowchart LR
    subgraph 匹配规则
        A["main"] --> A1["精确匹配 main"]
        B["releases/**"] --> B1["匹配 releases/下所有"]
        C["feature/*"] --> C1["匹配 feature/一级"]
        D["!main"] --> D1["排除 main"]
    end
```

---

### 2️⃣ pull_request - PR 事件

```yaml
on:
  pull_request:
    # 事件类型
    types:
      - opened          # PR 创建
      - synchronize     # PR 更新
      - reopened        # PR 重新打开
      - closed          # PR 关闭
      - ready_for_review # 准备好审查
    
    # 目标分支
    branches:
      - main
      - develop
    
    # 路径过滤
    paths:
      - 'src/**'
```

#### PR 事件类型

| 类型 | 触发时机 |
|------|----------|
| `opened` | 创建新 PR |
| `synchronize` | 向 PR 推送新提交 |
| `closed` | PR 被关闭 |
| `merged` | PR 被合并（无，用 closed + merged 判断）|
| `reopened` | 重新打开 PR |
| `ready_for_review` | 从草稿变为正式 |
| `converted_to_draft` | 转换为草稿 |
| `labeled` | 添加标签 |
| `unlabeled` | 移除标签 |
| `review_requested` | 请求审查 |

```mermaid
sequenceDiagram
    participant Dev as 开发者
    participant PR as Pull Request
    participant WF as Workflow
    
    Dev->>PR: 创建 PR
    PR->>WF: opened 事件
    
    Dev->>PR: 推送新代码
    PR->>WF: synchronize 事件
    
    Dev->>PR: 合并 PR
    PR->>WF: closed 事件 (merged=true)
```

---

### 3️⃣ schedule - 定时触发

使用 POSIX cron 表达式定义执行时间（UTC 时区）：

```yaml
on:
  schedule:
    # 每天 UTC 0:00（北京时间 8:00）
    - cron: '0 0 * * *'
    
    # 每周一 UTC 9:00
    - cron: '0 9 * * 1'
    
    # 每月1号 0:00
    - cron: '0 0 1 * *'
    
    # 每15分钟
    - cron: '*/15 * * * *'
```

#### Cron 表达式格式

```
┌───────────── 分钟 (0 - 59)
│ ┌───────────── 小时 (0 - 23)
│ │ ┌───────────── 日期 (1 - 31)
│ │ │ ┌───────────── 月份 (1 - 12)
│ │ │ │ ┌───────────── 星期 (0 - 6, 0=周日)
│ │ │ │ │
* * * * *
```

| 示例 | 说明 |
|------|------|
| `0 0 * * *` | 每天午夜 |
| `0 */6 * * *` | 每6小时 |
| `30 9 * * 1-5` | 工作日 9:30 |
| `0 0 1,15 * *` | 每月1号和15号 |

> ⚠️ **注意**: 定时触发有最短间隔限制（5分钟），且在仓库活跃度低时可能延迟。

---

### 4️⃣ workflow_dispatch - 手动触发

```yaml
on:
  workflow_dispatch:
    inputs:
      # 选择类型
      environment:
        description: '部署环境'
        required: true
        default: 'staging'
        type: choice
        options:
          - staging
          - production
      
      # 布尔类型
      dry-run:
        description: '模拟运行'
        required: false
        type: boolean
        default: false
      
      # 字符串类型
      version:
        description: '版本号'
        required: true
        type: string
      
      # 环境类型
      target:
        description: '目标环境'
        type: environment

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: 显示输入参数
        run: |
          echo "Environment: ${{ inputs.environment }}"
          echo "Dry run: ${{ inputs.dry-run }}"
          echo "Version: ${{ inputs.version }}"
```

```mermaid
flowchart LR
    A[Actions 页面] --> B[选择 Workflow]
    B --> C[点击 Run workflow]
    C --> D[填写输入参数]
    D --> E[开始执行]
    
    style C fill:#c8e6c9
```

---

### 5️⃣ workflow_run - 工作流完成后触发

```yaml
on:
  workflow_run:
    workflows: ["Build"]      # 监听的工作流名称
    types:
      - completed            # 完成时触发
    branches:
      - main

jobs:
  on-success:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    steps:
      - run: echo "Build succeeded!"
  
  on-failure:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'failure' }}
    steps:
      - run: echo "Build failed!"
```

```mermaid
sequenceDiagram
    participant WF1 as Workflow: Build
    participant GH as GitHub
    participant WF2 as Workflow: Deploy
    
    WF1->>GH: 执行完成
    GH->>WF2: workflow_run 事件
    WF2->>WF2: 检查 conclusion
    alt conclusion == success
        WF2->>WF2: 执行部署
    else conclusion == failure
        WF2->>WF2: 发送通知
    end
```

---

### 6️⃣ workflow_call - 可复用工作流

```yaml
# 被调用的工作流 (.github/workflows/reusable.yml)
on:
  workflow_call:
    inputs:
      config-path:
        required: true
        type: string
    secrets:
      token:
        required: true
    outputs:
      result:
        description: "执行结果"
        value: ${{ jobs.build.outputs.result }}

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      result: ${{ steps.step1.outputs.result }}
    steps:
      - id: step1
        run: echo "result=success" >> $GITHUB_OUTPUT
```

```yaml
# 调用方工作流
jobs:
  call-workflow:
    uses: owner/repo/.github/workflows/reusable.yml@main
    with:
      config-path: ./config.json
    secrets:
      token: ${{ secrets.MY_TOKEN }}
```

---

### 7️⃣ 其他常用事件

```yaml
on:
  # Issue 相关
  issues:
    types: [opened, edited, deleted, labeled]
  
  issue_comment:
    types: [created, edited, deleted]
  
  # 发布相关
  release:
    types: [published, created, released]
  
  # 标签相关
  create:  # 创建分支或标签
  delete:  # 删除分支或标签
  
  # 其他
  fork:    # 仓库被 fork
  star:    # 仓库被 star
    types: [created, deleted]
  
  watch:   # 仓库被 watch
    types: [started]
  
  # 外部触发
  repository_dispatch:
    types: [custom-event]
```

---

## 📊 事件过滤器对比

```mermaid
flowchart TB
    subgraph 过滤器类型
        A[branches] --> A1["匹配目标分支"]
        B[branches-ignore] --> B1["排除目标分支"]
        C[paths] --> C1["匹配文件路径"]
        D[paths-ignore] --> D1["排除文件路径"]
        E[tags] --> E1["匹配标签"]
        F[tags-ignore] --> F1["排除标签"]
    end
    
    Note1["branches 与 branches-ignore 互斥"]
    Note2["paths 与 paths-ignore 互斥"]
```

### 过滤器优先级

```yaml
# 组合使用多个过滤器时，使用 AND 逻辑
on:
  push:
    branches:
      - main        # 必须是 main 分支
    paths:
      - 'src/**'    # 且修改了 src 目录

# 结果：只有 main 分支的 src 目录变更才触发
```

---

## 💻 代码示例

### 完整的多触发器配置

```yaml
name: Multi-Trigger Workflow

on:
  # 代码推送
  push:
    branches: [main, develop]
    paths-ignore:
      - '**.md'
      - 'docs/**'
  
  # PR 检查
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]
  
  # 定时构建
  schedule:
    - cron: '0 2 * * *'  # 每天凌晨2点
  
  # 手动触发
  workflow_dispatch:
    inputs:
      log_level:
        description: '日志级别'
        required: false
        default: 'info'
        type: choice
        options:
          - debug
          - info
          - warn
          - error

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: 显示触发信息
        run: |
          echo "事件类型: ${{ github.event_name }}"
          echo "分支: ${{ github.ref }}"
          echo "触发者: ${{ github.actor }}"
          
          # 手动触发时显示输入
          if [ "${{ github.event_name }}" == "workflow_dispatch" ]; then
            echo "日志级别: ${{ inputs.log_level }}"
          fi
```

---

## 🎯 练习

### 练习 1: 设计触发策略

为以下场景设计合适的触发配置：
1. 只在 main 分支的 PR 合并后触发
2. 只在修改 `.js` 或 `.ts` 文件时触发
3. 排除 `test/` 目录的变更

<details>
<summary>💡 参考答案</summary>

```yaml
on:
  push:
    branches: [main]
    paths:
      - '**.js'
      - '**.ts'
      - '!test/**'
```
</details>

### 练习 2: 配置定时任务

创建一个定时任务：
- 工作日（周一到周五）早上 9:00（UTC）执行
- 同时支持手动触发

<details>
<summary>💡 参考答案</summary>

```yaml
on:
  schedule:
    - cron: '0 9 * * 1-5'
  workflow_dispatch:
```
</details>

### 练习 3: 手动触发配置

设计一个部署工作流的手动触发配置：
- 必选环境（dev/staging/prod）
- 可选版本号
- 可选是否跳过测试（布尔）

---

## 📝 总结

### 常用触发器速查

| 触发器 | 用途 | 示例场景 |
|--------|------|----------|
| `push` | 代码推送 | CI 构建 |
| `pull_request` | PR 事件 | 代码审查 |
| `schedule` | 定时任务 | 每日构建 |
| `workflow_dispatch` | 手动触发 | 发布部署 |
| `workflow_run` | 工作流链 | 构建后部署 |
| `release` | 版本发布 | 发布自动化 |

### 过滤器使用建议

| 场景 | 推荐配置 |
|------|----------|
| CI 测试 | `push` + `pull_request` + paths |
| 每日构建 | `schedule` |
| 生产部署 | `workflow_dispatch` + 输入验证 |
| 发布流程 | `release: [published]` |

### 最佳实践

1. ✅ 使用路径过滤减少不必要的运行
2. ✅ 为手动触发添加输入验证
3. ✅ 定时任务考虑时区转换
4. ✅ 复杂流程使用 `workflow_run` 链接
5. ⚠️ 避免过于频繁的触发

---

**上一章**: [2.1 YAML 基础与 Workflow 结构](../2.1-yaml-basics/)  
**下一章**: [2.3 Jobs 和 Steps 配置](../2.3-jobs-steps/)
