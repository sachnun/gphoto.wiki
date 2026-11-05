# Login and accounts

`gphoto` signs in the way the Google Photos Android app does: it registers a device, exchanges a browser `oauth_token` for a master token, and stores that master token. Everything after login runs on the stored credentials.

## Interactive login

```bash
gphoto login
```

The prompt walks through two steps:

1. Open <https://accounts.google.com/EmbeddedSetup> in a normal browser and sign in. Google blocks headless browsers on that page, and the flow may end on a blank "Android Device" screen. That is expected.
2. Copy the `oauth_token` cookie for `https://accounts.google.com` from DevTools and paste it at the prompt.

Where to find the cookie:

| Browser | Path in DevTools |
|---|---|
| Chrome / Edge | Application → Cookies → `https://accounts.google.com` |
| Firefox | Storage → Cookies → `https://accounts.google.com` |
| Safari | Develop → Show Web Inspector → Storage → Cookies |

Paste the raw value, a `oauth_token=…` line, or a whole auth data string. `gphoto` accepts all three.

Each `oauth_token` works only once. If the exchange fails with `BadAuthentication`, request a fresh cookie and run `gphoto login` again.

## Non-interactive login

```bash
gphoto login --email you@gmail.com --oauth-token '<cookie>'
gphoto login --email you@gmail.com --cookies ./cookies.txt
gphoto login --auth-data 'androidId=…&app=com.google.android.apps.photos&…&Email=you%40gmail.com&Token=…'
```

| Flag | Input |
|---|---|
| `--email` | Google account address |
| `--oauth-token` | `oauth_token` value or a line containing it |
| `--cookies` | Netscape cookie jar with an `oauth_token` entry |
| `--android-id` | Reuse a device id instead of registering a new device |
| `--auth-data` | Ready-made auth data string; skips checkin and exchange |

`--cookies` needs `--email`. An exported jar can come from a browser extension or from `curl --cookie-jar`.

## Environment variables

| Variable | Used by | Meaning |
|---|---|---|
| `GP_EMAIL` | `login` | Default email |
| `GP_OAUTH_TOKEN` | `login` | Default `oauth_token` |
| `GP_AUTH_DATA` | `login` and every command | Auth data string; overrides stored credentials |

With `GP_EMAIL` and `GP_OAUTH_TOKEN` set, `gphoto login` runs without prompting:

```bash
export GP_EMAIL=you@gmail.com
export GP_OAUTH_TOKEN='oauth2_4/…'
gphoto login
```

A `.env` file in the current directory works too, because Bun loads it automatically.

## What gets stored

`gphoto login` verifies the credentials against Google before saving anything. The profile goes to `~/.config/gphoto/config.json` with mode `600`:

```json
{
  "version": 1,
  "activeEmail": "you@gmail.com",
  "profiles": {
    "you@gmail.com": {
      "email": "you@gmail.com",
      "authData": "androidId=…&Email=you%40gmail.com&Token=…",
      "createdAt": "2026-01-01T00:00:00.000Z"
    }
  }
}
```

The file holds a master token that grants account access. Treat it like a password.

## Multiple accounts

Each `gphoto login` makes that account active and keeps the previous profiles. To switch, log in again with the other account. To remove one:

```bash
gphoto logout                        # removes the active profile
gphoto logout --email you@gmail.com  # removes a specific profile
```

If profiles remain after logout, the first one becomes active. Per-command override without touching the config:

```bash
gphoto ls --auth-data "$(grep -o 'androidId=.*' other-account.txt)"
```

## Credential resolution order

Every command resolves credentials in this order:

1. `--auth-data <string>`
2. `GP_AUTH_DATA` environment variable
3. the active profile in `~/.config/gphoto/config.json`

`gphoto whoami` prints which source it used in the `source` row (`flag`, `GP_AUTH_DATA`, or `config`).
