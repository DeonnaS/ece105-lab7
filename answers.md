# Lab 7: answers

Your name:

For each issue, fill in Reproduce to Confirm **before** you change any code. Then fix it and test it.

## Issue 3: report.py crashes

- Reproduce (the command, and the last line it printed):
- Where (the lowest frame: file, line, and the code on that line):
- Hypothesis (one sentence):
- Confirm (an experiment of 1 to 3 lines, and what it printed):
- Fix (the line before, and after; which file?):
- Test (its name; it failed before the fix, and passes after):

## Issue 4: the sphere crashes on [0, 10]

- Reproduce (the command, and the last line it printed):
   I ran python pso_v3.py sphere 2 20 0 10 100. The program crashed with ZeroDivisionError: division by zero.
- Where (the lowest frame: file, line, and the code on that line):
   The error occurred in pso_v3.py, line 126, inside the pso_solve() function.

The line causing the error was:

if (old - history[-1]) / old < tol:
- Hypothesis (one sentence): why is the number you divide by exactly 0?
   The optimizer reached an exact fitness value of 0.0. After 20 iterations, the early stopping code tried to divide by that value, causing the crash.
- Confirm (an experiment of 1 to 3 lines, and what it printed):
   I temporarily changed patience=20 to patience=1000 to disable early stopping during the 100-iteration run.

I also added:

print("Fitness history:", history)

The history showed repeated 0.0 values. This confirmed that the optimizer could reach an exact zero and continue running.
- Fix (the line before, and after):
   In pso_v3.py, I changed:

if (old - history[-1]) / old < tol:

to:

if old == 0.0 or (old - history[-1]) / old < tol:

This prevents division by zero while allowing the optimizer to stop early.
- Test (its name; it failed before the fix, and passes after):
   I added test_sphere_early_stop_at_zero() to test_pso_v3.py.

Before the fix, the test failed with ZeroDivisionError, while the other six tests passed.

After the fix, all seven tests passed.
## Issue 5: Rastrigin's answer is wrong

- Reproduce (the command, and what it printed):
   I ran `python pso_v3.py rastrigin 2 20 -5.12 5.12 100`. The optimizer gave an incorrect result because the Rastrigin function was not calculating all coordinates.
- Expected (what, and why):
   The problem was in the `rastrigin()` function inside `pso_v3.py`. The calculation used `range(n - 1)` instead of `range(n)`.
- Hypothesis (one sentence): is the swarm stuck, or is something else wrong?
   The Rastrigin function was skipping the last coordinate when calculating the fitness value.
- Confirm (an experiment of 1 to 3 lines, and what it printed):
   I tested the function directly using two known points:

- `rastrigin([0.0, 0.0])` returned `10.0`, but the correct result was `0.0`.
- `rastrigin([1.0, 1.0])` returned `11.0`, but the correct result was `2.0`.

This confirmed that the mathematical function itself was incorrect, rather than the swarm simply getting stuck.
- Fix (the line before, and after):
   In `pso_v3.py`, I changed:

```python
range(n - 1)
```

to:

```python
range(n)
```
- Test (its name; it failed before the fix, and passes after):
I added `test_rastrigin()` to `test_pso_v3.py`.

Before the fix, pytest showed 1 failed and 7 passed.

After the fix, all 8 tests passed.

## Three questions

1. Issue 3's bug was in `pso_v3.py` from the start, yet every run and all five of Wednesday's tests
   passed. Why?
         The original five tests did not call the `get_pbest()` method. The bug was always there, but the tests did not cover that part of the code. When `report.py` called `get_pbest()`, the error finally appeared.
2. Issue 4: how can the best value be exactly 0.0? Why does the same run on [-10, 10] never crash?
   A particle can move past the lower boundary, and Python moves it back to exactly zero. If both coordinates become zero, the sphere function returns zero.
3. Issue 5: the user guessed a local minimum. What showed that the swarm was not stuck?
