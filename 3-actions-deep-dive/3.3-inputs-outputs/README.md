# 3.3 Actions 的输入输出

## 📚 概念介绍

Actions 通过输入 (inputs) 接收参数，通过输出 (outputs) 返回结果，实现数据的传递和复用。

## 🔧 输入参数 (Inputs)

### 定义输入

```yaml
# action.yml
inputs:
  version:
    description: 'Version number'
    required: true
  environment:
    description: 'Target environment'
    required: false
    default: 'staging'
```

### 使用输入

```yaml
# 在工作流中
- uses: owner/action@v1
  with:
    version: '1.0.0'
    environment: 'production'
```

---

## 📊 输出结果 (Outputs)

### 设置输出

```yaml
# Composite Action
- id: result
  run: echo "value=success" >> $GITHUB_OUTPUT
```

```javascript
// JavaScript Action
core.setOutput('value', 'success');
```

### 使用输出

```yaml
- id: my-action
  uses: owner/action@v1

- run: echo "${{ steps.my-action.outputs.value }}"
```

---

## 💻 完整示例

```yaml
# action.yml
name: 'Version Bump'
inputs:
  type:
    description: 'major, minor, or patch'
    required: true
    default: 'patch'
outputs:
  new-version:
    description: 'New version number'
    value: ${{ steps.bump.outputs.version }}

runs:
  using: 'composite'
  steps:
    - id: bump
      shell: bash
      run: |
        # 简化示例
        echo "version=1.0.1" >> $GITHUB_OUTPUT
```

### 工作流使用

```yaml
jobs:
  release:
    steps:
      - id: version
        uses: ./.github/actions/version-bump
        with:
          type: 'minor'
      
      - run: echo "New version: ${{ steps.version.outputs.new-version }}"
```

---

## 🎯 练习

1. 创建带输入参数的 Action
2. 返回计算结果作为输出
3. 在工作流中使用该输出

## 📝 总结

```mermaid
flowchart LR
    A[工作流] -->|inputs| B[Action]
    B -->|outputs| A
```

- `inputs`: 使用 `with` 传入
- `outputs`: 使用 `steps.id.outputs` 获取

---

**下一章**: [4.1 矩阵构建](../../4-advanced-features/4.1-matrix-builds/)
