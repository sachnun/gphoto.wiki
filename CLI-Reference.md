# CLI reference

Generated from `gphoto --help` and each subcommand's `--help` on version `0.1.0`. Run `gphoto <command> --help` for the same text on your installed version.

## gphoto

```
gphoto v0.1.0 — Google Photos CLI

USAGE
  gphoto <command> [options]

SUBCOMMANDS
  login     Authenticate and store credentials
  logout    Remove stored credentials
  whoami    Show the active account and quota status
  upload    Upload files or directories
  ls        List library items or albums
  album     Create, rename, and manage albums
  watch     Print signed direct-download URLs
  download  Download original files
  trash     List, trash, restore, or delete items
  quota     Show Google storage usage

OPTIONS
  -h, --help  Show this help

EXAMPLES
  gphoto login
  gphoto upload ./anime/ -r --album "Aho Girl" --threads 4
  gphoto ls --videos
  gphoto watch "Aho Girl"
  gphoto quota
```

## gphoto login

```
USAGE
  gphoto login [options]

OPTIONS
  --email <address>      Google account email
  --oauth-token <value>  oauth_token cookie (raw value or whole line)
  --cookies <file>       Netscape cookie jar containing oauth_token
  --android-id <hex>     Reuse an existing androidId instead of checking in
  --auth-data <string>   Store a ready-made auth data string
  -h, --help             Show this help

Environment  GP_EMAIL, GP_OAUTH_TOKEN, GP_AUTH_DATA
```

## gphoto logout

```
USAGE
  gphoto logout [options]

OPTIONS
  --email <address>  Account email (default: active profile)
  -h, --help         Show this help
```

## gphoto whoami

```
USAGE
  gphoto whoami [options]

OPTIONS
  --auth-data <string>  Override stored credentials
  --proxy <url>         HTTP proxy
  -h, --help            Show this help
```

## gphoto upload

```
USAGE
  gphoto upload [options] <path...>

ARGUMENTS
  <path>  File or directory

OPTIONS
  -a, --album <name>    Create an album with this name ("AUTO" = per directory)
  --album-id <key>      Add uploads to an existing album
  -r, --recursive       Recurse into subdirectories
  -f, --force           Upload even if the file already exists
  --saver               Upload in storage-saver quality
  --use-quota           Charge the upload to your quota (Pixel 8 profile)
  --delete-from-host    Delete local files after a successful upload
  --threads <n>         Parallel uploads
  --filter <text>       Only upload paths matching this text
  --exclude             Invert --filter
  --regex               Treat --filter as a regular expression
  --ignore-case         Case-insensitive --filter
  -j, --json            Emit NDJSON progress on stderr, JSON result on stdout
  --proxy <url>         HTTP proxy
  --timeout <seconds>   Request timeout in seconds
  --auth-data <string>  Override stored credentials
  -h, --help            Show this help

Albums  --album AUTO creates one album per source directory.
```

## gphoto ls

```
USAGE
  gphoto ls [options]

OPTIONS
  --all                 Show every item
  --limit <n>           Max rows
  --albums              List albums instead of items
  --videos              Only videos
  --trash               List trashed items
  --filter <text>       Filter by filename or album title
  -j, --json            Output JSON
  --auth-data <string>  Override stored credentials
  --proxy <url>         HTTP proxy
  -h, --help            Show this help
```

## gphoto album

```
USAGE
  gphoto album [options] <subcommand>

SUBCOMMANDS
  ls      List albums
  create  Create an album from files already in the library
  add     Add library files to an existing album
  rename  Rename an album
  rm      Move album-only entries to trash
```

### gphoto album ls

```
OPTIONS
  -j, --json            Output JSON
  --auth-data <string>  Override stored credentials
  --proxy <url>         HTTP proxy
  -h, --help            Show this help
```

### gphoto album create

```
USAGE
  gphoto album create [options] <name>

ARGUMENTS
  <name>  Album name

OPTIONS
  -r, --recursive       Recurse into directories
  --auth-data <string>  Override stored credentials
  --proxy <url>         HTTP proxy
  -h, --help            Show this help
```

### gphoto album add

```
USAGE
  gphoto album add [options] <album-key>

ARGUMENTS
  <album-key>  Album key

OPTIONS
  -r, --recursive       Recurse into directories
  --auth-data <string>  Override stored credentials
  --proxy <url>         HTTP proxy
  -h, --help            Show this help
```

### gphoto album rename

```
USAGE
  gphoto album rename [options] <album-key> <title>

ARGUMENTS
  <album-key>  Album key
  <title>      New title

OPTIONS
  --auth-data <string>  Override stored credentials
  --proxy <url>         HTTP proxy
  -h, --help            Show this help
```

### gphoto album rm

```
USAGE
  gphoto album rm [options] <album-key>

ARGUMENTS
  <album-key>  Album key

OPTIONS
  -y, --yes             Skip confirmation
  --auth-data <string>  Override stored credentials
  --proxy <url>         HTTP proxy
  -h, --help            Show this help
```

## gphoto watch

```
USAGE
  gphoto watch [options] <target>

ARGUMENTS
  <target>  File name, media key, or album title

OPTIONS
  -j, --json            Output JSON
  --auth-data <string>  Override stored credentials
  --proxy <url>         HTTP proxy
  -h, --help            Show this help
```

## gphoto download

```
USAGE
  gphoto download [options] <target>

ARGUMENTS
  <target>  File name, media key, or album title

OPTIONS
  --out <dir>           Destination directory
  --proxy <url>         HTTP proxy
  --auth-data <string>  Override stored credentials
  -h, --help            Show this help
```

## gphoto trash

```
USAGE
  gphoto trash [options] <subcommand>

SUBCOMMANDS
  ls       List trashed items
  add      Move items to trash
  restore  Restore items from trash
  rm       Delete permanently
```

### gphoto trash ls

```
OPTIONS
  -j, --json            Output JSON
  --auth-data <string>  Override stored credentials
  --proxy <url>         HTTP proxy
  -h, --help            Show this help
```

### gphoto trash add, restore, rm

All three share the same arguments and flags:

```
USAGE
  gphoto trash <add|restore|rm> [options] [target]

ARGUMENTS
  [target]  File name, media key, or album title

OPTIONS
  -j, --json            Output JSON
  -y, --yes             Skip confirmation
  --auth-data <string>  Override stored credentials
  --proxy <url>         HTTP proxy
  -h, --help            Show this help
```

Targets can be repeated. `--json` is accepted but the commands still print their human-readable confirmation lines.

## gphoto quota

```
USAGE
  gphoto quota [options]

OPTIONS
  -j, --json            Output JSON
  --auth-data <string>  Override stored credentials
  --proxy <url>         HTTP proxy
  -h, --help            Show this help
```
