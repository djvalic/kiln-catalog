# Kiln OS plugin lists

The plugin lists Kiln OS printers fetch with **Check for updates** in
Settings > Plugins (or `UPDATE_PLUGIN_CATALOG`), one per Kiln OS line:
`1.2.json` for Kiln OS 1.2, and so on. Each list names the plugins the
line offers and the exact version (git commit) of each that was tested
with it.

- `<line>.json`: the list (same format as `klipper/plugin-catalog.json`
  in Kiln OS, with `os_line` and `serial`).
- `<line>.json.sig`: its signature (RSA-3072, PKCS#1 v1.5, SHA-256) by
  Kiln OS's catalog key. Printers check it with the public key they
  carry (`/usr/share/ad5x/catalog-key.json`) and refuse a list that
  doesn't match, is for another line, or is older than the one they have.

Nothing here installs anything by itself: a plugin whose tested version
moved shows "Update available" on the printer, and updates when you tap
Update.

How lists are made and checked: [docs/plugins.md, "Plugin list
updates"](https://github.com/djvalic/kiln-os/blob/main/docs/plugins.md#plugin-list-updates).
Lists are published by hand; pull requests aren't taken here. To get a
plugin listed, see "Getting a plugin listed" in the same document.
