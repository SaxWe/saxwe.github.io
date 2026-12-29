# SaxWe apps website

Plain web pages, with nothing to build. GitHub Pages can serve this folder as it is.

- `index.html` is the home page. It has one `<article class="app">` per app.
- `worksthere.html` is the WorksThere page, and `worksthere-privacy.html` its privacy policy.
- `updates.html` has the news for every app, newest first.
- `guides.html` lists the guides, which each have a page of their own. They help people find an app through a search.
- `site.css` has the look of every page. The colors are at the top.
- Pictures are in `img`, named after their app. Fonts are in `fonts`, with their licenses.

## Adding an app

1. Copy one `<article class="app">` in `index.html` and change its text, pictures and links.
2. Copy `worksthere.html` to `appname.html` and do the same.
3. Copy `worksthere-privacy.html` if the app needs a policy of its own.

## Adding a guide

1. Copy a guide, such as `heic-to-jpg-without-uploading.html`, and change its text, picture, title and description.
2. Add it to `guides.html`, to "Guides" in `worksthere.html` and to "More guides" in the other guides.

Every guide should help on its own, also for someone who never installs the app. When a limit or price changes, correct it in the guide, along with the month it was checked.

## Posting an update

Post one update for each version people can download, not for each code change. Say only what is in that version.

1. In `updates.html`, copy one `<article class="update">` to the top of the list and change its `id`, date and text.
2. Post the same text on Ko-fi by hand. Ko-fi has no way for programs to post, and its terms don't allow bots or other automatic means.

## When WorksThere is released

- In `worksthere.html`, replace "Coming soon" with the download button (there's a comment where it goes), and link the code.
- In `index.html`, replace "Coming soon".
- In each guide, replace the "coming soon" line with the download button.

## Donations

Ko-fi is a plain link in the footer of every page, and a button in `worksthere.html`. Don't use Ko-fi's widget: the privacy page says the site has no tracking.
