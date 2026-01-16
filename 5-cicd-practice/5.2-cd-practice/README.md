# 5.2 持续部署 (CD) 实践

## 📚 概念介绍

持续部署 (CD) 在 CI 通过后自动将代码部署到目标环境。

## 🔧 CD 流程

```mermaid
flowchart LR
    A[CI通过] --> B[构建镜像]
    B --> C[部署Staging]
    C --> D[测试验证]
    D --> E[部署Production]
```

---

## 💻 部署到 GitHub Pages

```yaml
name: Deploy to Pages

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      pages: write
      id-token: write
    
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run build
      
      - uses: actions/upload-pages-artifact@v3
        with:
          path: dist/
      
      - id: deployment
        uses: actions/deploy-pages@v4
```

---

## 💻 部署到 Docker Hub

```yaml
jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USER }}
          password: ${{ secrets.DOCKER_TOKEN }}
      
      - uses: docker/build-push-action@v5
        with:
          push: true
          tags: user/app:latest
```

---

## 📋 版本发布

```yaml
on:
  release:
    types: [published]

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

---

## 🎯 练习

1. 配置 GitHub Pages 自动部署
2. 设置版本发布工作流

## 📝 总结

CD 目标：自动化、可靠、可回滚的部署流程

---

**下一章**: [5.3 多环境部署策略](../5.3-multi-env/)
