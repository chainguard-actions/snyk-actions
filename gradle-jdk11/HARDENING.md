<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--gradle-jdk11/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--gradle-jdk11/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite step 'Run Snyk scan' runs `uses: docker://snyk/snyk:gradle-jdk11`. This points to a mutable Docker image tag, not an immutable `@sha256:<digest>`. Whoever controls the tag can change the image the action runs. Pin it to a digest, e.g. `docker://snyk/snyk@sha256:<digest> # gradle-jdk11`.

Locations:

- `action.yml:26`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/gradle-jdk11/action.yml b/gradle-jdk11/action.yml
index 48b4d54..1b0bd13 100644
--- a/gradle-jdk11/action.yml
+++ b/gradle-jdk11/action.yml
@@ -23,7 +23,7 @@ runs:
       run: echo "::warning title=Deprecated Action::The action gradle-jdk11 is deprecated. Please visit Snyk actions at https://github.com/snyk/actions for a newer version."
 
     - name: Run Snyk scan
-      uses: docker://snyk/snyk:gradle-jdk11
+      uses: docker://snyk/snyk:gradle-jdk11@sha256:8672ee447e8dbc3d30232b95109dc77047dc47ec6e31a61c91acbcd054c6e234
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

Pinned docker://snyk/snyk:gradle-jdk11 to its digest, sha256:8672ee447e8dbc3d30232b95109dc77047dc47ec6e31a61c91acbcd054c6e234, which I looked up from the registry. The tag stays inline, as in the previous harden. I left the args of the Docker step unchanged because the runner passes them as an argv array with no shell.

