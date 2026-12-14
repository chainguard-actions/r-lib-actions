<!-- markdownlint-disable -->

# Hardening Report: r-lib--actions--check-r-package/v1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **r-lib--actions--check-r-package/v1** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a): GitHub Actions expressions are placed directly into the 'Check' step's run: script, which runs with shell: Rscript {0}. Offending line: `rcmdcheck::rcmdcheck(args = c(${{ inputs.args }}), build_args = c(${{ inputs.build_args }}), error_on = ${{ inputs.error-on }}, check_dir = ${{ inputs.check-dir }})`. The input values are pasted into the R source before it runs, so any R code in them is executed. For example, a value containing `system("...")` would run arbitrary commands. Fix: pass the inputs through env: variables and parse them safely in R with Sys.getenv() plus parsing that does not evaluate code. Do not interpolate ${{ }} into the script.

Locations:

- `action.yaml:30`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.args }}" appears directly in run: block of step "Check"; move to env: map

Locations:

- `action.yml:30`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.build_args }}" appears directly in run: block of step "Check"; move to env: map

Locations:

- `action.yml:30`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.error-on }}" appears directly in run: block of step "Check"; move to env: map

Locations:

- `action.yml:30`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.check-dir }}" appears directly in run: block of step "Check"; move to env: map

Locations:

- `action.yml:30`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/check-r-package/action.yaml b/check-r-package/action.yaml
index 48e1a49..08fea13 100644
--- a/check-r-package/action.yaml
+++ b/check-r-package/action.yaml
@@ -25,7 +25,31 @@ runs:
     - name: Check
       env:
         _R_CHECK_CRAN_INCOMING_: false
+        INPUT_ARGS: ${{ inputs.args }}
+        INPUT_BUILD_ARGS: ${{ inputs.build_args }}
+        INPUT_ERROR_ON: ${{ inputs.error-on }}
+        INPUT_CHECK_DIR: ${{ inputs.check-dir }}
       run: |
         options(crayon.enabled = TRUE)
-        rcmdcheck::rcmdcheck(args = c(${{ inputs.args }}), build_args = c(${{ inputs.build_args }}), error_on = ${{ inputs.error-on }}, check_dir = ${{ inputs.check-dir }})
+        # Parse an input as the contents of c(...), allowing only literal
+        # constants (strings, numbers, logicals, NULL) so no code can run.
+        literal_values <- function(var) {
+          txt <- Sys.getenv(var)
+          exprs <- parse(text = paste0("c(", txt, "\n)"), keep.source = FALSE)
+          if (length(exprs) != 1L) stop("Invalid value for ", var)
+          e <- exprs[[1L]]
+          if (!is.call(e) || !identical(e[[1L]], as.name("c"))) stop("Invalid value for ", var)
+          for (a in as.list(e)[-1L]) {
+            if (!(is.null(a) || (is.atomic(a) && length(a) == 1L))) {
+              stop("Only literal values are allowed in ", var)
+            }
+          }
+          eval(e, baseenv())
+        }
+        rcmdcheck::rcmdcheck(
+          args = literal_values("INPUT_ARGS"),
+          build_args = literal_values("INPUT_BUILD_ARGS"),
+          error_on = literal_values("INPUT_ERROR_ON"),
+          check_dir = literal_values("INPUT_CHECK_DIR")
+        )
       shell: Rscript {0}

```

Locations:

- `action.yaml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

Fixed the Check step (Rscript) in action.yaml. The four inputs (args, build_args, error-on, check-dir) are no longer pasted into the R script. They now go in through env: as INPUT_ARGS, INPUT_BUILD_ARGS, INPUT_ERROR_ON and INPUT_CHECK_DIR, and R reads them with Sys.getenv(). A helper parses each value as the contents of c(...) and accepts only literal constants (strings, numbers, logicals, NULL), so any code in an input is rejected instead of run. This re-applies the previous harden's patch. Not tested here. Known limit: a value written with a minus sign, such as -1, is parsed as a call and rejected. The usual values for these inputs are quoted strings, so this should rarely matter.

