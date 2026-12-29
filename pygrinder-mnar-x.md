# What does this PR do?

Before: `mnar_x` removed all values of a variable in a sample as soon as that series had one missing value. The mean and the standard deviation were calculated as `(X * mask).sum()`, but `NaN * 0` is still `NaN`, so both became `NaN`, every comparison with them was false, and all values were set to missing.

After: the statistics use the observed values only, as the docstring says ("If X has any missing values, they should be numpy.nan"). Both the NumPy and the PyTorch version are fixed.

Missing rate after `mnar_x(X)` on normal data of shape (1000, 48, 10):

| missing in the input | before | after |
|---|---|---|
| 0% | 50.0% | 50.0% |
| 1% | 69.0% | 50.5% |
| 10% | 99.7% | 55.0% |

Results for input without missing values do not change.

The new test compares both versions with a direct calculation per series, for two offsets and with one variable that is never observed. It fails without the fix.

All tests pass on Linux with Python 3.10 to 3.14, and so do `ruff check` and `ruff format --check`.

## Before submitting

- [ ] Was this discussed/approved via a GitHub issue? No, there is no issue for it.
- [x] I have commented my code, particularly in hard-to-understand areas.
- [x] I have written necessary tests and already run them locally.

Assisted by Claude Code
