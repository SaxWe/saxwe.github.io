# SaxWe apps website

Plain web pages, with nothing to build. GitHub Pages can serve this folder as it is.

- `index.html` is the home page. It has one `<article class="app">` per app.
- `worksthere.html` is the WorksThere page, and `worksthere-privacy.html` its privacy policy.
- `site.css` has the look of every page. The colors are at the top.
- Pictures are in `img`, named after their app. Fonts are in `fonts`, with their licenses.

## Adding an app

1. Copy one `<article class="app">` in `index.html` and change its text, pictures and links.
2. Copy `worksthere.html` to `appname.html` and do the same.
3. Copy `worksthere-privacy.html` if the app needs a policy of its own.

## When WorksThere is released

- In `worksthere.html`, replace "Coming soon" with the download button (there's a comment where it goes), and link the code.
- In `index.html`, replace "Coming soon".

## When the Ko-fi page is ready

- Add a "Support SaxWe on Ko-fi" link to the footer of every page, and a button in the "Free and open source" part of `worksthere.html`. Use a plain link, not Ko-fi's widget, so the site stays free of tracking.
