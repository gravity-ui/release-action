# release-action

## What is it?
It is a [GitHub action](https://github.com/features/actions), that does the following things:
- when you push new commits into `main` branch (or any other branch you designate in `on.push.branches` field),
  a release PR is created which includes an automatically generated CHANGELOG.md and bumped NPM version, all this is
  done according to [conventional commits spec](https://www.conventionalcommits.org/en/v1.0.0/)
- in case any new code is merged into `main` while that release PR is still open, it will be either updated (if bump
  type stays the same) or recreated (if bump type changes)
- once the maintainer is ready to publish a new package version, he merges the release PR
- package unit tests are run (at least `"test": "exit 0"` should be defined in `package.json`)
- if they are successful, a new GitHub release is created and a new package version is published to NPM.

## How should I use it?

### Setting up
Create the file `.github/workflows/release.yml` at the root of your repo, providing at least the following inputs:
- `github-token` (who does create release PR)
- `npm-token`, optional - token for npm publishing; omit when using [trusted publishing (OIDC)](https://docs.npmjs.com/trusted-publishers/).
- `node-version`, optional - which node version to use for running unit tests.
- `node-version-file`, optional - which file containing node version to use for running unit tests. If node-version and node-version-file are both provided the action will use version from node-version.
- `cache`, optional - whether to cache package-manager dependencies. Defaults to `true`; set to `false` to disable caching.
- `default-branch`, optional - branch to open release PR against.
- `npm-dist-tag`, optional - if you want to release version of package with custom tag (e.g. alpha, beta, latest).
- `prerelease`, optional - if set, create releases that are pre-major or pre-release version marked as pre-release on GitHub.

The file looks roughly like, you can change target branch, tokens and node version.
```yaml
name: Release

on:
  push:
    branches: [main]

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: gravity-ui/release-action@v1
        with:
          github-token: ${{ secrets.GRAVITY_UI_BOT_GITHUB_TOKEN }}
          npm-token: ${{ secrets.GRAVITY_UI_BOT_NPM_TOKEN }}
```

### Dependency caching

Dependency caching is enabled by default for backward compatibility. Set `cache: false` to disable
both explicit and automatic dependency caching in `actions/setup-node`. This applies to npm and pnpm.

[npm recommends disabling caching in release builds](https://docs.npmjs.com/trusted-publishers/#github-actions-configuration).
To opt out, add `cache: false` to the action's inputs:

```yaml
- uses: gravity-ui/release-action@v2
  with:
    github-token: ${{ secrets.GRAVITY_UI_BOT_GITHUB_TOKEN }}
    npm-token: ${{ secrets.GRAVITY_UI_BOT_NPM_TOKEN }}
    node-version: 24
    cache: false
```

When using trusted publishing, omit `npm-token` and keep the required `id-token: write` permission
on the publishing job. Changing the cache setting does not change publishing authentication.

### Early development
The action encourages "moving fast and breaking things" by preventing breaking changes from bumping major version
in the early stages of project development (before you reach version 1.0.0). In other words, both the
'feat: something' commits and the commits with 'BREAKING CHANGE: something' footer bump a minor component
automatically. Once you consider your project stable enough, you should add `Release-As: 1.0.0` footer in one of
the commits and see the usual effect of the 'BREAKING CHANGE: something' footer on you major version.
