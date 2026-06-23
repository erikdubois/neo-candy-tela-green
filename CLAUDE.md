# CLAUDE.md — neo-candy-tela-green

## Project overview

Standalone repo for the **neo-candy-tela-green** folder-icon theme — the same folder set as
`erikdubois/surfn-tela-green` re-based onto the neo-candy-icons fallback.

## Current state

Ships one theme: `usr/share/icons/neo-candy-tela-green/` — folders only. Packaged as `neo-candy-tela-green-icons-git`
(recipe in `~/KIRO-PKG-BUILD-ICONS/neo-candy-tela-green/`), `depends=('neo-candy-icons-git')`.

## Patterns & decisions

- Folders only; everything else inherits neo-candy-icons. `icon-theme.cache` gitignored.
  Payload reused verbatim from the Surfn counterpart; only Name/Inherits/dir name differ.
