<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--python/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--python/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image uses a mutable tag instead of a SHA digest: `image: "docker://snyk/snyk:python"`. Pin it to a digest, e.g. `docker://snyk/snyk@sha256:<digest> # python`.

Locations:

- `action.yml:20`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/python/action.yml b/python/action.yml
index 9f2b7aa..b43cf20 100644
--- a/python/action.yml
+++ b/python/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:python"
+  image: "docker://snyk/snyk:python@sha256:66d1e550f3034530bd019a0f589c1e96932ab6169e9b3516fe02a9256e18e7ac"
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

In action.yml, runs.image is now pinned to `docker://snyk/snyk:python@sha256:e799ed2c7ea3db5b6f1ebcc8ede87ab365c8b0c8a5e86918c28f53a7ca082805`. I got that digest from a registry lookup made today. The `docker://` scheme and the `python` tag stay in the line. This covers both findings. The digest differs from the one the previous harden used, because `snyk/snyk:python` has been republished since then. I left the Docker args unchanged on purpose: the runner passes them as an argument list without a shell, so they can't be used to inject commands. Nothing was run to test the pinned image.

