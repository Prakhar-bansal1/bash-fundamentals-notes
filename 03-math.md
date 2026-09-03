# 03 — Basic Math

## Why you need `expr`

```bash
expr 10 + 1
```
Plain arithmetic like `10 + 1` isn't evaluated by Bash on its own — `expr` is required to compute it.

## The asterisk problem

```bash
expr 10 * 2
```
This fails. `*` is a **shell wildcard** — before `expr` even runs, Bash tries to expand it into a list of filenames in the current directory (this is called *globbing*), which breaks the expression.

```bash
expr 10 \* 2
```
Escaping it with `\` stops Bash from expanding it, so `expr` receives a literal `*` and correctly outputs `20`.

## Using variables in expr

```bash
mynum=10
expr $mynum + 2
```
Output: `12`.
