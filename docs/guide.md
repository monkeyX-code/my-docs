# 使用指南

1. 使用Markdown编写文档内容
2. 将代码推送到GitHub的main分支
3. GitHub Actions自动安装MkDocs并构建静态文件
4. 构建结果自动部署到gh-pages分支
5. 通过GitHub Pages访问部署后的网站

## 本地预览

在项目根目录执行以下命令，可以在本地启动预览服务：

```bash
mkdocs serve
```

浏览器访问`http://127.0.0.1:8000`即可查看效果。修改Markdown文件后页面会自动刷新。

## 构建静态文件

执行以下命令生成可部署的静态文件：

```bash
mkdocs build
```

构建结果输出到`site`目录，其中包含HTML、CSS和JavaScript文件。该目录即是部署到gh-pages分支的内容。

## 个人信息

- 班级：计算机科学与技术24计科1班
- 姓名：谢成良
- 学号：202403050138
