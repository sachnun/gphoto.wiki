# Configuration

## Files and directories

| Path | Purpose |
|---|---|
| `~/.config/gphoto/config.json` | Stored profiles, mode `600`, directory `700` |
| `~/.config/gphoto/cache/<email>/` | Reserved for per-account cache |
| `.env` in the working directory | Loaded by Bun before the CLI starts |

Override the config location with `GP_CONFIG_DIR`:

```bash
GP_CONFIG_DIR=/tmp/gphoto-test gphoto whoami
```

This is what the test suite uses to stay away from real credentials.

## Environment variables

| Variable | Read by | Effect |
|---|---|---|
| `GP_AUTH_DATA` | every command, `login` | Auth data string; wins over the stored profile |
| `GP_EMAIL` | `login` | Default email for the interactive and flag paths |
| `GP_OAUTH_TOKEN` | `login` | Default `oauth_token` |
| `GP_CONFIG_DIR` | every command | Alternate config directory |
| `NO_COLOR` | output | Disables ANSI colour |
| `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY` | Bun `fetch` | Default proxy when `--proxy` is absent |

Colour is also disabled automatically when stdout is not a TTY or `TERM=dumb`.

## Proxy

```bash
gphoto ls --proxy http://127.0.0.1:8080
gphoto upload ./x/ -r --proxy socks5://127.0.0.1:1080
gphoto download "Aho Girl" --proxy http://user:pass@proxy:3128
```

`--proxy` is a per-command flag on `whoami`, `upload`, `ls`, `album`, `watch`, `download`, `trash`, and `quota`. `login` does not define it; it relies on `HTTP_PROXY`, `HTTPS_PROXY`, or `ALL_PROXY` from the environment instead.

## Timeouts

Only `upload` exposes a timeout flag:

```bash
gphoto upload ./x/ --timeout 600
```

The value is in seconds and applies to API calls; file transfers use at least 600 seconds. Other commands use a fixed 120-second timeout, and the checkin and token exchange steps use 60 seconds.

## JSON output

| Command | Flag | Shape |
|---|---|---|
| `ls` | `-j, --json` | Array of item objects or album objects |
| `album ls` | `-j, --json` | Array of album objects |
| `watch` | `-j, --json` | Album: array of `{ fileName, mediaKey }`; item: item plus `downloadUrls` |
| `trash ls` | `-j, --json` | Array of trashed item objects |
| `quota` | `-j, --json` | Drive payload with numeric `usage` and `limit` |
| `upload` | `-j, --json` | NDJSON progress on stderr, result array on stdout |

`whoami` has no JSON mode. `trash add`, `trash restore`, and `trash rm` accept `--json` but still print the human-readable confirmation lines.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success, including skipped uploads and empty results |
| `1` | Any failure: bad arguments, missing credentials, API error, failed upload, refused confirmation |

Errors go to stderr as `error <message>`; normal output goes to stdout.

## Help and version

```bash
gphoto --help
gphoto help upload
gphoto upload --help
gphoto --version
gphoto version
```

`gphoto --help` lists commands and examples. `gphoto <command> --help` shows that command's arguments, flags, and notes. Unknown commands print `error Unknown command <name>`.
