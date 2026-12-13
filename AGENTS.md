# AGENTS.md: personal website

Jekyll site served by GitHub Pages. **This repo is public, and a push to the default branch publishes the
site.** Build and check the pages locally before pushing; after pushing, watch the Pages build to the end.

## Commands
```bash
bundle install
bundle exec jekyll serve --host 127.0.0.1    # local preview; check pages in OpenChamber's browser
```

## Rules
- Public repo: never name private repos or services; no secrets, no machine-local paths.
- `swipewise/` holds the app's privacy policy and account-deletion pages. They mirror the app's Play Store
  listing text: change one, change all three (site, app repo listing, Play Console), and tell the owner.
- `_site/` is build output; don't edit it by hand.
