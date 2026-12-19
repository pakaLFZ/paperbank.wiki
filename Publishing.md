The wheel carries the built web app, so build it first; `tests/test_cli.py` fails when it is missing.

```bash
cd web && pnpm install && pnpm build && cd ..
.venv/bin/pytest -q
python -m pip install build twine
python -m build                  # dist/paperbank-<version>.tar.gz and dist/paperbank-<version>-py3-none-any.whl
python -m twine check dist/*
python -m twine upload dist/*    # PyPI credentials or a trusted-publisher token
```

The version lives in `src/paperbank/__init__.py` only. The source archive also carries `spec/`, `skills/`, `tests/`
and the web app's source.
