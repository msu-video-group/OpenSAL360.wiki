## Purpose

Backup and restore let you move collected study data between environments.

A typical use case is:

1. collect data on one server
2. create a database dump there
3. transfer the dump to another machine
4. restore it for inspection, export, or post-processing

This is useful when the platform runs on one server, while data analysis is performed on another.

## Backup

Create a compressed PostgreSQL dump:

```bash
./docker/db/backup.sh
```

Specify an output path if needed:

```bash
./docker/db/backup.sh ./backups/study-run.sql.gz
```

## Restore

Restore a compressed dump into the current database:

```bash
./docker/db/restore.sh <path to backup.sql.gz>
```

The restore script recreates the `public` schema before import, so it should be treated as destructive for the target database.

## Notes

- The dump contains the PostgreSQL data used by the platform, including experiments, participations, and video views.
- If the target machine also needs uploaded media files, copy those separately.
