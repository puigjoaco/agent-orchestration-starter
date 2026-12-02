# Fork additions

The upstream baseline is StantonMatt's `upstream/main`, revision `55abda0`.
The fork's 1Password helper is isolated in `skills/op-login/`:

- `SKILL.md`: discoverable sign-in workflow and setup.
- `scripts/op-login.mjs`: restored unchanged from fork revision `0855c96`.
- `scripts/public_suffix_list.dat`: unchanged pinned public-suffix data from that revision.
- `tests/op-login.test.mjs`: unchanged isolated regressions from that revision.

[NOTICE.md](NOTICE.md) records the PSL source and license.
The helper originated in `ef7ea86`, `df2e4f1` and `c53d275`; the upstream-tracking
merge `4a4ac9c` removed it. This restoration imports no other fork skills or
connector instructions.

## Chrome by default

The user wants all browser work in real Chrome's `Agent Use` profile, never
T3's built-in browser. Fork-only lines: the browser sentence in the T3 section
of `instructions/CLAUDE.md`, the first two paragraphs of "Browser and visuals"
in `skills/delegate-work/references/t3-code.md`, and the "Never pick a browser
through the plugin's own default" paragraph in
`skills/delegate-work/references/chrome.md`.

## Upstream sync

Merge or rebase upstream changes while retaining the fork additions; replacing
the tree with upstream's tree removes them. Before completing a sync, inspect
`git diff --stat upstream/main` and verify that only `skills/op-login/`, the pointer lines in
`skills/delegate-work/references/chrome.md` and the "Chrome by default" lines
above differ. Run:

```sh
node --test skills/op-login/tests/*.test.mjs
./install.sh --codex --dry-run
```

Confirm the dry run includes `op-login` for both Claude and Codex. The installer
already discovers all `skills/*/SKILL.md`; it needs no fixed-list change.
