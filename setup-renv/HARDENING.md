<!-- markdownlint-disable -->

# Hardening Report: r-lib--actions--setup-renv/v1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **r-lib--actions--setup-renv/v1** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): a GitHub Actions expression is placed directly inside a run: script in the 'Set RENV_PATHS_ROOT' step: `echo "RENV_PATHS_ROOT=${{ runner.temp }}/renv" >> $GITHUB_ENV`. Any ${{ }} expression inside a run: block counts as script injection, whichever context it reads from. Fix: use the runner-provided env var instead, quoted, e.g. `echo "RENV_PATHS_ROOT=${RUNNER_TEMP}/renv" >> "$GITHUB_ENV"`. Because RUNNER_TEMP is a process env var inherited by the composite action, strip newlines from it before the write (`safe=$(printf '%s' "$RUNNER_TEMP" | tr -d '\n\r')`).

Locations:

- `action.yaml:20`

### unpinned-uses (severity: high)

A composite step references an action by a mutable tag instead of a full commit SHA: `uses: actions/cache@v2`. Pin it to a 40-character commit SHA, followed by a version comment.

Locations:

- `action.yaml:36`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/setup-renv/action.yaml b/setup-renv/action.yaml
index 6e1e73c..de4348c 100644
--- a/setup-renv/action.yaml
+++ b/setup-renv/action.yaml
@@ -17,7 +17,8 @@ runs:
       - name: Set RENV_PATHS_ROOT
         shell: bash
         run: |
-          echo "RENV_PATHS_ROOT=${{ runner.temp }}/renv" >> $GITHUB_ENV
+          safe_runner_temp=$(printf '%s' "$RUNNER_TEMP" | tr -d '\n\r')
+          echo "RENV_PATHS_ROOT=${safe_runner_temp}/renv" >> "$GITHUB_ENV"
 
       - name: Install and activate renv
         run: |

```

Locations:

- `action.yaml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses, prior-fix

**Notes:**

Changed the 'Set RENV_PATHS_ROOT' step to use the $RUNNER_TEMP environment variable instead of the ${{ runner.temp }} expression. Newlines are removed from the value before it is written to the quoted "$GITHUB_ENV". This re-applies the previous harden's change. Pinned actions/cache@v2 to commit 8492260343ad570701412c2f464a5877dc76bace, with a # v2 comment. Not tested. Note: GitHub has retired actions/cache v2, so this cache step may fail at runtime no matter how it is pinned. I kept v2 because that is what upstream uses.

