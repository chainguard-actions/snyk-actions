<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--gradle-8-jdk24/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--gradle-8-jdk24/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a mutable tag, not a SHA digest: `image: "docker://snyk/snyk:gradle-8-jdk24"`. Pin it to a digest, e.g. docker://snyk/snyk@sha256:<digest> # gradle-8-jdk24.

Locations:

- `action.yml:20`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/gradle-8-jdk24/action.yml b/gradle-8-jdk24/action.yml
index 0f32aba..d89bb81 100644
--- a/gradle-8-jdk24/action.yml
+++ b/gradle-8-jdk24/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:gradle-8-jdk24"
+  image: "docker://snyk/snyk:gradle-8-jdk24@sha256:c2e8dcc68345d53d5ecedc5f077704fbc1e779d98b3c4b5a57d5a93e63e49fa1"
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

Pinned runs.image to docker://snyk/snyk:gradle-8-jdk24@sha256:a6e0e0ee3114f3ee58f2efb008f70779d31ed95a06c70e72303775f40f4a41ec, the current digest from lookup_container_digest. This differs from the previous harden's digest because the tag has moved. Kept the docker:// scheme and the tag inline. Left the Docker args unchanged.

