# 2.4 环境变量与上下文

## 📚 概念介绍

环境变量和上下文是 GitHub Actions 中传递配置和数据的核心机制。上下文提供了访问工作流运行信息的方式。

## 🔧 环境变量

### 三个层级

```mermaid
flowchart TB
    A[Workflow 级别] --> B[Job 级别]
    B --> C[Step 级别]
    style C fill:#c8e6c9
```

```yaml
env:
  GLOBAL_VAR: workflow-level   # Workflow 级别

jobs:
  build:
    env:
      JOB_VAR: job-level       # Job 级别
    steps:
      - env:
          STEP_VAR: step-level # Step 级别
        run: echo "$GLOBAL_VAR $JOB_VAR $STEP_VAR"
```

### 动态设置环境变量

```yaml
steps:
  - run: echo "MY_VAR=hello" >> $GITHUB_ENV
  - run: echo "$MY_VAR"  # 输出: hello
```

---

## 📋 上下文对象

### 常用上下文

| 上下文 | 说明 | 示例 |
|--------|------|------|
| `github` | 工作流和事件信息 | `github.repository` |
| `env` | 环境变量 | `env.MY_VAR` |
| `secrets` | 密钥 | `secrets.TOKEN` |
| `steps` | 步骤输出 | `steps.id.outputs.key` |
| `needs` | Job 输出 | `needs.job.outputs.key` |
| `matrix` | 矩阵值 | `matrix.os` |

### github 上下文

```yaml
steps:
  - run: |
      echo "仓库: ${{ github.repository }}"
      echo "分支: ${{ github.ref_name }}"
      echo "SHA: ${{ github.sha }}"
      echo "Actor: ${{ github.actor }}"
      echo "事件: ${{ github.event_name }}"
```

### secrets 上下文

```yaml
steps:
  - run: echo "Token: ${{ secrets.MY_TOKEN }}"
    env:
      API_KEY: ${{ secrets.API_KEY }}
```

---

## 📊 表达式语法

### 基本运算

```yaml
if: ${{ github.ref == 'refs/heads/main' }}
if: ${{ github.event_name == 'push' && github.ref == 'refs/heads/main' }}
if: ${{ contains(github.event.head_commit.message, '[skip ci]') }}
```

### 常用函数

| 函数 | 说明 |
|------|------|
| `contains(s, v)` | 字符串包含 |
| `startsWith(s, v)` | 开头匹配 |
| `endsWith(s, v)` | 结尾匹配 |
| `format(s, ...)` | 格式化 |
| `toJSON(v)` | 转 JSON |
| `fromJSON(s)` | 解析 JSON |

### 状态检查函数

```yaml
- if: success()      # 前面成功
- if: failure()      # 前面失败  
- if: always()       # 始终执行
- if: cancelled()    # 被取消
```

---

## 💻 代码示例

```yaml
name: Context Demo

on: push

env:
  APP_NAME: my-app

jobs:
  demo:
    runs-on: ubuntu-latest
    env:
      DEPLOY_ENV: staging
    steps:
      - name: 显示上下文信息
        run: |
          echo "App: ${{ env.APP_NAME }}"
          echo "Env: ${{ env.DEPLOY_ENV }}"
          echo "Repo: ${{ github.repository }}"
          echo "Branch: ${{ github.ref_name }}"
      
      - name: 条件判断
        if: ${{ github.ref == 'refs/heads/main' }}
        run: echo "This is main branch"
```

---

## 🎯 练习

1. 使用 github 上下文显示仓库信息
2. 设置动态环境变量并在后续步骤使用
3. 编写条件表达式：仅 main 分支触发

## 📝 总结

| 类型 | 访问方式 |
|------|----------|
| 环境变量 | `$VAR` 或 `${{ env.VAR }}` |
| 上下文 | `${{ context.property }}` |
| Secrets | `${{ secrets.NAME }}` |

---

**下一章**: [3.1 使用官方和社区 Actions](../../3-actions-deep-dive/3.1-using-actions/)
