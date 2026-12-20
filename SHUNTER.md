# `rich` CI converted to Shunter

This repository is a showcase fork of [`Textualize/rich`](https://github.com/Textualize/rich) demonstrating how a Python library's lint, strict type-checking, pytest + coverage, and wheel packaging pipeline runs identically **locally** (with breakpoints and variable inspection in [Shunter](https://getshunter.github.io/)) and **in GitHub Actions** using [`getshunter/shunter-action@v1`](https://github.com/getshunter/shunter-action).

## Before vs. After

- **Before:** [`pythonpackage.yml`](.github/workflows-upstream/pythonpackage.yml) required `shell: bash` + GNU `make` targets (`make format-check`, `make typecheck`) alongside `pytest` (moved to `.github/workflows-upstream/` so only Shunter CI runs in this fork).
- **After:**
  - One cross-platform Flowbook: [`rich.flowbook`](rich.flowbook) (`setup` → `checks` [Black + strict Mypy with `ContinueAndFail`] → `test` [pytest + coverage + JUnit XML] → `package` [`uv build` wheel & sdist]).
  - One thin GitHub Actions wrapper: [`.github/workflows/shunter-ci.yml`](.github/workflows/shunter-ci.yml) running across `ubuntu-24.04` and `windows-latest` on Python 3.12 and 3.14.

## Debug this CI build locally in Shunter

1. Install [Shunter](https://getshunter.github.io/download/) (Windows x64 or Linux x64).
2. Clone this repository and open `rich.flowbook` in Shunter.
3. If `uv` is not installed yet, run **Local Development → Install uv** (or check your setup with **Check local dev environment**).
4. Press **`F10`** on `main` to step through `setup`, `checks`, `test`, and `package`, and inspect the generated HTML build report and **Test Results** tab.

Or run headlessly with `shunt`:

```sh
shunt run rich.flowbook --html-log .shunter/report.html
```
