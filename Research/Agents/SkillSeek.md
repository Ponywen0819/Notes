#paper

[SkillSeek: Revisiting Agent Skill Retrieval at Marketplace Scale](https://arxiv.org/abs/2609.38822)

> arXiv:2609.38822v1 ｜ 2026-09-30 ｜ cs.IR ｜ AACL-IJCNLP 2026(作者預印本)
> 作者:Guanqun Yang、Wenlong Zhang、Ping Wang(Stevens Institute of Technology)、Tian Shi(Independent Researcher)
> 程式碼:https://github.com/guanqun-yang/SkillSeek

---

# 一、問題與定位 (Problem & Positioning)

## 1. Agent Skills 的「選擇」瓶頸

Anthropic 的 Agent Skills 把可重用的程序性知識打包成 `SKILL.md` 目錄,採**漸進式載入**:

- 啟動時只放一條約 30 token 的 metadata(name + description)
- 判斷相關時才載入完整 body
- 附帶的 scripts / resources 再按需取用

至於「每個任務該浮出哪些 skill」,規格把這件事留給 agent harness 決定。

公開 skill 的聚合規模膨脹得很快:

- 47,150(Li et al., 2026)
- 55,315(Gao et al., 2026)
- 超過 118,000(Chen et al., 2026)
- 238,180(Holzbauer et al., 2026,各大分發平台的最新爬取)

瓶頸因此從「寫 skill」轉移到「**選 skill**」。

## 2. 為什麼不能全部塞進 context、也不能多塞幾個

**全塞進去沒用**:即使只有 192 個 skill,全部載入 context 的 pass rate 仍停在 no-skill 基線,token 成本卻多了 59%(論文 Appendix F,見 [[#六、補充實驗(Appendix)|§六]])。

**多塞幾個也不是免費的**:SkillsBench 顯示加 skill 的增益**非單調**。

- 1 個相關 skill:+17.8%
- 2–3 個:+18.6%
- 4 個以上:退回 +5.9%

> 直覺: skill 不是越多越好,多餘的 skill 會干擾 agent 的判斷。
>
> 所以 retriever 不能只是「撈到一個大概相關的」,而要**精準**決定載入哪幾個。

## 3. 現有答案:把選擇外包給 LLM

Liu et al. (2026b) 是最接近的前作:

- 在 34K skill 的 marketplace pool 上,用 BM25 + dense embedding 做 reciprocal-rank fusion(RRF)
- 讓 agent 在自己的決策迴圈裡反覆改寫 query、探索候選
- 最後**合成**出一個任務專屬的 refined skill

這個設計有真實的優點。論文引用 Terminal-Bench 2.0 的 tensor-parallelism 案例:

- agent 先撈到兩個部分相關的 skill:`torch-tensor-parallel`、`pytorch-research`
- 再合成出一個新 skill,結合前者的 weight-sharding 與後者的自訂 `autograd.Function` 寫法

這種「沒有單一 skill 足夠、但組合起來可以」的合成,靜態 retriever 做不到。

代價是:**每個任務都要付 LLM token**,包括根本不需要合成的任務。

## 4. 本文定位

SkillSeek 的貢獻是**實證性**的,不是新方法:

- 用標準 IR 配方(BGE-base bi-encoder → 小型 cross-encoder,透過 MCP 暴露)建一個開源的 two-stage skill retriever
- 在 4×11 的 (pool, backbone, method) 網格上,證明這個確定性(deterministic)配方能達到與 LLM-mediated retrieval **觀察上相當(observed parity)**的 pass rate
- 而且**迴圈內 LLM 成本為零**

> 直覺: 這篇的核心問題是「LLM 合成 skill 的優勢,實際上多常派上用場?」
>
> 答案是:在 SkillsBench 上不常。連純 `bm25` 都在 4 個設定中的 3 個追平或超過 Liu 的 refined loop。

---

# 二、方法 (Method):SkillSeek

SkillSeek 是一個坐在 agent 與 skill pool 之間的**確定性 two-stage retriever**,包成 MCP server,所以任何支援 MCP 的 harness(Claude Code、Codex CLI、OpenHands 等)都能直接接上,不用改原始碼。

```mermaid
flowchart LR
    T["任務 (task)"] --> A["Agent<br/>(OpenHands SDK)"]
    A -- "skill_lookup(query, k)" --> S1["Stage 1<br/>BGE-base bi-encoder<br/>cosine top-20"]
    S1 --> S2["Stage 2<br/>bge-reranker-v2-m3<br/>cross-encoder → top-5"]
    S2 -- "name: description ×5" --> A
    A -- "skill_load(name)" --> B["完整 SKILL.md body"]
    B --> A
    A --> V["pytest verifier<br/>graded reward ∈ [0,1]"]
```

## 1. Two-Stage Retriever

**Stage 1:bi-encoder 粗篩**

- 模型:BGE-base(`BAAI/bge-base-en-v1.5`),110M 參數,768 維 embedding
- 把 query 跟所有已索引 skill 算 cosine similarity
- 取 top-20($k_{\text{init}}=20$)

**Stage 2:cross-encoder 精排**

- 模型:`bge-reranker-v2-m3`,568M 參數
- 把 20 組 (query, skill) pair 聯合打分
- 回傳 top-5

> 直覺: bi-encoder 把 query 和文件各自編碼,快但粗;cross-encoder 把兩者一起讀,準但貴。
>
> 先用便宜的縮小範圍,再用貴的排序,這是 IR 的標準兩段式配方,本文刻意不發明新東西。

兩個模型都跑在 **CPU** 上,每次 `skill_lookup` 中位數約 1.1 秒(p95 為 1.9 秒),不需要 fine-tune。

## 2. 索引什麼文字:Tool-REX v3

每個 skill 被索引的文字是:

- `name`
- `description`
- 加上一組 **Tool-REX v3 結構化 profile**:四個依序排列的 tag(file-type、primary operation、兩個 secondary)

`SKILL.md` 的 body **不索引**,只在 `skill_load` 時按需取用。

為什麼要這樣設計:

- 只有 name + description,常常缺少 cross-encoder 需要的 file-type 與 operation 字面形式(surface form)
- 直接把 body 附上去,又會帶進雜訊

Tool-REX profile 依循 Lu et al. (2025) 的 document expansion 做法,由 LLM **離線**生成一次,之後所有 trial 重複使用:

- 模型:`gpt-oss-120b`,vLLM,greedy decoding(temperature 0)
- 輸出上限:每個 skill 最多 256 token
- 算力:兩張 RTX 6000 上不到 2 GPU-hours

**實例(論文 Listing 1,真實例子)**:`pdf-excel-diff` 這個 skill 的索引文字是三行串接:

```
pdf-excel-diff
Compare a PDF document against an Excel spreadsheet, flagging cells whose values differ.
pdf, compare, excel, xlsx
```

第三行的四個 tag(`pdf`、`compare`、`excel`、`xlsx`)正好補回 cross-encoder 需要的字面形式。

## 3. Tool-REX 的三次迭代(Appendix G)

這段是整篇最有工程價值的細節:**document expansion 怎麼失敗**。

1. **v1:自由 tag → 字面形式漂移 (surface-form drift)**

   要 LLM 給每個 skill 3–5 個自由描述 tag。在 `pdf-excel-diff` 上得到 `file comparison`、`tabular data`、`document inspection`,卻漏掉字面的 `excel` 和 `xlsx`。

   對字面重疊很敏感的 cross-encoder 因此把 gold skill 排到第 2、3 名,這類任務的 R@5 從 1.0 掉到 0.5。

2. **v2:file-type + 函式庫名 + operation → 函式庫名綁架 (library-name hijack)**

   加入明確的 file-type 與函式庫 tag,例如 `pdf pypdf reportlab pdfplumber`。

   在 marketplace 規模下,任何「長得像 pdf」的 query 都被函式庫名主導:

   - 真正的 `pdf` skill 的 tag 被 Python 函式庫名淹沒,反而少了 `pdf` 這個字本身
   - 這些函式庫 tag 又出現在不是 gold 的近似 skill 上

   結果 `court-form-filling` 在 34K 規模下 R@5 從 1.0 掉到 0.0。

3. **v3(最終版):四個有序 tag,不放函式庫名**

   固定輸出四個 tag:file-type、primary operation、兩個 secondary。

   在 34K pool + MiniMax-M2.7 上,比 name + description 基線的 agent pass rate 高 +12.8%;在共同子集上的成對比較為 24 勝、5 負、41 平。

> 直覺: cross-encoder 是靠「query 與文件的字面重疊」吃飯的。
>
> 擴寫要做的是**補回使用者會打的那個字**(xlsx),而不是寫得更抽象(tabular data)或塞進一堆專有名詞(pypdf)。

## 4. MCP Server 介面

SkillSeek 對 agent 暴露三個唯讀 tool:

- `skill_lookup(query, k)`:回傳 top-$k$ 候選,每行 `name: description`
- `skill_load(name)`:回傳指定 skill 的完整 `SKILL.md` body
- `skill_list()`:回傳所有 skill 的 name 與 description(agent 很少用)

Server 端有一個 `X-Skill-Method` HTTP header,讓實驗 driver 能切換 `skill_lookup` 背後的 retriever,而**不改 agent 看到的 tool schema**。

> 直覺: 這讓所有條件(bm25、rerank、liu_hybrid、liu_refined)在 agent 眼中長得一模一樣,A/B 比較才公平。

## 5. 強制 agent 先查 skill 的提示(Appendix C)

光是提供 tool,agent 不一定會用。論文注入兩段指令:

- **System prompt 後綴**:要求在探索 workspace 前**必須**先呼叫 `skill_lookup`,再 `skill_load` 最相關的結果
- **第一則 user message 後綴**:`[REQUIRED FIRST STEP]`,第一個 tool call 必須是 5–15 字的 `skill_lookup` query,至少 `skill_load` 一次後才能開始做任務

效果:

- 只有 system nudge:各 backbone 約 40%–60% 會呼叫 `skill_lookup`
- 雙重 nudge:所有測試的 backbone 都提升到 95.5%

---

# 三、任務設定與方法細節

## 1. 兩個 skill pool

論文刻意選了規模與策展程度對比鮮明的兩個 pool。

**192-skill curated pool(SkillsBench,Li et al., 2026)**

- 任務:89 個可確定性驗證(deterministically-verified)的任務
- 原始檔:233 個 `SKILL.md`(平均每任務約 2.6 個)
- 去重:依名稱去重後 192 個(約 41 個 skill 出現在多個任務的 bundle 裡)
- 用途:測「每個相關 skill 都在目錄裡」時的檢索品質上限
- 備註:Li et al. 原論文 Table 1 用的是 84 題子集(排除 5 題當時 verifier 還不確定),本文用完整 89 題

**34K marketplace pool(Liu et al., 2026b)**

- 來源:從公開 skill hub 收集,依寬鬆授權與內容品質過濾
- 用途:測「要在大量無關 skill 中找到對的」時的有效性
- 備註:作者存取時(2026-05-24)該資料集沒有 license 檔

## 2. Agent backbone

- **主要**:Qwen3.5-397B-A17B(397B 總參數,每 token 17B active),Code-Arena 1,257
- **次要**:MiniMax-M2.7,Code-Arena 1,158,約低 99 分,試驗中雜訊更大
- 兩者都透過 OpenRouter 呼叫

## 3. Agent harness:為什麼選 OpenHands SDK(Appendix B)

Harness 必須同時滿足三個條件:原生支援 MCP、可用 Python 搭配 open-weight backbone 腳本化、開源(避免 harness 端優化混淆檢索比較)。

- **Claude Code**:閉源,skill-discovery 迴圈無法審計
- **Codex CLI**:同樣閉源,且綁定單一模型家族
- **Gemini CLI**:開源,但只能以 Node.js subprocess 走 stdio,沒有 Python SDK,且綁 Gemini
- **Terminus-2**:刻意極簡的 benchmark 基線(約 1.5K LOC),沒有原生 MCP 也沒有 skill 模組
- **OpenHands SDK**:開源、模型無關、可 Python 腳本化,原生 MCP 與 skill 模組 → **唯一合格**

## 4. 比較的方法(四個家族)

除了 `liu_refined` 回傳它 refinement 步驟選出的 1–3 個 skill,其餘方法都把 top-5 透過 `skill_lookup` 交給 agent。

1. **Reference**:`none`,不掛任何 skill

2. **Classical IR**:純 `bm25`(`rank_bm25` 套件,預設 tokenization,無 stemming)

3. **OSS retriever(本文)**:BGE-base 取 top-20 → stage-2 reranker

   - 主網格:`bge-reranker-v2-m3` 或 `Qwen3-Reranker-0.6B`
   - 分析章節額外換成 Qwen3-Reranker-4B / 8B,以及商用 API Voyage `rerank-2.5`、`rerank-2.5-lite`

4. **Baseline(Liu et al., 2026b)**,兩個變體:

   - `liu_hybrid`:BM25 與 Qwen3-Embedding-4B 用 RRF(top-60)融合,agentic retrieval 在**主 agent 迴圈內**執行
   - `liu_refined`:把探索移到一個 **LLM-mediated refinement subagent**,每個任務在主 agent 開始前跑一次

## 5. Baseline 重現的偏差方向(Appendix D)

作者在自己的 driver 裡重現 Liu 的兩個方法,並明講**每一項偏差都削弱 `liu_refined`**:

- 用 `curl` 從 server 取 skill(原版是預先填好的目錄)
- 探索上限 10 個 command(原版不設限)
- 拿掉選用的 `skill-creator` meta-skill
- refined skill 輸出上限 1–3 個(原版不設限)
- 檢索端:`rank_bm25`(無 stemming)取代 SQLite FTS5,並省略 hybrid endpoint 的 content-embedding 混合

> 直覺: 這代表準確度比較**偏袒 SkillSeek**:完整重現的 `liu_refined` pass rate 只會更高。
>
> 但成本比較反過來:被拿掉的「開放探索」和「不限輸出」只會讓 `liu_refined` 更貴,所以 51.30 美元是**低估**。

## 6. 評估協議

- 每個 trial 是一次 agent 執行,上限 30 turns、600 秒 wall-clock
- 每個 trial 用全新的 `DockerDevWorkspace` 容器
- Verifier 是確定性的 pytest,但**不是二元**:回傳 $[0,1]$ 的 graded reward,等於該任務通過的 check 比例(例如 `enterprise-information-search` 單次得 0.200,`weighted-gdp-calc` 得 0.593)
- **Agent pass rate** = 89 題的平均 graded reward,失敗/缺漏的 trial 記為 0
- 主網格每格**只跑一次** 89 題

---

# 四、實驗結果 (Results)

> 閱讀提示:論文中的「+5.7%」這類數字,指的是 pass rate 的**絕對差(百分點)**,例如 0.409 − 0.352 = +5.7%。

## 1. 主結果(Table 1)

89 題 SkillsBench 的平均 pass rate。**粗體**為該欄最佳。

| Method | 家族 | 192 / Qwen3.5 | 192 / MiniMax | 34K / Qwen3.5 | 34K / MiniMax |
| --- | --- | --- | --- | --- | --- |
| `none` | reference | 0.352 | 0.267 | 0.352 | 0.267 |
| `bm25` | classical IR | 0.430 | **0.387** | 0.420 | **0.346**‡ |
| `bge-reranker-v2-m3` | 本文:OSS cross-encoder | **0.480** | 0.371 | 0.409 | **0.346**‡ |
| `Qwen3-Reranker-0.6B` | 本文:OSS LM-based reranker | 0.430 | 0.353† | **0.442**‡ | 0.341 |
| `liu_hybrid` | Liu,無 refinement | 0.470 | 0.378 | 0.417 | 0.335 |
| `liu_refined` | Liu,完整 LLM loop | 0.397 | 0.344 | **0.442**‡ | 0.329 |

† 88/89:`earthquake-phase-association` 在多數 MiniMax 條件下逾時。
‡ 在雜訊範圍內打平。

## 2. 發現一:確定性方法追平 LLM-mediated loop

**純 `bm25` 在 4 個設定中的 3 個勝過 `liu_refined`**

- 192 / Qwen3.5:0.430 vs. 0.397
- 192 / MiniMax:0.387 vs. 0.344
- 34K / MiniMax:0.346 vs. 0.329

**唯一例外是 34K / Qwen3.5**

`liu_refined`(0.442)勝過 `bm25`(0.420),但 SkillSeek 的 `Qwen3-Reranker-0.6B` 也是 0.442。

**最佳 cross-encoder 在其他設定都不輸 `liu_refined`**

最大差距在 192 / Qwen3.5:0.480 vs. 0.397(+0.083)。

> 作者強調這些都是單次 trial 的觀察差異,**不宣稱任一方向有確定優勢**(見 [[#八、限制 (Limitations)|§八]])。

## 3. 發現二:小 pool 輕量勝,大 pool 重型追上

勝出的方法隨 pool 大小改變:

- **192 curated pool**:最簡單的方法最好 —— MiniMax 上 `bm25` 領先,Qwen3.5 上約 0.5B 的 `bge-reranker-v2-m3` 領先
- **34K marketplace pool**:重型方法追上 —— `Qwen3-Reranker-0.6B`(0.442)與 `liu_refined`(0.442)打平

追蹤同一方法從 192 → 34K(Qwen3.5)的變化:

| 方法 | 192 → 34K | 類型 |
| --- | --- | --- |
| `bge-reranker-v2-m3` | −7.1% | 輕 |
| `liu_hybrid` | −5.3% | 輕 |
| `Qwen3-Reranker-0.6B` | +1.2% | 重 |
| `liu_refined` | +4.5% | 重 |

## 4. 發現三:同樣的分裂也出現在 Liu 自己的兩個變體裡

這個模式不是 SkillSeek 特有的:

- 192 pool 上,`liu_hybrid` 勝 `liu_refined`:Qwen3.5 +7.3%(0.470 vs. 0.397),MiniMax +3.4%(0.378 vs. 0.344)
- 34K / Qwen3.5 上順序反轉,`liu_refined` 小勝 +2.5%(0.442 vs. 0.417)

結論:**LLM-mediated refinement 在小而乾淨的 pool 上有害,在大而嘈雜的 pool 上有益**。

**與原論文數字的落差(Appendix D)**

- Liu et al. 在 192 / Qwen3.5 回報 refinement 有幫助:0.267 → 0.308(+4.1%)
- 本文量到的是有害:0.470 → 0.397(−7.3%)
- 但 Liu 自己在 Kimi K2.5 上也回報 refinement 有害:0.335 → 0.267(−6.8%)

所以「幫助 → 傷害」的符號翻轉,在 Liu 自己的資料裡跨 backbone 就已經出現過。

## 5. 成本拆解(Table 6,34K / Qwen3.5)

| Method | pass rate | Δ vs. none | retrieval 成本 | agent-loop 成本 | 總計 |
| --- | --- | --- | --- | --- | --- |
| `none` | 0.352 | n/a | n/a | 27.41 美元 | 27.41 美元 |
| 本文(BGE + bge-rrk-v2-m3) | 0.409 | +5.7% | 0(CPU) | 27.54 美元 | 27.54 美元 |
| `liu_hybrid` | 0.417 | +6.5% | 0 | 39.43 美元 | 39.43 美元 |
| `liu_refined` | **0.442** | +9.0% | 25.63 美元 | 25.67 美元 | 51.30 美元 |

逐項解讀:

- **SkillSeek**:檢索端零 LLM 成本,agent 自身花費與 no-skill 基線只差不到 0.5 美元(27.54 vs. 27.41)

- **`liu_hybrid`**:檢索不另外花 LLM 錢,但因為檢索在主迴圈內,agent 多花了好幾輪發搜尋 query,agent-loop 成本**多 44%**(39.43 vs. 27.41)

- **`liu_refined`**:refinement subagent 先花 25.63 美元,讓主迴圈降到 25.67 美元(甚至低於 no-skill 基線),但總計 51.30 美元,只換到 +9.0%

> 直覺: `liu_refined` 的主迴圈變便宜,是因為它已經拿到量身打造的 skill,不用自己摸索。
>
> 但這筆錢只是挪到前面付,而且付得更多。

---

# 五、Ablation 與分析

## 1. 三項 ablation(34K / Qwen3.5)

> 注意:ablation 用較高的 trial 平行度執行,會壓低絕對 pass rate。預設配置在這裡是 0.360(主網格是 0.409),所以下表的 Δ 都以 0.360 為基準。

**(i) 索引文字(Table 2)**

| 索引文字 | pass rate | Δ |
| --- | --- | --- |
| name + description | 0.338 | −2.2% |
| + body[:800] | 0.328 | −3.2% |
| + Tool-REX v3(預設) | **0.360** | 0 |

附上原始 body 反而更差:body 裡的實作細節稀釋了 name + description 的辨別訊號(noise leakage)。

**(ii) Stage-1 候選深度 $k_{\text{init}}$(Table 3)**

| $k_{\text{init}}$ | pass rate | Δ |
| --- | --- | --- |
| 10 | 0.338 | −2.1% |
| 20(預設) | **0.360** | 0 |
| 50 | 0.315 | −4.5% |
| 100 | 0.324 | −3.5% |

**(iii) 交給 agent 的 top-$k$(Table 4)**

| top-$k$ | pass rate | Δ |
| --- | --- | --- |
| 1 | 0.340 | −2.0% |
| 3 | 0.360 | 0 |
| 5(預設) | **0.360** | 0 |
| 10 | 0.369 | +0.9% |

## 2. 為什麼 stage-1 越深反而越差

天真地套用後面的 recall-ceiling 論點會預測:34K pool 的 R@5 遠未飽和,所以加深 stage-1 應該有幫助。

資料說的相反。

> 直覺: agent 大多只載入 rank-1(見下節「rank-1 commit」)。
>
> 所以重點是 cross-encoder 排序**最頂端是否乾淨**,而不是候選池夠不夠深。候選越多,成對比較越多,越可能有一個「看起來很像」的近似 skill 把 rank-1 擠掉。

## 3. Rank-1 commit:為什麼 top-3 就夠

- $k=1$ 比 $k=5$ 少 2.0%
- $k=3$、$k=5$、$k=10$ 彼此差距在 1% 以內

Agent 大多數時候直接採用 rank-1,但當 cross-encoder 的 top-1 錯了,一兩個備選能救回來。超過 3 個就沒有額外收益。

## 4. 機制:First-Stage Recall Ceiling(Table 5)

作者提出的單一機制:

> **cross-encoder 的容量能幫多少,取決於 stage-1 之後還剩多少 recall 沒被撈到。**

| 檢索方法 | 192 R@5 | Δ | 34K R@5 | Δ |
| --- | --- | --- | --- | --- |
| *Stage 1(無 cross-encoder)* | | | | |
| `bm25` | 0.546 | n/a | 0.391 | n/a |
| BGE-base | 0.546 | ±0.0% | 0.379 | −1.2% |
| *Stage 2(+ cross-encoder)* | | | | |
| + `bge-reranker-v2-m3` | 0.581 | +3.5% | 0.433 | +5.4% |
| + Tool-REX v3 索引 | n/a | n/a | **0.478** | **+9.9%** |

**192 pool:recall 已到天花板**

`bm25` 的 R@5 就有 0.546,BGE-base 一樣,reranker 只加 +3.5%。這個 pool 是手工建成「一定有對的 skill」,字面 metadata 比對就夠了,再加容量也提升不了 top-1 精度。

**34K pool:recall 遠未飽和**

`bm25` 0.391、BGE-base 0.379,reranker 加 +5.4%,再加 Tool-REX v3 索引後達 +9.9%。

**與前人一致**

- Rosa et al. (2022):monoT5 從 60M 擴到 3B,out-of-domain 增益(+0.107 nDCG@10)遠大於 in-domain(+0.042 MRR)
- Li et al. (2024):query expansion 反而讓強 cross-encoder 在乾淨測試集上變差

> 直覺: 如果對的 skill 已經在候選清單頂端,小 reranker 就夠了;
>
> 只有當對的 skill 埋在清單下方、需要被「拉上來」時,大 reranker(或 LLM refinement)才有用武之地。這同時解釋了 [[#4. 發現三:同樣的分裂也出現在 Liu 自己的兩個變體裡|§四.4]] 的符號翻轉。

## 5. Reranker 擴展在 0.6B 就飽和(Figure 2a)

34K / Qwen3.5 上的 pass rate:

| Reranker | pass rate |
| --- | --- |
| Qwen3-Reranker-0.6B | 0.442 |
| Qwen3-Reranker-4B | 0.430 |
| Qwen3-Reranker-8B | 0.450 |
| Voyage `rerank-2.5`(商用) | 0.435 |

- Qwen3 家族幾乎持平:4B 非單調下跌,8B 回升,參數多 13 倍只比 0.6B 多 +0.7%
- 最強的單一 reranker 也只是追平 `liu_refined`(0.442 附近),符合 recall ceiling 限制了 stage-2 能做到的上限
- Qwen3-Reranker-8B 小勝 Voyage `rerank-2.5` +1.5%,89 題成對比較為 13 勝、67 平、9 負

## 6. Helpfulness Gap:recall 高不等於有幫助

為了解釋「Voyage `rerank-2.5` top-5 recall 最高,pass rate 卻輸」,作者定義了 **helpfulness gap**。

對 retriever $m$,把 89 題分成兩組:

- 命中集 $G_m$:$m$ 的 top-5 包含一個策展的 gold skill
- 未命中集 $\bar{G}_m$:不包含

Helpfulness gap 定義為兩組平均 pass rate 的差:

$$
\Delta_m = \mathrm{E}_{t \in G_m}[\text{pass}_t] - \mathrm{E}_{t \in \bar{G}_m}[\text{pass}_t]
$$

符號的三種解讀(Appendix I):

- **正**:撈到 gold 對 agent 有幫助
- **接近 0**:檢索訊號被其他因素(agent 雜訊、執行難度)淹沒
- **負**:撈到的 gold 反而比沒撈到更讓 agent 混亂

Figure 2b 的結果:

| Reranker | top-5 recall | $\Delta_m$ |
| --- | --- | --- |
| Voyage `rerank-2.5` | 72.2%(最高) | −0.025 |
| `bge-reranker-v2-m3` | — | +0.012 |
| Qwen3-Reranker-8B | — | +0.149(最高) |

(論文只給出 Voyage 的 recall 數值,其餘欄位未在正文列出。)

**機制**:agent 約有 65% 的任務直接採用 rank-1 候選,所以重要的是 **rank-1 對任務有用**,而不是 gold 有沒有出現在 top-5 某處。

Voyage `rerank-2.5` 是為通用 query-document 相關性訓練的,它的 rank-1 會過度提拔「語意相似但不是 gold」的 skill。Qwen3-Reranker-4B 的下跌也可用同一原因解釋。

> 直覺: 這是 IR 指標與下游任務指標**脫鉤**的具體例子。
>
> 「撈得到」是 retrieval 的問題,「撈到的東西能不能被用好」是 agent 的問題。只看 R@5 選 reranker 會選錯。

## 7. 逐題勝負(Table 7,34K / MiniMax,rerank vs. none)

| 任務 | Δ pass rate |
| --- | --- |
| *最大勝(rerank 撈到 gold)* | |
| `flood-risk-analysis` | +1.00 |
| `pg-essay-to-audiobook` | +1.00 |
| `gravitational-wave-detection` | +0.89 |
| `earthquake-plate-calculation` | +0.88 |
| `grid-dispatch-operator` | +0.83 |
| *最大負(pool 中有近似雙胞胎)* | |
| `gh-repo-analytics` | −0.25 |
| `mario-coin-counting` | −0.33 |
| `adaptive-cruise-control` | −0.50 |
| `energy-ac-optimal-power-flow` | −0.65 |
| `parallel-tfidf-search` | −0.80 |

**最大勝**發生在 gold skill 的 name/description 與 agent query 高度吻合時。

**最大負**發生在 pool 裡有另一個描述近似的「雙胞胎」skill,cross-encoder 選錯。

這些失敗不是覆蓋率問題(gold 在 pool 裡),而是**排序失敗**:cross-encoder 缺乏「哪個 skill 能通過 verifier」的訊號來區分字面近似的雙胞胎。

## 8. 依難度分層(Table 8,34K / MiniMax)

| 難度 | $n$ | none | rerank | lift |
| --- | --- | --- | --- | --- |
| easy | 6 | 0.254 | 0.306 | +5.2% |
| medium | 52 | 0.324 | 0.378 | +5.4% |
| hard | 26 | 0.194 | 0.274 | +8.0% |

(難度標籤來自各任務的 `task.toml`,89 題中有 3 題沒有標籤。)

Hard 任務的 no-retrieval 基線最低(0.194),可提升空間最大,檢索帶來的增益也最大,與 recall-ceiling 論點一致。

---

# 六、補充實驗(Appendix)

## 1. 把整個 pool 塞進 context(Appendix F,前導實驗)

Backbone 為本地 vLLM 的 `gpt-oss-120b`,每個條件 3 次 × 89 題(267 trials)。

| 條件 | pass rate | tokens / trial |
| --- | --- | --- |
| `none`(不載入) | 0.384 | 268K |
| `all`(載入全部 192 個) | 0.387 | 426K(+59%) |
| `oracle`(每題策展的 1–3 個) | 0.484 | 314K(+17%) |

全部載入 ≈ 什麼都不載入,卻多花 59% token。精準選對 1–3 個則提升約 10 個百分點。

> 直覺: 窮舉載入不能取代「選擇」。更強的 backbone 也許能吸收部分雜訊,但方向性結論成立。

## 2. Backbone 強度與雜訊(Appendix E)

- 能力差:Code-Arena 約 99 分差距,對應 `none` 基線 8.5% 的差距(0.352 vs. 0.267)
- 雜訊差:MiniMax-M2.7 每個條件有 48–57 題(約 50%–64%,與方法無關)出現 `ConversationRunError`、`TimeoutError` 或 `MaxIterationsReached`;Qwen3.5 幾乎為零

> 直覺: 再好的 reranker 也救不了一個常常 crash 的 agent。所以 MiniMax 上的方法差異,看的是條件間的 lift,而不是絕對分數。

## 3. 實驗總花費(Table 11,OpenRouter)

| Backbone | 花費(美元) |
| --- | --- |
| Qwen3.5-397B-A17B(主要) | 617.77 |
| MiniMax-M2.7(次要) | 149.19 |
| GLM 5(探索用) | 45.84 |
| Kimi K2.6(探索用) | 24.67 |
| 總計 | 837.47 |

---

# 七、相關工作脈絡

**Agent Skills 的效果**

- SkillsBench(Li et al., 2026):策展的 `SKILL.md` bundle 在 7 種 model + harness 組合平均 +16.2%,4 個以上的 bundle 退回 +5.9%
- SWE-Skills-Bench(Han et al., 2026):49 個公開 SWE skill 中有 39 個對 pass rate 零影響,只有 7 個在領域任務上有明顯增益

**Skill 選擇與檢索**

- Liu et al. (2026b):最接近的前作,34K pool 上 Claude Opus 4.6 從策展的 51.2% 掉到 40.1%,refinement 拉回 48.2%
- SkillRouter(Zheng et al., 2026,同期工作):在約 80K 的 pool 上研究同一個 routing 問題

  - 隱藏 skill body 會損失 37–44 點 routing accuracy
  - 1.2B 的 body-aware retrieve-and-rerank pipeline 達 74.0% Hit@1

**與 SkillRouter 的差異**

1. 他們 fine-tune 自己的 encoder 與 reranker;本文完全 training-free、現成模型
2. 他們沒有與 LLM-mediated loop 比較,也沒報 token / 金額成本,而成本正是本文的主軸
3. 「body 很關鍵」vs.「附上 body 降 3.2%」量的是不同東西:routing accuracy 問 gold 是否排第一,pass rate 問浮出的 skill 是否幫 agent 完成任務 —— helpfulness gap 顯示兩者可能反向

**Skill pool 的建造與安全**

- 壓縮:SkillReducer 把 description / body 壓縮 48% / 39%
- 雙目標調優:SkillMOO 對 (pass rate, cost) 做 bi-objective search
- Skill 編譯:SkVM 把 skill 當程式碼編譯,任務完成率 +15.3%
- 自動挖掘:SkillFoundry 相對既有函式庫 71.1% novelty
- 攻擊:guidance-injection 攻擊成功率 16%–64%,躲過 94% 的掃描器
- 供應鏈:121 個 marketplace skill 指向已廢棄、可被認領的 repo
- 防禦:SkillSieve 預載風險評分 0.800 F1,每個 skill 成本 0.6 美分

---

# 八、限制 (Limitations)

論文有獨立的 Limitations 章節(前六項),後三項來自 Appendix。

1. **單次 trial 評估**

   主網格每格只跑一次 89 題。作者把 34K / MiniMax / `bge-reranker-v2-m3` 重跑三次,標準差約 1%,因此把 2% 以下的差異視為雜訊。

   這就是為什麼結論措辭是「observed parity」:真正的等價需要預先設定實務邊界,並對 Qwen3.5 主設定做重複獨立 rollout。

2. **缺漏 trial 記為 0**

   OpenRouter 網路錯誤或逾時的 trial 記 0 分而非丟棄。對所有方法一視同仁,但會壓縮方法間的差距:報告的差異在幅度上保守,方向上不受影響。

3. **MiniMax-M2.7 雜訊大**

   約一半的任務出現網路或逾時失敗,絕對 pass rate 降低 5%–10%,方法間差距被壓縮。所以 Qwen3.5 是主 backbone,MiniMax 只當佐證。

4. **192 pool 的選擇偏差**

   SkillsBench pool 是手工策展成「每題都有相關 skill」,小 pool 的數字同時反映檢索品質與策展者的選擇。作者不對 192 pool 的絕對數字做任何主張,只主張跨 pool 的模式。

5. **Stage-1 替代方案只用 recall 比較**

   Recall-ceiling 分析用 R@5 比較 first-stage retriever,便宜且不用 rollout,但不是結論所用的指標。R@5 較高不保證 pass rate 較高(helpfulness gap 已示範兩者可反向)。

6. **主張的範圍很窄**

   所有結果來自 89 題 SkillsBench、單一 harness(OpenHands)、兩個 backbone、兩個 pool。

   Terminal、web、SWE agent 的檢索需求不同,parity 是否成立仍是未知數。SkillRet(16,129 個 skill、4,392 個 query)是自然的下一個測試目標。

7. **Baseline 重現是保守版本(Appendix D)**

   重現的 `liu_refined` 在多處被削弱(探索上限 10 個 command、輸出上限 1–3 個 skill 等)。

   在 34K / Qwen3.5 這個打平的格子上,完整重現可能讓 `liu_refined` 超過 SkillSeek。作者明說這格應視為對 SkillSeek 的樂觀解讀。

8. **Retriever 不審核 skill 的安全性(Appendix J,Risks)**

   SkillSeek 只依相關性排序,不審計、不 sandbox、不驗證 skill。被投毒的 skill 會和正常 skill 一起被排上來;作者建議串接預載風險評分器(如 SkillSieve)。

9. **依賴強制提示(Appendix C)與 ablation 平行度偏移(論文 §4.3 註腳)**

   Agent 只在雙重 nudge 下才穩定(95.5%)先查 skill;ablation 因 trial 平行度較高,絕對值比主網格低(0.360 vs. 0.409),只能看相對 Δ。

---

# 九、重點摘要 (Takeaways)

- **標準 IR 配方是強預設**:BGE-base bi-encoder → 小 cross-encoder,在 SkillsBench 上與 LLM-mediated loop 觀察上打平,迴圈內 LLM 成本為零

- **連 BM25 都很強**:4 個設定中 3 個追平或超過 `liu_refined`

- **成本差將近一倍**:每 trial 51.30 美元 → 27.54 美元,SkillSeek 與 no-skill 基線只差不到 0.5 美元

- **Recall ceiling 是主機制**:stage-1 recall 已飽和時(策展 pool)小 reranker 就夠;未飽和時(marketplace pool)重型 reranker 或 LLM refinement 才有用

- **索引文字比模型大小重要**:Tool-REX v3 四個有序 tag 勝過 name + description 與 + body;擴寫要補「字面形式」,不要寫抽象描述或函式庫名

- **Reranker 擴展在 0.6B 飽和**,開源 Qwen3-Reranker 不輸商用 Voyage

- **Recall ≠ 有用**:helpfulness gap 顯示 recall 最高的 Voyage 對 agent 反而有負面影響,因為 agent 約 65% 只用 rank-1

- **Top-3、$k_{\text{init}}=20$ 就夠**:給更多候選或更深的 stage-1 都沒好處,甚至更差

---

# 十、這篇研究可能的啟發 (Inspirations)

## 1. 系統設計

- **先用便宜的 baseline 打底**:在上 LLM-in-the-loop 之前,先量 BM25 和 two-stage retriever。這篇顯示「花 LLM token 做檢索」常常是在付不需要的錢

- **索引擴寫當成一個可迭代的 prompt**:Tool-REX 的 v1 → v3 是很好的「document expansion 怎麼失敗」案例,可以直接套用到 tool retrieval、MCP server 選擇、甚至 vault 筆記的搜尋

- **條件式升級**:可以設計 router —— 只有在 retriever 信心低或 top 候選彼此近似(near-twin)時,才啟動 LLM refinement 或合成,把 [[#4. 機制:First-Stage Recall Ceiling(Table 5)|recall ceiling]] 變成可在線上判斷的開關

- **Skill pool 的去重與區辨**:最大的失敗來自近似雙胞胎 skill。建 skill marketplace 時,讓相似 skill 的 description 刻意寫出差異,可能比換更大的 reranker 有效

## 2. 評估方法

- **Helpfulness gap 是可以帶走的診斷工具**:任何「檢索 → agent 使用」的系統,都該同時看 retrieval 指標和「命中時 vs. 未命中時」的下游表現差

- **成本拆成 retrieval 端與 agent-loop 端**:`liu_hybrid` 的成本藏在主迴圈的額外 turn 裡,`liu_refined` 則挪到前面。不拆開看會誤判

- **單次 trial + 1% 標準差** 的處理方式(2% 以下視為雜訊、只主張跨 pool 模式)是預算有限時誠實報告的範本

## 3. 開放問題

- Parity 在 terminal / web / SWE agent 上還成立嗎?在 Claude Code 這類閉源 harness 的 skill-discovery 迴圈裡呢?
- Cross-encoder 缺乏「verifier-aware」訊號:能不能用 agent 的成功/失敗軌跡去 fine-tune reranker,直接最佳化 helpfulness gap 而非 relevance?
- Liu 的 skill 合成在「沒有單一 skill 足夠」的任務上確實有獨特價值,這類任務在真實分布中占多少比例?

## 4. 與 vault 其他筆記的關聯

- [[MoMHa - Multi-Objective Harness Optimization]]:同樣在 accuracy 與 token 成本之間權衡,SkillSeek 可視為 harness 中「skill 檢索元件」的一個成本極低的選項
- [[SWE-Explore]]:探討 coding agent 如何探索 repo;skill 檢索是另一種「agent 在開始做事前先找資料」的行為
- [[ReAct]]:`liu_hybrid` 把檢索放進 reason-act 迴圈,正是 ReAct 式設計在 skill 檢索上的成本代價
- [[AgentLance - Decentralized LLM Agent Market]]:marketplace 規模的 skill pool 與 agent 市場面對類似的「在大量供給中選對的」問題
- 待補筆記:[[SkillsBench]]、[[SkillRouter]]、[[How Well Do Agentic Skills Work in the Wild]](Liu et al., 2026b)
