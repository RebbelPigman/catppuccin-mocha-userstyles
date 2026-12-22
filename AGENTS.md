# AGENTS.md

Owner: **Lambda**.

## Rules
- Before adding or heavily rewriting a site style, check upstream catppuccin/userstyles for an existing port.
- After editing any `individual/*.user.css`, regenerate the bundle: `python3 scripts/build-all.py`. Bump `VERSION` in the script when Stylus should auto-update the pack, and keep the README badge version in step.
- Bump `@version` in a per-site style whenever you change it, or Stylus will not update it.
- Git: `git add` / `git commit` any time. Push only when Rebb says **push** this turn, with `GIT_SSH_COMMAND='ssh -F ~/.ssh/config -o BatchMode=yes -o IdentitiesOnly=yes'` (plain `ssh` trips over the nobody-owned nix-store `ssh_config` include). Never force-push.
- `CLAUDE.md` / `GEMINI.md` are local, gitignored pointers to the owner's Garden files plus this file. Put shared agent rules here, not there.
- Google Search and Gemini blocks are compiled upstream LESS, not hand CSS. To refresh: fetch upstream (or a fix-PR head) `catppuccin.user.less` plus `https://userstyles.catppuccin.com/lib/std/v1.less`, replace the light/dark `prefers-color-scheme` (Search) or `.light-theme`/`.dark-theme` (Gemini) flavor calls with one `#catppuccin(mocha)`, compile with `nix shell nixpkgs#lessc -c lessc` (vars `@flavor/@lightFlavor/@darkFlavor: mocha; @accentColor: peach`), remap Search blue `#89b4fa`/`137, 180, 250` to mauve, and splice it in. Keep pack tweaks in the separate "Our overrides" blocks.
- Never paint Gemini layout wrappers (`chat-app`, `main`, `[class*=input-area]`, `rich-textarea`): it blanked the page and squared the rounded input. Change tokens only.
- Google Search blocks headless Chrome with a /sorry page on `/search`; do not spoof the user agent to get past it. For SERP work ask Rebb for a saved page (Ctrl+S, Webpage Complete), strip its `<noscript>` and `<style class="stylus">`, serve it from 127.0.0.1 with JS disabled, and inject the style matched against a google.com/search URL. Delete the copy afterwards (it holds his search).
- AI Overview / AI Mode wrappers (.FkX2oe, .IQTBxd, .DBd2Wb, .AgWCw, .X1pLC, ...) redeclare the light `--bbQxAb`/`--xhUGwc`/... palette locally; the Search overrides block redeclares it in Mocha on the same wrappers. Add new wrapper classes there when Google drifts. Gemini signed-out loads headless but needs ~12 s.
