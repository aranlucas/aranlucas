---
name: verify
description: Render the profile README locally and check navigation after content changes.
---

# Verify the profile

Run the blocks in one zsh shell at the root. Use a fresh checkout for concurrent builds. Each run owns its data and evidence. Stop on failure and run cleanup.

## Launch

```sh
RUN=$(mktemp -d) && touch "$RUN/.verify-profile" || exit 1
EVIDENCE=${VERIFY_EVIDENCE:-$(mktemp -d)}; mkdir -p "$EVIDENCE"
mkdir "$RUN/site"
npx --yes marked@17.0.1 -i README.md -o "$RUN/site/index.html" || exit 1
: > "$EVIDENCE/http.log"
python3 -u -m http.server 0 --bind 127.0.0.1 --directory "$RUN/site" > "$EVIDENCE/http.log" 2>&1 & SERVER=$!
for i in {1..50}; do PORT=$(awk '/Serving HTTP/{print $6; exit}' "$EVIDENCE/http.log"); [ -n "$PORT" ] && break; sleep 0.1; done
URL=http://127.0.0.1:$PORT
```

## Doctor

```sh
doctor() {
  CHECKED=
  lsof -nP -a -p "$SERVER" -iTCP:"$PORT" -sTCP:LISTEN &&
    [ ! README.md -nt "$RUN/site/index.html" ] &&
    curl -fsS "$URL/" -o "$EVIDENCE/page.html" &&
    cmp "$RUN/site/index.html" "$EVIDENCE/page.html" && CHECKED=$RUN
}
doctor
```

Continue only when Doctor succeeds and CHECKED equals RUN.

## Drive

Run the [feature checks](features/README.md). Only the rendered HTML is served over loopback.

## Evidence

Keep the files under EVIDENCE outside the checkout. Compare the observed output with each expectation.

## Clean up

```sh
kill "$SERVER"; wait "$SERVER" 2>/dev/null
[ -f "${RUN:?}/.verify-profile" ] && rm -rf "$RUN"
! curl -s -m 2 "$URL/" && ls "$EVIDENCE"
```

## Report

Include the build, Doctor result, actions, observed state, failures, cleanup and evidence path. Identify anything simulated or skipped.
