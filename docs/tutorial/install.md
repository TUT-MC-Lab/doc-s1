---
tags:
  - 教程
last_verified: 2026-12-17
doc_status: verified
comments: true
---
# 如何加入服务器
???+ tip "简明教程"
	0. 打开你的启动器（推荐[PCL-CE](https://github.com/PCL-Community/PCL-CE/releases#release-v2.15.0)【注意！下载[PCL-CE的2.15.0版本](https://github.com/PCL-Community/PCL-CE/releases#release-v2.15.0)，否则无法下载MC本体】，[SJMCL](https://github.com/UNIkeEN/SJMCL)）
	1. 新建实例（下载）Minecraft 1.21.1+NeoForge 21.1.266
	2. 安装[automodpack-mc1.21.1-neoforge-4.0.7](https://modrinth.com/mod/automodpack/version/QpFRQTSU)
	3. 加入QQ群，发送`/register`注册账号（bot会给你私信账号密码）
		- ![150](../assets/QQ-QRcode.jpg)
	4. 加入服务器（QQ群公告获取服务器地址），按照引导同步客户端必装模组
	5. 加入服务器后输入`/login [密码]`登录

| 项目    | 要求                                       |
| ----- | ---------------------------------------- |
| 游戏版本  | Minecraft **1.21.1**（Java 版）             |
| 模组加载器 | **NeoForge** 21.1.266（与服务器一致）            |
| 模组来源  | 见每个模组页面底部的下载链接（多为 Modrinth / CurseForge） |
| 操作系统  | Windows / macOS / Linux 均可               |

## 0.启动器

- 打开你的启动器
	- 推荐（链接到github页面）
		- [PCL-CE](https://github.com/PCL-Community/PCL-CE/releases#release-v2.15.0)【注意！下载[PCL-CE的2.15.0版本](https://github.com/PCL-Community/PCL-CE/releases#release-v2.15.0)，因为2.15.1无法下载MC本体。】
		- [SJMCL](https://github.com/UNIkeEN/SJMCL)
		- [HMCL](https://github.com/HMCL-dev/HMCL)
	- 官网
		- [PCL-CE官网](https://www.pclc.cc/)
		- [SJMCL官网](https://mc.sjtu.cn/sjmcl/)
		- [HMCL官网](https://hmcl.huangyuhui.net/)
- 关于不同平台需求：参考[PCL-CE支持平台](https://github.com/PCL-Community/PCL-CE#-%E6%94%AF%E6%8C%81%E5%B9%B3%E5%8F%B0)，[SJMCL支持平台](https://github.com/UNIkeEN/SJMCL#getting-started)

## 环境要求
- java 21
- 本服务器使用 **NeoForge**。Fabric / Quilt / Forge 版本的模组**不能**混用。下载模组时请确认选择 **1.21.1 + NeoForge（或 Forge）** 的文件，Forge 与 NeoForge 的 1.21.1 模组之间大多也不互通，优先选择 NeoForge 版。
    
## 第一步：配置客户端

1. 使用任意启动器安装
2. 安装minecraft1.21.1，选择加载器NeoForge的266版本
3. 手动在根目录（实例根目录）创建mods文件夹（或启动一次游戏再关闭，会自动创建）
4. 
## 第一步（备用方案）：手动安装 NeoForge

1. 打开 [NeoForge 官网](https://neoforged.net/)，选择 1.21.1 的266版本；
2. 下载 **Installer**（安装器），运行后选择「Install client」；
3. 启动器里会多出一个 NeoForge 1.21.1 的游戏版本，用它启动一次游戏，生成 `mods` 文件夹。

??? tip "找不到 mods 文件夹？"
    - Windows：`%APPDATA%\.minecraft\mods`
    - macOS：`~/Library/Application Support/minecraft/mods`
    - Linux：`~/.minecraft/mods`

    启动器如果使用自定义版本隔离，mods 文件夹在该版本目录下。

## 第二步：通过automodpack获取客户端必装模组

原理：该模组使用modpack形式分发并自动管理需要和服务端同步的模组
1.使用启动器下载automodpack（版本号automodpack-mc1.21.1-neoforge-4.0.7）并放入第一步创建的mods文件夹里
【手动下载：https://modrinth.com/mod/automodpack/version/QpFRQTSU】
2.启动游戏并加入服务器
3.【首次加入】你可能会看到**服务器验证** ，这会检查你是否访问的是真实服务器，而不是冒充者。向服务器运维索要指纹，粘贴到那里，然后点击 **“验证** ”，该服务器的屏幕就不会再出现。（如果你愿意承担风险，相信本次连接是安全的，也可以点击跳过）【无论是否跳过，之后都不会再出现该验证请求】
4.按照提示，在更新完毕后重启游戏
!!! tip
	默认配置下,游戏启动时会自动更新模组包，并提示重启游戏

## 【un】第二步（备用方案）：手动安装必装模组

获取托管的**客户端必装压缩包**【现在还没弄好，见QQ群 群文件】，解压（密码）后把里面的 `.jar` 全部放进实例根目录 `mods` 文件夹即可。

必装模组清单（共 20 个，含前置与库）：

| 模组                                                     | 作用                          | 前置                 |
| ------------------------------------------------------ | --------------------------- | ------------------ |
| [机械动力 Create](../mods/tech/create.md)                       | 自动化科技                       | —                  |
| [机械动力：航空学](../mods/tech/aeronautics.md)                     | 物理载具/飞行器                    | Sable、Create       |
| [烟花苦力怕](../mods/mechanism/creeper-firework.md)               | 苦力怕无害化                      | —                  |
| [传送石碑 Waystones](../mods/gameplay/waystones.md)             | 传送网络                        | Balm               |
| [精妙背包](../mods/gameplay/sophisticated-backpacks.md)         | 背包与升级                       | Sophisticated Core |
| [JEI](../mods/tools/jei.md)                                 | 配方查看                        | —                  |
| [待办列表](../mods/tools/todolist.md)                           | 游戏内待办                       | —                  |
| [What Are They Up To](../mods/tools/what-are-they-up-to.md) | 看见其他玩家状态                    | CoroUtil           |
| [Chat Heads](../mods/UI/chat-heads.md)                   | 聊天头像                        | —                  |
| [WAY: Where Are You?](../mods/tools/WAY：where%20are%20you？.md)                 | 定位其他玩家                      | —                  |
| [储物抽屉](../mods/tools/storage-drawers.md)                    | 大批量堆叠存储                     | —                  |
| Krypton Reno                                           | 网络优化                        | —                  |
| debugify-reforge                                       | Bug 修复                      | —                  |
| Balm                                                   | 库（Waystones / TrashSlot 前置） | —                  |
| Curios                                                 | 库（饰品栏，背包可穿在背上）              | —                  |
| CoroUtil                                               | 库（WATU 前置）                  | —                  |
| Sophisticated Core                                     | 库（精妙系列前置）                   | —                  |
| Sable                                                  | 库（航空学物理引擎）                  | —                  |
| saddlebackport                                         | 鞍的新配方回归 1.21.1，安装即生效        | —                  |
| Waystones × Sable                                      | 修复 Waystones 与航空学冲突         | Waystones、Sable    |

## 第三步：可选模组（按需安装）

这些模组不装也能进服，缺了不影响游玩，喜欢再装：

| 模组                                     | 作用                   |
| -------------------------------------- | -------------------- |
| [玉 Jade](../mods/tools/jade.md)             | 准星指向方块/生物的信息显示       |
| [垃圾槽 TrashSlot](../mods/tools/trashslot.md) | 背包右下角删除物品的槽位         |
| [PatPat](../mods/gameplay/patpat.md)        | ++shift++ + 右键摸头任何生物 |
| [床单 BedSheet](../mods/tools/bedsheet.md)    | 假人 & Carpet 技术测试命令   |
| 锂 Lithium                              | 游戏逻辑优化               |
| 现代化修复 ModernFix                        | 修复已知 Bug，全面优化        |
| 铁氧体磁芯 FerriteCore                      | 内存占用优化               |
| All The Leaks                          | 内存泄漏修复（上游已停更但仍有效）    |
| noisiumforked                          | 地形生成优化               |

??? note "仅服务端模组（玩家无需安装）"
    - **tut-core**：登录凭证与服务器管理，仅服务端运行，玩家**不需要**也无法感知它的存在。

## 第四步：启动并加入

1. 用 **NeoForge 1.21.1** 启动游戏；
2. 进入多人游戏，添加服务器地址；
3. 能看到服务器列表并进入即成功。
- 服务器地址：【看QQ群公告获取】（正版/离线/第三方均可）
	- ![150](../assets/QQ-QRcode.jpg)
版本要求：Minecraft 1.21.1 + NeoForge 21.1.266（版本必须相同）
━━━ 注册与登录 ━━━
① 在本群发送 /register 注册
· 用户名 = 你的 QQ 号
· 随机初始密码由 bot 通过「临时会话」私聊发给你
② 启动器添加离线账户，名字填你的 QQ 号（必须一字不差！）
③ 进服后 60 秒内在聊天框输入 /login 你的密码
· 密码错误 3 次或超时会被踢出
· /login 消息只有你可见，不会泄露
④ 登录后改密码：/changepwd 旧密码 新密码
━━━ 常用指令 ━━━
群内：/server 服务器状态 /players 在线玩家
/logs 最近动态 /rename 新名字 改游戏名
/resetpwd 忘记密码时重置
游戏内：/login 登录 /changepwd 改密
!!! tip "保持与服务器一致"
    服务器更新模组后，你也需要在必装包中同步更新。长期不进服的话，进服前先问一句「必装包有没有更新」。

## 版本与下载

每个模组的具体版本号由运维在模组列表表格中填写并随必装包发布；本指南各页面附有模组官网/Modrinth/CurseForge 链接，可直接获取 1.21.1 NeoForge 版本。

遇到问题？看 [常见问题（FAQ）](../reference/faq.md)。
