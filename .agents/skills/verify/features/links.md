# Project navigation

Check the rendered profile without following external links.

## Sub-features

Section count, link destinations and the document root.

## How to get to it (user POV)

Open the profile and browse the project sections.

## Driving it with Python

Preconditions: Doctor passed for this run and the evidence folder is writable.

```sh
check_profile() {
  [ -n "$CHECKED" ] && [ "$CHECKED" = "$RUN" ] && doctor || return 1
  python3 -I - "$EVIDENCE/page.html" <<'PY' || return 1
from html.parser import HTMLParser
from urllib.parse import urlparse
import sys
class Profile(HTMLParser):
    def handle_starttag(self, tag, attrs):
        if tag == "a": links.append(dict(attrs)["href"])
        if tag == "h2": sections.append(tag)
links, sections = [], []
Profile().feed(open(sys.argv[1]).read())
assert len(sections) >= 4 and links
assert "https://github.com/aranlucas/grocery-mcp" in links, "Check the Grocery Shopping MCP destination"
assert all(urlparse(u).scheme == "https" and urlparse(u).hostname for u in links)
print(len(sections), "sections,", len(links), "HTTPS links")
PY
  result=$(curl -q --noproxy '*' -m 10 -sS -o /dev/null -w '%{http_code}' "$URL/.git/config") &&
    echo "$result" && [ "$result" = 404 ]
}
check_profile
```

Expect four sections, HTTPS links including the current Grocery Shopping MCP repository and a 404 for the Git metadata path.

## Gotchas

The Markdown renderer approximates GitHub. This check does not test external destinations.
