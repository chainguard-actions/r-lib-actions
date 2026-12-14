<!-- markdownlint-disable -->

# Hardening Report: r-lib--actions--check-r-package/v2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **r-lib--actions--check-r-package/v2** was hardened automatically. 8 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): In the 'Check' step (shell: Rscript), input expressions are placed straight into the R script. Because of this, anyone who sets these inputs can run any R code they like. Offending lines: `cat("check-dir-path=", file.path(getwd(), (${{ inputs.check-dir }})), ...)` and `check_results <- rcmdcheck::rcmdcheck(args = (${{ inputs.args }}), build_args = (${{ inputs.build_args }}), error_on = (${{ inputs.error-on }}), check_dir = (${{ inputs.check-dir }}))`. Fix: pass the inputs in through env: and read them with Sys.getenv(). If they must be treated as R expressions, parse them on purpose (eval(parse(text = Sys.getenv(...)))) and document that.

Locations:

- `action.yaml:48`
- `action.yaml:49`

### script-injection (severity: high)

Rule (a): In the 'Show testthat output' step (bash), a step output expression is placed straight into the shell script: `find '${{ steps.rcmdcheck.outputs.check-dir-path }}' -name 'testthat.Rout*' -exec cat '{}' \; || true`. The value comes from inputs.check-dir and the working directory. A single quote in the value breaks out of the quoting and lets it run shell commands. Fix: pass it through env (e.g. CHECK_DIR_PATH) and use "$CHECK_DIR_PATH".

Locations:

- `action.yaml:58`

### github-env-injection (severity: high)

The 'Check' step writes a value built from inputs.check-dir to $GITHUB_OUTPUT without removing newlines: `cat("check-dir-path=", file.path(getwd(), (${{ inputs.check-dir }})), "\n", file = Sys.getenv("GITHUB_OUTPUT"), ...)`. If the value contains a newline, extra key=value outputs can be added. Fix: strip \n and \r from the value before writing it (e.g. gsub("[\r\n]", "", path)).

Locations:

- `action.yaml:48`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.check-dir }}" appears directly in run: block of step "Check"; move to env: map

Locations:

- `action.yml:48`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.args }}" appears directly in run: block of step "Check"; move to env: map

Locations:

- `action.yml:49`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.build_args }}" appears directly in run: block of step "Check"; move to env: map

Locations:

- `action.yml:49`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.error-on }}" appears directly in run: block of step "Check"; move to env: map

Locations:

- `action.yml:49`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.check-dir }}" appears directly in run: block of step "Check"; move to env: map

Locations:

- `action.yml:49`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-inline-injection

**Notes:**

I moved every input expression in the Rscript 'Check' step (args, build_args, error-on, check-dir) into env:. The inputs are documented as R expressions, so the script now evaluates them on purpose with eval(parse(text = Sys.getenv(...))), and a comment explains why. Upstream wrapped each one in (...), and the new code gives the same result. The check-dir path is evaluated once and reused. Before it is written to GITHUB_OUTPUT, \r and \n are stripped with gsub. In the bash 'Show testthat output' step, the step output now comes in through the CHECK_DIR_PATH env var and is used as "$CHECK_DIR_PATH". Nothing was run to test these changes.

