---
title: "Tabularray FakeRow and FakeCol Sub-Grid Block Model"
subtitle: "Sub-Grid Block Model — Specification & Implementation"
date: 2026-08-25
lang: en-US
keywords: [LaTeX, tabularray, FakeRow, FakeCol, sub-grid, Cayley table]
---

# Tabularray FakeRow and FakeCol Sub-Grid Block Model — Specification & Implementation

> **Abstract** — This document records, from a global viewpoint, the complete **requirements specification, decision semantics, implementation architecture, and verification results** of the `FakeRow`/`FakeCol` mechanism in `tabularray`.
>
> | Item | Value |
> |---|---|
> | Implementation vehicle | shared engine `tblr-fake.tex` (included by `mwe.tex` and `test1`–`test5.tex` via `\input`) |
> | Dependencies | `tabularray`, `xcolor` (verified on TeX Live 2026) |
> | Verification method | `pdftoppm` rendering + per-row/per-column dark-pixel statistics + visual inspection |
> | Document status | Synchronized with the current implementation in `mwe.tex` |

## Contents

- [0. Requirements Specification (Semantic Master Rules)](#0-requirements-specification-semantic-master-rules)
- [1. Visual Target and Geometric Definitions](#1-visual-target-and-geometric-definitions)
- [2. Tabularray Underlying Geometry and the Spec Library](#2-tabularray-underlying-geometry-and-the-spec-library)
- [3. Implementation Architecture (Five-Stage Pipeline)](#3-implementation-architecture-five-stage-pipeline)
- [4. Sub-Grid Block Drawing Rules](#4-sub-grid-block-drawing-rules)
- [5. Key Implementation Notes and Pitfall Log](#5-key-implementation-notes-and-pitfall-log)
- [6. Full Implementation Source (`mwe.tex`)](#6-full-implementation-source-mwetex)
- [7. Verification Method and Results](#7-verification-method-and-results)

## 0. Requirements Specification (Semantic Master Rules)

Three orthogonal rules constitute the entire behavior:

| # | Rule | Meaning |
|---|---|---|
| **R1 Gutters are preserved unconditionally** | `FakeRow`/`FakeCol` defines pure-white isolation gutters (Gutter); their existence is **independent of the line specs** — the line specs only decide "whether a line is drawn". A cutting boundary not covered by any stroke is held in place by two zero-width strokes, preserving the `stroke1 + rulesep + stroke2` geometric layout |
| **R2 Strokes follow the spec per cell** | Whether each stroke (boundary × stroke slot × cell) is drawn, over which cells, and in which style is decided entirely by the `hline{...}`/`vline{...}` specs; when stroke 2 is not specified individually, it inherits stroke 1's coverage and style as pair completion (and vice versa); `text={}` (explicit line removal) writes nothing and is judged as not covered |
| **R3 Suppression in lineless regions** | If a cell's **top and left edges both have no coverage whatsoever** ⇒ the cell is "lineless"; the gutter strokes adjacent to it are **not drawn** (suppressed by a zero-width overwrite that cancels the user's native entries, e.g. the `hline{2-Z}` entries on that cell) |

**Typical configuration** (the three-zone open-corner layout "header row + header column + body", matching the target sketch):

```latex
hline{2-Z} = {2pt}, hline{1} = {2-Z}{2pt},   % top edge starts at column 2; above column 1 stays open
vline{2-Z} = {1pt}, vline{1} = {2-Z}{1pt},   % left edge starts at row 2; left of row 1 stays open
FakeRow = {2}, FakeCol = {2},
```

By R3: corner cell (1,1) has neither top nor left covered ⇒ lineless ⇒ its bottom and right gutter strokes are suppressed ⇒ no lines at all around the corner; the adjacent gutters keep only the single line on the framed side.

---

## 1. Visual Target and Geometric Definitions

In mathematical tables such as Cayley group multiplication tables and coset decompositions, the visual target of `FakeRow` and `FakeCol` is: **insert a full-width/full-height pure-white isolation gutter at the specified fake row and fake column, cutting the entire table into several sub-grid blocks that are geometrically fully independent and closed; the gutters and their intersection regions are 100% pure white and open, with no line segments crossing them; every sub-block has a complete four-sided border, and in-block grid lines are kept as usual; the top-left label cell is open on all four sides (per R3).**

```text
        (open      ┌──────────────────┐
          corner)  │ e │ e  r  r² f …  │   ← header row (row band 1)
                  ├─gutter────────────┤
                  │ e │ e             │
                  │ r │ r   body 6×6  │   ← row band 2 (body)
                  │ ⋮ │ ⋮             │
                  └───┴───────────────┘
                    ↑gutter↑
```

Let the table have $R$ rows and $C$ columns in total:
- `FakeRow` parses to cutting points $R_{cut} \subseteq [2, R]$, with row bands $B_1 = [1, i_1-1], \dots, B_{m+1} = [i_m, R]$;
- `FakeCol` parses to cutting points $C_{cut} \subseteq [2, C]$, with column bands $K_1, \dots, K_{n+1}$ likewise;
- each pair of bands $(B_p, K_q)$ determines a sub-block $\text{Block}(p,q) = [r_1,r_2] \times [c_1,c_2]$, partitioning the whole table into $(m{+}1)(n{+}1)$ blocks.

---

## 2. Tabularray Underlying Geometry and the Spec Library

### 2.1 The Double-Stroke and Rulesep Gutter Generation Mechanism

When a double line (stroke 1 and stroke 2) is set at boundary $i$, the underlying layout is:

```text
bottom of row i-1 ══════ stroke 1 ══════   ← bottom edge of the upper block
             (blank band of rulesep height) ← horizontal gutter
top of row i     ══════ stroke 2 ══════   ← top edge of the lower block
```

Column boundary $j$ is analogous. `inner/rulesep` is a single global property (tabularray.sty lines 7198/7427), shared by horizontal and vertical; **a boundary retains rulesep only when two strokes are actually registered there** (`@hline-count` is incremented only by real `set_hline` calls; boundary height = Σstrokes + rulesep×(n−1), and the height is 0 when n=0) — this is exactly the basis on which R1 implements the pure-white gutter via "zero-width stroke placeholders".

### 2.2 Spec Library Key Layout and the Coverage Marker

Line specs are stored per key in the tl variables `g__tblr_spec_<level>_<spec>_<key>_tl`; the key layout is unified in both orientations as `[row index][column index](stroke)`:
- **hline entries**: `[boundary][column](stroke)` (written by `\__tblr_set_hline_option:nnn`);
- **vline entries**: `[row][boundary](stroke)` (written by `\__tblr_set_vline_cmd:n`, with row as the first index).

**The coverage marker is "non-empty `@dash`"**: `\tblr_set_hline/vline` always writes `@dash` into every covered entry (`dash=solid` is a forced default), whereas `wd`/`fg` are written only when the user sets them explicitly; `text={}` takes the early-exit branch, writes nothing, and is naturally judged as not covered.

### 2.3 The Value of `Z`

`hline{...}` boundary indices are parsed with `rowcount+1` as the total ⇒ `Z = rowcount+1` (bottom edge); likewise `vline{...}` gives `Z = colcount+1` (right edge). Meanwhile, the column indices of `hline{i} = {columns}{style}` (row indices for vline) are parsed with `colcount`/`rowcount` as the total ⇒ `Z` = last column/last row. Therefore:
- `hline{2-Z}` / `vline{2-Z}`: cover boundaries $2..R{+}1$ / $2..C{+}1$ (including the bottom/right edges, excluding the top/left edges);
- `hline{1} = {2-Z}{2pt}`: top edge only over columns $2..C$ (open above column 1);
- `vline{1} = {2-Z}{1pt}`: left edge only over rows $2..R$ (open to the left of row 1).

---

## 3. Implementation Architecture (Five-Stage Pipeline)

```text
Key-parsing stage: FakeRow/FakeCol/FakeSep only collect specs (clist/tl)
            hline{...}/vline{...} are written natively into the spec
            library by tabularray
      │
\__tblr_parse_table_spec:n (wrapped) triggers \__fake_emit at its end:
      │
 0  FakeSep → global rulesep write
 1  [User-coverage snapshot] For each (boundary, stroke slot), scan the
    spec library @dash and freeze it into a prop (key "boundary/slot" →
    list of covered cells) — from here on, every slot decision (own slot
    vs fallback) reads only the snapshot, never re-reading the engine's
    own writes
 2/3 Parse the FakeRow/FakeCol indices (built-in child parser)
 3.5 Endpoint ratio p = vstroke/(2·vstroke+rulesep) (the vline width is
    taken from the first covered fake-column boundary, falling back to
    0.4pt when no wd is present)
 4/5 Row/column band partition (sort + dedupe)
 6  Per-block \__fake_draw_block:nnnn: emission of the six segment
      classes A–F
      Each segment: probe (snapshot + style) → slot choice (own slot /
      opposite-slot fallback) → span intersection
      → (gutter strokes) lineless-neighbor filtering → emit + zero-width
        overwrite of suppressed cells
 7  [Gutter fallback] For fake cutting boundaries with no LIVE entry at
    all, register two zero-width strokes → pure-white gutter (R1)
```

**Key state**:

| Variable family | Purpose |
|---|---|
| `\l__fake_hsnap_prop` / `\l__fake_vsnap_prop` | user-coverage snapshot (key "boundary/slot" → cell list) |
| `\l__fake_hcovfst/snd_clist`, `\l__fake_vcovfst/snd_clist` | covered cells of the two slots at the current boundary (loaded from the snapshot) |
| `\l__fake_href{fst,snd}_tl`, v-family | style-reference key stem (first cell, **skipping zero-width entries**) |
| `\l__fake_huse/vuse_clist` | working list of the chosen slot (before/after filtering) |
| `\l__fake_hbase/vbase_clist`, `\l__fake_hrem/vrem_clist` | intersection base set / suppressed cells (zero-width overwrite targets) |
| `\l__fake_range_tl`, `\l__fake_rs/rlast_int` | compact emission range and its first/last cells |

---

## 4. Sub-Grid Block Drawing Rules

For any sub-block $\text{Block}(p,q) = [r_1,r_2] \times [c_1,c_2]$, six segment classes:

| Segment | Boundary | Stroke | Slot chosen | Draw range | Neighbor suppression |
|---|---|---|---|---|---|
| A top border | $r_1$ | $r_1{=}1$: stroke 1 (table top); otherwise stroke 2 (lower stroke of the row gutter) | the slot matching its own stroke | slot coverage ∩ $[c_1,c_2]$ | if $r_1{>}1$, filter by row $r_1$ |
| B bottom border | $r_2{+}1$ | stroke 1 | 1 (if empty, fall back to slot 2) | same as above | if $r_2{<}R$, filter by row $r_2$ |
| C in-block horizontal | $i \in [r_1{+}1, r_2]$ | stroke 1 | 1 (if empty, fallback) | per-boundary intersection | none |
| D left border | $c_1$ | $c_1{=}1$: stroke 1 (table left); otherwise stroke 2 (right stroke of the column gutter) | the slot matching its own stroke | slot coverage ∩ $[r_1,r_2]$ (cells are rows) | if $c_1{>}1$, filter by column $c_1$ |
| E right border | $c_2{+}1$ | stroke 1 | 1 (if empty, fallback) | same as above | if $c_2{<}C$, filter by column $c_2$ |
| F in-block vertical | $j \in [c_1{+}1, c_2]$ | stroke 1 | 1 (if empty, fallback) | per-boundary intersection | none |

- **Intersection**: consecutive cells merge into `a-b`; discrete cells are joined by commas; if the intersection is empty, the whole segment is skipped (partial-coverage specs take effect as-is, R2).
- **Neighbor suppression (R3)**: after gutter strokes (A/B/D/E) are filtered, each removed cell is **zero-width overwritten** with `{wd = 0pt}` — the overwrite must be done actively, otherwise the user's native entries (e.g. `hline{2-Z}`) would still render by themselves.
- **Style inheritance**: take `wd/@dash/fg` from the first **non-zero-width** entry of the chosen slot (the dash/text item always exists; wd/fg are appended as read); zero-width entries must not serve as style sources (otherwise 0pt leaks into the whole segment).
- **Endpoint trimming**: leftpos/rightpos are applied only to range endpoints that coincide with sub-block edges (i.e. fake-column gutters); endpoints shortened by a spec keep the default full extension, closing corners tightly against the ordinary vline at that place.

---

## 5. Key Implementation Notes and Pitfall Log

1. **You must use the built-in parser + argument expansion**: `\exp_args:NV \__tblr_child_parse:ne #1 {#2}` + `\__tblr_child_map_inline:n`; `#1` must be expanded beforehand, otherwise the parser silently returns an empty list.
2. **Drawing arguments are passed fully expanded**: the arguments of `\tblr_set_hline:nnnn`/`vline` are passed through `\use:e` for wholesale expansion.
3. **Timing**: the key-parsing stage only collects; emission happens uniformly at the end of the wrapped `\__tblr_parse_table_spec:n` (by then the row/column counts are known).
4. **Snapshot against self-pollution**: the emission order lets same-slot entries of already-drawn blocks (pair-completed stroke 2) pollute the "own slot / fallback" decision of later blocks — every slot decision must read the snapshot frozen before emission (step 1), never the LIVE spec.
5. **Zero-width overwrites suppress native entries**: R3 suppression must actively overwrite the suppressed cells with `wd=0pt`; and the style-reference selection must **skip zero-width entries**, to keep 0pt from leaking into inheritance.
6. **int registers do not expand themselves**: integer variables such as the stroke slot, when passed into `\tblr_set_hline:nnnn`, must be wrapped in `\int_use:N`; otherwise tabularray stores the bare control sequence into key names, the write lands on garbage keys (`(⟨cs⟩)`), and the entry is silently lost.
7. **prop values must be expanded before storing**: the result of `\clist_use:Nn` must be expanded via `\tl_set:Ne` and then stored with `\prop_put:NnV`; passing it directly as n-type stores unexpanded tokens.
8. **expl3 names must not embed digits**: `hcov1_clist` is illegal (digits truncate the control-sequence name); use `fst/snd`.

9. **leftpos/rightpos leakage on multi-column ranges**: `\__tblr_set_hline_cmd:n` writes leftpos/rightpos to **every column** of a multi-column range (not only the first and last). If the block's column range is passed wholesale as `leftpos = p, rightpos = p`, interior columns get both ends trimmed too, leaving a ≈ `vwd×(1−p)` white gap at crossings with interior vlines (the stroke 1 gap is usually covered by the vline's belowpos and stays invisible; at stroke 2 it is exposed). **Fix**: emit horizontal lines column by column; the `p` trimming is applied only to the block's left/right edge columns (`\__fake_hcell_opt:nnn`); no pos keys at all are written for interior columns (default full extension, so adjacent column segments overlap on the vline into a solid line).

10. **Entries without wd and the `text=` no-op**: bare `hlines, vlines` (or specs that only set fg/dash) write no `wd` entry (the line width is supplied by the renderer's 0.4pt default). If the style-reference scan insisted on "wd non-empty" before accepting an entry, the references for such specs would all come up empty, the dash read would be empty → the `text = ` branch → `\tblr_set_hline/vline` hits the "if text is empty, do nothing" early exit, and **all engine emissions silently fail** (typical symptom: the gutter keeps only the single stroke-1 line on one side). **Fix**: the reference scan rejects only entries that are exactly `0pt`/`0.0pt` (zero-width suppression overwrites) and **accepts entries whose wd is empty**.

---

## 6. Full Implementation Source (`mwe.tex`)

The following source is the complete `mwe.tex` as it was before the engine extraction (historical snapshot); the engine (the `\ExplSyntaxOn`…`\ExplSyntaxOff` section) now lives verbatim in `tblr-fake.tex`, included by each file via `\input{tblr-fake.tex}`:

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

## 7. Verification Method and Results

Pixel-level verification (pdftoppm rendering + per-row/per-column dark-pixel statistics + visual inspection):

### 7.1 Target use case `hline{2-Z}={2pt}, hline{1}={2-Z}{2pt}, vline{2-Z}={1pt}, vline{1}={2-Z}{1pt}, FakeRow={2}, FakeCol={2}`

| Check | Measured result | Conclusion |
|---|---|---|
| Top edge | line only over columns 2–7 (from x=272); 0 px above column 1 | partial-coverage spec takes effect as-is ✓ |
| Left edge | line only over rows 2–7; 0 px to the left of row 1 | same ✓ |
| Corner cell (1,1) | no lines on any side (no top/left spec; bottom/right suppressed by R3) | open label cell ✓ |
| Row gutter (boundary 2) | double line over columns 2–7 (stroke 1+2); column 1 only a single lower line | R3 single-line suppression ✓ |
| Column gutter (column boundary 2) | double line over rows 2–7; row 1 only a single right line | R3 single-line suppression ✓ |
| Bottom/right edges | drawn full width / full height | `Z`=R+1/C+1 semantics ✓ |
| In-block grid lines | header row, header column, and body all preserved | ✓ |
| Line color | all black (2pt horizontal / 1pt vertical), no stray colors | style inheritance ✓ |

### 7.2 All-commented use case (all four line specs commented out, `FakeRow={2}, FakeCol={2}`)

- **Zero lines** (no full-width/full-height dark line anywhere in the table);
- **Gutters retained**: row 1→2 text spacing 52 px (normal 43 + 8.7 ≈ rulesep 2 mm), column 1→2 spacing 51 px (normal 43.5 + 8) — R1 holds ✓.

### 7.3 Multi-band use case `FakeRow={2,4}, FakeCol={5-6}` (line specs as in 7.1)

- 9 sub-blocks; row cuts 2 and 4 are double lines, column cuts 5 and 6 are double lines (all other inner lines single);
- the corners are equally open (top edge excludes column 1, left edge excludes row 1; the column-1 segment of the row gutter keeps only the single lower line) ✓;
- non-cutting boundaries (e.g. column 2) keep ordinary single lines ✓.

### 7.4 Regression comparison (historical use cases)

`hline{2-Z}={2pt,orange}, vline{2-Z}={1pt,teal}` (no partial-coverage specs): both gutter strokes inherit the orange/teal colors with no stray black lines; `hline{3-5}` partial coverage draws only on the covered boundaries. The new engine is fully compatible with the old semantics.

### 7.5 Bare-key use case `hlines, vlines` + `FakeRow={3,5}, FakeCol={2-3,5}, FakeSep=5mm`

- **Measured**: 12 independent closed sub-blocks (row bands 2/2/3 × column bands 1/1/2/3); all 5 mm-wide gutters are **double-sided double lines**; all other boundaries single lines; the corner cells (body left empty) close into frames; (2,2) magenta normal; no gaps, misalignment, or one-sided bands. The bare-key scenario (no wd entries) works completely after the fix in pitfall item 10.
