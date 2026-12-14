<!-- markdownlint-disable -->

# Hardening Report: uncenter--setup-taplo/v2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **uncenter--setup-taplo/v2** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): GitHub Actions expressions are placed straight into the 'Install Taplo' run: script. Offending lines: `case "${{ runner.os }}" in` (line 17), `case "${{ runner.arch }}" in` (line 35), and `curl -Ls "https://github.com/tamasfe/taplo/releases/download/${{ inputs.version }}/taplo-${RUNNER_OS}-${RUNNER_ARCH}.gz"` (line 47). The value of inputs.version comes from the calling workflow, so it can inject shell commands. Fix: pass these values in through env: (for example TAPLO_VERSION: ${{ inputs.version }}) and refer to them in double quotes as "$TAPLO_VERSION". For the OS and architecture, use the runner's own "$RUNNER_OS" and "$RUNNER_ARCH" variables. Read them before the script reassigns RUNNER_OS and RUNNER_ARCH, or copy them into new variable names first.

Locations:

- `action.yml:17`
- `action.yml:35`
- `action.yml:47`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.version }}" appears directly in run: block of step "Install Taplo"; move to env: map

Locations:

- `action.yml:47`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index dbdd82d..7aa868d 100644
--- a/action.yml
+++ b/action.yml
@@ -8,13 +8,17 @@ inputs:
 runs:
   using: "composite"
   steps:
     - name: Install Taplo
       shell: bash
+      env:
+        TAPLO_VERSION: ${{ inputs.version }}
+        TAPLO_RUNNER_OS: ${{ runner.os }}
+        TAPLO_RUNNER_ARCH: ${{ runner.arch }}
       run: |
         SUDO="sudo"
         LOCATION="/usr/local/bin/taplo"
 
-        case "${{ runner.os }}" in
+        case "$TAPLO_RUNNER_OS" in
           "Linux")
             RUNNER_OS="linux"
             ;;
@@ -32,7 +36,7 @@ runs:
             RUNNER_OS="darwin"
             ;;
         esac
-        case "${{ runner.arch }}" in
+        case "$TAPLO_RUNNER_ARCH" in
           "X86" | "X64")
             RUNNER_ARCH="x86_64"
             ;;
@@ -44,7 +48,7 @@ runs:
             exit 1
             ;;
         esac
-        curl -Ls "https://github.com/tamasfe/taplo/releases/download/${{ inputs.version }}/taplo-${RUNNER_OS}-${RUNNER_ARCH}.gz" | \
+        curl -Ls "https://github.com/tamasfe/taplo/releases/download/${TAPLO_VERSION}/taplo-${RUNNER_OS}-${RUNNER_ARCH}.gz" | \
         gzip -d > taplo && \
         chmod +x taplo && \
         ${SUDO} mv taplo "${LOCATION}"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

I moved inputs.version, runner.os and runner.arch out of the 'Install Taplo' run: script in action.yml. They are now set in the step's env: block as TAPLO_VERSION, TAPLO_RUNNER_OS and TAPLO_RUNNER_ARCH, and the script reads them as quoted shell variables. The new names keep them separate from the script's own RUNNER_OS and RUNNER_ARCH, which it reassigns later. The step should behave exactly as before. This is the same change the previous harden made. I haven't run the action to check it.

