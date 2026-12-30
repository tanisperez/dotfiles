# Vesper: working on several repositories at once

`~/dev/vesper` holds telaio and the desktop apps. It is a plain folder, not a repository: every
folder in it is one, with its own issues, milestones, versions and CI. The list of projects is in
the global `CLAUDE.md`. This file only says how to work across them.

It lives in `~/dotfiles/claude/vesper/AGENTS.md`; `~/dev/vesper/AGENTS.md` is a symbolic link.

## Before touching a project

- Read its `AGENTS.md`, and `~/.claude/rust/RULES.md`, which all of them import. From this folder
  they may not be loaded by themselves. The project's file wins where the two differ.
- Run `git`, `gh`, `cargo` and `make` inside the project (`git -C ted ...`), never here.
- Look at its state first (`git status`, branch). Changes that were already there are the user's:
  they stay out of the commit.

## A change in several projects

- **Where it goes.** What more than one app needs goes to telaio, not copied into each app.
- **Order.** telaio first: change, release and tag it as section 6 of the shared rules says. Then
  each app moves to that tag. A `[patch]` to the local telaio is only for trying, and is never
  committed.
- **Versions differ.** The apps are not all on the same tag of telaio. Check the one in the
  `Cargo.toml` of each app before using a component. Nastro does not use telaio yet.
- **Commits.** One per project, each complete by itself, never one that needs another project's
  commit that is not pushed.
- **Issues.** One in each project that changes, linked to each other. A bug that comes from telaio
  or gpui has its issue in telaio.
- **Pushing** needs permission, and the permission is for the projects it names, not for all.
- **Builds.** One project at a time: each has its own `target` and they use all the memory together.
- At the end, say project by project what changed, what was checked and what is not pushed.

## Memory

What was learned in sessions opened inside a project is in
`~/.claude/projects/-home-tanis-dev-vesper-<project>/memory/`. Its `MEMORY.md` is the index: read it
before working on that project from here.
