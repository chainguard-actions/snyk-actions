<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--gradle-jdk16/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--gradle-jdk16/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite step 'Run Snyk scan' in action.yml pulls a Docker image by a tag that can change, not by a SHA digest: `uses: docker://snyk/snyk:gradle-jdk16`. Whoever controls the tag can point it at a different image. To fix it, pin the image to a digest, e.g. docker://snyk/snyk@sha256:<digest> # gradle-jdk16.

Locations:

- `action.yml:26`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/gradle-jdk16/action.yml b/gradle-jdk16/action.yml
index 7bf7b30..65c2473 100644
--- a/gradle-jdk16/action.yml
+++ b/gradle-jdk16/action.yml
@@ -23,7 +23,7 @@ runs:
       run: echo "::warning title=Deprecated Action::The action gradle-jdk16 is deprecated. Please visit Snyk actions at https://github.com/snyk/actions for a newer version."
 
     - name: Run Snyk scan
-      uses: docker://snyk/snyk:gradle-jdk16
+      uses: docker://snyk/snyk:gradle-jdk16@sha256:d32fdb0ff7a50f742c0744714a1df3c189b3f3336cd378b0cf190581a39ceee7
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

Pinned the 'Run Snyk scan' image in action.yml to docker://snyk/snyk:gradle-jdk16@sha256:d32fdb0ff7a50f742c0744714a1df3c189b3f3336cd378b0cf190581a39ceee7. I looked the digest up and it matches the previous harden, so that earlier fix is now back in place. The docker:// scheme and the tag stay in the reference, and the step's args are unchanged.

