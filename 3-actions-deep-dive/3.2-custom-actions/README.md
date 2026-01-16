# 3.2 创建自定义 Actions

## 📚 概念介绍

当现有 Actions 无法满足需求时，可以创建自定义 Action。GitHub 支持三种类型的 Actions。

## 🔧 Action 类型

```mermaid
flowchart LR
    A[Action类型] --> B[JavaScript]
    A --> C[Docker]
    A --> D[Composite]
    
    B --> B1["速度快，跨平台"]
    C --> C1["环境隔离，依赖灵活"]
    D --> D1["组合现有步骤"]
```

---

## 📋 Composite Action

最简单的自定义 Action 类型：

```yaml
# .github/actions/my-action/action.yml
name: 'My Composite Action'
description: 'A simple composite action'

inputs:
  name:
    description: 'Name to greet'
    required: true
    default: 'World'

outputs:
  result:
    description: 'Greeting result'
    value: ${{ steps.greet.outputs.message }}

runs:
  using: 'composite'
  steps:
    - id: greet
      shell: bash
      run: |
        MSG="Hello, ${{ inputs.name }}!"
        echo "message=$MSG" >> $GITHUB_OUTPUT
        echo "$MSG"
```

### 使用本地 Action

```yaml
jobs:
  demo:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/my-action
        with:
          name: 'GitHub'
```

---

## 📋 JavaScript Action

```javascript
// index.js
const core = require('@actions/core');

async function run() {
  try {
    const name = core.getInput('name');
    core.info(`Hello, ${name}!`);
    core.setOutput('result', `Greeted ${name}`);
  } catch (error) {
    core.setFailed(error.message);
  }
}

run();
```

```yaml
# action.yml
name: 'JS Action'
inputs:
  name:
    required: true
runs:
  using: 'node20'
  main: 'index.js'
```

---

## 📋 Docker Action

```dockerfile
# Dockerfile
FROM alpine:3.18
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
```

```yaml
# action.yml
name: 'Docker Action'
runs:
  using: 'docker'
  image: 'Dockerfile'
  args:
    - ${{ inputs.name }}
```

---

## 🎯 练习

1. 创建一个 Composite Action 输出当前时间
2. 在工作流中使用你的自定义 Action

## 📝 总结

| 类型 | 优点 | 适用场景 |
|------|------|----------|
| Composite | 简单 | 组合步骤 |
| JavaScript | 快速 | 复杂逻辑 |
| Docker | 隔离 | 特殊环境 |

---

**下一章**: [3.3 Actions 的输入输出](../3.3-inputs-outputs/)
