<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--python-3.10/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--python-3.10/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action references a mutable image tag instead of a SHA digest: `image: "docker://snyk/snyk:python-3.10"`. Pin to snyk/snyk@sha256:<digest> # python-3.10.

Locations:

- `action.yml:20`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/python-3.10/action.yml b/python-3.10/action.yml
index cde319d..a76f6c4 100644
--- a/python-3.10/action.yml
+++ b/python-3.10/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:python-3.10"
+  image: "docker://snyk/snyk:python-3.10@sha256:b78b2ad6648c05b330cb9ede1b3208decd4c8e304ca055ea0001d10ff7cf7eee"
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

Pinned runs.image to docker://snyk/snyk:python-3.10@sha256:b74b53bc49ef2606b9e3d1832cc742e7bdca85fb98ad21bffc1e8bc168b354e4 (current digest from registry lookup), keeping the docker:// scheme and the tag inline. This re-applies the prior harden's pin with the current digest. Docker args left unchanged.

