# Root concavity of elementary-symmetric sums — AIM 939

本仓库是一篇署名 **Puniru**、包含详细证明的研究短文。研究对象为

$$
F_a(x)=\sum_{k=0}^{p}a_k\sigma_k(x),\qquad 1\le p\le n,
$$

其中系数非负且不全为零，变量位于严格正正交锥；即使最高系数为零，也始终保留指数 $1/p$。

## 证明了什么

1. **系数充要条件**：$F_a^{1/p}$ 凹，当且仅当 $c_k=\binom nk a_k/\binom pk$ 无内部零且满足相邻对数凹不等式。
2. **准确阶数范围**：对每个固定的 $(n,p)$，对所有上述系数，“对角根凹性推出全局根凹性”成立，当且仅当 $p\le3$。
3. **所有高次的显式反例**：对每个 $n\ge p\ge4$，给出满次数、系数均为严格正有理数的反例族。

## 文件

- [paper.pdf](paper.pdf)：英文研究短文及完整证明，包含自包含的充分性证明附录。
- [paper.tex](paper.tex)：对应 LaTeX 源码，参考文献内置，无须另取 `.bib` 文件。

## 与已有工作的关系

四次基础反例来自 [Myeongjin Kang](https://mathdb.com/pdf/2610.00776v1)，二次情形由 [Xavier Lachaume](https://arxiv.org/abs/1712.10327v1) 解决。系数条件的充分性及 Lorentzian 刻画是 [Brändén–Huh 理论](https://arxiv.org/abs/1902.03719v8) 的直接应用；附录的谱方法也有既有理论背景。本文重点是此对称族的显式系数刻画、三次情形及锐阈值、从已知四次种子得到的统一满次数反例族。未作全球首次或首次反驳原猜想的断言。

## 验证状态

数学探索、写作、文献核查及证明审计使用了 AI 辅助。另设代理角色重建证明，并进行了精确代数检查；这不构成外部同行评审。**本版本尚未经过 Lean 形式化验证。** 论文证明不依赖数值搜索。

欢迎通过 GitHub issue 指出错误、补充先行文献，或讨论形式化。

## 编译

使用 Tectonic：

```sh
tectonic paper.tex
```

或使用常规 LaTeX 安装：

```sh
pdflatex paper.tex
pdflatex paper.tex
```

Version 1.0 · 2026-12-11

## English summary

This note gives a coefficient criterion for root concavity of nonnegative elementary-symmetric sums, including zero-coefficient and lower-actual-degree cases. It determines the universal diagonal-to-global implication exactly: it holds for all allowed coefficients if and only if $p\le3$. For every $n\ge p\ge4$, an explicit full-degree counterexample family has strictly positive rational coefficients. The quartic seed is due to Kang, and Lorentzian sufficiency follows from existing theory. The note includes detailed proofs and a self-contained spectral appendix. It is AI-assisted research, has not undergone external peer review, and is not Lean-verified.
