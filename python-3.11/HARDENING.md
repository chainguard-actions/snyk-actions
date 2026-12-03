<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--python-3.11/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--python-3.11/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image uses a mutable tag instead of a SHA digest: `image: "docker://snyk/snyk:python-3.11"`. Pin to snyk/snyk@sha256:<digest> # python-3.11.

Locations:

- `action.yml:20`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/python-3.11/action.yml b/python-3.11/action.yml
index 7faed05..1c6d9e7 100644
--- a/python-3.11/action.yml
+++ b/python-3.11/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:python-3.11"
+  image: "docker://snyk/snyk:python-3.11@sha256:a4c57e00a5798b5ebef2517b892643088a5e8a6364fb318bad4e9f637d21167b"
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

Pinned runs.image to docker://snyk/snyk:python-3.11@sha256:9ada99c42a9124bedea44b6db48eb0cf01337d5c9bd26823d320b05f07a05234 (current digest from registry lookup; differs from the previous harden's digest because the tag has moved). Kept the docker:// scheme and inline tag. Docker args left untouched as upstream.

