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

## Report checks with outcomes

Record the exact test command, result and any skipped environment requirements in the pull request.

A skipped integration suite should be visible separately from the passing unit checks.

## Respond to review feedback

For each requested change, link the relevant revision or explain the remaining disagreement with a reproducible example.

Recheck the original symptom after revisions before asking the reviewer for another pass.
