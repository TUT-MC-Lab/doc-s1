---
tags:
  - 模组
last_verified: 2026-12-18
doc_status: verified
comments: true
---
# 机械动力：航空学 Create:Aeronautics

| 项目  | 说明                                                           |
| --- | ------------------------------------------------------------ |
| 分类  | 科技                                                           |
| 运行端 | <span class="tag-required">客户端必装</span>                      |
| 下载  | [Modrinth](https://modrinth.com/mod/create-aeronautics)      |
| 前置  | [Sable](../../reference/dependencies.md)、[Create](create.md) |


## 简介

在 Create 之上，用 **Sable 物理引擎**把你搭的方块结构变成**真的能动的物理实体**：热气球、螺旋桨飞机、汽车、卡车，甚至可移动的浮空岛。

三大内容板块：**物理模拟**（装配工具与红石组件）、**航空学**（热气推动力、螺旋桨推进、魔法浮空石）、**越野**（轮形部件做陆地载具）。

???+ info "说明"
    - 航空学上手曲线比 Create 更陡（它假设你已经会用 Create）。
    - 本指南只给出**精选推荐教程**。

## 推荐教程

按推荐顺序：

 0. "思索（Ponder）就是内置教程"
    - 航空学的每个物品都有**思索动画**（鼠标悬浮在模组的物品/方块上，长按w查看思索动画）
1. **MC百科 · 机械动力：航空学（Create Aeronautics）** —— 中文词条：物品表、教程列表、兼容性说明
   <https://www.mcmod.cn/class/26350.html>
2. **航空学基础教程①：快速入门**（MC百科）—— 手把手做出第一台能跑的车，1.21.1 / Aeronautics 1.0.4 适用
   <https://www.mcmod.cn/post/6250.html>
3. **Create Aeronautics（Modrinth）** —— 下载与版本说明（注意 1.21.1 的版本兼容要求）
   <https://modrinth.com/mod/create-aeronautics>
4. **哔哩哔哩搜索「航空学 教程」** —— 视频演示组装过程与飞行效果，跟看一两期基础篇即可上手
5. 前置模组 **Sable** 的说明（物理引擎本身无需深究，会用装配工具即可）
   <https://modrinth.com/mod/sable>

## 兼容性与注意事项

- **可能和涉及交互、寻路的模组冲突**（自动攻击/寻路/交互类客户端模组）
- **Iris 光影**加载部分光影会出现视觉问题，属已知现象；
- Create 与**重写光照渲染引擎**的优化模组冲突，一般有专用兼容 mod（例如 Sable 专用：<https://www.curseforge.com/minecraft/mc-mods/scalable-lux-x-sable-compat>）；
- 可以在物理体上放**传送石碑**：服务器已装 [Waystones × Sable](../gameplay/waystones.md) 兼容模组；

