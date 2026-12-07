# Contributing

Use a topic branch and a focused pull request against `main`. Use a Conventional
Commit title (`fix:`, `feat:`, and so on).

For a player-facing change, add `changelog/unreleased/<short-name>.txt`. Do not
edit `changelog.txt`. The release workflow assembles those fragments and stamps
the pending release date. Released sections stay as they were published.

See [the release process](docs/releases.md) for draft release PRs and the
installable GitHub ZIP. This repository does not publish to the Mod Portal.

Before updating a pull request, run:

```sh
python3 tools/test_package.py
python3 tools/test_prepare_release.py
git diff --check
```
