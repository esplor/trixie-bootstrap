# Conventions

## Testing


Everything here is exercised on a real cold install in a virt-manager VM
(`debian-bootstrap-claude`, `qemu:///system`), not just linted. The script is copied in
over ssh, so the VM needs nothing on it beyond a running sshd.

The VM takes its address from libvirt's DHCP, so it needs a name before any of this is
typeable. Ask for the address, then put it in `~/.ssh/config` as
`Host virt-trixie-bootstrap`:

```sh
virsh -c qemu:///system domifaddr debian-bootstrap-claude
```

```sh
scp bootstrap.sh virt-trixie-bootstrap: && ssh -t virt-trixie-bootstrap 'sh bootstrap.sh'
```

`ssh -t` because sudo needs a tty for its password prompt. Snapshot the VM after install
and revert between runs to test the cold path; skip the revert to test the re-run path:

```sh
virsh -c qemu:///system snapshot-create-as debian-bootstrap-claude fresh
virsh -c qemu:///system snapshot-revert debian-bootstrap-claude fresh
```

Snapshot with the VM shut off. It boots UEFI from a raw NVRAM file, and libvirt refuses an
internal snapshot of it while it runs: "internal snapshots of a VM with pflash based
firmware require QCOW2 nvram format". `virsh shutdown` first, and `virsh start` after a
revert, since the snapshot is of a stopped VM.

Two snapshots: `fresh` is the OS install, and `base` is `fresh` plus `bootstrap.sh` and
`base.yml`, for testing a later playbook without redoing those. Neither should hold a copy
of the repo, so a stale one cannot run by mistake. (`fresh` predates that rule and still
has one; the copy below deletes it.)

To test the playbooks, copy the working tree in, uncommitted changes included, and replace
any copy already there rather than copying on top of it, which would keep files deleted
here. `VERSION` records what was copied: the commit, `-dirty` if tracked files changed, and
`git status --short` for the rest. The guest has no rsync before `base.yml`, hence tar.

```sh
tar cf - --exclude=.git --exclude=.venv --exclude=site --exclude=__pycache__ . |
  ssh virt-trixie-bootstrap 'rm -rf trixie-bootstrap && mkdir trixie-bootstrap &&
    tar xf - -C trixie-bootstrap'
{ git describe --always --dirty; git status --short; } |
  ssh virt-trixie-bootstrap 'cat > trixie-bootstrap/VERSION'
```

`VERSION` is written in the guest only, never in the working tree, where `git status` would
list it.

`cat ~/trixie-bootstrap/VERSION` in the guest then says which code a run used.

One trap worth knowing: do not export `LC_ALL=C` in the shell you run `ssh` from. Debian's
`/etc/ssh/ssh_config` has `SendEnv LANG LC_*` and the guest's sshd has the matching
`AcceptEnv`, so it overrides the guest's UTF-8 locale and Ansible refuses to start with
"Ansible requires the locale encoding to be UTF-8; Detected None".

## files/

Static config files the playbooks install live in `files/`, at their path on the target:
`files/etc/sysctl.d/99-swappiness.conf` is `/etc/sysctl.d/99-swappiness.conf`. So
`find files -type f` lists every system file these playbooks customize. `copy` resolves a
relative `src:` against `files/` next to the playbook, which is why the tasks say
`src: etc/...`. Each file opens with a comment naming the playbook that installs it.

What stays inline is generated, not configuration: the version stamps are written with
`content:` from variables. The Chrome source goes through `deb822_repository`, because
Google's postinst rewrites that file on every upgrade.

## tasks/

Every playbook is self-contained: it installs what it uses and runs on a machine where no
other playbook has. Setup that more than one playbook needs is written once, in `tasks/`,
and pulled in with `import_tasks`, so the copies cannot drift apart. A role would bring
`defaults/`, `meta/` and a roles path for what is a few tasks, so there are none.
`import_tasks` resolves `tasks/...` against the playbook's directory, and a `when:` on an
enclosing block applies to every imported task.

`tasks/flathub.yml` installs `flatpak` and adds Flathub as a `--system` remote, for
`niri-desktop.yml` and `3d-printing.yml`. `polkitd` is only a Recommends of flatpak, and
without it the system helper has no polkit to ask whether a user may install without sudo,
so it is named. `remote-add --if-not-exists` exits 0 silently whether or not it added
anything, so a separate `flatpak remotes` check decides whether the add runs and reports a
change.

## House style


- POSIX `sh`, shellcheck-clean, no dependency on anything outside a stock trixie install.
- Playbooks pass `ansible-lint` at the production profile.
- `--no-install-recommends` everywhere, with anything genuinely needed named explicitly.
