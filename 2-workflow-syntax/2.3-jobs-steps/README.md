# 2.3 Jobs 和 Steps 配置

## 📚 概念介绍

Jobs 和 Steps 是 GitHub Actions 的执行核心。Job 是工作流的执行单元，Step 是 Job 中的具体操作。

## 🔧 Jobs 详解

### Job 执行模型

```mermaid
flowchart TB
    subgraph 并行执行
        J1[Job A]
        J2[Job B]
    end
    subgraph 依赖执行
        J3[Job C]
    end
    J1 --> J3
    J2 --> J3
```

### Job 关键配置

```yaml
jobs:
  build:
    name: Build App           # 显示名称
    runs-on: ubuntu-latest    # 运行环境（必需）
    needs: [test, lint]       # 依赖
    if: github.ref == 'refs/heads/main'
    timeout-minutes: 60
    
    outputs:
      version: ${{ steps.ver.outputs.value }}
    
    env:
      NODE_ENV: production
    
    steps:
      - uses: actions/checkout@v4
```

---

## 📋 Job 依赖关系

```yaml
jobs:
  job1:
    runs-on: ubuntu-latest
    steps: [...]
  
  job2:
    runs-on: ubuntu-latest  
    steps: [...]
  
  job3:
    needs: [job1, job2]      # 等待 job1 和 job2
    runs-on: ubuntu-latest
    steps: [...]
```

### 获取依赖 Job 输出

```yaml
jobs:
  producer:
    outputs:
      version: ${{ steps.set.outputs.ver }}
    steps:
      - id: set
        run: echo "ver=1.0.0" >> $GITHUB_OUTPUT

  consumer:
    needs: producer
    steps:
      - run: echo "${{ needs.producer.outputs.version }}"
```

---

## 📋 Steps 详解

### Step 类型

| 类型 | 关键字 | 示例 |
|------|--------|------|
| 执行命令 | `run` | `run: npm build` |
| 使用 Action | `uses` | `uses: actions/checkout@v4` |

### Step 配置

```yaml
steps:
  - name: Checkout
    id: checkout
    uses: actions/checkout@v4
    with:
      fetch-depth: 0
    if: success()
    continue-on-error: false
    timeout-minutes: 5
  
  - name: Build
    run: npm run build
    shell: bash
    working-directory: ./src
    env:
      NODE_ENV: production
```

---

## 📊 数据传递

### Steps 间传递

```yaml
steps:
  - id: step1
    run: echo "value=hello" >> $GITHUB_OUTPUT
  
  - run: echo "${{ steps.step1.outputs.value }}"
```

### Jobs 间传递

```yaml
jobs:
  job1:
    outputs:
      data: ${{ steps.s1.outputs.val }}
    steps:
      - id: s1
        run: echo "val=world" >> $GITHUB_OUTPUT
  
  job2:
    needs: job1
    steps:
      - run: echo "${{ needs.job1.outputs.data }}"
```

---

## 🎯 练习

1. 创建 3 个 jobs: lint → build → deploy 的依赖链
2. 实现 job 间的数据传递

## 📝 总结

| 配置 | Jobs | Steps |
|------|------|-------|
| 依赖 | `needs` | 顺序执行 |
| 条件 | `if` | `if` |
| 输出 | `outputs` | `GITHUB_OUTPUT` |

---

**下一章**: [2.4 环境变量与上下文](../2.4-env-context/)
