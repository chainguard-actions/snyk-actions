<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--gradle-jdk12/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--gradle-jdk12/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

A composite step in action.yml pulls its Docker image by a mutable tag rather than an immutable SHA256 digest: `uses: docker://snyk/snyk:gradle-jdk12`. Whoever controls that tag can point it at a different image. To fix this, pin it as `docker://snyk/snyk@sha256:<digest> # gradle-jdk12`.

Locations:

- `action.yml:26`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/gradle-jdk12/action.yml b/gradle-jdk12/action.yml
index 9e6a72a..167c6e7 100644
--- a/gradle-jdk12/action.yml
+++ b/gradle-jdk12/action.yml
@@ -23,7 +23,7 @@ runs:
       run: echo "::warning title=Deprecated Action::The action gradle-jdk12 is deprecated. Please visit Snyk actions at https://github.com/snyk/actions for a newer version."
 
     - name: Run Snyk scan
-      uses: docker://snyk/snyk:gradle-jdk12
+      uses: docker://snyk/snyk:gradle-jdk12@sha256:3778c5a885c6cffa0e20bc25ebcb0229a0708365cab597ff3ff4525ff9fecc4c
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

Pinned the Docker image in action.yml to its looked-up digest. The tag stays inline, so the reference is now docker://snyk/snyk:gradle-jdk12@sha256:3778c5a885c6cffa0e20bc25ebcb0229a0708365cab597ff3ff4525ff9fecc4c. This is the same change the previous harden made. Nothing else changed: the docker step's with.args is passed to the container as arguments, not run by a shell, so it was left as upstream wrote it.

