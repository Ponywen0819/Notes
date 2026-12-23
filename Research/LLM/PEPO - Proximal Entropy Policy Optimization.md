#paper

[Advancing Entropy-Level Credit Assignment in RLVR via Proximal Entropy Policy Optimization](https://arxiv.org/abs/2609.39402)

> arXiv:2609.39402v1 ｜ 2026-09-30 ｜ cs.AI ｜ NeurIPS 2026 接收
> 作者:Yun Kim、Nojun Kwak(Seoul National University)
> 提出 **PEPO (Proximal Entropy Policy Optimization)** 與單流變體 **PESPO**

---

# 一、問題與定位

## 1.1 GRPO 的 credit assignment 盲點

在 RLVR(Reinforcement Learning with Verifiable Rewards)裡,GRPO 這類 value-model-free 方法因為省掉 critic 而成為主流。

但它有一個結構性的粗糙:**一條 rollout 只算出一個 sequence-level advantage,然後原封不動地發給這條 rollout 的每一個 token**。

「所以」、「the」這種文法填充字,和「改用模 11 週期性」這種決定推理方向的關鍵 token,拿到的是同一份 credit。

## 1.2 既有的補救:越準越貴

要做 fine-grained credit assignment,過去的路線大致分兩類:

- **重型 proxy**:learned value model(PPO)、額外 rollout 的 Monte Carlo 估計、process reward model、attention map、gradient attribution。

  訊號較強,但要多訓一個模型或多抽樣本。
- **輕量 proxy**:**token entropy**。它在 forward pass 時就算好了(vLLM 等推論引擎本來就會算),幾乎零額外成本,所以成為最被廣泛採用的重要性指標。

本文聚焦在後者。

## 1.3 本文主張:entropy 要在「局部」裡比

既有 entropy 方法(例如 80/20:只更新整個 batch 裡 entropy 前 20% 的 token)都在**全域參考框架**下排序 —— 跨整個 batch 比、或直接看絕對值。

作者觀察到這會**系統性偏向兩種 token**:

- 來自**難題**的 token(難題整條序列的 entropy 都偏高)
- 位於**生成前段**的 token(模型還沒決定推理方向前,entropy 普遍較高)

於是難題裡、前段裡的平庸 token,會擠掉真正的決策點。

作者的主張是:**一個 token 是否重要,應該跟它的鄰居比,而不是跟整個 batch 比**。

## 1.4 貢獻

1. 指出 batch-level entropy 指標有**偏向難題與前段**的系統性偏差。
2. 提出 **proximal entropy**:以每個 token 為中心的滑動窗內做 softmax,並證明它對 prompt 難度不變、對位置趨勢近似不變(Proposition 1)。
3. **PEPO** 用它來加權 per-token advantage,在 Qwen3-1.7B / Qwen3-4B / Llama-3.2-3B-Instruct × 四個數學 benchmark 上贏過 GRPO 與兩個 global-entropy baseline。
4. 顯示這個「局部參考框架」本身可移植:直接塞進 80/20 就會變好;搬到 single-stream RL(SPO)時,global entropy 方法掉到 baseline 以下,PEPO 仍然提升。

---

# 二、背景:GRPO、Token Entropy 與兩個 confounder

## 2.1 GRPO 目標函數

設定:policy $\pi_\theta$ 對 prompt $x$ 產生回答 $y=(y_1,\dots,y_T)$,verifier 給二元獎勵 $r(x,y)\in\{0,1\}$。

GRPO 對每個 prompt 抽 $G$ 條 rollout,算 group-normalized advantage:

$$
A_i=\frac{r_i-\text{mean}(\{r_j\}_{j=1}^{G})}{\text{std}(\{r_j\}_{j=1}^{G})}
$$

同一個 $A_i$ 給 rollout $i$ 的所有 token,目標是 clipped surrogate:

$$
\mathcal{J}_{\text{group}}(\theta)=\frac{1}{\sum_{j=1}^{G}T_j}\sum_{i=1}^{G}\sum_{t=1}^{T_i}\min\!\big(\rho_{i,t}(\theta)A_i,\;\text{clip}(\rho_{i,t}(\theta),1-\varepsilon_l,1+\varepsilon_h)A_i\big)
$$

其中 importance ratio 為:

$$
\rho_{i,t}(\theta)=\frac{\pi_\theta(y_{i,t}\mid x,y_{i,<t})}{\pi_{\theta_\text{old}}(y_{i,t}\mid x,y_{i,<t})}
$$

$\varepsilon_l,\varepsilon_h$ 是上下不對稱的 clip 門檻(DAPO 的 clip-higher 寫法)。

## 2.2 Token entropy 與 fine-grained credit assignment

rollout $i$ 在第 $t$ 步的 policy entropy:

$$
H_{i,t}=-\sum_{v\in\mathcal{V}}\pi_\theta(v\mid x,y_{i,<t})\log\pi_\theta(v\mid x,y_{i,<t})
$$

**Fine-grained credit assignment** 的形式化:找一組 per-token 權重 $c_{i,t}$,讓有效 advantage 變成 $c_{i,t}A_i$,反映每個 token 對結果的貢獻。

難處在於 $r_i$ 本身完全沒說哪些 token 重要,所以一定要靠某種 proxy。

> 直覺: value model 是最「正統」的 proxy,但它帶回了記憶體、訓練成本和不穩定 —— 這正是當初大家拋棄 PPO 改用 GRPO 的理由。
>
> entropy 是「免費」的,問題只剩它準不準。

## 2.3 既有 global-entropy 方法

**80/20**(Wang et al., 2025a)只更新 batch 內 entropy 前 20% 的 token:

$$
c_{i,t}=\mathbb{1}\left[H_{i,t}\geq\tau_{80}\right]
$$

$\tau_{80}$ 是**整個 batch 所有 token** 的第 80 百分位 entropy。

**Entropy Adv.**(Cheng et al., 2025a)則在 advantage 上加一項經過 clip、detach 的 global entropy,放大高 entropy 位置的更新。

兩者的參考框架都是**全域**的。

## 2.4 兩個 confounder(prompt 難度與位置)

作者用 Llama-3.2-3B-Instruct 在驗證集上量化了兩個偏差。

**位置偏差**(Figure 2,1024 條 rollout)

- global entropy 在前段可比序列平均高出最多約 80%,後段則明顯低於平均。
- 原因:生成初期模型還沒決定推理方向,不確定性本來就高。
- proximal entropy 在整段生成百分位上幾乎是平的。

**難度偏差**(Table 1)

依 8 次抽樣的通過數分組:hard(0–1)、moderate(2–6)、easy(7–8)。

| 難度 | Global Entropy | Proximal Entropy |
| --- | --- | --- |
| Hard | 0.315 | 0.00987 |
| Moderate | 0.270 | 0.00987 |
| Easy | 0.221 | 0.00989 |

global entropy 從 easy 到 hard 漲了約四成;proximal entropy 幾乎不動。

**為什麼會這樣:分解成兩項**

令 $\bar H_i=\frac{1}{T_i}\sum_t H_{i,t}$ 為 rollout $i$ 的平均 entropy(可視為難度指標)。每個 token 的 entropy 可以拆成:

$$
H_{i,t}=\underbrace{\bar H_i}_{\text{sequence-level}}+\underbrace{(H_{i,t}-\bar H_i)}_{\text{token-specific}}
$$

真正代表「這個 token 有多關鍵」的是後面那項。

但 global 方法對 $H_{i,t}$ 整體排序,於是一個 token 只要「出生在高 entropy 的序列裡」就能分到不成比例的 credit。

位置偏差再疊上去:前段 token 又因為位置本身多拿一份。

> 直覺: 這就像用「絕對分數」評比不同難度考卷的學生。難卷上平平的表現,看起來比易卷上的高分還差;反過來,如果分數是「不確定度」,難卷上每一題都會被誤判為「關鍵題」。
>
> 正確做法是在**同一張考卷、同一段落裡**做相對比較。

---

# 三、方法:Proximal Entropy Policy Optimization (PEPO)

## 3.1 Proximal entropy 定義

給定 rollout $i$ 的 entropy 序列 $(H_{i,1},\dots,H_{i,T_i})$,在以 $t$ 為中心、大小為 $W$ 的窗內做 softmax:

$$
e_{i,t}=\frac{\exp(H_{i,t})}{\sum_{k\in\mathcal{W}(t)}\exp(H_{i,k})}
$$

窗的定義是**對稱、置中**的:

$$
\mathcal{W}(t)=\{k:|k-t|\leq W/2\}
$$

含義:

- 在一片低 entropy 區域裡,entropy 中等偏高的 token → $e_{i,t}$ 很大。
- 同樣的 entropy,但周圍鄰居一樣不確定 → $e_{i,t}$ 不大。

附錄 F.3 另外掃了 softmax 溫度 $\tau$(即把 $H$ 換成 $H/\tau$);正文的 Eq. 6 就是 $\tau=1$ 的情形。

> 直覺: 窗內 softmax 等於問「在這附近一百個 token 裡,你有多突出?」。
>
> 它丟掉的是**絕對水位**(難度、位置造成的整體抬升),保留的是**局部起伏**(真正的分岔點)。

**一個值得注意的尺度觀察**(我的推算,非論文所述)

窗內 entropy 起伏不大時,每個 $e_{i,t}$ 大約是 $1/W$。

$W=101$ 時 $1/W\approx0.0099$,和 Table 1 的 0.00987–0.00989 對得上。

這也代表 Table 1 的「proximal entropy 平均值不隨難度變」有相當部分是 normalization 造成的;真正有資訊的是 $e_{i,t}$ 相對 $1/W$ 的偏離。

## 3.2 Worked example:同一句話放在易題與難題裡(自行構造)

為了看清楚 shift invariance,構造兩條 5-token 序列,取 $W=3$(窗為 $t-1,t,t+1$),邊界用 reflect padding:

- 易題 A:$H=[0.1,\,0.1,\,0.5,\,0.1,\,0.1]$,第 3 個 token 是決策點。
- 難題 B:同一句話,但整條 entropy 被難度抬高 0.5,$H=[0.6,\,0.6,\,1.0,\,0.6,\,0.6]$。

**Global 80/20 會選誰?**

把兩條合起來共 10 個 token,取前 20%(2 個):B 的決策點 1.0 入選,第二名是 B 的平庸 token(0.6,四個並列)。

A 的決策點(0.5)**落選** —— 它比 B 裡最普通的 token 還低。

**Proximal entropy 算出來**

| 位置 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| A 的 $e_{i,t}$ | 0.333 | 0.286 | 0.427 | 0.286 | 0.333 |
| B 的 $e_{i,t}$ | 0.333 | 0.286 | 0.427 | 0.286 | 0.333 |
| 正規化後 $c_{i,t}$(兩者相同) | 1.000 | 0.859 | 1.282 | 0.859 | 1.000 |

A、B 完全相同 —— 0.5 的 shift 在 softmax 的分子分母一起抵消。兩條序列的決策點都拿到最高權重。

> 直覺: 也看得出 PEPO 的加權**很溫和**:最高 1.28、最低 0.86,不像 80/20 是 0/1 硬切。它是在 GRPO 的均勻 credit 上做「微調傾斜」,而不是砍掉 80% 的梯度。

## 3.3 Per-token advantage weighting

每個 token 的 $e_{i,t}$ 是在自己的窗裡算的,所以整條序列加總不等於 1。PEPO 先正規化再乘上長度:

$$
c_{i,t}=\frac{e_{i,t}}{\sum_{k=1}^{T_i}e_{i,k}}\cdot T_i
$$

這保證:

$$
\sum_{t}c_{i,t}=T_i
$$

也就是總 advantage 量級和 GRPO 一模一樣,只是在 token 之間重新分配。加權後的 advantage:

$$
\hat A_{i,t}=c_{i,t}\cdot A_i
$$

PEPO 目標就是把 GRPO 目標裡的 $A_i$ 換成 $\hat A_{i,t}$,其餘完全不變:

$$
\mathcal{J}_{\text{PEPO}}(\theta)=\frac{1}{\sum_{j=1}^{G}T_j}\sum_{i=1}^{G}\sum_{t=1}^{T_i}\min\!\big(\rho_{i,t}(\theta)\hat A_{i,t},\;\text{clip}(\rho_{i,t}(\theta),1-\varepsilon_l,1+\varepsilon_h)\hat A_{i,t}\big)
$$

## 3.4 只加權正向 rollout

實作上,proximal-entropy 加權**只用在 reward 為正的 rollout**;失敗的 rollout 維持均勻 advantage。

理由:

- 與 GTPO 只對成功回答做 entropy 加權、以及正負樣本不對稱加權的既有做法一致。
- 若對失敗 rollout 也加權,高 entropy 位置的**負向**更新會被放大,可能壓抑探索。

> 直覺: 失敗軌跡裡的高 entropy token,往往正是模型「還在猶豫、正在探索」的地方。重罰那裡等於教模型「不要猶豫」,會讓 entropy collapse 更快。

這個選擇的貢獻在 [[#6.4 Weighting design ablation(附錄 F.2)|§六.4]] 有拆解:+0.48 pp。

## 3.5 Proposition 1:兩種不變性

**Proposition 1.** proximal entropy $e_{i,t}$ 滿足:

1. **對常數平移不變**

   若整條序列的 entropy 都加上一個序列相依常數 $\delta_i$,$e_{i,t}$ 不變。→ 對 prompt 難度不變。

2. **對平滑單調趨勢近似不變**

   若 entropy 帶有平滑、單調的位置趨勢,在 $W$ 夠小時 $e_{i,t}$ 近似不受趨勢影響。→ 對位置偏差穩健。

**(i) 的證明**:令每個 entropy 都平移 $\delta_i$:

$$
\tilde H_{i,t}=H_{i,t}+\delta_i
$$

窗內所有 token 都屬於同一條 rollout,共享同一個 $\delta_i$,所以它在分子分母同時出現並約掉:

$$
\tilde e_{i,t}=\frac{\exp(\delta_i)\exp(H_{i,t})}{\exp(\delta_i)\sum_{k\in\mathcal{W}(t)}\exp(H_{i,k})}=e_{i,t}
$$

**(ii) 的證明骨架**

先把 entropy 拆成共享的位置趨勢加上 token 殘差:

$$
H_{i,t}=f(t)+r_{i,t}
$$

在窗內對 $f$ 做一階 Taylor 展開($|k-t|\le W/2$,且 $f$ 在整條長度 $T_i$ 上變化):

$$
f(k)=f(t)+f'(t)(k-t)+\mathcal{O}\!\left(\frac{W^2}{T_i^2}\right)
$$

代回定義,$f(t)$ 用 (i) 的平移不變性約掉,剩下:

$$
e_{i,t}\approx\frac{\exp(r_{i,t})}{\sum_{k\in\mathcal{W}(t)}\exp\!\big(f'(t)(k-t)+r_{i,k}\big)}
$$

當 $|f'(t)|\cdot W/2\ll1$ 時,把指數一階展開,分母的線性修正項是 $(k-t)$ 的加權和。

**關鍵在對稱窗**:偏移量 $(k-t)$ 從 $-W/2$ 對稱分佈到 $+W/2$,這項只有 $\mathcal{O}(f'(t)\cdot W)$ 量級;分子在 $k=t$ 時修正項恰好為 0。最後得到:

$$
e_{i,t}\approx\frac{\exp(r_{i,t})}{\sum_{k\in\mathcal{W}(t)}\exp(r_{i,k})}
$$

只剩殘差,與趨勢 $f$ 無關。

**條件有多寬鬆?**(論文 Remark)

- 從 Figure 2,entropy 在整條序列上約從 0.314 降到 0.185,所以 $|f'|\approx0.13/T_i$。
- 取 $T_i=2000$、$W=101$:$|f'|\cdot W/2\approx0.004$,遠在小梯度區間內。

> 直覺: 位置趨勢在一個 101-token 的窗裡幾乎是一條斜直線。置中的窗讓左邊「偏高」和右邊「偏低」互相抵消。
>
> 如果像 ARES 那樣用**只往前看**的窗,窗內全部都在 $t$ 的同一側,斜率就抵消不掉,會殘留趨勢偏差。

## 3.6 實作細節

**邊界處理:reflect padding**(附錄 C.2)

- 當 $t<W/2$ 或 $t>T_i-W/2$ 時,窗會超出序列,用 reflect padding 把鄰近 entropy 鏡射補上。
- 不用 zero padding,因為補 0 會在 softmax 分母塞進人為的低 entropy,扭曲邊界的相對權重。
- 受邊界影響的 token 約佔 $W/T_i\approx5\%$。

**開銷**

- token entropy 由推論引擎(vLLM)預先算好,滑動窗運算完全向量化。
- 實測 wall-clock 幾乎不變,見 [[#6.8 Runtime(附錄 D)|§六.8]]。

## 3.7 與最接近的工作 ARES 的差異

ARES(Chen et al., 2026)在多模態推理中用窗平均 entropy 塑形 advantage。PEPO 的三點不同:

1. **窗與比較方式**

   ARES 用往前看的窗做算術平均,再和 batch-global 門檻比;PEPO 用置中窗、softmax 相對加權,對絕對尺度不變。

2. **對稱窗是理論必要條件**

   Proposition 1(ii) 的線性趨勢抵消依賴偏移量對稱分佈,前向窗會殘留偏差。

3. **可移植性**

   PEPO 證明局部框架可直接替換進其他演算法,並在 single-stream 設定下成立。

## 3.8 整體流程

```mermaid
flowchart LR
    R["G 條 rollout<br/>(vLLM 生成)"] --> H["每個 token 的 entropy H_i,t<br/>(推論時已算好)"]
    R --> V["Verifier 給 r_i"]
    V --> A["Group advantage A_i"]
    H --> P["Reflect padding<br/>+ 置中滑窗 W=101"]
    P --> E["窗內 softmax → e_i,t"]
    E --> C["正規化 c_i,t = e/Σe · T_i"]
    A --> M{"r_i > 0 ?"}
    C --> M
    M -- 是 --> W1["Â_i,t = c_i,t · A_i"]
    M -- 否 --> W2["Â_i,t = A_i(均勻)"]
    W1 --> J["GRPO clipped objective"]
    W2 --> J
```

---

# 四、實驗設定

**模型**

三個 base model,橫跨兩個家族:

- Qwen3-1.7B
- Qwen3-4B
- Llama-3.2-3B-Instruct

**訓練(主實驗,附錄 Table 7)**

框架為 ROLL,資料為 DeepMath-103K。所有方法都實作在 GRPO 之上,設定相同:

- 每 prompt rollout 數 $G=8$
- learning rate $1\times10^{-6}$,AdamW
- clip:$\varepsilon_l=0.2$、$\varepsilon_h=0.28$
- 500 training steps
- 取樣 temperature 0.6、top-p 0.6
- 最大回答長度 4096 tokens
- PEPO 窗大小 $W=101$(所有實驗統一)

訓練中平均回答長度約 2000–3000 tokens,所以窗大約涵蓋每條序列的 3–5%。

**訓練(single-stream,附錄 Table 8)**

框架為 VeRL,資料為 DAPO-Math-17K,每 prompt 只有 1 條 rollout,其餘超參數同上。

**Baselines**

1. GRPO:均勻 token 權重。
2. 80/20:只更新 global entropy 前 20% 的 token。
3. Entropy Adv.:advantage 加上一項 global entropy。

**評估**

benchmark 為 MATH500、AMC、AIME 2024、AIME 2025:

- MATH500 報 avg@1,其餘三個報 avg@16。
- 每個設定獨立跑 3 次,報 mean ± sample SD。

**算力**:全部實驗在 2 張 NVIDIA H200 上完成,rollout 用 vLLM。

---

# 五、主要結果

## 5.1 數學推理主結果(Table 2)

| Model | Method | AIME2024 | AIME2025 | AMC | MATH500 | Mean |
| --- | --- | --- | --- | --- | --- | --- |
| Qwen3-1.7B | Base | 14.02 ± 0.82 | 17.58 ± 0.74 | 45.21 ± 0.65 | 75.53 ± 0.48 | 38.09 ± 0.42 |
| | GRPO | 16.58 ± 0.44 | 18.65 ± 0.62 | 50.28 ± 0.99 | 80.27 ± 1.01 | 41.45 ± 0.50 |
| | Entropy Adv. | 21.44 ± 1.81 | 19.48 ± 1.72 | 52.52 ± 1.06 | 81.40 ± 1.44 | 43.71 ± 0.52 |
| | 80/20 | 20.97 ± 1.48 | 20.83 ± 0.75 | 52.13 ± 0.44 | 80.73 ± 1.50 | 43.67 ± 0.30 |
| | **PEPO** | **21.74 ± 1.06** | **22.43 ± 0.67** | **55.26 ± 1.11** | **82.67 ± 0.31** | **45.53 ± 0.46** |
| Qwen3-4B | Base | 25.62 ± 0.95 | 20.14 ± 0.81 | 55.39 ± 0.72 | 79.80 ± 0.54 | 45.24 ± 0.51 |
| | GRPO | 32.75 ± 0.54 | 23.54 ± 0.76 | 59.96 ± 0.68 | 84.33 ± 1.22 | 50.15 ± 0.43 |
| | Entropy Adv. | 35.88 ± 1.54 | 26.21 ± 1.22 | 67.83 ± 0.57 | 89.73 ± 0.23 | 54.91 ± 0.23 |
| | 80/20 | 35.35 ± 2.47 | 30.62 ± 0.21 | 67.25 ± 1.53 | 89.73 ± 1.15 | 55.74 ± 0.86 |
| | **PEPO** | **39.24 ± 1.27** | **31.81 ± 0.13** | **69.58 ± 0.59** | **91.40 ± 1.83** | **58.01 ± 0.14** |
| Llama-3.2-3B-Instruct | Base | 5.69 ± 0.45 | 0.62 ± 0.18 | 21.49 ± 0.52 | 45.93 ± 0.61 | 18.43 ± 0.28 |
| | GRPO | 7.22 ± 0.84 | 0.90 ± 0.52 | 21.43 ± 0.57 | 47.67 ± 1.33 | 19.31 ± 0.20 |
| | Entropy Adv. | 8.26 ± 0.84 | 0.56 ± 0.24 | 23.64 ± 0.74 | 47.60 ± 0.60 | 20.02 ± 0.44 |
| | 80/20 | 8.60 ± 0.61 | 0.49 ± 0.12 | 22.57 ± 0.91 | 47.67 ± 0.50 | 19.83 ± 0.03 |
| | **PEPO** | **9.10 ± 0.52** | **1.46 ± 0.55** | **24.12 ± 0.36** | **49.33 ± 0.12** | **21.00 ± 0.15** |

**發現**

1. **Qwen3-4B 增幅最大**

   相對 GRPO:AIME 2024 +6.49 pp、AMC +9.62 pp。相對 80/20,mean 再高 2.27 pp。

2. **Qwen3-1.7B 一樣全面領先**

   相對 GRPO:AIME 2024 +5.16 pp、AMC +4.98 pp。相對最強 baseline Entropy Adv.,mean 高 1.82 pp。

3. **Llama 上 global 方法會「倒退」,PEPO 不會**

   AIME 2025 上 80/20 比 GRPO 低 0.41 pp、Entropy Adv. 低 0.34 pp;PEPO 在所有 benchmark 都高於 GRPO。

   不過 Llama 的 AIME 2025 絕對值都在 0.5–1.5% 之間,差異的實際意義有限。

4. **PEPO 在 Qwen3-4B 的 mean 變異最小**(SD 0.14)

   比 80/20(0.86)穩定得多,符合「溫和加權」不會像硬切那樣放大雜訊的直覺。

## 5.2 Proximal entropy 是通用配方:直接塞進 80/20(Table 3)

為了把「局部參考框架」的貢獻和 PEPO 其他設計分開,作者只改 80/20 的一件事:**改用 proximal entropy 選 batch 內前 20% 的 token**,其餘不動。

| Model | Method | AIME2024 | AIME2025 | AMC | MATH500 | Mean |
| --- | --- | --- | --- | --- | --- | --- |
| Qwen3-1.7B | 80/20 | 20.97 ± 1.48 | 20.83 ± 0.75 | 52.13 ± 0.44 | 80.73 ± 1.50 | 43.67 ± 0.30 |
| | 80/20 + Proximal Entropy | 22.01 ± 0.87 | 20.69 ± 0.24 | 53.36 ± 0.78 | 82.27 ± 0.31 | 44.58 ± 0.43 |
| | PEPO | 21.74 ± 1.06 | 22.43 ± 0.67 | 55.26 ± 1.11 | 82.67 ± 0.31 | 45.53 ± 0.46 |
| Qwen3-4B | 80/20 | 35.35 ± 2.47 | 30.62 ± 0.21 | 67.25 ± 1.53 | 89.73 ± 1.15 | 55.74 ± 0.86 |
| | 80/20 + Proximal Entropy | 36.18 ± 2.61 | 31.60 ± 0.48 | 69.38 ± 1.41 | 90.33 ± 0.31 | 56.87 ± 0.56 |
| | PEPO | 39.24 ± 1.27 | 31.81 ± 0.13 | 69.58 ± 0.59 | 91.40 ± 1.83 | 58.01 ± 0.14 |

**解讀**

- 光換參考框架,mean 就提升約 1 pp(1.7B:+0.91;4B:+1.13)。
- PEPO 再把 0/1 硬選改成連續加權,兩個模型都拿到最好的 mean。
- 唯一的小例外:1.7B 的 AIME 2025 上,80/20 + Proximal 比原版低 0.14 pp,在 SD 範圍內。

> 直覺: 這組實驗是本文最有說服力的一張表 —— 它把「是 PEPO 整套設計有效」和「是局部框架這個想法有效」分開了。

## 5.3 Single-stream RL:global entropy 失靈的場景(Table 4)

把 proximal entropy 套到 SPO(Single-stream Policy Optimization,每個 prompt 只抽 1 條 rollout),稱為 **PESPO**。

$W=101$ 與所有超參數沿用主實驗,沒有任何調參。模型為 Qwen3-4B。

| Method | AIME2024 | AIME2025 | AMC | MATH500 | Mean |
| --- | --- | --- | --- | --- | --- |
| SPO | 35.70 ± 1.97 | 31.39 ± 0.44 | 70.81 ± 1.28 | 90.60 ± 0.53 | 57.13 ± 0.42 |
| S-Entropy Adv. | 38.89 ± 1.26 | 21.80 ± 0.67 | 68.42 ± 0.43 | 89.47 ± 0.31 | 54.65 ± 0.58 |
| S-80/20 | 35.28 ± 1.15 | 27.64 ± 1.05 | 70.06 ± 0.93 | **91.00 ± 0.40** | 55.99 ± 0.43 |
| **PESPO** | **41.74 ± 0.52** | **31.60 ± 0.79** | **71.71 ± 1.06** | 90.67 ± 0.31 | **58.93 ± 0.48** |

**解讀**

1. **兩個 global 方法都掉到 SPO 以下**

   mean:S-Entropy Adv. 54.65%、S-80/20 55.99%,SPO 是 57.13%。

2. **AIME 2025 崩得最明顯**

   S-Entropy Adv. 只有 21.80%,比 SPO 低近 10 pp。

3. **PESPO 拿下最高 mean(58.93%)**

   AIME 2024 比 SPO 高 6.04 pp,AIME 2025 也略高於 SPO(31.60 vs 31.39);只有 MATH500 略輸 S-80/20(90.67 vs 91.00)。

**為什麼 single-stream 特別傷 global entropy?**

每個 prompt 只有一條 rollout,同樣的 batch 大小就裝了**更多不同的 prompt**。prompt 越多樣,難度落差越大,[[#2.4 兩個 confounder(prompt 難度與位置)|§二.4]] 的難度偏差就被放大。

proximal entropy 只在單條序列內比較,根本不看其他 prompt,所以不受影響。

---

# 六、分析與消融

## 6.1 Token intervention:因果檢驗(Table 5)

**設計**

想測的是「哪個指標選出的 token 真的比較關鍵」。做法:

1. 用 Qwen3-4B Base 生成 AIME 2024 回答。
2. 分別用 global entropy 和 proximal entropy 對 token 位置排序。
3. 依預算把排名最高的 Base token 換成**固定 GRPO checkpoint** 的取樣,然後自迴歸繼續生成。
4. Base、替換用 checkpoint、評估集、預算全部固定,只有排序指標不同。

| 替換預算 | Global entropy | Proximal entropy |
| --- | --- | --- |
| 0% | 25.62 | 25.62 |
| 5% | 27.34 | 31.62 |
| 10% | 29.91 | 33.33 |
| 15% | 30.76 | 33.33 |
| 20% | 32.47 | 33.33 |
| 30% | 33.33 | 33.33 |

**解讀**

- 5% 預算時 proximal 31.62% vs global 27.34%,差 4.28 pp。
- proximal 在 **10%** 就追平 GRPO checkpoint 的 33.33%;global 要到 **30%** 才追平。

> 直覺: 如果「RL 學到的東西」集中在少數關鍵 token,那麼只要把那幾個 token 換成 RL 模型的選擇,就能拿回大部分提升。
>
> 誰能用更少的替換拿回提升,誰就更準地指出了關鍵 token。proximal entropy 只要 global 的三分之一預算。

## 6.2 Window size(Table 6,Qwen3-4B)

| $W$ | AIME2024 | AIME2025 | AMC | MATH500 |
| --- | --- | --- | --- | --- |
| 51 | 36.25 ± 1.50 | 30.62 ± 1.30 | 68.39 ± 0.59 | 90.67 ± 0.42 |
| 101 | **39.24 ± 1.27** | **31.81 ± 0.13** | **69.58 ± 0.59** | 91.40 ± 1.83 |
| 151 | 36.81 ± 0.24 | 28.27 ± 1.26 | 69.35 ± 0.49 | **92.27 ± 0.46** |

- 作者結論:對 $W$ 不敏感,$W=101$ 最好,作為預設。
- 和 Proposition 1 一致:只要窗相對序列夠小,位置趨勢就近似抵消。
- 但細看並非全面穩定:$W=151$ 在 AIME 2025 掉到 28.27(比 $W=101$ 低 3.5 pp),卻在 MATH500 最高。

> 直覺: 窗太小,「鄰居」太少,softmax 容易被隔壁一兩個 token 左右;窗太大,線性趨勢假設開始失效,也會把不同推理段落混在一起比。101 大約是一兩個推理步驟的長度。

## 6.3 Qualitative:誰被點亮(Figure 3)

題目為 $129^{34}+96^{38}\bmod 11$,Qwen3-4B 的一條 rollout,每個 token 依「相對該指標平均值」上色。

**1. Proximal entropy 能做到子片語層級的區分**

- 「We'll calculate」:global 三個 token 幾乎一樣亮;proximal 讓 *We* 和 *calculate* 明顯高於 *'ll*,其中 *calculate*(決定採取哪個動作)最高。
- 「property of periodicity」:global 三個內容詞都偏亮;proximal 集中在 *periodicity*(點名所用數學原理的名詞)。

**2. Proximal entropy 不會忽略推導本身**

- 「$8^2=64=11\cdot5+9$」、「$81=11\cdot7+4$」這類執行計算的 token,絕對 entropy 近乎 0(每個數字由公式結構決定)。
- global entropy 把它們整個洗掉;proximal entropy 仍給它們明顯非零的權重。

> 直覺: global 指標下,推導步驟永遠拿不到 credit,模型學不到「把計算做對」。局部框架讓每一段都有自己的相對高點,關鍵決策被強調,但執行步驟也沒被丟掉。

## 6.4 Weighting design ablation(附錄 F.2)

在 Qwen3-4B 上一次只改一個元件,拆解 mean accuracy 的來源:

| 設定 | Mean | 增益 (pp) |
| --- | --- | --- |
| Global entropy、binary selection(80/20) | 55.74 | — |
| Proximal entropy、binary selection | 56.87 | +1.14 |
| Proximal entropy、continuous weighting、所有 rollout | 57.53 | +0.66 |
| Proximal entropy、continuous weighting、只加權正向 rollout(PEPO) | 58.01 | +0.48 |

- **局部化**貢獻最多(+1.14),其次是**連續加權**(+0.66),**只加權正向**再加 +0.48。
- 就算對所有 rollout 加權,mean 仍比 GRPO 高 7.38 pp(57.53 vs 50.15)。
- 「所有 rollout」這列沒有 run-level 不確定度,它與 PEPO 的比較只能算描述性的。

## 6.5 Softmax 溫度(附錄 F.3,Llama-3.2-3B-Instruct)

| $\tau$ | AIME24 | AIME25 | AMC | MATH500 | Mean |
| --- | --- | --- | --- | --- | --- |
| 0.5 | 8.75 | 1.25 | 23.72 | **49.40** | 20.78 |
| 1.0 | **9.10** | **1.46** | **24.12** | 49.33 | **21.00** |
| 2.0 | 8.54 | **1.46** | 23.72 | 49.00 | 20.68 |

mean 只在 20.68–21.00 間變動,預設 $\tau=1$ 最好。此掃描只有點估計,沒有多 seed。

## 6.6 去偏來自「窗」而不是 softmax(附錄 E)

作者在 $W\in\{31,51,101\}$ 下比較兩種窗內統計量相對序列平均的偏離(992 條 rollout,Llama-3.2-3B-Instruct):

- proximal entropy(窗內 softmax)
- 單純的窗內平均 entropy(不做 softmax)

**兩者在三種窗大小下都是平的**,global entropy 則明顯隨生成遞減。

這帶出兩個結論:

1. 位置不變性對 $W$ 的選擇穩健。
2. **去除位置偏差的是「局部窗」本身**,softmax 的作用是另一件事:把一窗 entropy 轉成連續、正規化、強調相對高點的權重。

> 直覺: 兩個設計是可拆開的 —— 「在哪裡比」(窗)負責去偏,「怎麼比」(softmax)負責把差異轉成權重。換掉 softmax 不會讓偏差回來,但會改變權重的形狀。

## 6.7 Held-out 程式生成:LiveCodeBench(附錄 F.1)

用 Qwen3-4B 的 GRPO / 80/20 / PEPO checkpoint 評估 LiveCodeBench `release_v6/code_generation_lite`,共 1,055 題。

設定:官方評估程式、temperature 0.2、top-p 0.95、最多 4,096 tokens、開 thinking mode、bfloat16。

LiveCodeBench 沒有出現在 RL 訓練中,但 ROLL 的訓練混合資料裡有 KodCode 的可驗證程式題。

| Method | 答對 | Pass@1 | 相對 GRPO |
| --- | --- | --- | --- |
| GRPO | 335 / 1,055 | 31.75% | — |
| 80/20 | 433 / 1,055 | 41.04% | +9.29 pp |
| PEPO | 489 / 1,055 | 46.35% | +14.60 pp |

依難度與平台細分:

| 子集 | 題數 | GRPO | 80/20 | PEPO | PEPO − GRPO |
| --- | --- | --- | --- | --- | --- |
| Easy | 322 | 76.09% | 84.78% | 90.99% | +14.91 pp |
| Medium | 383 | 22.72% | 37.60% | 43.86% | +21.15 pp |
| Hard | 350 | 0.86% | 4.57% | 8.00% | +7.14 pp |
| AtCoder | 602 | 31.23% | 38.87% | 42.86% | +11.63 pp |
| LeetCode | 444 | 32.66% | 43.92% | 50.68% | +18.02 pp |
| Codeforces | 9 | 22.22% | 44.44% | 66.67% | +44.44 pp |

- PEPO 比 80/20 再高 5.31 pp,三個難度與所有平台都優於 GRPO。
- Codeforces 只有 9 題,作者自己也提醒要謹慎看待。

## 6.8 Runtime(附錄 D)

2×H200、ROLL、500 steps、$G=8$、最大長度 4096 下的總訓練時間:

| Method | Qwen3-1.7B | Qwen3-4B |
| --- | --- | --- |
| GRPO | 1d 7h 32m | 1d 19h 25m |
| 80/20 | 1d 7h 28m | 1d 20h 14m |
| Entropy Adv. | 1d 8h 28m | 1d 21h 3m |
| PEPO | 1d 7h 54m | 1d 19h 45m |

PEPO 比 GRPO 多約 20 分鐘(1.7B +22 分、4B +20 分),落在 seed 與排程差異的範圍內。

---

# 七、限制 (Limitations)

論文沒有獨立的 Limitations 章節,只在 Conclusion 有一段「Limitations and future work」。以下整合該段、附錄與我讀表時看到的問題。

1. **主實驗只有數學推理**

   四個 benchmark 全是數學。作者承認要推廣到 code、agentic tool use、多輪對話還需要更廣的評估(Conclusion)。

2. **程式評估範圍很窄**

   只有一個 LiveCodeBench split、只有 Qwen3-4B;Codeforces 子集只有 9 題(附錄 F.1)。

   另外附錄 F.1 說 ROLL 訓練混合資料含 KodCode 程式題,但正文 §5.1 只寫 DeepMath-103K,兩處描述不一致。

3. **沒有和 value-based 方法比**

   沒比 PPO 這種更強但更貴的 credit assignment;作者提出兩者可能互補(Conclusion)。

4. **規模偏小**

   模型最大 4B、只訓 500 steps、回答上限 4096 tokens、2 張 H200(附錄 C)。在長 CoT(數萬 token)與更大模型上,窗大小與效果是否同樣成立未驗證。

5. **Single-stream 只測了一個模型,且換了整套環境**

   PESPO 只在 Qwen3-4B 上做,框架(VeRL)與資料(DAPO-Math-17K)也和主實驗不同(附錄 Table 8)。

6. **部分消融缺乏不確定度**

   F.2 的「所有 rollout 連續加權」與 F.3 的溫度掃描都只有點估計,沒有多 seed(附錄 F.2、F.3)。

7. **只加權正向 rollout 是經驗選擇**

   理由是「放大負向更新可能抑制探索」,但沒有直接量測 entropy 動態或探索程度來驗證(論文 §4)。

8. **Proposition 1(ii) 是近似、非界限**

   需要位置趨勢平滑、單調、在 rollout 間共享,並依賴兩次一階展開;沒有給出誤差上界(附錄 B.2)。

   附錄 E 也顯示去偏來自窗本身,所以理論支持的是「局部化」,不直接支持 softmax 加權這個選擇。

9. **Table 1 的「proximal entropy 不隨難度變」部分是構造使然**(我的觀察)

   窗內 softmax 的值天然落在 $1/W\approx0.0099$ 附近,平均值不變幾乎是 normalization 保證的。

   更有力的證據是 Table 3 的 drop-in 實驗與 Table 5 的 intervention。

10. **窗大小並非處處穩健**

    $W=151$ 在 AIME 2025 比 $W=101$ 低 3.5 pp,但在 MATH500 反而最高(Table 6)。

11. **文中的小錯置**

    - 附錄 B Remark 說 Fig 4 顯示 $W\in\{31,51,101\}$ 下「效能」穩定,但 Fig 4 是偏差圖;效能消融其實是 Table 6 的 $W\in\{51,101,151\}$。
    - 附錄 E 把動機章節寫成「Section 2.2」,實為 §3.2。
    - 正文一處把 Figure 2 的「80%」寫成「80 points」。

---

# 八、重點摘要 (Takeaways)

- **問題**:GRPO 對整條 rollout 發同一份 advantage;用 entropy 補救的方法又在全域框架下比較,被 prompt 難度與生成位置汙染。

- **核心想法**:token 的重要性要跟**鄰居**比 —— 置中滑窗內的 softmax(proximal entropy)。

- **理論**:對序列層級的平移嚴格不變(難度);在對稱窗、緩變趨勢下對位置趨勢近似不變。

- **PEPO**:把 $c_{i,t}=\frac{e_{i,t}}{\sum_k e_{i,k}}T_i$ 乘到正向 rollout 的 advantage 上,總量不變、只重新分配;其他和 GRPO 完全一樣。

- **成效**:三個模型 × 四個數學 benchmark 全面優於 GRPO、80/20、Entropy Adv.;Qwen3-4B mean 58.01 vs GRPO 50.15。

- **通用性**:塞進 80/20 就提升約 1 pp;在 single-stream RL 中 global 方法掉到 baseline 以下,PESPO 仍提升到 58.93。

- **證據最強的兩張表**:Table 3(只換參考框架)與 Table 5(10% 替換就追平 GRPO,global 要 30%)。

- **成本**:幾乎為零,訓練時間只多約 20 分鐘(一天半的訓練中)。

---

# 九、這篇研究可能的啟發 (Inspirations)

## 設計面

- **「全域 vs 局部參考框架」是一個可以到處套用的檢查問題**

  任何用 batch 統計量排序或設門檻的方法(advantage normalization、資料篩選、loss reweighting、KV cache eviction)都可以問:這個統計量有沒有被「序列層級的水位」汙染?

- **把「在哪比」和「怎麼比」拆開**

  附錄 E 顯示去偏來自窗,softmax 只是轉權重的方式。設計新的 credit 訊號時,可以把「去混淆」和「權重形狀」分開調。

- **溫和重分配比硬篩選穩**

  總量守恆的連續加權($\sum_t c_{i,t}=T_i$)讓訓練更穩(Qwen3-4B SD 0.14 vs 80/20 的 0.86),而且不會像 80/20 一樣丟掉 80% 的梯度。

- **對稱窗的理由值得記住**

  因果、往前看的窗在序列有趨勢時會殘留偏差;只要訊號是事後可得(訓練時整條 rollout 都在),就應該用置中窗。

## 評估面

- **Token intervention 是驗證「重要性指標」的好方法**

  固定 base 與替換來源、只換排序指標,看「用多少預算能追回 RL 的提升」。這可以拿來比較任何 credit signal(attention、PRM、gradient attribution)。

- **讀表時要分清「構造保證」和「實證」**

  像 Table 1 這種 normalization 天然會給出常數的統計量,說服力不如 drop-in 與 intervention 實驗。

## 開放問題

- **Agent 多輪軌跡上的 credit assignment**

  工具呼叫、觀察結果、思考段落的 entropy 尺度差很多;以「回合」或「段落」為窗的 proximal entropy 也許比固定 token 窗更合適。

  可與 [[ReAct]] 式軌跡、[[MoMHa - Multi-Objective Harness Optimization]] 的 harness 設計一起思考。

- **長 CoT 的窗大小**

  回答長度從 2–3k 拉到 30k 時,$W$ 應該固定、還是隨長度縮放?趨勢斜率 $|f'|$ 會變小,但推理段落也變長。

- **負向 rollout 該怎麼處理**

  目前是「不加權」。能否用「低 proximal entropy 的錯誤 token」(模型很有把握卻錯了)來做更精準的懲罰?

- **與 value model 結合**

  作者自己提的方向:proximal entropy 作為 critic 的先驗或輔助訊號,在 PPO 中是否互補。

- **Token 層級的 curriculum 與探索**

  作者在 Conclusion 提到可用局部框架引導探索策略或設計 token 層級的 curriculum。

## 相關筆記

- 推理模型後訓練的資料面:[[Sky-T1_tech_report]]
- 方法脈絡(待建):[[GRPO]]、[[PPO]]、[[DAPO]]、[[80-20 High-Entropy Minority Tokens]]、[[SPO - Single-stream Policy Optimization]]
