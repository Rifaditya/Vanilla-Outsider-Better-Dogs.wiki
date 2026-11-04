# HUD 与诊断指南

*[[首页|zh_cn-Home]] / HUD 与诊断*

---

## 🔍 Jade (WTHIT) HUD 浮层信息整合

**Vanilla Outsider: Better Dogs** 原生内嵌了针对 **Jade (WTHIT)** 的官方插件 (`BetterDogsJadePlugin`)，在注视狼实体时显示实时伙伴诊断信息：

```
┌──────────────────────────────────────────────┐
│  狼 [攻击型]                           │
│  生命值: ❤❤❤❤❤❤❤❤❤❤ (20/20)               │
│  最爱零食: 熟猪排             │
│  状态: 守卫中 (哨位: 12, 64, -145)      │
└──────────────────────────────────────────────┘
```

### HUD 组件

| HUD 组件 | 本地化键名 | 功能说明 |
| :--- | :--- | :--- |
| **个性徽章** | `config.jade.plugin_vanilla-outsider-better-dogs.wolf_info` | 显示当前激活的个性特征（普通型、攻击型、和平型）。 |
| **近亲侏儒警告** | `betterdogs.jade.inbred` | 当狼遭受近亲繁殖惩罚时显示鲜明的警告徽章。 |
| **最爱零食提示** | `betterdogs.jade.treat` | 显示目标狼被发现的最爱零食物品。 |
| **动态血条显示** | `config.jade.plugin_vanilla-outsider-better-dogs.wolf_health` | 渲染精确的最大生命值条，实时计入个性 HP 加成。 |

---

## ✨ 视觉粒子与警示浓度

### 1. 守卫警示粒子 (`guardParticleDensity`)
处于守卫模式的狼会散发微妙的视觉警示粒子，标示其活跃的哨兵防区：
* **可选档位**：`off`（关闭）、`low`（低）、`medium`（中，默认）、`high`（高）。
* **设置路径**：可在客户端配置界面或 `config/betterdogs.json` 中调节。

### 2. 近亲侏儒粒子 (`bd_show_runt_particles`)
* **行为表现**：若开启（`/gamerule betterdogs:bd_show_runt_particles true`），已驯服的近亲侏儒狼会散发微弱的腐肉粒子，帮助玩家直观识别近亲缺陷。

---

## 🛠️ 调试棒与诊断管理

当通过 `/gamerule betterdogs:bd_debugging true` 启用调试模式后，服务器管理员可使用快捷诊断工具：

### 原版调试棒 (Debug Stick) 快捷操作
* **个性循环切换**：手持原版调试棒右键点击狼实体，可按顺序循环切换个性 (`NORMAL` -> `AGGRESSIVE` -> `PACIFIST`)。
* **体型缩放调节**：潜行 (Shift) + 手持调试棒右键点击狼实体，可循环切换其物理渲染体型缩放比例。
---

## 📋 控制台诊断与 NeoForge 警告说明

* 有关 NeoForge 安全控制台启动警告的详细说明，请参阅 [[版本兼容性矩阵|zh_cn-Version-Compatibility]]。

---
*返回 [[首页|zh_cn-Home]]*
