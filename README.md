# Janjo Inventory System: releases

Signed Android builds of the Janjo Inventory System app. The app checks here for updates and installs them itself; nothing in this repo needs to be opened by hand.

- Source code: the private `Janjo-Software/inventory` repo.
- Each [release](../../releases) has the APK and a `version.json` that the app reads from `releases/latest/download/version.json`.
- Builds are signed with the company's release key. Android only installs an update when its signature matches the installed app.

Releases are published by the release script in the source repo. Don't edit or upload files here by hand.
