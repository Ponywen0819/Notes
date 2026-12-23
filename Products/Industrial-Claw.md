#note

# Industrial-Claw 使用心得

# 問題日誌 (Issue Log)

一個問題一條:現象 → 術語 → 預期 vs 實際 → 狀態。

## #1 中文拼音選字時 Enter 直接送出(IME composition 衝突)

- **現象**:輸入欄位用中文拼音輸入法選字時,按 Enter 應該只是「結束選字、確認候選字」,但實際行為是直接把內容送出。

- **術語**:選字狀態正式的稱呼是 **composition**(組字／候選字狀態,輸入法術語也稱 preedit)。這個 bug 的標準描述是「Enter 在 IME composition 期間誤觸送出」。web 端的正解是在 keydown 處理裡檢查 `event.isComposing`(舊慣例是 `keyCode === 229`),或搭配 `compositionstart` / `compositionend` 事件判斷。

- **預期**:組字中按 Enter = 確認選字;組字外按 Enter = 送出。

- **實際**:組字中按 Enter 也觸發送出,選好的字還沒進欄位、內容就被送出去。

- **狀態**:2026-12-22 記錄;待確認是否已回報廠商。

## #2 與主要 agent 對話時,詢問欄位跳出後很快消失並顯示失敗

- **現象**:跟主要 agent 對話過程中,跳出的詢問欄位有時在還沒回應前就很快消失,隨後顯示「失敗」。

- **預期**:詢問欄位應停留到使用者回應為止,之後對話繼續正常進行。

- **實際**:詢問欄位有時一出現就立即消失(使用者還來不及互動),對話顯示失敗。

- **推測**(未證實):詢問元件被訊息串流／更新的 race condition 提前關閉,或詢問請求直接觸發逾時。待補重現步驟(發生頻率、當下進行的操作)再確認。

- **狀態**:2026-12-22 記錄。

## #3 Agent 發布核准後 Skill 未生效,反覆出現發布核准卡

- **現象**:透過 IndustrialClaw System Chat 建立新 Agent,完成 Skill 開發及安全掃描後,核准 Publish Agent 權限卡,但 Skill 並未成功發布至正式版本。重新查詢發布狀態時,系統再次產生相同版本的核准卡;第二次核准後,問題依然存在。

- **環境**:

  - Version:dev
  - Build ID:30df83539e9607c4
  - OpenShell:false
  - 發生時間:2026-12-22 11:18–11:19 GMT+8
  - 操作介面:Dashboard System Chat
  - Agent:guidellm-benchmark-agent
  - Skill:qcs9075-preflight
  - Risk Level:Medium(24/100)

- **重現步驟**:

  1. 透過 System Chat 建立新 Agent,選擇「新寫 Skill」。
  2. 系統完成開發副本及安全掃描,產生 Publish Agent 核准卡。
  3. 使用者選擇 Allow once → 系統回傳「核准已使用」,但未提供發布成功結果。
  4. 查詢開發副本狀態,系統再次產生相同版本的核准卡。
  5. 使用者再次選擇 Allow once → 讀取已安裝版本,確認 Skill 仍不存在。

- **預期**:核准一次後即可完成發布;開發副本同步至正式版本;Agent 可以在自己的對話中使用新 Skill;系統進入後續的 Memory 與 Task 建立流程;未修改的相同版本不應重複要求核准。

- **實際**:兩次核准均回傳相同結果(原始報告此處引用兩段 JSON 回傳,分別為 6 行與 5 行,貼文未含內容,可之後補);查詢正式版本時,Skill 仍不存在。

- **追蹤資訊**:

  - 第一次 Approval ID:`approval-83cedfb3-8c93-4a05-ab5e-4d3d497bfaf8`
  - 第二次 Approval ID:`approval-098be587-e1f3-4a91-9e17-5b2bec3d4fe9`
  - Draft ID:`draft-bad2f5a1-6ba2-4933-820f-2cf3faf16690`
  - 兩次核准的 Development Digest 完全一致:`2849e5cfc747baf06080f1bcf70eeab1c9eb2368a7741d0bca40fd7a8c40b0d6`

- **初步分析**(推測,尚未確認根因):

  1. Approval 狀態已變更為 consumed,但實際 Publish 是否有被執行?
  2. 核准完成後,發布流程是否正確接續?
  3. 是否存在發布失敗但沒有回傳錯誤的情況?
  4. 為何相同 Digest 在核准後仍會重新產生核准卡?
  5. 是否缺少發布後的正式版本一致性驗證?

- **影響範圍**:建議優先級 High(阻斷本次開發流程)。Agent 雖已建立,但無法完成第一個 Skill 的發布,導致後續 SSH 自動盤點、模型部署、編譯及 GuideLLM 自動化實驗均無法進行。此問題發生在 Agent 發布階段,尚未進入 Task Run,與遠端 SSH 登入或模型推論無關。

- **狀態**:2026-12-22 記錄;報告可直接提供給 AE 團隊,尚未正式提交。出處:本次兩次發布核准紀錄、正式版本查驗結果、AE wiki · build-flow。

## #4 刪除 Agent 的 Materials 時顯示「被 agent 佔用」,但實際上沒有 agent 在跑

- **現象**:嘗試刪除某 agent 的 materials 時,系統阻擋並表示檔案被 agent 佔用;但系統中只有該 agent 本身,而且當下沒有任何 agent 程序或 session 在執行。

- **術語**:這類「沒有程序在跑卻擋刪除」的情況通常是 **file lock / handle leak(過期鎖,stale lock)**:開啟檔案的进程已結束,但檔案 handle 或 lock 記錄沒被釋放/清理,系統仍判定 in use。常見根因:agent runtime 結束時沒關閉 materials 的檔案 handle、session 銷毀不完整、或程序異常結束後殘留 lock 檔。

- **預期**:agent 沒有在執行時,其 materials 應可正常刪除。

- **實際**:回報被 agent 佔用而無法刪除,但沒有任何東西在跑,佔用宣稱與實際狀態不符。

- **狀態**:2026-12-23 記錄;待補:是哪個 agent、錯誤訊息原文、重現步驟(刪除前做過什麼操作),以及是否為重啟/清理 lock 後即可刪除。