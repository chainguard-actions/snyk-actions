<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--gradle-jdk17/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--gradle-jdk17/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite action step references a Docker image by a mutable tag, not a SHA256 digest: `uses: docker://snyk/snyk:gradle-jdk17`. If the tag is re-pushed, different code runs. Pin it to a digest, e.g. `docker://snyk/snyk@sha256:<digest> # gradle-jdk17`.

Locations:

- `action.yml:26`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/gradle-jdk17/action.yml b/gradle-jdk17/action.yml
index 7a9625d..f4aec37 100644
--- a/gradle-jdk17/action.yml
+++ b/gradle-jdk17/action.yml
@@ -23,7 +23,7 @@ runs:
       run: echo "::warning title=Deprecated Action::The action gradle-jdk17 is deprecated. Please visit Snyk actions at https://github.com/snyk/actions for a newer version."
 
     - name: Run Snyk scan
-      uses: docker://snyk/snyk:gradle-jdk17
+      uses: docker://snyk/snyk:gradle-jdk17@sha256:afedfd945ee374f2d19cbec1f97d2f4532f1cbb52388bb46b29b11dfb0d46727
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

Pinned docker://snyk/snyk:gradle-jdk17 to its digest (sha256:afedfd94...6727, which I looked up), with the tag kept inline. This is the same change the previous harden made. Args are unchanged because they're passed to the Docker container as an argv array, not run through a shell.

