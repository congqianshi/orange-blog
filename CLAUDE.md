# CLAUDE.md

Hexo + Butterfly 博客项目。这是橙子的个人网站。

## Project Overview

- **框架**：Hexo 8.x
- **主题**：Butterfly 5.x
- **语言**：zh-CN
- **博客名称**：橙子
- **作者**：橙子

## File Structure

```
blog/
├── _config.yml              # Hexo 站点配置
├── _config.butterfly.yml    # Butterfly 主题配置（需手动创建）
├── package.json             # 依赖和脚本
├── source/
│   ├── _posts/              # 博客文章（Markdown）
│   ├── about/index.md       # 关于页面
│   ├── gallery/index.md     # 相册页面
│   ├── link/index.md        # 友链页面
│   ├── message/index.md     # 留言板页面
│   ├── tools/index.md       # 工具陈列页
│   └── images/              # 图片资源
├── scaffolds/               # 模板
└── themes/                  # 主题（空，Butterfly 在 node_modules 中）
```

## Commands

```bash
npm run server    # 启动本地开发服务器
npm run build     # 生成静态文件
npm run clean     # 清理 public 目录
npm run deploy    # 部署
```

## Theme Config

Butterfly 主题配置文件位于 `node_modules/hexo-theme-butterfly/_config.yml`（默认配置）。
自定义配置应放在项目根目录的 `_config.butterfly.yml` 中（会合并覆盖默认值）。

## Existing Content

- 1 篇博客文章：《欢迎来到橙子》
- 分类：随笔、工具
- 已安装插件：hexo-wordcount, hexo-generator-search, hexo-generator-feed, hexo-helper-live2d

## Design Notes

- 主题色：橙色调 (#F4A460)
- 风格：简洁、温暖、个性化
