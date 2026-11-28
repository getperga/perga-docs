---
sidebar_position: 3.5
sidebar_label: Perga Capture
title: Perga Capture
description: Save selected web text, images, and files to new or existing Perga notes.
---

# Perga Capture

[Perga Capture](https://chromewebstore.google.com/detail/perga-capture/ljjfgaekiigkejildpmdncjeeccbleaf)
saves selected page text, its source link, and an optional comment to your notes.
It needs Chrome 116+ or a compatible browser with side-panel support.

1. Select text on a page and open Perga Capture.
2. Choose a title and folder for a new note, or **Add to existing note** and find a note
   by title or folder path.
3. Review the preview, then choose **Save to Perga** or **Add to note**.
4. Choose **Open note** to view the result.

Keep the panel open to collect more passages from the same page with **Add selection**.
Save before switching pages or closing the panel; unsaved content is not restored.
For a worked example, see [save selected web text to notes](https://getperga.me/guides/save-web-text-to-notes/).

## Add to an existing note

Capture adds content below the existing text. Check the selected note before saving;
use **Refresh notes** if it was moved or deleted. After a network or server error,
check the note before retrying to avoid duplicates. Reload an open editor before
editing the note so an older copy does not overwrite the addition.

Self-hosted servers need the [note append endpoint](./perga-api.md#notes).

## Images and files

- Right-click a page image, choose **Save image to Perga**, then **Load image**.
  Allow access to its host when asked. You can grant access to all sites during setup
  or allow individual hosts as needed.
- Use **Images and files** to choose files, or paste an image into the form.
- Save to a new or existing note. Images appear inline; other files become download links.
  Images within a text selection are not captured automatically.

For supported formats and server limits, see [note attachments](./note-attachments.md).
If a page image needs sign-in or cannot load, paste it or choose its file instead.
Files are sent to Perga only when you save. If an upload fails, keep the panel open
and retry there to continue with the same note and completed uploads.

