# verify-tag-on-branch

GitHub Action that refuses to continue when the pushed tag points to a commit
that is **not** part of the default (or any given) branch.

GitHub Actions cannot express "run on a tag **and** on `main`": `branches` and
`tags` filters of `on.push` are combined with OR, and a tag push event carries
no branch information. This action closes that gap, so a release can never be
cut from a feature branch or a stray commit.

- No checkout and no git history required – one GitHub API call.
- No third-party dependencies – a composite action with a few lines of bash.
- Works on Linux, macOS and Windows GitHub-hosted runners.

## Usage

Run it as the first job and make every release job depend on it:

```yaml
on:
  push:
    tags: [ "v*" ]

jobs:
  verify-tag:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: kazhuravlev/verify-tag-on-branch@v1

  release:
    needs: verify-tag
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      # ...
```

## Inputs

| Name        | Default             | Description                                                                 |
|-------------|---------------------|-----------------------------------------------------------------------------|
| `branch`    | default branch      | Branch that must contain the tagged commit.                                 |
| `token`     | `github.token`      | Token used to query the GitHub API. Needs `contents: read`.                 |
| `only-tags` | `true`              | Skip the check for non-tag refs (e.g. `workflow_dispatch` on a branch).     |
| `fail`      | `true`              | Fail when the commit is not on the branch. `false` only sets the outputs.   |

## Outputs

| Name        | Description                                                                              |
|-------------|------------------------------------------------------------------------------------------|
| `on-branch` | `true` when the commit is part of the branch (or the check was skipped), else `false`.   |
| `status`    | `identical`, `behind`, `ahead`, `diverged` (as reported by GitHub) or `skipped`.         |

## How it works

The action calls `GET /repos/{owner}/{repo}/compare/{branch}...{sha}`. The
commit belongs to the branch when GitHub reports it as `identical` or `behind`.
