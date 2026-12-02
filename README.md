# python-template

Python project template: uv, ruff, ty, pytest, ast-grep, pre-commit, nonna.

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
uv run pytest
```

`uv run pre-commit install` runs the same checks (minus pytest, plus `nonna check --staged`) on
every commit.

## ast-grep

For project invariants ruff and ty cannot express; see `sgconfig.yml`. Ships with no rules.
Once you add a rule with tests, add `uv run ast-grep test` to CI (it fails when there are no
tests).
