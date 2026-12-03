<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--gradle-9-jdk21/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--gradle-9-jdk21/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a tag that can change, not to a SHA digest: `image: "docker://snyk/snyk:gradle-9-jdk21"`. Pin it to a digest instead, e.g. `docker://snyk/snyk@sha256:<digest> # gradle-9-jdk21`.

Locations:

- `action.yml:20`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/gradle-9-jdk21/action.yml b/gradle-9-jdk21/action.yml
index a77b7fe..a000000 100644
--- a/gradle-9-jdk21/action.yml
+++ b/gradle-9-jdk21/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:gradle-9-jdk21"
+  image: "docker://snyk/snyk:gradle-9-jdk21@sha256:f3157423d40a6d84181f45d5c93e055b59f4e2d7aa987071a12eba2013bc341f"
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

Pinned runs.image in action.yml to docker://snyk/snyk:gradle-9-jdk21@sha256:2b4ae40ad6e2c4f1598f7e7e44a8f3f2c13a2bebd89437fbb38f45299c12b8ed. The docker:// scheme and the tag are still in place. The digest is what lookup_container_digest returned for the tag today. The previous harden used a different digest (f3157423...), so the tag has been re-pushed since then. Docker args were not changed. They are passed as an argv list with no shell, so they can't be used for injection.

