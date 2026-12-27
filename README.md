# Hoxorion package index

The index of the [Hoxorion package registry](https://hoxorion.org/packages): what `hxn` reads
to find a package, its versions, its dependencies and the hash of every file it installs.

**This repository is written by the registry alone.** Nobody pushes to it, the maintainers
included: a version is published from the package's repository through the site or
`hxn publish`, and the registry writes its entry here. Pull requests are not merged.

## Layout

One file per package, at a path taken from its name, as crates.io lays out its index:

| name | file |
|---|---|
| 1 character | `1/a.toml` |
| 2 characters | `2/ab.toml` |
| 3 characters | `3/a/abc.toml` (first character, name) |
| 4 or more | `st/re/streamer.toml` (first two characters, next two, name) |
| owned (`handle/name`) | `@handle/name.toml` |

Names are lowercase ASCII: letters, digits, `-` and `_`, starting with a letter. The
[advisory database](https://github.com/Hoxorion/advisory-db) uses the same paths.

## A package's file

One `[[versions]]` table per version, oldest first:

```toml
[[versions]]
name = "streamer"
vers = "1.0.0"
kind = "plugin"
license = "Apache-2.0"
repository = "https://github.com/owner/streamer"
tag = "v1.0.0"
yanked = false

[[versions.files]]
platform = "windows-x86"
into = "plugins"
url = "https://github.com/owner/streamer/releases/download/v1.0.0/streamer.dll"
size = 123456
sha256 = "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"

[versions.deps.includes]
hoxorion-stdlib = "^0.1"
```

| key | meaning |
|---|---|
| `name`, `vers` | the package and the version (SemVer) |
| `kind` | `plugin`, `gamemode`, `filterscript`, `npc` or `include` |
| `license` | SPDX expression, from the package's `package.toml` |
| `repository`, `tag` | where the source is, and the tag the version was published from |
| `files` | what to download: `platform` (`any`, `windows-x86`, `linux-x86`, `linux-x64`), its `url`, `size` and `sha256`, and the folder it goes `into`, or, for an archive, its `members` |
| `deps` | dependencies by section (`includes`, `plugins`, …), as `package.toml` has them; absent when none |
| `yanked` | `true`: not picked for new installs; a lock that already has the version keeps it |
| `deprecated` | present when the owners no longer recommend the package: `since` (Unix time), and optionally `note` and `replacement` |

TOML has no null: a key that does not apply is left out.

### Bare files and archives

Most packages publish **bare files**, each its own release asset: a plugin's `streamer.dll`
for `windows-x86` and `streamer.so` for `linux-x86`, both `into = "plugins"`, and its
`streamer.inc` for `any`, `into = "includes"`. `hxn` installs the `any` files and those of the
machine's platform.

A package of many files (a gamemode with its includes and data, a mod) may publish an
**archive** instead: `.zip`, `.tar.gz` or `.tgz`. Inside, folders mirror the project:

```
rpg.zip
  gamemodes/rpg.amx
  includes/rpg/core.inc
  scriptfiles/rpg/houses.toml
```

An archive has no `into`, since its folders say where each member goes. When the version is
published, the registry opens it and refuses a member outside `plugins/`, `gamemodes/`,
`filterscripts/`, `npcs/`, `includes/` or `scriptfiles/`, a path with `..`, a repeated path,
and more than 10,000 members or 1 GiB unpacked. It then lists every member:

```toml
[[versions.files]]
platform = "any"
url = "https://github.com/owner/rpg/releases/download/0.3.0/rpg.zip"
size = 180224
sha256 = "8f416e27d7a3c4723bfaad8eb194b7c0425452c2cbc22e0b56c333217a7ccf6a"

[[versions.files.members]]
path = "gamemodes/rpg.amx"
size = 524288
sha256 = "d814b5cd1857190173e578cb6fdcbb171b250b62d20fa4b64ca20a0cfafd5ce1"
```

`hxn` installs exactly that list. An archive that holds a file the list lacks, lacks a file it
has, or has one of another size or hash, installs nothing.

## Guarantees

- **A published version never changes.** A table is only ever added; afterwards only
  `yanked` and `deprecated` change.
- **Files stay on the author's host.** The registry stores only the hashes, taken when the
  version is published (an archive's and each of its members'); `hxn` refuses a download that
  does not match them.
- **The format is one contract.** The registry and `hxn` are tested against the same sample
  files ([contracts](https://github.com/Hoxorion/.github/tree/master/contracts)), so they cannot
  disagree on it.
- **A package hidden by a moderation decision leaves the index**, so nothing installs it any
  more. Locks that pinned it fail loudly instead of installing something else.

## Reading it

`hxn` reads the files over HTTPS from `raw.githubusercontent.com`. To use a mirror or a local
copy, point `HXN_REGISTRY_INDEX` at it (a URL or a folder). `config.toml` states the format
version for tools.

## Reporting a problem

A package that is malicious, infringes a license or impersonates another: use **Report this package** on
its page on [hoxorion.org](https://hoxorion.org/packages). A security flaw in a package goes
to the [advisory database](https://github.com/Hoxorion/advisory-db).

<p align="center">
  <a href="https://feitonobrasil.dev.br">
    <img src="https://selo.feitonobrasil.dev.br/en/colorido/1x.svg" alt="Made in Brazil" height="56">
  </a>
  <br>
  <sub>Seal by <a href="https://github.com/ctresb/feitonobrasil">Feito no Brasil</a></sub>
</p>
