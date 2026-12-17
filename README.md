# University of Toronto · Reconstructing a profile with CSS

I recreated a university Twitter profile to understand how a few alignment decisions hold a crowded page together. The full-width banner scales with the window. The profile and timeline below it follow a fixed layout.

![Desktop view of the static profile](docs/previews/layout.png)

## Where the 20-pixel gap comes from

[The stylesheet](main.css#L72-L108) places the profile 50 pixels from the left. Its 300-pixel content box and two 10-pixel padding edges put the right edge at 370. The timeline begins at 390. That leaves 20 pixels of space before the posts.

| Element | Layout choice | What to inspect when resizing |
|---|---|---|
| Account suggestions | Clears the left float | Stays below the profile |
| Timeline | 600 px wide with a 390 px left margin | The right edge needs 990 px of horizontal space |
| Post image | Maximum width of 500 px | Alignment with the text beside the avatar |

The fixed measurements make the desktop composition predictable. They also explain why a narrow window can clip content. This is a static HTML and CSS study with no live account or posting features.

<details>
<summary>Preview and inspect the layout</summary>

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/` and compare [the markup](index.html) with the [original walkthrough](runThrough.gif). Inspect the layout just above and below 990 CSS pixels. The page loaded in Chromium with external requests blocked. Narrow-screen behavior is a separate visual check.

</details>
