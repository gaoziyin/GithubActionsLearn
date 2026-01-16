# 6.3 调试与故障排除

## 📚 概念介绍

掌握调试技巧可以快速定位和解决工作流问题。

## 🔧 调试方法

```mermaid
flowchart TB
    A[问题发生]
    A --> B[查看日志]
    B --> C[启用调试]
    C --> D[本地测试]
    D --> E[问题解决]
```

---

## 💻 调试技巧

### 1. 启用调试日志

在仓库 Secrets 中添加：
- `ACTIONS_RUNNER_DEBUG`: `true`
- `ACTIONS_STEP_DEBUG`: `true`

### 2. 打印调试信息

```yaml
- run: |
    echo "Event: ${{ github.event_name }}"
    echo "Ref: ${{ github.ref }}"
    echo "Context: ${{ toJSON(github) }}"
```

### 3. 使用 tmate 调试

```yaml
- uses: mxschmitt/action-tmate@v3
  if: failure()
```

---

## 📋 常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| 工作流未触发 | 路径/分支不匹配 | 检查 on 配置 |
| 权限拒绝 | 缺少权限 | 添加 permissions |
| 找不到文件 | 未 checkout | 添加 checkout |
| Secret 为空 | 名称错误 | 检查 secret 名 |

---

## 💻 验证 YAML 语法

```bash
# 使用 actionlint
actionlint .github/workflows/*.yml
```

---

## 🎯 练习

1. 故意制造一个错误，学习看日志
2. 使用 `toJSON` 打印上下文信息

## 📝 总结

调试流程：日志 → 调试模式 → 本地验证

---

**恭喜完成所有章节！** 🎉
