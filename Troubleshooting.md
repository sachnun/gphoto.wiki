# Troubleshooting

## `command not found: gphoto`

Bun installs global binaries into `~/.bun/bin`. Add it to `PATH`:

```bash
export PATH="$HOME/.bun/bin:$PATH"
```

Check the install with `bun pm ls -g`.

## `npx gphoto` runs a different tool

The `gphoto` package on npm is an unrelated project. Install from GitHub instead:

```bash
bun install -g github:sachnun/gphoto
bunx -p github:sachnun/gphoto gphoto --help
```

## `BadAuthentication` during login

The `oauth_token` was rejected. Common causes:

| Cause | Fix |
|---|---|
| Cookie already used | Each `oauth_token` works once; request a new one |
| Cookie expired | They are short-lived; sign in again |
| Cookie copied incompletely | Copy the whole value, without the `oauth_token=` prefix |
| Wrong account signed in | Sign out of the other Google account first |

Reopen <https://accounts.google.com/EmbeddedSetup>, sign in, copy a fresh cookie, and re-run `gphoto login`.

## `credentials rejected: auth failed: HTTP 403`

Usually the same as `BadAuthentication`: the token is stale or was already exchanged. Fetch a new cookie. If it keeps happening, try a different device id with `--android-id`.

## The browser page ends on a blank screen

That is expected. `EmbeddedSetup` finishes on an "Android Device" screen or a blank page; the `oauth_token` cookie is already set at that point. Open DevTools and copy it.

## `no credentials: run gphoto login first, or set GP_AUTH_DATA`

No profile is active. Check with:

```bash
gphoto whoami
ls -l ~/.config/gphoto/config.json
```

If the file exists but has no profiles, log in again. `GP_AUTH_DATA` also overrides the stored profile, so an empty or wrong value there causes this error.

## `HTTP 400 … Request contains an invalid argument`

The private API rejected the request body. It usually means the stored auth data is incomplete or built by an older version. Log in again to refresh the profile.

## `ECONNREFUSED` or proxy errors

Either the network is blocked or a proxy is misconfigured.

```bash
gphoto ls                      # no proxy
gphoto ls --proxy http://127.0.0.1:8080
env | grep -i proxy            # Bun also honours HTTP_PROXY/HTTPS_PROXY
```

If a proxy environment variable is set globally, override it per command or unset it.

## Uploads time out or stall on big files

Large files can exceed the request timeout. Raise it and reduce parallelism:

```bash
gphoto upload big.mkv --timeout 900 --threads 1
```

File transfer already uses at least 600 seconds; the flag mostly affects the surrounding API calls. Uploading over a slow link is faster with one thread than with several.

## Upload reports `skipped` for a file I want to replace

The SHA-1 already exists in the library, possibly as a trashed copy that the hash check still sees. Use:

```bash
gphoto upload photo.jpg --force
```

`--force` creates a new item instead of skipping. The old copy stays wherever it is, so trash and delete it if you meant to replace it.

## `not found: <target>`

`watch` and `download` match an exact file name, an exact media key, or an exact album title (case-insensitive). Partial names only work for `watch` as a last resort; `download` needs an exact match.

```bash
gphoto ls --filter part-of-name
gphoto album ls
```

Then use the full name, key, or title.

## `not a supported media file`

The extension is not in the supported list. See [Uploading](Uploading). Rename the file or convert it first; `gphoto` does not transcode.

## Album listing shows more items than `watch` returns

`gphoto album ls` reports the count Google stores, while `watch` prints the member entries present in the library state. For large or old albums the state may hold fewer members. Use the Google Photos web UI for the authoritative list.

## Trash looks empty after deleting

`gphoto trash ls` only sees entries in the library state. Permanently deleted items disappear at once, and an empty trash prints `trash is empty`. That is the normal state after `gphoto trash rm`.

## Colours leak into piped output

Colour is disabled when stdout is not a TTY. If you still see escape codes, set `NO_COLOR=1`.

## Unknown flags are ignored

Flags the command does not define are silently dropped by the CLI parser, so a typo like `gphoto ls --album` lists items instead of failing. Compare against `gphoto <command> --help` when output looks wrong.

## Still stuck

Collect the failing command, the full error line, and your `gphoto --version`, then open an issue: <https://github.com/sachnun/gphoto/issues>. Never paste a real `oauth_token` or the contents of `~/.config/gphoto/config.json`.
