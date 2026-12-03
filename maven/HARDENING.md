<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--maven/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--maven/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses the mutable tag `image: "docker://snyk/snyk:maven"` instead of a SHA digest. Whoever controls that tag can change which image runs. Pin it to a digest, e.g. docker://snyk/snyk@sha256:<digest> # maven.

Locations:

- `action.yml:20`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/maven/action.yml b/maven/action.yml
index 903c88b..8214695 100644
--- a/maven/action.yml
+++ b/maven/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:maven"
+  image: "docker://snyk/snyk:maven@sha256:12c5cf575d64b4f44fd0b5ea8e59196d65c621d2d58f1370ed512034d0d05649"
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

Pinned runs.image to docker://snyk/snyk:maven@sha256:bc8938626186027da08bf0765dbb8b0a0e033dee65dcb9c938beefd02f02d01c (current digest from registry lookup; the docker:// scheme and maven tag are kept inline). Docker args were left unchanged, since they are passed as argv and are not injectable.

