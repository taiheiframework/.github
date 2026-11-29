# CLAUDE.md

Guidance for Claude Code in this repository: **taiheiframework/.github**, the Taihei Framework
organisation's community health files. Part of the Taihei Framework; the family's rules come from
the parent folder's `CLAUDE.md` when this repo is checked out next to the other Taihei repositories.

## What it is

GitHub applies the files here to every repository in the organisation that has none of its own:
the code of conduct, the contributing guide, the security policy, the issue and pull request
templates. `profile/README.md` is the organisation's public profile page; `brand/` holds the crest
and brand files.

## Rules

- The repository is public. Nothing internal goes in it: no client names, internal URLs, private
  hosts or repositories, page ids or credentials.
- A change here changes every repository that relies on these defaults, so word it for all of them.
- There is no build: no `make validate`. The merge gate is a `taihei-reviewer` run with `kiss` and
  `opensource`.
- Work is tracked in Jira project TAIHEI; commits are `TAIHEI-12: subject` with a body that
  explains the change to a reader without access to the ticket.
