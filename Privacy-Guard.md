# Privacy Guard

[Português (Brasil)](PT-Guarda-de-Privacidade) · [Home](Home)

![Privacy tab with example exclusion rules](https://github.com/GabrielVianaNunes/Developer-Black-Box/blob/main/assets/readme-images/privacy-rules.png?raw=true)

*Example data only. Nothing here was recorded from a real computer.*

## What the app records

Technical facts about **processes**: when one starts and ends, its CPU and memory use, crashes and hangs (read from the Windows event log),
plus, optionally, some numbers about the machine itself (see [System Health](System-Health)).

## What it never records

Passwords, typed text, page content, forms and requests, window titles, URLs, file paths and command lines. There is no field in the data
model that could hold them.

## How that is guaranteed

- **Closed schema.** An event has only numeric fields, the process id and the **executable name**. There is no free-text field, so there is
  nowhere for a secret to go.
- **Everything goes through the Privacy Guard** before reaching the recorder. The valid event type can only be created by the Guard.
- **Fail closed.** If the Guard cannot tell whether it is safe to record (detector unavailable, unknown foreground), it does not record. The
  absence of a signal is never treated as "safe". It evaluates the context all the time, even during a manual pause.
- **A manual pause always wins.** Resuming never bypasses the Guard.
- **No reconstruction.** What happens during a pause or a privacy block is never recorded afterwards, including crashes that Windows logged
  in that interval. The only exception is system health events: if the app was *closed* (not paused) after a run that ended while
  recording, the Windows log of that closed interval (up to 7 days) is read once at the next start, so an unexpected shutdown logged on
  the next boot is not lost.
- **Encrypted at rest.** Events and the sensitive database fields use AES-256-GCM and are tied to your Windows account. Deleted content is
  overwritten in the file.
- **Re-filtered export.** An exported incident applies today's privacy rules again and never includes your notes. See
  [Incidents and Export](Incidents-and-Export).
- **No cloud and no telemetry.** The core has no network library. The only network access is the optional update feature (see
  [Updates and Releases](Updates-and-Releases)), and a test fails if any other code opens a connection.

## When the Guard suspends recording

| Situation | Result |
|---|---|
| A *protected* application is in front (browsers and password managers by default) | Recording suspended while it is in front |
| The Windows session is locked | Suspended |
| The foreground cannot be determined | Suspended (fail closed) |
| You paused manually | Paused until you resume |
| Test mode authorized for one browser | Only that program's technical data is collected, for a limited time |

After a change of context the Guard waits a short **stability window** (5 s by default, adjustable in the Privacy tab) before it records.

## Limitations (stated openly)

- A power loss or a Windows crash can lose the last events still in the disk cache (a crash of the app alone loses nothing).
- Protected or elevated processes are not seen.
- Protection depends on your Windows account: whoever uses your signed-in account can read the data.
- An exported file is **not encrypted** unless you choose **Export with a password**.
- Metadata such as the number of incidents and their times sit in the database unencrypted (only app names, notes and settings are
  encrypted).
- Sensitive-context detection is per foreground application, not per password field.
- The system health data does not include what needs administrator rights (see [System Health](System-Health)).

See [Privacy Rules](Privacy-Rules) for how to adjust what is left out.
