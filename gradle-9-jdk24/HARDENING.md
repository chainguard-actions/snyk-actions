<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--gradle-9-jdk24/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--gradle-9-jdk24/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action points runs.image at a mutable tag instead of a SHA256 digest: `image: "docker://snyk/snyk:gradle-9-jdk24"`. Whoever controls that tag can change the image the action runs. Pin it as docker://snyk/snyk@sha256:<digest> # gradle-9-jdk24.

Locations:

- `action.yml:20`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/gradle-9-jdk24/action.yml b/gradle-9-jdk24/action.yml
index 838e24b..4f88649 100644
--- a/gradle-9-jdk24/action.yml
+++ b/gradle-9-jdk24/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:gradle-9-jdk24"
+  image: "docker://snyk/snyk:gradle-9-jdk24@sha256:7048283c678bc6d6d3e07a9833d0d02317f3de18623c1a9586a9f0ee88c18844"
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

Pinned runs.image to docker://snyk/snyk:gradle-9-jdk24@sha256:28b44cd2... (digest from a fresh lookup; the tag has moved since the previous harden, which used 7048283c...). The docker:// scheme and the tag are kept inline. Docker args are unchanged because they are passed as argv and no shell runs them.

