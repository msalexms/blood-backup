<p align="center"><img src=".github/header.svg" alt="blood-backup: Daily backups of an app's config files" width="100%"></p>

# blood-backup

[![CI](https://github.com/msalexms/blood-backup/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-backup/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-backup?color=d3202f)](https://github.com/msalexms/blood-backup/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms: Windows and Linux](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-backup.svg)](https://bloodpkg.org/pkg/msalexms/blood-backup/)

**Daily backups of an app's config files, for Blood.**

Call it on every start: once a day it copies the files into `<config>/backups/<day>`, keeps the newest days and lets you restore single files without losing the one replaced. Ported from [ams-term](https://github.com/msalexms/ams-term).

## Features

- One backup per day, built aside and renamed into place
- Keeps the newest days and removes only folders named as dates
- Named secrets are blanked in the copy
- Restoring a file first keeps the current one as `.before-restore`
- File names with path parts and dates that do not exist are refused

## Install

In your `package.blood`:

```blood
deps: [
    Dep { name: "backup", source: .Git { url: "https://github.com/msalexms/blood-backup", tag: "v0.1.4" }, caps: [.Clock, .Fs] }
]
```

Then run `blood pkg lock`. Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.1.3`](https://github.com/msalexms/blood-backup/tree/v0.1.3); with Blood 0.0.19, [`v0.1.2`](https://github.com/msalexms/blood-backup/tree/v0.1.2). Blood is pre-alpha, so expect this library to change with it.

## Quick start

```blood
// `config` is your app's config folder. Call this on every start.
let day = backup.today()?
let files = ["sessions.toml", "settings.toml"]
let secrets = [backup.Secret { file: "settings.toml", key: "agent_token" }]
let _ = backup.backup_config(config, files, secrets, day, backup.KEEP)?

for b in backup.list_backups(config)? {
    // newest first: b.day, b.path, b.files
}

// The replaced file, if it differed, is kept as `settings.toml.before-restore`.
let saved = backup.restore_file(config, "2026-12-01", "settings.toml")?
```

## Guide

- A backup is built in `<day>.tmp` and renamed into place. If today's folder exists, or none of the files exist, nothing is created.
- Pruning removes only folders named as a real date. Other files and folders are left alone, and so is the backup just made.
- `secrets` are blanked in the backup, so restoring such a file brings back an empty value. The previous file, with its secret, stays in `.before-restore`.
- `.before-restore` copies are never overwritten or pruned: later ones are `.before-restore.1`, `.2` and so on.

## API

| API | What it does |
| --- | --- |
| `today` | Today's local date as `YYYY-MM-DD` |
| `is_day` | Whether a name is a real `YYYY-MM-DD` date |
| `backup_config` | Makes the day's backup if there is none, then prunes; returns the new folder |
| `list_backups` | Every dated backup and its files, newest first |
| `restore_file` | Restores one file; returns where the replaced one was kept |
| `redact` | Blanks one TOML string value in a text |
| `Secret`, `Backup`, `Invalid` | A value to blank, one day's backup, a refused date or name |
| `KEEP` | 7, the number of days ams-term keeps |

## Platforms

Windows and Linux. `today` needs `Clock`; `backup_config`, `list_backups` and `restore_file` need `Fs`.

## Limits

- `redact` handles a `key = "value"` line, not quoted keys, inline tables or multi-line strings.
- Only files directly in the config folder are backed up, not subfolders.

## Development

```sh
blood test
```

## Related

- [blood-settings](https://github.com/msalexms/blood-settings): reads ams-term's `settings.toml`
- [blood-sessions](https://github.com/msalexms/blood-sessions): saved SSH sessions, a file worth backing up
- [blood-snippets](https://github.com/msalexms/blood-snippets): a TOML snippet store

## Licence

MIT, see [LICENSE](LICENSE).
