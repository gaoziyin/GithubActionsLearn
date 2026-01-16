# 5.1 持续集成 (CI) 实践

## 📚 概念介绍

持续集成 (CI) 是频繁将代码合并到主分支，并自动进行构建和测试的实践。

## 🔧 CI 流程

```mermaid
flowchart LR
    A[代码提交] --> B[代码检查]
    B --> C[单元测试]
    C --> D[构建]
    D --> E[集成测试]
    E --> F[报告]
```

---

## 💻 完整 CI 配置

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm test -- --coverage
      - uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/

  build:
    needs: [lint, test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/
```

---

## 📋 CI 最佳实践

| 实践 | 说明 |
|------|------|
| 快速反馈 | 测试应快速完成 |
| 自动化 | 减少人工干预 |
| 隔离测试 | 测试间相互独立 |
| 并行执行 | 利用矩阵加速 |

---

## 🎯 练习

1. 为你的项目创建 CI 工作流
2. 添加代码覆盖率报告

## 📝 总结

CI 核心：提交 → 检查 → 测试 → 构建 → 反馈

---

**下一章**: [5.2 持续部署实践](../5.2-cd-practice/)
