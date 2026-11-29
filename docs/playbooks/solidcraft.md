# solidcraft.yml

SolidCraft is a parametric 3D CAD app, with `solidcraft-cli` as its headless command runner
and MCP server. trixie does not package it, and upstream has no apt repository, so this
installs the pinned release's own assets from `tangency-labs/solidcraft`.

## The .deb, not the Flatpak

The Flatpak only grants `--filesystem=xdg-documents`, deliberately, so `solidcraft-cli`
inside it cannot reach a project outside `~/Documents` without a `flatpak override`. Its
CLI is also only reachable as `flatpak run --command=solidcraft-cli`, which upstream does
not document. And a Flatpak remote serves whatever is latest, the same reason noctalia is
built from a tag rather than taken from its apt repository.

The versioned .deb has neither problem. It installs `solidcraft` and `solidcraft-cli` to
`/usr/bin`, declares its libraries as Depends, and is checked against the release's
`SHA256SUMS.txt`, so `solidcraft_version` is the only thing to bump.

## Desktop or CLI only

`solidcraft_desktop` picks the asset. `true`, the default, installs the 231 MB .deb.
`-e solidcraft_desktop=false` installs only `solidcraft-cli` from the 96 MB CLI tarball
into `/usr/local/bin`. The binary links nothing beyond libc, libm and libgcc, so a server
gets no Wayland, X11 or Vulkan libraries.

Each mode removes the other's install: the desktop mode deletes
`/usr/local/bin/solidcraft-cli`, which would otherwise shadow `/usr/bin/solidcraft-cli`, and
the CLI mode purges the `solidcraft` package. Without purge, dpkg keeps listing it as
`deinstall ok config-files`.

This playbook does not depend on `niri-desktop.yml`, but the GUI needs a running session to
start, and the file dialog needs the portal backends that playbook installs. Run it first
on a desktop.

## Recommends, named

The .deb Recommends `mesa-vulkan-drivers`, `libegl-mesa0` and `xdg-desktop-portal`, which
`install_recommends: false` would drop. Without the Mesa drivers the viewport falls back to
the CPU, so the desktop mode names all three. The CLI mode names none of them: its snapshot
renderer also uses Mesa's lavapipe when present and falls back to the CPU otherwise.

## Version checks

`dpkg-query` reports `0.51.2-1`, since nfpm appends a Debian revision, so the guard strips
it before comparing. The CLI's `--version` output is not documented, so the CLI mode writes
`/usr/local/share/solidcraft-cli-version` after the binary, as `niri-desktop.yml` does for
xwayland-satellite, and checks that the binary exists too.

## MCP

Registering the MCP server is configuration, so it stays out of the playbook:

```sh
claude mcp add solidcraft -- solidcraft-cli mcp
```
