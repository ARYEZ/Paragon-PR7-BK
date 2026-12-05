# Changelog

## 0.2.3

- **The header shows the PR7-BK mark alone**, at the left where the word PARAGON was: PARAGON is off every family app's header (the owner's choice). The window's title, the installer and the app's name are unchanged.

## 0.2.2

- **Check for Updates works when GitHub is asked too often.** GitHub answers its update address only 60 times an hour per internet connection, and every family app and PR7-U count against the same 60 (PR7-U asks for all of them at once), so checks stopped at "GitHub couldn’t be reached (rate limit exceeded)". When GitHub says no, the newest release is now read from GitHub's web pages instead (its page, its files list and the notes from its CHANGELOG.md), which that limit doesn't cover; after a "rate limit" answer the pages are used straight away until GitHub resets. A download whose size the pages don't give is checked against its own length, so a broken one is still never run.

## 0.2.1

- The family list (`family.py`) knows the newest Paragon app: PR7-H (batch renamer and media manager),
  so links between the apps and the PR7-U offer find it.

## 0.2.0

- **Schedules work on Linux (PR7-OS)**: each scheduled backup is a systemd user timer (no administrator rights, nothing
  running in the background), and one missed while the PC was off or asleep runs as soon as it's on again.
- **A ready-made home backup**: `--new-home-backup` (PR7-OS's Welcome: Back up to a drive) opens the wizard with your
  home folder, every day at 03:00, without caches and the Trash; you choose where it goes and its password.
Nothing changes on Windows.

## 0.1.1

- The family list (`family.py`) knows the three newest Paragon apps: PR7-HW (hardware information), PR7-BK
  (backups) and PR7-TM (terminal), so links between the apps and the PR7-U offer find them.

## 0.1.0

- First release: backups, the way Duplicati makes them, with restic 0.20.0 doing the work.
- Add / Edit backup in five steps: password (in Windows' Credential Manager), destination (folder, SFTP, REST, S3,
  B2), folders and filters, schedule (Windows' Task Scheduler), versions to keep, open files.
- Runs with live progress, Stop, warnings for files that couldn't be read, a log per backup.
- Restore any version's files where they were or to another folder: keep both, replace or skip.
- Verify, Copy, Delete; OBSIDIAN and AURORA finishes; Check for Updates.
