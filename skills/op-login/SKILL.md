---
name: op-login
description: Sign in to a website in Chrome using the read-only 1Password agent vault, filling credentials and OTP directly into form locators without returning their values.
---

# Sign in with 1Password

In the Chrome worker's Node REPL, declare bindings first:

```js
var listLogins = null, fillLogin = null, fillOtp = null, logins = null, login = null, url = null;
```

Import in a separate call:

```js
({ listLogins, fillLogin, fillOtp } = await import((await import('node:os')).homedir() + '/.agents/skills/op-login/scripts/op-login.mjs'));
```

With `browser`, `tab` and the redacting `say` from delegate-work's Chrome startup:

```js
url = (await browser.tabs.list()).find(info => info.id === tab.id).url;
logins = await listLogins({ url });
say(logins);
```

Select `login` from these results by exact title or an unambiguous host match.
Read a fresh snapshot and use its exact field names, for example:

```js
await fillLogin({
  username: tab.playwright.getByRole('textbox', { name: 'Username', exact: true }),
  password: tab.playwright.getByRole('textbox', { name: 'Password', exact: true }),
}, { item: login });
```

Either locator can be omitted on two-step pages. Submit with the page's button,
then read a fresh snapshot. For saved TOTP, call
`await fillOtp(locator, { item: login })` with the current code-field locator.

## Rules

- Use only for sign-ins authorized by the user. With the agent token configured,
  check for a matching login before asking the user to sign in. Stop for a missing
  login, ambiguous account or helper refusal; never guess or retry a refusal.
- `listLogins` returns only `{ id, title, urls }` metadata, with hostnames in
  `urls`. Matching uses registrable domains, including private public suffixes.
  The fill helpers verify each field's own HTTPS document domain before reading
  credentials and again before filling; they return only success flags.
- Values go only into form locators. Never read them back or print passwords,
  tokens or OTP through `say`, `console`, implicit returns, screenshots or errors.
- The helper reads `~/.config/op-agentes/token` on each call, requires a regular
  file with mode 0600, defaults to vault `Agentes`, and finds `op` on PATH or in
  `~/.local/bin`. The token is passed only through the CLI environment. Existing
  overrides are `OP_AGENT_TOKEN_FILE`, `OP_AGENT_VAULT` and `OP_BIN`.
- If the token is absent, ask the user to sign in. Other credential-tool failures
  stop the sign-in. Follow the global Website sign-ins rules for provider consent,
  human checks and actions beyond signing in.

## Setup

1. Put only logins approved for agent use in vault `Agentes`, with their website
   URLs. Create a 1Password service account with **read items only**, limited to
   this vault; Personal/Private vaults cannot be shared with a service account.
2. Install and verify `op` using [1Password's official instructions](https://developer.1password.com/docs/cli/get-started/)
   and [signature verification](https://developer.1password.com/docs/cli/verify-downloads/).
3. Save the token using a local editor or hidden-input prompt; keep the containing
   directory mode 0700. Never put it in chat, shell history or repo files. Keep the
   1Password browser extension out of the dedicated `Agent Use` Chrome profile.
4. Verify access without printing the token:

   ```sh
   OP_SERVICE_ACCOUNT_TOKEN="$(cat ~/.config/op-agentes/token)" op vault list
   ```

   Only `Agentes` should appear. No browser extension is needed.

The installer discovers this directory automatically: Claude uses
`~/.claude/skills/op-login/`, Codex (`--codex` or `--t3`) uses
`~/.agents/skills/op-login/`. For a custom T3 Codex home, also link the skill into
that home's `skills/` alongside `delegate-work`; the installer does not do this.
The helper resolves its pinned `public_suffix_list.dat` relative to its own file.
