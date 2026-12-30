# Backup and restore

Everything is under **Settings > Backup, restore, import and export**.

## Which one to use

| | Full backup (ZIP) | SQL export |
| --- | --- | --- |
| Data | yes | yes |
| Photos and documents (PDF) | yes | no, only file names |
| Checksums | yes | no |
| Use it for | Safekeeping, moving to another iPhone | Viewing or processing the data |

App preferences such as theme, lock and the switches for notifications are not part of either.

**Navigation is not part of either.** Home, work, favorites, recent destinations, drives and records are in one file on this iPhone, outside the database. iOS does not put that file in a backup of the iPhone either. Restoring a backup leaves it as it is, and on another iPhone it starts empty. **Erase all data** does remove it.

Neither file is encrypted. They contain VINs, registrations and seller details, so store them somewhere safe and never commit them to Git.

## Backup file

```
manifest.json      format and schema version, date, record counts, size and SHA-256 per file
database.sqlite    consistent snapshot (VACUUM INTO)
database.sql       the same data as text
attachments/       photos and documents
```

A photo that was already missing is listed in the manifest and does not stop the backup; the app tells you how many.

Making a backup can be cancelled. A new file only takes the place of an existing one when it is complete. If that fails, the old file is put back. If even that is not possible, the old file stays next to it as `<name>-previous.zip` and the message says so: rename it yourself.

## Restore

1. The file is unpacked in a temporary folder. Unknown paths, files that differ from the manifest, and files that are missing from it or not listed in it are refused.
2. The database schema must match the version it was made with exactly; a backup from an older version is then upgraded in the temporary copy. Backups from V0.1.0 and later work, a backup from a newer version is refused. Extra tables, views or triggers are refused. Integrity, references and every record are checked, including numbers and dates outside any realistic range.
3. You see the contents and confirm.
4. A safety backup of the current data is made.
5. The checked files are compared again with what was checked. If iOS removed or something changed them, the restore stops.
6. New photos are added next to the existing ones. A photo with the same name but a different SHA-256 gets a new name; nothing is overwritten.
   A photo that is missing in the backup stays missing, also if another file on the iPhone has that name.
7. All data is replaced in one transaction. If that fails, the added photos are removed and the old data stays.
8. Photos that are no longer used are deleted.

The app only reports success when the database and the photos are both in place. If the new data then cannot be read, the app says so and shows nothing else until it can.

Restore **replaces** all data; it does not merge. Stock, costs and mileage are worked out from the restored records, so restoring never deducts parts or counts expenses twice.

## Limits of an SQL file

An SQL file can be at most 200 MB, with at most 32 MB in one value. The export stops with `BG-EXPORT-002` if the app could not import the result, and an earlier file with that name stays. A full backup does not have these limits: it is restored from the database itself, not from the SQL copy in it.

## SQL import

An SQL file has no photos or documents. The app uses the files with the same names that are on the iPhone, and says how many are missing. If one of them changes or disappears between the check and the restore, nothing is restored.

The app never executes SQL from a file. It recognises its own schema statements and reads the values from plain `INSERT` lines, then writes those to a separate database that goes through the same checks as above. Only exports from this app are accepted. A table, a column or a value that does not fit the schema is refused as soon as it is found, before the rest of the row is read.

Every export has fixed parts in a fixed order: each schema statement once, one row per schema version and the closing statements. If a part is missing, the file was cut off and is refused, also for exports from before V1.1.1. New exports (format 2) also end with the number of rows and a SHA-256 of everything before it, as a comment, so other SQLite programs still read the file. Because of that checksum an export that was edited by hand is refused. The file is read in parts of 256 KB; one value can be at most 32 MB. Text with a NUL character is written as bytes, so nothing is lost.

## Damaged database

If the database file is missing or empty although the app was used before, or if the database or a record in it cannot be read, the app offers to set it aside. The database and photos move to `Damaged-<date>/` inside the app, the app starts empty, and you can restore a safety backup or your own file. Erasing all data also deletes the damaged copy.

## Safety backups

A sequence number at the end of the name (`-s12`) says which is the newest, not the clock. Copies from before V1.1.2 have no number and count as older. An older copy is only removed after the new one was read back.

The latest three are kept in the app, and you can restore or share them from there. They disappear when you delete the app or erase all data, so also keep a backup elsewhere.
