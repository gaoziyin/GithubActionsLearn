# 5.3 多环境部署策略

## 📚 概念介绍

多环境部署确保代码在不同阶段得到充分验证后再上线生产环境。

## 🔧 部署流程

```mermaid
flowchart LR
    A[开发] --> B[Staging]
    B --> C[UAT]
    C --> D[Production]
    
    style D fill:#ffcdd2
```

---

## 💻 环境配置

```yaml
jobs:
  deploy-staging:
    environment:
      name: staging
      url: https://staging.example.com
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploy to staging"

  deploy-production:
    needs: deploy-staging
    environment:
      name: production
      url: https://example.com
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploy to production"
```

---

## 📋 环境保护规则

在 GitHub 仓库设置中配置：

| 保护 | 说明 |
|------|------|
| 审批者 | 需要指定人员批准 |
| 等待计时器 | 延迟部署 |
| 分支限制 | 仅特定分支可部署 |

---

## 💻 渐进式部署

```yaml
jobs:
  canary:
    environment: canary
    steps:
      - run: echo "Deploy to 10% of users"
  
  full-rollout:
    needs: canary
    environment: production
    steps:
      - run: echo "Deploy to all users"
```

---

## 🎯 练习

1. 创建 staging 和 production 环境
2. 配置生产环境需要审批

## 📝 总结

```mermaid
flowchart TB
    A[多环境策略]
    A --> B[隔离风险]
    A --> C[分阶段验证]
    A --> D[可控回滚]
```

---

**下一章**: [6.1 Workflow 性能优化](../../6-best-practices/6.1-optimization/)
