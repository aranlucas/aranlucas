# Project navigation

Check the rendered profile without following external links.

## Sub-features

Section count, link destinations and the document root.

## How to get to it (user POV)

Open the profile and browse the project sections.

## Driving it with Python

Preconditions: Doctor passed for this run and the evidence folder is writable.

```sh
[ "$CHECKED" = "$RUN" ] && python3 - "$EVIDENCE/page.html" <<'PY'
from html.parser import HTMLParser
from urllib.parse import urlparse
import sys
class Profile(HTMLParser):
    def handle_starttag(self, tag, attrs):
        if tag == "a": links.append(dict(attrs)["href"])
        if tag == "h4": sections.append(tag)
links, sections = [], []
Profile().feed(open(sys.argv[1]).read())
assert len(sections) >= 4 and links
assert all(urlparse(u).scheme == "https" and urlparse(u).hostname for u in links)
print(len(sections), "sections,", len(links), "HTTPS links")
PY
curl -s -o /dev/null -w '%{http_code}\n' "$URL/.git/config"
```

Expect four sections, HTTPS links and a 404 for the Git metadata path.

## Gotchas

The Markdown renderer approximates GitHub. This check does not test external destinations.
