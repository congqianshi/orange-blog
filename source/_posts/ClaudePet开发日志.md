---
title: ClaudePet 开发日志——给 Claude Code 写了个桌面宠物
date: 2026-06-03 18:30:00
categories: 工具
tags:
  - Claude Code
  - Electron
  - 桌面宠物
  - 开发
---

## 🖥️ 为什么要做这个

用 Claude Code 有一阵子了，它确实好用。但总觉得少了点什么——打字的时候，屏幕右下角空空的，AI 在思考还是在干活，有时候不太确定。

某天看到有人写了个终端版的进度条，突然想：为什么不做一个桌面宠物？让它实时展示 Claude Code 的状态——在想、在写、在等、在工作——全都有对应的动画。

于是 ClaudePet 就来了。

## 🛠️ 技术选型

选 Electron 没什么特别的理由。就是觉得写前端方便，而且它能做透明窗口、能常驻右下角、能读写本地文件——够用了。

技术栈很简单：
- **Electron** —— 桌面窗口和系统托盘
- **原生 JS** —— 没上框架，页面结构简单不需要
- **HTTP Bridge** —— 和 Claude Code 的 hooks/statusLine 通信

## 🔌 怎么和 Claude Code 通信

Claude Code 本身支持两种扩展方式：`statusLine` 和 `hooks`。

`statusLine` 每 2 秒回调一次，返回当前会话状态（idle/thinking/writing 等）。ClaudePet 解析这个 JSON，切换对应的动画帧。

`hooks` 则覆盖了几乎所有生命周期事件——`UserPromptSubmit`、`PreToolUse`、`PostToolUse`、`Stop` 等等十几个。每个事件触发时 ClaudePet 都会收到通知，做出对应的反应（比如工具调用时宠物做点头动画，出错了做摔倒动画）。

## 📊 Token 面板

顺手加了 token 统计面板。从 hook 事件中提取 token 使用量，按会话和日期分别统计。能看到今天用了多少 token、花了多少钱（虽然是 DeepSeek 的 API，便宜得很）。

这个小功能意外地有用——看到 token 用多了就会提醒自己别摸鱼了，赶紧干正事。

## 🎨 宠物设计

最早想用像素风的小猫，后来发现做像素动画太费时间了。现在是支持自定义帧动画的，谁想出什么角色就放一套 `png` 进去就行。

目前默认的是一只小橙子（没错，和我的博客同名），有几个基础状态：
- **待机** —— 左右晃
- **思考** —— 歪头
- **工作** —— 敲键盘
- **出错** —— 摔倒
- **完成** —— 跳起来

后续打算多画几套皮肤。

## 📝 收获和下一步

整个项目写了两天多，大部分时间花在调试 hooks 的触发时机和状态转换逻辑上。ClaudePet 现在已经在我的新机器上跑起来了，每次打代码都能看到右下角的小橙子在动，莫名有种治愈感。

下一步计划：
- [ ] 更多宠物皮肤
- [ ] 语音播报（"你今天的 token 用超了！"）
- [ ] 番茄钟集成
- [ ] 写作模式——检测到小说项目时切换到专注动画

项目地址：[https://github.com/liuchenlili/ClaudePet](https://github.com/liuchenlili/ClaudePet)

欢迎 star ⭐
