+++
date = '2026-12-23T17:10:07+08:00'
draft = false
title = '用 Hugo 搭建个人技术博客'
tags = ['Hugo', '博客']
categories = ['工具']
+++

## 为什么用 Hugo

- 纯静态：没有数据库，不怕被黑，也不需要维护服务器
- Markdown 写作：代码、表格、公式都能直接写
- 本地秒级预览，推送即上线

## 代码高亮测试

```bash
hugo new content posts/我的第一篇.md
hugo server -D
```

```python
def hello(name: str) -> str:
    return f"Hello, {name}!"
```

## 发布流程

1. 换上自己的 GitHub 用户名
2. 建仓库、开启 Pages
3. 一条命令发布
