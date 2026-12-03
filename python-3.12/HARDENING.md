<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--python-3.12/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--python-3.12/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag rather than a SHA digest: `image: "docker://snyk/snyk:python-3.12"`. Pin it to a digest, e.g. docker://snyk/snyk@sha256:<digest> # python-3.12.

Locations:

- `action.yml:20`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/python-3.12/action.yml b/python-3.12/action.yml
index 6f9dfb6..8b1674e 100644
--- a/python-3.12/action.yml
+++ b/python-3.12/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:python-3.12"
+  image: "docker://snyk/snyk:python-3.12@sha256:fe494a6023b2cee475eef32da971ea93944961e113af93101dab5b061364e42b"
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

Pinned runs.image to docker://snyk/snyk:python-3.12@sha256:fe24e7b482b7ac60c7f574838b95a2be9e59fd6f00280a3e543eb826da291169 (current digest from lookup), keeping the docker:// scheme and the inline tag. Docker args left unchanged.

