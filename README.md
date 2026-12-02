# python-template

Python project template: uv, ruff, ty, pytest, ast-grep, pre-commit, nonna, rrr.

`ty` fails on warnings too. `.rrr` opts the project into automatic rrr reviews.

## Use

1. On GitHub: **Use this template** → create the new repo, then clone it.
2. Rename the project (replace `NEW-NAME` / `new_name`):

   ```sh
   git mv src/python_template src/new_name
   grep -rl --exclude-dir=.git --exclude-dir=.venv -e python-template -e python_template . \
     | xargs sed -i '' -e 's/python-template/NEW-NAME/g' -e 's/python_template/new_name/g'
   uv lock
   ```

3. `uv sync && uv run pre-commit install`

## Checks

```sh
uv run ruff format .
uv run ruff check .
uv run ty check
uv run ast-grep scan
uv run ast-grep test --skip-snapshot-tests
uv run pytest
```

`uv run pre-commit install` runs the same checks (minus pytest, plus `nonna check --staged`) on
every commit.

## ast-grep

For project invariants ruff and ty cannot express; see `sgconfig.yml`. Rules live in
`.ast-grep/rules/`, tests in `.ast-grep/rule-tests/` (`uv run ast-grep test --skip-snapshot-tests`).
Shipped rules:

- `no-blanket-ty-ignore`: `# ty: ignore` must name the rule (ruff's `PGH003` only covers `# type: ignore`).
- `no-bare-container-annotation`: no unparameterized `dict` / `list` / `set` / `tuple` / ... in annotations.
