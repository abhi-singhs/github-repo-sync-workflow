# Cross-enterprise repository sync action

Mirror Git branches and tags from one GitHub repository to another, including repositories owned by different GitHub Enterprise accounts.

## Setup

Create this workflow in the source repository:

```yaml
name: Sync repository

on:
  push:
    branches:
      - "**"
    tags:
      - "**"
  delete:
  workflow_dispatch:
  schedule:
    - cron: "17 * * * *"

permissions:
  contents: read

concurrency:
  group: sync-repository
  cancel-in-progress: false

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - name: Sync refs
        uses: abhi-singhs/github-repo-sync-workflow@v1
        with:
          target-repository: target-owner/target-repo
          target-token: ${{ secrets.SYNC_TARGET_TOKEN }}
```

Then configure these source repository settings:

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `SYNC_TARGET_TOKEN` | Secret | Yes | Fine-grained PAT, GitHub App token, or classic PAT that can write contents to the target repository. For cross-enterprise sync, create this credential in the target enterprise context and store it as a secret in the source repository. |

## Inputs

| Name | Required | Default | Description |
| --- | --- | --- | --- |
| `target-repository` | Yes | | Target repository in `OWNER/REPO` format. |
| `target-token` | Yes | | Token with write access to the target repository. |
| `target-host` | No | `github.com` | Target host, such as `github.com` or `github.example.com`. |
| `source-repository` | No | Current repository | Source repository in `OWNER/REPO` format. |
| `source-host` | No | Current GitHub host | Source host, such as `github.com` or `github.example.com`. |
| `source-token` | No | `${{ github.token }}` | Token with read access to the source repository. |
| `refspec` | No | `+refs/heads/*:refs/heads/* +refs/tags/*:refs/tags/*` | Space-separated Git refspecs to sync. |
| `dry-run` | No | `false` | Set to `true` to preview the push without updating the target. |
| `workdir` | No | `.repo-sync` | Directory used for the temporary bare clone. |

## Behavior

The example workflow runs whenever a source branch or tag is pushed, whenever a source branch or tag is deleted, hourly on a schedule, and manually with `workflow_dispatch`. The action fetches source branches and tags, then pushes them to the target repository with `--prune`, so refs removed from the source are also removed from the target.

The default refspec is:

```text
+refs/heads/*:refs/heads/* +refs/tags/*:refs/tags/*
```

Use a narrower refspec if you only want to sync selected branches or tags, for example:

```text
+refs/heads/main:refs/heads/main +refs/tags/*:refs/tags/*
```

## Notes

- The target repository must already exist.
- Branch protection, rulesets, secret scanning, and enterprise policies can reject pushes; adjust the target repository policy or token permissions accordingly.
- The workflow uses HTTPS token authentication so it works across enterprises without shared deploy keys.

## Publishing to GitHub Marketplace

This repository is ready to publish as a GitHub Action because it has root-level `action.yml` metadata with Marketplace branding. To publish it, create a release in GitHub, tag it as `v1.0.0`, check "Publish this Action to the GitHub Marketplace", and keep a moving major version tag such as `v1` for consumers.
