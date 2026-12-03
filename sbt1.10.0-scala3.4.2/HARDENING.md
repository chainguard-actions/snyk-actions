<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--sbt1.10.0-scala3.4.2/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--sbt1.10.0-scala3.4.2/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image uses a mutable tag instead of a SHA digest: `image: "docker://snyk/snyk:sbt1.10.0-scala3.4.2"`. Pin it to the image digest, e.g. docker://snyk/snyk@sha256:<digest> # sbt1.10.0-scala3.4.2.

Locations:

- `action.yml:20`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/sbt1.10.0-scala3.4.2/action.yml b/sbt1.10.0-scala3.4.2/action.yml
index e80f157..0ef274e 100644
--- a/sbt1.10.0-scala3.4.2/action.yml
+++ b/sbt1.10.0-scala3.4.2/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:sbt1.10.0-scala3.4.2"
+  image: "docker://snyk/snyk:sbt1.10.0-scala3.4.2@sha256:627230d43bf033532912b1c99e43ccc9737b80a0d58eada5cfac7677ecf5ee37"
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

Pinned runs.image in action.yml to docker://snyk/snyk:sbt1.10.0-scala3.4.2@sha256:082a14a2319700cf58072ec9077be27997101821aa9b6b4e883031b786ea61b8. I got this digest by looking up the tag today. The previous harden used 627230d4..., which no longer matches, so the tag now points to a different image. The docker:// scheme and the tag are kept in the reference. I left the Docker args unchanged because the runner passes them to the container as separate arguments without a shell, so they can't be injected.

