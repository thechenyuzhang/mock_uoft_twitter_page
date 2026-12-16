# University of Toronto • Social feed layout study

A static HTML and CSS exercise reconstructs a university profile page from a header, banner, post column and account suggestions. Everything visible comes from local markup and image files.

![Desktop view of the static profile](docs/previews/layout.png)

## How it works

Open [index.html](index.html) beside [main.css](main.css) and inspect how the banner, profile information and feed align. The [original walkthrough](runThrough.gif) preserves an earlier view.

Serve the page locally. Compare a desktop viewport with a narrow one and check the long account names and image alignment. The page has no connection to a social platform.

## Local setup

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

## Results and limits

Chromium loaded the static page with external requests blocked. This is a layout study with fixed content. It does not implement accounts, posting or live feed updates.
