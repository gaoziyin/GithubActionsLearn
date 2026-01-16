# 4.4 缓存与制品管理

## 📚 概念介绍

缓存加速重复构建，制品 (Artifacts) 用于保存和共享构建产物。

## 🔧 缓存 (Cache)

### 基本用法

```yaml
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: npm-${{ hashFiles('package-lock.json') }}
    restore-keys: |
      npm-
```

### 常见缓存配置

| 包管理器 | 路径 | Key |
|----------|------|-----|
| npm | `~/.npm` | `package-lock.json` |
| yarn | `~/.cache/yarn` | `yarn.lock` |
| pip | `~/.cache/pip` | `requirements.txt` |

---

## 📋 制品 (Artifacts)

### 上传制品

```yaml
- uses: actions/upload-artifact@v4
  with:
    name: build-output
    path: dist/
    retention-days: 7
```

### 下载制品

```yaml
- uses: actions/download-artifact@v4
  with:
    name: build-output
    path: ./dist
```

---

## 📊 跨 Job 共享

```mermaid
flowchart LR
    A[Build Job] -->|upload| B[Artifacts]
    B -->|download| C[Deploy Job]
```

```yaml
jobs:
  build:
    steps:
      - run: npm build
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/
  
  deploy:
    needs: build
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dist
```

---

## 🎯 练习

1. 为 npm 项目添加依赖缓存
2. 上传构建产物作为制品

## 📝 总结

| 功能 | 用途 | Action |
|------|------|--------|
| Cache | 加速依赖安装 | `actions/cache` |
| Artifact | 保存构建产物 | `actions/upload-artifact` |

---

**下一章**: [5.1 持续集成实践](../../5-cicd-practice/5.1-ci-practice/)
