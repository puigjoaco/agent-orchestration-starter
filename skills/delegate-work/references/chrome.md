# Chrome usage

Real Chrome work uses `gpt-6.1-terra` at medium with Codex's Chrome plugin
in Codex + Claude and Codex only, through `node_repl`'s `js` tool.

## Quick start (Codex)

`@chrome` is not an importable module; never `import('@chrome')`. Load the
plugin's runtime from its installed path. Declare bindings in their own call
(a throwing call keeps no new declarations):

```js
var agent = null, browser = null, tab = null;
```

```js
agent = await (await import((await import('node:os')).homedir() + '/.codex/plugins/cache/openai-bundled/chrome/latest/scripts/browser-client.mjs')).setupBrowserRuntime();
nodeRepl.write(JSON.stringify(await agent.browsers.list()));
```

Use the row with `type: 'extension'` and `family: 'chrome'`. If there is none,
Chrome is closed or its extension is disconnected: report it. If there are
several, report them rather than guessing.

```js
browser = await agent.browsers.get('<id from that row>');
await browser.nameSession('Short task name');
tab = await browser.tabs.new();
await tab.goto('https://example.org');
nodeRepl.write(await tab.playwright.domSnapshot());
```

```js
await tab.playwright.getByRole('button', { name: 'Name from snapshot', exact: true }).click();
nodeRepl.write(await tab.playwright.domSnapshot());
```

Use a URL from the brief. Close your tab when done: `await tab.close();`.
If the module path is missing, check `~/.codex/plugins/cache/openai-bundled/chrome/`
for the installed version and report it. The plugin's `docs/` folder beside
`scripts/` covers troubleshooting, tab claiming, file uploads and screenshots.

In Claude only, use a `worker` with Claude in Chrome,
following that integration's instructions. Keep Chrome open so its extension
can connect; never close or restart Chrome to establish a connection. If the
connected browser is ambiguous, report it rather than guessing.

In T3, Codex uses its own home (`homePath` in T3's settings). If `node_repl`
is missing there, report it and point to step 2 of the README's Chrome setup.
The runtime path above is under `~/.codex`, not T3's home.

## Tab ownership

Close only tabs you created. Touch existing user tabs only when the task names
them. For Codex, set up `agent` and `browser` as above but skip `tabs.new()`;
list `browser.user.openTabs()` only to find the assigned tabs, match the exact
title and URL, then pass that returned object to `browser.user.claimTab`.
Follow the plugin's `docs/tab-claiming-chrome.md` when the brief includes a tab link. Never guess IDs, take a similar tab, or bypass a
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
