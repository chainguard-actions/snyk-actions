<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--ruby/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--ruby/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA256 digest: `image: "docker://snyk/snyk:ruby"`. Whoever controls that tag can change the image the action runs, which is a supply-chain risk. Fix: pin it to a digest, e.g. `docker://snyk/snyk@sha256:<digest> # ruby`.

Locations:

- `action.yml:20`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/ruby/action.yml b/ruby/action.yml
index 3e407ac..0c67091 100644
--- a/ruby/action.yml
+++ b/ruby/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:ruby"
+  image: "docker://snyk/snyk:ruby@sha256:3fa3de8d6339c1d6d53fabfbfa45cab2df45e37a97a74ffc45f2731668c5424c"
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

Pinned runs.image to docker://snyk/snyk:ruby@sha256:9f4b54bfdddbab7cc80306627cad88c970e39593724e837070d1c1b58fb77769 (current digest from lookup), keeping the docker:// scheme and the tag inline. Left the Docker args as they were.

