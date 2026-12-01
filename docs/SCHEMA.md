# Schema v4.1 與狀態規則

對應規格書 HMI Spec v4.0，以下為定稿後的修訂。程式定義在 `src/data/types.ts`。

## 相對 v4.0 的變更

| 項目 | v4.0 | v4.1 |
|---|---|---|
| 同步欄位 | 只有 `sync_status` | 每張表加入 `created_at`、`updated_at`、`deleted` (軟刪除)、`dirty` |
| 紀錄種類 | 單一 Habit_Logs | 加入 `kind`：`CHECKIN` (每日打卡) / `ENTRY` (實際內容) |
| 日期 | 只有 `timestamp` | `timestamp` 帶時區偏移 + `local_date` (YYYY-MM-DD) |
| visual_flag | 0 / 1 / 3 | 只存 1 (完成)、3 (略過)；0 由排程推算不存檔；2 保留 |
| 星期 | `getDay()` (0=週日) | ISO weekday：1=週一 … 7=週日 |
| JSON 欄位 | `*_json` 字串 | IndexedDB 直接存物件；同步到 Sheets 時才序列化 |

## 狀態規則

1. **打卡唯一性**：TRACK 習慣每天至多一筆 CHECKIN，ID 為 `ck_<habit_id>_<YYYY-MM-DD>`，跨裝置同步也不會重複。
2. **同日打卡 + 書摘**：左點只寫 CHECKIN；之後新增書摘為獨立 ENTRY，不會產生第二筆打卡。
3. **儲存即完成**：TRACK 習慣存任何 ENTRY，當天 CHECKIN 自動設為完成 (會覆蓋略過)。
4. **星期綁定**：只有綁定的星期會自動帶入課表。未綁定的日子點重訓左側 → 回傳 `NEEDS_WORKBENCH`，開啟 2.0-A 手選，不寫入資料。同一天只綁一份課表。
5. **取消打卡**：再點左側一次 = 取消，重訓自動建立的那筆 ENTRY 一併軟刪除。
6. **合理略過**：左滑寫入 flag 3；再滑取消；已完成不可略過。略過從當週目標扣除，不算失敗，也不推進 N:M。
7. **N:M 週期**：只依實際的重訓 ENTRY 推算 (`MAIN` / `DELOAD`)。
8. **網格狀態**：DONE / SKIP / PENDING_TODAY / MISSED (已過的排程日，保留空白框) / UPCOMING / OFF (非排程日)。非排程日完成仍顯示 DONE。
9. **時間軸 (1.0-B)**：LOG 分頁的紀錄 + 所有閱讀/語言筆記。
10. **預填**：存檔時更新容器 `last_payload`；GENERIC 另記 `last_state.template`。
11. **重訓勾選**：紀錄中每組帶 `done`（舊紀錄缺此欄視為完成）。進工作台時全部未勾，至少勾一組才能存檔；首頁極速打卡 = 全部完成。修改某組的重量或次數 → 該組及同一動作前面的組自動打勾（數值沒變不觸發；後面的組不動；仍可手動取消）。
12. **重訓課表更新**：結構（動作、組數）照這次；有勾的組更新數值，沒勾的組沿用上次課表。按「移除」的動作不會帶到下次，只是沒勾的動作會保留。摘要格式：`深蹲100(1/2) / RDL(略)`。

## 引擎

| engine | 用途 | 容器 (下拉) | Payload |
|---|---|---|---|
| WORKOUT | 重訓 | 課表 (可綁星期) | `exercises[{name, sets[{kg, reps}]}]`，sub_mode = MAIN / DELOAD |
| COFFEE | 咖啡 | 豆單 (sub_mode = POUR_OVER / ESPRESSO) | `grinder, temp_c, grind, ratio, rating, flavors, note` |
| READING | 閱讀、英文 | 書 / 來源 (ACTIVE / ARCHIVED) | `nature (INSIGHT/STATUS/CHUNK), text, example, page, tags` |
| GENERIC | 日記、自建分類 | 選用 | `values{…}` (依 config.fields) + `text` |
| CARDIO | 有氧 (原「騎車」) | 路線 / 主題 | sub_mode = ROAD / INDOOR / RUN / OTHER；`duration_min, distance_km, kcal, avg_hr, max_hr, power_w, cadence_spm, rpe, note, source (HEALTH/MANUAL), hk_type` |

有氧：TRACK、週四/週六。舊的 GENERIC「騎車」開機時自動遷移成 CARDIO（紀錄與路線保留）。

## Apple 健康匯入 (v4.4)

- 內建捷徑讀不到「體能訓練」，改用 Apple Watch 體能訓練「開始 / 結束」自動化記錄時段 (設定見 `docs/HEALTH_SHORTCUT.md`)。
- 運動當下只寫本機檔案 `telemetry/start.txt`、`telemetry/pending.txt` (類型|開始|結束)，不讀健康資料 (手機鎖定時 iOS 拒絕讀取)。
- 「補抓運動數值」在解鎖後 (開啟常用 App) 與每晚 23:30 執行：時段內心率 (平均 / 最大)、動態能量總和、騎自行車距離、步行+跑步距離 → POST `action: health_workout`；讀不到心率或送出失敗就留在清單。
- 雲端：ID = `hk_` + 開始時間，重送回 `DUPLICATE`。`type = 自動` (或空白) 時依資料判斷：騎自行車距離 > 0.1 → 騎車；跑步速度樣本數 `run_samples` > 0 → 跑步；其餘 → 肌力訓練。也接受明確類型文字。跑步距離取 `run_km`，其他取 `distance_km`。
- 騎車 / 跑步 → CARDIO 的 ENTRY 並打卡；肌力訓練 → 重訓習慣的 `kind = HEALTH` 列並打卡，不推進 N:M。

## 多人雲端 (v4.3)

- 同一份 `Code.gs` 支援「自架」與「社團雲端」。管理者 Token 存在 Script Properties (`SYNC_TOKEN`)，成員 Token 存在「成員」分頁 (名字 / 成員ID / Token / 狀態 / 邀請連結 / 建立時間 / 最後同步)。
- 三個資料分頁最後一欄 `owner_id`：空白 = 管理者 (舊資料相容)，`m_xxxx` = 成員。同步、計數、健康匯入一律只看自己的列；同 id 以 (owner, id) 區分。
- 狀態不是 `ACTIVE` 的成員回 `UNAUTHORIZED`。
- 回應附 `member: {name, role: owner|member, space}`，App 存在 meta `cloud_member`，設定頁顯示存放位置與隱私說明。
- 配對 / 邀請連結：`<App 網址>#pair=<base64url({u, t})>`；`showPairing`、`createInvites` 在 Apps Script 編輯器執行，網址取自「設定」分頁 B1。
- 首次開啟引導：存放位置 (社團 / 自己的 Google / 只存手機) → 勾選通用範本 (`src/data/templates.ts`)。已有資料的裝置自動略過；用連結開啟且雲端有自己資料者直接還原。
