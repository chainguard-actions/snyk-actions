<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--gradle-8-jdk21/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--gradle-8-jdk21/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action references a mutable image tag instead of a SHA digest: `image: "docker://snyk/snyk:gradle-8-jdk21"`. Pin to `snyk/snyk@sha256:<digest> # gradle-8-jdk21`.

Locations:

- `action.yml:19`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/gradle-8-jdk21/action.yml b/gradle-8-jdk21/action.yml
index f35be8b..bdca927 100644
--- a/gradle-8-jdk21/action.yml
+++ b/gradle-8-jdk21/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:gradle-8-jdk21"
+  image: "docker://snyk/snyk:gradle-8-jdk21@sha256:41a4f53e047004cbd12d19b52b67c3a32f4fa1c8196324f58da85d7dcbe3c05a"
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

Pinned runs.image to docker://snyk/snyk:gradle-8-jdk21@sha256:a064383a17b301cd9e921ac9b546ec53a5d6d93b038eef7345309ccbdd24e6f5 (current digest from lookup; differs from prior harden's digest as the tag has moved). Kept docker:// scheme and tag inline. Docker args left unchanged.

