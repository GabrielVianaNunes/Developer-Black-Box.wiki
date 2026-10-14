# Incidents and Export

[Português (Brasil)](PT-Incidentes-e-Exportacao) · [Home](Home)

An **incident** is a moment worth investigating, saved together with the **evidence from the window around it**. Evidence is kept even
when the normal retention would have removed it.

## What opens an incident

| Kind | When |
|---|---|
| Manual | You click capture in the app |
| Sustained CPU | A program at 90% CPU or more for 3 consecutive samples |
| High memory | A program above about 4 GB |
| Unexpected exit (crash) | Windows logged an application crash |
| Application hang | Windows logged a hang |
| Unexpected shutdown, blue screen, hardware error | From the [System Health](System-Health) events |
| Sustained thermal throttling | The thermal limit stays below 100% under load |

The same kind of incident for the same program is not repeated within a cooldown (5 minutes by default; shorter or longer for some
sources), so a crash loop does not flood the list.

## Evidence

- Each incident preserves the **60 s before** it and **30 s after** it (health incidents look back to where the condition began, up to
  8 days).
- An incident preserved this way cannot be removed by retention, but evidence has a **budget**: at most 50% of the storage quota. Past it,
  the oldest *automatic* incidents that you never touched and have no note are removed. Manual incidents, incidents under investigation or
  resolved, and any incident with a note are never removed on their own (see [Storage and Limits](Storage-and-Limits)).
- A manual capture while recording is paused only preserves what already existed: it never collects anything new.
- Excluded programs never create incidents.

## Working on an incident

- **State:** new, investigating, resolved or dismissed.
- **Notes:** free text written by **you**, encrypted in the database, **never exported**.
- **Copy summary:** puts a short text on the clipboard (and shows it for you to check) to paste into a bug report: type, time, app and
  Windows build, nearby machine health events and the last performance sample. It is built from the same re-filtered export, so it never
  has your notes, user or computer names, paths or message texts, and it names the program only if the export would.
- **Notification (optional, off by default):** Privacy tab, **Notify me when an incident opens by itself**. A Windows notification says
  **only the type**, never a program name or any recorded data. It waits while a browser or password manager is in front, is dropped on a
  manual pause or after 30 minutes, and clicking it does not open the app.

## Export

An export is one JSON file, written to `%LOCALAPPDATA%\DeveloperBlackBox\exports`:

- It applies **today's** privacy rules again: programs excluded or protected after recording are removed, and events whose origin cannot be
  identified are dropped. It says how many were dropped, never which.
- It **never includes notes**.
- It carries the **machine health in the incident window**: Windows health events, inventory changes, power and performance samples. Every
  row is checked again against closed sets (exact keys, fixed lists, numbers within range); anything else is dropped. Performance samples
  are included only if the counters are on at the moment of the export.
- The plain file is **not encrypted** (the app says so before you export). To protect it, use **Export with a password**.

### Export with a password

Writes the same document encrypted with a password you choose at that moment (at least 8 characters, typed twice):
`incident-<id>-<time>.protected.json`. The readable text never touches the disk.

- Standard primitives only: the key comes from the password through **Argon2id** (64 MiB, 3 passes, 1 lane, random salt) and the content
  is encrypted and authenticated with **AES-256-GCM**.
- **There is no recovery.** The app does not keep the password anywhere, so a forgotten password means nobody can open the file. A wrong
  password and a damaged file give the same error on purpose.
- Costs read from a file are limited, so a hostile file cannot make a reader spend gigabytes.
- The password is used exactly as typed (UTF-8, no Unicode normalization).

### Format

`format: "developer-blackbox-export/2"` with `format`, `exportedAtUtcMs`, `incident`, `events`, `droppedEvents`, `notesIncluded` (always
`false`) and `health` (`fromUtcMs`, `toUtcMs`, `events`, `dropped`, `truncated`; at most 5,000 rows, keeping the ones closest to the
incident). Protected files use `developer-blackbox-export-protected/1`. The file name is generated from the id and the time, never from
incident data.

See also: [Privacy Guard](Privacy-Guard), [System Health](System-Health).
