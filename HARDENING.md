<!-- markdownlint-disable -->

# Hardening Report: uncenter--setup-taplo/v1.0.8

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **uncenter--setup-taplo/v1.0.8** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a): GitHub Actions expressions are put straight into the run: script of the 'Install Taplo' step. The offending lines are: `case "${{ runner.os }}" in` (line 17), `case "${{ runner.arch }}" in` (line 35) and `curl -Ls "https://github.com/tamasfe/taplo/releases/download/${{ inputs.version }}/taplo-full-${RUNNER_OS}-${RUNNER_ARCH}.gz"` (line 47). The caller controls inputs.version, so a crafted value can break out of the quotes and run arbitrary commands. Fix: pass these values in through env: (for example VERSION: ${{ inputs.version }}) and expand them double-quoted. For the OS and architecture, read the runner's built-in $RUNNER_OS and $RUNNER_ARCH, and rename the script's local variables so they don't overwrite them.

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
index abe6260..3190be2 100644
--- a/action.yml
+++ b/action.yml
@@ -8,18 +8,20 @@ inputs:
 runs:
   using: "composite"
   steps:
     - name: Install Taplo
       shell: bash
+      env:
+        TAPLO_VERSION: ${{ inputs.version }}
       run: |
         SUDO="sudo"
         LOCATION="/usr/local/bin/taplo"
 
-        case "${{ runner.os }}" in
+        case "$RUNNER_OS" in
           "Linux")
-            RUNNER_OS="linux"
+            TAPLO_OS="linux"
             ;;
           "Windows")
-            RUNNER_OS="windows"
+            TAPLO_OS="windows"
             SUDO=""
 
             DIR="C:\\Program Files\\taplo\\bin\\"
@@ -29,22 +31,22 @@ runs:
             LOCATION="${DIR}taplo.exe"
             ;;
           "macOS")
-            RUNNER_OS="darwin"
+            TAPLO_OS="darwin"
             ;;
         esac
-        case "${{ runner.arch }}" in
+        case "$RUNNER_ARCH" in
           "X86" | "X64")
-            RUNNER_ARCH="x86_64"
+            TAPLO_ARCH="x86_64"
             ;;
           "ARM64")
-            RUNNER_ARCH="aarch64"
+            TAPLO_ARCH="aarch64"
             ;;
           *)
             echo "Unsupported architecture"
             exit 1
             ;;
         esac
-        curl -Ls "https://github.com/tamasfe/taplo/releases/download/${{ inputs.version }}/taplo-full-${RUNNER_OS}-${RUNNER_ARCH}.gz" | \
+        curl -Ls "https://github.com/tamasfe/taplo/releases/download/${TAPLO_VERSION}/taplo-full-${TAPLO_OS}-${TAPLO_ARCH}.gz" | \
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

Moved inputs.version into env TAPLO_VERSION; replaced ${{ runner.os }}/${{ runner.arch }} with the built-in $RUNNER_OS/$RUNNER_ARCH, and renamed local variables to TAPLO_OS/TAPLO_ARCH so they no longer overwrite the runner's variables. This re-applies the previous harden's patch.

