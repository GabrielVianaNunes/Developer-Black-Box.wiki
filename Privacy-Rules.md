# Privacy Rules

[Português (Brasil)](PT-Regras-de-Privacidade) · [Home](Home)

All of this lives in the **Privacy** tab. There are two lists, and they do different things. Changes only take effect after you click
**Apply**; until then a bar at the top of every tab reminds you there are unsaved privacy changes (with **Apply** and **Discard**), and
the draft survives switching tabs.

## Protected vs. exclusion: the one difference to remember

| | **Protected applications** | **Exclusion rules** |
|---|---|---|
| What it does | **Pauses everything** while that program is in front: nothing is recorded, not even about other programs | Leaves out **only that program**; everything else keeps being recorded |
| Typical use | A password manager, a bank, a browser | A chat app, a noisy tool, something you simply do not want in the record |
| How to undo | Remove it from the list (this reduces protection) | Remove the rule with × |

A protected application can be given a **temporary, revocable authorization** for testing (see [Test mode](#test-mode)). An exclusion
always overrides an authorization.

## Choosing programs (no typing)

Programs are chosen from a search, never typed, so there is nothing to mistype:

- **Running programs** and **installed programs** (from Windows' installed list and the Start Menu shortcuts), with the names you know.
- **Microsoft Store apps** installed for your user, even when they are not running, with their friendly name (for example the WhatsApp
  desktop app shows as WhatsApp). Only the executable name is kept, never a folder path or account data.
- **Browse for a file...** opens the Windows file picker; only the `.exe` *name* is kept.
- **Detect the app in front:** pick it, wait a few seconds (1 to 15 s, you choose) while you bring the other program to the front, and the
  app reads the name of the program in front, the same way the Guard does. It shows only the executable name. Nothing is saved or sent.

The list is built on your PC when you open it, kept only in memory, and nothing leaves the computer.

## Exclusion rules by event type

For each excluded program you choose **what is still recorded**. By default **nothing is**: the whole program is left out. Ticking a box is
a deliberate choice to record more:

| Option | What it records |
|---|---|
| Start and end | When the program starts and exits |
| CPU and memory | Resource use (needs start and end, because the start is what carries the program name) |
| Crashes and hangs | Failures that Windows logged for the program |

To record everything again, remove the rule with ×.

### Also leave out the programs it starts

On a rule that excludes the **whole** program, tick **Also leave out the programs it starts**. This is how you leave out apps built on
WebView2 or Electron (for example the helper `msedgewebview2.exe` processes of a chat app): they and their own children are then never
recorded (start, CPU and memory, end). A few details worth knowing:

- The tree is recomputed every cycle from the full list of processes. A child only counts if it started **after** its parent, so a reused
  process id never inherits the exclusion; a child stays excluded even if its parent exits.
- A program with the same name that something else started is still recorded.
- It only exists for a full exclusion, never for one that still records something.
- Crash and hang records carry only the program name, so they cannot be tied to a tree.

## Windows apps (UWP) and hosts

For Windows apps such as Calculator or Settings, the window in front belongs to the Windows window host (`ApplicationFrameHost.exe`). The
app looks for the real app behind the host, so a protected rule for such an app works. If the real app cannot be identified (or two
different apps are found), the program in front is treated as **unknown** and recording is suspended, never as the host.

Adding a broad **host** (such as `msedgewebview2.exe`) to *Protected* shows a notice: it would pause recording whenever any app built on it
is in front, which may be far more than you expect. To leave a single program out, use an exclusion rule.

## Rules in effect

The **Overview** has a card, **Privacy rules in effect**: how many protected applications there are, and each exclusion rule with its
kind, whether it includes the programs it starts, and **how many times it left something out since the app opened**. The counter is only a
number per rule, kept in memory, reset when the app closes and dropped when the rule is removed. It never stores names, titles or
content.

## Test mode

The **Applications authorized for testing** card lets you authorize, for a limited time (1 minute to 8 hours), the collection of technical
data from a protected program such as a browser, so you can test a web application of your own. You choose what may be collected (process
metrics, crashes and hangs). While it is active, nothing outside the authorized program is collected. Page content, forms and requests
are never recorded. You can revoke it at any time.

## Everything is logged, without names

The Privacy tab also shows the **history of changes**: which setting changed and the kind of change, never the program names.

See also: [Privacy Guard](Privacy-Guard), [Incidents and Export](Incidents-and-Export).
