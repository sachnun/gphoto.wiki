# gphoto wiki

`gphoto` is a command-line tool for Google Photos: upload, browse, download, and manage your photos and videos. Uploads keep the original file and, by default, do not use your storage quota.

> [!WARNING]
> This is an unofficial tool. It uses a private Google API, which violates Google's terms and can get your account restricted or banned. Try it with a throwaway account first.

## Quick start

```bash
bun install -g github:sachnun/gphoto
gphoto login
gphoto whoami
gphoto upload photo.jpg
```

## Guides

| Page | What it covers |
|---|---|
| [Installation](Installation) | Install with Bun, pin a version, run from source |
| [Login and accounts](Login-and-Accounts) | `oauth_token`, cookie jars, auth data, stored profiles |
| [Uploading](Uploading) | Quality profiles, albums, filters, threads, JSON progress |
| [Browsing and downloading](Browsing-and-Downloading) | `ls`, `watch`, `download` |
| [Albums](Albums) | Create, add, rename, empty albums |
| [Trash and deletion](Trash-and-Deletion) | Trash, restore, permanent delete |
| [Storage and quota](Storage-and-Quota) | Canonical entries, dedup keys, quota accounting |
| [Configuration](Configuration) | Config file, environment variables, proxy, JSON output |
| [Recipes](Recipes) | Ready-made commands for common workflows |
| [Troubleshooting](Troubleshooting) | Login failures, network errors, unexpected results |
| [CLI reference](CLI-Reference) | Every command and flag, copied from `--help` |
| [Development](Development) | Tests, project layout, how to extend gphoto |

## Commands at a glance

| Command | What it does |
|---|---|
| `gphoto login` / `logout` | Save or remove your account |
| `gphoto whoami` | Show the current account and storage |
| `gphoto upload <path…>` | Upload files or folders |
| `gphoto ls` | List your library |
| `gphoto album` | Create and manage albums |
| `gphoto watch <target>` | Print download links |
| `gphoto download <target>` | Download original files |
| `gphoto trash` | Trash, restore, or delete items |
| `gphoto quota` | Show Google storage usage |

A `<target>` is a filename, a media key, or an album title.

## Links

- Source code: <https://github.com/sachnun/gphoto>
- Issues: <https://github.com/sachnun/gphoto/issues>
