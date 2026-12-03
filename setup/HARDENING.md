<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--setup/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--setup/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): action.yml interpolates the GitHub expression ${{ github.action_path }} straight into the run: script of the install step. Offending lines: `echo ${{ github.action_path }}` (line 26) and `${{ github.action_path }}/setup_snyk.sh "${INPUT_SNYK_VERSION}" "${INPUT_OS}" || $GITHUB_ACTION_PATH/setup_snyk.sh ...` (line 28). Use the quoted env var "$GITHUB_ACTION_PATH" instead.

Locations:

- `action.yml:26`
- `action.yml:28`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/setup/action.yml b/setup/action.yml
index acbd17b..41f056f 100644
--- a/setup/action.yml
+++ b/setup/action.yml
@@ -22,10 +22,10 @@ runs:
         INPUT_SNYK_VERSION: ${{ inputs.snyk-version }}
         INPUT_OS: ${{ inputs.os }}
       run: |
-        echo $GITHUB_ACTION_PATH
-        echo ${{ github.action_path }}
+        echo "$GITHUB_ACTION_PATH"
+        echo "$GITHUB_ACTION_PATH"
         
-        ${{ github.action_path }}/setup_snyk.sh "${INPUT_SNYK_VERSION}" "${INPUT_OS}" || $GITHUB_ACTION_PATH/setup_snyk.sh "${INPUT_SNYK_VERSION}" "${INPUT_OS}"
+        "$GITHUB_ACTION_PATH/setup_snyk.sh" "${INPUT_SNYK_VERSION}" "${INPUT_OS}" || "$GITHUB_ACTION_PATH/setup_snyk.sh" "${INPUT_SNYK_VERSION}" "${INPUT_OS}"
       shell: bash
     - id: version
       shell: bash

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

In action.yml, I replaced both inline ${{ github.action_path }} expressions in the install step's run: script with the quoted "$GITHUB_ACTION_PATH" env var. I also quoted the existing $GITHUB_ACTION_PATH references. This re-applies the previous harden's patch exactly. Nothing was run or tested. The version step was left unchanged: it only writes the output of `snyk version` and contains no expressions.

