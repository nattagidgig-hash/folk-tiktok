---
pattern: Single-file HTML requires tag boundary verification after every edit
date: 2026-07-02
source: rrr: folk-tiktok-59s
concepts: [html, single-file, quality, debugging]
---

# Single-File HTML Boundary Discipline

After any edit that inserts or modifies CSS or HTML structure in a single-file app (`<style>`, `</style>`, `<section>`, `</section>`, `<div class="wrap">`, `</div>`), verify count matches before continuing. Tools:

```bash
# Check style tags match
grep -c '<style>' web/index.html
grep -c '</style>' web/index.html

# Check section tags match
grep -c '<section' web/index.html
grep -c '</section>' web/index.html

# Check wrap div
grep -c '<div class="wrap"' web/index.html
grep -c '</div>' web/index.html  # fuzzy but catches big div mismatches
```

This catches CSS leaking outside `<style>` (rendered as raw text) and misplaced section boundaries before they hit production.

## iOS Mobile Overflow Fix Stack

For single-page web apps, the complete iOS Safari overflow fix stack is:

```css
html {
  overflow-x: hidden;
  width: 100%;
}
body {
  max-width: 100vw;
  position: relative;
  overflow-x: hidden;
}
section.page {
  overflow: hidden;
  width: 100%;
}
img, video, iframe, table, pre, code {
  max-width: 100%;
}
```

One layer (`html{overflow-x:hidden}`) is **never** enough on iOS Safari.
