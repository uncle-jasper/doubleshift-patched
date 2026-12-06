# Doubleshift Patched

A personal fork of [Doubleshift](https://github.com/Qwyntex/obsidian-doubleshift) by Qwyntex.

## Changes from upstream 2.3.0
- Fixed the "change key" dialog so new keys actually bind (listener now runs in the capture phase and is removed on close; Enter saves, Esc cancels).
- Double-pressing a shortcut's key again closes the modal it opened.
- Defaults: double Left Shift → command palette, double Right Shift → Omnisearch.

## Install with BRAT
BRAT → Add beta plugin → `uncle-jasper/doubleshift-patched`. Disable the original Doubleshift so both don't fire.
