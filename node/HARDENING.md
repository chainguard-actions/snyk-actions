<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--node/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--node/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a mutable tag instead of a SHA digest: `image: "docker://snyk/snyk:node"`. Pin it to a digest, e.g. docker://snyk/snyk@sha256:<digest> # node.

Locations:

- `action.yml:19`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/node/action.yml b/node/action.yml
index 2dfb5eb..409b9a3 100644
--- a/node/action.yml
+++ b/node/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:node"
+  image: "docker://snyk/snyk:node@sha256:99c7a73c210893d3b73845e63c5827d242635bd6b5041fd1867531a785c2c6d3"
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

Pinned runs.image to docker://snyk/snyk:node@sha256:9c8243fc... I kept the docker:// scheme and the tag, and got the digest from a fresh lookup. It differs from the one in the previous harden's patch because the 'node' tag has been updated upstream since then. I left the Docker args unchanged on purpose, since args passed to a Docker action are not open to shell injection.

