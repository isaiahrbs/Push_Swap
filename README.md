# push_swap

A C program that sorts a list of integers using two stacks and a fixed set of 11 operations, and prints the operations it used.

`42 Lausanne · C · Linux`

## Overview

The program receives integers as arguments, loads them into stack `a`, and must leave them sorted in `a` with `b` empty. It can only use the operations below, and the output is the list of operations, one per line. The goal is to sort with as few operations as possible. Invalid input (non-numbers, values outside `int`, duplicates) prints `Error`.

| Operation | Effect |
|---|---|
| `sa` `sb` `ss` | swap the first two elements of `a`, `b`, or both |
| `pa` `pb` | push the top of one stack onto the other |
| `ra` `rb` `rr` | rotate up: first element becomes last |
| `rra` `rrb` `rrr` | rotate down: last element becomes first |

## Features

- Input as separate arguments (`./push_swap 3 2 1`) or as one quoted string (`./push_swap "3 2 1"`)
- Validation in `proceed_checks`: numeric format, `int` range, duplicates, empty input
- Already sorted input prints nothing
- Hard-coded strategies for 2 to 5 numbers, radix sort above 5

## How it works

**Stacks.** Both stacks are `int` arrays of the input size, stored in `t_stacks` with their current lengths. Index 0 is the top. Each operation in `push.c`, `swap.c`, `rotate.c` and `reverse_rotate.c` shifts the array and prints its name.

**Small inputs** (`sorting_utils.c`):
- 3 numbers: `sort_three` checks the 5 possible unsorted orders and applies at most 2 operations.
- 4 and 5 numbers: rotate the minimum to the top (with `ra` or `rra`), push it to `b`, sort the rest, then push it back.

**Large inputs** (`sorting.c`):
1. `index_stack` replaces every value with its rank (0 to n-1). This removes negative numbers and gaps, so only n distinct small values remain.
2. `radix_sort` runs LSD radix sort in base 2. For each bit, from least to most significant, it goes through stack `a` once: if the bit is 1 it does `ra`, if it is 0 it does `pb`. Then it pushes everything back with `pa`.
3. After the last bit, `a` is sorted.

Radix sort is simple and predictable: the number of operations depends only on the input size, not on the order of the values.

## Measured operation counts

Measured on random inputs (30 runs per size) and checked with a small script that replays the operations:

| Input size | Operations |
|---|---|
| 3 | at most 2 |
| 5 | at most 14 (average 9) |
| 100 | 1084 |
| 500 | 6784 |

## Build & run

```sh
make            # builds libft, then push_swap
make clean
make fclean
make re
```

```sh
$ ./push_swap 2 1 3
sa
$ ./push_swap 3 2 1
sa
rra
$ ./push_swap 1 2 3
$ ./push_swap 1 1
Error
$ ARG=$(shuf -i 1-1000 -n 100 | tr '\n' ' '); ./push_swap $ARG | wc -l
1084
```

## Project structure

```
Push_Swap/
├── Makefile
├── inc/push_swap.h
├── res/
│   ├── main.c
│   ├── proceed_checks.c, input_check*.c   input validation
│   ├── init_stacks.c                       parse arguments into stack a
│   ├── push.c, swap.c, rotate.c, reverse_rotate.c
│   ├── sorting.c                           index_stack, radix_sort
│   └── sorting_utils.c                     sort_two ... sort_five
└── libraries/libft/                        my Libft
```

## What I learned

- Turning values into ranks first makes a sorting problem much simpler (no negatives, no gaps).
- Binary radix sort maps well onto two stacks: one pass per bit, with `pb` and `ra` as the two buckets.
- Validating all input in a separate pass before building the stacks, and checking overflow with `long` before converting to `int`.
- Radix sort is easy to reason about but not the lowest operation count for 500 numbers. A cost-based "turk" style algorithm would do better.
