# 3.1 使用官方和社区 Actions

## 📚 概念介绍

Actions 是可复用的代码单元，可以大大简化工作流的编写。GitHub Marketplace 提供了数千个现成的 Actions。

## 🔧 Actions 来源

```mermaid
flowchart LR
    A[Actions来源] --> B[官方 Actions]
    A --> C[社区 Actions]
    A --> D[私有 Actions]
    
    B --> B1["actions/*"]
    C --> C1["owner/action"]
    D --> D1["./.github/actions"]
```

---

## 📋 常用官方 Actions

| Action | 用途 | 示例 |
|--------|------|------|
| `actions/checkout` | 检出代码 | 几乎所有工作流 |
| `actions/setup-node` | 设置 Node.js | 前端/Node 项目 |
| `actions/setup-python` | 设置 Python | Python 项目 |
| `actions/cache` | 缓存依赖 | 加速构建 |
| `actions/upload-artifact` | 上传制品 | 保存构建产物 |
| `actions/download-artifact` | 下载制品 | 跨 job 共享 |

---

## 💻 使用示例

### 检出代码

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0        # 完整历史
    token: ${{ secrets.PAT }}
```

### 设置 Node.js

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm'
```

### 缓存依赖

```yaml
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: npm-${{ hashFiles('package-lock.json') }}
    restore-keys: npm-
```

---

## 📊 版本选择

```yaml
# 推荐：主版本标签
- uses: actions/checkout@v4

# 最安全：完整 SHA
- uses: actions/checkout@8ade135...

# 不推荐：分支
- uses: actions/checkout@main
```

---

## 🎯 练习

1. 访问 [Marketplace](https://github.com/marketplace) 浏览 Actions
2. 使用 checkout + setup-node 创建工作流
3. 添加缓存优化构建速度

## 📝 总结

- 优先使用官方 Actions
- 使用版本标签锁定版本
- 查看文档了解所有参数

---

**下一章**: [3.2 创建自定义 Actions](../3.2-custom-actions/)
