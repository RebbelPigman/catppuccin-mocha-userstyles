# AGENTS.md

Owner: **Lambda**.

## Rules
- Before adding or heavily rewriting a site style, check upstream catppuccin/userstyles for an existing port.
- After editing any `individual/*.user.css`, regenerate the bundle: `python3 scripts/build-all.py`. Bump `VERSION` in the script when Stylus should auto-update the pack, and keep the README badge version in step.
- Bump `@version` in a per-site style whenever you change it, or Stylus will not update it.
- Git: `git add` / `git commit` any time. Push only when Rebb says **push** this turn, with `GIT_SSH_COMMAND='ssh -F ~/.ssh/config -o BatchMode=yes -o IdentitiesOnly=yes'` (plain `ssh` trips over the nobody-owned nix-store `ssh_config` include). Never force-push.
- `CLAUDE.md` / `GEMINI.md` are local, gitignored pointers to the owner's Garden files plus this file. Put shared agent rules here, not there.
