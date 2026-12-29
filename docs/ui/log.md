# UI-LOG-001 — Log and History

| Field | Value |
| --- | --- |
| Pages | `Log`, the fourth item in the menu; `History`, opened from the port detail page |
| Platform | POSIX terminal, raw ANSI SGR, standard library only |
| Baseline | 80x24; minimum 60x16 |
| Refresh | As UI-MENU-002 §8; a page also redraws when a record arrives |
| Status | Approved design; implementation pending |
| Mockup | [mockup/index.html](./mockup/index.html) frames S..W |
| Depends on | [log-format.md](../contracts/log-format.md) for the record fields, the file names and the 200/600 caps |

Two read-only pages over data the app already holds: LOG lists the last 200
events, newest first; HISTORY lists the last 600 samples of one port, newest
first. Neither page writes to the hub. Neither one takes over the `last` row.

## 1. Purpose

The hub is controlled by keys that remove power from a running device, and by
rules that do it with no keypress. Afterwards the user has to answer three
questions: what changed, when, and why. LOG answers that for events. HISTORY
answers it for the measurements behind a trip. The `last` line holds one result;
the log holds the history of results.

LOG also names the directory holding the files, because the 200 events in
memory are a window and not the record.

## 2. Frame

Both pages use the frame of UI-MENU-002 §2, unchanged.

| Element | Column | Row |
| --- | --- | --- |
| rails `│` | 1 and `W` | every row |
| header bar | 2..`W-1` | 1 |
| body | label column..content end | 3..`H-2` |
| `last` label | 5 | `H-1` |
| `last` action | 13 | `H-1` |
| footer bar | 2..`W-1` | `H` |

The label column is 5 at width 72 and above, 4 below it. The content end is
`W-4` at width 72 and above, `W-3` below it. Row 2 is blank and the first body
row is 3, as on every page.

Header title `HUBCTL  LOG`, and `HUBCTL  HISTORY - USB PORT n` with the port
detail page's wording. The badge is the device badge of UI-MENU-002 §3.1:
`live`, `stale <age> s`, `lost - retry <n> s`, `interlock`, `no device`.

The status on the `last` row is the control-page status
(`port <port>   <mode>   <link>   poll <n.n> s`) with the same shedding: the
poll goes first, then the mode. It is not the device status. It leaves the
action at least ten columns at 60, and both pages are about the timeline rather
than the identity. The action is the most recent write result, as on every
page; the status never takes its place.

At 80x24 the row reads as on the control page:

```
│   last    USB2 off - echo   port /dev/ttyACM0   normal   live   poll 1.0 s   │
```

At 60x16 it reads as on the control page at 60:

```
│  last    USB2 off -   port /dev/ttyACM0   normal   live  │
```

## 3. LOG

### 3.1 Rows

| Row | Content | When |
| --- | --- | --- |
| 3 | `log`, then the log directory path | always |
| 4.. | the logging-failure block, one to three rows | only while logging fails |
| next | the column header row | only while at least one event is held |
| next..`H-2` | events, newest at the top | - |

80x24: path row 3, header row 4, 18 events on rows 5..22.
60x16: path row 3, header row 4, 10 events on rows 5..14.

A failure block of `n` rows moves the header and the list down by `n` and costs
`n` events. Nothing else on the page moves, and the `last` row never moves.

### 3.2 The path row

`log` sits at the label column in bold text, as every label does. The path
starts at the label column + 12 and is dim.

The path is the directory that holds the event file and the sample files. It is
printed with `$HOME` shortened to `~`; an absolute path is shown as it is. At 60
columns the cell holds 42 columns, so the default `~/.local/state/hubctl/log`
fits whole. A longer path is clipped at the right edge of the cell, with no
marker: the default fits, and a `--log` path is one the user chose.

### 3.3 Columns at 75 columns and above

The wide table is used at width 75 and above. It needs 67 content columns: six
fixed cells, six gaps of two, and at least 12 for the detail.

| Field | Column at 80 | Width | Content |
| --- | --- | --- | --- |
| `time` | 5 | 8 | `HH:MM:SS`, 24-hour local time |
| `port` | 15 | 4 | `USBn`, blank for a session event |
| `event` | 21 | 6 | `power`, `data`, `link`, `config`, `error` |
| `state` | 29 | 9 | `on`, `off`, `connected`, `lost`, `changed` |
| `source` | 40 | 8 | `manual`, `auto`, `external`, `config`, `system` |
| `result` | 50 | 8 | `ok`, `refused`, `mismatch`, `timeout`, `rejected` |
| `detail` | 60 | 17 | the record's short detail, clipped at the cell |

The cells are placed from the label column as shown, with two columns between
each pair. The `detail` cell runs to the content end, so it is 17 columns at 80
and 12 at 75. Above 80 it grows; every other cell keeps its column.

```
│HUBCTL  LOG                                                             live  │
│                                                                              │
│   log         ~/.local/state/hubctl/log                                      │
│   time      port  event   state      source    result    detail              │
│   14:32:07  USB2  power   off        auto      ok        overcurrent         │
│   14:31:55  USB2  power   on         auto      ok        retry 1 of 3        │
│   14:30:22  USB4  link    connected  system    ok        045e:028e           │
   ...
│   14:26:31  USB2  config  changed    config    ok        retry 30 s          │
│   14:25:44        config  changed    config    ok        poll 0.5 s          │
│   14:22:37  USB2  power   off        auto      refused   interlock           │
│   14:19:03  USB4  data    off        manual    mismatch  echo differs        │
│   last    USB2 off - echo   port /dev/ttyACM0   normal   live   poll 1.0 s   │
│j/k scroll   SPACE back   q back                                              │
```

The diagram compresses the middle rows only.

### 3.4 Columns from 60 to 74

The narrow table has five cells. `source` is dropped and `event` and `state`
share one cell; the widest of them, `link connected`, is 14 columns.

| Field | Column at 60 | Width | Content |
| --- | --- | --- | --- |
| `time` | 4 | 8 | `HH:MM:SS` |
| `port` | 14 | 4 | `USBn`, blank for a session event |
| `event/state` | 20 | 14 | `<event> <state>` |
| `result` | 36 | 8 | `ok`, `refused`, `mismatch`, `timeout`, `rejected` |
| `detail` | 46 | 12 | the record's short detail, clipped at the cell |

The `detail` cell runs to the content end: 12 columns at 60 and 24 at 74. A
phrase longer than 14 columns is clipped, so the contract's event and state
words must fit 14 together.

`source` is the field that goes because the detail usually names it: an
automatic write reads `overcurrent` or `retry 1 of 3`, a link loss reads
`no reply`. `time`, `port`, `event`, `state` and `result` all survive, so the
page still answers what, where, when and how it ended.

```
│HUBCTL  LOG                                         live  │
│                                                          │
│  log         ~/.local/state/hubctl/log                   │
│  time      port  event/state     result    detail        │
│  14:32:07  USB2  power off       ok        overcurrent   │
│  14:31:55  USB2  power on        ok        retry 1 of 3  │
   ...
│  14:30:22  USB4  link connected  ok        045e:028e     │
│  14:26:31  USB2  config changed  ok        retry 30 s    │
│  last    USB2 off -   port /dev/ttyACM0   normal   live  │
│j/k scroll   SPACE back   q back                          │
```

### 3.5 Row content and truncation

The fields are copied from the record; the page adds nothing and invents
nothing. Two fields are clipped at the right edge of their cell, with no
ellipsis: `detail` and, at 60, `event/state`. Everything else is a closed
vocabulary and is never clipped.

An unknown word is printed as it is. A record the page cannot read is not shown
as an event; the contract owns what reaches the list.

The `port` cell is `USBn`, the same abbreviation as the `last` line. A session
event has no port and leaves the cell blank, which keeps the column quiet
instead of repeating a placeholder on every such row.

Two events recorded in the same second both appear; the list is ordered by
record, not by time.

### 3.6 The logging-failure block

While logging fails, the full text of the last failure is shown under the path
row. It is the one place the whole message is readable.

| Part | Text |
| --- | --- |
| first row | `! log failed - <message>` at the label column, in err |
| following rows | the rest of the message, wrapped, at the label column + 2, in err |

The message is wrapped on spaces to the content width, up to three rows. If it
still does not fit, the third row is clipped and ends with `...`. The block is
never larger than three rows, so the page can never lose its list.

```
│   log         ~/.local/state/hubctl/log                                      │
│   ! log failed - [Errno 13] Permission denied:                               │
│     '/home/shaun/.local/state/hubctl/events.jsonl'                           │
│   time      port  event   state      source    result    detail              │
```

Events recorded before the failure are still in memory, so the list keeps
showing them under the block. The footer also carries the marker of §7.

### 3.7 Empty states

| State | Row 4 | Header row |
| --- | --- | --- |
| logging on, nothing recorded | `no events yet`, dim | not drawn |
| logging off | `logging off`, dim | not drawn |
| logging fails | the failure block of §3.6 | drawn only if events are held |

The column header row is drawn only while at least one event is held: a header
over `no events yet` explains a table that is not there. The path row is drawn
in all three states, so the user can always find the directory.

### 3.8 Scrolling

The page is a window on 200 events, newest first, and only 18 or 10 of them fit.
`j` and `Down` move the window one event towards the older end; `k` and `Up`
move it one event towards the newer end. Both wrap: `j` at the oldest event
returns to the newest, `k` at the newest returns to the oldest. There is no
selection row and no highlight; the window is the only moving thing.

The window resets to the newest event when the page is opened, so `Log` in the
menu always starts at what just happened.

## 4. HISTORY

### 4.1 Rows

| Row | Content | When |
| --- | --- | --- |
| 3 | the column header row | only while at least one sample is held |
| 4..`H-2` | samples, newest at the top | - |

80x24: 19 samples on rows 4..22. 60x16: 11 samples on rows 4..14.

### 4.2 Columns

Four cells spread across the window from the label column, with equal gaps and
never less than two columns between them, the same rule as the port rows.

| Field | Column at 80 | Width | Align | Content |
| --- | --- | --- | --- | --- |
| `time` | 5 | 8 | left | `HH:MM:SS` |
| `voltage` | 27 | 9 | right | `4.61 V`, `(202 mV)`, `?` |
| `current` | 50 | 7 | right | `0.44 A`, `?` |
| `watts` | 71 | 6 | right | `2.15 W`, `?` |

The gap is `(content width - 30) // 3`, at least 2: 14 columns at 80 and 8 at
60. At 60 the columns are 4, 20, 37 and 52.

Values are formatted exactly as on the port row and the port detail page, so a
number reads the same wherever it appears. A residual reading on a port that is
off is `(202 mV)`, and the cell is 9 columns wide to hold it.

```
│HUBCTL  HISTORY - USB PORT 2                                            live  │
│                                                                              │
│   time                    voltage              current               watts   │
│   14:32:07                 5.02 V               0.21 A              1.05 W   │
│   14:32:06                 5.02 V               0.21 A              1.05 W   │
│   14:32:05                 5.01 V               0.22 A              1.10 W   │
   ...
│   14:31:15                 4.98 V               0.44 A              2.19 W   │
│   last    USB2 off - echo   port /dev/ttyACM0   normal   live   poll 1.0 s   │
│j/k scroll   SPACE back   q back                                              │
```

The diagram compresses the middle rows only.

The header cells use the same columns and the same alignment as their values,
so `voltage` sits over the right edge of its column. `time` is left-aligned in
both, because a clock is read from its first digit.

### 4.3 Scrolling

`j` and `Down` move one sample towards the older end, `k` and `Up` one towards
the newer end, and both wrap. The window resets to the newest sample on every
entry, including the return from another page.

A sample is recorded once per completed poll, so 600 samples cover about ten
minutes at the default 1 s period. The page is a window on that, and the file
holds the rest.

### 4.4 Empty state

With no samples held, row 3 reads `no samples yet` in dim and the header row is
not drawn. This happens on a port that was never polled, which is the same case
as the first second after start.

## 5. Keys

| Key | LOG | HISTORY |
| --- | --- | --- |
| `j`, `Down` | scroll to older events, wrapping | scroll to older samples, wrapping |
| `k`, `Up` | scroll to newer events, wrapping | scroll to newer samples, wrapping |
| `Left`, `Right` | none | none |
| `Enter` | back to the control page | back to the port detail page |
| `Space` | back to the control page | back to the port detail page |
| `h` | none | back to the port detail page |
| `m` | back to the control page | back to the control page |
| `r` | poll now | poll now |
| `q`, `Esc` | back to the control page | back to the port detail page |
| `a`, `d`, `p`, `?` | none | none |
| `Ctrl-C` | quit | quit |

`Enter` and `Space` do nothing but go back. Neither page has a selected row, and
neither page writes: the `last` line cannot change because of a key pressed
here. `h` returns the way it came, so the key that opens HISTORY also closes it.

`m` returns to the control page from both pages, as it does on every page that
is not the menu. HISTORY therefore leaves by `q`, `Esc` or `h` to the port
detail page, and by `m` to the control page, which is how the current sub-page
behaves: `q` to its parent, `m` to control.

The 0.4 s guard and the autorepeat rule of UI-MENU-002 §5 apply unchanged.

## 6. Footers

| Page | Text | Length |
| --- | --- | --- |
| LOG | `j/k scroll   SPACE back   q back` | 32 |
| HISTORY | `j/k scroll   SPACE back   q back` | 32 |
| Port detail, amended | `SPACE back   h history   q back` | 31 |
| Control | `SPACE power   d data   a auto   p pause   q quit` | 48 |
| Control, LOST and no device | `r retry   a auto   p pause   q quit` | 35 |
| Menu | `SPACE open   m close   q close` | 30 |
| Device | `SPACE back   q back` | 19 |
| Settings | `ENTER edit   SPACE change   q back` | 34 |
| Policy and current | `ENTER edit   SPACE change   p pause   q back` | 44 |
| Auto help | `? close   q back` | 16 |

The port detail footer gains `h history` and nothing else, because `h` is the
only key that opens HISTORY and the page has no free row to advertise it on.
Device and Help keep their own footer; the renderer needs a footer for the port
detail page separately from the two it shares today.

Every footer fits the bar at 60 columns with the marker of §7 drawn, whose
budget is 49 columns.

## 7. The logging-error marker

A logging failure is visible on every screen, including the no-device state
where there is no `last` row. It is drawn in the footer bar.

| Rule | Value |
| --- | --- |
| Text | `LOG!` |
| Cell | `" LOG! "`, 6 columns |
| Where | right-aligned in the bar, so its last character is at `W-2`, leaving one bar cell at `W-1` |
| Columns | `W-7`..`W-2` |
| Style | bold, err, drawn without reverse over the reverse bar: a dark chip on the light bar, the same treatment as the header badge |
| Hint room | the hints start at column 2 and stop at `W-10`, so they get `W-11` columns: 49 at 60, 69 at 80 |
| Clipping | the hints are clipped at `W-11`; the marker is never clipped and never moves |

At 60x16 a failing LOG page ends with:

```
│j/k scroll   SPACE back   q back                    LOG!  │
```

The marker is not the status and does not touch the `last` row, so the action
text keeps its columns and its position. The hints keep at least two blank bar
cells before the chip. Every footer in §6 is 48 columns or less, so no footer
loses a hint at 60 columns.

The marker is drawn while logging fails and not after the next write succeeds.
It is not drawn while logging is off, which is a choice and not a fault, and the
LOG page says `logging off` for that case.

With `NO_COLOR` the chip has no colour and is still legible: it is the only part
of the bar that is not reverse video, so it reads as a boxed `LOG!` at the right
end of the footer.

## 8. Tokens

The page adds no token. No background is set anywhere.

| Element | Token | Why |
| --- | --- | --- |
| `time` | dim | it is the frame the row hangs on |
| `port` | text | it names the subject |
| `event` | text, `error` in err | a word, with failure called out |
| `state` | ok for `on` and `connected`, dim for `off`, err for `lost`, text otherwise | the same reading as the port row |
| `event/state` at 60 | the `state` token, err when the event is `error` | the cell is one field and carries one state |
| `source` | dim | it qualifies the event, it is not the event |
| `result` | dim for `ok`, err otherwise | a failure is the reason to look |
| `detail` | dim | it is a hint; the file has the record |
| column header row | dim | it labels, it does not compete |
| `log` label | text, bold | every label on every page is bold |
| path | dim | it is a reference, not a reading |
| failure block | err | it is the one thing on the page that is wrong |
| HISTORY `time` | dim | as on LOG |
| HISTORY values | text, `?` in dim | as on the port row |

State colour never carries a meaning on its own: every state word is spelled
out, and every result word is spelled out, so the pages survive `NO_COLOR` and
the 8-colour fallback.

## 9. Menu and port detail

`Log` is the fourth menu item, after `Device`, `Settings` and `Help`, and opens
the LOG page. `Enter` and `Space` open it; `j` and `k` wrap over four items.

The port detail page keeps rows 9 and 10 free and `Back` on row 11. Only its
footer changes, by §6.

## 10. What the renderer needs

| Need | Shape |
| --- | --- |
| Screens | `LOG` and `HISTORY` added to `menu` |
| State | a log window offset and a history window offset, both reset on entry |
| Selection | neither page has a selectable row; `items()` returns no rows and `index()` is 0 |
| Movement | `j` and `k` on these screens move the window, not a row |
| Logger | its state (`ok`, `off`, `error`), its directory, and the last failure text |
| Records | the 200 events, newest first, and the 600 samples of the requested port, newest first |
| Footer | a port detail footer distinct from the Device and Help footer |
| Marker | a footer built as hints plus an optional chip, the chip outside the reverse span |

`render()` stays pure: the records and the logger state arrive the way `usb` and
`auto` arrive today, as extra keyword arguments.

## 11. Out of scope

No filtering, no search, no per-port log view, no log rotation or cleanup from
the UI, no export, no paging past 200 events or 600 samples, no date column.
The list shows a clock and not a date: an event held across a day boundary shows
`HH:MM:SS` and the calendar day is in the file. The window is 200 events, which
under normal use stays inside one session, so this is a known limit and not a
defect to design around now.

HISTORY shows one port. Comparing two ports' samples side by side is not a
page; the files hold both series.

## 12. Verification

| Clause | Method | Where |
| --- | --- | --- |
| Both pages draw on rows 1..H with rails at 1 and W, header 1, `last` H-1, footer H, body 3..H-2 | pure `render()` assertions | host |
| Every line is exactly `width` visible columns, 60x16 to 200x60, at 60, 75, 80, 120, 200 | render sweep | host |
| LOG shows 18 events at 80x24 and 10 at 60x16, newest first | render assertions | host |
| HISTORY shows 19 samples at 80x24 and 11 at 60x16, newest first | render assertions | host |
| The wide table is used at 75 and above, the narrow one below, and the detail cell is 12 or more in both | render at 74 and 75 | host |
| `source` is absent at 60 and present at 80; `event` and `state` share one cell at 60 | render assertions | host |
| The path row is drawn on every LOG state, including logging off and a failure | render assertions | host |
| The failure block wraps to at most three rows, keeps the full text and ends with `...` only when clipped | render assertions | host |
| The empty states read `no events yet`, `logging off`, `no samples yet`, and no header row is drawn | render assertions | host |
| `j` and `k` scroll one event or sample and wrap at both ends; entry resets to the newest | TUI loop with a fake clock | host |
| `Enter` and `Space` go back; no key on either page writes | TUI loop | host |
| `h` on the port detail page opens HISTORY for that port; `h`, `q` and `Esc` return to it | TUI loop | host |
| The menu holds four items and `Log` opens LOG | menu and TUI assertions | host |
| The marker is drawn on every screen while logging fails, including no device | render sweep over screens | host |
| The marker sits at `W-7`..`W-2`, keeps two blank bar cells after the hints, and no footer clips at 60 | render sweep, all footers, 60 to 200 | host |
| The marker survives `NO_COLOR` and the ASCII fallback | render with colour and UTF-8 off | host |
| The `last` action text is unchanged on both pages | render assertions | host |
| The port detail page still has rows 9 and 10 free and `Back` on row 11 | render assertion | host |
| Visual quality | review against frames S..W | human |

A visual row is a review, not a test.
