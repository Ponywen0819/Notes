#note

# Gosper's Hack

給一個整數 `x`,用**常數個位元運算**求出「**比 `x` 大、且 1 的個數(popcount)相同的最小整數**」。最常見的用途是**依序枚舉 $n$ 個元素中所有大小為 $k$ 的子集**(bitmask),不必掃過全部 $2^n$ 個狀態再篩 popcount。

> 直覺:把 `x` 看成一串 0/1,Gosper's Hack 就是**對這串位元做 `next_permutation`**。

# 程式碼

```cpp
unsigned next_same_popcount(unsigned x) {
    unsigned c = x & -x;              // ① 最低位的 1
    unsigned r = x + c;               // ② 讓最低那段連續 1 進位
    return (((r ^ x) >> 2) / c) | r;  // ③ 把剩下的 1 補回最低位
}
```

三行,沒有迴圈、沒有分支。

# 想法:要怎麼得到「下一個」?

要讓數字變大但盡量小,而且 1 的個數不變:

1. 找到**最低的一段連續 1**(例如 `…0111 00`)。
2. 把這段最左邊那個 1 **往左挪一格**(跨過它左邊的 0)→ 數字變大,而且只動到最低可能的位置。
3. 這段剩下的 $k-1$ 個 1 **全部丟到最右邊**(bit 0 開始)→ 在「已經變大」的前提下讓數字最小。

```
x       = 1001 1100     ← 最低一段連續 1 是 bit 2~4(三個 1)
答案    = 1010 0011     ← 一個 1 挪到 bit 5,剩兩個 1 落到 bit 0~1
```

三行程式碼就是這三步。

# 逐步拆解

以 $x = 156 = (1001\,1100)_2$ 為例:

| 步驟 | 運算 | 二進位 | 意義 |
| --- | --- | --- | --- |
| | `x` | `1001 1100` | |
| ① | `c = x & -x` | `0000 0100` | 最低位的 1(lowbit) |
| ② | `r = x + c` | `1010 0000` | 最低那段 1 全部進位,在 bit 5 生出一個新 1 |
| | `r ^ x` | `0011 1100` | 被改動的位元:原本那段 $k$ 個 1 + 新 1,共 $k+1$ 個 |
| | `>> 2` | `0000 1111` | 去掉 2 個 → 剩 $k-1$ 個 1 |
| | `/ c` | `0000 0011` | 除以 $2^{\text{ctz}(x)}$ = 右移到 bit 0 |
| ③ | `\| r` | `1010 0011` | 補回低位,得 $163$ |

驗證:$156$ 與 $163$ 都有 4 個 1,且中間沒有其他 popcount 為 4 的數。

## 為什麼是 `>> 2`?

- `r ^ x` 共有 $k+1$ 個 1:原本那段的 $k$ 個(在 `r` 裡被進位清成 0)加上進位生出的那 1 個(在 `x` 裡是 0)。
- 進位那個 1 已經保留在 `r` 裡了,不用再補 → 少 1 個。
- 原本那段**最左邊**的 1 就是「被往左挪」的那一個,也已經算在 `r` 的新 1 裡 → 再少 1 個。
- 所以要補到低位的只有 $(k+1) - 2 = k-1$ 個,右移 2 正好丟掉兩個。

## 為什麼是 `/ c`?

`c` 是 $2^{t}$,$t$ = `x` 的 trailing zeros 數。`r ^ x` 那串 1 從 bit $t$ 開始,除以 $2^t$ 就是把它對齊到 bit 0。

# 不用除法的版本

除法比位移慢,有 `ctz` 可用時直接位移:

```cpp
#include <bit>   // C++20

unsigned next_same_popcount(unsigned x) {
    unsigned r = x + (x & -x);
    return r | (((x ^ r) >> 2) >> std::countr_zero(x));
}
// C++17 以前:std::countr_zero(x) 換成 __builtin_ctz(x)
```

# 用法:枚舉所有大小為 k 的子集

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n = 4, k = 2;
    for (unsigned s = (1u << k) - 1; s < (1u << n); ) {
        cout << bitset<4>(s) << "\n";   // 0011 0101 0110 1001 1010 1100

        unsigned c = s & -s, r = s + c;
        s = (((r ^ s) >> 2) / c) | r;
    }
}
```

- **起點**:`(1 << k) - 1`,也就是最低 $k$ 位全是 1(最小的那個)。
- **終點**:`s < (1 << n)`,一旦 1 跑到第 $n$ 位以上就結束。
- 共 $\binom{n}{k}$ 次,每次 $O(1)$;對比「掃 $0 \sim 2^n-1$ 再判斷 `popcount(s) == k`」要 $O(2^n)$。

## 例題:LeetCode 2397. Maximum Rows Covered by Columns

從 $n \le 12$ 個 column 中**恰好選 `numSelect` 個**,最大化被完全覆蓋的 row 數。把每個 row 壓成 bitmask,用 Gosper's Hack 枚舉所有「選 `numSelect` 個 column」的 mask `s`,row 被覆蓋 ⇔ `(row & s) == row`。

```cpp
int maximumRows(vector<vector<int>>& matrix, int numSelect) {
    int m = matrix.size(), n = matrix[0].size();
    vector<int> rows(m);
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            rows[i] |= matrix[i][j] << j;

    int ans = 0;
    for (int s = (1 << numSelect) - 1; s < (1 << n); ) {
        int cnt = 0;
        for (int row : rows) cnt += (row & s) == row;
        ans = max(ans, cnt);

        int c = s & -s, r = s + c;
        s = (((r ^ s) >> 2) / c) | r;
    }
    return ans;
}
```

# 關鍵點

1. **`x = 0` 會除以零**:`c = 0`。$k = 0$ 時只有空集合一種,要特判(上面 2397 的題目保證 `numSelect ≥ 1`)。
2. **溢位**:`r = x + c` 在 1 已經頂到最高位時會溢位。$n$ 接近型別位寬時(例如 `int` 搭 $n = 31$、`unsigned` 搭 $n = 32$),`1 << n` 本身就溢位/UB → 改用 `uint64_t`。
3. **用 unsigned**:`-x` 對 unsigned 是良定義的 2 補數取負;signed 在 `INT_MIN` 會出事。
4. **順序是遞增的**:枚舉出來的子集是按數值由小到大,剛好也是 `next_permutation` 的字典序(把 bit 0 當最右邊)。

# 和其他 bitmask 枚舉比較

| 想枚舉的東西 | 寫法 | 次數 |
| --- | --- | --- |
| 全部子集 | `for (s = 0; s < (1 << n); s++)` | $2^n$ |
| 某個 `mask` 的所有子集 | `for (s = mask; s; s = (s - 1) & mask)` | $2^{\text{popcount}(mask)}$ |
| 大小恰為 $k$ 的子集 | **Gosper's Hack** | $\binom{n}{k}$ |

> 一句話:**看到「從 $n$ 個裡恰好選 $k$ 個」而且 $n$ 小到能 bitmask,就用 Gosper's Hack 直接跳到下一個合法狀態。**
