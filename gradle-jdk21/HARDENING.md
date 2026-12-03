<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--gradle-jdk21/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--gradle-jdk21/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Composite step uses a Docker image by a mutable tag instead of a sha256 digest: `uses: docker://snyk/snyk:gradle-jdk21`. Pin it to a digest, e.g. docker://snyk/snyk@sha256:<digest> # gradle-jdk21.

Locations:

- `action.yml:27`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/gradle-jdk21/action.yml b/gradle-jdk21/action.yml
index 00c9a72..c99d882 100644
--- a/gradle-jdk21/action.yml
+++ b/gradle-jdk21/action.yml
@@ -23,7 +23,7 @@ runs:
       run: echo "::warning title=Deprecated Action::The action gradle-jdk21 is deprecated. Please visit Snyk actions at https://github.com/snyk/actions for a newer version."
 
     - name: Run Snyk scan
-      uses: docker://snyk/snyk:gradle-jdk21
+      uses: docker://snyk/snyk:gradle-jdk21@sha256:1af93c532fc8ff14935cb65719df5b4b9b70353cd23fe6ee8c262a579c8c4c39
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

Pinned the image to docker://snyk/snyk:gradle-jdk21@sha256:1af93c532fc8ff14935cb65719df5b4b9b70353cd23fe6ee8c262a579c8c4c39. I got the digest from lookup_container_digest and kept the tag in the reference. This is the same change the previous harden made. I left the docker args unchanged.

