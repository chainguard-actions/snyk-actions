<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--maven-3-jdk-17/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--maven-3-jdk-17/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA256 digest: `image: "docker://snyk/snyk:maven-3-jdk-17"`. Whoever controls that tag can change it to point at a different image. Pin it as docker://snyk/snyk@sha256:<digest> # maven-3-jdk-17.

Locations:

- `action.yml:20`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/maven-3-jdk-17/action.yml b/maven-3-jdk-17/action.yml
index be9e4af..3de2c96 100644
--- a/maven-3-jdk-17/action.yml
+++ b/maven-3-jdk-17/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:maven-3-jdk-17"
+  image: "docker://snyk/snyk:maven-3-jdk-17@sha256:d78502400dd63d8fa7e4e268e0b6728ffdd987c5e900da2b9eb5dfe05143ce20"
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

Pinned runs.image in action.yml to the digest returned by the lookup tool. It now reads docker://snyk/snyk:maven-3-jdk-17@sha256:93605672cc9028dfc866022c7d6f4eb309a668908a60a294d0aa8da9b68dcd5a. The docker:// scheme and the tag are still inline. The finding's suggested form, with the tag moved into a comment, was not used because the rules for image references say to keep the tag inline. The previous harden used a different, older digest (d785024...); the current one from the lookup tool is used here. The tag has been re-pointed since, which may change which image runs. Docker args (snyk, inputs.command, inputs.args) were left exactly as upstream had them. Nothing was run to test the change.

