# Stretch Break

A desk-friendly stretching and mobility web app for guided workday breaks. Install from a compatible browser, or use it as a website.

## GitHub Pages deployment

1. Create a public repository named `stretch-break` on GitHub.
2. Add this README and the web app files to the root of the `main` branch.
3. In repository Settings > Pages, choose Deploy from a branch, `main`, `/(root)`, then Save.
4. Use the published HTTPS address shown under Pages.

## Updates

The repository root contains the complete static web app. Update it from a tested web build and increment the version in `version.json` and the service worker cache. Commit and push; Pages republishes the same URL.

Stretch history and preferences are stored locally in each browser profile. Browser reminders need the app to remain open; background delivery may be delayed. Native Windows tray controls and call detection are not included in this web edition.
