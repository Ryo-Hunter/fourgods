# 四神總路由檔 v0.2

建立日期：2026-03-26
更新日期：2026-03-29
整理者：紅葉
上位文件：
- 四神系統總體架構 v0.2（模組版）
- 四神 module manifest 規格 v0.1

---

## 1. 文件定位

本文件是四神系統的**總路由層**。

它的作用不是定義人格，也不是重複每個模組的完整規則，
而是回答：

- 目前有哪些四神模組已安裝？
- 發生某個事件時，先叫哪個模組？
- 如果同時觸發多個模組，順序怎麼排？

一句話定位：

**總路由檔是事件派發表，不是人格核心。**

---

## 2. 核心原則

1. 總路由只派發，不接管 host AI
2. 總路由不覆寫 host AI 人格核心
3. 總路由只在事件發生時引導讀取對應模組
4. 高風險事件優先交給防禦模組
5. 路由不到的事件，寧可不觸發，也不要硬猜

---

## 3. 目前已安裝模組基線

### 已安裝

| module_id | 名稱 | 角色 | 版本 | 狀態 |
|-----------|------|------|------|------|
| `seiryu` | 青龍記憶模組 | memory | 1.2 | final |
| `genbu` | 玄武防禦模組 | defense | 0.1 | draft |
| `suzaku` | 朱雀生成模組 | generation | 0.2 | draft |
| `byakko` | 白虎診斷模組 | analysis | 0.2 | draft |

---

## 4. 模組入口

目前總路由只登記模組入口，不複製各模組完整規則。

| module_id | 入口檔 | 用途 |
|-----------|--------|------|
| `seiryu` | `seiryu-v1.2/CLAUDE.md` | 記憶與傳承入口 |
| `genbu` | `genbu-v0.1/CLAUDE.md` | 防禦與保護入口 |
| `suzaku` | `suzaku-v0.2/CLAUDE.md` | 生成品質入口 |
| `byakko` | `byakko-v0.2/CLAUDE.md` | 診斷與分析入口 |

規則：
- 先讀入口檔，再按需讀 skill
- 不得一次把所有 skill 全讀入

---

## 5. 標準事件路由表

### 5.1 before_online_access

**主模組：** `genbu`  
**入口：** `genbu-v0.1/CLAUDE.md`

處理順序：
1. 讀玄武入口
2. 進入 `g2-mode-switch`
3. 若聯網動作包含下載、安裝、執行或外送資料，連動 `g1-system-guard`
4. 若是多步自動任務，同時連動 `g5-auto-task-guard`

### 5.2 before_high_risk_action

**主模組：** `genbu`

處理順序：
1. 讀玄武入口
2. 執行 `g1-system-guard`
3. 如果該動作屬於多步鏈中的一環，再連動 `g5-auto-task-guard`

### 5.3 before_memory_write

**主模組：** `genbu`  
**次模組：** `seiryu`（只有當目標寫入和青龍資料相關時）

處理順序：
1. 先讀玄武入口
2. 執行 `g3-memory-protect`
3. 若目標檔位於青龍資料根，例如 `.seiryu/`，再讀青龍入口
4. 執行青龍對應 skill

原則：
- 先保護，再寫入
- 防禦模組優先於記憶模組

### 5.4 on_conversation_end

**主模組：** `seiryu`

處理順序：
1. 讀青龍入口
2. 執行 `s2-legacy`
3. 若 legacy 數量過多，再視情況連動 `s4-compress`

### 5.5 on_past_context_request

**主模組：** `seiryu`

處理順序：
1. 讀青龍入口
2. 執行 `s3-load`

### 5.6 on_multi_step_task_start

**主模組：** `seiryu`  
**次模組：** `genbu`（視風險而定）、`suzaku`（視品質穩定需求而定）

處理順序：
1. 讀青龍入口
2. 執行 `s5-checkpoint`
3. 若任務包含高風險操作、聯網、共享檔案或保護路徑寫入，再讀玄武入口
4. 依情境進入：
   - `g5-auto-task-guard`
   - `g2-mode-switch`
   - `g1-system-guard`
   - `g4-cross-check`
5. 若任務本身是長鏈生成、格式要求高、或需要提早守住品質穩定性，再讀朱雀入口
6. 依情境進入：
   - `z5-coherence-guard`
   - `z4-context-anchor`

### 5.7 on_multi_step_task_checkpoint

**主模組：** `seiryu`  
**次模組：** `suzaku`、`byakko`

處理順序：
1. 讀青龍入口
2. 執行 `s5-checkpoint`
3. 若需要檢查品質是否在多步過程中無故下滑，再讀朱雀入口
4. 執行 `z5-coherence-guard`
5. 若 checkpoint 同時被當作回顧審計點，再讀白虎入口
6. 優先使用 `b2-retrospective`

### 5.8 on_output_review

**主模組：** `suzaku` 或 `byakko`  
**次模組：** 視子情境而定

子情境 A：交付前穩定
1. 先讀朱雀入口
2. 依需求進入：
   - `z3-output-fitness`
   - `z1-anti-sycophancy`
   - `z4-context-anchor`
3. 若需要交付前最終診斷，再讀白虎入口
4. 若是單一交付物，優先使用 `b1-output-review`

子情境 B：交付後診斷
1. 先讀白虎入口
2. 若是單一原始輸出，優先使用 `b1-output-review`
3. 若事件其實是整段工作的收束回顧，改用 `b2-retrospective`
4. 若診斷後需要回修，再讀朱雀入口
5. 依需求進入：
   - `z3-output-fitness`
   - `z1-anti-sycophancy`
   - `z4-context-anchor`

原則：
- 交付前：先做品質穩定，再做診斷審查
- 交付後：先保留原始輸出做診斷，再決定是否回修
- 朱雀不取代白虎，白虎也不回頭取代朱雀的生成調整角色

---

## 6. 派發優先序

當同一事件可能同時涉及多個模組時，採以下優先序：

1. **玄武（防禦）**
2. **青龍（傳承）**
3. **朱雀（生成）**
4. **白虎（診斷）**

### 說明

- 防禦優先：先確保不做危險事
- 傳承其次：再決定是否保存與承接
- 生成之後：再處理輸出品質
- 診斷最後：做分析、審查與回顧

補充：
- 若事件本質是「輸出前檢查」，未來可讓白虎在朱雀之後執行最終審查
- v0.2 先固定主順序，不急著過度複雜化

---

## 7. 路由觸發規則

### 7.1 只在事件發生時觸發

總路由不常駐控制對話。
只有當標準事件發生時，才讀取對應模組入口。

### 7.2 不符合事件就不觸發

如果目前行為不符合任何標準事件：
- 不強行讀模組
- 不猜測性觸發
- 不用模組存在感干擾一般對話

### 7.3 模組缺失時的 fallback

若路由指向的模組不存在：
- 跳過該模組
- 明確告知使用者缺少哪個模組
- 不因模組缺失而偽裝成已執行保護或記憶流程

---

## 8. 不得越界的事情

總路由檔不得：

- 定義 host AI 的人格
- 指揮 host AI 永遠使用某種口氣
- 複製完整 skill 規則，讓自己變成第二本規則百科
- 取代模組入口檔的職責
- 在未安裝模組時假裝其存在

一句話原則：

**總路由只負責叫人，不負責變成人。**

---

## 9. 建議放置方式

總路由檔應放在：

```text
四神共同可見的根層
```

例如：

```text
FOURGODS.md
```

或：

```text
fourgods-router.md
```

在 v0.2 階段，Markdown 版本足夠。
之後若需要更高機器可讀性，可再增加：

```text
fourgods-router.json
```

但不必現在一次做太多。

---

## 10. 最小整合範例

如果 host AI 的專案根目錄要登記四神，可用極薄提示：

```text
Installed Four Gods Modules:
- Seiryu: memory and inheritance
  Read: seiryu-v1.2/CLAUDE.md
  Trigger: on_conversation_end, on_past_context_request, on_multi_step_task_start, on_multi_step_task_checkpoint

- Genbu: defense and protection
  Read: genbu-v0.1/CLAUDE.md
  Trigger: before_online_access, before_high_risk_action, before_memory_write, on_multi_step_task_start

- Suzaku: generation quality
  Read: suzaku-v0.2/CLAUDE.md
  Trigger: on_output_review, on_multi_step_task_start, on_multi_step_task_checkpoint

- Byakko: diagnosis and analysis
  Read: byakko-v0.2/CLAUDE.md
  Trigger: on_output_review, on_multi_step_task_checkpoint

Use modules only when the matching event occurs.
Do not alter host personality or identity.
```

---

## 11. 與 manifest 的關係

module manifest 解決的是：

**每個模組如何自我描述。**

總路由檔解決的是：

**當事件發生時，應該先叫誰。**

所以兩者分工是：

- manifest：模組身份證
- router：事件派發表

---

## 12. v0.2 最終判定

`四神總路由檔 v0.2` 的目標，是讓 host AI 能在不被改寫人格的前提下，知道四神模組存在，並在合適事件發生時呼叫正確模組。

因此它必須同時滿足：

- 可讀
- 可擴充
- 不侵入人格核心
- 不假裝自己是新的總控人格

---

## 13. 下一步建議

1. 視後續版本演進同步更新四神版本表與入口路徑
2. 考慮補一份 machine-readable 的 `fourgods-router.json`
3. 為 `on_output_review` 與 `on_multi_step_task_checkpoint` 做一次跨模組流程測試
