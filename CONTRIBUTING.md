# Contributing to gh-pr-audit

Thanks for helping. This project is deliberately small and dependency-free; please keep it that way.

## Setup

```bash
git clone https://github.com/nyx60002/gh-pr-audit.git
cd gh-pr-audit
python -m pip install -e .
python -m gh_pr_audit --format json   # requires an authenticated `gh` CLI
```

No third-party runtime dependencies. Tests use only `unittest`.

## The TDD cycle is mandatory

1. **Read the context** — the issue thread and the current tests, not just the title.
2. **Write one failing test first** for the behaviour you are adding. Run it and confirm it fails for the expected reason (missing symbol, wrong value) — not because of a typo or import error you ignored.
3. **Write the minimal production code** that makes that test pass.
4. **Refactor** while the suite stays green.
5. **Run the full suite** before pushing.

```bash
PYTHONPATH=src python -m unittest discover -s tests -v
```

## Pull requests

- Link the issue you are addressing in the PR body (`Fixes #123`).
- Keep one behaviour per PR. Do not reformat unrelated lines.
- Include the test command and its result in the PR description.
- Never include tokens, credentials or real PR URLs containing secrets in tests — use fake runners and fake data.
- Do not add runtime dependencies without discussing it in an issue first.

## Commit style

`type(scope): short imperative summary`, for example `fix: clamp future-dated PR ages` or `test: cover URL userinfo redaction`.

## Publishing a release

This checklist is for maintainers. A bug fix or feature PR does not need to
change the version, tag a release, or publish a package.

1. Update `version` in `pyproject.toml` and add an entry to `CHANGELOG.md`
   linking the related issues or PRs. Update the README if the CLI command or
   repository URL has changed. Keep the package free of runtime dependencies.
2. Run the full unit suite and merge the release preparation. Wait for CI on
   the merge commit. In a clean checkout of that commit, build and check both
   distribution formats:

   ```bash
   python -m venv .venv
   . .venv/bin/activate
   python -m pip install build twine
   python -m build --sdist --wheel
   python -m twine check --strict dist/*
   ```

3. Tag the tested commit and publish its GitHub release. Replace `X.Y.Z`
   with the package version and save the matching changelog entry as
   `release-notes.md`.

   ```bash
   git tag -a vX.Y.Z -m "Release vX.Y.Z"
   git push origin refs/tags/vX.Y.Z
   gh release create vX.Y.Z --verify-tag --title "vX.Y.Z" --notes-file release-notes.md
   ```

4. If you have publishing access to the PyPI project, upload the checked
   artifacts with `python -m twine upload dist/*`. Confirm that the version
   appears on PyPI and that `pip install gh-pr-audit==X.Y.Z` and
   `gh-pr-audit --help` work in a fresh virtual environment. The GitHub
   release command does not upload to PyPI.

## Choosing work

Start with an issue labelled `good first issue` or `help wanted`. Comment on the issue before you begin so two people do not duplicate work.
