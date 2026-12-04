<!-- markdownlint-disable -->

# Hardening Report: mockoon--cli-action/v2.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **mockoon--cli-action/v2.0.0** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the GitHub Actions expressions inputs.version, inputs.data-file and inputs.port are written straight into the run: script of the 'Run Mockoon CLI' composite step. Offending lines: `npm install -g @mockoon/cli@${{ inputs.version }}` and `mockoon-cli start --data ${{ inputs.data-file }} --port ${{ inputs.port }} &`. A value containing shell metacharacters (;, |, $(...), backticks) would run as a command. Fix: pass each input through an env: variable and use it double-quoted in the script, for example "@mockoon/cli@${VERSION}", --data "$DATA_FILE" and --port "$PORT".

Locations:

- `action.yml:24`
- `action.yml:25`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.version }}" appears directly in run: block of step "Run Mockoon CLI"; move to env: map

Locations:

- `action.yml:24`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.data-file }}" appears directly in run: block of step "Run Mockoon CLI"; move to env: map

Locations:

- `action.yml:25`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.port }}" appears directly in run: block of step "Run Mockoon CLI"; move to env: map

Locations:

- `action.yml:25`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 6669f7a..0091df0 100644
--- a/action.yml
+++ b/action.yml
@@ -17,9 +17,30 @@ inputs:
 runs:
   using: "composite"
   steps:
     - name: "Run Mockoon CLI"
       shell: bash
+      env:
+        MOCKOON_VERSION: ${{ inputs.version }}
+        MOCKOON_DATA_FILE: ${{ inputs.data-file }}
+        MOCKOON_PORT: ${{ inputs.port }}
       # use & to run in background for >4.0.0
       run: |
-        npm install -g @mockoon/cli@${{ inputs.version }}
-        mockoon-cli start --data ${{ inputs.data-file }} --port ${{ inputs.port }} &
+        npm install -g "@mockoon/cli@${MOCKOON_VERSION}"
+        mockoon-cli start --data "$MOCKOON_DATA_FILE" --port "$MOCKOON_PORT" &

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

Moved inputs.version, inputs.data-file and inputs.port into the env: block of the 'Run Mockoon CLI' step (MOCKOON_VERSION, MOCKOON_DATA_FILE, MOCKOON_PORT) and referenced them double-quoted in the run script, re-applying the prior harden patch.

