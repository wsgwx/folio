# Security Policy

Folio is a desktop log viewer / text editor written in [Blood](https://github.com/anomalyco/blood).

> [!WARNING]
> Blood is early pre-alpha. Folio is built on it, and on a vendored copy of the `pkg/ui` toolkit
> (`vendor/ui`) that carries the window-manager requests the published package lacks. Neither has
> been audited. Treat it as a personal tool, not hardened software.

## Report a vulnerability

Open a private report through the repository's **Security → Report a vulnerability** (GitHub
Security Advisories) rather than a public issue. Include:

- What the problem is and which file or command it is in.
- Your operating system and architecture, and the Blood version (`blood --version`).
- The smallest file or sequence of actions that shows it.

## What is in scope

- **The document model** (`doc.blood`): memory-mapped reads, the edit buffer, and saving. A
  document past `EDIT_LIMIT` (256 MiB) stays read-only, which is deliberate.
- **The UI** (`main.blood`): the log list, the search, the match panel and the overlays.
- **The vendored toolkit** (`vendor/`): the copy of `ui` is pinned by `workspace.blood` and
  differs from upstream only by the window-manager requests it exports. Problems that come from
  upstream belong in [anomalyco/blood](https://github.com/anomalyco/blood/issues).

## What this project is not

- It does not sanitize the files it opens: a log is arbitrary bytes, decoded lossily for display.
- `vendor/` is native code with `allow_ffi: true`. It runs with the privileges of your user
  account; that is not a sandbox.
- Files written by `保存` replace the target atomically through a temporary beside it, so a
  failure never truncates the original. It does not lock the file against other writers.
