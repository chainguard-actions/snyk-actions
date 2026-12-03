<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--iac/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--iac/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

This Docker action points to a mutable image tag, not a SHA digest: `image: "docker://snyk/snyk:alpine"`. Whoever controls the tag can change the image behind it at any time. Pin it with a digest, e.g. `docker://snyk/snyk@sha256:<digest> # alpine`.

Locations:

- `action.yml:23`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/iac/action.yml b/iac/action.yml
index e7a4dbf..9c8537f 100644
--- a/iac/action.yml
+++ b/iac/action.yml
@@ -20,7 +20,7 @@ inputs:
     default: true
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:alpine"
+  image: "docker://snyk/snyk:alpine@sha256:c957e7b47e6e86a492d7809d2b8f510710f63a14c4970a2afda9cdba686f9d6c"
   env:
     SNYK_INTEGRATION_NAME: GITHUB_ACTIONS
     SNYK_INTEGRATION_VERSION: iac

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://snyk/snyk:alpine@sha256:3d212a8048571ef3be1a222e87b46f22a29eef28b60e5d90011d9e1ae8e737ce. The tag and the docker:// scheme are kept, and the digest was resolved with lookup_container_digest. The previous harden used a different digest (c957e7b4…) because the alpine tag has moved since then; the new digest does the same job. The Docker args were not changed.

