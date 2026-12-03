<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--docker/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--docker/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag, not a SHA digest: `image: "docker://snyk/snyk:docker"`. Whoever controls that tag can change the image this action runs. Pin it to a digest, e.g. `docker://snyk/snyk@sha256:<digest> # docker`.

Locations:

- `action.yml:23`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docker/action.yml b/docker/action.yml
index 5127193..690fc1c 100644
--- a/docker/action.yml
+++ b/docker/action.yml
@@ -20,7 +20,7 @@ inputs:
     default: true
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:docker"
+  image: "docker://snyk/snyk:docker@sha256:d6595337edef7ce37eded247b8bb47ebb60681fd802c49e64c1b80b3a6963187"
   env:
     SNYK_INTEGRATION_NAME: GITHUB_ACTIONS
     SNYK_INTEGRATION_VERSION: docker

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://snyk/snyk:docker@sha256:5a8822b984e4d1d99a95d50a453c5f30a816131cc8c31e11c2a573a18c0c5689 (current digest from lookup; the docker:// scheme and tag kept in place). This redoes the earlier harden's pinning, using the digest the tag points to today instead of the old one. The args are unchanged.

