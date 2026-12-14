<!-- markdownlint-disable -->

# Hardening Report: r-lib--actions--setup-renv/v2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **r-lib--actions--setup-renv/v2** was hardened automatically. 3 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): a GitHub Actions expression is placed directly inside a run: block in the 'Set RENV_PATHS_ROOT' step: `echo "RENV_PATHS_ROOT=${{ runner.temp }}/renv" >> $GITHUB_ENV`. Fix: use the $RUNNER_TEMP environment variable in double quotes instead, and quote "$GITHUB_ENV" too.

Locations:

- `action.yaml:28`

### script-injection (severity: high)

Rule (a): the input expression is placed directly into an Rscript run: block in the 'Install and activate renv' step: `renv::activate(profile = ${{ inputs.profile }})`. Whoever calls the action controls this text, and it runs as R code (for example, system() calls). Fix: pass the input through an env: variable such as RENV_PROFILE_INPUT and read it with Sys.getenv(). If an R expression really has to be supported, parse it on purpose and limit what it can contain.

Locations:

- `action.yaml:33`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.profile }}" appears directly in run: block of step "Install and activate renv"; move to env: map

Locations:

- `action.yml:33`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection

**Notes:**

action.yaml: the RENV_PATHS_ROOT step now uses "$RUNNER_TEMP" and "$GITHUB_ENV" in place of the ${{ runner.temp }} expression. The 'Install and activate renv' step now receives inputs.profile through env RENV_PROFILE_INPUT and reads it with Sys.getenv(). An empty value calls renv::activate() with no profile, which is what upstream did when `profile = ` was left blank. A non-empty value is parsed with parse(), and only a single string literal (e.g. '"shiny"', as the README documents) or NULL is accepted. Anything else stops with an error, so arbitrary R code (such as system() calls) can no longer run. This is not tested here. Behaviour change: callers who passed a computed R expression for profile (anything other than a quoted string or NULL) now get an error instead of having it evaluated.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In the 'Set RENV_PATHS_ROOT' step of action.yaml, the value built from $RUNNER_TEMP now has newlines and carriage returns stripped before it is written to $GITHUB_ENV. The value written is unchanged.

