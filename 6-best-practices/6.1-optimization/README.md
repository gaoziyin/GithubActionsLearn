# 6.1 Workflow 性能优化

## 📚 概念介绍

优化工作流可以减少执行时间、降低成本，提高开发体验。

## 🔧 优化策略

```mermaid
flowchart TB
    A[性能优化]
    A --> B[缓存依赖]
    A --> C[并行执行]
    A --> D[按需触发]
    A --> E[精简步骤]
```

---

## 💻 优化技巧

### 1. 使用缓存

```yaml
- uses: actions/cache@v4
  with:
    path: node_modules
    key: modules-${{ hashFiles('package-lock.json') }}
```

### 2. 并行 Jobs

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
  test:
    runs-on: ubuntu-latest
  # lint 和 test 并行运行
```

### 3. 路径过滤

```yaml
on:
  push:
    paths:
      - 'src/**'
      - '!**/*.md'
```

### 4. 取消进行中的运行

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

---

## 📋 成本控制

| 策略 | 节省 |
|------|------|
| 使用缓存 | 50%+ |
| 减少矩阵 | 按组合数 |
| 优化镜像 | 启动时间 |

---

## 🎯 练习

为现有工作流添加缓存和并发控制

## 📝 总结

核心：缓存 + 并行 + 按需触发

---

**下一章**: [6.2 可复用 Workflows](../6.2-reusable-workflows/)
