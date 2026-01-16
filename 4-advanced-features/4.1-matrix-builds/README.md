# 4.1 矩阵构建 (Matrix Builds)

## 📚 概念介绍

矩阵构建允许在多个配置组合中并行运行同一个作业，非常适合跨平台测试和多版本兼容性验证。

## 🔧 工作原理

```mermaid
flowchart LR
    M[Matrix] --> J1["Node 18 + Ubuntu"]
    M --> J2["Node 18 + Windows"]
    M --> J3["Node 20 + Ubuntu"]
    M --> J4["Node 20 + Windows"]
```

---

## 💻 基本用法

```yaml
jobs:
  test:
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
        node: [18, 20]
    
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
      - run: npm test
```

这会产生 4 个并行任务：
- ubuntu + node 18
- ubuntu + node 20  
- windows + node 18
- windows + node 20

---

## 📋 高级配置

### 包含/排除组合

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]
    node: [16, 18, 20]
    exclude:
      - os: windows-latest
        node: 16
    include:
      - os: macos-latest
        node: 20
```

### 失败策略

```yaml
strategy:
  fail-fast: false      # 一个失败不影响其他
  max-parallel: 2       # 最多并行2个
```

---

## 🎯 练习

创建矩阵测试：3个 Node 版本 × 2个操作系统

## 📝 总结

- `matrix`: 定义变量组合
- `exclude/include`: 调整组合
- `fail-fast`: 控制失败行为

---

**下一章**: [4.2 条件执行与表达式](../4.2-conditions/)
