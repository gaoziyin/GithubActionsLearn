# 2.1 YAML 基础与 Workflow 结构

## 📚 概念介绍

YAML (YAML Ain't Markup Language) 是一种人类可读的数据序列化语言，GitHub Actions 使用 YAML 文件来定义工作流。本章将详细介绍 YAML 语法基础和 Workflow 文件的完整结构。

## 🔧 YAML 语法基础

### 基本语法规则

```mermaid
mindmap
  root((YAML语法))
    缩进规则
      使用空格
      禁止Tab
      通常2空格
    数据类型
      字符串
      数字
      布尔值
      列表
      对象
    注释
      井号开头
      行末注释
    特殊符号
      冒号分隔键值
      短横线列表
      竖线多行文本
```

### 1️⃣ 键值对 (Key-Value)

```yaml
# 基本键值对
name: My Workflow
version: 1.0

# 嵌套对象
person:
  name: John
  age: 30
  city: Beijing
```

### 2️⃣ 列表 (Arrays)

```yaml
# 短横线列表
fruits:
  - apple
  - banana
  - orange

# 单行写法
colors: [red, green, blue]

# 对象列表
steps:
  - name: Step 1
    run: echo "first"
  - name: Step 2
    run: echo "second"
```

### 3️⃣ 多行字符串

```yaml
# 保留换行符 (|)
script: |
  echo "Line 1"
  echo "Line 2"
  echo "Line 3"

# 折叠换行符 (>)
description: >
  This is a very long
  description that will
  be folded into one line.
```

### 4️⃣ 布尔值和特殊值

```yaml
# 布尔值
enabled: true
disabled: false

# 空值
empty_value: null
also_null: ~

# 字符串中的特殊字符需要引号
message: "Contains: colon"
path: 'C:\Users\name'
```

---

## 📋 Workflow 文件完整结构

```mermaid
flowchart TB
    subgraph Workflow文件结构
        A[name: 工作流名称]
        B[run-name: 运行名称]
        C[on: 触发条件]
        D[permissions: 权限]
        E[env: 环境变量]
        F[defaults: 默认配置]
        G[concurrency: 并发控制]
        H[jobs: 作业定义]
    end
    
    A --> B --> C --> D --> E --> F --> G --> H
    
    style A fill:#e3f2fd
    style C fill:#fff3e0
    style H fill:#e8f5e9
```

### 顶层关键字一览

| 关键字 | 必需 | 说明 |
|--------|------|------|
| `name` | 否 | 工作流名称 |
| `run-name` | 否 | 运行显示名称 |
| `on` | **是** | 触发事件 |
| `permissions` | 否 | GITHUB_TOKEN 权限 |
| `env` | 否 | 全局环境变量 |
| `defaults` | 否 | 默认配置 |
| `concurrency` | 否 | 并发控制 |
| `jobs` | **是** | 作业定义 |

---

## 💻 完整示例解析

```yaml
# ============================================
# 1. 基本信息
# ============================================
name: Complete Workflow Example
run-name: Deploy by @${{ github.actor }}

# ============================================
# 2. 触发条件
# ============================================
on:
  push:
    branches:
      - main
      - 'releases/**'
    paths:
      - 'src/**'
      - '!src/**/*.md'
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 0 * * 1'  # 每周一午夜
  workflow_dispatch:
    inputs:
      environment:
        description: 'Deployment environment'
        required: true
        default: 'staging'
        type: choice
        options:
          - staging
          - production

# ============================================
# 3. 权限配置
# ============================================
permissions:
  contents: read
  packages: write
  issues: write

# ============================================
# 4. 全局环境变量
# ============================================
env:
  NODE_VERSION: '20'
  CI: true

# ============================================
# 5. 默认配置
# ============================================
defaults:
  run:
    shell: bash
    working-directory: ./src

# ============================================
# 6. 并发控制
# ============================================
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

# ============================================
# 7. 作业定义
# ============================================
jobs:
  build:
    name: Build Application
    runs-on: ubuntu-latest
    
    outputs:
      version: ${{ steps.version.outputs.value }}
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - name: Get version
        id: version
        run: echo "value=1.0.0" >> $GITHUB_OUTPUT
      
      - name: Build
        run: npm run build

  deploy:
    name: Deploy
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/main'
    
    environment:
      name: production
      url: https://example.com
    
    steps:
      - name: Deploy
        run: echo "Deploying version ${{ needs.build.outputs.version }}"
```

---

## 📊 Jobs 结构详解

```mermaid
flowchart TB
    subgraph Job结构
        A[job_id: 作业标识]
        B[name: 显示名称]
        C[runs-on: 运行环境]
        D[needs: 依赖]
        E[if: 条件]
        F[environment: 环境]
        G[env: 环境变量]
        H[outputs: 输出]
        I[steps: 步骤]
    end
    
    A --> B --> C --> D --> E --> F --> G --> H --> I
    
    style A fill:#bbdefb
    style C fill:#c8e6c9
    style I fill:#fff9c4
```

### Job 关键字详解

```yaml
jobs:
  example-job:
    # 显示名称
    name: Example Job
    
    # 运行环境 (必需)
    runs-on: ubuntu-latest
    
    # 依赖的其他 job
    needs: [build, test]
    
    # 条件执行
    if: github.event_name == 'push'
    
    # 超时设置 (分钟)
    timeout-minutes: 30
    
    # 策略配置
    strategy:
      fail-fast: false
      matrix:
        node: [16, 18, 20]
    
    # 容器环境
    container:
      image: node:20
    
    # 服务容器
    services:
      postgres:
        image: postgres:15
    
    # 环境变量
    env:
      MY_VAR: value
    
    # 输出变量
    outputs:
      result: ${{ steps.step1.outputs.result }}
    
    # 步骤定义
    steps:
      - run: echo "Hello"
```

---

## 📊 Steps 结构详解

```yaml
steps:
  # 使用 Action
  - name: Checkout code
    id: checkout
    uses: actions/checkout@v4
    with:
      fetch-depth: 0
    
  # 执行命令
  - name: Run script
    id: script
    run: |
      echo "Running script..."
      echo "result=success" >> $GITHUB_OUTPUT
    shell: bash
    working-directory: ./src
    env:
      MY_VAR: value
    if: success()
    continue-on-error: false
    timeout-minutes: 10
```

### Step 关键字说明

| 关键字 | 说明 |
|--------|------|
| `name` | 步骤名称 |
| `id` | 步骤标识符，用于引用 |
| `uses` | 使用的 Action |
| `run` | 执行的命令 |
| `with` | Action 的输入参数 |
| `env` | 步骤环境变量 |
| `if` | 条件表达式 |
| `shell` | 使用的 shell |
| `working-directory` | 工作目录 |
| `continue-on-error` | 失败是否继续 |
| `timeout-minutes` | 超时时间 |

---

## 🎯 练习

### 练习 1: YAML 语法练习

将以下 JSON 转换为 YAML：

```json
{
  "workflow": {
    "name": "Test",
    "jobs": ["build", "test", "deploy"],
    "config": {
      "timeout": 30,
      "retry": true
    }
  }
}
```

<details>
<summary>💡 参考答案</summary>

```yaml
workflow:
  name: Test
  jobs:
    - build
    - test
    - deploy
  config:
    timeout: 30
    retry: true
```
</details>

### 练习 2: 编写完整 Workflow

创建一个包含以下要素的 workflow：
- 名称: "My Complete Workflow"
- 触发: push 到 main 和 develop 分支
- 全局环境变量: `APP_ENV=production`
- 两个 jobs: `lint` 和 `build`
- `build` 依赖 `lint`

### 练习 3: 识别错误

找出以下 YAML 的错误：

```yaml
name: Broken Workflow
on: push
jobs:
  build:
  runs-on: ubuntu-latest
    steps:
      - name: Test
      run: echo "test"
```

<details>
<summary>💡 参考答案</summary>

错误点：
1. `runs-on` 缩进错误，应该在 `build:` 下一级
2. `run` 缩进错误，应该与 `name` 同级

正确写法：
```yaml
name: Broken Workflow
on: push
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Test
        run: echo "test"
```
</details>

---

## 📝 总结

### YAML 语法要点

| 要点 | 说明 |
|------|------|
| 缩进 | 使用空格（通常2个），禁止 Tab |
| 键值对 | `key: value` |
| 列表 | `- item` 或 `[a, b, c]` |
| 多行 | `|` 保留换行，`>` 折叠换行 |
| 注释 | `#` 开头 |

### Workflow 文件必需元素

```yaml
on: [trigger]     # 触发条件（必需）

jobs:             # 作业定义（必需）
  job-id:
    runs-on: runner  # 运行环境（必需）
    steps:           # 步骤（必需）
      - run: command
```

### 最佳实践

1. ✅ 始终使用 2 空格缩进
2. ✅ 为步骤添加 `name` 提高可读性
3. ✅ 使用 `id` 以便引用步骤输出
4. ✅ 复杂命令使用 `|` 多行格式
5. ✅ 敏感信息使用 secrets

---

**上一章**: [1.3 第一个 Workflow](../../1-basics/1.3-first-workflow/)  
**下一章**: [2.2 触发器详解](../2.2-triggers/)
