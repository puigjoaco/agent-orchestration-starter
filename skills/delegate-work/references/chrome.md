# Chrome usage

Real Chrome work uses `gpt-6.1-terra` at medium with Codex's Chrome plugin
in Codex + Claude and Codex only. Use `@chrome`, read the installed plugin's
instructions, and follow its documented bootstrap and APIs through `node_repl`.
Use the user's normal Chrome profile. Open your own new tabs for the task.

In Claude only, use a `worker` with Claude in Chrome in the same normal profile,
following that integration's instructions. Keep Chrome open so its extension
can connect; never close or restart Chrome to establish a connection. If the
connected browser is ambiguous, report it rather than guessing.

In T3, Codex uses its own home (`homePath` in T3's settings). If `@chrome` or
`node_repl` is missing there, report it and point to step 2 of the README's
Chrome setup. Use the installed plugin's troubleshooting instructions for
connection failures.

## Tab ownership

Close only tabs you created. Touch existing user tabs only when the task names
them. For Codex, list `browser.user.openTabs()` only to find the assigned tabs,
match the exact title and URL, then pass that returned object to
`browser.user.claimTab`. Follow the plugin's tab-mention instructions when the
brief includes a tab link. Never guess IDs, take a similar tab, or bypass a
claim refusal. If the named tab is absent or unavailable, report it. Leave the
user's tabs and groups intact. In Claude in Chrome, select only the exact
assigned title and URL using its documented tools.

Read a snapshot before acting and use its exact role and name for actions.
Inspect a fresh snapshot after each action; AX indices also need a fresh state.
Preserve drafts and unsaved input; open your own tab when leaving is uncertain.
Never reload an exact URL match or navigate away to test whether a draft is
safe. A missing unload dialog does not establish safety. Close your temporary
tabs when finished and leave user tabs open.

Never print passwords, codes, keys, form values or sensitive page content in
chat or reports. Follow the global Website sign-ins rules and the main skill's
browser safety rules.
