# Contributing

Bug reports, fixes, docs and new functions are welcome. Open an issue first for larger changes.

## Layout

The project follows the [salt-extension copier template](https://github.com/salt-extensions/salt-extension-copier).

| Path | What it is |
|---|---|
| `src/saltext/noderings/modules/noderings_mod.py` | Execution module (`noderings.*`) |
| `src/saltext/noderings/states/noderings_mod.py` | State module |
| `src/saltext/noderings/clouds/noderings_mod.py` | Salt Cloud driver |
| `src/saltext/noderings/utils/` | API client, VM order logic, DNS and firewall helpers. Plain Python, no Salt dunders |
| `tests/unit/` | Unit tests against an in-memory fake of the API (`tests/unit/fakeapi.py`) |
| `tests/functional/` | Live tests through Salt's loader against the real API |
| `tests/integration/` | Live `salt-cloud` command-line test |
| `docs/` | Sphinx documentation, published to GitHub Pages |

## Set up

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -e ".[tests,lint,docs,dev]"
pre-commit install
```

## Tests

| Command | Needs | Cost |
|---|---|---|
| `pytest tests/unit` | nothing | free |
| `pytest tests/functional` | `NODERINGS_TOKEN` | free (DNS, firewall, SSH keys) |
| `NODERINGS_TEST_BILLED=1 pytest tests/functional tests/integration` | `NODERINGS_TOKEN` | orders hourly servers for a few minutes |

Optional settings for the live tests: `NODERINGS_TEST_DOMAIN` (parent of the throwaway zones, default `example.com`), `NODERINGS_TEST_PLAN_CODE`, `NODERINGS_TEST_COUNTRY`, `NODERINGS_TEST_CITY`. Every live test uses random names and deletes what it creates, also when it fails. Use a test organization with a credit limit.

Run everything CI runs with nox:

```bash
nox -e tests-3.12 lint docs
pre-commit run --all-files
```

## Changelog

The changelog is built with [towncrier](https://towncrier.readthedocs.io/en/stable/), as in the copier template. For every user-facing change, add a news fragment to `changelog/` named `<issue number>.<type>.md`, where `<type>` is one of `added`, `changed`, `deprecated`, `removed`, `fixed`, `security` or `breaking`. Use a `+` prefix instead of an issue number when there is no issue, for example `changelog/+live-tests.fixed.md`. Keep the text to one short line. See the [changelog guide](https://salt-extensions.github.io/salt-extension-copier/topics/documenting/changelog.html).

## CI

Pull requests run the **Pull Request** workflow and pushes to `main` run the **Push** workflow. Both call the copier template's CI, which runs pre-commit, the tests, the docs build and a package build on GitHub-hosted runners. The nightly workflow runs the live tests against the NodeRings API when the `NODERINGS_TOKEN` secret is set.

## Releases

Releases follow the copier template's automation:

1. Merge pull requests with their news fragments into `main`. When news fragments exist, the release workflow renders `CHANGELOG.md` and opens or updates a pull request titled `Release vX.Y.Z` from the `release/auto` branch.
2. Merge that pull request when you want to release. The merge creates the `vX.Y.Z` tag, builds the package, publishes it to PyPI with trusted publishing from the `release` environment, creates the GitHub release and publishes the docs.
3. The docs on GitHub Pages also update on every push to `main`.

See [Publishing your Saltext](https://salt-extensions.github.io/salt-extension-copier/topics/publishing.html).

## Code of conduct

See [CODE-OF-CONDUCT.md](CODE-OF-CONDUCT.md).
