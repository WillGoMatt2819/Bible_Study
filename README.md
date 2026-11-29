# Bible Study Hub

A single-page, static tool for preparing and printing Bible study materials. The site includes sermon selection, standby lessons, passage lookup, lesson editing, printable instructor and student packets, attendance sheets, and lesson backup import/export.

## Use

Open `index.html` in a modern browser, or serve this repository with any static web host. No build step or package installation is required.

Lessons and settings are saved in the current browser's local storage; they are not synchronized between devices. Use **Export backup** periodically to save a portable copy. The sermon feed and Bible passage lookup use public third-party services, so those online features may be unavailable; sermons can also be added manually and passage text can be pasted in.

## GitHub Pages

The site is ready to publish from the repository root: `index.html` is the entry point, and the page has no external local assets or build dependencies. To enable Pages, open the repository's **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, and save. GitHub Pages is not currently configured for this repository.
