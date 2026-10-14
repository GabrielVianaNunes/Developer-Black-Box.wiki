# System Health

[Português (Brasil)](PT-Saude-do-Sistema) · [Home](Home)

![System health tab with example data](https://github.com/GabrielVianaNunes/Developer-Black-Box/blob/main/assets/readme-images/health.png?raw=true)

*Example data only.*

Besides what programs do, the app can record signs about the **machine itself**, to help you investigate crashes, freezes and slowdowns. It
follows the same rules as everything else: **closed schema** (only numbers, codes and fixed names), **everything through the Privacy
Guard**, **no administrator rights**, **local and encrypted**, and **a manual pause always wins**.

## What is read

| Source | What | How |
|---|---|---|
| Windows event log | A **fixed list** of events from the `System` log (below) | Windows event API, read-only; only the category, the event ID and one number are kept |
| Inventory and changes | BIOS version and date, UEFI or legacy, Secure Boot, Windows build, how many devices have a driver problem code | Registry values readable by regular users and device problem codes. Only **changes** between two readings are recorded |
| Power and battery | Plugged in or on battery, charge % | `GetSystemPowerStatus`. No battery: the source shows as *unavailable* |
| Performance counters | About every 30 s: hottest thermal zone and thermal limit, CPU load, performance and frequency, memory commit and availability, page faults, disk latency and busy time, network errors (one total), 3D GPU use | Windows performance counters (PDH), with English counter names so it behaves the same on a Portuguese Windows |

### The fixed list of event IDs

| Category | Provider and ID | Number kept |
|---|---|---|
| Unexpected shutdown | Kernel-Power 41; EventLog 6008 | the bug check code (41 only) |
| Blue screen | WER-SystemErrorReporting 1001 | the stop code |
| Hardware error | WHEA-Logger 1, 17, 18, 19, 20, 47 | none |
| Display driver reset | Display 4101 | none |
| Disk error | disk 7, 11, 51, 153 | none |
| File system error | Ntfs 55, 98, 140 | none |
| Service stopped unexpectedly | Service Control Manager 7031, 7034 | the crash count (never the service name) |
| Update install failed | WindowsUpdateClient 20 | the error code (never the update title) |
| Sleep and resume | Kernel-Power 42, 107 | the target power state / none |

If something cannot be read on your machine (no battery, no thermal zone, a missing counter), it shows as **unavailable** in the System
health tab. That is never an alarm and never counted as "safe" or as a problem.

## What is never recorded

- The **text of Windows event messages** (they can contain paths and user names): only the ID, the category and a number.
- **Serial numbers, UUIDs, MAC addresses, SSIDs and IP addresses**, and the machine model.
- **User, computer, service, network adapter and device names**, and folder paths.
- Anything **per program, per user or per connection**: counters are system-wide totals.
- Location or network information.

## When it records, and how to turn it off

- **During a privacy block**, health data **is** recorded (it does not depend on the program in front). A **manual pause always wins**:
  nothing is read while paused, and what Windows logged during a pause is never recorded afterwards.
- **Four switches** in the Privacy tab, all on by default: **Read Windows health events**, **Record machine inventory changes**,
  **Record power and battery status** and **Record system performance counters**. Turning one off stops it at once, and what happened
  while it was off is never read afterwards. Turning a switch off does not delete what was already recorded: use
  **Storage > Delete activity** for that.
- While **test mode** is collecting because an authorized program is in front, health collection waits too, because in that mode nothing
  outside the authorized program is collected.
- Exporting an incident includes the health data of its window, checked again against today's rules.

## Automatic incidents and the tab

The **System health** tab shows the state of each source (OK, attention or unavailable), a timeline, inventory changes and what is *not*
monitored. Blue screens, unexpected shutdowns, hardware errors and sustained thermal throttling open incidents by themselves (see
[Incidents and Export](Incidents-and-Export)).

## What it cannot see without administrator rights

These need administrator rights, a separate elevated component or a vendor driver, so they are **not** part of the app:

- disk health (SMART/NVMe: wear, temperature, power-on hours);
- the TPM chip;
- the `WHEA-Logger/Operational` channel (only the events above are read);
- per-core temperature, fans and voltages;
- battery wear (design capacity versus full charge).

Libraries that load a **kernel driver** to read sensors will not be used: they need administrator rights, have a history of
vulnerabilities and are often flagged by antivirus.

## What has been checked on a real Windows

The portable logic is tested on every change with synthetic data. On a real Windows 11 laptop the following was also checked: the event
log source returned the listed events that had happened there (counts matched Windows' own tools); inventory, power and performance
counters returned plausible numbers; and in the running app health data kept being recorded during a privacy block, stopped with the
manual pause and with the switch off, and an export carried the health numbers.

**Not checked**, because it did not happen on that machine: the IDs for unexpected shutdown, blue screen, WHEA, display driver reset,
NTFS and service crashes (covered only by synthetic XML written from Microsoft's documentation), the network error counter (it only read
0), and other hardware (a desktop without a battery, other GPUs). A source that does not behave as expected shows as unavailable
instead of inventing a value.

## Cost

About **0.115 MB per day** once sealed, up to about 1 MB per day while the current journal is open. The storage limit and retention
apply as usual (see [Storage and Limits](Storage-and-Limits)).
