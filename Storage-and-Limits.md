# Storage and Limits

[Português (Brasil)](PT-Armazenamento-e-Limites) · [Home](Home)

## Where the data lives

`%LOCALAPPDATA%\DeveloperBlackBox\`, outside the repository and outside the install folder. It holds the encrypted recording, the incident
database and the `exports` folder. Uninstalling does **not** delete it: use **Delete everything** in the Storage tab first, or delete the
folder yourself.

## The Storage tab

- **Space used**, in segments, and how many are preserved as evidence.
- **Retention:** the size limit (MB) and how long to keep (hours). Defaults: **256 MB and 24 h**; the limits you can set go up to
  **10 GB and 30 days**.
- **Integrity:** *Verify integrity* checks the authentication of every segment and the hash chain between them.
- **Delete activity / Delete everything:** removes recorded activity. Evidence of incidents only goes when you ask for everything.

## Nothing grows without a ceiling

| What | Limit |
|---|---|
| Recorded activity | The size limit and the maximum age above |
| Evidence of incidents | At most **50% of the quota**. Past it, the oldest **automatic** incidents that you never touched (still "new" or "dismissed") and have no note are removed. Manual incidents, incidents under investigation or resolved, and any incident with a note are never removed on their own |
| Exported files | The 30 newest files and 100 MB in `exports`; only files named `incident-*.json` are ever considered |
| Settings change history | The last 1,000 changes (only the setting and the kind of change) |
| Record of removed segments | Compacted automatically |
| Downloaded updates | Only the installer being installed is kept |
| System health data | About 0.115 MB per day once sealed; inside the same retention limits |

Before these limits, preserved evidence could fill the quota and stop the recording. Now the budget leaves room for the continuous
recording.

## When the quota is full

If the quota is completely filled by evidence you chose to keep (manual or noted incidents), the recorder refuses new events instead of
silently discarding what you just recorded. Delete incidents you no longer need, or raise the limit in the Storage tab.

## For people who build the project

The Rust `target` folder is rebuildable and can grow by tens of GB (it once reached about 55 GB). Debug builds have no debug symbols and
no incremental cache; `npm run space` shows the sizes, `npm run clean` removes `target`, `dist` and old graph backups, and
`npm run build` removes `target` by itself when it passes 8 GB (`BB_TARGET_LIMIT_GB` changes the limit). See [Contributing](Contributing).
