# octavator.github.io

Privacy policies and support pages for my published apps, served by GitHub Pages
from the default branch.

Live at **https://octavator.github.io/**

## Why this exists

Both the App Store and Google Play require a privacy policy at a public, stable
URL — Play requires one *"even for apps that do not access any personal and
sensitive user data"*, and also requires the same link to appear inside the app
itself. A store listing outlives any one deploy, so these pages live somewhere
permanent rather than alongside an app's own hosting.

One site rather than one repo per app: the next app adds a directory, not a
deployment.

## Layout

```
index.html                        directory of policies
lovereminder/privacy/index.html   Love Reminder — English + French
.nojekyll                         serve files as-is, no Jekyll build
```

`.nojekyll` matters: without it GitHub runs these through Jekyll, which ignores
directories beginning with an underscore and can rewrite paths. These are plain
static files and should be served exactly as committed.

## Adding a policy for a new app

1. `mkdir -p <app>/privacy`
2. Copy `lovereminder/privacy/index.html` and rewrite the content — keep the
   `Last updated` date honest.
3. Add a card to `index.html`.
4. Commit and push. Pages redeploys within a minute or so.

## Keeping them accurate

A privacy policy is a factual claim about what an app does, so it has to be
re-read whenever the app's data behaviour changes — adding analytics, a crash
reporter, push notifications, or any backend call. Change the app, change the
page, bump the date.
