# Changelog

## 2026.06.23 — neo-candy colour split

**Install docs:** the README install section now lists the meta packages (top-level `*-icons-meta`, plus the group meta where applicable) alongside the per-variant `*-icons-git` package — replacing the outdated single `pacman -S` line.

### What Changed

Initial standalone repo. The **neo-candy-tela-green** folder icons mirror `erikdubois/surfn-tela-green` but fall
back to **neo-candy-icons** instead of Surfn. Packaged as `neo-candy-tela-green-icons-git`, depending on `neo-candy-icons-git`.

### Files Modified

- Initial scaffold + usr/share/icons/neo-candy-tela-green/
