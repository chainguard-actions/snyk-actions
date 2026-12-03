<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--cocoapods/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--cocoapods/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action image uses a mutable tag instead of a SHA digest: `image: "docker://snyk/snyk:cocoapods"`. Pin it to a digest, e.g. docker://snyk/snyk@sha256:<digest> # cocoapods.

Locations:

- `action.yml:19`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/cocoapods/action.yml b/cocoapods/action.yml
index e2338ba..e172f1a 100644
--- a/cocoapods/action.yml
+++ b/cocoapods/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:cocoapods"
+  image: "docker://snyk/snyk:cocoapods@sha256:fa284ecf5b0048c55b6bc5c805d76aa3fcdc0781a31a5630b41076f740f13225"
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

I pinned runs.image in action.yml to docker://snyk/snyk:cocoapods@sha256:8b503055261841ff1247c0ffc33a3e54e2483719c0b163c1b3947f7fc54d4b47. It keeps the docker:// scheme and the cocoapods tag. I got this digest from a fresh registry lookup, and it differs from the one the previous harden used (fa284ecf...): the mutable tag has moved since then, so the action now gets the newer image. The previous harden only did this same pin, so this one change covers it too. I left runs.args unchanged because a Docker action gets its args as separate arguments with no shell, so they can't be used for command injection. Nothing has been run or re-scanned after the change.

