<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--php/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--php/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action image uses a mutable tag rather than a SHA256 digest: `image: "docker://snyk/snyk:php"`. Pin to `docker://snyk/snyk@sha256:<digest> # php`.

Locations:

- `action.yml:19`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/php/action.yml b/php/action.yml
index 6ac18d0..6536765 100644
--- a/php/action.yml
+++ b/php/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:php"
+  image: "docker://snyk/snyk:php@sha256:6ce1dbe995b7a95277513241042b51e14f1368941fbff9d7611c06fb2b7941d1"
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

Pinned runs.image to docker://snyk/snyk:php@sha256:4367cb182195381b9e07915e3f7a5cbc6b348852d2b2e4d48585f773808013a0, keeping the docker:// scheme and the tag inline (current digest from lookup). Docker args left unchanged.

