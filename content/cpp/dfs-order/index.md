---
title: "DFS 序学习记录"
description: "把树拍平成区间：从时间戳到树状数组维护子树、换根、路径修改的完整梳理。"
date: 2026-12-06
math: true
tags: ["C++", "算法", "DFS 序", "树"]
---

DFS 序是我学树论时卡了最久的一个点。概念本身不难——就是"按 dfs 访问顺序给点编号"，
但真到题目里，怎么用这个编号把树上的操作变成序列上的操作，中间隔着一层窗户纸。

这篇把我自己的理解过程整理下来，尽量用图说话。

---

## 一、先把树拍平

### 1.1 什么是 DFS 序

对一棵树做深度优先遍历，把每个点**第一次被访问的顺序**记下来，这个序列就是 DFS 序。
每个点在这个序列里的位置，我习惯叫它 **dfn**（dfs number，时间戳）。

下面这棵树，从 1 号点出发，每次优先走编号小的儿子：

<svg viewBox="0 0 560 250" class="dfs-figure" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto">
      <path d="M0,0 L7,3 L0,6 z" fill="currentColor"/>
    </marker>
  </defs>
  <g class="fig-edge">
    <line x1="280" y1="55" x2="170" y2="130"/>
    <line x1="280" y1="55" x2="390" y2="130"/>
    <line x1="170" y1="130" x2="110" y2="205"/>
    <line x1="170" y1="130" x2="230" y2="205"/>
    <line x1="390" y1="130" x2="390" y2="205"/>
  </g>
  <g class="fig-node">
    <circle cx="280" cy="55" r="22"/>
    <circle cx="170" cy="130" r="22"/>
    <circle cx="390" cy="130" r="22"/>
    <circle cx="110" cy="205" r="22"/>
    <circle cx="230" cy="205" r="22"/>
    <circle cx="390" cy="205" r="22"/>
  </g>
  <g class="fig-label">
    <text x="280" y="61">1</text>
    <text x="170" y="136">2</text>
    <text x="390" y="136">3</text>
    <text x="110" y="211">4</text>
    <text x="230" y="211">5</text>
    <text x="390" y="211">6</text>
  </g>
</svg>

<p class="fig-caption">从 1 出发，优先走编号小的儿子，得到 1 → 2 → 4 → 5 → 3 → 6。</p>

按 `1 → 2 → 4 → 5 → 3 → 6` 的顺序访问，于是：

| 点 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| dfn | 1 | 2 | 5 | 3 | 4 | 6 |

把 dfn 反过来看，序列就是 `[1, 2, 5, 3, 4, 6]`——这棵树上所有点被拍成了一个数组。

### 1.2 核心性质：子树是一段连续区间

这是 DFS 序全部用法的根。DFS 是"一路走到底再回头"，
所以访问完一个点的整个子树之后才会离开它——**一个子树的所有点，dfn 必然连续**。

上面那棵树，以 2 为根的子树包含 `{2, 4, 5}`，dfn 是 `{2, 3, 4}`，正好是 `[2, 4]` 这一段。

要描述这个区间，每个点需要记两个值：

- `dfn[u]`：进入 u 的时间戳
- `sz[u]`：以 u 为根的子树大小

那么 **u 的子树在 DFS 序上就是 `[dfn[u], dfn[u] + sz[u] - 1]`**。

就这么一个结论，撑起了后面所有的技巧。

---

## 二、第一个应用：子树修改 / 查询

### 2.1 把树上的事变成序列上的事

"给 u 的整棵子树加上 v"，在树上很麻烦（要遍历子树）；
但在 DFS 序上，它就是**给一个区间加上 v**——这就是线段树 / 树状数组的区间加。

同理，"求 u 的子树和" 就是**区间求和**。

| 树上的操作 | DFS 序上的等价操作 |
| --- | --- |
| 子树加 v | 区间 `[dfn[u], dfn[u]+sz[u]-1]` 加 v |
| 子树求和 | 区间求和 |
| 子树赋值 | 区间赋值 |

### 2.2 代码

先求 dfn 和 sz：

```cpp
vector<int> g[N];
int dfn[N], sz[N], timer;

void dfs(int u, int fa) {
    dfn[u] = ++timer;       // 进入时打时间戳
    sz[u] = 1;
    for (int v : g[u]) {
        if (v == fa) continue;
        dfs(v, u);
        sz[u] += sz[v];     // 回溯时累加子树大小
    }
}
```

注意 `sz` 是**在递归回来之后**累加的，因为子树要全部访问完才知道大小。

然后套一个支持区间加、区间求和的树状数组：

```cpp
struct BIT {
    int n; long long t1[N], t2[N];
    void add(int x, long long v) {
        for (int i = x; i <= n; i += i & -i) {
            t1[i] += v;
            t2[i] += v * (x - 1);
        }
    }
    void rangeAdd(int l, int r, long long v) { add(l, v); add(r + 1, -v); }
    long long sum(int x) {
        long long s = 0;
        for (int i = x; i; i -= i & -i) s += x * t1[i] - t2[i];
        return s;
    }
    long long rangeSum(int l, int r) { return sum(r) - sum(l - 1); }
};
```

子树加 v：

```cpp
bit.rangeAdd(dfn[u], dfn[u] + sz[u] - 1, v);
```

子树求和：

```cpp
bit.rangeSum(dfn[u], dfn[u] + sz[u] - 1);
```

树上操作被完整地翻译成了序列操作，复杂度 $O(n \log n)$。

---

## 三、换根：不用真的换

这是我觉得最巧妙的一步。

**问题**：树是固定的，但查询会问"以 r 为根时，u 的子树信息"。

直接每次重新 dfs 一遍是 $O(n^2)$ 的。但注意——**树的结构没变，变的只是"谁是根"这个视角**。
DFS 序一旦求出就不会变，我们只需要判断：以 r 为根时，u 的子树对应哪一段区间。

分三种情况讨论。

<svg viewBox="0 0 520 230" class="dfs-figure" xmlns="http://www.w3.org/2000/svg">
  <g class="fig-edge">
    <line x1="260" y1="40" x2="165" y2="110"/>
    <line x1="260" y1="40" x2="355" y2="110"/>
    <line x1="165" y1="110" x2="115" y2="180"/>
    <line x1="165" y1="110" x2="215" y2="180"/>
    <line x1="355" y1="110" x2="355" y2="180"/>
  </g>
  <g class="fig-node">
    <circle cx="260" cy="40" r="22"/>
    <circle cx="165" cy="110" r="22"/>
    <circle cx="355" cy="110" r="22"/>
    <circle cx="115" cy="180" r="22"/>
    <circle cx="215" cy="180" r="22"/>
    <circle cx="355" cy="180" r="22"/>
  </g>
  <g class="fig-label">
    <text x="260" y="46">1</text>
    <text x="165" y="116">2</text>
    <text x="355" y="116">3</text>
    <text x="115" y="186">4</text>
    <text x="215" y="186">5</text>
    <text x="355" y="186">6</text>
  </g>
</svg>

<p class="fig-caption">原树以 1 为根。若改以 5 为根，2 的子树就变成「除去 5 那一支外的所有点」。</p>

设原树以 1 为根。查询"以 r 为根时 u 的子树"：

**情况 1：u == r**

整棵树都是它的子树，区间是 `[1, n]`。

**情况 2：r 不在 u 的子树里**

换根之后，u 的子树**和原来完全一样**。区间仍是 `[dfn[u], dfn[u]+sz[u]-1]`。

怎么判断？`dfn` 区间不相交即可：如果 `dfn[r]` 不在 `[dfn[u], dfn[u]+sz[u]-1]` 内，就属于这种情况。

**情况 3：r 在 u 的子树里**

这时 u 的子树变成"整棵树去掉 r 那一支"。具体说，设 v 是 u 的儿子中、**包含 r 的那个**，
那么 u 的子树 = 全部点 − v 的子树。

对应到 DFS 序上是**两段**：`[1, dfn[v]-1]` 和 `[dfn[v]+sz[v], n]`。

关键是找到 v——即 u 的儿子里，谁的子树包含 r。用**倍增**往上跳：

```cpp
// 找到 u 的儿子中，子树包含 r 的那个
int getChild(int u, int r) {
    // 从 r 往上跳，直到 r 的父亲是 u
    for (int i = LOG - 1; i >= 0; i--)
        if (dep[up[r][i]] > dep[u]) r = up[r][i];
    return r;
}
```

注意循环条件写成 `dep[up[r][i]] > dep[u]`，这样最终 r 停在 u 的直接儿子上，不会跳到 u 自己。

于是换根查询变成了：

```cpp
void query(int r, int u) {
    if (u == r) {
        // 整棵树
        return whole();
    }
    if (dfn[r] < dfn[u] || dfn[r] > dfn[u] + sz[u] - 1) {
        // r 不在 u 子树内：区间不变
        return range(dfn[u], dfn[u] + sz[u] - 1);
    }
    // r 在 u 子树内：去掉那个儿子所在的子树
    int v = getChild(u, r);
    // 剩下两段
    range(1, dfn[v] - 1);
    range(dfn[v] + sz[v], n);
}
```

一次查询 $O(\log n)$，不需要重建任何东西。

> 这个技巧我第一次看的时候盯着看了很久。它的本质是：
> **换根不改变树的形状，只改变"哪一段是子树"的划分方式**。
> 把这个划分想明白，代码几乎是直译的。

---

## 四、欧拉序：另一种拍平方式

DFS 序只记录"第一次进入"的时间，欧拉序则记录**进出都记**。

还是那棵树，欧拉序是：

```
1, 2, 4, 2, 5, 2, 1, 3, 6, 3, 1
```

可以看到每个点出现了**度数 + 1** 次（叶子出现 2 次，有 $k$ 个儿子的点出现 $k+1$ 次）。

<svg viewBox="0 0 620 150" class="dfs-figure wide" xmlns="http://www.w3.org/2000/svg">
  <g class="fig-seq">
    <rect x="10"  y="60" width="44" height="40" rx="6"/>
    <rect x="60"  y="60" width="44" height="40" rx="6"/>
    <rect x="110" y="60" width="44" height="40" rx="6"/>
    <rect x="160" y="60" width="44" height="40" rx="6"/>
    <rect x="210" y="60" width="44" height="40" rx="6"/>
    <rect x="260" y="60" width="44" height="40" rx="6"/>
    <rect x="310" y="60" width="44" height="40" rx="6"/>
    <rect x="360" y="60" width="44" height="40" rx="6"/>
    <rect x="410" y="60" width="44" height="40" rx="6"/>
    <rect x="460" y="60" width="44" height="40" rx="6"/>
    <rect x="510" y="60" width="44" height="40" rx="6"/>
  </g>
  <g class="fig-label">
    <text x="32"  y="85">1</text>
    <text x="82"  y="85">2</text>
    <text x="132" y="85">4</text>
    <text x="182" y="85">2</text>
    <text x="232" y="85">5</text>
    <text x="282" y="85">2</text>
    <text x="332" y="85">1</text>
    <text x="382" y="85">3</text>
    <text x="432" y="85">6</text>
    <text x="482" y="85">3</text>
    <text x="532" y="85">1</text>
  </g>
</svg>

<p class="fig-caption">每个点进入时记一次、回溯前再记一次，所以长度约为 2n。</p>

欧拉序的经典用途是 **LCA**：

- 记每个点**第一次出现**的位置 `first[u]`
- 那么 `first[u]` 到 `first[v]` 之间，**深度最小**的那个点就是 `lca(u,v)`

这就能用 RMQ 做 $O(1)$ 查询（配合 ST 表）。

```cpp
int euler[N * 2], first[N], dep[N], tot;

void dfs(int u, int fa, int d) {
    dep[u] = d;
    first[u] = ++tot;
    euler[tot] = u;
    for (int v : g[u]) {
        if (v == fa) continue;
        dfs(v, u, d + 1);
        euler[++tot] = u;   // 回溯时再记一次
    }
}
```

求 lca 时比较的是**深度**，不是编号：

```cpp
int lca(int u, int v) {
    int l = first[u], r = first[v];
    if (l > r) swap(l, r);
    int p = queryMinDep(l, r);   // 区间深度最小的位置
    return euler[p];
}
```

### DFS 序 vs 欧拉序

| | DFS 序 | 欧拉序 |
| --- | --- | --- |
| 长度 | $n$ | 约 $2n$ |
| 每点出现 | 1 次 | 度数+1 次 |
| 子树 | 连续一段 | 连续一段（含重复） |
| 擅长 | 子树修改/查询 | LCA |

子树问题用 DFS 序更省空间；LCA 用欧拉序更自然。**两者不冲突，可以同时求**。

---

## 五、一个完整的板子

把上面这些拼起来。这个模板支持：子树加、子树求和、换根查询、LCA。

```cpp
const int N = 1e5 + 10, LOG = 18;

vector<int> g[N];
int dep[N], dfn[N], sz[N], timer;
int up[N][LOG];
int euler[N * 2], first[N], etot;

void dfs(int u, int fa) {
    up[u][0] = fa;
    for (int i = 1; i < LOG; i++)
        up[u][i] = up[up[u][i - 1]][i - 1];

    dfn[u] = ++timer;
    sz[u] = 1;
    first[u] = ++etot;
    euler[etot] = u;

    for (int v : g[u]) {
        if (v == fa) continue;
        dep[v] = dep[u] + 1;
        dfs(v, u);
        sz[u] += sz[v];
        euler[++etot] = u;
    }
}

// 返回 u 的、包含 r 的那个儿子
int getChild(int u, int r) {
    for (int i = LOG - 1; i >= 0; i--)
        if (dep[up[r][i]] > dep[u]) r = up[r][i];
    return r;
}
```

**易错点记录**（都是我踩过的）：

1. **`sz` 必须在回溯时累加**。如果在进入时就写 `sz[u] = 1`，后面忘了加，子树区间会算错。
2. **`up[u][i]` 的初始化要在 dfs 里做**，且父节点必须先算好，所以是自顶向下。
3. **`getChild` 的条件是 `>` 不是 `>=`**。写 `>=` 会让 r 停在 u 自己身上。
4. **多组数据要清空**。`timer`、`etot` 每次都要归零，否则时间戳会串。
5. **倍增数组大小**：`LOG = ceil(log2(n)) + 1`，$10^5$ 取 18 够用，$10^6$ 要取 21。

---

## 六、几道练习题

按难度排的，都是 DFS 序的经典应用：

| 题 | 用到的点 |
| --- | --- |
| P3379 【模板】最近公共祖先 | 倍增 / 欧拉序 RMQ |
| P3178 [HAOI2015] 树上操作 | 子树加 + 单点查询 |
| P3834 【模板】可持久化线段树 | 配合 DFS 序做区间第 k 小 |
| P4211 [LNOI2014] LCA | 差分 + 树状数组 |

第一道可以直接用上面的板子过；第二道是最纯粹的"子树变区间"；
后面两道难度上来了，但核心还是那一句：**子树 = 一段连续区间**。

---

## 七、小结

DFS 序这一套东西，说到底就一个转换：

> 把树上的"子树"操作，转换成序列上的"区间"操作。

- **子树查询/修改** → 区间操作，套线段树或树状数组
- **换根** → 不改结构，只改区间划分（分三种情况）
- **LCA** → 改用欧拉序，变成 RMQ

理解了"子树是连续区间"这个性质，剩下的都是数据结构的事。

---

<details>
<summary>附：完整的 C++ 测试代码</summary>

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1e5 + 10, LOG = 18;

int n, m, root;
vector<int> g[N];
int dep[N], dfn[N], sz[N], timer, nodeOf[N];

void dfs(int u, int fa) {
    dep[u] = dep[fa] + 1;
    dfn[u] = ++timer;
    nodeOf[timer] = u;
    sz[u] = 1;
    for (int v : g[u]) {
        if (v == fa) continue;
        dfs(v, u);
        sz[u] += sz[v];
    }
}

int main() {
    scanf("%d%d%d", &n, &m, &root);
    for (int i = 1; i < n; i++) {
        int u, v;
        scanf("%d%d", &u, &v);
        g[u].push_back(v);
        g[v].push_back(u);
    }
    dfs(root, 0);

    while (m--) {
        int u;
        scanf("%d", &u);
        // 输出 u 的子树在 dfs 序上的区间
        printf("%d %d\n", dfn[u], dfn[u] + sz[u] - 1);
    }
    return 0;
}
```

</details>
