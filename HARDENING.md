<!-- markdownlint-disable -->

# Hardening Report: snyk--actions/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image is `docker://snyk/snyk:node`. That is a mutable tag, not a sha256 digest, so whoever controls the tag can change the image this action runs. Pin it as `docker://snyk/snyk@sha256:<digest> # node`.

Locations:

- `action.yml:20`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 5d4b9a9..7b124ed 100644
--- a/action.yml
+++ b/action.yml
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

Pinned runs.image to docker://snyk/snyk:node@sha256:9c8243fcc6212b90a5caa05b0c01b94b1f10e8fbd76fcea0d96416cba49f0ca1. This keeps the docker:// scheme and leaves the node tag in the reference, so the action still runs as a container. I got the digest with lookup_container_digest. It differs from the one in the previous harden because the node tag has moved since then. runs.args are unchanged, since a Docker action's args reach the container as separate arguments with no shell, so they can't be injected into.

