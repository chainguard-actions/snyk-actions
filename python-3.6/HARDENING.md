<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--python-3.6/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--python-3.6/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite step 'Run Snyk scan' uses a Docker image by a mutable tag instead of a sha256 digest: `uses: docker://snyk/snyk:python-3.6`. Whoever controls the tag can repoint it to a different image. Pin it to a digest, e.g. `docker://snyk/snyk@sha256:<digest> # python-3.6`.

Locations:

- `action.yml:26`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/python-3.6/action.yml b/python-3.6/action.yml
index b67a1eb..65ba4ac 100644
--- a/python-3.6/action.yml
+++ b/python-3.6/action.yml
@@ -23,7 +23,7 @@ runs:
       run: echo "::warning title=Deprecated Action::The action python-3.6 is deprecated. Please visit Snyk actions at https://github.com/snyk/actions for a newer version."
 
     - name: Run Snyk scan
-      uses: docker://snyk/snyk:python-3.6
+      uses: docker://snyk/snyk:python-3.6@sha256:21751180dfc6e17eac4afc90a0c270dfa5996ed7d0bbf43d8509db79f1b16507
       env:
         FORCE_COLOR: 2
         SNYK_INTEGRATION_NAME: GITHUB_ACTIONS

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned docker://snyk/snyk:python-3.6 to its sha256 digest (21751180...), keeping the tag inline. This is the same change the previous harden made. Left the docker args unchanged on purpose: they are passed as an argv array and no shell runs them.

