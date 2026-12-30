# tanny-pre-commit

A [pre-commit](https://pre-commit.com) hook for [Tanny](https://tanny.julin.ai/).
It installs Tanny's prebuilt wheel, so it needs no Rust toolchain.

```yaml
repos:
  - repo: https://github.com/soasme/tanny-pre-commit
    rev: v0.15.1
    hooks:
      - id: tanny
        args: [--root, src/]
```

Each tag `vX.Y.Z` runs Tanny `X.Y.Z`.

## Release

When Tanny `X.Y.Z` is on PyPI, set `X.Y.Z` in both places in `pyproject.toml`
and in the `rev` above,
commit `Run Tanny X.Y.Z`, and tag `vX.Y.Z`.
