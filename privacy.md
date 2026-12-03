---
title: Privacy policy — Responsive Peek
permalink: /privacy/
---

# Privacy policy

**Responsive Peek** (Chrome extension by Laci Builds)  
Effective date: 3 December 2026

## Summary

Responsive Peek does not collect, store on any server, share or sell any personal data. It has no
account, no analytics, no advertising and no remotely loaded code. Everything it does happens inside
your own browser.

## What the extension accesses, and why

- **Pages you choose to preview.** When you open a page in the viewer, your browser loads it directly from
  that website, just like a normal tab. The extension measures the page's layout inside your browser to
  find issues (overflow, small text, small tap targets, wide images, missing viewport meta). These results
  are shown to you and are not sent anywhere.
- **Site access.** The extension can only load sites you allow: one site at a time ("Allow on this site"),
  or all sites if you choose that in settings. You can remove access at any time in the extension's
  settings or at `chrome://extensions`.
- **Response headers in the viewer only.** To show pages inside the viewer's frames, the extension removes
  the `X-Frame-Options` and `Content-Security-Policy` headers for pages loaded in the viewer tab. Your
  normal browsing tabs are never affected.
- **Tab capture for reports.** When you export a report, the extension takes a picture of the viewer tab
  (if you have not allowed all sites, Chrome asks you first). The picture is used only to build the report
  image in your browser, and capturing stops right after.

In Chrome Web Store terms, the extension handles "website content": it reads the pages you open in the
viewer to analyse their layout and to build reports. This happens only on your device; website content is
never transmitted, stored outside your browser or shared.

## What is stored, and where

- **Settings** (viewport presets, detection thresholds, theme) are stored with `chrome.storage.sync`.
  If Chrome sync is turned on, Chrome syncs them between your own devices through your Google account;
  the developer has no access to them.
- **Viewer preferences** (zoom, highlights, sidebar, sync scroll) are stored locally with
  `chrome.storage.local`, and the theme choice in the extension's own local storage.
- **Reports** are created in your browser and saved only where you download them.

Uninstalling the extension removes all of this data from your browser.

## Sharing

No data is sold, transferred or shared with anyone. The use of information received through Chrome
extension APIs adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements.

## Changes

If this policy changes, the new version will be published on this page with a new effective date.

## Contact

Questions or concerns: open an issue at
<https://github.com/Laloka2000/responsive-peek-site/issues>.
