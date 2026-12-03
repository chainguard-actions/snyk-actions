<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--python-3.9/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--python-3.9/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag, not a SHA digest: `image: "docker://snyk/snyk:python-3.9"`. Whoever controls that tag can change the image the action runs. Pin it as `docker://snyk/snyk@sha256:<digest> # python-3.9`.

Locations:

- `action.yml:20`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/python-3.9/action.yml b/python-3.9/action.yml
index 6c1ca74..a244f89 100644
--- a/python-3.9/action.yml
+++ b/python-3.9/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:python-3.9"
+  image: "docker://snyk/snyk:python-3.9@sha256:842f01064a100edf2e15d95a07ab7a892eca1262003cd2aeb4e208a53743b502"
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

Pinned runs.image to docker://snyk/snyk:python-3.9@sha256:842f01064a100edf2e15d95a07ab7a892eca1262003cd2aeb4e208a53743b502 (kept docker:// scheme and inline tag). Docker args left unchanged.

