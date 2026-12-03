<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--python-3.8/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--python-3.8/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml runs a Docker image by a mutable tag instead of a SHA digest: `uses: docker://snyk/snyk:python-3.8`. Whoever controls that tag can change the image, which is a supply-chain risk. Pin it to a digest, e.g. `docker://snyk/snyk@sha256:<digest> # python-3.8`.

Locations:

- `action.yml:26`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/python-3.8/action.yml b/python-3.8/action.yml
index 576e92d..1514c66 100644
--- a/python-3.8/action.yml
+++ b/python-3.8/action.yml
@@ -23,7 +23,7 @@ runs:
       run: echo "::warning title=Deprecated Action::The action python-3.8 is deprecated. Please visit Snyk actions at https://github.com/snyk/actions for a newer version."
 
     - name: Run Snyk scan
-      uses: docker://snyk/snyk:python-3.8
+      uses: docker://snyk/snyk:python-3.8@sha256:630d1028ae33184b08726c2de39c2058678a8722e7cdb685570887b0dd1782c2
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

Pinned docker://snyk/snyk:python-3.8 to its looked-up digest sha256:630d1028..., tag kept inline. Docker args left as upstream.

