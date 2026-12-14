# my-docs

《开源软件开发》实验七实践项目：使用 MkDocs 编写技术文档，并通过 GitHub Actions 自动构建并部署到 GitHub Pages。

## 项目结构

```
my-docs/
├── docs/                    # Markdown 源文件
│   ├── index.md             # 首页
│   ├── about.md             # 关于本项目
│   ├── guide.md             # 使用指南
│   └── api.md               # API 参考
├── .github/workflows/
│   └── deploy.yml           # 自动部署工作流
├── mkdocs.yml               # MkDocs 站点配置
└── README.md
```

## 本地预览

```bash
python -m pip install mkdocs-material
mkdocs serve
```

访问 http://127.0.0.1:8000 查看效果。

## 构建

```bash
mkdocs build
```

构建结果输出到 `site` 目录。

## 部署

推送 `docs/**`、`mkdocs.yml` 或工作流文件的修改到 `main` 分支后，GitHub Actions 自动执行 `mkdocs build`，并将 `site` 目录发布到 `gh-pages` 分支。

## 网站地址

https://monkeyX-code.github.io/my-docs/
