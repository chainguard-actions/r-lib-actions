<!-- markdownlint-disable -->

# Hardening Report: r-lib--actions--setup-r-dependencies/v1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **r-lib--actions--setup-r-dependencies/v1** was hardened automatically. 7 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Install pak and query dependencies' step puts an expression straight into the Rscript run block: `install.packages("pak", repos = "https://r-lib.github.io/p/pak/${{ inputs.pak-version }}/")`. A crafted pak-version value can break out of the R string and run arbitrary R code. Fix: pass the input through an env: variable and read it with Sys.getenv().

Locations:

- `action.yaml:28`

### script-injection (severity: high)

Rule (a): the 'Install dependencies' step puts expressions straight into the Rscript run block: `strsplit("${{ inputs.needs }}", ...)` and `strsplit("${{ inputs.extra-packages }}", ...)`. A crafted input can break out of the R string literal and run arbitrary R code. Fix: pass the inputs through env: variables and read them with Sys.getenv().

Locations:

- `action.yaml:53`
- `action.yaml:56`

### unpinned-uses (severity: high)

The composite step uses a mutable tag instead of a full commit SHA: `uses: actions/cache@v2`.

Locations:

- `action.yaml:41`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.pak-version }}" appears directly in run: block of step "Install pak and query dependencies"; move to env: map

Locations:

- `action.yml:28`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.needs }}" appears directly in run: block of step "Install dependencies"; move to env: map

Locations:

- `action.yml:54`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.extra-packages }}" appears directly in run: block of step "Install dependencies"; move to env: map

Locations:

- `action.yml:57`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/setup-r-dependencies/action.yaml b/setup-r-dependencies/action.yaml
index 7451517..195e09d 100644
--- a/setup-r-dependencies/action.yaml
+++ b/setup-r-dependencies/action.yaml
@@ -25,9 +25,11 @@ runs:
         run: |
           cat("::group::Install pak\n")
           options(pak.no_extra_messages = TRUE)
-          install.packages("pak", repos = "https://r-lib.github.io/p/pak/${{ inputs.pak-version }}/")
+          install.packages("pak", repos = paste0("https://r-lib.github.io/p/pak/", Sys.getenv("PAK_VERSION"), "/"))
           saveRDS(pak::pkg_deps("local::.", dependencies = TRUE), ".github/r-depends.rds")
         shell: Rscript {0}
+        env:
+          PAK_VERSION: ${{ inputs.pak-version }}
 
       - name: Get R and OS version
         id: get-version
@@ -51,10 +53,10 @@ runs:
           cat("::group::Install dependencies\n")
           options(pak.no_extra_messages = TRUE)
           local_deps <- pak::local_dev_deps(dependencies = "all")[["ref"]]
-          needs <- sprintf("Config/Needs/%s", strsplit("${{ inputs.needs }}", "[[:space:],]+")[[1]])
+          needs <- sprintf("Config/Needs/%s", strsplit(Sys.getenv("INPUT_NEEDS"), "[[:space:],]+")[[1]])
           needs_deps <- pak::local_dev_deps(dependencies = needs)[["ref"]]
           needs_only_deps <- setdiff(needs_deps, local_deps)
-          extra_deps <- strsplit("${{ inputs.extra-packages }}", "[[:space:],]+")[[1]]
+          extra_deps <- strsplit(Sys.getenv("INPUT_EXTRA_PACKAGES"), "[[:space:],]+")[[1]]
           if (Sys.info()[["sysname"]] == "Linux") {
             pak::local_system_requirements(execute = TRUE)
             for (dep in c(needs_only_deps, extra_deps)) {
@@ -64,6 +66,9 @@ runs:
           pak::pkg_install(c(local_deps, needs_only_deps, extra_deps, "sessioninfo"))
           cat("::endgroup::\n")
         shell: Rscript {0}
+        env:
+          INPUT_NEEDS: ${{ inputs.needs }}
+          INPUT_EXTRA_PACKAGES: ${{ inputs.extra-packages }}
 
       - name: Session info
         run: |

```

Locations:

- `action.yaml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, unpinned-uses, prior-fix

**Notes:**

I fixed all the findings in hardened/action/action.yaml. I haven't run the action to test it.

- **Script injection (pak version):** the 'Install pak and query dependencies' step now gets the input from a `PAK_VERSION` env var. The R code reads it with `Sys.getenv()` and joins it into the repo URL with `paste0()`, so the input is no longer pasted into an R string.
- **Script injection (needs, extra packages):** the 'Install dependencies' step now gets these from `INPUT_NEEDS` and `INPUT_EXTRA_PACKAGES` env vars, read with `Sys.getenv()`. They are still split on spaces and commas as before. An empty input still produces no packages.
- **Unpinned action:** `actions/cache@v2` is now pinned to commit `8492260343ad570701412c2f464a5877dc76bace`, with `# v2` kept as a comment. I looked up the commit from the tag rather than guessing it.
- **Previous fix:** this is the same set of changes the earlier harden made, applied again.

