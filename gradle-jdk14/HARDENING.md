<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--gradle-jdk14/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--gradle-jdk14/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite step pulls its container image by a mutable tag, not a SHA256 digest: `uses: docker://snyk/snyk:gradle-jdk14`. Anyone who can push to that tag can change the code this action runs. Pin it to a digest instead, e.g. `docker://snyk/snyk@sha256:<digest> # gradle-jdk14`.

Locations:

- `action.yml:26`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/gradle-jdk14/action.yml b/gradle-jdk14/action.yml
index a1ccaf0..551da68 100644
--- a/gradle-jdk14/action.yml
+++ b/gradle-jdk14/action.yml
@@ -23,7 +23,7 @@ runs:
       run: echo "::warning title=Deprecated Action::The action gradle-jdk14 is deprecated. Please visit Snyk actions at https://github.com/snyk/actions for a newer version."
 
     - name: Run Snyk scan
-      uses: docker://snyk/snyk:gradle-jdk14
+      uses: docker://snyk/snyk:gradle-jdk14@sha256:55fdd8274733724310e2864aeb3ea34bca94ce0e7f5ae32eb13da2a6544ae65e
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

Pinned docker://snyk/snyk:gradle-jdk14 to its digest (sha256:55fdd827...e65e). I kept the tag in the reference and left the docker:// scheme in place. This is the same change the previous harden made. Nothing else in the file was changed. The args are passed to the container directly, with no shell in between, so they can't be used to inject commands.

