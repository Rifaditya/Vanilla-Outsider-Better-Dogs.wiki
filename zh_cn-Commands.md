# Brigadier 命令套件参考

*[[首页|zh_cn-Home]] / 命令*

---

## 💻 Brigadier 命令套件与语法规范

服务器管理员（权限等级 2 / `LEVEL_GAMEMASTERS`）可使用原生命令动态管理服务器规则并执行调试场景：

### 1. 动态 GameRule 管理 (`/gamerule`)
服务器配置选项可随时使用 Minecraft 原生的 `/gamerule` 命令动态更新：

```
/gamerule betterdogs:bd_friendly_fire_protection false
/gamerule betterdogs:bd_wolf_min_scale_percent 80
/gamerule betterdogs:bd_debugging true
```

### 2. 内置 Brigadier 调试命令树 (`/betterdogs`)

`/betterdogs` 命令树提供了用于测试 AI 行为和场景的高级调试工具。子命令受布尔规则 `/gamerule betterdogs:bd_debugging true` 门禁保护：

```
/betterdogs debug personality <targets> <type>
/betterdogs debug action <targets> <actionType> [secondaryTarget]
/betterdogs debug territory
```

* **`/betterdogs debug personality <targets> <normal|aggressive|pacifist>`**: 动态强制修改指定选定狼实体的个性特征。
* **`/betterdogs debug action <targets> <actionType> [secondaryTarget]`**: 强制目标狼群立即执行特定的社交动作（例如 `howl` 长啸、`zoomies` 狂奔、`beg` 乞食、`fetch` 衔取）。
* **`/betterdogs debug territory`**: 在玩家周围生成预先配置的野生狼群领地争端场景，以测试狼群开战、合并与撤退 AI 逻辑。

---

*返回 [[首页|zh_cn-Home]] | 查看 [[命名空间游戏规则参考|zh_cn-GameRules]]*
