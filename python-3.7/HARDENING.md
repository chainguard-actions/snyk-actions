<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--python-3.7/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--python-3.7/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite action step 'Run Snyk scan' uses a Docker image by a mutable tag instead of a sha256 digest: `uses: docker://snyk/snyk:python-3.7`. Whoever controls that tag can change the image it points to. Pin it to a digest, e.g. docker://snyk/snyk@sha256:<digest> # python-3.7.

Locations:

- `action.yml:26`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/python-3.7/action.yml b/python-3.7/action.yml
index 8e22e68..40a5e86 100644
--- a/python-3.7/action.yml
+++ b/python-3.7/action.yml
@@ -23,7 +23,7 @@ runs:
       run: echo "::warning title=Deprecated Action::The action python-3.7 is deprecated. Please visit Snyk actions at https://github.com/snyk/actions for a newer version."
 
     - name: Run Snyk scan
-      uses: docker://snyk/snyk:python-3.7
+      uses: docker://snyk/snyk:python-3.7@sha256:ef7933377ef62ae3c4a8301be6901a7f9d82f78376496f8834c8afee8d8ba563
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

Pinned docker://snyk/snyk:python-3.7 to its current digest (sha256:ef7933377ef62ae3c4a8301be6901a7f9d82f78376496f8834c8afee8d8ba563), which I looked up rather than copied. I kept the tag in the reference next to the digest, the same change the previous harden made. I left the docker step's with.args unchanged on purpose: the runner passes them to the container as a list, with no shell in between, so the inputs in them can't inject commands. Nothing was run to test this.

