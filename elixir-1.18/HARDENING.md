<!-- markdownlint-disable -->

# Hardening Report: snyk--actions--elixir-1.18/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snyk--actions--elixir-1.18/v1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag rather than a SHA digest: `image: "docker://snyk/snyk:elixir-1.18"`. Whoever controls that tag can change the image the action runs. Pin it to a digest instead, e.g. `docker://snyk/snyk@sha256:<digest> # elixir-1.18`.

Locations:

- `action.yml:20`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/elixir-1.18/action.yml b/elixir-1.18/action.yml
index 837563d..7c0fe63 100644
--- a/elixir-1.18/action.yml
+++ b/elixir-1.18/action.yml
@@ -17,7 +17,7 @@ inputs:
     default: false
 runs:
   using: "docker"
-  image: "docker://snyk/snyk:elixir-1.18"
+  image: "docker://snyk/snyk:elixir-1.18@sha256:5fa0fc28aacff98d52a40295bfe289fdf040d3d7b04d984fcf7a3ded563cad4c"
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

Pinned runs.image to docker://snyk/snyk:elixir-1.18@sha256:0bba1bc2e0c437370c135c9602165c88cf5402139f7c636921601da09ad7622f (digest looked up now; it differs from the previous harden's digest, so the tag has moved since). Kept the docker:// scheme and the inline tag. Docker args left unchanged, since args passed to a container are not run through a shell.

