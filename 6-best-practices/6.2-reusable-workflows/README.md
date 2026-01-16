# 6.2 可复用 Workflows

## 📚 概念介绍

可复用工作流 (Reusable Workflows) 允许在多个仓库间共享工作流，减少重复代码。

## 🔧 工作原理

```mermaid
flowchart LR
    A[调用方] -->|workflow_call| B[可复用工作流]
    B -->|执行| C[结果]
    C --> A
```

---

## 💻 创建可复用工作流

```yaml
# .github/workflows/reusable-build.yml
name: Reusable Build

on:
  workflow_call:
    inputs:
      node-version:
        required: false
        type: string
        default: '20'
    secrets:
      npm-token:
        required: false
    outputs:
      artifact-name:
        value: ${{ jobs.build.outputs.name }}

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      name: ${{ steps.build.outputs.name }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}
      - run: npm ci && npm run build
      - id: build
        run: echo "name=build-${{ github.sha }}" >> $GITHUB_OUTPUT
```

---

## 💻 调用可复用工作流

```yaml
# 调用方工作流
jobs:
  call-build:
    uses: owner/repo/.github/workflows/reusable-build.yml@main
    with:
      node-version: '18'
    secrets:
      npm-token: ${{ secrets.NPM_TOKEN }}
  
  deploy:
    needs: call-build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Artifact: ${{ needs.call-build.outputs.artifact-name }}"
```

---

## 📋 使用场景

- 组织内标准化 CI 流程
- 共享部署配置
- 统一安全检查

---

## 🎯 练习

1. 创建一个可复用的测试工作流
2. 在另一个工作流中调用它

## 📝 总结

`workflow_call` = 可复用入口点

---

**下一章**: [6.3 调试与故障排除](../6.3-debugging/)
