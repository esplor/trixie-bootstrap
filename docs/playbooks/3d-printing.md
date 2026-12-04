# 3d-printing.yml

The CAD app and the slicer: SolidCraft from its pinned release assets, OrcaSlicer from
Flathub. `-e desktop=false` installs only `solidcraft-cli`, for a headless machine.

## SolidCraft

SolidCraft is a parametric 3D CAD app, with `solidcraft-cli` as its headless command runner
and MCP server. trixie does not package it, and upstream has no apt repository, so this
installs the pinned release's own assets from `tangency-labs/solidcraft`.

### The .deb, not the Flatpak

The Flatpak only grants `--filesystem=xdg-documents`, deliberately, so `solidcraft-cli`
inside it cannot reach a project outside `~/Documents` without a `flatpak override`. Its
CLI is also only reachable as `flatpak run --command=solidcraft-cli`, which upstream does
not document. And a Flatpak remote serves whatever is latest, the same reason noctalia is
built from a tag rather than taken from its apt repository.

The versioned .deb has neither problem. It installs `solidcraft` and `solidcraft-cli` to
`/usr/bin`, declares its libraries as Depends, and is checked against the release's
`SHA256SUMS.txt`, so `solidcraft_version` is the only thing to bump.

### Desktop or CLI only

`desktop` picks the asset. `true`, the default, installs the 135 MB .deb.
`-e desktop=false` installs only `solidcraft-cli` from the 108 MB CLI tarball
into `/usr/local/bin`. The binary links nothing beyond libc, libm and libgcc, so a server
gets no Wayland, X11 or Vulkan libraries.

Each mode removes the other's install: the desktop mode deletes
`/usr/local/bin/solidcraft-cli`, which would otherwise shadow `/usr/bin/solidcraft-cli`, and
the CLI mode purges the `solidcraft` package. Without purge, dpkg keeps listing it as
`deinstall ok config-files`.

The GUI needs a running desktop session to start, which this playbook does not provide.

### Recommends, named

The .deb Recommends `mesa-vulkan-drivers`, `libegl-mesa0` and `xdg-desktop-portal`, which
`install_recommends: false` would drop. Without the Mesa drivers the viewport falls back to
the CPU, so the desktop mode names all three. The CLI mode names none of them.

The portal alone has no file dialog to show: it hands FileChooser to a backend, and the
.deb names none. The desktop mode adds `xdg-desktop-portal-gtk`, the backend flatpak
Recommends. Which backend serves the dialog is up to the session's
`DESKTOP-portals.conf` (`man portals.conf`); niri's prefers gnome, then gtk.

Without a GPU, `solidcraft-cli snapshot` draws with its own CPU rasterizer, or through
Mesa's lavapipe when `mesa-vulkan-drivers` is installed (`solidcraft-cli gpu` says which;
`SOLIDCRAFT_GPU=cpu|software` forces one). The CPU rasterizer is the faster of the two,
measured on the 4-vCPU test VM at 1920x1080, three runs each:

| Design (`bench-agent`)          | CPU rasterizer | lavapipe | CPU peak RAM | lavapipe peak RAM |
| ------------------------------- | -------------: | -------: | -----------: | ----------------: |
| `--scale 0.05`, 142 bodies      |         0.40 s | 1.14 s\* |       167 MB |            574 MB |
| default, 1280 bodies, 830k tris |         1.94 s |   3.10 s |       852 MB |           1520 MB |

\* The first lavapipe run took 2.22 s, before Mesa's shader cache was warm.

The plain model, grid and axes come out the same. What the CPU rasterizer leaves out is
what its warning lists: surface analysis colours, highlights and legends. lavapipe costs
285 MB of disk, mostly LLVM, so a server installs it only for those.

A GPU does not change that much. On a laptop with 16 threads, an RTX 3060 Laptop GPU on the
NVIDIA driver and an integrated Radeon on RADV, the same snapshots, averaged over three runs
(two at 3840x2160):

| Design, resolution     |   NVIDIA | AMD iGPU | lavapipe |    CPU |
| ---------------------- | -------: | -------: | -------: | -----: |
| 142 bodies, 1920x1080  | 0.85 s\* |   0.76 s |   1.08 s | 0.38 s |
| 1280 bodies, 1920x1080 |   2.00 s |   1.92 s |   2.61 s | 1.56 s |
| 1280 bodies, 3840x2160 |   2.04 s |   2.02 s |   3.00 s | 2.24 s |

\* The first NVIDIA run took 2.03 s, cold.

| Peak RAM               |  NVIDIA | AMD iGPU | lavapipe |     CPU |
| ---------------------- | ------: | -------: | -------: | ------: |
| 142 bodies, 1920x1080  |  286 MB |   162 MB |   612 MB |  174 MB |
| 1280 bodies, 1920x1080 |  978 MB |   926 MB |  1538 MB |  863 MB |
| 1280 bodies, 3840x2160 | 1001 MB |   926 MB |  1948 MB | 1155 MB |

The CPU rasterizer is still the fastest at 1920x1080. A GPU pays for opening the device
before it draws anything, and only at 3840x2160 is there enough drawing for both GPUs to
come out about 10% ahead. The integrated GPU keeps up with the discrete one and uses less
memory. lavapipe is last everywhere, as in the VM. The images match across all four.

They stop matching once a view analysis is on. A script step of `inspect.zebra` or
`inspect.curvature_map` before the snapshot draws stripes or curvature colours on the GPU,
and on the CPU rasterizer the plain grey model, byte for byte the same PNG for both. So a
machine without a GPU, a server on the CLI-only install included, cannot show an MCP agent
any analysis in a snapshot. Everything else renders the same.

```sh
echo '[{"command":"inspect.zebra","params":{}}]' > zebra.json
solidcraft-cli snapshot zebra.json --in design.sc --out zebra.png
```

`solidcraft-cli gpu` lists every adapter and picks the discrete GPU. To use another, limit
the Vulkan loader to its driver, which leaves the rest of the session alone:

```sh
VK_LOADER_DRIVERS_SELECT='*radeon*' solidcraft-cli snapshot ...
```

### Version checks

`dpkg-query` reports `0.51.2-1`, since nfpm appends a Debian revision, so the guard strips
it before comparing. The CLI's `--version` output is not documented, so the CLI mode writes
`/usr/local/share/solidcraft-cli-version` after the binary, as `niri-desktop.yml` does for
xwayland-satellite, and checks that the binary exists too.

### MCP

Registering the MCP server is configuration, so it stays out of the playbook:

```sh
claude mcp add solidcraft -- solidcraft-cli mcp
```

## OrcaSlicer

OrcaSlicer is installed from Flathub as `com.orcaslicer.OrcaSlicer`, an app verified as
published by orcaslicer.com. It runs on `org.gnome.Platform//50`, also from Flathub.
`tasks/flathub.yml`, shared with `niri-desktop.yml`, installs `flatpak` and adds the
system-wide Flathub remote, and OrcaSlicer is installed `--system`, next to the other
Flathub apps.

### Flathub, not the pinned release

Unlike SolidCraft, OrcaSlicer is not pinned. Each GitHub release also ships the app as a
`.flatpak` file, which could be pinned to a version, but its runtime would still come from
Flathub. The install only runs when `flatpak info --system` finds no OrcaSlicer, so a
re-run never upgrades it. `flatpak update` does, along with the other Flathub apps.

The reason the SolidCraft Flatpak was rejected does not apply. OrcaSlicer's permissions
(`flatpak info --show-permissions`) include `home`, `/media`, `/run/media` and `/mnt`, and
`devices=all`, so it can open a model anywhere in the home directory and reach a printer
over USB. Its profiles live in `~/.var/app/com.orcaslicer.OrcaSlicer`.

The CLI mode leaves an installed OrcaSlicer alone, since there is no second copy to clash
with.
