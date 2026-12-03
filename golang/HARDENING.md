<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--golang/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--golang/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a mutable tag instead of a SHA digest: `image: "docker://snyk/snyk:golang"`. Whoever controls that tag can change the image the action runs. Pin it to a digest, e.g. docker://snyk/snyk@sha256:<digest> # golang.

Locations:

- `action.yml:19`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/golang/action.yml b/golang/action.yml
index f842800..49ee6c7 100644
--- a/golang/action.yml
+++ b/golang/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:golang"
+  image: "docker://snyk/snyk:golang@sha256:461d3729f04775a43b524bb69177d3f3f1722a910f444842409aff20aa558746"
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

Pinned runs.image in action.yml to docker://snyk/snyk:golang@sha256:f9c9f9da2a4d6c853f2aa2d44d8a8b1eab8069756778f487b3fb3d8c08af68d6. The digest came from a fresh registry lookup. The docker:// scheme and the golang tag are kept in the reference. The previous harden had pinned an older digest (461d37...); the tag now points to a newer image, so I used the current one. Docker args were left as upstream wrote them.

