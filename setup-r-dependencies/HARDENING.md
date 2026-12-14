<!-- markdownlint-disable -->

# Hardening Report: r-lib--actions--setup-r-dependencies/v2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **r-lib--actions--setup-r-dependencies/v2** was hardened automatically. 20 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): step 'Set site library path' (Rscript) puts an expression straight into the run script: `if (nchar("${{ env.R_LIBS_USER && 'ok' || '' }}") == 0) {`. The expression can only produce 'ok' or '', but any ${{ }} inside a run: block breaks the rule. Fix: put the value in an env: variable and read it with Sys.getenv().

Locations:

- `action.yaml:99`

### script-injection (severity: high)

Rule (a): step 'Install pak (Windows)' (Rscript) pastes `${{ inputs.pak-version }}` into R code: `if ("${{ inputs.pak-version }}" == "repo") {` and `"${{ inputs.pak-version }}",`. A value containing a double quote can close the R string and run arbitrary R code. Fix: pass the input through env: and read it with Sys.getenv().

Locations:

- `action.yaml:117`
- `action.yaml:122`

### script-injection (severity: high)

Rule (a): step 'Install pak (Unix)' (bash) puts `${{ inputs.pak-version }}` inside a single-quoted R -e command: `$SUDO R -q -e 'if ("${{ inputs.pak-version }}" == "repo") { ... "${{ inputs.pak-version }}" ... }'`. A value containing a single quote breaks out into the shell, and a double quote breaks out into R. This code may also run under sudo. Fix: pass the input through env: and read it with Sys.getenv() in R.

Locations:

- `action.yaml:155`

### script-injection (severity: high)

Rule (a): step 'Query dependencies' (Rscript) pastes several inputs straight into R code: `strsplit("${{ inputs.needs }}", ...)`, `strsplit("${{ inputs.packages }}", ...)`, `strsplit("${{ inputs.extra-packages }}", ...)`, `upgrade = (${{ inputs.upgrade }}),`, `dependencies = c(needs, (${{ inputs.dependencies }})),` and `lib = ${{ inputs.lockfile-create-lib }}`. The last three are evaluated as unquoted R expressions, so whatever the caller supplies runs as R code. Fix: pass these through env: and use Sys.getenv(). For the inputs that are meant to be R expressions, parse them explicitly, e.g. eval(parse(text = Sys.getenv("UPGRADE"))).

Locations:

- `action.yaml:185`
- `action.yaml:187`
- `action.yaml:188`
- `action.yaml:195`
- `action.yaml:196`
- `action.yaml:197`

### script-injection (severity: high)

Rule (a): step 'Check whether pandoc needs to be installed' (Rscript) pastes an input into a single-quoted R string: `o <- '${{ inputs.install-pandoc }}'`. A value containing a single quote can close the string and run R code. Fix: use env: plus Sys.getenv().

Locations:

- `action.yaml:255`

### script-injection (severity: high)

Rule (a): step 'Check whether quarto is needed' (Rscript) pastes an input into a single-quoted R string: `o <- '${{ inputs.install-quarto }}'`. A value containing a single quote can close the string and run R code. Fix: use env: plus Sys.getenv().

Locations:

- `action.yaml:291`

### github-env-injection (severity: high)

Step 'Set site library path' copies env vars inherited from the calling workflow (R_LIBS_SITE, R_LIBS_USER, and values derived from them, lib and plib) into $GITHUB_ENV with no newline stripping, e.g. `cat(sprintf("R_LIB_FOR_PAK=%s\n", plib), file = Sys.getenv("GITHUB_ENV"), ...)` and `cat(sprintf("R_LIBS_USER=%s\n", Sys.getenv("R_LIBS_USER")), file = Sys.getenv("GITHUB_ENV"), ...)`. A value containing a newline would add extra environment entries. Fix: strip \n and \r before writing, e.g. gsub("[\r\n]", "", x).

Locations:

- `action.yaml:95`
- `action.yaml:101`

### github-env-injection (severity: high)

Step 'Set JAVA_HOME (Windows)' copies inherited env vars into $GITHUB_ENV with no sanitization: `echo "JAVA_HOME=${JAVA_HOME_21_X64}" >> $GITHUB_ENV` and `echo "JAVA_HOME=${JAVA_HOME_21_AARCH64}" >> $GITHUB_ENV`. The calling workflow can set these, and a newline in either one would inject extra env entries. Fix: run `safe=$(printf '%s' "$JAVA_HOME_21_X64" | tr -d '\n\r')` (and the same for the ARM64 variable) before writing.

Locations:

- `action.yaml:138`
- `action.yaml:140`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.pak-version }}" appears directly in run: block of step "Install pak (Windows)"; move to env: map

Locations:

- `action.yml:117`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.pak-version }}" appears directly in run: block of step "Install pak (Windows)"; move to env: map

Locations:

- `action.yml:122`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.pak-version }}" appears directly in run: block of step "Install pak (Unix)"; move to env: map

Locations:

- `action.yml:155`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.pak-version }}" appears directly in run: block of step "Install pak (Unix)"; move to env: map

Locations:

- `action.yml:155`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.needs }}" appears directly in run: block of step "Query dependencies"; move to env: map

Locations:

- `action.yml:185`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.packages }}" appears directly in run: block of step "Query dependencies"; move to env: map

Locations:

- `action.yml:187`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.extra-packages }}" appears directly in run: block of step "Query dependencies"; move to env: map

Locations:

- `action.yml:188`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.upgrade }}" appears directly in run: block of step "Query dependencies"; move to env: map

Locations:

- `action.yml:195`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.dependencies }}" appears directly in run: block of step "Query dependencies"; move to env: map

Locations:

- `action.yml:196`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.lockfile-create-lib }}" appears directly in run: block of step "Query dependencies"; move to env: map

Locations:

- `action.yml:197`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.install-pandoc }}" appears directly in run: block of step "Check whether pandoc needs to be installed"; move to env: map

Locations:

- `action.yml:255`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.install-quarto }}" appears directly in run: block of step "Check whether quarto is needed"; move to env: map

Locations:

- `action.yml:291`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-inline-injection

**Notes:**

action.yaml: every ${{ }} expression in a run: block now goes through the step's env: block. R steps read the values with Sys.getenv(), and the bash pak step does the same inside its R -e code; `sudo -E` keeps the variable visible. The values affected are pak-version, needs, packages, extra-packages, install-pandoc, install-quarto and the R_LIBS_USER-set flag. upgrade, dependencies and lockfile-create-lib are documented as R expressions, so they are still evaluated, but now explicitly with eval(parse(text = Sys.getenv(...))). Values written to GITHUB_ENV in 'Set site library path' have \r and \n stripped by a small nonl() helper. In 'Set JAVA_HOME (Windows)', JAVA_HOME_21_X64 and JAVA_HOME_21_AARCH64 go through tr -d '\n\r' before being written. Nothing was run or tested. One small difference from upstream: backslash escapes in package lists were read by R when pasted inline, and are now passed through as literal text.

