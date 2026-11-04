# 版本相容性與生命週期政策

*[[首頁|zh_tw-Home]] / 版本相容性*

---

## 🗺️ Minecraft 版本相容性矩陣

**Vanilla Outsider: Better Dogs** 遵循 **1 Jar 1 Version (一包一版)** 架構法則。每個支援的 Minecraft 發行版本都有專屬編譯和標記的獨立組建：

| Minecraft 版本 | 模組發布標籤 | Java 版本 | Loom 與建置工具 | 支援狀態 | 目標指南 |
| :--- | :--- | :---: | :--- | :---: | :--- |
| **MC 1.20.1** | `1.0.70+1.20.1` | Java 17 | Loom 1.10.2 / Mojang Mappings | 🟢 積極支援 | [[MC 1.20.1 指南|Minecraft-1.20.1-Guide]] |
| **MC 1.21.1** | `1.0.70+1.21.1` | Java 21 | Loom 1.10.2 / Mojang Mappings | 🟢 積極支援 | [[MC 1.21.1 指南|Minecraft-1.21.1-Guide]] |
| **MC 1.21.11** | `1.0.73+1.21.11` | Java 21 | Loom-Remap 1.15-SNAPSHOT | 🟢 積極支援 | [[MC 1.21.11 指南|Minecraft-1.21.11-Guide]] |
| **MC 26.1.2** | `4.24.1+26.1.2` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 積極支援 | [[MC 26.1.2 指南|Minecraft-26.1.2-Guide]] |
| **MC 26.2** | `4.24.8+26.2` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 主要目標 | [[MC 26.2 指南|Minecraft-26.2-Guide]] |
| **MC 26.3** | `4.24.8+26.3` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 快照組建 | [[MC 26.3 指南|Minecraft-26.3-Guide]] |

---

## 📜 版本演進歷史與 26.x 現代遷移

### 起源與早期奠基 (MC 1.21.11)
**Better Dogs** 最初誕生於 Minecraft 1.21.x 時代。最初的組建確立了核心設計理念：賦予原版狼獨特的個性特徵（攻擊型、和平型、普通型）和身體體型縮放差異，且完全不引入任何非原版物品或實體類型。

### 26.x 現代化時代
1. **零依賴保護衛士 (Zero-Dependency Guard)**：透過 DasikLibrary 深度整合 `ModVersionGuard`，全面防止類別載入器版本不匹配導致的崩潰。
2. **現代識別碼語法**：全部資源識別碼從 `Identifier.of()` 升級至現代架構 `Identifier.fromNamespaceAndPath("vanilla-outsider-better-dogs", path)`。
3. **開放式相依性區間**：`fabric.mod.json` 採用開放式下界（例如 `"minecraft": ">=26.2-"`），在杜絕嚴格啟動器版本鎖死的同時確保精準的相容性門禁。

---

## ⏳ 版本支援與廢棄生命週期政策

1. **主要目標版本 (MC 26.2)**：優先接收所有全新遊戲機制、AI 演算法最佳化、效能提升與即時錯誤修復。
2. **快照追蹤 (MC 26.3)**：緊跟 Mojang 最新的快照 API 變更，確保大版本更新時的零日即時就緒。
3. **維護組建 (MC 26.1.2)**：接收從主線反向移植的關鍵錯誤修復與安全修補程式。

## 🌍 現有存檔相容性與中途無縫熱插拔

**Vanilla Outsider: Better Dogs** 擁有 100% 的回溯相容性，在現有的 Minecraft 存檔中**隨時新增或移除均絕對安全**。

### 在遊戲中途中途新增會發生什麼？
* **零資料遺失**：現有的馴服狼完全保留歸屬擁有者。自訂名稱、目前生命值、項圈顏色和裝備均 100% 完整保留。
* **自動實體附加初始化**：一旦既有狼在世界中載入，Fabric Data Attachment API 會立刻為其初始化持久化資料結構，不會產生任何實體重設或生命值損失。
* **預設特徵分配**：既有狼預設歸入 `NORMAL`（普通型）個性並維持基礎標準體型。
* **全量功能立即解鎖**：已有狼立即獲得模組的所有全新功能：
  * **守衛模式**：蹲下並手持骨頭點擊右鍵即可指派哨兵守衛位置。
  * **最愛零食**：餵食其最愛的零食可完全恢復生命並獲得生命恢復增益。
  * **戰術號角指令**：響應山羊角戰術呼叫（集合、突擊、守衛、跟隨）。
  * **領養系統**：蹲下並手持紙張點擊右鍵即可發起向其他玩家的友好領養。
  * **載具脫離**：蹲下並手持指揮工具（木棒、烈焰棒、旋風棒）即可指揮其下車/下船。
  * **繁殖與遺傳**：已有狼繁殖出的後代將完全啟用全新遺傳演算法、動態窩仔數（1-4 隻）和體型差異系統。

### 在遊戲中途中途移除（解除安裝）會發生什麼？
* **100% 絕對安全的解除安裝**：從中途存檔或多人伺服器中刪除該模組**絕不會**損毀世界存檔，也絕不會產生「缺少實體/方塊註冊項」啟動崩潰。
* **零自訂註冊表污染**：Better Dogs 絕不引入任何自訂實體類型、自訂方塊或自訂物品——完全依賴原版 `Wolf` 實體和原版標準物品（骨頭、紙、山羊角、木棒、烈焰棒、旋風棒）。
* **無縫還原原版行為**：狼實體無縫回復至原版行為 AI，完整保留擁有者 UUID、名稱、血量和項圈顏色。
---

## ❓ 常見問題：NeoForge 控制台啟動警告說明

### 警告提示："Identified an attempt to add synced data to a foreign entity"

#### 1. 控制台中的完整記錄為何？
在 NeoForge 環境啟動遊戲時（MC 1.20.1、1.21.1 與 1.21.11），控制台會輸出：
```text
[modloading-sync-worker/WARN]: Identified an attempt to add synced data to a foreign entity: this is highly discouraged.
Entity class: net.minecraft.world.entity.animal.wolf.Wolf
Mixins into entity class: net.vanillaoutsider.betterdogs.mixin.WolfMixin
Modders should use syncable data attachments instead, as they do not suffer from potential ID mismatches.
```

#### 2. 這是模組錯誤或當機嗎？
**完全不是。該提示 100% 安全且無害。**
* 這僅僅是 NeoForge 在啟動時輸出的單次 **`WARN`**（建議性提示），僅在遊戲載入階段輸出一次。
* 它**絕不會**導致遊戲當機、降低 FPS、造成多人連線不同步，或損壞任何世界存檔。

#### 3. 為什麼會出現此提示？
Better Dogs 需要在用戶端與伺服端之間同步狼的兩種視覺狀態：
1. `isSubdued` — 成年狼被幼犬擊敗時的臣服玩耍姿態。
2. `isSpectatorWagging` — 狼發現旁觀者模式隱形玩家時的友善搖尾動作。

Better Dogs 使用了 Minecraft 原版官方內建的 **`SynchedEntityData`**（實體同步資料系統）——這正是原版狼用來同步項圈顏色、坐姿以及生命值的底層系統。NeoForge 建議開發者採用其自家的 Data Attachments，因而發出了此提醒。

#### 4. 為什麼 Better Dogs 採用原版系統？
* **原生 Multi-Loader 架構**：Better Dogs 採用通用的 `:common` 核心同時支援 Fabric 與 NeoForge。Fabric 平台並不具備 NeoForge 的專屬 Data Attachments。
* **零額外前置負擔**：直接借助原版機制，Better Dogs 無需依賴任何龐大的第三方前置函式庫（例如 Architectury API）。
* **雙端一致與防禦性安全**：在兩大平台均能獲得 100% 一致的表現，且所有同步操作均包含完整的 try-catch 防禦回退。

---
*返回 [[首頁|zh_tw-Home]]*
