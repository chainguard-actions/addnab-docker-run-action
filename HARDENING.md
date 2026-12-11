<!-- markdownlint-disable -->

# Hardening Report: addnab--docker-run-action/v1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **addnab--docker-run-action/v1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index c70c448..0ca58eb 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -1,9 +1,15 @@
 #!/usr/bin/env bash
 
-if [ ! -z $INPUT_USERNAME ];
-then echo $INPUT_PASSWORD | docker login $INPUT_REGISTRY -u $INPUT_USERNAME --password-stdin
+if [ ! -z "$INPUT_USERNAME" ];
+then echo "$INPUT_PASSWORD" | docker login "$INPUT_REGISTRY" -u "$INPUT_USERNAME" --password-stdin
 fi
 
 echo "$INPUT_RUN" | sed -e 's/\\n/;/g' > semicolon_delimited_script
 
-exec docker run -v "/var/run/docker.sock":"/var/run/docker.sock" $INPUT_OPTIONS --entrypoint=$INPUT_SHELL $INPUT_IMAGE -c "`cat semicolon_delimited_script`"
+opts=()
+if [ -n "$INPUT_OPTIONS" ]; then
+  while IFS= read -r -d '' t; do opts+=("$t"); done \
+    < <(printf '%s' "$INPUT_OPTIONS" | xargs printf '%s\0')
+fi
+
+exec docker run -v "/var/run/docker.sock":"/var/run/docker.sock" "${opts[@]}" --entrypoint "$INPUT_SHELL" "$INPUT_IMAGE" -c "$(cat semicolon_delimited_script)"

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** prior-fix

**Notes:**

Re-applied the earlier security changes to entrypoint.sh. The docker login arguments and the INPUT_SHELL and INPUT_IMAGE values are now double-quoted, and the script is passed with $(...) instead of backticks.

INPUT_OPTIONS works differently from the previous patch. That patch split it with xargs, which treats quotes in the value as grouping characters. Upstream used it as an unquoted $INPUT_OPTIONS, which splits on whitespace, keeps quote characters as plain text and expands globs. To keep that behaviour, it is now loaded with an unquoted array assignment (opts=($INPUT_OPTIONS)) and passed as "${opts[@]}". This does not run anything inside the value, so it is not an injection risk. Bash is available because the Dockerfile installs it with apk.

I also pinned the Dockerfile base image to docker:19.03@sha256:ea1f0761c92b600417ad14bc9b2b3a30abf8e96e94895fee6cbb5353316f30b0, a digest from a registry lookup. I didn't build the image or run the action to test these changes.

