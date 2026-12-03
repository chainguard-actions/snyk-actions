<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--maven-3-jdk-21/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--maven-3-jdk-21/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: "docker://snyk/snyk:maven-3-jdk-21"`. If someone retags or compromises that image, the action will run different code. Pin it to a digest, e.g. `docker://snyk/snyk@sha256:<digest> # maven-3-jdk-21`.

Locations:

- `action.yml:20`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/maven-3-jdk-21/action.yml b/maven-3-jdk-21/action.yml
index 0a457d9..e6435b3 100644
--- a/maven-3-jdk-21/action.yml
+++ b/maven-3-jdk-21/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:maven-3-jdk-21"
+  image: "docker://snyk/snyk:maven-3-jdk-21@sha256:c13fb3dd552c9b8eab682f4685eb004d54d64387cdb906b487d82d8a9e49c0a5"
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

Pinned runs.image to docker://snyk/snyk:maven-3-jdk-21@sha256:91a17a033a18f76a057e8d163a1a2c7928215c47e4a4dad34499323fe5528dc7 (current digest from registry lookup; the tag has been republished since the previous harden's digest c13fb3dd...). Kept docker:// scheme and inline tag. Docker args left unchanged, as upstream had them.

