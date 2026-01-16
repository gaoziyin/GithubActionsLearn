# 4.2 条件执行与表达式

## 📚 概念介绍

条件执行允许根据特定条件决定是否运行 Job 或 Step，使工作流更加灵活智能。

## 🔧 if 条件语法

```yaml
jobs:
  deploy:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - if: success()
        run: echo "Previous step succeeded"
```

---

## 📋 常用条件表达式

### 分支/事件判断

```yaml
if: github.ref == 'refs/heads/main'
if: github.event_name == 'push'
if: github.event_name == 'pull_request'
```

### 状态检查函数

| 函数 | 说明 |
|------|------|
| `success()` | 前面成功 |
| `failure()` | 前面失败 |
| `always()` | 始终执行 |
| `cancelled()` | 被取消 |

```yaml
- if: always()
  run: echo "Always runs"

- if: failure()
  run: echo "Only on failure"
```

### 字符串函数

```yaml
if: contains(github.event.head_commit.message, '[skip ci]')
if: startsWith(github.ref, 'refs/tags/')
if: endsWith(github.repository, '-demo')
```

---

## 💻 组合条件

```yaml
# AND
if: github.event_name == 'push' && github.ref == 'refs/heads/main'

# OR  
if: github.event_name == 'push' || github.event_name == 'workflow_dispatch'

# NOT
if: "!contains(github.event.head_commit.message, '[skip]')"
```

---

## 🎯 练习

1. 创建仅在 main 分支执行的部署 job
2. 添加失败时发送通知的步骤

## 📝 总结

- `if` 可用于 jobs 和 steps
- 使用状态函数控制执行时机
- 支持逻辑运算符组合条件

---

**下一章**: [4.3 Secrets 和安全管理](../4.3-secrets/)
