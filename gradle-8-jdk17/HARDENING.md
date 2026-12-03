<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--gradle-8-jdk17/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--gradle-8-jdk17/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action points to an image by a mutable tag instead of an immutable SHA digest: `image: "docker://snyk/snyk:gradle-8-jdk17"`. Anyone who can push to that tag can change the image this action runs, which makes it a supply-chain risk. Pin it to a digest, e.g. `docker://snyk/snyk@sha256:<digest> # gradle-8-jdk17`.

Locations:

- `action.yml:20`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/gradle-8-jdk17/action.yml b/gradle-8-jdk17/action.yml
index fccd0c4..f815688 100644
--- a/gradle-8-jdk17/action.yml
+++ b/gradle-8-jdk17/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:gradle-8-jdk17"
+  image: "docker://snyk/snyk:gradle-8-jdk17@sha256:a9bb09a0a4fd4c00766e71d51a5d7a6cba44db185e92620628c40fc61ad21312"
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

I pinned runs.image in action.yml to the digest the registry currently returns for this tag: docker://snyk/snyk:gradle-8-jdk17@sha256:b6f84ef84c7edf961bce6df35b9415fdd3bf5ed0d1fb6af33b7bfe2bd31c7148. The docker:// scheme and the tag are kept inline. This digest is different from the one the previous harden used (a9bb09a0...) because Snyk has since pushed a new image to the same tag. Nothing has been run to test it. I left the Docker args (command and args) exactly as upstream wrote them.

