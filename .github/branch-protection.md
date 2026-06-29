# Branch protection setup

GitHub Free does not support branch protection rules via API on private repos without GitHub Team or above. These settings must be applied manually in repo settings.

## Settings to apply on `main`

Go to: Settings -> Branches -> Add branch protection rule -> Branch name pattern: `main`

| Setting | Value |
|---|---|
| Require a pull request before merging | Enabled |
| Require approvals | 1 (adjust when team grows) |
| Dismiss stale PR approvals when new commits are pushed | Enabled |
| Require status checks to pass before merging | Enabled |
| Required checks | `test`, `lint`, `secret-scan`, `sast-lite` |
| Require branches to be up to date before merging | Enabled |
| Do not allow bypassing the above settings | Enabled |
| Allow force pushes | Disabled |
| Allow deletions | Disabled |

## Settings to apply on `release/*`

Same as `main` with the addition of:

| Setting | Value |
|---|---|
| Require deployments to succeed | Enabled (configure target environment) |
