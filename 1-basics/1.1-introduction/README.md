# 1.1 什么是 GitHub Actions

## 📚 概念介绍

**GitHub Actions** 是 GitHub 提供的自动化平台，允许你在代码仓库中自动执行软件开发工作流程。简单来说，当你的代码发生特定事件（如推送代码、创建 Pull Request）时，GitHub Actions 可以自动运行你定义的任务。

### 什么是 CI/CD？

在了解 GitHub Actions 之前，我们需要先理解 CI/CD 的概念：

| 术语 | 全称 | 含义 |
|------|------|------|
| **CI** | Continuous Integration | 持续集成 - 频繁地将代码合并到主分支，并自动进行构建和测试 |
| **CD** | Continuous Delivery/Deployment | 持续交付/部署 - 自动将代码部署到生产环境 |

### GitHub Actions 能做什么？

```mermaid
mindmap
  root((GitHub Actions))
    自动化测试
      单元测试
      集成测试
      端到端测试
    自动化构建
      编译代码
      生成制品
      Docker镜像
    自动化部署
      云平台
      服务器
      容器服务
    代码质量
      代码检查
      安全扫描
      格式化
    其他任务
      发布版本
      通知推送
      自动标签
```

## 🔧 工作原理

GitHub Actions 的工作原理可以用以下流程概括：

```mermaid
sequenceDiagram
    participant Dev as 开发者
    participant GH as GitHub
    participant Runner as Runner运行器
    participant Target as 目标环境
    
    Dev->>GH: 推送代码 / 创建PR
    GH->>GH: 检测事件触发
    GH->>Runner: 分配Runner执行任务
    Runner->>Runner: 拉取代码
    Runner->>Runner: 执行Workflow步骤
    Runner->>Target: 部署/发布
    Runner->>GH: 报告执行结果
    GH->>Dev: 通知结果
```

### 关键组件

1. **事件 (Event)**: 触发工作流的条件，如 `push`、`pull_request`
2. **工作流 (Workflow)**: 自动化流程的定义，使用 YAML 文件配置
3. **运行器 (Runner)**: 执行工作流的服务器环境
4. **作业 (Job)**: 工作流中的一组步骤
5. **步骤 (Step)**: 作业中的单个任务

## 🆚 与其他 CI/CD 工具对比

| 特性 | GitHub Actions | Jenkins | GitLab CI | CircleCI |
|------|---------------|---------|-----------|----------|
| **集成度** | ⭐⭐⭐⭐⭐ 原生集成 | ⭐⭐⭐ 需配置 | ⭐⭐⭐⭐⭐ 原生集成 | ⭐⭐⭐⭐ 良好 |
| **配置方式** | YAML | Groovy/UI | YAML | YAML |
| **免费额度** | 2000分钟/月 | 自托管 | 400分钟/月 | 6000分钟/月 |
| **托管方式** | 云托管 | 自托管 | 云托管/自托管 | 云托管 |
| **学习曲线** | 较低 | 较高 | 中等 | 低 |
| **Marketplace** | ✅ 丰富 | ✅ 插件 | ❌ 有限 | ✅ Orbs |

### GitHub Actions 的优势

- ✅ **原生集成**: 无需配置第三方服务
- ✅ **免费额度**: 公开仓库完全免费
- ✅ **丰富的 Marketplace**: 数千个现成的 Actions
- ✅ **矩阵构建**: 轻松进行多平台测试
- ✅ **Self-hosted Runner**: 支持自托管运行器

## 🎯 适用场景

### ✅ 推荐使用场景

| 场景 | 示例 |
|------|------|
| **自动化测试** | 每次 PR 自动运行测试套件 |
| **自动构建** | 代码变更后自动构建 Docker 镜像 |
| **自动部署** | 合并到 main 分支后自动部署 |
| **代码质量检查** | ESLint、Prettier、安全扫描 |
| **发布管理** | 自动生成 Release Notes 和版本标签 |
| **定时任务** | 每日自动备份、数据同步 |

### ❌ 不推荐使用场景

- 需要长时间运行的任务（超过 6 小时）
- 需要持久化存储的服务
- 对实时性要求极高的场景

## 💻 代码示例

下面是一个最简单的 GitHub Actions 工作流示例：

```yaml
# .github/workflows/hello.yml
name: Hello World

# 触发条件：当代码推送到仓库时
on: push

jobs:
  say-hello:
    # 运行环境
    runs-on: ubuntu-latest
    
    steps:
      # 步骤1：打印Hello World
      - name: Say Hello
        run: echo "Hello, GitHub Actions!"
      
      # 步骤2：显示当前日期
      - name: Show Date
        run: date
```

这个简单的工作流会在每次代码推送时：
1. 在 Ubuntu 环境中运行
2. 打印 "Hello, GitHub Actions!"
3. 显示当前日期

## 🎯 练习

### 练习 1: 探索 GitHub Actions
1. 访问 [GitHub Actions Marketplace](https://github.com/marketplace?type=actions)
2. 浏览热门 Actions，了解它们的功能
3. 查看 5 个不同类别的 Actions

### 练习 2: 观察真实项目
1. 访问一个流行的开源项目（如 [facebook/react](https://github.com/facebook/react)）
2. 找到 `.github/workflows` 目录
3. 查看他们如何使用 GitHub Actions

### 练习 3: 规划你的第一个工作流
思考并回答以下问题：
- 你有哪些重复性的手动任务可以自动化？
- 在你的项目中，什么事件应该触发自动化？
- 你需要执行哪些步骤？

## 📝 总结

### 本章要点

| 要点 | 说明 |
|------|------|
| **定义** | GitHub Actions 是 GitHub 原生的自动化平台 |
| **用途** | CI/CD、自动化测试、部署、代码质量检查等 |
| **优势** | 原生集成、免费额度、丰富的 Marketplace |
| **工作原理** | 事件触发 → Runner 执行 → 报告结果 |

### 核心概念回顾

```mermaid
flowchart TB
    subgraph 核心概念
        E[Event 事件] --> W[Workflow 工作流]
        W --> J[Job 作业]
        J --> S[Step 步骤]
        S --> A[Action 动作]
    end
    
    R[Runner 运行器] -.执行.-> J
    
    style E fill:#bbdefb
    style W fill:#c8e6c9
    style J fill:#fff9c4
    style S fill:#ffccbc
    style A fill:#e1bee7
```

---

**下一章**: [1.2 核心概念与术语](../1.2-core-concepts/)
