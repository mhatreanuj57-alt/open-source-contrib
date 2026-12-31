# Prepare a reproducible contribution report

## Write an observable title

Replace a title like Broken page with Search loses the selected filter after reload.

A reviewer should be able to identify the control, action and symptom without opening the report.

## Identify the tested revision

Copy the short commit ID from `git rev-parse --short HEAD` and record the relevant tool version.

Distinguish a released build from a local branch so someone else can check the same code.

## Isolate a minimal example

Start with a small synthetic input. Remove unrelated fields until the behavior changes.

Add back the last required field and include that reduced example instead of production data.

## Separate expected and actual behavior

Describe one action, then write what should happen and what actually happened.

For example, after clearing a search, all three sample rows should return but only one appears.

## Include a verification path

Give the reviewer a command or sequence of visible actions to repeat after the fix.

Include a neighboring case that already works so reviewers can check for regressions.
