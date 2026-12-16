# Copilot instructions for `everest-table`

## Project

- `everest-table` provides a `ropt` event handler that writes optimization results as text tables for Everest. It requires Python 3.12 or newer.
- The package is under `src/everest_table`. `__init__.py` exports `EverestDefaultTableHandler` from `_results_table.py` as `everest_table.Table`.
- The handler uses `ropt.DataFrameHandler` with Polars and formats the tables with `tabulate`.
- These instructions apply to `everest-table` only. Follow the relevant repository's instructions when working in another repository in the workspace.

## Development and validation

- Use `uv` for local development commands.
- Set up the environment with `uv sync --all-extras --dev`. Install `ropt` separately with `uv pip install git+https://github.com/TNO-ropt/ropt` or `uv pip install -e ../ropt` for a sibling checkout.
- To run the table handler, also install Polars with `uv pip install polars`.
- There is no test suite yet. When adding tests, use `pytest` under `tests/` and run `uv run pytest tests -q` with `pytest` installed.
- Run the CI static checks with:

  ```bash
  uv run ruff format --check src/everest_table
  uv run ruff check src/everest_table
  uv run mypy src/everest_table
  ```

- There is no Zensical project yet. Once configured, build and validate the documentation with `uv run zensical build --clean --strict`. This creates `site/`; remove that generated directory after the check if it is untracked.
- CI definitions are in `.github/workflows/`. CI runs static checks on Python 3.12.

## Code conventions

- Avoid over-engineering or adding unnecessary abstractions.
- Follow the existing patterns and keep changes focused. Prefer clear names and small functions. Don't use very small functions when they can be easily inlined, unless they are clearly re-used.
- Keep types precise. Mypy runs in strict mode; avoid `Any` when a more specific type is available. Prefer `assert` or `cast` as a type guard over `# type: ignore`.
- Keep comments minimal and explain only non-obvious constraints. Do not add comments, docstrings, or annotations to code that is not otherwise being changed.
- Do not use the walrus operator (`:=`).
- Ruff is configured in `pyproject.toml` and checks `src/everest_table` in CI. Format only the files changed when formatting locally.
- Name tests `test_<subject>_<behaviour>`; do not use `test_that_...`. Keep tests fast and deterministic. For regression tests, verify the test fails against the unfixed code. Avoid `time.sleep`; use synchronization primitives to control ordering, and do not catch `BaseException` in tests.

## Documentation conventions

- Use concise Google-style docstrings for public API: a one-line summary, then `Args:` and `Returns:`, with `Raises:` and `Attributes:` where applicable. Align descriptions in `Args:`, `Raises:`, and `Attributes:` blocks. Do not add docstrings to private functions.
- Document installation and usage in `README.md`. If a manual is added, use Zensical Markdown under `docs/`, not `.rst` files. Generate API reference pages from docstrings and keep narrative in the manual.
- Keep `README.md` and introductory pages readable for Python users who are not developers.
- Write plain, factual technical prose with common words. Avoid decoration, opinions, rhetorical filler, and anthropomorphism; simplify the wording without simplifying the technical content.
- Do not use em dash punctuation in documentation or docstrings. Use commas, parentheses, colons, or separate sentences instead.
- Structure pages with a framing paragraph, the smallest runnable example, then details. Open with a `!!! note` when a page is easily confused with a sibling, and bold terms when introducing them.
- Put links inline where they are needed; do not end pages with a hand-written link list or a "Next" section. In the manual, link to other pages with relative `.md` paths and API objects with mkdocstrings references such as ``[`Table`][everest_table.Table]``.
- Keep examples embedded in broader manual pages within that page's section.
- Verify documentation claims against source code, not other documentation pages.
- Update relevant documentation for user-visible changes. Once Zensical is configured, validate manual changes with the strict build command above.
- Do not create Markdown files that summarize changes.

## Code review

- Prioritize concrete correctness, reliability, compatibility, and security problems.
- Check that changed behavior has suitable tests and that user-visible changes have relevant documentation.
- Report actionable findings with enough context to identify the affected behavior. Avoid generic praise and style suggestions that are not required by the repository conventions.
