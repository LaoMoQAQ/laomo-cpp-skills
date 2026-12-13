---
title: "主席树（可持久化线段树）"
description: "从静态区间第 k 小讲起：版本化线段树的建、改、查模板，可持久化数组与树上路径第 k 小，附完整板子和常见坑。"
date: 2026-12-13
tags: ["C++", "算法", "主席树", "线段树", "数据结构"]
---

「主席树」这个名字有点离谱——它正经的名字是**可持久化线段树**，
因为最早把它推广开的那位选手 ID 是 hjt，谐音「主席」，叫顺口了就再也没改回来。

功能上它其实只做一件事：**把线段树的每个历史版本都留下来**，
而且让相邻版本共享没变动的部分，所以不会真的存下 n 棵树。

这篇按我自己理解的顺序写：先看它要解决什么问题，再讲「只复制一条链」这个核心，
然后是建、改、查的模板，最后是几种常见变体和踩过的坑。

---

## 一、它到底解决什么问题

先看最经典的一题——**静态区间第 k 小**：

> 给一个长度为 n 的序列，m 次询问，每次问 `a[l..r]` 里第 k 小的数是多少。不带修改。

朴素做法每次询问都要把区间取出来排序，单次 `O(len log len)`，n、m 都是 2e5 时直接超时。

换个角度想：如果把「前 r 个数」和「前 l-1 个数」各建成一棵**值域线段树**，
两棵树上同一个节点代表的值域区间是相同的，把它们的计数一减，
就得到了区间 `[l, r]` 里数值的分布。有了分布，在树上二分走一遍，`O(log n)` 就能出答案。

问题卡在「每个前缀建一棵完整的线段树」——那是 `O(n^2)` 的空间，不可能实现。

## 二、核心：只复制被改动的那条链

关键观察只有一句话：

**从「前 i-1 个数」到「前 i 个数」，只多插入了一个数；插入一个数，线段树里受影响的只有从根走到叶子的那一条路径。**

其余子树一个节点都不用动。所以新版本 = 新建这条路径上的几个节点 + 其余节点**直接指向旧版本**。

<svg viewBox="0 0 660 345" class="dfs-figure wide" xmlns="http://www.w3.org/2000/svg">
  <g class="fig-edge">
    <line x1="330" y1="55" x2="190" y2="150"/>
    <line x1="330" y1="55" x2="470" y2="150"/>
    <line x1="190" y1="150" x2="120" y2="250"/>
    <line x1="190" y1="150" x2="255" y2="250"/>
    <line x1="470" y1="150" x2="410" y2="250"/>
    <line x1="470" y1="150" x2="540" y2="250"/>
  </g>

  <!-- 共用的旧节点：描边调淡，表示"直接指向旧版本" -->
  <g class="fig-node">
    <circle cx="190" cy="150" r="20" style="stroke: var(--card-text-color-tertiary); stroke-width: 1.4"/>
    <circle cx="120" cy="250" r="20" style="stroke: var(--card-text-color-tertiary); stroke-width: 1.4"/>
    <circle cx="255" cy="250" r="20" style="stroke: var(--card-text-color-tertiary); stroke-width: 1.4"/>
    <circle cx="410" cy="250" r="20" style="stroke: var(--card-text-color-tertiary); stroke-width: 1.4"/>
  </g>

  <!-- 本次新建的节点：正常描边 + 加粗，成为图的视觉重点 -->
  <g class="fig-node">
    <circle cx="330" cy="55" r="20" style="stroke-width: 2.2"/>
    <circle cx="470" cy="150" r="20" style="stroke-width: 2.2"/>
    <circle cx="540" cy="250" r="20" style="stroke-width: 2.2"/>
  </g>

  <g class="fig-label">
    <text x="330" y="60">5</text>
    <text x="190" y="155">2</text>
    <text x="470" y="155">3</text>
    <text x="120" y="255">1</text>
    <text x="255" y="255">1</text>
    <text x="410" y="255">1</text>
    <text x="540" y="255">2</text>
  </g>

  <g class="fig-node">
    <circle cx="200" cy="312" r="8" style="stroke: var(--card-text-color-tertiary); stroke-width: 1.4"/>
  </g>
  <g class="fig-node">
    <circle cx="420" cy="312" r="8" style="stroke-width: 2.2"/>
  </g>
  <g class="fig-note">
    <text x="265" y="312">沿用旧版本的节点</text>
    <text x="505" y="312">本次新建的节点</text>
  </g>
</svg>

<p class="fig-caption">插入一个数时，只有一条从根到叶的路径被重建（深色粗描边）；左边那整棵子树直接复用旧版本，圈里的数字是 cnt。</p>

于是每个前缀都有一个根，记作 `rt[i]`；想知道「前 i 个数」的分布，从 `rt[i]` 走就行，
任意一个历史版本都还活着。

空间也从 `O(n^2)` 降到了 `O(n log n)`：n 次插入，每次新建约 `log n` 个节点。

## 三、节点怎么表示

普通线段树用 `4n` 的数组、靠下标算儿子（`p*2`、`p*2+1`）。主席树**不能这么干**，
因为节点是动态新建的，而且同一层里不同版本的节点必须能指向不同位置。
所以必须显式存左右儿子的编号：

```cpp
int ls[MAXNODE], rs[MAXNODE], cnt[MAXNODE];
```

| 数组 | 含义 |
| --- | --- |
| `ls[p]` | 左儿子编号 |
| `rs[p]` | 右儿子编号 |
| `cnt[p]` | 这个节点覆盖的值域里，被插入过多少个数 |

再约定一个东西：**0 号节点表示「空」**，它的 `cnt = 0`、`ls = rs = 0`，
空版本的根 `rt[0] = 0`。这样连空树都不用真的建——省了一整棵树的节点。

## 四、单点插入

```cpp
void update(int &p, int pre, int l, int r, int x) {
    p = ++tot;                  // 新建一个节点
    ls[p] = ls[pre];            // 先原样继承旧节点
    rs[p] = rs[pre];
    cnt[p] = cnt[pre] + 1;      // 路径上的计数都 +1
    if (l == r) return;         // 到叶子，结束

    int mid = (l + r) >> 1;
    if (x <= mid) update(ls[p], ls[pre], l, mid, x);       // 只递归要改的那一侧
    else          update(rs[p], rs[pre], mid + 1, r, x);
}
```

三个细节值得单独说：

1. **`int &p` 传引用**：递归里 `p = ++tot` 要能写回父节点的 `ls[p]` / `rs[p]`，改成 `int p` 就悄无声息地全错。
2. **`pre` 按值传**：旧版本只读，任何时候都不该被改。
3. **先继承、再覆盖**：`ls[p] = ls[pre]` 把旧指针抄过来，然后只覆盖递归下去的那一侧，另一侧就保住了「共享」的效果。

调用方式：

```cpp
update(rt[i], rt[i - 1], 1, len, x);   // 第 i 个版本 = 第 i-1 个版本再插入 x
```

## 五、区间查询

两个版本相减，就是区间分布：

```cpp
// p：右版本（前 r 个数）；q：左版本（前 l-1 个数）
int query(int p, int q, int l, int r, int k) {
    if (l == r) return l;                       // 到叶子，答案就是这个值

    int mid = (l + r) >> 1;
    int leftCnt = cnt[ls[p]] - cnt[ls[q]];      // 左半区间里有几个数

    if (k <= leftCnt) return query(ls[p], ls[q], l, mid, k);
    return query(rs[p], rs[q], mid + 1, r, k - leftCnt);
}
```

第 k 小的走法就是普通的权值线段树二分：先看左半够不够 k 个，够就往左，不够就往右并减去左边的数量。

拿个具体例子走一遍。序列 `a = [3, 1, 4, 1, 5]`，值域离散化后是 `1..5`，问 `l = 2, r = 4` 的第 2 小：

| 当前区间 | 左半区间的计数差 | k | 怎么走 |
| --- | --- | --- | --- |
| `[1, 5]` | `[1, 3]` 差 2 | 2 | `k ≤ 2`，进左半 `[1, 3]` |
| `[1, 3]` | `[1, 2]` 差 2 | 2 | `k ≤ 2`，进左半 `[1, 2]` |
| `[1, 2]` | `[1, 1]` 差 2 | 2 | `k ≤ 2`，进左半 `[1, 1]` |
| `[1, 1]` | 已是叶子 | — | 答案 = 1 |

区间 `a[2..4]` 是 `[1, 4, 1]`，排序后 `[1, 1, 4]`，第 2 小确实是 1，对得上。

## 六、完整板子（洛谷 P3834）

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 200005;
const int LOG = 18;                  // log2(2e5) ≈ 17.6，取 18
const int MAXNODE = N * (LOG + 2);   // 每个版本约 log n + 1 个新节点

int n, m;
int a[N], b[N];                      // a：原序列；b：离散化后的值域
int rt[N];                           // rt[i]：插入前 i 个数之后的版本根
int ls[MAXNODE], rs[MAXNODE], cnt[MAXNODE];
int tot;                             // 0 号节点是"空"，从 1 开始分配

void update(int &p, int pre, int l, int r, int x) {
    p = ++tot;
    ls[p] = ls[pre];
    rs[p] = rs[pre];
    cnt[p] = cnt[pre] + 1;
    if (l == r) return;

    int mid = (l + r) >> 1;
    if (x <= mid) update(ls[p], ls[pre], l, mid, x);
    else          update(rs[p], rs[pre], mid + 1, r, x);
}

int query(int p, int q, int l, int r, int k) {
    if (l == r) return l;

    int mid = (l + r) >> 1;
    int leftCnt = cnt[ls[p]] - cnt[ls[q]];

    if (k <= leftCnt) return query(ls[p], ls[q], l, mid, k);
    return query(rs[p], rs[q], mid + 1, r, k - leftCnt);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> n >> m;
    for (int i = 1; i <= n; ++i) {
        cin >> a[i];
        b[i] = a[i];
    }

    // 离散化：值域压到 1..len
    sort(b + 1, b + n + 1);
    int len = unique(b + 1, b + n + 1) - (b + 1);

    // 建版本：rt[i] 由 rt[i-1] 插入一个数得到
    for (int i = 1; i <= n; ++i) {
        int x = lower_bound(b + 1, b + len + 1, a[i]) - b;
        update(rt[i], rt[i - 1], 1, len, x);
    }

    while (m--) {
        int l, r, k;
        cin >> l >> r >> k;
        int pos = query(rt[r], rt[l - 1], 1, len, k);
        cout << b[pos] << '\n';      // 把离散化下标还原成原值
    }
    return 0;
}
```

这份代码 `n, m ≤ 2e5` 时节点数约 `n log n ≈ 3.6e6`，三个 int 数组加起来约 43 MB，
一般题目的内存限制都放得下。

## 七、另外两种常见用法

### 7.1 可持久化数组（洛谷 P3919）

支持单点修改、单点查询，而且每次操作都生成一个可回退的版本号。
思路和主席树完全一样，只是节点里存的是**值**而不是**计数**：

```cpp
void build(int &p, int l, int r) {            // 这次要真的建初始版本
    p = ++tot;
    if (l == r) { val[p] = a[l]; return; }
    int mid = (l + r) >> 1;
    build(ls[p], l, mid);
    build(rs[p], mid + 1, r);
}

void modify(int &p, int pre, int l, int r, int pos, int x) {
    p = ++tot;
    ls[p] = ls[pre];
    rs[p] = rs[pre];
    val[p] = val[pre];
    if (l == r) { val[p] = x; return; }

    int mid = (l + r) >> 1;
    if (pos <= mid) modify(ls[p], ls[pre], l, mid, pos, x);
    else            modify(rs[p], rs[pre], mid + 1, r, pos, x);
}

int query(int p, int l, int r, int pos) {
    if (l == r) return val[p];
    int mid = (l + r) >> 1;
    if (pos <= mid) return query(ls[p], l, mid, pos);
    return query(rs[p], mid + 1, r, pos);
}
```

主程序里有个容易忘的点：**查询操作也要生成新版本**，根指针直接照抄旧版本即可，
否则版本编号会和操作序号错位。

```cpp
int ver, op, pos, x;
cin >> ver >> op >> pos;
if (op == 1) {
    cin >> x;
    modify(rt[i], rt[ver], 1, n, pos, x);     // 修改：新版本
} else {
    rt[i] = rt[ver];                          // 查询：根照抄，但也要占一个版本号
    cout << query(rt[i], 1, n, pos) << '\n';
}
```

### 7.2 树上路径第 k 小（洛谷 P2633）

给一棵树，每次问 `u` 到 `v` 的路径上第 k 小的点权。

做法是把「前缀」搬到树上：`rt[u]` 表示**从根到 u 这条路径**上所有点权构成的线段树，
由父亲的版本插入自己的点权得到——即 `rt[u] = update(rt[fa[u]], w[u])`。

那么 `u → v` 这条路径的分布，用四个版本加减：

```
rt[u] + rt[v] - rt[lca(u, v)] - rt[fa[lca(u, v)]]
```

查询时把四个根一起往下走，左半区间的计数就是这四项组合：

```cpp
// a = rt[u], b = rt[v], c = rt[lca], d = rt[fa[lca]]
int qkth(int a, int b, int c, int d, int l, int r, int k) {
    if (l == r) return l;

    int mid = (l + r) >> 1;
    int leftCnt = cnt[ls[a]] + cnt[ls[b]] - cnt[ls[c]] - cnt[ls[d]];

    if (k <= leftCnt) return qkth(ls[a], ls[b], ls[c], ls[d], l, mid, k);
    return qkth(rs[a], rs[b], rs[c], rs[d], mid + 1, r, k - leftCnt);
}
```

LCA 用倍增或树剖自己接上就行，主席树这部分不用改。

## 八、复杂度与内存

| 项目 | 复杂度 |
| --- | --- |
| 建 n 个版本 | 时间 `O(n log n)`，空间 `O(n log n)` |
| 一次查询 | `O(log n)` |
| 节点总数 | 约 `n (log n + 1)` |

内存吃紧时先估算清楚再开数组：

```
MAXNODE ≈ (n + m) * (log2(len) + 1)
```

其中 `len` 是离散化之后的值域大小。

## 九、几个容易踩的坑

1. **数组开小**。按 `n log n` 算完再留一点余量，少开几千个节点就 RE。
2. **忘了离散化**。直接把值域当成 `[1, max(a)]` 也能跑，但节点数会按值域大小暴涨；离散化后值域 ≤ n。
3. **`int &p` 写成 `int p`**。编译不报错，查询结果全是 0，最难查。
4. **空版本不是「一棵全 0 的树」**。`rt[0] = 0`、`cnt[0] = 0` 就够了，不用真的 build 一棵空树。
5. **查询的区间边界**。传进去的应该是 `rt[r]` 和 `rt[l-1]`，写成 `rt[l]` 会少算一个数。
6. **离散化还原**。最后输出的是 `b[pos]`，不是 `pos` 本身。

## 十、练习题

| 题目 | 练什么 |
| --- | --- |
| 洛谷 P3834 【模板】可持久化线段树 2 | 静态区间第 k 小 |
| 洛谷 P3919 【模板】可持久化数组 | 单点修改 / 单点查询 |
| 洛谷 P2633 Count on a tree | 树上路径第 k 小 |
| 洛谷 P3567 [POI2014] KUR-Couriers | 区间众数（判断出现次数是否超过一半） |
| 洛谷 P1972 [SDOI2009] HH 的项链 | 区间不同数个数 |

## 十一、小结

主席树的模板几乎是固定的：`update` 里复制一条链，`query` 里两个版本相减。
真正要动脑的地方在于**把题目翻译成「某个版本的某个区间」**——想清楚这一点，剩下的就是套板子。

比如「区间第 k 小」是前缀版本相减，「树上路径第 k 小」是树上前缀版本四点组合，
「区间不同数」是按位置建版本、记录每个值上一次出现的位置。换的是转译方式，不是数据结构。
