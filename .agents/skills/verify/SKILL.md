---
name: verify
description: Render the profile README locally and check navigation after content changes.
---

# Verify the profile

Use one zsh or bash shell at the root with Marked 17.0.1 cached by npm. Use separate checkouts and evidence folders for concurrent runs. Stop on failure and clean up before relaunching.

## Launch

```sh
launch_profile() {
  unset RUN CHECKED SERVER PORT TOKEN
  EVIDENCE=${VERIFY_EVIDENCE:-$(mktemp -d)} && mkdir -p "$EVIDENCE" &&
    TOKEN=$(uuidgen) && RUN=$(mktemp -d) && mkdir "$RUN/site" &&
    printf '%s\n' "$RUN:$TOKEN" > "$RUN/.verify-profile" || return 1
  printf 'RUN=%q TOKEN=%q EVIDENCE=%q\n' "$RUN" "$TOKEN" "$EVIDENCE"
  cp README.md "$RUN/source" &&
    npm_config_cache=${npm_config_cache:-$HOME/.npm} HOME="$RUN" npx --offline --yes marked@17.0.1 -i "$RUN/source" -o "$RUN/site/index.html" &&
    cp "$RUN/site/index.html" "$RUN/rendered" || return 1
  : > "$EVIDENCE/http.log" && : > "$RUN/pid" || return 1
  HOME="$RUN" sh -c 'echo "$$" > "$1/pid" &&
    exec python3 -I -u -m http.server 0 --bind 127.0.0.1 --directory "$1/site"' sh "$RUN" >> "$EVIDENCE/http.log" 2>&1 &
  SERVER=$!
  for i in {1..100}; do
    PORT=$(awk '/^Serving HTTP/{print $6; exit}' "$EVIDENCE/http.log")
    [ -n "$PORT" ] && return 0
    sleep 0.1
  done
  return 1
}
launch_profile
```

## Doctor

```sh
doctor() {
  local listener
  CHECKED=
  [ -n "$RUN" ] && [ -n "$TOKEN" ] && [ -d "$EVIDENCE" ] && [ -n "$SERVER" ] && [ -n "$PORT" ] &&
    [ "$(cat "$RUN/.verify-profile")" = "$RUN:$TOKEN" ] &&
    [ "$(cat "$RUN/pid")" = "$SERVER" ] &&
    listener=$(lsof -nP -a -p "$SERVER" -iTCP:"$PORT" -sTCP:LISTEN -Fn) &&
    echo "$listener" | grep -Fx "n127.0.0.1:$PORT" &&
    cmp README.md "$RUN/source" && cmp "$RUN/rendered" "$RUN/site/index.html" &&
    URL=http://127.0.0.1:$PORT &&
    curl -q --noproxy '*' -m 10 -fsS "$URL/" -o "$EVIDENCE/page.html" &&
    cmp "$RUN/rendered" "$EVIDENCE/page.html" && CHECKED=$RUN
}
doctor
```

## Drive

Run the [feature checks](features/README.md) after Doctor passes. Only the rendered HTML is served over loopback.

## Evidence

Keep the files under EVIDENCE outside the checkout. Compare the observed output with each expectation.

## Clean up

In a fresh shell, paste the printed assignments first. Retry if process inspection fails.

```sh
clean_profile() {
  local pid port command_line shell_pid cwd
  [ -n "$RUN" ] && [ -n "$TOKEN" ] && [ -d "$EVIDENCE" ] &&
    [ "$(cat "$RUN/.verify-profile")" = "$RUN:$TOKEN" ] &&
    shell_pid=$(ps -p "$$" -o pid=) && [ -n "$shell_pid" ] && [ "$shell_pid" -eq "$$" ] &&
    cwd=$(lsof -a -p "$$" -d cwd -Fp) && [ "$cwd" = "$(printf 'p%s\nfcwd' "$$")" ] || return 1
  if [ -f "$RUN/pid" ] || [ -f "$RUN/rendered" ]; then
    pid=$(cat "$RUN/pid") && [ "${SERVER-$pid}" = "$pid" ] || return 1
    case "$pid" in ''|0*|1|*[^0-9]*) return 1;; esac
    if kill -0 "$pid" 2>/dev/null; then
      command_line=$(ps -ww -p "$pid" -o command=) || return 1
      case "$command_line" in
        *" -I -u -m http.server 0 --bind 127.0.0.1 --directory $RUN/site") kill "$pid" || return 1;;
        *) return 1;;
      esac
      for i in {1..50}; do kill -0 "$pid" 2>/dev/null || break; sleep 0.1; done
      kill -0 "$pid" 2>/dev/null && return 1
    fi
    port=$(awk '/^Serving HTTP/{print $6; exit}' "$EVIDENCE/http.log") || return 1
    if [ -n "$port" ]; then
      python3 -I -c 'import socket,sys; s=socket.socket(); s.setsockopt(socket.SOL_SOCKET,socket.SO_REUSEADDR,1); s.bind(("127.0.0.1",int(sys.argv[1])))' "$port" || return 1
    fi
  fi
  CHECKED=
  rm -f "${RUN:?}/site/index.html" "$RUN/source" "$RUN/rendered" "$RUN/pid" "$RUN/.verify-profile" &&
    rmdir "$RUN/site" "$RUN" && ls "$EVIDENCE" && echo "$EVIDENCE"
}
clean_profile
```

## Report

Include the build, Doctor result, actions, observed state, failures, cleanup and evidence path. Identify anything simulated or skipped.
