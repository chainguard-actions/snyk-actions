<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--maven-3-jdk-22/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--maven-3-jdk-22/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite step in action.yml pulls a Docker image by a mutable tag instead of a SHA256 digest: `uses: docker://snyk/snyk:maven-3-jdk-22`. Whoever controls that tag can change the image that runs. Pin it by digest, e.g. `docker://snyk/snyk@sha256:<digest> # maven-3-jdk-22`.

Locations:

- `action.yml:26`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/maven-3-jdk-22/action.yml b/maven-3-jdk-22/action.yml
index c103aef..17a6da9 100644
--- a/maven-3-jdk-22/action.yml
+++ b/maven-3-jdk-22/action.yml
@@ -23,7 +23,7 @@ runs:
       run: echo "::warning title=Deprecated Action::The action maven-3-jdk-22 is deprecated. Please visit Snyk actions at https://github.com/snyk/actions for a newer version."
 
     - name: Run Snyk scan
-      uses: docker://snyk/snyk:maven-3-jdk-22
+      uses: docker://snyk/snyk:maven-3-jdk-22@sha256:ecf2d748da32d6e62c5a7667c17e8cc3850ab042c0e981ee8a95121d4440a6d6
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

Pinned docker://snyk/snyk:maven-3-jdk-22 to its digest (sha256:ecf2d748…a6d6), keeping the tag inline. This re-applies the earlier harden's change. The args line was left exactly as upstream wrote it, because Docker args are passed as an argv list with no shell.

