# Uploading

```bash
gphoto upload <path…> [options]
```

`<path>` is a file or a directory. Directories are scanned one level deep unless `-r` is given. Supported extensions:

| Kind | Extensions |
|---|---|
| Images | `jpg jpeg png gif webp heic heif bmp tif tiff avif dng cr2 cr3 nef arw raf orf rw2 pef srw sr2 3fr erf k25 kdc mrw x3f raw` |
| Videos | `mp4 mov mkv avi wmv flv webm m4v mpg mpeg 3gp mts m2ts ts ogv` |

Other files are ignored. Passing a single unsupported file fails with `not a supported media file`.

## Basic use

```bash
gphoto upload photo.jpg
gphoto upload ./season/ -r
gphoto upload a.jpg b.mp4 ./more/ -r
```

Each file is hashed with SHA-1 and checked against the library first. Files that already exist are skipped, so re-running an upload is cheap. `--force` uploads anyway.

Empty files fail before the network is touched. `--delete-from-host` removes the local file after a successful upload, including skipped files.

## Quality profiles

| Mode | Flag | Stored as | Storage quota |
|---|---|---|---|
| default | none | original file, device reports Pixel XL | not charged |
| saver | `--saver` | recompressed by Google, device reports Pixel 2 | not charged |
| quota | `--use-quota` | original file, device reports Pixel 8 | charged |

The default profile is what makes uploads free: the API is told the upload came from a device with unlimited original-quality backup. `gphoto whoami` and `gphoto ls` show `quota charged` per item, which stays `0 B` for these uploads.

## Albums

```bash
gphoto upload ./season/ -r --album "Aho Girl"    # create an album
gphoto upload ./season/ -r --album-id AF1Qip…    # add to an existing album
gphoto upload ./x/ -r --album AUTO               # one album per source directory
```

| Flag | Behaviour |
|---|---|
| `--album <name>` | Creates one album and puts every uploaded file in it |
| `--album-id <key>` | Appends to an existing album; get the key from `gphoto album ls` |
| `--album AUTO` | Creates one album per parent directory, named after the directory |

`AUTO` is a literal keyword, so an album really named `AUTO` cannot be created this way.

## Filters

```bash
gphoto upload ./x/ --filter mp4
gphoto upload ./x/ --filter '\.mkv$' --regex
gphoto upload ./x/ --filter jpg --ignore-case --exclude
```

| Flag | Effect |
|---|---|
| `--filter <text>` | Keep only paths containing the text |
| `--regex` | Treat the filter as a regular expression |
| `--ignore-case` | Case-insensitive matching |
| `--exclude` | Invert the match, dropping matching paths |

The filter runs on the full path, not just the file name. `--exclude` without `--filter` does nothing.

## Parallel uploads and timeouts

```bash
gphoto upload ./x/ -r --threads 4
gphoto upload ./x/ --timeout 600
```

| Flag | Default | Meaning |
|---|---|---|
| `--threads <n>` | `1` | Files uploaded concurrently; values below 1 behave like 1 |
| `--timeout <seconds>` | `120` | Per-request timeout; file transfer uses at least 600 seconds |

Higher thread counts help with many small files. Uploading a single large video does not get faster.

## Progress output

On a terminal, `gphoto upload` prints a progress bar and finishes with a summary table:

```
result    count
--------  -----
uploaded  2
skipped   0
failed    0
bytes     17.8 MB
elapsed   6.4s
```

The command exits with status 1 if any file failed, after listing the failures.

## JSON mode

```bash
gphoto upload ./x/ -r --json > result.json 2> progress.ndjson
```

`--json` sends one NDJSON progress event per phase to stderr and the result array to stdout:

```json
{"version":1,"type":"progress","operation":"upload","phase":"hashing","path":"/data/x/a.jpg","filename":"a.jpg","bytesCompleted":0,"bytesTotal":182734}
```

Phases are `hashing`, `checking`, `uploading`, `finalizing`, `complete`, `skipped`, and `error`. The stdout array has one object per file:

```json
[
  {
    "path": "/data/x/a.jpg",
    "fileName": "a.jpg",
    "mediaKey": "AF1Qip…",
    "size": 182734,
    "skipped": false
  }
]
```

Failed entries carry an `error` string and an empty `mediaKey`.

## Recipes

```bash
# upload one show, one album, four threads
gphoto upload ./Aho\ Girl/ -r --album "Aho Girl" --threads 4

# upload a mixed folder, skip everything that is not a video
gphoto upload ./downloads/ --filter '\.(mp4|mkv)$' --regex

# upload then delete local copies
gphoto upload ./phone-dump/ -r --delete-from-host

# scripted upload with machine-readable output
gphoto upload ./x/ -r --json 2>/dev/null | jq -r '.[] | select(.error) | .fileName'
```

## What happens on failure

| Situation | Result |
|---|---|
| File already in the library | Counted as `skipped`, exit 0 |
| Empty file | `failed` entry, exit 1 |
| Unsupported extension, single path | Error before uploading anything |
| No files matched | `error no media files matched`, exit 1 |
| Network or API error | `failed` entry with the message, exit 1 |
| Album creation fails after upload | Files stay uploaded; the error is printed |

Uploads are idempotent thanks to the hash check. If a run dies halfway, run the same command again and only the missing files are sent.
