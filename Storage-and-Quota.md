# Storage and quota

## Two kinds of entry

The library state mixes two kinds of media entries:

| Kind | `isCanonical` | Meaning |
|---|---|---|
| Library item | `true` | The file itself, shown under "Photos" |
| Album entry | `false` | A membership record that points at the same bytes |

Album entries share the `dedupKey` of their canonical item. They are not duplicates and take no extra space. A library with 252 real files can easily report 524 entries once albums are counted.

```
524 items shown (252 canonical) | quota charged 0 B
```

That footer is the fastest way to see the ratio: entries, then distinct files, then storage charged.

## Checking your account

```bash
gphoto whoami
gphoto quota
```

`whoami` uses the Photos API and reports what the library thinks:

```
field          value
-------------  --------------------------------
account        you@gmail.com
source         config
androidId      392d0518e52acdaf
items          524 (252 canonical)
albums         41
storage        63.1 GB
quota charged  0 B
config         /root/.config/gphoto/config.json
```

`quota` asks the Drive API instead, which is where Google reports the account-wide number:

```
field    value
-------  ---------------------
account  you@gmail.com
usage    1.3 MB
limit    5.0 TB
drive    956 B
trash    0 B

████████░░░░░░░░░░░░░░░░░░░░░░░░   0% 0.00% of 5.0 TB
note Pixel-spoofed uploads report quota_charged_bytes = 0
```

| Row | Source | Meaning |
|---|---|---|
| `usage` | `storageQuota.usage` | Total bytes used across Google |
| `limit` | `storageQuota.limit` | Account limit, `unlimited` when absent |
| `drive` | `storageQuota.usageInDrive` | Portion used by Drive |
| `trash` | `storageQuota.usageInDriveTrash` | Portion used by Drive trash |

`quota --json` prints the raw payload with numeric `usage` and `limit` added.

## Why uploads are free

The upload request carries a device identity. `gphoto` reports the upload as coming from a device with unlimited original-quality backup:

| Flag | Reported device | Stored quality | Charged |
|---|---|---|---|
| none | Pixel XL | original | no |
| `--saver` | Pixel 2 | recompressed | no |
| `--use-quota` | Pixel 8 | original | yes |

Each item records what Google charged in `quotaChargedBytes`. For spoofed uploads it stays `0`, and `whoami` says so:

```
Pixel XL profile active — uploads are not charged to your quota
```

This is exactly the behaviour Google's terms prohibit, which is why the project carries a warning.

## Trash and storage

Deleted items still count toward storage until they are permanently removed. Google keeps them for 60 days. To reclaim space immediately:

```bash
gphoto trash add "Aho Girl" --yes
gphoto trash rm "Aho Girl" --yes
```

`gphoto quota` reflects the change after the permanent delete.

## Reading sizes

Sizes are printed with `humanBytes`: `0 B`, `956 B`, `17.8 MB`, `63.1 GB`, `5.0 TB`. JSON output always carries raw bytes, so prefer `--json` when scripting.

## Album counts versus member entries

`gphoto album ls` shows the count Google reports. For some accounts the library state contains only part of an album's member entries while the count stays correct, so `watch "Album"` can print fewer rows than the `items` column. Use the Google Photos web UI when you need the authoritative member list.
