---
title: "Tabularray FakeRow 与 FakeCol 子网格分块模型"
subtitle: "规格与实现 (Sub-Grid Block Model — Specification & Implementation)"
date: 2026-08-25
lang: zh-CN
keywords: [LaTeX, tabularray, FakeRow, FakeCol, 子网格, Cayley 表]
---

# Tabularray FakeRow 与 FakeCol 子网格分块模型 — 规格与实现

> **摘要** — 本文档从全局视角完整记录 `tabularray` 中 `FakeRow`/`FakeCol` 机制的
> **需求规格、判定语义、实现架构与验证结果**。
>
> | 项 | 值 |
> |---|---|
> | 实现载体 | 共享引擎 `tblr-fake.tex`(由 `mwe.tex`、`test1`–`test5.tex` 以 `\input` 引入) |
> | 依赖 | `tabularray`、`xcolor`(TeX Live 2026 验证) |
> | 验证方式 | `pdftoppm` 渲染 + 逐行/逐列暗像素统计 + 视觉核对 |
> | 文档状态 | 与 `mwe.tex` 当前实现同步 |

## 目录

- [0. 需求规格(语义总纲)](#0-需求规格语义总纲)
- [1. 视觉目标与几何定义](#1-视觉目标与几何定义)
- [2. Tabularray 底层几何与 spec 库](#2-tabularray-底层几何与-spec-库)
- [3. 实现架构(五级流水线)](#3-实现架构五级流水线)
- [4. 子网格分块绘制规则](#4-子网格分块绘制规则)
- [5. 关键实现要点与避坑记录](#5-关键实现要点与避坑记录)
- [6. 完整实现源码 (`mwe.tex`)](#6-完整实现源码-mwetex)
- [7. 验证方法与结果](#7-验证方法与结果)

## 0. 需求规格(语义总纲)

三条正交规则构成全部行为:

| 编号 | 规则 | 含义 |
|---|---|---|
| **R1 隔离带无条件保留** | `FakeRow`/`FakeCol` 定义纯白隔离带(Gutter),其存在**与线规格无关**;线规格只决定"画不画线"。无笔画覆盖的切割边界以两笔零宽笔画占位,保留 `stroke1 + rulesep + stroke2` 的几何布局 |
| **R2 笔画逐格跟随规格** | 每一笔(边界 × 笔画槽 × 单元格)是否绘制、绘制到哪些单元格、以什么样式,完全由 `hline{...}`/`vline{...}` 规格决定;stroke 2 未单独指定时继承 stroke 1 的覆盖与样式成对补全(反之亦然);`text={}`(显式删线)什么都不写,判为未覆盖 |
| **R3 无线条区域抑制** | 某单元格的**顶边与左边均无任何覆盖** ⇒ 该格为"无线条单元格";与其相邻的隔离带笔画**不绘制**(以零宽覆写压掉用户原生条目,如 `hline{2-Z}` 在该格上的条目) |

**典型配置**(对应目标示意图的"表头行 + 表头列 + 主体"三区块开角布局):

```latex
hline{2-Z} = {2pt}, hline{1} = {2-Z}{2pt},   % 顶边从列 2 起,列 1 上方开敞
vline{2-Z} = {1pt}, vline{1} = {2-Z}{1pt},   % 左边从行 2 起,行 1 左侧开敞
FakeRow = {2}, FakeCol = {2},
```

由 R3:角格 (1,1) 顶、左均无覆盖 ⇒ 无线条 ⇒ 其底、右的隔离带笔画被抑制 ⇒ 角部四周全无线;相邻隔离带只保留带框一侧的单线。

---

## 1. 视觉目标与几何定义

在 Cayley 群乘法表、陪集分解等数学表格中,`FakeRow` 与 `FakeCol` 的视觉目标是:**在指定假行与假列处插入全宽/全高的纯白隔离带,把整张表格切分为若干几何上完全独立闭合的子网格块;隔离带及其交叉区域 100% 纯白开敞,没有线段穿过;每个子块拥有完整四周边框,块内网格线正常保留;左上角标签格四周开敞(按 R3)。**

```text
        (开敞角)   ┌──────────────────┐
                  │ e │ e  r  r² f …  │   ← 表头行(行带 1)
                  ├─gutter────────────┤
                  │ e │ e             │
                  │ r │ r   主体 6×6  │   ← 行带 2(主体)
                  │ ⋮ │ ⋮             │
                  └───┴───────────────┘
                    ↑gutter↑
```

设表格共 $R$ 行 $C$ 列:
- `FakeRow` 解析得切割点 $R_{cut} \subseteq [2, R]$,行带 $B_1 = [1, i_1-1], \dots, B_{m+1} = [i_m, R]$;
- `FakeCol` 解析得 $C_{cut} \subseteq [2, C]$,列带 $K_1, \dots, K_{n+1}$ 同理;
- 每对带 $(B_p, K_q)$ 确定子块 $\text{Block}(p,q) = [r_1,r_2] \times [c_1,c_2]$,整表分为 $(m{+}1)(n{+}1)$ 块。

---

## 2. Tabularray 底层几何与 spec 库

### 2.1 双笔画与 Rulesep 的隔离带生成机制

边界 $i$ 处设置双线(stroke 1 与 stroke 2)时,底层布局为:

```text
行 i-1 底端 ══════ stroke 1 ══════   ← 上方块的底边
             (rulesep 高的空白带)      ← 水平隔离带
行 i   顶端 ══════ stroke 2 ══════   ← 下方块的顶边
```

列边界 $j$ 同理。`inner/rulesep` 是全局单一属性(sty 第 7198/7427 行),水平垂直共用;**边界只在真实登记了两笔时才保留 rulesep**(`@hline-count` 仅由真实的 `set_hline` 调用递增,边界高度 = Σ笔画 + rulesep×(n−1),n=0 时高度为 0)——这正是 R1 用"零宽笔画占位"实现纯白带的依据。

### 2.2 Spec 库键布局与覆盖标志

线规格以逐键 tl 变量存于 `g__tblr_spec_<level>_<spec>_<key>_tl`,键布局两个方向统一为 `[行索引][列索引](笔画)`:
- **hline 条目**:`[边界][列](stroke)`(`\__tblr_set_hline_option:nnn` 写入);
- **vline 条目**:`[行][边界](stroke)`(`\__tblr_set_vline_cmd:n` 写入,行为第一索引)。

**覆盖标志取 `@dash` 非空**:`\tblr_set_hline/vline` 对每个被覆盖条目恒写入 `@dash`(`dash=solid` 是强制默认),而 `wd`/`fg` 仅在用户显式设置时写入;`text={}` 走早退分支什么都不写,天然判为未覆盖。

### 2.3 `Z` 的取值

`hline{...}` 边界索引以 `rowcount+1` 为总数解析 ⇒ `Z = rowcount+1`(底边);`vline{...}` 同理 `Z = colcount+1`(右边)。而 `hline{i} = {列}{样式}` 的列索引(vline 为行索引)以 `colcount`/`rowcount` 为总数解析 ⇒ `Z` = 末列/末行。因此:
- `hline{2-Z}` / `vline{2-Z}`:覆盖边界 $2..R{+}1$ / $2..C{+}1$(含底边/右边,不含顶边/左边);
- `hline{1} = {2-Z}{2pt}`:顶边仅列 $2..C$(列 1 上方开敞);
- `vline{1} = {2-Z}{1pt}`:左边仅行 $2..R$(行 1 左侧开敞)。

---

## 3. 实现架构(五级流水线)

```text
键解析阶段: FakeRow/FakeCol/FakeSep 仅收集规格(clist/tl)
            hline{...}/vline{...} 由 tabularray 原生写入 spec 库
      │
\__tblr_parse_table_spec:n(被包装)末尾触发 \__fake_emit:
      │
 0  FakeSep → rulesep 全局写入
 1  【用户覆盖快照】对每 (边界, 笔画槽) 扫描 spec 库 @dash,
    冻结进 prop(键 "边界/槽" → 覆盖单元格列表)——之后一切
    槽位决策(本槽 vs 回退)只读快照,绝不回读引擎自己的写入
 2/3 解析 FakeRow/FakeCol 索引(内置 child 解析器)
 3.5 端点比例 p = vstroke/(2·vstroke+rulesep)(vline 宽取自
    首个被覆盖假列边界,无 wd 回退 0.4pt)
 4/5 行列带划分(排序去重)
 6  逐块 \__fake_draw_block:nnnn:A–F 六类线段发射
      每段:探测(快照+样式) → 选槽(本槽/对槽回退) → 跨距求交
      → (隔离带笔画)无线条邻格过滤 → 发射 + 零宽覆写被抑制格
 7  【隔离带保底】对无任何 LIVE 条目的假切割边界登记两笔零宽
    笔画 → 纯白隔离带(R1)
```

**关键状态**:

| 变量族 | 用途 |
|---|---|
| `\l__fake_hsnap_prop` / `\l__fake_vsnap_prop` | 用户覆盖快照(键 "边界/槽" → 单元格列表) |
| `\l__fake_hcovfst/snd_clist`, `\l__fake_vcovfst/snd_clist` | 当前边界的两槽覆盖单元格(自快照加载) |
| `\l__fake_href{fst,snd}_tl`, v 系 | 样式参考键干(首格且**跳过零宽条目**) |
| `\l__fake_huse/vuse_clist` | 选中槽的工作列表(过滤前/后) |
| `\l__fake_hbase/vbase_clist`, `\l__fake_hrem/vrem_clist` | 求交基集 / 被抑制格(零宽覆写目标) |
| `\l__fake_range_tl`, `\l__fake_rs/rlast_int` | 紧凑发射范围及首末格 |

---

## 4. 子网格分块绘制规则

对任意子块 $\text{Block}(p,q) = [r_1,r_2] \times [c_1,c_2]$,六类线段:

| 线段 | 边界 | 笔画 | 选取槽 | 绘制范围 | 邻格抑制 |
|---|---|---|---|---|---|
| A 顶边框 | $r_1$ | $r_1{=}1$:stroke 1(表顶);否则 stroke 2(行隔离带下笔) | 自身笔画对应槽 | 槽覆盖 ∩ $[c_1,c_2]$ | $r_1{>}1$ 时按行 $r_1$ 过滤 |
| B 底边框 | $r_2{+}1$ | stroke 1 | 1(空则回退槽 2) | 同上 | $r_2{<}R$ 时按行 $r_2$ 过滤 |
| C 块内横线 | $i \in [r_1{+}1, r_2]$ | stroke 1 | 1(空则回退) | 逐边界求交 | 无 |
| D 左边框 | $c_1$ | $c_1{=}1$:stroke 1(表左);否则 stroke 2(列隔离带右笔) | 自身笔画对应槽 | 槽覆盖 ∩ $[r_1,r_2]$(单元格为行) | $c_1{>}1$ 时按列 $c_1$ 过滤 |
| E 右边框 | $c_2{+}1$ | stroke 1 | 1(空则回退) | 同上 | $c_2{<}C$ 时按列 $c_2$ 过滤 |
| F 块内竖线 | $j \in [c_1{+}1, c_2]$ | stroke 1 | 1(空则回退) | 逐边界求交 | 无 |

- **求交**:连续格合并为 `a-b`,离散格逗号连接;交为空整段跳过(部分覆盖规格原样生效,R2)。
- **邻格抑制(R3)**:隔离带笔画(A/B/D/E)在过滤后,被移除的格以 `{wd = 0pt}` **零宽覆写**——必须主动覆写,否则用户原生条目(如 `hline{2-Z}`)仍会自行渲染。
- **样式继承**:取选中槽首个**非零宽**条目的 `wd/@dash/fg`(dash/text 项恒存在,wd/fg 按读取追加);零宽条目不得作为样式源(否则 0pt 泄漏到整段)。
- **端点裁剪**:leftpos/rightpos 只施加于与子块边缘重合(即假列隔离带)的范围端点;被规格截短的端点保持默认全延伸,与该处普通 vline 严密闭合角部。

---

## 5. 关键实现要点与避坑记录

1. **必须使用内置解析器 + 参数展开**:`\exp_args:NV \__tblr_child_parse:ne #1 {#2}` + `\__tblr_child_map_inline:n`;`#1` 必须先展开,否则 parser 静默返回空表。
2. **绘制参数完全展开传递**:`\tblr_set_hline:nnnn`/`vline` 的参数经 `\use:e` 整体展开。
3. **执行时机**:键解析阶段仅收集;包装后的 `\__tblr_parse_table_spec:n` 末尾统一发射(行列数已知)。
4. **快照防自污染**:发射顺序会让先写块的同槽条目(成对补全的 stroke 2)污染后继块的"本槽/回退"判定——一切槽位决策必须读发射前冻结的快照(步骤 1),不读 LIVE spec。
5. **零宽覆写压原生条目**:R3 抑制必须主动以 `wd=0pt` 覆写被抑制格;同时样式参考选择必须**跳过零宽条目**,防止 0pt 泄漏继承。
6. **int 寄存器不自展开**:笔画槽等整型变量作为参数传入 `\tblr_set_hline:nnnn` 时必须包 `\int_use:N`,否则 tabularray 把裸控制序列存进键名,写入落到垃圾键上(`(⟨cs⟩)`),条目静默丢失。
7. **prop 值必须先展开再存**:`\clist_use:Nn` 的结果要以 `\tl_set:Ne` 展开后经 `\prop_put:NnV` 存入,直接 n 型传入会存进未展开 tokens。
8. **expl3 命名禁嵌数字**:`hcov1_clist` 非法(数字截断控制序列名),用 `fst/snd`。

9. **多列范围的 leftpos/rightpos 泄漏**:`\__tblr_set_hline_cmd:n` 把
   leftpos/rightpos 写到多列范围的**每一列**(非仅首末列)。若以块列范围
   整体传入 `leftpos = p, rightpos = p`,内部列两端也被裁剪,在与内部
   vline 交叉处留下 ≈ `vwd×(1−p)` 白色缺口(stroke 1 的缺口常被 vline
   的 belowpos 填住不可见,stroke 2 处裸露)。**修正**:横线逐列发射,
   `p` 裁剪只施加于块的左右边缘列(`\__fake_hcell_opt:nnn`),内部列不写
   任何 pos 键(默认全延伸,相邻列段在 vline 上重叠成实线)。

10. **无 wd 条目与 `text=` 空操作**:裸 `hlines, vlines`(或只设 fg/dash
    的规格)不写 `wd` 条目(线宽由渲染端缺省 0.4pt 提供)。若样式参考扫描
    要求"wd 非空"才接受条目,这类规格的参考全部落空,dash 读取为空 →
    走 `text = ` 分支 → `\tblr_set_hline/vline` 命中"text 为空则什么都不
    做"的早退,**所有引擎发射静默失效**(典型症状:隔离带只剩 stroke 1
    单侧线)。**修正**:参考扫描只拒绝恰好 `0pt`/`0.0pt` 的条目(零宽抑制
    覆写),**接受 wd 为空**的条目。

---

## 6. 完整实现源码 (`mwe.tex`)

以下源码为引擎抽取前的完整 `mwe.tex`(历史快照);当前引擎(`\ExplSyntaxOn`…`\ExplSyntaxOff` 区段)已原样移入 `tblr-fake.tex`,各文件以 `\input{tblr-fake.tex}` 引入:

```latex
\documentclass{article}

\usepackage{xcolor}
\usepackage{tabularray}

\ExplSyntaxOn

%% State collections for fake row and column boundaries
\clist_new:N \g__fake_row_clist
\clist_new:N \g__fake_col_clist

\seq_new:N \l__fake_r_bounds_seq
\seq_new:N \l__fake_c_bounds_seq

\int_new:N \l__fake_r_start_int
\int_new:N \l__fake_r_end_int
\int_new:N \l__fake_c_start_int
\int_new:N \l__fake_c_end_int
\int_new:N \l__fake_slot_int
\int_new:N \l__fake_bnd_int
\clist_new:N \l__fake_hcovfst_clist
\clist_new:N \l__fake_hcovsnd_clist
\clist_new:N \l__fake_vcovfst_clist
\clist_new:N \l__fake_vcovsnd_clist
\clist_new:N \l__fake_huse_clist
\clist_new:N \l__fake_vuse_clist
\clist_new:N \l__fake_hadj_clist
\clist_new:N \l__fake_vadj_clist
\clist_new:N \l__fake_hbase_clist
\clist_new:N \l__fake_vbase_clist
\clist_new:N \l__fake_hrem_clist
\clist_new:N \l__fake_vrem_clist
\clist_new:N \l__fake_hsnap_clist
\clist_new:N \l__fake_vsnap_clist
\prop_new:N \l__fake_hsnap_prop
\prop_new:N \l__fake_vsnap_prop
\tl_new:N \l__fake_key_tl
\tl_new:N \l__fake_val_tl
\tl_new:N \l__fake_hreffst_tl
\tl_new:N \l__fake_hrefsnd_tl
\tl_new:N \l__fake_vreffst_tl
\tl_new:N \l__fake_vrefsnd_tl
\tl_new:N \l__fake_vw_tl
\tl_new:N \l__fake_hopts_tl
\tl_new:N \l__fake_vopts_tl
\tl_new:N \l__fake_use_tl
\tl_new:N \l__fake_probe_tl
\tl_new:N \l__fake_probe_wd_tl
\tl_new:N \l__fake_probe_dash_tl
\tl_new:N \l__fake_probe_fg_tl
\tl_new:N \l__fake_range_tl
\int_new:N \l__fake_rs_int
\int_new:N \l__fake_rlast_int
\int_new:N \l__fake_runstart_int
\int_new:N \l__fake_runend_int
\bool_new:N \l__fake_hcovered_bool
\bool_new:N \l__fake_vcovered_bool
\bool_new:N \l__fake_vw_done_bool
\bool_new:N \l__fake_anyrun_bool
\bool_new:N \l__fake_lineless_bool
\bool_new:N \l__fake_slotempty_bool
\tl_new:N \l__fake_sep_tl
\tl_new:N \l__fake_pos_tl
\tl_new:N \l__fake_h_opt_tl
\tl_new:N \g__fake_sep_tl

%% Parse child indices with tabularray's built-in parser
%% (supports single values, comma lists, X-Y ranges, X/Y/Z indexers, and -)
%% #1: tl variable holding the spec text; #2: total (value of Z); #3: target clist
%% NOTE: #1 must be passed expanded (via \exp_args:NV below); feeding the
%% unexpanded control sequence makes child_parse's head-token checks fail
%% silently and yields an empty list.
\cs_new_protected:Npn \__fake_parse:nnN #1 #2 #3
  {
    \clist_clear:N #3
    \exp_args:NV \__tblr_child_parse:ne #1 {#2}
    \__tblr_child_map_inline:n
      { \clist_put_right:Nn #3 {##1} }
  }

%% =====================================================================
%% User-coverage snapshot
%% =====================================================================
%% A boundary is "covered" iff the line specs wrote at least one entry
%% there; @dash is the reliable marker because \tblr_set_hline/vline
%% always writes it (dash = solid is the forced default), while wd/fg
%% are written only when the user sets them. text = {} (explicit line
%% removal) writes nothing and therefore counts as not covered.
%% Spec key layout (both orientations use [row index][column index]):
%%   hline entries are [boundary][column](stroke),
%%   vline entries are [row][boundary](stroke)
%% (tabularray.sty, \__tblr_set_hline_option:nnn and
%% \__tblr_set_vline_cmd:n).
%%
%% All slot decisions (own slot vs pair-completion fallback) read the
%% FROZEN user coverage recorded at emission start, never the live
%% spec: the engine's own writes must not flip later decisions.
%% Snapshot props map the key "<boundary>/<slot>" to the comma list of
%% covered cells.

\cs_new_protected:Npn \__fake_hsnap_slot:nn #1 #2
  {
    \clist_clear:N \l__fake_hsnap_clist
    \int_step_inline:nn { \int_use:c { c@colcount } }
      {
        \tl_set:Ne \l__fake_probe_tl
          { \__tblr_spec_item:ne { hline } { [#1][##1](#2) / @dash } }
        \tl_if_empty:NF \l__fake_probe_tl
          { \clist_put_right:Nn \l__fake_hsnap_clist {##1} }
      }
    \clist_if_empty:NF \l__fake_hsnap_clist
      {
        \tl_set:Ne \l__fake_val_tl { \clist_use:Nn \l__fake_hsnap_clist { , } }
        \prop_put:NnV \l__fake_hsnap_prop { #1 / #2 } \l__fake_val_tl
      }
  }

\cs_new_protected:Npn \__fake_vsnap_slot:nn #1 #2
  {
    \clist_clear:N \l__fake_vsnap_clist
    \int_step_inline:nn { \int_use:c { c@rowcount } }
      {
        \tl_set:Ne \l__fake_probe_tl
          { \__tblr_spec_item:ne { vline } { [##1][#1](#2) / @dash } }
        \tl_if_empty:NF \l__fake_probe_tl
          { \clist_put_right:Nn \l__fake_vsnap_clist {##1} }
      }
    \clist_if_empty:NF \l__fake_vsnap_clist
      {
        \tl_set:Ne \l__fake_val_tl { \clist_use:Nn \l__fake_vsnap_clist { , } }
        \prop_put:NnV \l__fake_vsnap_prop { #1 / #2 } \l__fake_val_tl
      }
  }

%% Load both snapshot slots of one hline boundary into the coverage
%% clists and first-entry key stems
\cs_new_protected:Npn \__fake_hload:n #1
  {
    \clist_clear:N \l__fake_hcovfst_clist
    \clist_clear:N \l__fake_hcovsnd_clist
    \tl_clear:N \l__fake_hreffst_tl
    \tl_clear:N \l__fake_hrefsnd_tl
    \tl_set:Ne \l__fake_key_tl { #1 / 1 }
    \tl_set:Ne \l__fake_val_tl
      { \prop_item:NV \l__fake_hsnap_prop \l__fake_key_tl }
    \tl_if_empty:NF \l__fake_val_tl
      { \clist_set:NV \l__fake_hcovfst_clist \l__fake_val_tl }
    \tl_set:Ne \l__fake_key_tl { #1 / 2 }
    \tl_set:Ne \l__fake_val_tl
      { \prop_item:NV \l__fake_hsnap_prop \l__fake_key_tl }
    \tl_if_empty:NF \l__fake_val_tl
      { \clist_set:NV \l__fake_hcovsnd_clist \l__fake_val_tl }
    %% Style reference: first cell of the slot whose live entry carries
    %% a width that is not exactly zero; an empty width (default rule width)
%% is a valid reference. Entries the engine has just overwritten with
    %% wd = 0pt (lineless suppression) must not leak their width into
    %% later pair-completion emissions.
    \clist_map_inline:Nn \l__fake_hcovfst_clist
      {
        \tl_if_empty:NT \l__fake_hreffst_tl
          {
            \tl_set:Ne \l__fake_val_tl
              { \__tblr_spec_item:ne { hline } { [#1][##1](1) / wd } }
            \str_if_eq:eeF { \l__fake_val_tl } { 0.0pt }
              {
                \str_if_eq:eeF { \l__fake_val_tl } { 0pt }
                  { \tl_set:Ne \l__fake_hreffst_tl { [#1][##1](1) } }
              }
          }
      }
    \clist_map_inline:Nn \l__fake_hcovsnd_clist
      {
        \tl_if_empty:NT \l__fake_hrefsnd_tl
          {
            \tl_set:Ne \l__fake_val_tl
              { \__tblr_spec_item:ne { hline } { [#1][##1](2) / wd } }
            \str_if_eq:eeF { \l__fake_val_tl } { 0.0pt }
              {
                \str_if_eq:eeF { \l__fake_val_tl } { 0pt }
                  { \tl_set:Ne \l__fake_hrefsnd_tl { [#1][##1](2) } }
              }
          }
      }
  }

%% vline counterpart (cells are rows)
\cs_new_protected:Npn \__fake_vload:n #1
  {
    \clist_clear:N \l__fake_vcovfst_clist
    \clist_clear:N \l__fake_vcovsnd_clist
    \tl_clear:N \l__fake_vreffst_tl
    \tl_clear:N \l__fake_vrefsnd_tl
    \tl_set:Ne \l__fake_key_tl { #1 / 1 }
    \tl_set:Ne \l__fake_val_tl
      { \prop_item:NV \l__fake_vsnap_prop \l__fake_key_tl }
    \tl_if_empty:NF \l__fake_val_tl
      { \clist_set:NV \l__fake_vcovfst_clist \l__fake_val_tl }
    \tl_set:Ne \l__fake_key_tl { #1 / 2 }
    \tl_set:Ne \l__fake_val_tl
      { \prop_item:NV \l__fake_vsnap_prop \l__fake_key_tl }
    \tl_if_empty:NF \l__fake_val_tl
      { \clist_set:NV \l__fake_vcovsnd_clist \l__fake_val_tl }
    \clist_map_inline:Nn \l__fake_vcovfst_clist
      {
        \tl_if_empty:NT \l__fake_vreffst_tl
          {
            \tl_set:Ne \l__fake_val_tl
              { \__tblr_spec_item:ne { vline } { [##1][#1](1) / wd } }
            \str_if_eq:eeF { \l__fake_val_tl } { 0.0pt }
              {
                \str_if_eq:eeF { \l__fake_val_tl } { 0pt }
                  { \tl_set:Ne \l__fake_vreffst_tl { [##1][#1](1) } }
              }
          }
      }
    \clist_map_inline:Nn \l__fake_vcovsnd_clist
      {
        \tl_if_empty:NT \l__fake_vrefsnd_tl
          {
            \tl_set:Ne \l__fake_val_tl
              { \__tblr_spec_item:ne { vline } { [##1][#1](2) / wd } }
            \str_if_eq:eeF { \l__fake_val_tl } { 0.0pt }
              {
                \str_if_eq:eeF { \l__fake_val_tl } { 0pt }
                  { \tl_set:Ne \l__fake_vrefsnd_tl { [##1][#1](2) } }
              }
          }
      }
  }

%% Live slot check (used only by the band-preservation pass): does the
%% LIVE spec carry any entry of stroke #2 at boundary #1?
\cs_new_protected:Npn \__fake_hslot_live_empty:nn #1 #2
  {
    \bool_set_true:N \l__fake_slotempty_bool
    \int_step_inline:nn { \int_use:c { c@colcount } }
      {
        \tl_set:Ne \l__fake_probe_tl
          { \__tblr_spec_item:ne { hline } { [#1][##1](#2) / @dash } }
        \tl_if_empty:NF \l__fake_probe_tl
          { \bool_set_false:N \l__fake_slotempty_bool }
      }
  }

\cs_new_protected:Npn \__fake_vslot_live_empty:nn #1 #2
  {
    \bool_set_true:N \l__fake_slotempty_bool
    \int_step_inline:nn { \int_use:c { c@rowcount } }
      {
        \tl_set:Ne \l__fake_probe_tl
          { \__tblr_spec_item:ne { vline } { [##1][#1](#2) / @dash } }
        \tl_if_empty:NF \l__fake_probe_tl
          { \bool_set_false:N \l__fake_slotempty_bool }
      }
  }

%% =====================================================================
%% Style probing
%% =====================================================================
%% Read the raw style fields of one spec entry key stem
\cs_new_protected:Npn \__fake_read_style:nn #1 #2
  {
    \tl_set:Ne \l__fake_probe_wd_tl
      { \__tblr_spec_item:ne {#1} { #2 / wd } }
    \tl_set:Ne \l__fake_probe_dash_tl
      { \__tblr_spec_item:ne {#1} { #2 / @dash } }
    \tl_set:Ne \l__fake_probe_fg_tl
      { \__tblr_spec_item:ne {#1} { #2 / fg } }
  }

%% \__fake_cell_lineless_test:nn {row}{col}
%% A cell is "lineless" iff neither its top border (hline at row
%% boundary #1, column #2) nor its left border (vline at column
%% boundary #2, row #1) is covered by any stroke. Such cells (e.g. the
%% empty top-left label corner produced by hline{1} = {2-Z} together
%% with vline{1} = {2-Z}) form a no-line region: gutter strokes
%% adjacent to them are suppressed (overwritten with zero width).
\cs_new_protected:Npn \__fake_cell_lineless_test:nn #1 #2
  {
    \bool_set_true:N \l__fake_lineless_bool
    \tl_set:Ne \l__fake_probe_tl
      { \__tblr_spec_item:ne { hline } { [#1][#2](1) / @dash } }
    \tl_if_empty:NF \l__fake_probe_tl
      { \bool_set_false:N \l__fake_lineless_bool }
    \bool_if:NT \l__fake_lineless_bool
      {
        \tl_set:Ne \l__fake_probe_tl
          { \__tblr_spec_item:ne { hline } { [#1][#2](2) / @dash } }
        \tl_if_empty:NF \l__fake_probe_tl
          { \bool_set_false:N \l__fake_lineless_bool }
      }
    \bool_if:NT \l__fake_lineless_bool
      {
        \tl_set:Ne \l__fake_probe_tl
          { \__tblr_spec_item:ne { vline } { [#1][#2](1) / @dash } }
        \tl_if_empty:NF \l__fake_probe_tl
          { \bool_set_false:N \l__fake_lineless_bool }
      }
    \bool_if:NT \l__fake_lineless_bool
      {
        \tl_set:Ne \l__fake_probe_tl
          { \__tblr_spec_item:ne { vline } { [#1][#2](2) / @dash } }
        \tl_if_empty:NF \l__fake_probe_tl
          { \bool_set_false:N \l__fake_lineless_bool }
      }
  }

%% \__fake_hprobe:nn {boundary}{slot}
%% Load the frozen snapshot + covered flag (any slot) + build
%% \l__fake_hopts_tl. The style comes from the preferred slot's first
%% entry when the USER specified that slot, otherwise from the other
%% slot (pair completion: stroke 2 inherits stroke 1's style and vice
%% versa).
\cs_new_protected:Npn \__fake_hprobe:nn #1 #2
  {
    \__fake_hload:n {#1}
    \bool_set:Nn \l__fake_hcovered_bool
      {
        \bool_lazy_or_p:nn
          { ! \clist_if_empty_p:N \l__fake_hcovfst_clist }
          { ! \clist_if_empty_p:N \l__fake_hcovsnd_clist }
      }
    \bool_if:NT \l__fake_hcovered_bool
      {
        \int_compare:nNnTF {#2} = { 2 }
          {
            \clist_if_empty:NTF \l__fake_hcovsnd_clist
              { \__fake_read_style:nn { hline } { \l__fake_hreffst_tl } }
              { \__fake_read_style:nn { hline } { \l__fake_hrefsnd_tl } }
          }
          {
            \clist_if_empty:NTF \l__fake_hcovfst_clist
              { \__fake_read_style:nn { hline } { \l__fake_hrefsnd_tl } }
              { \__fake_read_style:nn { hline } { \l__fake_hreffst_tl } }
          }
        \tl_if_head_eq_meaning:VNTF \l__fake_probe_dash_tl \q__tblr_dash
          { \tl_set:Ne \l__fake_hopts_tl { dash = \tl_tail:N \l__fake_probe_dash_tl } }
          { \tl_set:Ne \l__fake_hopts_tl { text = \tl_tail:N \l__fake_probe_dash_tl } }
        \tl_if_empty:NF \l__fake_probe_wd_tl
          { \tl_put_right:Ne \l__fake_hopts_tl { , \l__fake_probe_wd_tl } }
        \tl_if_empty:NF \l__fake_probe_fg_tl
          { \tl_put_right:Ne \l__fake_hopts_tl { , fg = \l__fake_probe_fg_tl } }
      }
  }

%% \__fake_vprobe:nn {boundary}{slot}: vline counterpart
\cs_new_protected:Npn \__fake_vprobe:nn #1 #2
  {
    \__fake_vload:n {#1}
    \bool_set:Nn \l__fake_vcovered_bool
      {
        \bool_lazy_or_p:nn
          { ! \clist_if_empty_p:N \l__fake_vcovfst_clist }
          { ! \clist_if_empty_p:N \l__fake_vcovsnd_clist }
      }
    \bool_if:NT \l__fake_vcovered_bool
      {
        \int_compare:nNnTF {#2} = { 2 }
          {
            \clist_if_empty:NTF \l__fake_vcovsnd_clist
              { \__fake_read_style:nn { vline } { \l__fake_vreffst_tl } }
              { \__fake_read_style:nn { vline } { \l__fake_vrefsnd_tl } }
          }
          {
            \clist_if_empty:NTF \l__fake_vcovfst_clist
              { \__fake_read_style:nn { vline } { \l__fake_vrefsnd_tl } }
              { \__fake_read_style:nn { vline } { \l__fake_vreffst_tl } }
          }
        \tl_if_head_eq_meaning:VNTF \l__fake_probe_dash_tl \q__tblr_dash
          { \tl_set:Ne \l__fake_vopts_tl { dash = \tl_tail:N \l__fake_probe_dash_tl } }
          { \tl_set:Ne \l__fake_vopts_tl { text = \tl_tail:N \l__fake_probe_dash_tl } }
        \tl_if_empty:NF \l__fake_probe_wd_tl
          { \tl_put_right:Ne \l__fake_vopts_tl { , \l__fake_probe_wd_tl } }
        \tl_if_empty:NF \l__fake_probe_fg_tl
          { \tl_put_right:Ne \l__fake_vopts_tl { , fg = \l__fake_probe_fg_tl } }
      }
  }

%% =====================================================================
%% Span selection, adjacency filtering, intersection, trimming
%% =====================================================================
%% Pick the working covered-cell list for a stroke slot: the preferred
%% slot's list when the user specified that slot, otherwise the other
%% slot's list (pair completion).
\cs_new_protected:Npn \__fake_hpick:n #1
  {
    \int_compare:nNnTF {#1} = { 2 }
      {
        \clist_if_empty:NTF \l__fake_hcovsnd_clist
          { \clist_set_eq:NN \l__fake_huse_clist \l__fake_hcovfst_clist }
          { \clist_set_eq:NN \l__fake_huse_clist \l__fake_hcovsnd_clist }
      }
      {
        \clist_if_empty:NTF \l__fake_hcovfst_clist
          { \clist_set_eq:NN \l__fake_huse_clist \l__fake_hcovsnd_clist }
          { \clist_set_eq:NN \l__fake_huse_clist \l__fake_hcovfst_clist }
      }
  }

\cs_new_protected:Npn \__fake_vpick:n #1
  {
    \int_compare:nNnTF {#1} = { 2 }
      {
        \clist_if_empty:NTF \l__fake_vcovsnd_clist
          { \clist_set_eq:NN \l__fake_vuse_clist \l__fake_vcovfst_clist }
          { \clist_set_eq:NN \l__fake_vuse_clist \l__fake_vcovsnd_clist }
      }
      {
        \clist_if_empty:NTF \l__fake_vcovfst_clist
          { \clist_set_eq:NN \l__fake_vuse_clist \l__fake_vcovsnd_clist }
          { \clist_set_eq:NN \l__fake_vuse_clist \l__fake_vcovfst_clist }
      }
  }

%% Drop cells adjacent to lineless cells: \__fake_hfilter_adj:n {row}
%% removes columns c with a lineless cell (row, c) from the horizontal
%% working list; \__fake_vfilter_adj:n {col} removes rows r with a
%% lineless cell (r, col) from the vertical working list. Applied only
%% to gutter strokes (block borders at fake cuts), never to inner
%% lines or table outer edges.
\cs_new_protected:Npn \__fake_hfilter_adj:n #1
  {
    \clist_clear:N \l__fake_hadj_clist
    \clist_map_inline:Nn \l__fake_huse_clist
      {
        \__fake_cell_lineless_test:nn {#1} {##1}
        \bool_if:NF \l__fake_lineless_bool
          { \clist_put_right:Nn \l__fake_hadj_clist {##1} }
      }
    \clist_set_eq:NN \l__fake_huse_clist \l__fake_hadj_clist
  }

\cs_new_protected:Npn \__fake_vfilter_adj:n #1
  {
    \clist_clear:N \l__fake_vadj_clist
    \clist_map_inline:Nn \l__fake_vuse_clist
      {
        \__fake_cell_lineless_test:nn {##1} {#1}
        \bool_if:NF \l__fake_lineless_bool
          { \clist_put_right:Nn \l__fake_vadj_clist {##1} }
      }
    \clist_set_eq:NN \l__fake_vuse_clist \l__fake_vadj_clist
  }

%% Keep only the cells of the integer span [#1,#2] present in clist
%% #3. Results: \l__fake_range_tl = compact child-index spec of the
%% kept cells ("" when empty; consecutive cells merged into a-b),
%% \l__fake_rs_int / \l__fake_rlast_int = first / last kept cell.
\cs_new_protected:Npn \__fake_span:nnn #1 #2 #3
  {
    \tl_clear:N \l__fake_range_tl
    \int_zero:N \l__fake_rs_int
    \int_zero:N \l__fake_rlast_int
    \int_zero:N \l__fake_runstart_int
    \int_zero:N \l__fake_runend_int
    \bool_set_false:N \l__fake_anyrun_bool
    \int_step_inline:nnnn {#1} {1} {#2}
      {
        \clist_if_in:NnT #3 {##1}
          {
            \bool_if:NTF \l__fake_anyrun_bool
              {
                \int_compare:nNnTF {##1} = { \l__fake_runend_int + 1 }
                  { \int_set:Nn \l__fake_runend_int {##1} }
                  {
                    \__fake_flush_run:
                    \int_set:Nn \l__fake_runstart_int {##1}
                    \int_set:Nn \l__fake_runend_int {##1}
                  }
              }
              {
                \bool_set_true:N \l__fake_anyrun_bool
                \int_set:Nn \l__fake_runstart_int {##1}
                \int_set:Nn \l__fake_runend_int {##1}
                \int_set:Nn \l__fake_rs_int {##1}
              }
            \int_set:Nn \l__fake_rlast_int {##1}
          }
      }
    \__fake_flush_run:
  }

%% Append the current run [runstart, runend] to \l__fake_range_tl
\cs_new_protected:Npn \__fake_flush_run:
  {
    \bool_if:NT \l__fake_anyrun_bool
      {
        \tl_if_empty:NF \l__fake_range_tl
          { \tl_put_right:Nn \l__fake_range_tl { , } }
        \int_compare:nNnTF { \l__fake_runstart_int } = { \l__fake_runend_int }
          { \tl_put_right:Ne \l__fake_range_tl { \int_use:N \l__fake_runstart_int } }
          {
            \tl_put_right:Ne \l__fake_range_tl
              { \int_use:N \l__fake_runstart_int - \int_use:N \l__fake_runend_int }
          }
      }
  }

%% Per-cell endpoint trimming: \__fake_hcell_opt:nnn {cell}{c1}{c2}
%% sets leftpos only on the block's left edge cell (when that edge is
%% a fake column gutter) and rightpos only on the right edge cell.
%% Interior cells get NO position key: they keep the default full
%% extension so adjacent per-column segments overlap across internal
%% vlines. (tabularray writes leftpos/rightpos to EVERY column of a
%% multi-column range, which would trim interior seams and leave
%% white notches where internal vlines cross the hline; hlines must
%% therefore be emitted one column at a time.)
\cs_new_protected:Npn \__fake_hcell_opt:nnn #1 #2 #3
  {
    \tl_clear:N \l__fake_h_opt_tl
    \bool_lazy_and:nnT
      { \int_compare_p:nNn {#1} = {#2} }
      { \int_compare_p:nNn {#2} > { 1 } }
      { \tl_set:Nn \l__fake_h_opt_tl { leftpos = \l__fake_pos_tl } }
    \bool_lazy_and:nnT
      { \int_compare_p:nNn {#1} = {#3} }
      { \int_compare_p:nNn {#3} < { \int_use:c { c@colcount } } }
      {
        \tl_if_empty:NTF \l__fake_h_opt_tl
          { \tl_set:Nn \l__fake_h_opt_tl { rightpos = \l__fake_pos_tl } }
          { \tl_put_right:Nn \l__fake_h_opt_tl { , rightpos = \l__fake_pos_tl } }
      }
  }

%% =====================================================================
%% Fully expanded emission helpers
%% =====================================================================
\cs_new_protected:Npn \__fake_set_hline:nnn #1 #2 #3
  {
    \tl_set_eq:NN \l__fake_use_tl \l__fake_hopts_tl
    \tl_if_empty:NF \l__fake_h_opt_tl
      { \tl_put_right:Ne \l__fake_use_tl { , \l__fake_h_opt_tl } }
    \use:e { \tblr_set_hline:nnnn {#1} {#2} {#3} { \l__fake_use_tl } }
  }

\cs_new_protected:Npn \__fake_set_vline:nnn #1 #2 #3
  {
    \use:e { \tblr_set_vline:nnnn {#1} {#2} {#3} { \l__fake_vopts_tl } }
  }

%% =====================================================================
%% Sub-Grid Block Model Emission Engine
%% =====================================================================
\cs_new_protected:Npn \__fake_emit:
  {
    \bool_lazy_or:nnT
      { ! \clist_if_empty_p:N \g__fake_row_clist }
      { ! \clist_if_empty_p:N \g__fake_col_clist }
      {
        %% 0. Gutter width: public FakeSep key, default 2mm
        %% (tabularray has a single rulesep governing BOTH orientations).
        %% Stroke styles are probed per segment in \__fake_draw_block:nnnn
        %% so that both the existence and the style of fake borders
        %% follow the user's hline{...}/vline{...} specifications.
        \tl_set:Ne \l__fake_sep_tl { \g__fake_sep_tl }
        \tl_if_empty:NT \l__fake_sep_tl
          { \tl_set:Nn \l__fake_sep_tl { 2mm } }
        \__tblr_keys_gput:ne { rulesep } { \l__fake_sep_tl }

        %% 1. Freeze the user's hline/vline coverage per (boundary,
        %%    slot) into the snapshot props BEFORE any engine emission:
        %%    pair-completion and suppression decisions must never read
        %%    back the engine's own writes.
        \prop_clear:N \l__fake_hsnap_prop
        \int_step_inline:nn { \int_use:c { c@rowcount } + 1 }
          {
            \__fake_hsnap_slot:nn {##1} { 1 }
            \__fake_hsnap_slot:nn {##1} { 2 }
          }
        \prop_clear:N \l__fake_vsnap_prop
        \int_step_inline:nn { \int_use:c { c@colcount } + 1 }
          {
            \__fake_vsnap_slot:nn {##1} { 1 }
            \__fake_vsnap_slot:nn {##1} { 2 }
          }

        %% 2. Expand and parse row indices (Z = rowcount, the last row)
        \tl_set:Ne \l_tmpa_tl { \clist_use:Nn \g__fake_row_clist { , } }
        \tl_if_empty:NF \l_tmpa_tl
          {
            \__fake_parse:nnN { \l_tmpa_tl } { \int_use:c { c@rowcount } } \g__fake_row_clist
          }

        %% 3. Expand and parse col indices (Z = colcount, the last column)
        \tl_set:Ne \l_tmpb_tl { \clist_use:Nn \g__fake_col_clist { , } }
        \tl_if_empty:NF \l_tmpb_tl
          {
            \__fake_parse:nnN { \l_tmpb_tl } { \int_use:c { c@colcount } } \g__fake_col_clist
          }

        %% 3.5 Endpoint fraction p = vstroke / (2*vstroke + rulesep).
        %% The vline stroke width is probed from the first fake column
        %% boundary that a vline spec actually covers (0.4pt is
        %% tabularray's own default rule width when the spec sets no wd).
        %% With heterogeneous vline widths the single fraction stays
        %% approximate, exactly as in the previous global-reference design.
        \tl_set:Nn \l__fake_vw_tl { 0.4pt }
        \bool_set_false:N \l__fake_vw_done_bool
        \clist_map_inline:Nn \g__fake_col_clist
          {
            \bool_if:NF \l__fake_vw_done_bool
              {
                \__fake_vprobe:nn {##1} { 1 }
                \bool_if:NT \l__fake_vcovered_bool
                  {
                    \tl_if_empty:NF \l__fake_probe_wd_tl
                      { \tl_set_eq:NN \l__fake_vw_tl \l__fake_probe_wd_tl }
                    \bool_set_true:N \l__fake_vw_done_bool
                  }
              }
          }
        \tl_set:Ne \l__fake_pos_tl
          {
            \fp_eval:n
              {
                \dim_to_fp:n { \l__fake_vw_tl }
                  / \dim_to_fp:n { \l__fake_vw_tl * 2 + \l__fake_sep_tl }
              }
          }

        %% 4. Partition rows into bands: R_cut = sorted unique elements in [2, rowcount]
        \seq_clear:N \l__fake_r_bounds_seq
        \seq_put_right:Nn \l__fake_r_bounds_seq { 1 }
        \clist_map_inline:Nn \g__fake_row_clist
          {
            \int_compare:nNnT {##1} > { 1 }
              {
                \int_compare:nNnT {##1} < { \int_eval:n { \int_use:c { c@rowcount } + 1 } }
                  {
                    \seq_if_in:NnF \l__fake_r_bounds_seq {##1}
                      { \seq_put_right:Nn \l__fake_r_bounds_seq {##1} }
                  }
              }
          }
        \seq_put_right:Ne \l__fake_r_bounds_seq { \int_eval:n { \int_use:c { c@rowcount } + 1 } }
        \seq_sort:Nn \l__fake_r_bounds_seq
          {
            \int_compare:nNnTF {##1} > {##2}
              { \sort_return_swapped: } { \sort_return_same: }
          }

        %% 5. Partition cols into bands: C_cut = sorted unique elements in [2, colcount]
        \seq_clear:N \l__fake_c_bounds_seq
        \seq_put_right:Nn \l__fake_c_bounds_seq { 1 }
        \clist_map_inline:Nn \g__fake_col_clist
          {
            \int_compare:nNnT {##1} > { 1 }
              {
                \int_compare:nNnT {##1} < { \int_eval:n { \int_use:c { c@colcount } + 1 } }
                  {
                    \seq_if_in:NnF \l__fake_c_bounds_seq {##1}
                      { \seq_put_right:Nn \l__fake_c_bounds_seq {##1} }
                  }
              }
          }
        \seq_put_right:Ne \l__fake_c_bounds_seq { \int_eval:n { \int_use:c { c@colcount } + 1 } }
        \seq_sort:Nn \l__fake_c_bounds_seq
          {
            \int_compare:nNnTF {##1} > {##2}
              { \sort_return_swapped: } { \sort_return_same: }
          }

        %% 6. Draw every sub-block Block(p, q) = [r_start, r_end] x [c_start, c_end]
        \int_step_inline:nn { \seq_count:N \l__fake_r_bounds_seq - 1 }
          {
            \int_set:Nn \l__fake_r_start_int { \seq_item:Nn \l__fake_r_bounds_seq {##1} }
            \int_set:Nn \l__fake_r_end_int { \seq_item:Nn \l__fake_r_bounds_seq { ##1 + 1 } - 1 }

            \int_step_inline:nn { \seq_count:N \l__fake_c_bounds_seq - 1 }
              {
                \int_set:Nn \l__fake_c_start_int { \seq_item:Nn \l__fake_c_bounds_seq {####1} }
                \int_set:Nn \l__fake_c_end_int { \seq_item:Nn \l__fake_c_bounds_seq { ####1 + 1 } - 1 }

                \__fake_draw_block:nnnn
                  { \int_use:N \l__fake_r_start_int }
                  { \int_use:N \l__fake_r_end_int }
                  { \int_use:N \l__fake_c_start_int }
                  { \int_use:N \l__fake_c_end_int }
              }
          }

        %% 7. Band preservation: the white separation bands of fake
        %%    rows/columns are a property of FakeRow/FakeCol themselves;
        %%    line specs decide only whether strokes are drawn. For every
        %%    fake cut whose stroke slots carry no LIVE entries at all
        %%    (neither user-written nor engine-emitted), register
        %%    zero-width strokes so the boundary keeps its
        %%    stroke1 + rulesep + stroke2 layout with invisible rules.
        \clist_map_inline:Nn \g__fake_row_clist
          {
            \bool_lazy_and:nnT
              { \int_compare_p:nNn {##1} > { 1 } }
              { \int_compare_p:nNn {##1} < { \int_use:c { c@rowcount } + 1 } }
              {
                \__fake_hslot_live_empty:nn {##1} { 1 }
                \bool_if:NT \l__fake_slotempty_bool
                  { \use:e { \tblr_set_hline:nnnn {##1} { 1 } { - } { wd = 0pt } } }
                \__fake_hslot_live_empty:nn {##1} { 2 }
                \bool_if:NT \l__fake_slotempty_bool
                  { \use:e { \tblr_set_hline:nnnn {##1} { 2 } { - } { wd = 0pt } } }
              }
          }
        \clist_map_inline:Nn \g__fake_col_clist
          {
            \bool_lazy_and:nnT
              { \int_compare_p:nNn {##1} > { 1 } }
              { \int_compare_p:nNn {##1} < { \int_use:c { c@colcount } + 1 } }
              {
                \__fake_vslot_live_empty:nn {##1} { 1 }
                \bool_if:NT \l__fake_slotempty_bool
                  { \use:e { \tblr_set_vline:nnnn {##1} { 1 } { - } { wd = 0pt } } }
                \__fake_vslot_live_empty:nn {##1} { 2 }
                \bool_if:NT \l__fake_slotempty_bool
                  { \use:e { \tblr_set_vline:nnnn {##1} { 2 } { - } { wd = 0pt } } }
              }
          }
      }
  }

%% =====================================================================
%% #1: r_start, #2: r_end, #3: c_start, #4: c_end
%% =====================================================================
%% Each border segment is emitted only over the cells where the line
%% specs have coverage for its stroke slot (own slot first, opposite
%% slot as pair-completion fallback), both taken from the frozen user
%% snapshot. Gutter strokes additionally drop cells adjacent to
%% lineless cells and actively OVERWRITE those cells with zero width,
%% because the user's own native entries (e.g. hline{2-Z}) would
%% otherwise still render there. Styles are inherited from the matched
%% slot entry. The white separation bands themselves are guaranteed by
%% emission step 7.
\cs_new_protected:Npn \__fake_draw_block:nnnn #1 #2 #3 #4
  {
    %% A. Top Border of Block: stroke 1 at the table top edge when the
    %%    block starts at row 1, stroke 2 (below a row gutter)
    %%    otherwise; gutter strokes skip cells below a lineless cell.
    \int_set:Nn \l__fake_slot_int { \int_compare:nNnTF {#1} = { 1 } { 1 } { 2 } }
    \__fake_hprobe:nn {#1} { \l__fake_slot_int }
    \__fake_hpick:n { \l__fake_slot_int }
    \clist_clear:N \l__fake_hbase_clist
    \int_step_inline:nnnn {#3} {1} {#4}
      {
        \clist_if_in:NnT \l__fake_huse_clist {##1}
          { \clist_put_right:Nn \l__fake_hbase_clist {##1} }
      }
    \int_compare:nNnT {#1} > { 1 }
      { \__fake_hfilter_adj:n {#1} }
    \__fake_span:nnn {#3} {#4} \l__fake_huse_clist
    \clist_clear:N \l__fake_hrem_clist
    \clist_map_inline:Nn \l__fake_hbase_clist
      {
        \clist_if_in:NnF \l__fake_huse_clist {##1}
          { \clist_put_right:Nn \l__fake_hrem_clist {##1} }
      }
    \clist_if_empty:NF \l__fake_hrem_clist
      {
        \use:e
          {
            \tblr_set_hline:nnnn {#1} { \int_use:N \l__fake_slot_int }
              { \clist_use:Nn \l__fake_hrem_clist { , } } { wd = 0pt }
          }
      }
    \int_step_inline:nnnn {#3} {1} {#4}
      {
        \clist_if_in:NnT \l__fake_huse_clist {##1}
          {
            \__fake_hcell_opt:nnn {##1} {#3} {#4}
            \__fake_set_hline:nnn {#1} { \int_use:N \l__fake_slot_int } {##1}
          }
      }

    %% B. Bottom Border of Block: stroke 1 of boundary #2+1 (the upper
    %%    stroke of the row gutter below the block, or the table bottom
    %%    edge); gutter strokes skip cells above a lineless cell.
    \int_set:Nn \l__fake_bnd_int { #2 + 1 }
    \__fake_hprobe:nn { \int_use:N \l__fake_bnd_int } { 1 }
    \__fake_hpick:n { 1 }
    \clist_clear:N \l__fake_hbase_clist
    \int_step_inline:nnnn {#3} {1} {#4}
      {
        \clist_if_in:NnT \l__fake_huse_clist {##1}
          { \clist_put_right:Nn \l__fake_hbase_clist {##1} }
      }
    \int_compare:nNnT {#2} < { \int_use:c { c@rowcount } }
      { \__fake_hfilter_adj:n {#2} }
    \__fake_span:nnn {#3} {#4} \l__fake_huse_clist
    \clist_clear:N \l__fake_hrem_clist
    \clist_map_inline:Nn \l__fake_hbase_clist
      {
        \clist_if_in:NnF \l__fake_huse_clist {##1}
          { \clist_put_right:Nn \l__fake_hrem_clist {##1} }
      }
    \clist_if_empty:NF \l__fake_hrem_clist
      {
        \use:e
          {
            \tblr_set_hline:nnnn { \int_use:N \l__fake_bnd_int } { 1 }
              { \clist_use:Nn \l__fake_hrem_clist { , } } { wd = 0pt }
          }
      }
    \int_step_inline:nnnn {#3} {1} {#4}
      {
        \clist_if_in:NnT \l__fake_huse_clist {##1}
          {
            \__fake_hcell_opt:nnn {##1} {#3} {#4}
            \__fake_set_hline:nnn { \int_use:N \l__fake_bnd_int } { 1 } {##1}
          }
      }

    %% C. Inner Horizontal Lines: re-emitted with endpoint trimming at
    %%    fake column boundaries, over each boundary's covered cells.
    \int_step_inline:nnnn { #1 + 1 } { 1 } { #2 }
      {
        \__fake_hprobe:nn {##1} { 1 }
        \__fake_hpick:n { 1 }
        \int_step_inline:nnnn {#3} {1} {#4}
          {
            \clist_if_in:NnT \l__fake_huse_clist {####1}
              {
                \__fake_hcell_opt:nnn {####1} {#3} {#4}
                \__fake_set_hline:nnn {##1} { 1 } {####1}
              }
          }
      }

    %% D. Left Border of Block: stroke 1 at the table left edge when the
    %%    block starts at column 1, stroke 2 (right of a column gutter)
    %%    otherwise; gutter strokes skip cells right of a lineless cell.
    \int_set:Nn \l__fake_slot_int { \int_compare:nNnTF {#3} = { 1 } { 1 } { 2 } }
    \__fake_vprobe:nn {#3} { \l__fake_slot_int }
    \__fake_vpick:n { \l__fake_slot_int }
    \clist_clear:N \l__fake_vbase_clist
    \int_step_inline:nnnn {#1} {1} {#2}
      {
        \clist_if_in:NnT \l__fake_vuse_clist {##1}
          { \clist_put_right:Nn \l__fake_vbase_clist {##1} }
      }
    \int_compare:nNnT {#3} > { 1 }
      { \__fake_vfilter_adj:n {#3} }
    \__fake_span:nnn {#1} {#2} \l__fake_vuse_clist
    \clist_clear:N \l__fake_vrem_clist
    \clist_map_inline:Nn \l__fake_vbase_clist
      {
        \clist_if_in:NnF \l__fake_vuse_clist {##1}
          { \clist_put_right:Nn \l__fake_vrem_clist {##1} }
      }
    \clist_if_empty:NF \l__fake_vrem_clist
      {
        \use:e
          {
            \tblr_set_vline:nnnn {#3} { \int_use:N \l__fake_slot_int }
              { \clist_use:Nn \l__fake_vrem_clist { , } } { wd = 0pt }
          }
      }
    \tl_if_empty:NF \l__fake_range_tl
      { \__fake_set_vline:nnn {#3} { \int_use:N \l__fake_slot_int } { \l__fake_range_tl } }

    %% E. Right Border of Block: stroke 1 of boundary #4+1 (the left
    %%    stroke of the column gutter right of the block, or the table
    %%    right edge); gutter strokes skip cells left of a lineless cell.
    \int_set:Nn \l__fake_bnd_int { #4 + 1 }
    \__fake_vprobe:nn { \int_use:N \l__fake_bnd_int } { 1 }
    \__fake_vpick:n { 1 }
    \clist_clear:N \l__fake_vbase_clist
    \int_step_inline:nnnn {#1} {1} {#2}
      {
        \clist_if_in:NnT \l__fake_vuse_clist {##1}
          { \clist_put_right:Nn \l__fake_vbase_clist {##1} }
      }
    \int_compare:nNnT {#4} < { \int_use:c { c@colcount } }
      { \__fake_vfilter_adj:n {#4} }
    \__fake_span:nnn {#1} {#2} \l__fake_vuse_clist
    \clist_clear:N \l__fake_vrem_clist
    \clist_map_inline:Nn \l__fake_vbase_clist
      {
        \clist_if_in:NnF \l__fake_vuse_clist {##1}
          { \clist_put_right:Nn \l__fake_vrem_clist {##1} }
      }
    \clist_if_empty:NF \l__fake_vrem_clist
      {
        \use:e
          {
            \tblr_set_vline:nnnn { \int_use:N \l__fake_bnd_int } { 1 }
              { \clist_use:Nn \l__fake_vrem_clist { , } } { wd = 0pt }
          }
      }
    \tl_if_empty:NF \l__fake_range_tl
      { \__fake_set_vline:nnn { \int_use:N \l__fake_bnd_int } { 1 } { \l__fake_range_tl } }

    %% F. Inner Vertical Lines: over each boundary's covered rows.
    \int_step_inline:nnnn { #3 + 1 } { 1 } { #4 }
      {
        \__fake_vprobe:nn {##1} { 1 }
        \__fake_vpick:n { 1 }
        \__fake_span:nnn {#1} {#2} \l__fake_vuse_clist
        \tl_if_empty:NF \l__fake_range_tl
          { \__fake_set_vline:nnn {##1} { 1 } { \l__fake_range_tl } }
      }
  }

%% Declare keys: indices + gutter width (FakeSep, default 2mm;
%% tabularray's single rulesep governs both orientations)
\DeclareTblrKeys{ table/inner }
  {
    FakeRow .code:n =
      {
        \clist_put_right:Nn \g__fake_row_clist {#1}
      },
    FakeCol .code:n =
      {
        \clist_put_right:Nn \g__fake_col_clist {#1}
      },
    FakeSep .code:n =
      {
        \tl_gset:Nn \g__fake_sep_tl {#1}
      }
  }

%% Hook into tabularray execution cycle to clear state and emit blocks
\cs_new_protected:Npn \__fake_init:
  {
    \clist_gclear:N \g__fake_row_clist
    \clist_gclear:N \g__fake_col_clist
    \tl_gclear:N \g__fake_sep_tl
  }

\AddToTblrHook { trial/before } { \__fake_init: }

%% Intercept \__tblr_parse_table_spec:n to emit fake row/col blocks
\cs_new_eq:NN \__fake_orig_parse_table_spec:n \__tblr_parse_table_spec:n
\cs_set_protected:Npn \__tblr_parse_table_spec:n #1
  {
    \__fake_orig_parse_table_spec:n {#1}
    \__fake_emit:
  }

\ExplSyntaxOff
```

---

## 7. 验证方法与结果

像素级验证(pdftoppm 渲染 + 逐行/逐列暗像素统计 + 视觉核对):

### 7.1 目标用例 `hline{2-Z}={2pt}, hline{1}={2-Z}{2pt}, vline{2-Z}={1pt}, vline{1}={2-Z}{1pt}, FakeRow={2}, FakeCol={2}`

| 检查项 | 实测结果 | 结论 |
|---|---|---|
| 顶边 | 仅列 2–7 有线(x272 起),列 1 上方 0 px | 部分覆盖规格原样生效 ✓ |
| 左边 | 仅行 2–7 有线,行 1 左侧 0 px | 同上 ✓ |
| 角格 (1,1) | 四周全无线(顶/左无规格,底/右被 R3 抑制) | 开敞标签格 ✓ |
| 行隔离带(边界 2) | 列 2–7 双线(stroke 1+2);列 1 仅下侧单线 | R3 单线抑制 ✓ |
| 列隔离带(列边界 2) | 行 2–7 双线;行 1 仅右侧单线 | R3 单线抑制 ✓ |
| 底边/右边 | 全宽/全高绘制 | `Z`=R+1/C+1 语义 ✓ |
| 块内网格线 | 表头行、表头列、主体全部保留 | ✓ |
| 线色 | 全黑(2pt 横/1pt 竖),无杂色 | 样式继承 ✓ |

### 7.2 全注释用例(四条线规格全部注释,`FakeRow={2}, FakeCol={2}`)

- **零线条**(全表无任何满宽/满高暗线);
- **隔离带保留**:行 1→2 文本间距 52 px(常态 43 + 8.7 ≈ rulesep 2mm),列 1→2 间距 51 px(常态 43.5 + 8)——R1 成立 ✓。

### 7.3 多带用例 `FakeRow={2,4}, FakeCol={5-6}`(线规格同 7.1)

- 9 子块;行切割 2、4 双线,列切割 5、6 双线(其余内线单线);
- 角部同样开敞(顶边不含列 1、左边不含行 1;行隔离带列 1 段仅下侧单线)✓;
- 非切割边界(如列 2)保持普通单线 ✓。

### 7.4 回归对照(历史用例)

`hline{2-Z}={2pt,orange}, vline{2-Z}={1pt,teal}`(无部分覆盖规格):隔离带双笔画均继承橙/青色,无黑色杂线;`hline{3-5}` 部分覆盖仅在覆盖边界绘制。新引擎对旧语义完全兼容。

### 7.5 裸键用例 `hlines, vlines` + `FakeRow={3,5}, FakeCol={2-3,5}, FakeSep=5mm`

- **实测**:12 个独立闭合子块(行带 2/2/3 × 列带 1/1/2/3);5mm 宽隔离带全部为**双侧双线**;其余边界单线;角格(表体留空)闭合成框;(2,2) magenta 正常;无缺口/错位/单侧带。裸键(无 wd 条目)场景在修复避坑第 10 条后完全正常。
