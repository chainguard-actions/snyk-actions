<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--gradle/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--gradle/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: "docker://snyk/snyk:gradle"`. Pin it to a digest, e.g. docker://snyk/snyk@sha256:<digest> # gradle.

Locations:

- `action.yml:19`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/gradle/action.yml b/gradle/action.yml
index f77cdd1..6519557 100644
--- a/gradle/action.yml
+++ b/gradle/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:gradle"
+  image: "docker://snyk/snyk:gradle@sha256:4dcae977a00da15f9b4bd7275d5dc883eb2c760c0510228c834b54160c3d9162"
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

Pinned runs.image in action.yml to docker://snyk/snyk:gradle@sha256:033ae96a912d1951f0811298a0f05c5b1b10bfec249ccfd891c05829f4913962. The docker:// scheme and the tag are kept inline. The digest came from a fresh registry lookup, so it differs from the one the previous harden used. The args were left as upstream wrote them, since a Docker action's args are passed as an argv array with no shell.

