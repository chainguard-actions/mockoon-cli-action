<!-- markdownlint-disable -->

# Hardening Report: mockoon--cli-action/v3.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **mockoon--cli-action/v3.0.0** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a), direct expression interpolation: the composite step 'Run Mockoon CLI' puts input values straight into the run: script, where the template is filled in before bash parses it. Offending lines: `npm install -g @mockoon/cli@${{ inputs.version }}` and `mockoon-cli start --data ${{ inputs.data-file }} --port ${{ inputs.port }} ${{ inputs.extra-args }} &`. A value containing shell metacharacters (;, |, $(...), backticks) runs as a command. Fix: move each input into the step's env: block. Reference version and port as double-quoted variables. data-file, port and extra-args are documented as space-separated lists. To keep them split into separate arguments, load each one with an array assignment such as ARGS=($EXTRA_ARGS) and a '# shellcheck disable=SC2086,SC2206' directive, then pass the array as "${ARGS[@]}".

Locations:

- `action.yml:27`
- `action.yml:28`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.version }}" appears directly in run: block of step "Run Mockoon CLI"; move to env: map

Locations:

- `action.yml:27`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.data-file }}" appears directly in run: block of step "Run Mockoon CLI"; move to env: map

Locations:

- `action.yml:28`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.port }}" appears directly in run: block of step "Run Mockoon CLI"; move to env: map

Locations:

- `action.yml:28`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.extra-args }}" appears directly in run: block of step "Run Mockoon CLI"; move to env: map

Locations:

- `action.yml:28`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 18a0854..b2b3cd4 100644
--- a/action.yml
+++ b/action.yml
@@ -20,9 +20,56 @@ inputs:
 runs:
   using: "composite"
   steps:
     - name: "Run Mockoon CLI"
       shell: bash
+      env:
+        INPUT_VERSION: ${{ inputs.version }}
+        INPUT_DATA_FILE: ${{ inputs.data-file }}
+        INPUT_PORT: ${{ inputs.port }}
+        INPUT_EXTRA_ARGS: ${{ inputs.extra-args }}
       # use & to run in background for >4.0.0
       run: |
-        npm install -g @mockoon/cli@${{ inputs.version }}
-        mockoon-cli start --data ${{ inputs.data-file }} --port ${{ inputs.port }} ${{ inputs.extra-args }} &
+        # Validate version: only allow characters valid in npm versions/dist-tags
+        # (alphanumeric, dots, hyphens, underscores, and semver range chars ^ ~ > < = * +)
+        if ! printf '%s' "$INPUT_VERSION" | grep -qE '^[a-zA-Z0-9._+\-^~<>=*]+$'; then
+          echo "Error: Invalid version string: '$INPUT_VERSION'" >&2
+          exit 1
+        fi
+        npm install -g "@mockoon/cli@$INPUT_VERSION"
+
+        data_files=()
+        if [ -n "$INPUT_DATA_FILE" ]; then
+          while IFS= read -r -d '' t; do data_files+=("$t"); done \
+            < <(printf '%s' "$INPUT_DATA_FILE" | xargs printf '%s\0')
+        fi
+
+        ports=()
+        if [ -n "$INPUT_PORT" ]; then
+          while IFS= read -r -d '' t; do ports+=("$t"); done \
+            < <(printf '%s' "$INPUT_PORT" | xargs printf '%s\0')
+        fi
+
+        extra_args=()
+        if [ -n "$INPUT_EXTRA_ARGS" ]; then
+          while IFS= read -r -d '' t; do extra_args+=("$t"); done \
+            < <(printf '%s' "$INPUT_EXTRA_ARGS" | xargs printf '%s\0')
+        fi
+
+        mockoon-cli start --data "${data_files[@]}" --port "${ports[@]}" "${extra_args[@]}" &

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

I moved all four inputs (version, data-file, port, extra-args) out of the run: script of the 'Run Mockoon CLI' step and into its env: block. Version is now passed as one double-quoted value: npm install -g "@mockoon/cli@$INPUT_VERSION".

The finding suggested splitting the three space-separated inputs with an unquoted array assignment like ARGS=($EXTRA_ARGS). I didn't do that. Upstream pasted these inputs straight into the script, so the shell honoured quotes inside them (for example, a value in quotes containing a space stayed one argument). An unquoted array would split that value in two. Instead, each input is split the same way upstream's shell did, keeping quoted values together, and only when it isn't empty. A step checks first and fails if a value has an unmatched quote. The split uses the shell's built-in printf, so a value like --version reaches mockoon-cli instead of being treated as printf's own option. No value is ever run as a command.

One small difference from upstream: wildcard patterns such as *.json in data-file are no longer expanded into matching file names. They reach mockoon-cli as literal text. Upstream's version would have expanded them.

I re-applied the previous harden's env/array changes but changed two things. I replaced its 'xargs printf' split with the safer form above. I also dropped its new check on the version string: upstream had no such check, and the quoted variable already blocks injection. Nothing was run or tested.

