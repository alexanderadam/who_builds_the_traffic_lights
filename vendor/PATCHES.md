# Local patches to vendored reveal.js 5.1.0

Re-apply after any reveal.js upgrade.

- `plugin/notes/speaker-view.html`, `notes.js`, `notes.esm.js`: added `<!DOCTYPE html>` before `<html lang="en">`.
  The speaker window is written with `document.write`, and without a doctype Firefox warns "This page is in Quirks Mode".
  In the minified files the string is `--\x3e\n<!DOCTYPE html>\n<html lang=\"en\">`.
