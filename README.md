# python-template

Python project template: uv, ruff, ty, pytest, nonna.

## Use

1. On GitHub: **Use this template** → create the new repo, then clone it.
2. Rename the project (replace `NEW-NAME` / `new_name`):

   ```sh
   git mv src/python_template src/new_name
   grep -rl --exclude-dir=.git --exclude-dir=.venv -e python-template -e python_template . \
     | xargs sed -i '' -e 's/python-template/NEW-NAME/g' -e 's/python_template/new_name/g'
   uv lock
   ```

3. `uv sync`

## Checks

```sh
uv run ruff format .
uv run ruff check .
uv run ty check
uv run pytest
```
