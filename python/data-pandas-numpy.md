# Data Work: pandas, NumPy (and Polars) — AI Coding Guide

> Load with [`python.md`](python.md).

## First: do you need it?
Research shows models reach for NumPy or pandas even when the task doesn't need them. Use plain Python (`csv`, `statistics`, `collections`, list comprehensions) for small, simple data. Use pandas, Polars or NumPy when you have real tabular or numeric workloads, or the project already depends on them.

## Version traps
- **pandas 2.x**: Copy-on-Write behaviour (default in 3.0), and the Arrow-backed dtypes option. `DataFrame.append` has been removed, so use `pd.concat`. Watch out for `inplace=` patterns.
- **NumPy 2.x**: removed aliases (`np.float_`, `np.NaN` → `np.nan`), changed type promotion rules, and some changes in `np.unique` and the copy semantics of `np.array(..., copy=False)`.

## pandas rules
- **Vectorize.** Don't use `iterrows()`/`apply(axis=1)` for arithmetic that column operations can do. Use `.loc` with boolean masks, `np.where`/`np.select`, `.map` with dicts, and `groupby().agg()`.
- Use `.loc[row_mask, "col"] = value` for assignment. Avoid chained indexing (`df[df.a > 0]["b"] = 1`), which causes the `SettingWithCopy` class of bugs.
- Set dtypes explicitly when reading (`dtype=`, `parse_dates=`, `usecols=`). For large files, read in chunks or use `pyarrow`/Polars.
- Handle missing values deliberately (`isna`, `fillna` with a reason, `dropna` with a reason). Don't let NaNs silently propagate into results.
- Use `pd.to_datetime(..., utc=True)` and time-zone-aware timestamps.
- Use `merge(..., validate="one_to_one"|"many_to_one")` to catch join explosions, and check row counts before and after joins.
- Money: use `Decimal` columns or integer minor units. Never compare floats for equality.
- Prefer method chaining for readable pipelines, but break it into named steps when it gets long.

## NumPy rules
- Vectorize and use broadcasting. Avoid Python loops over arrays.
- Specify `dtype` deliberately and watch out for integer overflow (`int32` default on some platforms).
- Use `np.random.default_rng(seed)`, not the legacy `np.random.seed`/`np.random.rand`.
- Use `np.isclose`/`np.allclose` for float comparison.

## Reproducibility and notebooks
- Set seeds, pin package versions, and avoid hidden notebook state. Move reusable logic from notebooks into importable modules with tests.
- Validate input data (shape, columns, dtypes, ranges) at the pipeline boundary. Use `pandera` if the project uses it.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| `for i, row in df.iterrows(): df.at[i, "total"] = row.a * row.b` | `df["total"] = df["a"] * df["b"]` |
| `df.append(row)` in a loop | Collect rows in a list, then `pd.DataFrame(rows)` once |
| Chained assignment | `.loc[mask, col] = ...` |
| Unchecked merges | `validate=` + row-count checks |
| `import numpy as np` to average 5 numbers | `statistics.mean` |
