# gui-cs.github.io — redirect stub

The `gui-cs` org was renamed to `tui-cs`. GitHub Pages does not auto-redirect the
`<org>.github.io` host on rename, and individual repo names (e.g. `Terminal.Gui`)
are retired and can't be recreated to host per-project redirects.

This org-root Pages site uses `404.html` to client-side redirect every unclaimed
path under `https://gui-cs.github.io/` to the matching `https://tui-cs.github.io/`
URL (e.g. `/Terminal.Gui/docs/layout.html` → same path on tui-cs).

`gui-cs` is a reserved placeholder org. Source lives at https://github.com/tui-cs.
