---
tags:
  - 教程
  - 图
last_verified: 2026-12-17
doc_status: verified
comments: true
---

# 玩法指南

这里不只是「模组介绍」，而是按「 教程+百科」的框架：

1. **模组百科**（各模组本身的页面）：这个模组能做什么？
2. **专题教程**：我应该怎么做？（目标驱动、按需展开）

作为一款沙盒游戏，简单的说，核心玩法就是 **「破坏」** 和 **「创造」** 。你可以自由地探索世界、收集资源、建造家园、挑战怪物……

对于新手而言，下面这些官方中文 Wiki 链接是你的最佳起点：

- **新手入门必读**：[Minecraft Wiki 新手手册](https://zh.minecraft.wiki/w/%E6%95%99%E7%A8%8B/%E6%96%B0%E6%89%8B%E6%89%8B%E5%86%8C)
- **生存第一天指南**：[教程：第一天怎么过](https://zh.minecraft.wiki/w/Tutorial:%E7%AC%AC%E4%B8%80%E5%A4%A9)


## 推荐玩法路线图

```mermaid
graph TD
    A[基础生存] --> B[基础资源收集<br/>砍树挖矿狩猎]
    B --> C[安家与传送网络<br/>Waystones]
    B --> D[库存管理<br/>精妙背包 + 储物抽屉]
    C --> E[初级自动化]
    D --> E
    E --> F[机械动力 Create<br/>动力 / 传动 / 加工]
    F --> G[大型自动化工厂<br/>自动加工 / 物流]
    F --> H[物理载具<br/>机械动力：航空学]
    G --> I[效率与存储<br/>抽屉网络 + 背包升级]

    classDef start fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20;
    classDef mid fill:#fff8e1,stroke:#f57f17,color:#6d4c00;
    classDef high fill:#e3f2fd,stroke:#1565c0,color:#0d47a1;
    class A,B start;
    class C,D,E mid;
    class F,G,H,I high;
```

!!! tip "这不是进度锁定"
    路线图只是建议的学习顺序，不是服主的硬性要求。想直接折腾飞艇？直接去 [机械动力：航空学](../mods/tech/aeronautics.md)，页面附近有入门教程链接。

## 按阶段做什么

| 阶段  | 目标          | 推荐内容                                                                                              |
| --- | ----------- | ------------------------------------------------------------------------------------------------- |
| 前期  | 活下来、建家、建传送点 | [传送石碑](../mods/gameplay/waystones.md) · [精妙背包](../mods/gameplay/sophisticated-backpacks.md)       |
| 前期  | 装备便利        | [垃圾槽](../mods/tools/trashslot.md) · [玉 Jade](../mods/tools/jade.md) · [JEI](../mods/tools/jei.md) |
| 中期  | 入门科技        | [机械动力 Create](../mods/tech/create.md)                                                             |
| 中期  | 挂机工程        | [床单假人](../mods/tools/bedsheet.md)                                                                 |
| 后期  | 大型自动化       | [机械动力：航空学](../mods/tech/aeronautics.md) · [储物抽屉](../mods/tools/storage-drawers.md)                |

## 玩法类型速查

| 类型   | 入口                                                                                             |
| ---- | ---------------------------------------------------------------------------------------------- |
| 自动化  | [机械动力 Create](../mods/tech/create.md)                                                          |
| 生存便利 | [传送石碑](../mods/gameplay/waystones.md) · [精妙背包](../mods/gameplay/sophisticated-backpacks.md)    |
| 建筑勘探 | [WAY 位置显示](../mods/tools/WAY：where%20are%20you？.md) · [Jade](../mods/tools/jade.md)            |
| 娱乐互动 | [烟花苦力怕](../mods/mechanism/creeper-firework.md) · [PatPat 摸摸头](../mods/gameplay/patpat.md)      |
| 仓储管理 | [储物抽屉](../mods/tools/storage-drawers.md) · [精妙背包](../mods/gameplay/sophisticated-backpacks.md) |

## 专题教程（示例）

专题教程遵循统一结构：**目标 → 为什么 → 前置知识 → 思路 → 步骤 → 常见问题 → 下一步**。

- 【un】—— 示例教程，展示推荐写法与详细程度控制

!!! note "想投稿专题教程？"
    欢迎！看 [参与贡献](../else/contribute/index.md) 了解贡献方式与教程模板。
