# aws-config-generator

`aws-config-gen` is a command-line tool that writes AWS CLI SSO profiles into `~/.aws/config`. It reads the cached SSO token from `~/.aws/sso/cache/`, lists every account and role through the AWS Identity Center portal API, and names each profile from a generator config (`~/.config/aws-config-gen/overrides.json` by default). It writes the profiles between two marker lines and removes any manual section outside them that has the same name as a generated profile. `README.md` describes the options, the generator config schema, the naming rules, and the release steps.

`CLAUDE.md` is a symlink to this file. Edit `AGENTS.md` only. CI fails when a `CLAUDE.md` is not a symlink to `AGENTS.md`.

## Commands

    uv sync --group dev                                          # install pytest, pytest-cov, and ruff (needs PyPI access on a cold cache)
    uv run ruff check src tests                                  # lint
    uv run ruff format --check src tests                         # format check (drop --check to format)
    uv run pytest --cov=aws_config_gen --cov-report=term-missing # tests

These four commands define a passing change. After the install they finish in under 10 seconds and need no network, Docker, secrets, or AWS access. CI (`.github/workflows/ci.yml`) runs the same commands on Python 3.14 and 3.14t (free-threaded).

## Layout

- `src/aws_config_gen/`: `cli.py` (arguments, exit codes, error messages), `sso_token.py` (token cache reader), `sso_client.py` (portal API client with pagination), `discovery.py` (accounts and roles, skip list), `naming.py` (generator config loader and profile names), `config_writer.py` (rendering, marker merge, atomic write), `types.py` (dataclasses).
- `tests/`: one test file per module except `__init__.py`, `__main__.py`, and `types.py`, plus `test_integration.py`, which runs `cli()` against a mocked portal API.
- `examples/`: a sample generator config and the `~/.aws/config` that it produces.

## Rules

- Do not run `aws-config-gen` itself. A run with a generator config, including `--dry-run`, reads the real SSO token cache and, with a valid token, calls the live AWS Identity Center API. A run a run without `--dry-run` or `--config` rewrites the real `~/.aws/config`. Use `tests/test_integration.py`, which runs `cli()` against a mocked API.
- Do not change `BEGIN_MARKER` or `END_MARKER` in `config_writer.py`. Existing user configs contain these exact lines, and the merge matches them exactly.
- Keep `dependencies = []` in `pyproject.toml`. The tool uses the standard library only, with `urllib` for HTTP.
- Tests must not reach the network or read the real home directory. Mock `urllib`, and use `tmp_path` or a patched `Path.home`.
- Use placeholder data in examples and tests: account IDs such as `111111111111`, `example.com` addresses, and fake start URLs. Never commit real account IDs, start URLs, or tokens.
- The version comes from git tags through `hatch-vcs`. Do not add a version string. Do not push tags: a pushed `v*.*.*` tag publishes a GitHub Release.
