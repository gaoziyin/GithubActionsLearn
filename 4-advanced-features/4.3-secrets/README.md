# 4.3 Secrets 和安全管理

## 📚 概念介绍

Secrets 用于存储敏感信息如 API 密钥、令牌等，确保不会在日志中暴露。

## 🔧 Secrets 层级

```mermaid
flowchart TB
    A[Organization Secrets] --> B[Repository Secrets]
    B --> C[Environment Secrets]
    style C fill:#c8e6c9
```

---

## 📋 使用 Secrets

### 在工作流中访问

```yaml
steps:
  - name: Deploy
    env:
      API_KEY: ${{ secrets.API_KEY }}
    run: |
      echo "Using secret (masked): $API_KEY"
      curl -H "Authorization: $API_KEY" https://api.example.com
```

### 特殊 Secret

```yaml
# GITHUB_TOKEN 自动提供
- uses: actions/checkout@v4
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
```

---

## 📋 环境级 Secrets

```yaml
jobs:
  deploy:
    environment: production    # 关联环境
    steps:
      - run: echo "${{ secrets.PROD_KEY }}"
```

### 环境保护规则

- 需要审批者批准
- 等待计时器
- 仅特定分支可访问

---

## ⚠️ 安全最佳实践

1. ✅ 使用最小权限原则
2. ✅ 定期轮换密钥
3. ✅ 使用环境隔离生产密钥
4. ❌ 不要在代码中硬编码密钥
5. ❌ 不要在日志中打印密钥

---

## 🎯 练习

1. 创建仓库 Secret
2. 在工作流中安全使用该 Secret

## 📝 总结

| 级别 | 范围 | 设置位置 |
|------|------|----------|
| 组织 | 多仓库 | 组织设置 |
| 仓库 | 单仓库 | 仓库设置 |
| 环境 | 特定环境 | 环境设置 |

---

**下一章**: [4.4 缓存与制品管理](../4.4-cache-artifacts/)
