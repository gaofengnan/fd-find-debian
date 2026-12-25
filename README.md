![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/gaofengnan/fd-find-debian/total)
![GitHub Downloads (all assets, latest release)](https://img.shields.io/github/downloads/gaofengnan/fd-find-debian/latest/total)
![GitHub Release](https://img.shields.io/github/v/release/gaofengnan/fd-find-debian)
![GitHub Release Date](https://img.shields.io/github/release-date/gaofengnan/fd-find-debian)

<h1>
   <p align="center">
     <a href="https://github.com/sharkdp/fd"><img src="https://github.com/gaofengnan/fd-find-debian/blob/main/fd-logo.svg" alt="fd Logo" width="128" style="margin-right: 20px"></a>
     <a href="https://www.debian.org/"><img src="https://github.com/gaofengnan/fd-find-debian/blob/main/debian-logo.png" alt="Debian Logo" width="104" style="margin-left: 20px"></a>
     <br>fd for Debian
   </p>
</h1>
<p align="center">
 A simple, fast and user-friendly alternative to find.
</p>

# fd for Debian

> Fork of [dariogriffo/fd-find-debian](https://github.com/dariogriffo/fd-find-debian) (MIT); the original packaging is by Dario Griffo. Served at [deb.gaofn.xyz](https://deb.gaofn.xyz) for Debian 12 (bookworm) and 13 (trixie).

This repository contains build scripts to produce the _unofficial_ Debian and
Ubuntu packages (.deb) for [fd](https://github.com/sharkdp/fd/) hosted at
[deb.gaofn.xyz](https://deb.gaofn.xyz)

**The package is called `fd-find` and the command is `fdfind`**, the same
names and the same file layout as the `fd-find` package in the official Debian
and Ubuntu archives (`/usr/bin/fd` belongs to the unrelated `fdclone` file
manager). This package carries the latest upstream release, so it replaces the
archive's `fd-find` on a normal `apt upgrade`, and it coexists with `fdclone`.

As in the archives, the binary is `/usr/lib/cargo/bin/fd` and `/usr/bin/fdfind`
is a symlink to it. To type `fd`, either put `/usr/lib/cargo/bin` first in your
`PATH` or add an alias:

```sh
alias fd=fdfind
```

Currently supported distros are:
- Debian Bookworm (v12), Trixie (v13), Forky (v14), Sid
- Ubuntu Jammy (22.04), Noble (24.04), Questing (25.10), Resolute (26.04), Stonking (26.10)

Supported architectures:
- amd64 (x86_64) - All distributions
- arm64 (aarch64) - All distributions
- armhf (32-bit ARM) - All distributions
- i386 (32-bit x86) - Debian only (the mirror carries no Ubuntu i386 packages)

Upstream only publishes Linux builds for these four architectures, so there
are no armel, ppc64el, s390x or riscv64 packages.

One package per architecture is built and shared by every suite
(`fd-find_<version>-<build>~griffo_<arch>.deb`). It ships upstream's own glibc
release binary unchanged (glibc 2.17/2.18 floor, so it runs on every supported
suite), the man page as `fdfind(1)`, and the bash, zsh and fish completions
at the archive package's paths (`fd.bash`, `_fd`, `fd.fish`) plus upstream's
`fdfind` completion shims, so both `fd<TAB>` and `fdfind<TAB>` complete. The
archive's own package has no `fdfind` completions.

### Versioning

Debian sid already ships fd 10.5.2 as `10.5.2-2` (forky: `10.5.2-1`). A
`10.5.2-1~griffo` would sort below both, so the first release of 10.5.2 here
is build 3 (`10.5.2-3~griffo`, release `10.5.2+3`). New upstream versions start
again at build 1, which sorts above any older archive version.

This is an unofficial community project to provide a package that's easy to
install on Debian. If you're looking for the fd source code, see
[fd](https://github.com/sharkdp/fd/).

## Install/Update

### The Debian way

```sh
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSL https://deb.gaofn.xyz/deb.gaofn.xyz.gpg -o /etc/apt/keyrings/deb.gaofn.xyz.gpg
sudo curl -fsSL https://deb.gaofn.xyz/deb.gaofn.xyz.sources -o /etc/apt/sources.list.d/deb.gaofn.xyz.sources
# Debian 12 (bookworm): fetch deb.gaofn.xyz-bookworm.sources instead
sudo apt update
sudo apt install -y fd-find
```

### Manual Installation

1. Download the .deb package for your architecture from
   the [Releases](https://github.com/gaofengnan/fd-find-debian/releases) page.
2. Install it with apt, so the dependencies are pulled in.

```sh
sudo apt install ./<filename>.deb
```
## Updating

To update to a new version, just follow any of the installation methods above. There's no need to uninstall the old version; it will be updated correctly.

## Building

### Build for single architecture
```sh
./build.sh <fd_find_version> <build_version> <architecture>
# Example: ./build.sh 10.5.2 3 arm64
```

### Build for all architectures
```sh
./build.sh <fd_find_version> <build_version> all
# Example: ./build.sh 10.5.2 3 all
```

## Roadmap

- [x] Produce a .deb package on GitHub Releases
- [x] Set up a debian mirror for easier updates
- [x] Multi-architecture support (amd64, arm64, armhf, i386)

## Disclaimer

- This repo is not open for issues related to fd. This repo is only for _unofficial_ Debian packaging.
