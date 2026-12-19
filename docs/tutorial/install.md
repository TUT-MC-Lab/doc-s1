---
tags:
  - 教程
last_verified: 2026-12-17
doc_status: verified
comments: true
---
# 如何加入服务器
???+ info "格式说明"
	| 项目   | 含义                                                  | 例              |
	| ---- | --------------------------------------------------- | -------------- |
	| `/`  | 指令引导符<br>在qq群内为对bot使用的指令<br>在MC游戏中按下 `/` 开始输入指令 | QQ群内：`/server`<br>游戏内：`/login <密码>` <br> [常用指令](http://localhost:8000/doc-s1/tutorial/install/#_6)          |
	| `<>` | 替换为描述的内容                                            | `<密码>`：替换为你的密码 |


???+ info "简明教程"
	0. 打开你的启动器（推荐[PCL-CE](https://github.com/PCL-Community/PCL-CE/releases#release-v2.15.0)【注意！下载[PCL-CE的2.15.0版本](https://github.com/PCL-Community/PCL-CE/releases#release-v2.15.0)，否则无法下载MC本体】；非windows推荐[SJMCL](https://github.com/UNIkeEN/SJMCL)）
	1. 新建实例（下载）Minecraft 1.21.1+NeoForge 21.1.266
	2. 安装[automodpack-mc1.21.1-neoforge-4.0.7](https://modrinth.com/mod/automodpack/version/QpFRQTSU)
	3. 加入QQ群，发送`/register`注册账号（bot会给你私信账号密码）
		- <img src="../assets/QQ-QRcode.jpg" alt="QQ群二维码" width="150">
	4. 加入服务器（QQ群公告获取服务器地址），按照引导同步客户端必装模组
	5. 加入服务器后输入`/login <密码>]`登录

## 环境说明

| 项目      | 要求                                       |
| ------- | ---------------------------------------- |
| 游戏版本    | Minecraft **1.21.1**（Java 版）             |
| 模组加载器   | **NeoForge** 21.1.266（与服务器一致）            |
| 模组来源    | 见每个模组页面底部的下载链接（多为 Modrinth / CurseForge） |
| Java运行时 | java21                                   |

???+ info
    - 本服务器使用 **NeoForge**。fabric / Quilt / Forge 版本的模组**不能**混用。下载模组时请确认选择 **1.21.1  NeoForge** 的文件。

## 0.启动器

- 打开你的启动器
	- 推荐三个启动器（链接到github页面）
		- [PCL-CE](https://github.com/PCL-Community/PCL-CE/releases#release-v2.15.0)【注意！下载[PCL-CE的2.15.0版本](https://github.com/PCL-Community/PCL-CE/releases#release-v2.15.0)，因为2.15.1无法下载MC本体。】
		- [SJMCL](https://github.com/UNIkeEN/SJMCL)
		- [HMCL](https://github.com/HMCL-dev/HMCL)
	- 官网
		- [PCL-CE官网](https://www.pclc.cc/)
		- [SJMCL官网](https://mc.sjtu.cn/sjmcl/)
		- [HMCL官网](https://hmcl.huangyuhui.net/)
- 关于不同平台需求：参考[PCL-CE支持平台](https://github.com/PCL-Community/PCL-CE#-%E6%94%AF%E6%8C%81%E5%B9%B3%E5%8F%B0)，[SJMCL支持平台](https://github.com/UNIkeEN/SJMCL#getting-started)

## 第一步：配置客户端

1. 使用任意启动器安装
2. 安装minecraft1.21.1，选择加载器NeoForge的266版本
3. 在根目录（实例根目录）创建`mods`文件夹
	- 启动一次游戏再关闭，会自动创建
	- 备用方案：手动创建

## 第二步：通过automodpack获取客户端必装模组

1. 使用启动器下载automodpack（版本号automodpack-mc1.21.1-neoforge-4.0.7）并放入第一步创建的`mods`文件夹里
	- 备用方案： [手动下载](https://modrinth.com/mod/automodpack/version/QpFRQTSU)并放入`实例根目录/mods`文件夹
2. 启动游戏并加入服务器
3. 【首次加入】你可能会看到**服务器验证** ，这会检查你是否访问的是真实服务器，而不是冒充者。将服务器指纹粘贴到那里，然后点击 **“验证** ”，该服务器的屏幕就不会再出现。
	- 服务器指纹：`602213d9a99b4b9045825c9a5894a548c675b2170ce35dbb1f03c309cfb37d31`
	- 如果你愿意承担风险，相信本次连接是安全的，也可以点击跳过
		- 无论是否跳过，之后都不会再出现该验证请求
4. 按照引导，在更新完毕后重启游戏。
	- 目前大约会下载115MB的jar文件
	- 通过automodpack自动下载的模组存储在`实例根目录/automodpack/modpacks/TUT-MC-s1/mods`
???+ info "原理"
	- 该模组使用modpack形式分发并自动管理需要和服务端同步的模组
	默认配置下,游戏启动时会自动更新模组包，并提示重启游戏

## 第三步：启动并加入

### 注册与登录

1. 在本群发送 `/register` 注册
	-  用户名 = 你的 QQ 号
	-  随机初始密码由 bot 通过「临时会话」私聊发给你
2. 启动器添加离线账户，名字填你的 QQ 号
	- 想要使用自己的名字：QQ群内`/rename`
3. 进服后 60 秒内在聊天框输入 `/login <密码>`
	-  密码错误 3 次或超时会被踢出
	-  `/login` 消息只有你可见，不会泄露
4. 登录后改密码：`/changepwd <旧密码> <新密码>`
5. 用 **NeoForge 1.21.1** 启动游戏；
6. 进入多人游戏，添加服务器地址；
7. 能看到服务器列表并进入即成功。
- 服务器地址：【看QQ群公告获取】（正版/离线/第三方均可）
	- <img src="../assets/QQ-QRcode.jpg" alt="QQ群二维码" width="150">

### 常用指令

- 群内
	- `/help` 获取指令列表
	- `/server` 查询服务器状态
	- `/players` 查询在线玩家
	- `/logs` 查询最近动态
	- `/rename <新名字>` 改游戏名
	- `/resetpwd` 忘记密码时重置
- 游戏内
	- `/login` 登录 
	- `/changepwd` 改密码

???+ question "遇到问题？"
    - 看 [常见问题（FAQ）](../reference/faq.md)。
    - QQ群内反馈
