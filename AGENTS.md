# Project maintenance

- When a user-visible feature, setting, label, or workflow changes, update the in-app guide in `index.html` in the same change.
- Keep shared instructions accurate and keep App and web instructions platform-specific. The App guide must link to the web app; the web guide must link to the App download.
- Do not hardcode the latest App version in guide text. Read it from the release version data via `fetchVersionInfo()`; update the version data when preparing a release.
- Keep the phone preview synchronized with the current draft so the user can review the guide and UI together.
