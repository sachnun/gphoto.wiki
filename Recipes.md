# Recipes

Copy-paste starting points. Every example assumes you ran `gphoto login` once.

## Upload a whole show into its own album

```bash
gphoto upload "./Aho Girl/" -r --album "Aho Girl" --threads 4
```

## Upload many folders, one album each

```bash
gphoto upload ./anime/*/ -r --album AUTO --threads 4
```

Each source directory becomes an album named after the directory.

## Add new episodes to an existing album

```bash
KEY=$(gphoto album ls --json | jq -r '.[] | select(.title == "Aho Girl") | .albumKey')
gphoto upload "./Aho Girl/new/" -r --album-id "$KEY"
```

## Only upload videos, skip everything else

```bash
gphoto upload ./downloads/ -r --filter '\.(mp4|mkv|webm)$' --regex --ignore-case
```

## Upload and free the local disk

```bash
gphoto upload ./phone-dump/ -r --delete-from-host
```

Files are removed after they are uploaded or found to be already present. Run once without the flag if you want to be sure.

## Re-upload a file that was trashed earlier

```bash
gphoto upload photo.jpg --force
```

A trashed copy still answers the hash check, so the upload is skipped without `--force`. With `--force` the file is uploaded again as a new item and the trashed copy stays in the trash until you remove it.

## Scripted upload report

```bash
gphoto upload ./x/ -r --json > uploaded.json 2> progress.ndjson
jq -r '.[] | select(.error) | "\(.fileName): \(.error)"' uploaded.json
jq -r '.[] | select(.skipped) | .fileName' uploaded.json
```

## Follow progress without a TTY

```bash
gphoto upload ./x/ -r --json 2>&1 >/dev/null | jq -r 'select(.phase == "complete") | .filename'
```

## List the biggest files

```bash
gphoto ls --all --json | jq -r 'sort_by(-.sizeBytes) | .[:10][] | "\(.sizeBytes)\t\(.fileName)"'
```

## List only album copies

```bash
gphoto ls --all --json | jq -r '.[] | select(.isCanonical | not) | "\(.fileName)\t\(.collectionId)"'
```

## Count real files versus entries

```bash
gphoto ls --all --json | jq '{entries: length, files: ([.[].dedupKey] | unique | length)}'
```

## Show storage charged per item

```bash
gphoto ls --all --json | jq -r '.[] | select(.quotaChargedBytes > 0) | "\(.quotaChargedBytes)\t\(.fileName)"'
```

Empty output means every item is free, as expected for spoofed uploads.

## Generate a download list

```bash
gphoto watch "Aho Girl" --json \
  | jq -r '.[].mediaKey' \
  | while read -r key; do gphoto watch "$key" --json | jq -r '.downloadUrls.original'; done \
  > urls.txt
```

## Download an album and verify sizes

```bash
gphoto download "Aho Girl" --out "./Aho Girl"
gphoto watch "Aho Girl" --json | jq -r '.[].fileName' | while read -r f; do
  printf '%s\t%s\n' "$(stat -c%s "./Aho Girl/$f")" "$f"
done
```

## Reclaim space from one album

```bash
gphoto album rm "$(gphoto album ls --json | jq -r '.[] | select(.title == "Old Show") | .albumKey')" --yes
gphoto trash add "Old Show" --yes
gphoto trash rm "Old Show" --yes
gphoto quota
```

## Daily check

```bash
gphoto whoami
gphoto quota
```

## Use a throwaway account

```bash
GP_CONFIG_DIR=~/.config/gphoto-throwaway gphoto login
GP_CONFIG_DIR=~/.config/gphoto-throwaway gphoto whoami
```

Both profiles stay separate, and the throwaway one never becomes the default.

## Run through a proxy

```bash
gphoto ls --proxy socks5://127.0.0.1:1080
gphoto upload ./x/ -r --proxy http://127.0.0.1:8080 --threads 2
gphoto download "Aho Girl" --out . --proxy http://127.0.0.1:8080
```
