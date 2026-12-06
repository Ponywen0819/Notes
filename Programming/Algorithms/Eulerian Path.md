#note

# Eulerian Path(歐拉路徑)

在圖上找一條**每條邊恰好走一次**的路徑,就是「一筆畫」問題。起點 = 終點時叫 **Eulerian circuit(歐拉迴路)**。可以在 $O(V+E)$ 判斷存不存在並構造出來,演算法是 **Hierholzer**。

> 直覺:**Euler 看的是邊**(每條邊一次,點可以重複走);Hamiltonian Path 看的是點(每個點一次),後者是 NP-complete。兩個名字很像,難度天差地遠。

起源是 1736 年 Euler 的**柯尼斯堡七橋問題**:七座橋能不能每座恰走一次?答案是不行,因為四塊陸地的度數全是奇數。

# 存在條件

先忽略度數為 0 的孤立點,**所有有邊的點必須連通**(有向圖要求「弱連通」就夠),再加上度數條件:

| | 歐拉迴路 | 歐拉路徑(非迴路) |
| --- | --- | --- |
| **無向圖** | 每個點度數都是**偶數** | **恰好 2 個**奇度數點(一個當起點、一個當終點) |
| **有向圖** | 每個點 `in == out` | **恰好一個**點 `out - in = 1`(起點),**恰好一個**點 `in - out = 1`(終點),其餘 `in == out` |

- **為什麼是偶數 / 平衡**:路徑每「經過」一個中間點,就是進一條、出一條,消耗 2 條邊(無向)或各 1 條入邊與出邊(有向)。只有起點與終點可以不平衡。
- 無向圖奇度數點的個數一定是偶數(握手引理),所以只可能是 0 或 2 個,不會出現 1 個或 3 個。
- 度數條件只是**必要**,不是充分:兩個分開的環每點度數都是偶數,但一筆畫不完。**連通性要另外檢查**。

# Hierholzer 演算法

## 想法

1. 從起點出發,**一直走沒用過的邊**,直到卡住(沒邊可走)。
2. 滿足度數條件時,**第一個卡住的點只可能是終點**(迴路的話是起點本身)。
3. 卡住後**回溯**。回溯途中遇到還有沒用過的邊的點,就從那裡再繞出去一圈,這圈一定會繞回同一個點(剩下的邊度數仍然平衡),把這圈**嵌進**原本的路徑。
4. 用 **DFS 後序**(點「卡住 / 退出」時才加入答案),最後**反轉**,就是歐拉路徑。

> 為什麼後序 + 反轉?卡住的點是「路徑目前能確定的最後一段」,它一定排在答案的最後面,所以先放進去、最後整個倒過來。繞出去的小圈在回溯時才被放進去,位置正好落在它嵌入的那個點後面。

## 手算一遍(有向圖)

邊:`0→1`、`1→3`、`1→2`、`2→1`。`out-in`:0 是 +1 → **起點 0**;3 是 −1 → 終點;其餘平衡。

`adj[1] = [3, 2]`(故意讓它先走往終點的死路)。

| 步驟 | 動作 | stack | path(後序) |
| --- | --- | --- | --- |
| 1 | 0 走 `0→1` | `0 1` | |
| 2 | 1 走 `1→3` | `0 1 3` | |
| 3 | 3 沒邊了,退出 | `0 1` | `3` |
| 4 | 1 還有 `1→2`,走 | `0 1 2` | `3` |
| 5 | 2 走 `2→1` | `0 1 2 1` | `3` |
| 6 | 1 沒邊了,退出 | `0 1 2` | `3 1` |
| 7 | 2、1、0 依序退出 | | `3 1 2 1 0` |

反轉:**`0 1 2 1 3`**。第 4~6 步那一圈 `1→2→1` 被嵌在 `0→1` 與 `1→3` 之間,這就是 splice。

## 程式碼:有向圖

```cpp
#include <bits/stdc++.h>
using namespace std;

// 回傳點序列(長度 E+1);不存在回傳空
vector<int> eulerDirected(int n, const vector<pair<int,int>>& edges) {
    vector<vector<int>> adj(n);
    vector<int> diff(n);                       // out - in
    for (auto [u, v] : edges) { adj[u].push_back(v); diff[u]++; diff[v]--; }

    int start = -1, plus = 0, minus = 0;
    for (int i = 0; i < n; i++) {
        if (diff[i] == 1) { plus++; start = i; }
        else if (diff[i] == -1) minus++;
        else if (diff[i] != 0) return {};
    }
    if (!((plus == 0 && minus == 0) || (plus == 1 && minus == 1))) return {};
    if (start == -1)                           // 迴路:任選一個有邊的點
        for (int i = 0; i < n; i++) if (!adj[i].empty()) { start = i; break; }
    if (start == -1) return {};                // 沒有邊

    vector<int> ptr(n), path, st{start};       // ptr[u]:u 下一條要試的邊
    while (!st.empty()) {
        int u = st.back();
        if (ptr[u] < (int)adj[u].size()) st.push_back(adj[u][ptr[u]++]);
        else { path.push_back(u); st.pop_back(); }   // 卡住 → 後序
    }
    reverse(path.begin(), path.end());
    if (path.size() != edges.size() + 1) return {};  // 邊沒用完 → 不連通
    return path;
}
```

- **`ptr[u]` 是 current-arc 優化**:每條邊只會被取一次,整體 $O(V+E)$,不會因為重複掃 `adj[u]` 退化。
- **連通性不用另外跑 BFS**:走完後 `path.size() != E+1` 就代表有邊沒被走到。

## 程式碼:無向圖

無向邊在 `adj[u]`、`adj[v]` 各存一份,所以要用**邊編號**標記「這條邊走過了」,不然會從另一頭又走回來。

```cpp
vector<int> eulerUndirected(int n, const vector<pair<int,int>>& edges) {
    int m = edges.size();
    vector<vector<pair<int,int>>> adj(n);      // (鄰居, 邊編號)
    vector<int> deg(n);
    for (int i = 0; i < m; i++) {
        auto [u, v] = edges[i];
        adj[u].push_back({v, i});
        adj[v].push_back({u, i});
        deg[u]++; deg[v]++;                    // 自環會加 2,剛好
    }
    int start = -1, odd = 0;
    for (int i = 0; i < n; i++) if (deg[i] & 1) { odd++; if (start == -1) start = i; }
    if (odd != 0 && odd != 2) return {};
    if (start == -1)
        for (int i = 0; i < n; i++) if (deg[i]) { start = i; break; }
    if (start == -1) return {};

    vector<char> used(m);
    vector<int> ptr(n), path, st{start};
    while (!st.empty()) {
        int u = st.back();
        while (ptr[u] < (int)adj[u].size() && used[adj[u][ptr[u]].second]) ptr[u]++;
        if (ptr[u] == (int)adj[u].size()) { path.push_back(u); st.pop_back(); }
        else {
            auto [v, id] = adj[u][ptr[u]++];
            used[id] = 1;
            st.push_back(v);
        }
    }
    reverse(path.begin(), path.end());
    if ((int)path.size() != m + 1) return {};
    return path;
}
```

> 兩份程式碼都用**亂數小圖(含自環、重邊、不連通)對暴力枚舉所有邊排列**驗證過:存在性判斷一致,且回傳的路徑確實每條邊恰用一次。

# 例題:LeetCode 332. Reconstruct Itinerary

給一堆機票 `[from, to]`,從 `JFK` 出發**用完所有機票**,回傳**字典序最小**的行程。直接就是**有向圖歐拉路徑 + 字典序最小**(題目保證答案存在)。

做法:每個機場的鄰居放進 **min-heap**,DFS 時永遠先拿字典序最小的出邊,後序加入答案,最後反轉。

```cpp
class Solution {
    unordered_map<string, priority_queue<string, vector<string>, greater<>>> g;
    vector<string> res;
    void dfs(const string& u) {
        auto& pq = g[u];
        while (!pq.empty()) {
            string v = pq.top(); pq.pop();
            dfs(v);
        }
        res.push_back(u);                      // 後序
    }
public:
    vector<string> findItinerary(vector<vector<string>>& tickets) {
        for (auto& t : tickets) g[t[0]].push(t[1]);
        dfs("JFK");
        reverse(res.begin(), res.end());
        return res;
    }
};
```

**為什麼「先走最小的」會是字典序最小?** 假設最小的那條邊其實是死路(走進去會卡在終點、但還有別的邊沒用完),它會先卡住、先被放進 `res`,反轉後排在**最後面**;其餘邊繞的那圈自然接在它前面。所以死路自動被「推到最後」,不需要回溯或剪枝。

> 範例 `[["JFK","SFO"],["JFK","ATL"],["SFO","ATL"],["ATL","JFK"],["ATL","SFO"]]` → `JFK ATL JFK SFO ATL SFO`。`ATL` 先走最小的 `JFK` 回到起點繞圈,最後才走 `SFO`。

## 同類題

| 題目 | 重點 |
| --- | --- |
| **2097. Valid Arrangement of Pairs** | 邊是 `[a, b]`;有向圖歐拉路徑,用 `out - in = 1` 找起點,就是上面的有向版模板。點的值可到 $10^9$,要先離散化(或 `unordered_map` 當鄰接表) |
| **753. Cracking the Safe** | **de Bruijn 序列**:節點 = 長度 $n-1$ 的字串,邊 = 加一個字元。每個點入度 = 出度 = $k$,必有歐拉迴路 |

# 關鍵點

1. **度數條件 ≠ 存在**:一定要確認所有邊連通。最省事的做法就是跑完看 `path.size() == E + 1`。
2. **起點不能亂選**:有向圖要選 `out - in = 1` 的點,無向圖要選奇度數點;若選錯,Hierholzer 仍可能輸出長度剛好 `E + 1` 的序列,但它不是合法路徑(例:邊 `0→1, 1→0, 0→2`,從 1 出發會得到 `1 0 2 1`,而 `2→1` 根本不存在),所以 `size` 檢查**抓不到**這種錯。迴路情況要選**有邊的點**,選到孤立點只會得到長度 1 的結果。
3. **一定要反轉**:後序得到的是倒著的路徑。有向圖不反轉就是反向的錯路徑(無向圖反過來仍合法,但有字典序要求時不行)。
4. **無向圖用邊編號標記**,不是點。重邊、自環才能正確處理。
5. **遞迴深度可達 $E$**:$E$ 到 $10^5$ 時遞迴 DFS 可能爆棧,用手寫 stack(上面的有向 / 無向模板),LeetCode 332 因為資料量小,遞迴寫法可以過。
6. **要字典序最小**:鄰居排序 / 用 heap,每次取最小;不要事後再整理路徑。

# 複雜度

- 時間:$O(V+E)$(heap 版本 $O(E \log E)$)。
- 空間:$O(V+E)$。

> 一句話:**看到「每條邊(票、骨牌、轉移)恰好用一次」,先算度數找起點,再用 Hierholzer 的「後序加入 + 反轉」一次走完。**
