---
tags:
  - 模组
last_verified: 2026-12-17
doc_status: verified
comments: true
---
# WAY: Where Are You


| 项目    | 说明                                                     |                                                   |
| ----- | ------------------------------------------------------ | ------------------------------------------------- |
| 分类    | 工具                                                     |                                                   |
| 运行端   | <span class="tag-required">客户端必装</span>                |                                                   |
| 下载/参考 | [Modrinth](https://modrinth.com/mod/way-where-are-you) | [MC百科](https://www.mcmod.cn/class/25455.html)<br> |
| 前置    | 无                                                      |                                                   |


## 简介

在**多人世界里快速找到队友**的位置：按下++m++键高亮显示其他玩家的**头像/轮廓、距离和名字**

## 教程

| 按键        | 作用          |
| --------- | ----------- |
| ++m++（默认） | 切换 是否显示其他玩家 |

第一次使用时如果没有显示【详见[常见问题](http://localhost:8000/doc-s1/tools/way/#_4)】，执行一次：
```
/way see head true
```
在视野指向方向的玩家就会显示头像等信息。
## 玩家命令

| 命令                           | 作用                                                                                                                                 |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `/way see <选项> <true/false>` | 开关某类显示，例如 `/way see head true`。可选项包括 `head`（头像）、`outline`（轮廓）、`distance`（距离）、`name`（名字）、`self`（显示自己）等，具体以 `/way help` 输出与 Tab 补全为准 |
| `/way focus <颜色>`            | 只关注某一种颜色（按计分板队伍颜色分组）的玩家                                                                                                            |
| `/way focus <玩家名>`           | 只关注某一个玩家                                                                                                                           |
| `/way focus clear`           | 清除关注，恢复正常显示所有人                                                                                                                     |
| `/way opt-out`               | **退出 WAY**：其他人将看不到你的位置                                                                                                             |
| `/way opt-in`                | 重新加入 WAY                                                                                                                           |

## 常见问题

???+ question "M 键被占用了"
    【选项 → 控制】修改默认键位即可。

???+ question "看不到其他玩家"
	- 跨维度；距离 9999 格外，3格内【unverified，似乎3格内会显示】不显示
    - 先确认自己执行了 `/way see head true`
    - `/way focus` 设置过滤后只看得到关注目标，用 `/way focus clear` 恢复。
    - 确认对方已经执行 `/way opt-in`，没有执行`/way opt-out`
 
???+ question "不想被定位怎么办？"
    执行 `/way opt-out` 即可对所有人隐身（管理员除外）。