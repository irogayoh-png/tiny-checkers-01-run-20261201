# Tiny checkers engine (MIT): negamax + alpha-beta + TT + killer/history,
# quiescence through forced captures, iterative deepening on a fixed node
# budget. English draughts, OpenSpiel dialect. Deterministic: no clock,
# no unseeded randomness. Plays the env at MAKEFUN_ENV_URL.
[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![python](https://img.shields.io/badge/python-3.13-blue)](https://www.python.org/)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A checkers engine in under 4 KB of Python for the
[make.fun bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201):
the strongest checkers engine in 4 KB of Python, 1 December 2026.

`main.py` is the whole engine: bitboards, negamax with alpha-beta, a
transposition table, killer and history move ordering, quiescence through
every forced capture, and iterative deepening sized by a fixed node count
(never a clock), so a replay plays the same moves. Standard library only.
