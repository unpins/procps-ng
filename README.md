# procps-ng

[procps-ng](https://gitlab.com/procps-ng/procps) — `ps`, `top`, `free`, `uptime`, `vmstat` and friends, as a single self-contained binary built natively for Linux, macOS, and Windows.

[![CI](https://github.com/unpins/procps-ng/actions/workflows/procps-ng.yml/badge.svg)](https://github.com/unpins/procps-ng/actions)
![Linux](https://img.shields.io/badge/Linux-✓-success?logo=linux&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-✓-success?logo=apple&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-✓-success?logo=windows&logoColor=white)

Part of the [unpins](https://unpins.org) catalog; install it with [`unpin`](https://github.com/unpins/unpin): `unpin install procps-ng`.

## Usage

Run a program with [unpin](https://github.com/unpins/unpin):

```bash
unpin procps-ng --unpin-program=watch -n 1 date
unpin procps-ng --unpin-program=uptime
unpin procps-ng --unpin-program=free -h
```

To install the programs onto your PATH:

```bash
unpin install procps-ng
```

`unpin install procps-ng` creates the `ps`, `top`, `free`, `watch`, `uptime`, and other commands — the Linux-only set is wider than macOS/Windows (full list: `unpin info procps-ng`, or the table below).

## Programs

| programs | Linux | macOS | Windows |
| :--- | :---: | :---: | :---: |
| `ps`, `top`, `free`, `kill`, `pgrep`, `pkill`, `pidwait`, `pidof`, `pmap`, `pwdx`, `slabtop`, `hugetop`, `sysctl`, `vmstat` | ✓ | — | — |
| `watch`, `uptime`, `tload` | ✓ | ✓ | ✓ |

The Linux-only programs read `/proc` directly; their macOS/Windows analogues are different programs entirely (e.g. macOS already ships its own `ps`/`top`/`sysctl`). The three portable programs share a single executable on each OS.

## Man pages

Each binary embeds the man pages for the programs it actually ships — read one with `unpin man procps-ng <program>`, e.g. `unpin man procps-ng ps`. Linux carries the full set (`ps`, `top`, `free`, `kill`, `pgrep`/`pkill`/`pidwait`, `pidof`, `pmap`, `pwdx`, `slabtop`, `hugetop`, `sysctl` + `sysctl.conf`, `vmstat`, `watch`, `uptime`, `tload`); macOS and Windows carry just `watch`, `uptime`, and `tload`.

## Build notes

- **Platforms.** Linux uses a static build with the full `/proc`-reading applet set. macOS and Windows ship only the portable trio (`watch`, `uptime`, `tload`); on those OSes `uptime`/`tload` route through per-OS shims (sysctl + utmpx on macOS; `clock_gettime` + `getloadavg` via Cosmopolitan on Windows), and Windows is built with Cosmopolitan.
- **Terminal.** `top`, `watch`, `slabtop` and `hugetop` link ncurses; a minimal fallback terminfo is compiled in, so they render on common terminals even without a host terminfo database (which still wins when present).
- **Not included:** `w` (musl keeps no login records; nixpkgs leaves it out
  too). The systemd columns of `ps` (`unit`, `uunit`, `slice`, …) print `?`:
  there is no static libsystemd to link.
- **Windows:** `watch` has no 8-bit/wide-character mode (the Windows terminal
  library is built without wide-character support), and `uptime` always
  reports 0 users (Windows keeps no login records).
- **Tests.** procps-ng's `make check` is a DejaGnu suite that spawns processes and matches exact `/proc` output — too environment-sensitive to run in a static-musl sandbox (nixpkgs keeps it off too), so `doCheck` is disabled. The `watch --version` smoke is the floor.

## Build locally

```bash
nix build github:unpins/procps-ng
./result/bin/procps-ng --unpin-program=free
```

Or run directly:

```bash
nix run github:unpins/procps-ng -- --unpin-program=uptime
```

The first invocation will offer to add the [unpins.cachix.org](https://unpins.cachix.org) substituter so most pulls come pre-built.

## Manual download

The [Releases](https://github.com/unpins/procps-ng/releases) page has standalone binaries for manual download.

