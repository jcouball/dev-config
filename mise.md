# mise cheat sheet

[mise](https://mise.jdx.dev) installs the language runtimes on all four
machines, and some command-line tools on two of them. This page lists the mise
commands for the jobs that come up, one job to a section, with the reason for
any option whose absence gives a surprising result.

It covers the commands, which are the same on every machine. The directories
mise uses are not: sophon's differ, and
[Where mise keeps its files](#where-mise-keeps-its-files) lists them. A command
that is written differently in PowerShell is shown both ways. It does not cover
how a version change gets into a config repo and through certification. Each
repo's README has that as a playbook, linked from
[Where a version change goes next](#where-a-version-change-goes-next).

## Contents

- [What mise manages on each machine](#what-mise-manages-on-each-machine)
- [Pinned exactly, or latest](#pinned-exactly-or-latest)
- [Where mise keeps its files](#where-mise-keeps-its-files)
- [Shims and activation](#shims-and-activation)
- [See what is installed](#see-what-is-installed)
- [Check for newer versions](#check-for-newer-versions)
- [Upgrade the pinned runtimes](#upgrade-the-pinned-runtimes)
- [Set one runtime's global version](#set-one-runtimes-global-version)
- [Pin a version for one project](#pin-a-version-for-one-project)
- [Install another version beside the default](#install-another-version-beside-the-default)
- [Run a command under another version once](#run-a-command-under-another-version-once)
- [Run a gem's command with its gems kept apart](#run-a-gems-command-with-its-gems-kept-apart)
- [Use a free-threaded Python](#use-a-free-threaded-python)
- [Remove versions nothing uses](#remove-versions-nothing-uses)
- [Diagnose a setup](#diagnose-a-setup)
- [Reinstall Rust that is linked to another rustup](#reinstall-rust-that-is-linked-to-another-rustup)
- [Where a version change goes next](#where-a-version-change-goes-next)
- [How these commands were checked](#how-these-commands-were-checked)

## What mise manages on each machine

The global config is `~/.config/mise/config.toml` on every machine, and each
config repo holds it as `dot_config/mise/config.toml`. What is in it differs,
because each machine has a different package manager beside mise.

| Machine | mise installs | Why the list stops there |
| --- | --- | --- |
| Neuromancer, cortex | go, node, python, ruby, rust | Homebrew installs every other tool, and keeps it at the newest release |
| rama | the same five, and the command-line tools Ubuntu does not package or packages late | apt installs what Ubuntu carries at a usable version |
| sophon | the same five, java and ant for the JRuby build, and the linters | winget installs applications; Windows has no Homebrew |

On a Mac the rule for a new tool is this. mise takes anything a project might
need at a particular version. Homebrew takes anything installed once for the
whole machine, where the newest release is fine. A project that needs its own
version of a Homebrew tool pins it in the project's `mise.toml`, as
[Pin a version for one project](#pin-a-version-for-one-project) shows.

## Pinned exactly, or latest

Each entry in a mise config is set one of two ways, and the choice decides
which commands move it.

| Set to | Used for | Moves when |
| --- | --- | --- |
| an exact version, `ruby = "4.0.10"` | runtimes, compilers, and anything a build is tied to, such as ant | someone runs `mise upgrade --bump` or edits the file |
| `latest` | tools that only read files, such as actionlint, arbitre, shellcheck and lychee | `mise upgrade` runs, which topgrade does |

The test for a new entry: if upgrading it could make a build fail or change
what the build produces, pin it.

`latest` does not mean mise looks for a new release each time the tool runs.
mise reuses an installed version that satisfies the request, so a tool set to
`latest` stays where it is until `mise upgrade` runs.

## Where mise keeps its files

The config file is in the same place on every machine. The installed versions
and the shims are not.

| | Neuromancer, cortex, rama | sophon |
| --- | --- | --- |
| Global config | `~/.config/mise/config.toml` | `~\.config\mise\config.toml` |
| Installed versions | `~/.local/share/mise/installs` | `%LOCALAPPDATA%\mise\installs` |
| Shims | `~/.local/share/mise/shims` | `%LOCALAPPDATA%\mise\shims` |

In PowerShell, `%LOCALAPPDATA%` is written `$env:LOCALAPPDATA`. Where a later
section names a directory under `~/.local/share/mise`, read the sophon column
for it there. `mise where <tool>` prints the right install directory on any
machine.

## Shims and activation

mise puts a runtime on the `PATH` in two ways, and each machine sets up both.

- **Activation** is for an interactive shell. `mise activate` adds a hook that
  puts the real `bin` directory of each tool on the `PATH`, and changes it when
  the directory changes. The runtime a shell finds is then under mise's
  `installs` directory.
- **Shims** are for everything else: a script, a command run over ssh or
  through Rex, an editor, a git hook. mise's `shims` directory holds one entry
  for each command. mise reads the name it was called by, finds the version
  the config asks for, and runs it. The runtime a shell finds is then under
  mise's `shims` directory.

To see which of the two a shell is using, ask it where a runtime is:

```bash
command -v ruby
```

```powershell
(Get-Command ruby).Source
```

On the Macs and rama each shim is a link to the `mise` program, so it needs
nothing else on the `PATH`. That is why a tool that runs `go` or `cargo` with a
stripped `PATH`, as `brew bundle dump` does, still finds it. On sophon each
shim is an `.exe` file of its own, not a link.

## See what is installed

```bash
mise ls --global
```

Lists each tool in the global config with the version installed and the
version requested. `mise ls` without `--global` also lists every other
installed version and says which config asks for it.

```bash
mise current
```

Lists the versions in force in the current directory, which is the global set
with any project pins applied.

```bash
mise where ruby
```

```bash
mise which ruby
```

`where` prints the install directory of the version in force. `which` prints
the path of the program a command name resolves to.

## Check for newer versions

```bash
mise outdated --bump
```

Lists each tool with the version in use and the newest release.

`--bump` is required here. Without it, mise compares only within the pin, and
an exact pin has nothing newer inside it, so plain `mise outdated` prints "All
tools are up to date" when newer releases exist.

## Upgrade the pinned runtimes

```bash
mise upgrade --bump
```

Installs the newest release of each tool and rewrites its pin in the config.
An exact pin moves too: with `shellcheck = "0.10.0"` in the config, the
command installs 0.12.0 and rewrites the line to `shellcheck = "0.12.0"`.

- `--bump` is required for the same reason as in
  [Check for newer versions](#check-for-newer-versions). Plain `mise upgrade`
  moves the tools set to `latest` and leaves every exact pin alone.
- `--dry-run` prints what the command would install and rewrite, and changes
  nothing. Use it first, because the command edits the config file.
- A tool name upgrades that tool only: `mise upgrade --bump ruby`.
- `-i` shows a list to pick from.

The upgrade schedules each version it replaced for removal a day later.

The config file changed on this machine only. The config repo still has the
old pins, so `chezmoi status` reports the file as modified, and a
`chezmoi apply` would put the old pins back. Take the change to the repo
before applying anything:
[Where a version change goes next](#where-a-version-change-goes-next).

A new Ruby starts with no gems. After a Ruby upgrade, reinstall the gems used
outside a project. A project with a `Gemfile` gets its own on the next
`bundle install`.

## Set one runtime's global version

```bash
mise use -g ruby@4.0.10
```

Installs that version and writes it to the global config as an exact pin.

`-g` is what makes it global. Without it, mise writes the pin to a `mise.toml`
in the current directory, which is the next section's job.

## Pin a version for one project

```bash
cd ~/src/my-project
mise use ruby@3.4.7
```

Installs that version and writes it to `mise.toml` in the project directory.
The pin applies in that directory and below, and nowhere else. `mise use
ruby@3.4` pins the newest 3.4 release instead of one exact version.

mise also reads a `.tool-versions` file in a project, so a project that had
one under asdf needs no change. It reads `~/.tool-versions` only from the home
directory and below, which is why the global versions are in
`~/.config/mise/config.toml` and not there.

```bash
mise unuse ruby
```

Removes the pin from the project's `mise.toml`.

## Install another version beside the default

```bash
mise install ruby@3.2
```

Installs the newest 3.2 release without changing any config, so the default
stays what it was. `mise ls ruby` lists every Ruby installed. mise downloads a
prebuilt Ruby for 3.2.1 and later, and compiles an older one with ruby-build.

```bash
mise ls-remote ruby 3.4
```

Lists the releases mise can install that start with `3.4`.

## Run a command under another version once

```bash
mise exec ruby@3.4 -- ruby -v
```

Runs the command after `--` with that version on the `PATH`, and installs the
version first if it is missing. No config changes, and the default version is
unchanged afterwards.

## Run a gem's command with its gems kept apart

```bash
GEM_HOME=~/.local/share/create_github_release \
GEM_PATH=~/.local/share/create_github_release \
  mise exec ruby@4.0.10 -- \
  gem exec -g create_github_release create-github-release --help
```

Runs a command that a gem provides, under a chosen Ruby, with the gem and its
dependencies in a directory of their own. This replaces the `ruby-wrapper`
script from `jcouball/scripts`.

- `GEM_HOME` is where RubyGems installs. `GEM_PATH` is where it looks. Set
  both to the same directory. Without them, `gem exec` installs the gem and
  its dependencies into the Ruby's own gem directory, where every project on
  that Ruby sees them.
- `-g` names the gem. It is needed when the command's name differs from the
  gem's, as `create-github-release` differs from `create_github_release`.

The gems are kept apart, and the Ruby is still shared. The command sees the
gems built into that Ruby, such as `json`, and none of the gems installed into
it afterwards, such as `rake`. A gem with a C extension is compiled against
that Ruby, so the directory serves one Ruby version. Delete the directory to
get the newest release of the gem on the next run.

The command above is in POSIX shell syntax. PowerShell cannot set a variable
on the same line as the command, so on sophon it is three lines:

```powershell
$env:GEM_HOME = "$env:LOCALAPPDATA\create_github_release"
$env:GEM_PATH = $env:GEM_HOME
mise exec ruby@4.0.10 -- gem exec -g create_github_release create-github-release --help
```

The two variables stay set for the rest of that PowerShell session.

## Use a free-threaded Python

mise has no version names ending in `t`, which is how asdf offered the
free-threaded builds. A setting chooses the build instead. Put it in the
project's `mise.toml`, not the global config, because it applies to every
Python that config installs.

```toml
[tools]
python = "3.14"

[settings]
python.precompiled_flavor = "freethreaded-install_only_stripped"
```

```bash
mise install
```

`python` in that project then reports "free-threading build".

The free-threaded build installs into the same directory as the regular build
of that version, `installs/python/<version>`. If the regular build of the
version is already installed, `mise install` finds it and stops. Replace it
with `mise install -f python`, and know that every project on that version
then gets the free-threaded build.

## Remove versions nothing uses

```bash
mise prune --dry-run
```

```bash
mise prune
```

Deletes every installed version that no config mise has read asks for. Run the
dry run first: it names each version it would remove and the configs it
compared against.

mise knows a project's pin only after it has read that project's config, which
happens the first time a mise command or a shim runs in the project's
directory. A version pinned by a project mise has never been run in is not
protected, and `mise prune` deletes it. So does a version installed by hand
with `mise install`, which no config asks for.

No machine runs `mise prune` unattended. topgrade runs `mise plugins update`
and `mise upgrade` on each one and stops there, so a version installed by hand
stays until `mise prune` or `mise uninstall` is run by hand. The one removal
that needs no command is the day-later one after an upgrade, described in
[Upgrade the pinned runtimes](#upgrade-the-pinned-runtimes).

```bash
mise uninstall ruby@4.0.9
```

Removes one version.

## Diagnose a setup

```bash
mise doctor
```

Reports mise's version, settings, the configs it loaded, and any problem it
finds. Run it from a shell set up the usual way: from a shell with neither
activation nor the shims on the `PATH`, it reports "mise is not activated",
which is true of that shell and not of the machine.

```bash
mise ls --global --missing
```

Lists each tool the global config asks for that is not installed. No output
means nothing is missing.

Each repo's `verify` script checks for missing tools. The Mac and Ubuntu
scripts run this command. The Windows script reads `mise ls --current` and
fails if a row says `(missing)`.

## Reinstall Rust that is linked to another rustup

mise installs Rust through rustup, into `~/.cargo` and `~/.rustup`. If another
`rustup` is on the `PATH` when mise installs Rust, mise uses that one, and its
Rust install becomes a link into the other tool's directory. Removing the
other tool then breaks `cargo`. This happened on cortex, where asdf's rustup
was still on the `PATH` during the move to mise.

```bash
ls -l ~/.local/share/mise/installs/rust/
```

```powershell
Get-ChildItem "$env:LOCALAPPDATA\mise\installs\rust" | Format-List Name, Target
```

The version's link should point at `~/.cargo/bin`, which on sophon is
`C:\Users\james\.cargo\bin`. If it points anywhere else,
take the other rustup off the `PATH` and reinstall the version this machine
pins. The pins differ by machine, so read it first:

```bash
mise ls --global rust
```

Then put that version in place of `<version>`. The two commands are the same
in PowerShell:

```bash
mise uninstall rust@<version>
mise install rust@<version>
```

## Where a version change goes next

A command on this page that changes the global config changes it on one
machine. The config repo is what a rebuild replays and what the other machines
follow, so the change has to reach it. The steps differ by machine, and each
README has them:

| Machine | Playbook |
| --- | --- |
| Neuromancer, cortex | [Upgrade a language version](https://github.com/jcouball/mac-dev-config#upgrade-a-language-version) in mac-dev-config |
| rama | [Upgrade a language version](https://github.com/jcouball/ubuntu-dev-config#upgrade-a-language-version) in ubuntu-dev-config |
| sophon | [Upgrade a language version](https://github.com/jcouball/windows-dev-config#upgrade-a-language-version) in windows-dev-config |

A project's own `mise.toml` or `.tool-versions` is part of that project and is
committed there.

## How these commands were checked

Each command on this page was run on Neuromancer on 2026-12-21, with mise
2026.12.14, against the global config or a scratch project. The directories in
[Where mise keeps its files](#where-mise-keeps-its-files) and the two
PowerShell commands were checked on sophon, with mise 2026.12.10, and the Unix
directories on rama. The PowerShell form of the `GEM_HOME` command was run on
sophon with a scratch directory in place of the one shown. Two things were not
run as written:

- `mise prune` was run with `--dry-run` only.
- The Rust reinstall was run on cortex, where the fault was, not on
  Neuromancer. On sophon only the inspection was run: the link there is
  correct, and the reinstall was not tried.
