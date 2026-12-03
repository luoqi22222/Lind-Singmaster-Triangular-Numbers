# Triangular numbers in the Lind–Singmaster family

**Among the first 1,000 terms, only 3003 is triangular.** The question for larger indices remains unresolved here. This repository contains a computational verification and a research draft for independent review.

[English research notes (PDF)](research-notes-en.pdf) · [中文证明稿 (PDF)](research-notes-zh.pdf) · [999 certificates](certificates.tsv) · [Python verifier](verify.py) · [中文说明](#中文说明)

## The question

Take $F_0=0$, $F_1=1$ and $F_{n+2}=F_{n+1}+F_n$. For $i\ge 1$, set

$$
B_i=\binom{F_{2i+2}F_{2i+3}}{F_{2i}F_{2i+3}}.
$$

The first term is $B_1=\binom{15}{5}=3003=1+2+\cdots+77$. Can another term be a sum of consecutive integers starting at 1? David Singmaster discussed this question in [*Repeated Binomial Coefficients and Fibonacci Numbers* (1975), p. 297](https://www.fq.math.ca/Scanned/13-4/singmaster.pdf#page=3).

## How to check one term

A positive integer $B$ is triangular exactly when $8B+1$ is a square. For the second term, Lucas's theorem gives

$$
B_2=\binom{104}{39}\equiv \binom{8}{3}\equiv 4\pmod{13}.
$$

Thus $8B_2+1$ leaves remainder 7 modulo 13. The possible square remainders are 0, 1, 3, 4, 9, 10 and 12. This rules out $B_2$.

Each row of [the table](certificates.tsv) records an index $i$, an odd prime $p$, the residue of $B_i$ and the residue of $D_i=8B_i+1$. For each index from 2 through 1,000, the verifier reconstructs the proposed prime, checks primality with FLINT, computes the residues using Lucas's theorem and verifies

$$
D_i^{(p-1)/2}\equiv -1\pmod p.
$$

The table uses decimal integers. Open it as plain text to preserve every digit.

## Reproduce the computation

Download the repository and run these commands from its root. The tested environment used Python 3.12.6 and python-flint 0.9.0.

```sh
python -m pip install -r requirements.txt
python verify.py --quick
python verify.py
```

The quick run checks nine selected certificates. The full run checks all 999 and compares each result with the table. Use `python verify.py --workers 2` to limit parallelism. A successful full run ends with

```text
Verified all 999 certificates. Only index 1 is triangular among indices 1 to 1000.
```

## What needs review

Pages 2–6 of the [English draft](research-notes-en.pdf) present an argument that any fixed finite set of primes, even with arbitrary powers and products, rules out a proportion of terms tending to zero by square-residue tests. Page 7 gives a conditional exclusion criterion for 13 index classes modulo 102. It requires $F_{2i+2}^2-5$ to be prime. The code checks the classes and examples. The general arguments require separate mathematical review.

OpenAI Codex generated the initial mathematical arguments, draft and verification code. The results have not undergone independent peer review. No claim of priority is made. Reports of errors, relevant prior work and independent computations are welcome. Please give a page and formula, or the index and prime for a computational discrepancy.

## 中文说明

第一项 $3003=1+2+\cdots+77$ 是三角数。第 2 至 1000 项都有可复算的排除证据。更大下标的情形仍待研究。

- [英文证明稿](research-notes-en.pdf)与[中文证明稿](research-notes-zh.pdf)的章节逐页对应。第 1 页讲逐项核验，第 2 至 6 页讨论固定素数检验的局限，第 7 页给出带素性条件的判据。
- [逐项证据表](certificates.tsv)依次列出下标、素数、组合数的余数和该组合数乘 8 再加 1 的余数。请用纯文本方式打开，避免超长整数被截断。
- 下载仓库后，在项目文件夹中按上面的命令安装依赖。运行 `python verify.py --quick` 可抽查 9 项，运行 `python verify.py` 可核验全部 999 条证据。

初始推导、文稿和核验代码由 OpenAI Codex 生成。本文尚未经过独立同行评审，也未确认成果的首创性。欢迎指出具体页码、公式或计算下标，并提供相关文献。
