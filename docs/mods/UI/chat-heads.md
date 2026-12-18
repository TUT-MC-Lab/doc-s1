---
tags:
  - 模组
last_verified: 2026-12-17
doc_status: verified
comments: true
---

# Chat Heads 聊天头像

| 项目  | 说明                                              |
| --- | ----------------------------------------------- |
| 分类  | UI                                              |
| 运行端 | <span class="tag-required">仅客户端</span>          |
| 下载  | [Modrinth](https://modrinth.com/mod/chat-heads) |
| 前置  | **可选**：装 Cloth Config 进入配置界面                    |

## 简介

在**每一条聊天消息前面显示发送者的玩家头像**。

## 教程

自动生效

## 客户端配置

装了 **Cloth Config** 后，在模组列表里点 Chat Heads 的设置即可调整：

- 头像位置（整行前 / 名字前）、偏移、大小；
- 是否 3D 化帽子层（可以看到皮肤的第二层）、是否显示阴影；
- 发送者识别模式（**默认 / 启发式 Only**）。

!!! warning "与 OptiFine 的兼容"
    - Chat Heads **不兼容较新版本的 OptiFine**（光影/优化老大哥）。本服已有完善的优化模组组合，请不要加装 OptiFine。

## 常见问题

??? question "聊天里头像不显示 / 是问号/显示错误的头像"【un】
	- 把识别模式改成 **Heuristic only** 通常能解决，副作用是极少数消息的头像可能不准。