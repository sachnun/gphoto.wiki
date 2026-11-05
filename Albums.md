# Albums

Albums group library items without copying them. An album member is an extra media entry that shares a `dedupKey` with the canonical item, so it takes no additional storage.

```bash
gphoto album <subcommand>
gphoto album          # same as album ls
```

| Subcommand | Purpose |
|---|---|
| `ls` | List albums with item counts and keys |
| `create` | Create an album from files already in the library |
| `add` | Add library files to an existing album |
| `rename` | Rename an album |
| `rm` | Trash every member of the album |

## List albums

```bash
gphoto album ls
gphoto album ls --json
```

```
album        items  key
-----------  -----  --------------------------------------------
BanG Dream!  39     AF1QipPK1sDB_XhN7sduXcWtCoShbpBIOkMjB4rcW_09
```

`items` is the count reported by Google. When an album is large the library state may not contain every member entry, so the count can be higher than the rows `watch` prints for that album.

## Create an album

```bash
gphoto album create "Aho Girl" ./season/
gphoto album create "Aho Girl" ./season/ -r
```

The files must already be in the library; `create` matches local file names against library items. Anything missing is reported:

```
created Aho Girl AF1Qip… with 12 item(s)
skipped not in library: 13.mkv
```

Uploading with `--album` is usually simpler, because it creates the album as part of the upload.

## Add to an album

```bash
gphoto album add AF1Qip… ./season/ -r
```

Same matching rules as `create`: files are looked up by name, and only library items are added. Use this when the album already exists, or use `gphoto upload --album-id AF1Qip…` to upload and add in one step.

## Rename an album

```bash
gphoto album rename AF1Qip… "Aho Girl Season 1"
```

Everything after the album key is joined into the new title, so quoting is optional but safer.

## Empty an album

```bash
gphoto album rm AF1Qip… --yes
```

This trashes every member of the album. Because trashing works on dedup keys, the canonical copies go too: the files disappear from the library and from every other album that held them.

```
emptied album "Aho Girl" (12 entries)
note deleting the album itself requires the web UI
```

Recover them with `gphoto trash restore "Aho Girl"`, which brings back the canonical copies and every album entry. To drop the files for good, follow up with `gphoto trash rm`.

Deleting the album container is not exposed by the mobile API. After emptying it, remove the empty album in <https://photos.google.com/albums>.

`--yes` is mandatory; without it the command refuses and prints the confirmation message.

## Album keys

Album keys look like `AF1Qip…` and come from:

```bash
gphoto album ls
gphoto ls --albums
gphoto album ls --json | jq -r '.[] | "\(.title)\t\(.albumKey)"'
```

`watch` and `download` also accept the album title, but `album add`, `album rename`, and `album rm` need the key.

## Where album membership shows up

`gphoto ls` prints the album title in the `album` column and `library` for canonical items:

```
type   name        size    resolution  quota  album
-----  ----------  ------  ----------  -----  ------------------
video  clip.mp4    17.8MB  1920x1080   0      library
video  clip.mp4    17.8MB  1920x1080   0      Aho Girl
```

Both rows share a `dedupKey`. Trashing one by name trashes both, which is why `trash add` warns about album copies.

## Which commands take a key and which take a title

| Command | Accepts |
|---|---|
| `watch`, `download`, `trash add`, `trash restore`, `trash rm` | album title or key |
| `album add`, `album rename`, `album rm` | key only |
| `upload --album-id` | key only |
| `upload --album` | new title |

Titles are matched case-insensitively against the full title, without partial matching.
