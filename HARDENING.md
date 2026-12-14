<!-- markdownlint-disable -->

# Hardening Report: uncenter--setup-taplo/v1.0.7

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **uncenter--setup-taplo/v1.0.7** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) violated in the 'Install Taplo' composite step: GitHub expressions are placed straight into the run: script. Offending lines: `case "${{ runner.os }}" in` (line 17), `case "${{ runner.arch }}" in` (line 30), and `curl -Ls "https://github.com/tamasfe/taplo/releases/download/${{ inputs.version }}/taplo-full-${RUNNER_OS}-${RUNNER_ARCH}.gz"` (line 42). The caller controls inputs.version, so a value containing a double quote or $(...) can run arbitrary commands. Fix: pass the values in through env: (e.g. TAPLO_VERSION: ${{ inputs.version }}) and refer to them in double quotes. Use the runner's built-in $RUNNER_OS / $RUNNER_ARCH for the OS and architecture, and give the script's own variables different names so they don't overwrite those.

Locations:

- `action.yml:17`
- `action.yml:30`
- `action.yml:42`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.version }}" appears directly in run: block of step "Install Taplo"; move to env: map

Locations:

- `action.yml:43`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 58566fb..6733121 100644
--- a/action.yml
+++ b/action.yml
@@ -8,13 +8,17 @@ inputs:
 runs:
   using: "composite"
   steps:
     - name: Install Taplo
       shell: bash
+      env:
+        TAPLO_RUNNER_OS: ${{ runner.os }}
+        TAPLO_RUNNER_ARCH: ${{ runner.arch }}
+        TAPLO_VERSION: ${{ inputs.version }}
       run: |
         SUDO="sudo"
         LOCATION="/usr/local/bin/taplo"
 
-        case "${{ runner.os }}" in
+        case "$TAPLO_RUNNER_OS" in
           "Linux")
             RUNNER_OS="linux"
             ;;
@@ -28,7 +32,7 @@ runs:
             RUNNER_OS="darwin"
             ;;
         esac
-        case "${{ runner.arch }}" in
+        case "$TAPLO_RUNNER_ARCH" in
           "X86" | "X64")
             RUNNER_ARCH="x86_64"
             ;;
@@ -40,7 +44,7 @@ runs:
             exit 1
             ;;
         esac
-        curl -Ls "https://github.com/tamasfe/taplo/releases/download/${{ inputs.version }}/taplo-full-${RUNNER_OS}-${RUNNER_ARCH}.gz" | \
+        curl -Ls "https://github.com/tamasfe/taplo/releases/download/${TAPLO_VERSION}/taplo-full-${RUNNER_OS}-${RUNNER_ARCH}.gz" | \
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

Moved inputs.version into env (TAPLO_VERSION) and used it double-quoted in the curl URL. Replaced the ${{ runner.os }} / ${{ runner.arch }} expressions with the runner's built-in $RUNNER_OS / $RUNNER_ARCH. Renamed the script's own variables to TAPLO_OS / TAPLO_ARCH so they no longer overwrite the runner variables. The script's behavior is unchanged.

