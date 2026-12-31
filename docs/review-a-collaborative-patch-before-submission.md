# Review a collaborative patch before submission

## Check contribution guidelines

Read the target repository contribution guide and pull request template before preparing the patch.

Note the required checks and branch policy. Record any required step that could not run locally.

## Confirm author attribution

Ask each contributor how they want their contribution credited and confirm the email they want published.

Only use a co-author trailer for someone who contributed and agreed to the attribution.

## Check the patch against its base

Run `git diff --stat origin/HEAD...HEAD` when the remote default reference is available.

Check unexpected generated files and confirm the comparison uses the intended base branch.
