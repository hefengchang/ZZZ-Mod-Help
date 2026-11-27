---
title: d3dx_user.ini
slug: >-
  C4UUwlc9giThYmkh1qJcQWoKnYf\VcyDwcktsictHGkUnEcc3MrqnOc\LtLKwkS3uia9llkbJVgcl3v5nkf
sidebar_position: 1
---

```ini
# 作用

`d3dx_user.ini` = 3DMigoto 的持久化状态文件。

位置：

```text
ZZMI根目录\d3dx_user.ini
```

作用：

- 保存 ini 里带 `persist` 的全局变量当前值。
- 游戏重启后恢复这些值。
- 例：

```toml
[Constants]
global persist $swapkey0 = 0
```

- 按键切换后，`d3dx_user.ini` 记录：

```toml
$\mods\叶瞬光\...\xxx.ini\swapkey0 = 1
```

- 键名是完整命名空间路径，按模组 ini 文件区分。
- 不带 `persist` 的变量不写入，游戏每次启动回到初始值。

# 内容：

; 自动生成文件 - 请勿编辑

;

每当有持久设置时，3DMigoto 将覆盖此文件

; 通过热键或命令列表修改。为全局变量添加"persist"标签

；用于将它们保存在此文件中的关键字。在[常量]中使用post关键字

; 如果需要在此文件加载后进行初始化，请在此列出命令。。

;通俗点讲，就是把按键切换后的状态在按F10刷新时进行保存，当下次启动游戏时依旧保持这个状态。
```
