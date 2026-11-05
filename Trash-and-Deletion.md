# Trash and deletion

```bash
gphoto trash <subcommand>
gphoto trash          # same as trash ls
```

| Subcommand | Purpose |
|---|---|
| `ls` | List trashed items |
| `add` | Move matching items to trash |
| `restore` | Bring trashed items back |
| `rm` | Delete permanently |

## List the trash

```bash
gphoto trash ls
gphoto trash ls --json
```

```
file      size   trashed at      dedup key
--------  -----  --------------  --------------------------
old.png   512 B  2026-01-01T00:00  JzLxKo8Y0nzw-njvQQkb-hzOyc4
```

An empty trash prints `trash is empty`. `gphoto ls --trash` lists the same items using the regular item table.

## Move to trash

```bash
gphoto trash add old.png
gphoto trash add "Aho Girl"
gphoto trash add AF1Qip…
gphoto trash add old.png --yes
```

Without `--yes` the command prints what it would do and exits with status 1:

```
would trash 2 item(s):
  old.png
  old.png
error re-run with --yes to confirm
```

Trashing works on **dedup keys**, so every entry with the same bytes goes to the trash: the canonical item and all album copies. The command says so after a successful run:

```
trashed 2 item(s)
note: trashing by dedup key also removes album copies of the same file
```

Targets can be repeated: `gphoto trash add a.jpg b.jpg "Some Album" --yes`. Duplicate matches are collapsed.

## Restore

```bash
gphoto trash restore old.png
gphoto trash restore "Aho Girl"
```

Restore also works by dedup key, so one target brings back every copy of that file, including album entries. Album counts return to their previous values.

## Delete permanently

```bash
gphoto trash rm old.png --yes
```

Only items that are already in the trash are matched; live items are ignored and produce `error no trashed items matched`. `--yes` is required.

Permanent deletion frees the storage the file used. Google keeps trashed photos for 60 days and counts them against your storage until then, so `trash rm` is the way to reclaim space immediately.

## Safety summary

| Action | Needs `--yes` | Scope |
|---|---|---|
| `trash add` | yes | Every entry sharing a dedup key |
| `trash restore` | no | Every entry sharing a dedup key |
| `trash rm` | yes | Trashed entries only |
| `album rm` | yes | Every member of one album, canonical copies included |

Previews are printed before destructive actions. Run the command once without `--yes` to see the list, then repeat with `--yes`.
