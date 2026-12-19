---
title: "DFS 序"
description: "把树拍平成区间：dfn 和 siz 是什么、怎么求、能拿来做哪些子树操作，附板子。"
date: 2026-12-06
tags: ["C++", "算法", "DFS 序", "树"]
---

DFS 序是我最早学到的「把树变成序列」的技巧。它本身只是给点编个号，
但几乎所有树上维护的问题，都能靠这个编号变成区间问题。

这篇只讲入门：dfs 序是什么、怎么求、能干什么。

---

## 一、DFS 序是什么

对一棵树做深度优先遍历，把每个点**第一次被访问的顺序**记下来，得到的序列就是 dfs 序。
每个点分到的编号，习惯叫它 **dfn**（dfs number，时间戳）。

下面这棵树，从 1 号点出发，每次优先走编号小的儿子：

<svg viewBox="0 0 560 250" class="dfs-figure" xmlns="http://www.w3.org/2000/svg">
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

<p class="fig-caption">从 1 出发，优先走编号小的儿子：1 → 2 → 4 → 5 → 3 → 6。</p>

按这个顺序编号，于是：

| 点 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| dfn | 1 | 2 | 5 | 3 | 4 | 6 |

把 dfn 反过来读，序列就是 `[1, 2, 5, 3, 4, 6]`——树上所有点被拍成了一个数组。

## 二、怎么求：一个 dfs 就够

求 dfn 的同时顺手把 `siz`（子树大小）也求出来：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
int n,u,v,tot;
int dfn[N],siz[N];
vector<int> G[N];
void dfs(int u,int p){
    dfn[u]=++tot; siz[u]=1;
    for(int v:G[u]){
        if(v==p) continue;
        dfs(v,u);
        siz[u]+=siz[v];
    }
}
int main(){
    cin>>n;
    for(int i=1;i<n;i++){
        cin>>u>>v;
        G[u].push_back(v);
        G[v].push_back(u);
    }
    for(int i=1;i<=n;i++){
        sort(G[i].begin(),G[i].end());
    }
    dfs(1,0);
    for(int i=1;i<=n;i++) cout<<dfn[i]<<" ";
    return 0;
}
```

几处值得说明：

| 细节 | 为什么 |
| --- | --- |
| `p` 是父节点 | 无向图双向加边，dfs 时要靠它不往回走；根的父亲传 0 |
| `dfn[u]=++tot` 在进入时打 | 保证「先访问先编号」 |
| `siz[u]=1` 一开始就设 | 自己算一个，回溯时再累加儿子 |
| 邻接表排序 | 让序列稳定，同一张图每次跑出来完全一样，方便对拍 |

## 三、核心性质：子树是一段连续区间

这是 dfs 序全部用法的根。dfs 是「一路走到底再回头」，
所以访问完一个点的整个子树之后才会离开它——**一个子树的所有点，dfn 必然连续**。

上面那棵树，以 2 为根的子树包含 `{2, 4, 5}`，dfn 是 `{2, 3, 4}`，正好是一段。

于是每个点对应一个区间：

```
[dfn[u], dfn[u] + siz[u] - 1]
```

| 点 | dfn | siz | 子树对应的区间 | 区间里的点 |
| --- | --- | --- | --- | --- |
| 1 | 1 | 6 | `[1, 6]` | 全部 |
| 2 | 2 | 3 | `[2, 4]` | 2 4 5 |
| 3 | 5 | 2 | `[5, 6]` | 3 6 |
| 4 | 3 | 1 | `[3, 3]` | 4 |
| 5 | 4 | 1 | `[4, 4]` | 5 |
| 6 | 6 | 1 | `[6, 6]` | 6 |

**「树上子树」就变成了「数组区间」**，之后树状数组、线段树都能直接套上来。

## 四、套路一：单点加，子树求和

把每个点的初始值按 dfn 摆进数组，然后子树和 = 区间和：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
int n,m,u,v,tot,op;
int dfn[N],siz[N],a[N];
long long c[N];
vector<int> G[N];
void dfs(int u,int p){
    dfn[u]=++tot; siz[u]=1;
    for(int v:G[u]){
        if(v==p) continue;
        dfs(v,u);
        siz[u]+=siz[v];
    }
}
int lowbit(int x){ return x&-x; }
void add(int i,long long x){
    for(;i<=n;i+=lowbit(i)) c[i]+=x;
}
long long sum(int i){
    long long s=0;
    for(;i>0;i-=lowbit(i)) s+=c[i];
    return s;
}
long long query(int u){
    return sum(dfn[u]+siz[u]-1)-sum(dfn[u]-1);
}
int main(){
    cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<n;i++){
        cin>>u>>v;
        G[u].push_back(v);
        G[v].push_back(u);
    }
    dfs(1,0);
    for(int i=1;i<=n;i++) add(dfn[i],a[i]);
    while(m--){
        cin>>op>>u;
        if(op==1){
            long long x; cin>>x;
            add(dfn[u],x);
        }else{
            cout<<query(u)<<"\n";
        }
    }
    return 0;
}
```

## 五、套路二：子树加，单点查

反过来也能做，用差分：

```cpp
// 给 u 的整棵子树加 x
add(dfn[u],x);
add(dfn[u]+siz[u],-x);

// 查某个点当前的值
sum(dfn[u]);
```

`dfn[u]+siz[u]` 正好是区间右端点的下一个位置，差分在这里收尾。

注意这个下标最大能到 `n+1`：以根节点为例，`dfn=1`、`siz=n`，加起来就是 `n+1`。
只要 `add` 的循环上界写成 `n`，这个位置永远不会被访问到，不会越界；
但如果反过来把上界放开到 `n+1`，数组就要多开一位。

## 六、换根了怎么办

如果查询变成「以 r 为根时 u 的子树和」，**不需要重新 dfs**，按三种情况讨论：

| 情况 | 答案 |
| --- | --- |
| `r == u` | 整棵树的和 |
| `u` 不是 `r` 的祖先 | 和以 1 为根时完全一样 |
| `u` 是 `r` 的祖先（且 `u != r`） | 全局和 − （`u` 朝 `r` 方向那个儿子的子树和） |

判断「u 是不是 r 的祖先」只需要一行：

```cpp
bool isAnc(int u,int r){
    return dfn[u]<=dfn[r] && dfn[r]<dfn[u]+siz[u];
}
```

帮忙的那个儿子，就是 `r` 的祖先里**深度为 `dep[u]+1`** 的那个点（倍增跳上去即可）。

## 七、复杂度

| 项目 | 复杂度 |
| --- | --- |
| 求 dfn 和 siz | `O(n)` |
| 单次子树操作（树状数组） | `O(log n)` |
| 空间 | `O(n)` |

## 八、几个容易踩的坑

1. **点从 1 开始，根的父亲传 0**。如果 0 号点是真实存在的点，dfs 会走错。
2. **无向图要双向加边**，判断 `v == p` 用的是父节点，不是「访问过」标记——树没有环，用父节点就够。
3. **`dfn` 从 1 开始编号**，树状数组的下标才能直接用；从 0 开始会多一层 `+1` 的麻烦。
4. **`siz` 用 `int`，但求和要用 `long long`**。n = 2e5、点权 1e9 时，子树和早就爆 int 了。
5. **深链会爆栈**。n = 2e5 的一条链，递归 dfs 很容易 RE；本地手动开栈，或者写成手写栈的迭代版：
   ```cpp
   // 迭代版 dfs：先压 (u, 父节点)，再按栈序打时间戳
   ```
6. **`dfn[u] + siz[u]` 是开区间右端**，差分时别和闭区间搞混。

## 九、练习题

| 题目 | 练什么 |
| --- | --- |
| 洛谷 P2982 [USACO10FEB] Slowing down G | 子树内计数，dfs 序最基础的用法 |
| 洛谷 P3178 [HAOI2015] 树上操作 | 子树加、单点加、子树和（配合树剖还能做路径） |
| 洛谷 P3258 [JLOI2014] 松鼠的新家 | 树上差分 + dfs 序 |
| 洛谷 P5836 [USACO19DEC] Milk Visits S | 树上前缀和 + 子树查询 |

## 十、小结

dfs 序本身没有难度，难的是**想到"这个问题可以按子树转成区间"**。
只要题目里出现了「子树」「子树内统计」「子树加」，先想想 dfn 和 siz，往往一步就通了。

至于路径上的问题（路径和、路径第 k 小），dfs 序就不太够了——
那属于树链剖分或者欧拉序的地盘，是下一步的事。
