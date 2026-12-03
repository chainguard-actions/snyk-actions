<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--scala/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--scala/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite step 'Run Snyk scan' uses the Docker image `uses: docker://snyk/snyk:scala`. `scala` is a tag that can be changed to point at a different image, not an immutable SHA digest. If the tag is re-pointed or compromised, a different image runs with no change to this action. Fix: pin it to a digest, e.g. `docker://snyk/snyk@sha256:<digest> # scala`.

Locations:

- `action.yml:26`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/scala/action.yml b/scala/action.yml
index 06f1b66..0bea55d 100644
--- a/scala/action.yml
+++ b/scala/action.yml
@@ -23,7 +23,7 @@ runs:
       run: echo "::warning title=Deprecated Action::The action scala is deprecated. Please visit Snyk actions at https://github.com/snyk/actions for a newer version."
 
     - name: Run Snyk scan
-      uses: docker://snyk/snyk:scala
+      uses: docker://snyk/snyk:scala@sha256:6cfcd63270b316192bb9fc2b339b1090bac2cdb13dccf6aa776183e46c2700d1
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

Pinned docker://snyk/snyk:scala to its digest (sha256:6cfcd632...), keeping the tag inline. This matches the previous harden's patch. The Docker args were not changed.

