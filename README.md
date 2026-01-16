# GitHub Actions 从入门到精通

<p align="center">
  <img src="https://github.githubassets.com/images/modules/site/features/actions-icon-actions.svg" width="100">
</p>

> 📚 系统化的 GitHub Actions 学习教程，从基础概念到高级应用，配有丰富的示例和练习

## 🎯 项目简介

本项目是一个完整的 GitHub Actions 学习路径，采用模块化章节设计，帮助你从零开始掌握 GitHub Actions 的核心技能。

## 📖 课程模块

| 模块 | 主题 | 描述 |
|------|------|------|
| **模块 1** | [基础入门](./1-basics/) | 了解 GitHub Actions 的基本概念和工作原理 |
| **模块 2** | [Workflow 语法](./2-workflow-syntax/) | 深入学习 YAML 配置和工作流语法 |
| **模块 3** | [Actions 深入](./3-actions-deep-dive/) | 使用和创建自定义 Actions |
| **模块 4** | [高级特性](./4-advanced-features/) | 矩阵构建、条件执行、安全管理 |
| **模块 5** | [CI/CD 实战](./5-cicd-practice/) | 完整的持续集成和部署流程 |
| **模块 6** | [最佳实践](./6-best-practices/) | 性能优化和调试技巧 |

## 🗺️ 学习路线图

```mermaid
flowchart LR
    subgraph 入门
        A[1.1 介绍] --> B[1.2 核心概念]
        B --> C[1.3 第一个Workflow]
    end
    
    subgraph 进阶
        C --> D[2.x 语法详解]
        D --> E[3.x Actions深入]
    end
    
    subgraph 高级
        E --> F[4.x 高级特性]
        F --> G[5.x CI/CD实战]
    end
    
    subgraph 精通
        G --> H[6.x 最佳实践]
    end
    
    style A fill:#e1f5fe
    style H fill:#c8e6c9
```

## 📋 详细目录

### 模块 1: GitHub Actions 基础入门
- [1.1 什么是 GitHub Actions](./1-basics/1.1-introduction/)
- [1.2 核心概念与术语](./1-basics/1.2-core-concepts/)
- [1.3 第一个 Workflow](./1-basics/1.3-first-workflow/)

### 模块 2: Workflow 语法详解
- [2.1 YAML 基础与 Workflow 结构](./2-workflow-syntax/2.1-yaml-basics/)
- [2.2 触发器 (Triggers) 详解](./2-workflow-syntax/2.2-triggers/)
- [2.3 Jobs 和 Steps 配置](./2-workflow-syntax/2.3-jobs-steps/)
- [2.4 环境变量与上下文](./2-workflow-syntax/2.4-env-context/)

### 模块 3: Actions 深入理解
- [3.1 使用官方和社区 Actions](./3-actions-deep-dive/3.1-using-actions/)
- [3.2 创建自定义 Actions](./3-actions-deep-dive/3.2-custom-actions/)
- [3.3 Actions 的输入输出](./3-actions-deep-dive/3.3-inputs-outputs/)

### 模块 4: 高级特性
- [4.1 矩阵构建 (Matrix Builds)](./4-advanced-features/4.1-matrix-builds/)
- [4.2 条件执行与表达式](./4-advanced-features/4.2-conditions/)
- [4.3 Secrets 和安全管理](./4-advanced-features/4.3-secrets/)
- [4.4 缓存与制品管理](./4-advanced-features/4.4-cache-artifacts/)

### 模块 5: 实战 CI/CD 流程
- [5.1 持续集成 (CI) 实践](./5-cicd-practice/5.1-ci-practice/)
- [5.2 持续部署 (CD) 实践](./5-cicd-practice/5.2-cd-practice/)
- [5.3 多环境部署策略](./5-cicd-practice/5.3-multi-env/)

### 模块 6: 最佳实践与优化
- [6.1 Workflow 性能优化](./6-best-practices/6.1-optimization/)
- [6.2 可复用 Workflows](./6-best-practices/6.2-reusable-workflows/)
- [6.3 调试与故障排除](./6-best-practices/6.3-debugging/)

## 🚀 快速开始

1. **克隆仓库**
   ```bash
   git clone https://github.com/your-username/GithubActionsLearn.git
   ```

2. **按顺序学习**
   从模块 1 开始，按照章节顺序逐步学习

3. **动手实践**
   每个章节都有练习，建议在自己的仓库中实践

## 📝 章节结构

每个章节包含以下内容：
- 📚 **概念介绍** - 简明扼要的概念说明
- 🔧 **工作原理** - 技术原理的深入解释
- 📊 **流程图** - 可视化的流程和关系图
- 💻 **代码示例** - 实际可运行的配置示例
- 🎯 **练习** - 动手实践任务
- 📝 **总结** - 关键要点回顾

## 📌 前置要求

- GitHub 账号
- Git 基础操作
- 基本的命令行知识
- (可选) 一门编程语言基础

## 🤝 贡献

欢迎提交 Issue 和 Pull Request 来改进本教程！

## 📄 许可证

本项目采用 MIT 许可证
