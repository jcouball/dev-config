# The certification script interface

Each of the three config repos certifies its rebuild with the same three
scripts: one rebuilds a clean machine from nothing, one checks a machine, and
one records a certified run as a tag. This document says what the three have in
common, so that knowing one repo's certification means knowing all three.

It covers what a person or an agent types and reads: script names, options,
output, verdicts, exit statuses, logs and the tag. It does not cover how each
repo makes its clean machine, which differs by platform, or when a change needs
a run. Each repo's README says both, and says everything needed to certify
there without opening this document.

The scripts are being brought to this interface under
[issue 3](https://github.com/jcouball/dev-config/issues/3). Until a repo's pull
request for that issue has merged, its README describes what its scripts do
today, and that can differ from what is written here.

## Contents

- [The scripts](#the-scripts)
- [The clean machine](#the-clean-machine)
- [certify](#certify)
- [verify](#verify)
- [record](#record)
- [Logs](#logs)
- [Where a repo differs](#where-a-repo-differs)
- [README headings](#readme-headings)

## The scripts

| Script | What it does | Mac and Ubuntu | Windows |
| --- | --- | --- | --- |
| certify | Rebuilds the clean machine and gives a verdict | `certification/certify.sh` | `certify.ps1` |
| verify | Checks one machine against the repo | `certification/verify.sh` | `verify.ps1` |
| record | Tags a certified commit and moves `stable` | `certification/record.sh` | `record.ps1` |

The Mac and Ubuntu scripts run from a checkout. The Windows scripts are in
`dot_local/bin` in the repo, chezmoi deploys them to `~\.local\bin`, and they
run from there. `verify.ps1` is a template, so what it expects comes from the
commit the machine was built from.

Each repo also has a script that makes the clean machine's starting point
(`prepare-base-vm.sh` on the Mac and Ubuntu, `recertify-checkpoint.ps1` on
Windows) and may have helper scripts. Those are not part of this interface.

Options are spelled the platform's way. This document writes them as bash
does, `--verify-only`, and PowerShell spells the same option `-VerifyOnly`.

## The clean machine

A full run of certify builds a clean machine: a VM made from a base image or a
checkpoint that has never seen the repo. The clean machine has the same life in
all three repos.

- A run leaves its clean machine as the rebuild left it, whatever the verdict,
  so that a failed machine can be looked at.
- The next full run replaces the clean machine. Nothing else deletes it.
- One run at a time. A second run stops while another is in progress.

## certify

### Options

| Option | Meaning |
| --- | --- |
| none | A full run of `main` |
| `--branch <name>` | A full run of a pushed branch, to certify a change before it merges |
| `--verify-only` | Run verify on the clean machine the last run left. Never a certification |
| `--no-replace` | Stop if a clean machine exists, and do not replace it |
| `--help` | Print the usage |

`--branch` and `--verify-only` cannot be given together. A branch name may hold
letters, digits, `_`, `.`, `/` and `-`, and may not start with `.`, `/` or
`-`. A name that is empty or holds anything else stops the run.

`--no-replace` stops the run in these cases:

| Repo | The run stops when |
| --- | --- |
| Mac | the certification VM exists |
| Ubuntu | the disk of the VM the last run left exists |
| Windows | the certification VM is running |

On Windows the VM is never deleted, and a run leaves it running. Turning the VM
off is how a person says it may be restored over, as deleting the VM does on
the Mac.

### Before the machine is built

A full run asks GitHub for the commit the branch is at, and stops if the branch
is not there. The clean machine clones from GitHub, so a branch has to be
pushed.

The run then compares that commit with the commit its own checks come from. On
the Mac and Ubuntu that is the checkout certify runs from. Where certify takes
verify from a checkout, the two commits have to match:

- With `--branch <name>`, `main` included, the run stops if the checkout is not
  at that commit, or if verify has uncommitted changes. For `main` the message
  never says to push: `main` takes changes through pull requests, so a change
  is certified from its own branch.
- With no option, the run builds `main` and only warns about either.

A run with no option warns because a run of `main` that certifies a change to
these scripts is made from that change's branch. `--branch main` is otherwise
the same run as no option, with the same log file names.

On Windows the clean machine checks itself with the `verify.ps1` its own apply
deployed, so the checks are always the built commit's and there is nothing to
compare.

### The run

1. Replace the clean machine and start it.
2. Run the README's "Rebuild from nothing" in the clean machine, as written.
   Every departure from the README's commands is named in the script's header.
   One departure is in every run: the README's command clones `stable`, and a
   run clones the branch being certified, always by name.
3. Read the commit and the tree the clean machine built.
4. Run verify in the clean machine.
5. Print the verdict, and write the run's result where record reads it.

### The verdict

| Run | Words | Exit status |
| --- | --- | --- |
| Full run, passed | `CERTIFIED` | 0 |
| Full run, anything else | `NOT CERTIFIED` | 1 |
| `--verify-only`, passed | `CHECKS PASSED -- NOT A CERTIFICATION` | 0 |
| `--verify-only`, anything else | `CHECKS FAILED` | 1 |
| Bad option | a usage message | 64 |

A run that stops before it reaches a verdict exits 1. No other status comes
out of a run: when the command that ran verify exits with something else, such
as ssh's 255, certify still exits 1.

`CERTIFIED` needs all of these:

- The last line verify printed is its completion record, and that record counts
  0 failed.
- The commit the clean machine built could be read.
- That commit is the one GitHub named before the machine was built. The two
  differ when the branch moved between that question and the clean machine's
  clone. A push after the clone changes neither, and does not matter: the run
  certifies the commit it names.

The exit status of the rebuild's own commands is reported and decides nothing.
A script that exits 0 has proved nothing, so verify runs whatever the status
was, and the machine is judged by what is on it.

A `--verify-only` run did not rebuild the machine and does not know which
commit the machine holds. It reports the checks and never says `CERTIFIED`.

After a `CERTIFIED` verdict certify prints the commands that record the run.

## verify

verify checks a machine by what is on it. certify runs it in the clean machine.
It also runs by itself on a real machine, to find out whether that machine
still matches the repo, and record runs it there.

What verify expects comes from the chezmoi source on the machine being
checked, which verify finds by asking chezmoi (`chezmoi source-path`). A
machine is then checked against the commit it was built from.

### Output

The output is in sections. Each section has a heading line, then one line per
check: two spaces, one of four words, two spaces, and what was checked. A line
of detail may follow, indented eight spaces.

```text
SSH server
  PASS  sshd is running
  FAIL  sshd accepts passwords
        expected passwordauthentication no
  SKIP  Tailscale signed in not verified
        the certification VM is never signed in
```

| Word | Meaning |
| --- | --- |
| `PASS` | The check was made and the machine is right |
| `FAIL` | The check was made and the machine is wrong, or the check could not be made |
| `WARN` | Something unexpected that a person should look at |
| `SKIP` | The machine cannot have the thing at all, so the check was not made |

A `SKIP` is decided by what the machine is, the way the provisioning script it
mirrors decides whether to run. It is reported on every run on that machine.
The same check is made for real on a machine that can have the thing, so on a
real machine the repo configures nothing is skipped.

Something no machine can check about itself, such as whether a client on
another machine can connect, is not a check and gets no line. The README's
"What certification cannot cover" is where it is named.
A warning that everyone is expected to ignore should be a `SKIP`, because a
warning nobody acts on teaches readers to skim warnings.

A command that fails must not read as good news. Where no output means a pass,
verify checks the command's exit status first.

### The last lines

After the last section verify prints a summary, and then its completion
record:

```text
VERIFY-COMPLETE <n> passed <n> failed <n> warnings <n> excluded
```

The completion record is the last line verify prints, with no colour codes.
certify and record require it to be the last line of the log, because a verify
that died partway must not pass as one that finished. `excluded` counts the
`SKIP` lines.

verify exits 1 if any check failed and 0 otherwise. Nothing that reads its
result trusts the exit status alone.

### Rules for checks

- Every check runs. One failed check does not stop the rest.
- The check that an interactive shell starts cleanly allows no output at all,
  and requires a zero exit. One line is what a single "command not found" from
  a startup file prints.

## record

record writes a certified run into an annotated tag on the commit, and moves
the branch `stable` to that commit. It runs on a real machine the repo
configures, after `chezmoi update` has applied the commit there. A
certification has two halves, and record joins them: certify passed on a clean
machine, and verify passes on a real machine with the same commit applied.

### Options

| Option | Meaning |
| --- | --- |
| none | Record the newest full run |
| `--dry-run` | Show the tag. Create nothing and push nothing |
| `--reason "<one line>"` | Name a trigger that is in no commit, such as an operating system upgrade |
| `--log <run>` | Record another run, named by the result certify wrote for it |
| `--commit <sha>` | Certify a commit other than the tip of `main` |
| `--help` | Print the usage |

record exits 0 when the tag is made and pushed, or shown by `--dry-run`. It
exits 1 when it stops, and says that no tag was made. A bad option exits 64.

### The tag

The tag is named `certified/<YYYY-MM-DD>-<short commit>`, with the date of the
recording and seven characters of the commit. Its message:

```text
Certified <short commit> on <YYYY-MM-DD>

Clean-machine result: <n> passed, <n> failed, <n> warnings, <n> excluded
Real-hardware result: <n> passed, <n> failed, <n> warnings, <n> excluded

Machine:      <what the clean machine was>
Host:         <the real machine's name and operating system>
Built from:   main, or "branch <name> at <short commit>"
Tree:         <the tree of the commit>
Triggered by: <the reason, only with --reason>
```

The tag and `stable` are pushed together or not at all. `stable` only moves
forward. If `stable` is already at or ahead of the commit, it stays where it
is.

### What stops record

record makes no tag in any of these cases:

- The machine is not one the repo configures.
- The run was not `CERTIFIED`.
- The commit is not on `main` on GitHub, or already has a `certified/` tag.
- `stable` holds a commit that is not a commit of `main`.
- The tree of the commit is not the tree the clean machine built.
- The verify that checked the clean machine is not the commit's.
- The chezmoi source on the machine is at another commit or has uncommitted
  changes, before verify runs or after it.
- The session cannot push to GitHub.
- verify fails on the machine, or does not print its completion record.
- verify leaves a check unmade on the machine: a warning or an excluded check.
  The clean machine excludes some checks, so a tag made past one here would
  claim a check that neither half made.

The tree comparison is what lets a branch run count. A rebase merge gives the
commits new SHAs, so the commit on `main` is never the commit a branch run
built. The two hold the same files when their trees are equal.

record tests the push with a dry run before it runs verify. Where the repo
pushes with a deploy key and that test is refused, the message names the
deploy key as what the push is meant to use, names the two git settings that
make it so, and points to "Deploy key" in the README.

## Logs

A full run writes a transcript of the rebuild, a transcript of verify, and a
result that record reads. The result names the verdict, the branch, the commit
and the tree the clean machine built, what the clean machine was, and the
verify transcript.

| | Mac and Ubuntu | Windows |
| --- | --- | --- |
| Place | `certification/logs/` in the checkout | `~\cert\<stamp>-<branch>\`, one folder per run |
| Rebuild | `bootstrap-<stamp>[-<branch>].log` | `certify.log`, and one log per step |
| verify | `verify-<stamp>[-<branch>].log` | `verify.log` |
| The verify that ran | `verify-<stamp>[-<branch>].sh` | not kept: it is the built commit's |
| Result | the last lines of the bootstrap log | `result.json` |
| record's verify | `verify-<stamp>-host-<name>.log` | `verify-<stamp>-host.log`, in the run's folder |

`<stamp>` is the time the run started, as `YYYYMMDD-HHMMSS`. `<branch>` is the
branch name with each `/` written as `-`. On the Mac and Ubuntu a run of `main`
has no branch in its file names. On Windows the folder of a run of `main` ends
in `-main`.

A `--verify-only` run writes a verify transcript and no result, so record
cannot record it.

An `--apply-branch` run on the Mac writes `apply-<stamp>-<branch>.log` and a
verify transcript, and no result, so record cannot record an `--apply-branch`
run either. Its file names have the branch for `main` too.

## Where a repo differs

The platforms force some differences, and a few are kept because changing them
buys nothing. Each repo's README says where it differs and why.

| | Mac | Ubuntu | Windows |
| --- | --- | --- | --- |
| Scripts run from | a checkout | a checkout | `~\.local\bin`, deployed |
| Clean machine | tart VM cloned from a base VM | QEMU VM cloned from a base image | Hyper-V VM restored from a checkpoint |
| Left after a run | running | shut down | running |
| Extra certify options | `--apply-branch <branch>` | `--inspect` | `-NoRestore` |
| Extra verdict condition | none | none | every step of the rebuild exits 0 |
| Pushes the tag with | the user's GitHub login | a deploy key | a deploy key |

`--apply-branch <branch>` on the Mac applies a pushed branch to the VM the last
full run left, without rebuilding the VM, and runs verify. It makes the same
checkout checks as `--branch`, and it cannot be given with `--branch`,
`--verify-only` or `--no-replace`. Its verdict is
`CHECKS PASSED -- NOT A CERTIFICATION` with exit status 0, or `CHECKS FAILED`
with exit status 1.

`--inspect` on Ubuntu starts the VM the last run left and opens a shell in it.
The VM is shut down when the shell ends.

`-NoRestore` on Windows runs the whole rebuild on the VM as it stands, without
restoring the checkpoint. It is for trying the script. Its verdict is
`NOT A CERTIFICATION` and its exit status is 2, whatever the checks found. It
differs from the other two options that leave the VM alone: `-VerifyOnly` runs
only verify, and `-NoReplace` runs nothing at all when the VM is running.

On Windows a rebuild step that stalls or exits non-zero makes the run
`NOT CERTIFIED`. The steps there run as scheduled tasks with nobody to answer
a question, and a step that stopped to ask one has failed whatever verify
finds afterwards.

PowerShell refuses an unknown parameter itself, before the script runs, with
its own message and exit status 1. Each PowerShell script declares
`[CmdletBinding()]` for that: without it PowerShell accepts an unknown
parameter in silence, and a mistyped `-VerifyOnly` would be a full run.
Options that cannot go together exit 64 in every script.

## README headings

Each README has the same headings for certification, so a reader who knows one
finds the same thing in the other two.

- "Re-certify the rebuild", under Playbooks: the procedure, with "Record a run
  and move stable" and "The certified run" inside it.
- "The base image" on the Mac and Ubuntu, "The certification VM" on Windows,
  under Playbooks: how the clean machine's starting point is made.
- "Certification", at the top level: the reasons, the findings, and "What
  certification cannot cover".
- "Deploy key", where the repo has one.
