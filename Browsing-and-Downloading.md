# Browsing and downloading

All three commands read the whole library first, so `ls`, `watch`, and `download` accept the same `<target>` forms.

A `<target>` is:

- an exact file name, such as `IMG_0001.jpg`
- a media key, such as `AF1QipPHOTO…`
- an exact album title, matched case-insensitively

`watch` falls back to a case-insensitive substring match on the file name when nothing exact matches, so `gphoto watch muse` finds `muse-test-upload.png`. `download` and `trash` need an exact match.

## Listing items

```bash
gphoto ls
gphoto ls --videos --limit 50
gphoto ls --all
gphoto ls --filter holiday
gphoto ls --trash
```

```
type   name          size     resolution      quota  album
-----  ------------  -------  --------------  -----  -------
video  test1080.mp4  17.8 MB  1920x1080 0:30  0      library
photo  holiday.jpg   2.0 MB   4032x3024       0      library
```

| Flag | Meaning |
|---|---|
| `--limit <n>` | Rows to print, default `25` |
| `--all` | Ignore the limit |
| `--videos` | Only videos |
| `--filter <text>` | Substring match on the file name |
| `--albums` | List albums instead of items |
| `--trash` | List trashed items instead of live ones |
| `-j, --json` | Print the raw item objects |

The footer summarises the full result set, not just the printed rows:

```
524 items shown (252 canonical) | quota charged 0 B | sync 396b
```

- **items** counts entries, including album-only copies of the same file
- **canonical** counts entries that belong to the library proper
- **quota charged** sums `quotaChargedBytes`
- **sync** is the length of the sync token returned by the API

`ls --albums` prints `album`, `items`, and `key`. The key is what `album` and `--album-id` expect.

## Listing albums

```bash
gphoto album ls
gphoto album ls --json
```

This is the same data as `ls --albums` without the item filters, and it always lists every album.

## Direct links

```bash
gphoto watch "Aho Girl"
gphoto watch IMG_0001.jpg
gphoto watch AF1QipPHOTO…
```

`watch` prints a table with a signed URL per file. For an album it prints one row per member. For a single item it prints a field table plus the direct link:

```
field          value
-------------  --------------------------------------------
file           tiny.png
mediaKey       AF1QipPBXHaIRQLIKxTrXc3QRKoO0OGudq6vTi69StOJ
size           69 B
resolution     1x1
duration       0:00
quota charged  0 B
renditions     -

direct download
https://lh3.googleusercontent.com/…

edited download
https://lh3.googleusercontent.com/…
```

Facts about these links:

- they work without any Google login, so anyone holding one can download the file
- they expire; run `watch` again to regenerate
- the original and the edited rendition are separate URLs; photos often have both, videos usually only the original
- adaptive HLS/DASH playback still needs a signed-in browser session

`watch --json` prints album members as `{ fileName, mediaKey }` and a single item as the full item object plus `downloadUrls`.

## Downloading

```bash
gphoto download "Aho Girl" --out ./Aho\ Girl
gphoto download IMG_0001.jpg
gphoto download AF1QipPHOTO… --out ./singles
```

| Flag | Default | Meaning |
|---|---|---|
| `--out <dir>` | `.` | Destination directory, created if missing |
| `--proxy <url>` | none | Proxy for both the API and the file transfer |

Files keep their library file name. An album download sorts members by file name. Progress is shown on stderr when it is a terminal, and the final line reports the size written.

Downloads are resumable in a cheap way: if a file already exists and the server reports a matching `Content-Length`, the file is left alone and `exists` is printed. Delete the file to force a fresh copy.

## JSON output

```bash
gphoto ls --json | jq -r '.[].fileName'
gphoto ls --json --limit 5 | jq 'length'
gphoto ls --all --json | jq '[.[] | select(.type == 2)] | length'
gphoto watch "Aho Girl" --json | jq -r '.[].mediaKey'
```

`ls --json` respects `--limit` and `--all`, so add `--all` when you want the whole library.

## Item fields in JSON

| Field | Type | Notes |
|---|---|---|
| `mediaKey` | string | Stable identifier used by `watch` and `download` |
| `fileName` | string | Name shown in the UI |
| `dedupKey` | string | Shared by every copy of the same bytes |
| `isCanonical` | boolean | `false` means an album-only entry |
| `type` | number | `2` for video, anything else for photo |
| `sizeBytes` | number | Original size |
| `quotaChargedBytes` | number | Storage charged; `0` for spoofed uploads |
| `utcTimestamp` | number | Capture or upload time in milliseconds |
| `trashTimestamp` | number | `0` when live |
| `collectionId` | string | Album key when the entry belongs to an album |
| `width`, `height` | number | Resolution |
| `durationMs` | number | Video duration |
| `renditions` | array | `{ itag, width, height, url }` entries |
| `remoteUrl` | string | Thumbnail or stream URL reported by the API |
