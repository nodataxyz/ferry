# ferry: project rules

`README.md` is the user guide and `ARCHITECTURE.md` the design: keep both in
sync with the code.

## Public repo

- Never name a client, private host, email or person from the user's work.
  Use placeholders.

## Git

Commit and push directly to `main` once all checks pass:

- `tests/run`: every suite passes.
- `shellcheck ferry ferry-prompt.sh symlink tests/run tests/*.sh`: no new findings.
- `gitleaks git .`: no leaks.
