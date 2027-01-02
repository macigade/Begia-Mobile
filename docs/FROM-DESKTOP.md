# For the Android session — what changed on the desktop side

A running bulletin, newest entry first. The Android/phone session reads this
to find out what moved under it: fixes, new endpoints, changed contracts.

**Read [ANDROID-PORT-HANDOFF.md](ANDROID-PORT-HANDOFF.md) first** — that is the
standing brief (what BEGIA is, the A-or-B decision, what the two legacy
attempts already paid for). This file is only the delta since it was written.

**This file is mirrored** into the phone repo (`Begia-Mobile`) at
`docs/FROM-DESKTOP.md`, byte for byte, by `tools/sync_android_inform.py`. **The
copy here is the source of truth** — edit this one and run the script; a change
made on the mirror is overwritten by the next sync. `--check` tells you whether
the mirror is stale without touching it.

**How this is kept:** whenever the desktop program changes in a way the phone
can see — an endpoint, a payload, a shared file under `ui/` or `app/`, or a
bug that would reproduce on the phone — an entry goes here in the same commit
as the change. Entries say what to *do*, not just what happened.











---

## 2026-12-29 — io-project-finds-2 (`ui/js/289-ioproject.js`; server: `app/iocheck/project.py`, `plcbox.py`, `sharing.py`, `app/main.py`)

- `POST /api/ioproject/checks/{cid}/run` answers `added: 0`: the page says how many were not found and stays on the project. It opened the Check tab, whose list is the one of before.
- Any request that changes an I/O project answers 500 with `the project file could not be written: ...` in `detail` where the disk refuses it, and the project does not have the change.

## 2026-12-29 — check-raw-rules-1 (`ui/js/280-iocheck-words.js`, `ui/js/286-iocheck-check.js`; server: `app/iocheck/`)

- An analog row of the I/O check that was a signal with a gain or an offset at the check's start has them beside it in the check's frames: `scale: [gain, offset]` (also on such a DB member). None: the row is as the PLC has it.
- `baseline`, `last` and the value in `edges` stay in what the row shows. Whether it is disconnected (`edges[..][2]`) is judged by the PLC's word, worked back with `scale`: `iocPlcWord(it, v)` in the shared page file. A page of your own that compares a row's number with 32512 or -4864 has to do the same.
- The check's CSV has the page's words under Note for a row with `blind`: "moved while the link was down - do it again", or "moved blind since" where it has events too.
- No new word, no layout change.

## 2026-12-27 — calc-input-check-1 (server: `app/state.py`, `app/links.py`, `app/push.py`, `app/drivers/opcua.py`, `app/routes/iocheck.py`)

A phone that takes `app/` as it is has nothing to do. No route is new or gone, no payload has a new field.
- A hidden input of a recorded calculated signal that a running I/O check has is read with the signal's own gain and offset from the trial's start to its end (`State.hold`). The check goes on with the PLC's number.

## 2026-12-27 — io-project-finds-1 (server: `app/routes/ioproject.py`, `app/routes/ioinputs.py`)

A phone that takes `app/` as it is has nothing to do. No route is new or gone, no payload has a new field.
- `GET /api/ioproject/report.csv`, `.xlsx` and `.pdf`: the `Content-Disposition` header has a plain `filename` and the real one in `filename*` (RFC 5987), as a trial's CSV has. A client that takes the name from the header reads `filename*` first.
- `POST /api/ioproject/checks/{cid}/run` with `replace`: a refusal (409, 404) leaves the I/O check's list as it was. So does an answer with `added: 0`: the PLC let none of the signals be read.

## 2026-12-27 — two-answers-1 (server: `app/recording/watch.py`, `app/iocheck/taglist.py`)

A phone that takes `app/` as it is has nothing to do. Two answers that were 500 are not any more:
- `GET /api/watch` and `GET /api/hosting` while an I/O check's file cannot be written: `iocheck.summary` holds the counts, whole numbers only, as before. The words of why are in the check's own frame (`unsaved`), not here.
- `POST /api/iocheck/import` with a file that cannot be read answers 422, the reason in `detail`: `this is not a tag table BEGIA can read (...)`.

## 2026-12-27 — iocheck-pace-members-1 (server: `app/iocheck/pace.py`; no page file, no layout change, no new word)

A phone that takes `app/` as it is has nothing to do. No route is new or gone, no field changed; three figures are smaller where the S7 PLC takes 64 signals in one request:
- GET `/api/iocheck/scope`: `limits[...].limit`, `limits[...].items_per_request` and `pace.items_per_request` go by 32 DB members a request, as they are read, not by 64. The start row's "up to ..." is about half of what it was there.
- the refusal of POST `/api/iocheck/start` names the same smaller number. Which searches are refused has not changed.

## 2026-12-27 — delete-under-check-1 (server: `app/routes/connections.py`)

A phone that takes `app/` as it is has nothing to do.
- `DELETE /api/connections` answers 409 with `stop the I/O check before changing the connection` for the connection of the PLC a running I/O check is on, the first PLC's too. Every other connection is deleted as before. A client of its own shows `detail`, as it does for the other refusals of this route.

## 2026-12-27 — iocheck-tags-by-name-1 (server: `app/routes/ioinputs.py`)

A phone that takes `app/` as it is has nothing to do. No route is new or gone, no payload has a new field.
- `POST /api/iocheck/import` (a tag table) and the import of a drawing's tags over OPC UA find a tag among the PLC's inputs and outputs only, by its whole name. A data block's member of the same name is not put on the list any more: such a tag is in `skipped` with `not in this PLC's OPC UA`, as before for one that is nowhere. A tag with a point in its name is found.
- A server without the SIMATIC folders is asked as before. S7 connections are not touched.

---

## 2026-12-26 — calc-input-unseen-1 (server: `app/state.py`, `app/hub.py`, `app/links.py`, `app/push.py`, `app/recording/calc_rec.py`, `trigger.py`, `app/routes/signals.py`, `common.py`, `recording.py`; no page file, no layout change, no new word)

A phone that takes `app/` as it is has nothing to do. No route is new or gone, no payload has a new field. What a client of its own can see:
- `PATCH /api/signals` with `seen: false` answers as before and the signal is `seen: false` for every page. It still has readings while a running trial's calculated signal or an armed trigger needs it, and none from then on. A client that draws by `active` or `seen` shows nothing of it.
- an armed trigger is not disarmed any more because a signal of its rule was hidden. With Recorded switched off it is, as before.
- a recorded calculated signal whose input was not read when the trial began has no values from the time that input was last read until it is shown again (they were the last value ever read, good).
The phone's and the classic look have no control that sets `seen`; only the Engineering look's tree does.

## 2026-12-26 — tls-finds-1 (server: `app/net/tls.py`, `app/access/auth.py`, `pageshare.py`, `state.py`; no page file, no layout change, no new word)

A phone that takes `app/` as it is has nothing to do. No route is new or gone. What a client of its own can see:
- a PC whose name has a letter outside plain ASCII answers on HTTPS now. Its certificate names it in the A-label form (`xn--...`), beside its addresses. Reach it by an address or by that form. The authority is made as before; a phone that trusts one goes on trusting it.
- where the authority's key did not belong to its certificate (a cut in the middle of making it), the authority is made anew when a server certificate has to be signed: the phone is asked to trust the new one, as after the key was deleted.
- `devices` in the sharing's payload (this PC only) lists only sessions that are good now.

## 2026-12-26 — calc-window-1 (server: `app/calcstream.py`, new `app/calclong.py`, `app/hub.py`, `app/recording/calc_rec.py`, `store.py`, `trigger.py`, `app/routes/recording.py`; no page file, no layout change, no new word)

A phone that takes `app/` as it is takes the new file `app/calclong.py` with it; nothing else to do. No route is new or gone, no field changed. What a client of its own can see:
- a trial that records a calculated signal over a long window starts at once; that signal's rows from before the start are in the file with one of the first flushes, not in the answer to the start. They are all there after the stop. A stop waits for them two minutes at most: is the look-back not at its end by then (only a formula without an end), the calculated signals of that trial have no rows in the file, as one that could not be worked out while recording.
- POST `/api/trigger/arm` for a trigger on such a signal answers when its value is there, as before, but the other requests are answered meanwhile. After a PLC comes back its mark beside the condition is empty until then.
- `app/calc.py` and the page's `js/075-calc.js` are untouched: a formula means what it meant.

## 2026-12-26 — beside-sim-1 (server: `app/routes/connections.py`, `app/state.py`, `links.py`, `push.py`, `app/drivers/opcua.py`, `app/drivers/s7plus/driver.py`; no page file, no layout change, no new word)

A phone that takes `app/` as it is has nothing to do. No route is new or gone. What a client of its own can see:
- after POST `/api/sim/start` with several PLCs on air, the conditions and chart settings on the signals of the PLCs beside the first wait in `beside` and are back after `/api/connections/join`; POST `/api/connect` with the simulator's own address leaves `beside` as it is.
- a `status` frame comes also when only `error` (or a link's `error` in `links`) changed, with `state` still "reconnecting": take the reason from the last frame.
- the `event` "link lost, <PLC> (<reason>)" has the reason of the loss also when a Reconnect followed at once.

## 2026-12-26 — trigger-text-finds-1 (server: `app/hub.py`, `app/recording/trigger.py`; no page file, no layout change, no new word)

A phone that takes `app/` as it is has nothing to do. What a client of its own can see: a text signal taken off the list is no longer in `texts` of the first frame; the `event` marks of a lost link and of a trial the trigger starts are the sentences there were, now the right one of them.

## 2026-12-26 — several-plcs-finds-3 (server: `app/config.py`, `state.py`, `app/routes/connections.py`; no page file, no layout change)

A phone that takes `app/` as it is has nothing to do. No route is new or gone. What a client of its own can see:
- POST `/api/welcome/connect`, `/api/connections/connect`, and `/api/connections` with `connect`, for the PLC that is the first already: conditions and chart settings on the signals of the PLCs beside it wait in `beside` and are back after `/api/connections/join`, with its `trigger` and `panes` messages.
- DELETE `/api/connections`: what waits in `beside` for that PLC goes with it.

## 2026-12-26 — last-error-1 and several-plcs-finds-2 (server: `app/drivers/opcua.py`, `app/drivers/s7plus/driver.py`; `app/state.py`, `config.py`, `links.py`; no page file, no layout change)

A phone that takes `app/` as it is has nothing to do. No route is new or gone. What a client of its own can see:
- `status`: `error`, and `error` of each entry of `links`, is empty once that PLC is connected and after a Disconnect. It kept the last reason for good. The `error` of the frame itself is still the first PLC's, whichever one `state` is about: with several PLCs read the entry's own.
- Disconnect and POST `/api/connect` with the same address: conditions and chart settings on the signals of the PLCs beside the first are back with them.

## 2026-12-25 — several-plcs-finds-1: each PLC keeps its own signals (server: `app/config.py`, `links.py`, `state.py`, `app/routes/common.py`, `connections.py`, `signals.py`; no page file, no layout change)

A phone that takes `app/` as it is has nothing to do. No route is new or gone. What a client of its own can see:
- POST `/api/connections/connect`: when the PLC names a signal set, `signal_set` (`set`, `loaded`, `why`) comes as before; the list on screen is that set's or empty, never the PLC's before it. A new `why`: "it was made on another PLC".
- POST `/api/connections/join` can be followed by a `trigger` and a `panes` message: conditions and chart settings that waited for this PLC are back.
- The `signals` message comes once more when the index of a PLC beside the first is done.
- `config.json` has one new key, `beside` ({} when nothing waits). A project whose lists were mixed up is put right when it is read (`config.rows_to_their_plc`).

## 2026-12-25 — gain-resubscribe-1: a changed gain or offset takes effect at once (server: `app/state.py`, `app/hub.py`, `app/routes/signals.py`, `app/routes/iocheck.py`, `app/routes/ws.py`, both PLC drivers; no page file, no layout change)

- After PATCH `/api/signals` or `/api/signals/bulk` with a `gain` or `offset`, the signal's last value comes once more in a `data` message, one millisecond later, with the new gain. The curve a page has drawn before stays as it was until the page is loaded again.
- A reading whose number cannot be worked back (it came while the gain was 0) is a gap: `null` in a `data` message, as every other gap.

## 2026-12-25 — opcua-text-1: a text that is not UTF-8 (server: `app/hub.py`, new `app/plaintext.py`, `app/iocheck/rules.py`; no page file, no layout change, no new word)

Nothing to do. A text signal's value can hold "�" where the PLC sent a byte that is no UTF-8. `app/plaintext.py` is a new file: it goes with `app/`.

## 2026-12-25 — iocheck-estimate-1: the I/O check's read times beside slower S7 signals (server: `app/iocheck/pace.py`; shared `ui/js/280, 286`; no layout change, no new word)

A phone that takes the shared scripts and `app/` as they are has nothing to do. The figures of GET `/api/iocheck/scope` (`limits`: `rows_ms`, `rows_ms_search`, `requests`, `limit`, `every_ms`, `verdict`) keep their names; beside texts and other slower signals the times are shorter and the limit can be higher than before, as the poll loop really reads; no search is asked about that was not before. **`js/280 iocStartNote(scope, search, pick)`** lost its count of rows: the page no longer works a time out of `batch`. For a small search `every_ms` and `hold_ms` can be larger than before: they said less than the real wait. A running check's `search` may carry `longest_ms`, the longest round, when `hold_ms` comes from it.

## 2026-12-25 — opcua-watch-1: over OPC UA "link lost" stands where the PLC was last heard (server: `app/drivers/opcua.py`, `app/push.py`; no page file, no layout change)

`app/drivers/opcua.py` keeps when the server was last heard (`heard_ms`, and `lost_ms` as the link is lost), and `app/push.py` dates the trial's "link lost" with it: up to 9 s earlier than
before. The event reaches the page with that `t_ms`, a little in the past. The library's own watch is 4 s instead of 1 s. No route, no page file and no word changed. To do: nothing but
taking `app/` over.

## 2026-12-25 — refusal-or-link-1: over OPC UA a refused read rate is not a lost link (server: `app/drivers/opcua.py`, `app/routes/common.py`, `ioinputs.py`, `pnid.py`; no page file, no layout change)

A phone that takes `app/` as it is has nothing to do. A client of its own should know:

- **`unsubscribed`** in the status can now hold every signal of one rate while the state stays `connected`. It can get shorter by itself: BEGIA asks the PLC for them again, and the status is sent when they are read.
- **Adding tags from a tag table, and a drawing's tags,** answer 409 with the PLC's reason in `detail` when the PLC refuses its list of names, or 502 with `indexing failed: ...` when the link fails without a word of the PLC's. It was a 500 without a reason.
- **A block the PLC refuses to list:** GET `/api/dbview`, GET `/api/dbcompare` and POST `/api/signals/preset` answer 409 with the PLC's reason, not 404 "holds no member" or every member as missing. An add with `expand` names the reason in `skipped`.

## 2026-12-25 — opcua-faults-1: a folder the OPC UA server refuses is no longer an empty one (server: `app/drivers/opcua.py`, `app/search_match.py`, `app/routes/ioinputs.py`; no page file, no layout change)

A phone that takes `app/` as it is has nothing to do. A client of its own should know:

- **GET `/api/browse`** of a folder the PLC refuses answers 409 with the PLC's reason in `detail`, not 200 with an empty list. Show the reason. A lost link answers as before.
- **The search index** says `partial` when a folder, or a single variable, stayed refused; `failed` when the top could not be read. The next search builds it again.
- **A name with a sign outside ASCII** (°, –) is found when it is typed exactly, over S7 too.

## 2026-12-25 — add-signals-rate-1: the read time in the question before many S7 signals are added is the driver's own count (server: `app/routes/signals.py`, `app/drivers/s7plus/driver.py`; no page file, no layout change)

A phone that takes `app/` as it is has nothing to do. The 422 of POST `/api/signals/bulk` and of the pasted list keeps its shape and its words; only the numbers in `detail` are other ones: the tags a read holds and how often each signal would be read. Do not work them out on the page from the number of signals.

## 2026-12-24 — backfill-silence-1: the start-up points of `/ws` hold what a signal is held at (server: `app/hub.py`, new `app/thin.py`, `app/routes/ws.py`, the trial's readers; no shared page file, no layout change)

A phone that takes the shared scripts and `app/` as they are has nothing to do; **take the new file `app/thin.py` with the others**, the hub does not start without it. Code of its own:

- **`backfill` in the `init` frame** keeps its shape, `[[t_ms, value or null], ...]`, stamps rising, about as many points as before. Besides each stretch's lowest and highest it now has the last reading before a silence, good or null. Hold a point's value until the next point.
- **Gaps**: a signal with a few has every one of them, from its first null to the first good reading after it, one null each: do not take the number of nulls for the number of bad readings. With very many gaps, not each is sent, but a null sent is a gap until the next point.

## 2026-12-24 — trial-unknown-1: a lost link is a gap in a trial's charts (shared `ui/js/210, 220, 222, 240, 241, 242, 251`; no server change, no layout change)

- **`js/210 trialDrawn`, `trialSeries`**: the line of a trial's signal stops at the loss and goes on at the end of each stretch of the trial's `unknown` (GET `/api/trials/<file>`, of `calc-data` for the calculated ones: `[[from_ms, to_ms or null]]` by signal id). A reading stamped inside a stretch is not drawn in it and is the value held from its end. A signal sent thinned holds at the loss, from the stretch's end and to the trial's end, by the readings the server keeps for that (nan-dash-1 below); not before a bad reading, since the point before one need not be the last reading. The page's own rule from the words of the marks (`js/241 trialOutages`) is gone: `trialUnknown`, `trialReadings` in its place.
- **`js/240 sigStats`**: figures of 0 readings are the server's where it has any, and none otherwise.

---

## 2026-12-24 — nan-dash-1: an invalid number is a gap, not dropped (server: every driver, `app/hub.py`, the trial's readers, the I/O check; shared `ui/js/010, 070, 116, 170, 190, 240, 251, 286`, `ui/splash.js`; no layout change)

A phone that takes the shared scripts as they are has nothing to do. Code of its own:

- **Live**: a reading that is no number (NaN, infinite) comes as `[t_ms, null]`, as one the PLC marked bad always did. It was not sent before. Draw a gap and show a dash for the value, never the last good one and never 0.
- **`GET /api/trials/<file>`**: `null` in `series` for such a reading, `stats` counts it in `n_bad` and ends the value before it there, so `avg` can differ from before for a trial that holds any. **`/stats`**: `at_t0` / `at_t1` are `null` where the signal was in a gap then.
- **A series sent thinned** (`stats[id].n` more than its points) now also has, besides each bucket's lowest and highest: the first good reading after a gap and the last row of a bucket with a gap; the last reading before a silence longer than the trial's length over the number of buckets; the last reading before each stretch of `unknown`, and the one in force at its end, at its own time (it can lie inside the stretch). So it can have more points than before, and more than `max_points` in a signal with many gaps.
- **The I/O check**: a row can have `gap: true` while its input reads no number: show a dash under Now. `last` keeps the last number read, for the comparison after. The key is missing otherwise. A row is sent again when it changes, and that is not an event: do not announce it. The watch's `GET /api/watch` has `value` "" for the row that moved last while it reads no number: show a dash.
- **The value tag at a chart's right edge** (`js/190 edgeGap`, `js/170 axisTagPlugin`): "—" at the height of the last value while the newest reading is null.
- **A CSV or live export opened on the phone**: the comment lines read "marked bad or with no number" (they were "marked bad").

---

## 2026-12-24 — live-last-reading-1: a live signal that goes quiet is held at the value last read (shared `ui/js/170, 180, 190, 220`; no server change, no layout change)

- **`js/190 thinForPixels`, `thinToGrid`**: a pixel column with no reading in the column after it (on the grid also the newest one) keeps its last reading beside its lowest, highest and first gap. On the grid it stands at 11/12 of the column; `js/220 gridReadingAt` finds it back. A signal that goes on being read has no point more.
- **`js/170 pointsOfLive(sig)`** instead of `pointsFor()` for the traces of a live chart: with Points on, dots only where the store has a reading. A chart of Live has its grid in `u._grid`, as Analyse on Live had.

## 2026-12-24 — page-boot-1: nothing of the page runs before its last script is in (new shared `ui/js/005-page-gate.js`, the first script; `ui/index.html`, `ui/js/090, 100, 190, 270`; no server change)

A phone that takes the shared page as it is has nothing to do; `ui/boot.html` is as it was, `ui/splash.js` (the boot page plays it too) listens for the page being seen on the window now. To know:

- Until the page's DOMContentLoaded a tap, a key and a scroll do nothing, timers and answers wait, and the socket is not open yet. A shell that calls page functions itself while the page loads is not held back: call them after `onPageFinished`, as before.
- The welcome waits for the server's first status frame, 5 s at most, before it shows the door or goes: on a slow device the door came up although BEGIA was connected.
- A script of the phone's own in `index.html` goes after `js/005-page-gate.js`; what it starts at load that later scripts must be there for: `pageWhen(fn)`.

---

## 2026-12-24 — live-join-1: a bad value in a live chart is a gap to that signal's next good reading (shared `ui/js/170, 190, 220`; no server change, no layout change)

- **`js/170 joinGaps` is Live's join too** (`js/190 redraw`, `js/220 updateAnalysis` and `anChartBuild`): after `uPlot.join` the rows from a null up to that signal's next own point are null. uPlot ends a gap at the next row of the table, and with several signals that is another signal's. Only the columns of signals with a null among their own points are walked, as Live joins at every draw.
- **`js/190 holdToGap`** (in `liveSeries` and `js/220 updateAnalysis`): before a null a point 1 ms earlier with the value held, where the reading before it is more than a pixel away; an overflow of an mA signal counts as a gap too. uPlot blanks from the reading before the null on. As `js/210 trialDrawn` does for a trial. A series without a null comes back as it is.
- Code of its own that reads a live chart's joined table finds null (not undefined) at the other signals' rows inside a gap.

## 2026-12-23 — trial-held-ask-1: what a signal held in a zoomed window of a thinned trial (new shared `ui/js/222-window-held.js`; `ui/index.html`, `ui/js/102, 114, 170, 185, 220, 240`; no server change, no layout change)

- A phone that takes the shared scripts takes the new one too: `ui/index.html` loads it after `js/221`. It calls `GET /api/trials/<file>/stats?t0_ms&t1_ms&ids`, which is there since the A/B figures.
- **When it asks**: 200 ms after the last change of a trial chart's window, one request for all the charts of a trial that show the same window. Only for signals the server thinned (`stats[id].n` more than the points sent) without a point in the window. Not in a gap, not where the link was down, not past the trial's end. A window's answer is kept (40 windows a trial); one that failed is not asked again for that window.
- **What it draws**: no reading in the window (`n` 0): `at_t0`, flat. A signal drawn as a line, with a point on both sides, stays as it was. Readings in it: `at_t0`, `min` and `max` at their times, `at_t1`. One drawn as a line goes through `min` and `max` alone while it has points on both sides. One in steps is drawn only where the answer says every reading (as many as `n`, the last of them `at_t1`): else a short pulse would stay on to the edge. `n_bad` over 0: as before, for the answer does not say when. `at_t0` null and no reading: a gap.
- The points are in the chart's own table while it shows that window (`u._winAsk`; `u._winAsk.base` is the table without them) and go out when the x scale gets another. Code of its own that reads `u.data[0]` for a trial's first and last time takes `u._winAsk.base` where there is one.

## 2026-12-23 — outage-truth-1: a trial's answer has `outages`, the list its exports use (server `app/recording/export_csv.py`, `viewer.py`; no page change)

A phone that takes the shared scripts as they are has nothing to do. Code of its own that reads `GET /api/trials/<file>` can use:

- **`outages`: `[[lost_ms, back_ms, mark_ms, conn]]`**, in time order, the times as `started_ms` and the events are. `back_ms`: the reading that shows the connection was back; `mark_ms`: when BEGIA noted "link restored", later by up to a few seconds. In an outage that lasts to the end of the trial `mark_ms` is `null`, and `back_ms` too where no reading came after it. `conn`: "" the first PLC, else the id in the keys (`@id:...`). No outage: no key. It is worked out from the file as it is read, so an older trial has it too.
- **`unknown`: `{"<signal id>": [[from_ms, to_ms], ...]}`**, the keys those of `series`: when a signal is not known because of a lost link, `from_ms <= t < to_ms`; `to_ms` `null`: to the end of the trial. Only signals that have any. It is where the signal's cells of the CSV are empty - strings, the fast channel and calculated signals included -, so a page needs no rule of its own. Do not draw a line across it. `GET /api/trials/<file>/calc-data` has it for the calculated signals it answers with.
- **The figures leave those stretches out too** (2026-12-24): `GET /api/trials/<file>/stats` and the trial's `stats` count nothing of them - not in `avg`, `min`, `max`, `n` or `n_bad` -, and `at_t0` / `at_t1` are `null` where that end lies in one. A window inside one has `n` 0 and `null` for all; one that begins in one can have `at_t0` `null`, `n` 0 and still a `min`, `max` and `avg`: what the signal holds once it is known again. A trial without a lost link answers as before.

## 2026-12-23 — trial-truth-1: a trial's answer has `link_log`, and each series ends with the last reading (server `app/recording/store.py`, `viewer.py`, `trial_read.py`; no page change)

A phone that takes the shared scripts as they are has nothing to do. Code of its own that reads `GET /api/trials/<file>` can use:

- **`link_log`: `[[t_ms, up, conn]]`**, in time order: 1 the connection to that PLC was up, 0 down; `conn` "" the first PLC, else the id in the keys (`@id:...`). In a trial recorded from now on the first row of each recorded PLC is at the trial's first moment (the pre-trigger's start), up or down. An older trial has only the changes during it. Without a single row the key is missing: nothing is known, which is not the same as "it was up". The times are the trial's own, as `started_ms` and the events are.
- **`series[id]`** ends with the signal's last reading (`null` where the PLC marked it bad), so it can be one point longer than before. It can have the time of the point before it.

## 2026-12-23 — trial-axis-1: a trial's Y axes, a signal that only holds its value, a blank time label (shared `ui/js/015, 170, 220, 240, 241`; no server change, no layout change)

- **A trial's Y range arrives** (`js/170 settledRange`, `settleStop`; used in `js/220 anChartBuild`, so Combined and Panes): a range went 28 % of the way at each draw, and a trial's chart is drawn once for a change. It is now drawn on, a frame at a time, until every range is the one of what it shows: at most 0.3 s, and stopped when the chart is taken away. The way is kept on the chart (`u._settle`), not in `yEase`, which is Live's alone now. A phone that draws a trial with code of its own: the same, or the true range at once. Never one eased step alone.
- **A trial's line is drawn where its value was held** (`js/210 trialDrawn`, in `trialSource().series` and `valueAt`): the drawn points are the readings and some made ones. A value holds up to a bad reading and, after the last reading, up to `stopped_ms`; a trial without it (recording, or cut short) has no such end line. Neither goes past the moment the link was lost. The outages are read from BEGIA's own marks (`js/241 trialOutages`: `marks` with `own` false, "link lost (why)" / "link restored", with several PLCs "link lost, <PLC> (why)" / "link restored, <PLC>" for the signals of that PLC; none for the fast channel). A signal the server sent thinned (`stats.n` more than its points) gets no held line: its last point need not be its last reading. The made points have no dot (`madeAt`, `js/170 pointsOfReadings`).
- **A gap goes on to the signal's own next point** (`js/170 joinGaps`: after `uPlot.join`, the rows from a null up to that signal's next point are null too, for a trial's charts). With several signals in a chart uPlot ended it at the next row of any of them.
- **The Y range takes in what a signal holds in the window** (`js/170 heldInWindow`, `drawnInWindow`): beside the points there, the level a line in steps comes in with, or, drawn as a line, where it crosses the window's two edges. With no point in the window it was 0 to 1, and a step's first level was off the plot.
- `js/015 rulerLabels`: a tick given as null has the label null (it was read as 1970, `:00`).

## 2026-12-23 — held-window-1: a held Analyse made again keeps its window (shared `ui/js/220`; no server change, no layout change)

A phone that takes the shared scripts as they are has nothing to do. Code of its own that makes a held chart of Live's readings again: take the window on screen from the chart before it goes, and give it to the new one before it is first drawn (`anHeldKeep`, `updateAnalysis`). A new uPlot has no window. The last one up to the newest reading is only for a chart that was never drawn. A zoomed trial in Combined is the same: its zoom goes to the new chart, its strings' strip and the ruler. Not zoomed, it is made again whole. **Reset zoom is `buildAnalysisChart(true)`**, the one call that lets the window go. (A trial's Y ranges: see trial-axis-1 above.)

## 2026-12-23 — reconnect-address-1: Reconnect of a PLC whose address was edited (server `app/state.py`, `app/routes/connections.py`, `app/routes/common.py`; no shared `ui/` file, no layout change)

- **`POST /api/connections/reconnect`** at another address or protocol than the link is on: 409 "stop the trial before changing the connection" while a trial records or starts, 409 "stop the I/O check before changing the connection" while the check reads that PLC. Show `detail`. Otherwise the `signals` frame with `plc_changed` comes first (the entry below), `conn` the PLC's id. At the same address nothing changed, also in a trial.
- **`POST /api/connect`** with the address and the user the first PLC is on (`plc_endpoint`, `username` of the status) and no password is its Reconnect: when it is a saved PLC (`active_connection`), the server dials it as it is saved now and it keeps its name. Send what was sent before. At an edited address `plc_changed` comes, `conn` "".
- **`POST /api/connections/leave`** of the first PLC, when the next one's address was edited: two such frames, `{"conn": "<id>", "was": ""}` and then `{"conn": "", "was": "<id>"}`. Taken in order they need no code of their own.

## 2026-12-23 — value-tag-1: a value tag says the value at the chart's right edge (shared `ui/js/170, 180, 190, 220`; no server change, no layout change)

A phone that takes the shared scripts as they are has nothing to do. For code of its own that draws charts:

- **`axisTagPlugin(sigs, colourOf, readingAt)`** (js/170): with nothing pointed at, a tag says the last value at or before `u.scales.x.max`, never the last one in the data - a held chart is given readings past its window. Pass **`edgeReading`** (js/190) as `readingAt` for a chart of Live's readings; leave it out for a trial, whose points come thinned. It is called with the right and the left edge: a signal that has been bad since before the left edge has no value to say. On a chart that follows (no `u._heldKey`), a reading past the Y axis - which goes a part of the way at each draw - gives way to the last value drawn.
- **`heldMore(u, sigs, norm, traces)`** (js/190): `traces` are the signals that have a tag, so that a held chart is drawn when only a tag's value changes.

## 2026-12-23 — older-curve-1: the `signals` frame says when another PLC is behind a connection (shared `ui/js/020-api.js`; server `app/state.py`, `app/routes/connections.py`, `app/routes/ws.py`)

A phone that takes the shared scripts as they are has nothing to do. Code of its own that keeps readings by signal id has:

- **`{"type": "signals", ..., "plc_changed": {"conn": "", "was": ""}}`**. `conn` is the connection that has another PLC now: "" the first, else the id in the keys (`@id:...`). Drop every reading, string and string history held under that connection's keys BEFORE taking the list, and what was calculated from them. Not `udp:` keys. The frame comes before the new PLC's first reading.
- **`was`** not empty: the PLC with that id takes the place, and its keys lose their `@id:`. Move what is held under `@was:X` to `X`.
- A `signals` frame without `plc_changed` is the same PLC: keep what is held.

## 2026-12-23 — page-speed-1: the page draws what is seen and what changed (shared `ui/js/070, 140, 170, 180, 190, 210, 220`; no server change, no layout change)

A phone that takes the shared scripts as they are has nothing to do. For code of its own that touches the charts:

- **A chart out of view is not drawn** (`c.off`, js/190 `watchCharts`, an IntersectionObserver on `#charts`). Its `u.scales.x`, data and canvas can be old: read the window with **`chartX(c)`**, and call **`chartCatchUp(c)`** before taking its picture, its data or holding it.
- **`redraw(auto, only)`**: `only` is a Set of charts to draw and nothing else. A page that was visible and is hidden (`pageAway()`) draws nothing until `visibilitychange`; a WebView that never reports itself visible draws as before.
- **`updateAnalysis(auto)`**: `auto` for a data frame, which the draw budget may hold back; without it, it draws at once. Nothing is painted by a resize to the same size any more: new data needs `u.redraw(false)` or `setScale`.
- **A held chart is drawn when what it shows changes**: `heldDataChanged(u, data, more)` (js/170) goes by the values as well as the times. `more` is what the chart paints besides its traces: `heldMore` (js/190) gives the marks, the strings' words and a normalised trace's span. A plugin that paints something else on a held chart adds it there, or asks for its own `u.redraw(false)`.
- **Live Analyse is on the shared time grid** with more than one signal. A time in `u.data[0]` may be a slot of the grid and not a reading's own: `gridReadingAt(t, v, x, analysis.u._grid)` gives the reading's time.
- **All rates at once**: `PATCH /api/signals/bulk {node_ids, rate_ms}` in place of one request a signal; UDP signals left out.

## 2026-12-23 — a file that does not open for a moment is not an empty one (server `app/access/auth.py`, `app/config.py`, `app/iocheck/project.py`, `app/routes/licbox.py`, `netshare.py`, `ioproject.py`, `project.py`, `app/signalset_file.py`; no shared `ui/` file, no layout change)

- **A 503 here means "ask again"**: nothing was written, and `detail` is the sentence to show. New at:
  - `PUT /api/licence/box/licences/{code}`: the licence the box holds for the device does not open, so it is not known which is newer. Keep the licence and send it again later; it is not a refusal (that stays the 409).
  - `POST /api/share/set`: who takes the set could not be written down, and the set is not in the answer.
  - `POST /api/ioproject/open` and `/delete`: the project's files do not open; nothing was opened or deleted.
  - opening a project (`why` is "held") and taking one off the list: this PC's list of projects does not open.
- **Signed in stays signed in.** When the server could not read its list of sign-ins, a token it does not know gets the usual 401 until the list opens, and is good again after that. Do not throw the token away at the first 401: ask once more after a few seconds, then ask for the password.
- **A signal set's answer is always valid JSON**: a number that is none (NaN, an infinity) is left out, in a list it is null.

## 2026-12-23 — a trial holds what happened, and less time on the event loop (server `app/config.py`, `app/main.py` SavedFirst, `app/state.py`, `app/links.py`, `app/recording/*`, `app/routes/connections.py`; no shared `ui/` file, no layout change)

- **An answer comes once its save is on the disk.** `save_config` asked by a request writes its files on one thread, in order, and the answer waits for them; when one fails, the answer is a 500 with the reason in `detail`, as before. In a phone's payload: under pydantic 1 the signal rows are copied the old way (`links._copy`), everything else is the same code. Code of the shell that reads `config.json`, `pc.json` or the project file itself after a save calls `config.saved()` first.
- **Refused while a trial starts**, not only while it records: the same 409s with the same words.
- **A page that falls behind has its socket closed** (code 1013) instead of being left without frames: connect again, as after any lost socket.
- **Text frames** carry every text that changed since the last one, each with its own time; two close together no longer lose one.

## 2026-12-23 — page-truth-1: A and B from every sample, freshness by the signal's own PLC (`ui/js/017, 030, 040, 070, 076, 120, 130, 170, 210, 220, 240, 247, 255, 260`, `app/recording/viewer.py`)

What the phone sees or must follow:

- **`GET /api/trials/<file>/stats`**: each signal's stats gain **`at_t0`** and **`at_t1`**, the value held at the earlier and the later end of the range, from every sample (null: none yet, or a gap). Use them for A, B, delta and rate: the drawn points are a thinned min/max copy and can be off by more than the noise. With one marker ask with `t0_ms = t1_ms`. An older server leaves them out: fall back to the drawn value. The page asks 80 ms after a marker rests and shows the drawn value until then.
- **Freshness** (`readingAge`, js/070) goes by the signal's own link (`plcHolds(sig)`, js/017), not `status.protocol` and `status.unsubscribed`, which are the first PLC's. `plcListed("missing" | "unsubscribed")` is the union over `status.links`. A phone that reads the two top-level fields has the same fault with a second PLC.
- **An overlaid trial's signal** is found by `node_id` first, then by a name only one signal has (`trialMate`, js/240). What is carried to the next trial (ticks, fixed ranges, shared axes) goes by `node_id` (`anCarry`, js/210), never by the trial's own signal number.
- **Lists**: "all shown" means the rows shown. The Trials filter hides by the class `hidden`, so test that and not `style.display`.
- **Badges**: `axisTagPlugin(sigs, colourOf)` (js/170) uses the colour function it is given.

Nothing new to lay out. The rest of the job is the desktop Engineering look (js/101, js/105).

## 2026-12-23 — calculated signals: windows worked out from their own readings, two limits, one new refusal (shared `ui/js/075-calc.js`, `tests/vectors/calc.json`; `app/calc.py`)

A phone that takes `ui/js/075-calc.js` as it is has nothing to do. A copy of its own of the evaluator must follow, and `tests/vectors/calc.json` has the cases:

- **average / rms** (`calcWindow`) **and derivative(x, seconds)** (`calcSlope`, blocks of the window's length + 1): no running sum that takes off what leaves - one huge reading spoiled every value after it. The steps are cut in blocks of the window's length; a window is the last block's sum from there to its end plus this block's so far. The same bits as the server's.
- **`calcParse` refuses** more than 50 brackets, functions, signs, nots or powers inside one another ("nested too deep (at most 50)", at the one that passes it), a tree more than 500 deep ("too many operations in a row (at most 500)"), and a function of time in a formula with no signal ("integral() needs a signal in the formula"). A saved formula of that kind loads and has no values.
- **Adding a set** (`POST /api/signalsets/load` mode "add", `/add`, `/store`): a calculated signal whose calc:N is a different one's in the target comes in under a new calc:N. `skipped` names the target's ids - read them, and the signals frame, never the set's own ids, for where a calculated signal went. One added without the calculated signal it reads may have an input with id "" and its name: a missing input, shown as one whose signal is gone.
- Over OPC UA `index.state` can be "partial" also when a folder could not be browsed, not only past 150,000 nodes; the search's `truncated` is true with it.

## 2026-12-23 — small defects of the page (shared `ui/js/020-api.js`, `090-doors.js`, `096-update.js`, `185-steps.js`, `248-export-choice.js`, `249-trial-picture.js`, `251-aireport-doc.js`, `289-ioproject.js`, `295-pnid.js`; no server change)

No new element, id or word. What a phone sees:

- **The socket closes** (`ws.onclose`, js/020): each entry of `status.links` goes to "disconnected" with `status.state`. Before, only the state did, so with two or more PLCs the page went on reading as connected. The next status frame brings the links back; the I/O check's PLC trees are read again then, as they always were with one PLC.
- **The sign-in door** (`showAuthDoor`, js/090) fills in the name, clears the message and takes the focus only when it opens or says something new - not at every refusal of the socket (6 s), which took the phone's keyboard away from the name.
- **Download and install** (`updInstall`, js/096) is enabled again once `BegiaShell.installFromUrl` has been called, so a dismissed install question can be asked again. Nothing to change in the shell.
- Cancel on the I/O project's two questions does nothing (js/289); a step's length is rounded before it is split into minutes (js/185).

---

## 2026-12-23 — safety and data-loss fixes (server `app/recording/layers.py` new, `app/routes/connections.py`, `ioproject.py`, `signals.py`, `app/push.py`; shared `ui/js/140-connections.js` cvSave, `295-pnid.js` pnSave; no layout change)

- **A saved connection's password** (`POST /api/connections`): from another device than the PC itself, a changed host, port or protocol with an empty password drops the saved one; the answer has a new `note` ("the PLC's address changed: type its password again") and the page's toast adds it. A phone copy that shows its own toast should add `note` too.
- **New refusals**, each with its sentence in `detail`: 409 for a trial's marks, calculated signals or AI conversations while their file does not open; 422 for a `ymin`/`ymax` (signal, chart) or a trigger value that is not a finite number; 400 for an I/O project handed over with an id BEGIA does not make.
- **The `notice` frame after a stop** also comes when the last samples could not be written, or the end of the trial or its seal: same frame, new words.
- **An I/O project's share** (`POST /api/ioproject/share`): `records` stays the body's last key. The proof before it is checked first, and a body over 512 KB before `records` is refused (413). A "give" carries at most 44 MB of records; the rest goes at the next share.
- **P&ID**: the review is sent at once when another drawing is opened or the panel closed.

## 2026-12-19 — Engineering-look design picks; two shared effects (`ui/js/070-signals.js` linkBanner, `app/main.py` first-run connection)

Almost all of this is the desktop Engineering look (js/101-105, css/115) and does not reach a phone. Two things do:

- **The link strip** (`linkBanner`, js/070): when nothing ever arrived (`lastAt` 0) it no longer says "The traces are what arrived before." - "No live data: not connected." A phone copy that pins the sentence must follow; the strip also gets a `.never` class (js/030) that only the Engineering look styles.
- **A new install holds no placeholder PLC.** `app/main.py` carried the endpoint every new install starts with (`FACTORY_ENDPOINT`, opc.tcp://192.168.0.1:4840, no login) into the connections list as a PLC named "192.168.0.1". It no longer does: the list is empty until a PLC is added. An endpoint the user typed, or one with a login, is carried as before. A phone that reads `connections` on a first run gets an empty list.

The context menu (`js/055-ctxmenu.js`) gains an item kind `{ label, sub: [items], search }` (a list beside its row); only the Engineering look's menus use it, every other menu is flat as before.

---

## 2026-12-19 — shorter words on every screen but the Engineering look's (shared `ui/index.html`, `ui/js/*` strings; no server change)

About 60 hints, notes, questions and tooltips are shorter (docs/STANDARD-TEXTS.md "Changed 2026-12-19, texts brief" has each Before - After). Nothing of structure changed: the same elements, ids and controls; some notes now carry the detail as a `title`. A phone copy that pins any of these sentences (the licence door, the phone card's laptop messages, the Options notes) takes the new words.

## 2026-12-19 — a phone's Live: two charts at most, one-line readouts, the left panel's chart tap (shared `ui/js/170-plugins.js` PHONE_PANES / phonePerPage, `070-signals.js` sigTile, `180-panes.js` pane-name, css `120-phone.css` end; no server change)

`PHONE_PANES` is `["2", "1"]` (`phonePanesOf` reads an older "fit"/3/4 as "2"); `phonePageCount(items, budget, overhead, most)` takes the most charts (2 on a phone; lane strips are not charts). A chart's name input on a phone is read-only and visible (`.pane-name.named`); a tap on a tile's name/number in the phone's left panel calls `setDrawer(false)` and `chartFindGo(pane)`. The phone's left panel (`070-signals.js` sigTile, `phoneTilesStart`, `chartHintBind` / `chartHintShow`) lists charts as folded rows (a chart is folded the first time a phone sees it; kept after), a long press shows `#chart-hint` and the lift removes it; `#live-ab-time` in the A/B bar carries the window's clock on a phone (`#time-ruler` is hidden there). The phone's own app copy: take `120-phone.css`'s last blocks whole.

---

## 2026-12-19 — a seconds box has a unit, s or min: History, Stop after, or after (shared `ui/index.html`, `ui/js/060-setup.js`, `230-trial.js`, css `040-sidebar.css`; no server change)

The owner's bug 11 ("allow me to input stop time in minutes or seconds"). The trigger card's three seconds boxes - History (`#trig-pre`), Stop after (`#trig-duration`) and "or after" (`#trig-maxdur`) - and the command bar's History (`#pretrigger`) have a small `s | min` select beside the number (`<box>-unit`). The number is in the unit shown; **everything stored, sent and read back is still seconds** (`pretrigger_s`, `duration_s` in the trigger's config and `POST /api/trial/start`) - the server and the trial files are unchanged. A value of whole minutes is shown as minutes when the card is filled again (120 s -> `2 min`), 90 s stays `90 s`. The sentence under the card follows (`keeping 5 s of history ... for 2 min`), through `lengthText` (js/015). The unit is locked with its box while a trial records. **On the phone:** the trigger card (Setup / Record) has the same selects, in the card's own style; the phone's trial bar hides the History box and still sends its default in seconds, as before. A phone app that draws its own trigger form sends seconds as it always did - nothing to change.

## 2026-12-18 — Live has one time axis (shared `ui/js/180-panes.js` buildRuler / buildTimeCaption / paintTimeCaption / syncRuler, css `140-late.css` end; no server change)

In Live the strip under the charts (`#time-ruler`, a second uPlot) is gone: `buildRuler(true)` in Live now makes a text line (`.time-caption` > `.tc-time`) written from the last chart's own x scale; `syncRuler(min, max)` ignores the ends it is handed there. Analyse and trials build the ruler as before (hidden). A phone copy that reads `time-ruler` for Live: the same line, nothing else to do.

## 2026-12-18 — the corner under Trials: one control height, one-line hints, Load/Save that wait (shared `ui/index.html` (CSV/Grid rows + Config profiles card), `ui/js/070-signals.js` paintProfileButtons, css `140-late.css` end; no server change)

The rows and the profiles card carry `side-fine`; `#btn-profile-load` starts disabled until `#profile-sel` has a value, `#btn-profile-save` until `#profile-name` has text (`paintProfileButtons`, called by `refreshProfiles`). The "everything" chip and the bottom paragraph are gone (their words are tooltips). A phone hides these cards unless Advanced is on, as before - nothing to do unless it copies the markup.

---

## 2026-12-18 — a folder's tick in a trial's Analyse list is one click (shared `ui/js/220-analysis-chart.js`; no server change)

`palSetBranch` (the tick of a folder, a chart, an array's parent in the Analyse list) now takes a `back` callback, and `palBranchTick` / `palTickClick` / `palStale` keep a click made while the page was busy from undoing the one before. The question past 100 signals changed words (Put all N signals of 'X' on the chart? Drawing many signals can be slow.). Nothing to do on the phone unless it copies `220` - then take the whole file; the tick handlers must stay `palBranchTick(...)` / `palTickClick(tick)`.

---

## 2026-12-17 — a signal set names how its PLCs are reached, and a project asks about the PLCs it does not have (shared `ui/js/070-signals.js`, `105-engineering.js` engSetAdd; server `app/setplcs.py` new, `app/signalset_file.py`, `app/signalset_parts.py`, `app/routes/signals.py`, `app/routes/bodies.py`)

The set file's `links[i]` (format 2) carries `conn`: {protocol, host, port, rack, slot}; a set of one PLC (format 1) carries `connection` {..., name}; never a login or a password; an older reader ignores both. `POST /api/signalsets/load` and `/add` take `plcs` {"<place of the PLC in the set>": "add" | "skip" | "use:<a PLC of this project>"} and answer 409 `{need_plcs: true, ask: [{i, name, address, signals, can_add}], mine: [{name, address, on_screen}], matched: [...]}` while a PLC of the set is known to none of the project's; their answers carry `plcs` (what became of each PLC, in words) and `kept` (rows kept with a connection that is not on screen) and, for a Replace that put nothing on the charts, `unchanged: true`. `POST /api/signalsets/import` answers `plcs` [{name, signals, here}]. A phone that loads or adds a set sends the same calls: it needs the question (`setPlcsCall`, `askSetPlcs`) and the box (`setPlcsReport`) of js/070, which it has with the shared files; no phone-only change.

## 2026-12-18 — a chart row has its own symbol, and its number is small beside it (shared `ui/js/026-chartrow.js` new, `220-analysis-chart.js`, `070-signals.js`, `120-sigtable.js`, `253-chartfind.js`; css `140-late.css` (end); no server change)

`chartRowMark(n)` makes `<span class="ch-mark"><span class="ch-sym"></span><span class="ch-no">n</span></span>`; `chartRowFill(el, n, name)` the mark then `<span class="ch-nm">`; `chartRowSplit("#11 Name")` -> {num, name}. A trial's Analyse list (a chart branch), Live's chart tile head (the mark before the name; an unnamed chart's placeholder is "Chart"), the Signals page's chart rows and the find-a-chart rows use it. A phone app that draws its own lists: the symbol is a mask in the row's ink (a framed trace of 16 x 16: a rectangle x1.5 y2.5 13 x 11 and the line 3.8,10.8 6.4,7.2 8.8,9.4 12.4,5, stroke 1.4), the number 0.8 of the text size, muted, tight beside it, then the name.

---

## 2026-12-17 — a BEGIA with no licence takes one from the Licence Manager on the network (shared `ui/index.html` lic-net + licdev-net, `ui/js/090-doors.js`, `095-licence.js`; server `app/gates.py`, `app/routes/access.py`, `app/config.py` licence.network)

A PC (not shared, with or without a licence) answers the Licence Manager's `GET` and `POST /api/licence` and nothing else of itself; a stranger gets a shorter `GET` answer (no `holder`, `name`, `id`, `clock_note`, `grace_days`, `start_allowed`) and ten refused licences from one address wait a minute (`429`). The phone is not reached this way - its service listens on the phone only - so nothing changes for the app: its licence screen shows the new line for a PC only (`lic-net` is hidden unless the device is a PC; `licdev-net` is `ov-desktop`), `licenceInfo.network` is a new key of the licence brief, and the licence brief's `holder`/`name`/`id` keys still come to the phone's own page in full. A phone app draws its own licence screen and needs nothing.

---

## 2026-12-17 — find a chart, and a tighter phone (shared `ui/js/253-chartfind.js` new, `180-panes.js`, `170-plugins.js`; css `140-late.css` (end), `120-phone.css`; no server change)

On a phone or a tablet in Live and in a trial's Panes (from four charts on) `#chart-find` (a fixed button in the chart column's bottom corner) opens `#chart-find-sheet`: a box and the charts that match (`chartFindRows`: name, "#n", the names of the signals in it, js/025 words). A pick scrolls to the chart, unfolds it, and adds `.find-flash` for 1.6 s. The phone draws a window of `chartMaxPanes()` charts from `panesFrom` (was always from the first): a pick of an undrawn chart sets it; `.charts-above` / `.charts-more` carry the buttons that move it. `chartFindLive` (js/180) holds every chart the page may draw. Tighter, phone layout only: `.live-ab-hint` and `.pane-head .pane-count` are not shown, a header shows two readouts and `.ph-restbtn` (+N) (`phoneCapReadouts`), the chart header's buttons and the A/B buttons are `--ph-tap-s` (40 px; the blanket 44 px rule leaves them out), `PHONE_MIN_PLOT` 106 -> 80 and `PHONE_PLOT_FLOOR` 140 -> 96 (two charts to a 375 x 812 screen). tools/phone_check.py knows the 40 px of those controls, a plot of 78 px, and has two new states, find-chart and find-chart-typed. A phone app draws its own: take the search rule (all words, any order, over name, "#n" and signal names) and the window-of-twelve behaviour.

---

## 2026-12-16 — Start and Stop answer at once and say what they are doing (shared `ui/js/010-core.js`, `015-timefmt.js`, `020-api.js`, `230-trial.js`, `260-trials.js`, css `050-trials.css`; server `app/recording/store.py`, `app/routes/recording.py`, `app/push.py`, `app/state.py`, `app/routes/ws.py`, `app/routes/trials.py`)

The `recording` frame (and the `init` frame's `recording_progress`) carries `progress`: `{kind: "start"|"stop", phase, pct, elapsed_s, pre_s}` or null - start phases `preparing`, `writing` (pct), `finishing`; stop phases `ending`, `measuring`, `folding`, `sealing` (pct). While a Start runs there is no `active` trial yet: the frame has `active: null` and `progress.kind == "start"`; the page keeps `recProgress` (js/010) and paints the words (`recProgressWords`, js/015; `paintRecProgress`, js/230): the Start button reads "Starting…" and is off, the trial bar's pill says "Starting… (42 %)" and its file line "Starting… writing the last 5 min (42 %)". Stop: "Stopping…" and "sealing the trial (60 %)". `POST /api/trial/start` now answers when the trial is running (the history is written in a worker thread) and a second Start meanwhile answers 409 "a trial is already starting". A new `after_stop` frame ({file, step: "export"|"backup", state: "running"|"done"|"failed"|"waiting", why}) and `after` on `GET /api/trials` rows put "Exporting CSV…" / "Copying to the backup…" / "CSV export failed" on the trial's row (`trialLateWords`, js/260). The phone needs nothing but the new files: the pill and the file line of its trial bar are the ones above, and its row shows the late-step words after the seal.

---

## 2026-12-16 — the A/B figures count the value held at A (shared `ui/js/220-analysis-chart.js`, `180-panes.js`; server `app/recording/samples.py`, `blocks.py`, `calc_trial.py`, `app/assistant/analysis.py`)

The lowest and highest between A and B take in the value the signal holds at A (the reading before A, stamped with A's time); with no reading between A and B they are that held value, not a dash; Live's mean is by time (as a trial's was). The phone's A/B table (the same builder) shows the new figures; `GET /api/trials/<f>/stats` now returns `min`/`max`/`avg` for a window with no reading in it (before: `null`, `t_min_ms`/`t_max_ms` null). A trial chart's time ticks carry the decimals of the zoom (28.041s).

---

## 2026-12-16 — four small things in a trial's view (shared `ui/js/015-timefmt.js` countNoun, `170-plugins.js`, `240-viewer.js`; no server change)

Counts say "1 event" / "1 signal" (`countNoun(n, one, many)`, js/015); a time axis leaves out a label that would touch the one before it (`timesInPlotLabels`); a trial that lands clears `yEase` and `yZoom` (`openTrial`), so a trial opened over another one draws its own Y range at once; the marks' words are in rows 16 px apart on a plate of the chart's background (`eventNames`). The phone's trial view has all four.

---

## 2026-12-16 — a white Picture in every look, "Changed since sealed", report names (shared js/249, 250, 251; no server change)

`xpCompose` (the Picture) prints white with `#1b2630` ink in every look unless the theme is kept; a trial whose `seal_ok` is false gets "Changed since sealed - this file is not as it was recorded" as the second header line. The report's (and the AI report's) file name for a file opened from outside is the trial's name (`trialFileStem`, js/250), not its `~<token>.db`.

---

## 2026-12-16 — A and B and their table under a trial's Panes (shared `ui/js/255-panes-ab.js`, `220-analysis-chart.js`, `240-viewer.js`; no server change)

A trial's Panes have A and B (click = A, shift+click = B, or the bar's A / B then a tap on a chart; a finger drags a marker line) and, once marked, Live's A/B table under the charts (`#panes-ab`, `abTableHtml`; the figures from the existing `GET /api/trials/<file>/stats`). The phone and the tablet get the bar. The signal list beside Panes (js/254) is off there by default; the plots are as wide as the room it leaves (`chartsInset`, js/080).
---

## 2026-12-14 — the signal list beside a trial's Panes (shared `ui/js/254-panes-list.js`, `240-viewer.js`, css/060; no server change)

Panes can show a signal list (`.panes-list`, the View group's `#vb-list` button) - the trial's charts as groups, a tick per signal (hidden signals kept in `localStorage` `trial_hidden:<file>`, keys `i:<id>`), "n of N shown", All / Analog / Digital, a filter, Shown only. It is on by default only where `data-device` is `desktop`; a phone and a tablet get it off until the button is pressed. A signal's menu in a chart's header has Hide in chart / Show in chart.

## 2026-12-15 — the welcome door can try a PLC again (shared `ui/js/090-doors.js`, `091-welcome.js`; no server change)

Step 2 of the door ("Connect to the PLCs"): a ticked PLC that does not answer keeps Connect on and has its own **Try again** (`welcomeDialPlan(rows, sim, only)`, `welcomeDialHow`: connect / join / reconnect over `/api/connections/*`, all existing routes). The line under the rows no longer says "Nothing is ticked" when PLCs are ticked; a PLC that comes up by itself turns connected on its row and the door closes when every ticked PLC is on air. The phone's and the tablet's door is the same page.
---

## 2026-12-13 — the I/O check on a chosen PLC (several PLCs; server and page: `app/routes/iocheck.py`, `ioinputs.py`, `pnid.py`, `common.py`, `app/state.py`, `app/links.py`, `ui/js/282-288`)

The Check and Inputs tabs show a PLC chooser (`#ioc-plc`, `#ioi-plc`) only when two or more PLCs are on air. New: `POST /api/iocheck/link {conn}` (the PLC the tabs are on; 409 while a check runs), and the inputs/areas/search/precheck/start payloads carry `link` and `connection` (the PLC's name); a route that takes a PLC away while a check runs on it answers 409 in words. With one PLC the payloads and the screen are as before. A phone with its own Check tab: the same chooser, hidden with one PLC, and the PLC's name on the Inputs tab.
---

## 2026-12-13 — the fast read makes fewer passes (server only: `app/recording/trial_read.py`)

No route, field or page change. A signal whose min or max is a minus zero now says 0.0 in `stats`, as it always did on the plain path.
---

## 2026-12-13 — a quicker read of signals in tiny blocks, and tools/trial_shape.py (server and tool only)

No route, field or page change. `trial_read.decode` fetches a signal's blocks at once and decodes them by columns; the payload is the same to the last bit.
---

## 2026-12-13 — the fast read covers on-change signals (server only: `app/recording/trial_read.py`, `app/recording/viewer.py`)

No route, field or page change: the same payload, to the last bit, made sooner for a trial whose signals have bad readings, readings with no number, two readings in a millisecond or short blocks.
---

## 2026-12-13 — the opening's count is honest (server only: `app/recording/viewer.py`, `app/recording/trial_read.py`)

`GET /api/trial-progress/<key>` counts a signal as read when its figures and series are made, not when the quick read gave up on it (the plain read of those signals follows and now counts too). No route, field or page change; a phone's opening box just moves as it should.
---

## 2026-12-12 — Copy to… in an open trial's bar (shared `ui/index.html` #vb-copy, `ui/js/262-backup.js`; no server change)

The Output group of an open trial's bar has a Copy to… button (`#vb-copy`, beside Report… and Export…): the trials list's own copy (`copyTrialsTo`, `POST /api/trials/backup`) for the open trial - its sealed `.db` with its seal, label and exports, to the backup folder or another. It is hidden unless the backup is supported (`GET /api/backup` says `supported`: a PC, not a phone), so a phone's card does not show it.



---

## 2026-12-12 — the OPC UA library is loaded when first needed (server only: `app/lazyimport.py`, `app/drivers/opcua.py`, `app/sim/plant.py`)

No page or API change. The server's process is 16-20 MB smaller until an OPC UA connection or the simulator starts; the first of those takes ~0.25 s longer, once. Nothing on a phone reads it.
---

## 2026-12-12 — the Numbers button of an open trial is gone (shared `ui/index.html` #viewer-bar, `ui/js/243-trial-head.js`, `240-viewer.js`, css 060; no server change)

The trial's bar has no Numbers button (#vb-numbers) and a pane's header has no table of its signals' min, max and average under it. Nothing else of the trial view changes: a chip's figures are still its hover / tap, the A/B table and the report are as they were. A phone with its own copy of the bar: take the button and the table out. The `trial_numbers` setting an earlier build kept in the browser is removed at load and read by nothing.
---

## 2026-12-12 — a trial chart's own Picture and CSV (shared `ui/js/252-chart-tools.js`, `220-analysis-chart.js` toolbar; no server change)

The Combined chart toolbar (a trial's and Live's Analyse) has a Line menu - Each signal's own / Linear / Stepped / Smooth - that sets Options' Line (`#draw-sel`, localStorage `draw_mode`); a trial's chart also has Picture (Save / Copy) and CSV (of this view, between A and B) beside Reset zoom. CSV is `POST /api/export/trial` as Export… sends it: `ids` (the node ids of the signals drawn - omitted when all), `t0_ms`/`t1_ms` (the time shown, or A to B), `format` "csv", `grid_ms`, `sep`, `decimal`; the job's `done` is the rows written. A phone with its own chart toolbar: the same two entries.

---

## 2026-12-12 — Line / Steps on a trial signal in Combined redraws only Combined (shared `ui/js/240-viewer.js`, `220-analysis-chart.js`, `241-trial-marks.js`; no server change)

A signal's Line / Steps choice from the Analyse list's menu of an open trial no longer draws the Panes' column over the Combined chart (`redrawTrialInPlace` takes the view that is shown). A toast says when Options' Line (Linear / Stepped / Smooth for every trace) overrides the choice. The notes a trial writes as it starts ("N signals at these rates ask for …", "started with N MB free …") are no longer drawn as lines with words on a trial's charts (they stay in the file and the Marks list). A phone with its own copy of the trial view: the same two changes.

---

## 2026-12-12 — opening a trial: one bar over every step (shared `ui/js/245-trialopen.js`, `240-viewer.js`; server `app/recording/viewer.py`, `app/routes/trials.py` - the progress route says sealing / preparing)

The opening box's bar counts every step - Reading the trial file, Checking the seal, Preparing the answer, Receiving the trial, Unpacking the answer, Drawing the charts - and is never at 100 % before the charts show. The trial-progress route (`GET /api/trial-progress/<key>`) answers one more `stage` (`reading` | `sealing` | `preparing`) with the signals read; a client that does not know it ignores it. A phone with its own opening box: the same steps, the same words; the learned speeds are kept in `localStorage` `topen_rates`.
---

## 2026-12-12 — the open trial cleaned; a new trial keeps Per unit's shared axes (shared `ui/index.html` #viewer-bar, `ui/js/244-trial-bar.js`, `ui/js/220-analysis-chart.js`, `221-pal-hierarchy.js`, `170-plugins.js`, css 050/080; server `app/config.py` trial_axis_links)

THE PHONE: the trial's card is as it was (one line, the chevron); the bar's markup is new - the name and its facts in `.vb-lead`, the actions in `.vb-group`s (View, AI, Output) and a Details popover for the sha256 - and every id is kept (#vb-marks, #vb-calc, #vb-numbers, #vb-ai, #vb-ai-report, #vb-report, #vb-export, #vb-close, #vb-overlay, #vb-sub). A phone with its own copy of the bar: the groups wrap inside the card. THE SERVER: `app/config.py trial_axis_links` - what the recorder writes into a NEW trial's `axis_links` - now also holds the shares a chart's Y axes mode makes (Per unit, and Selected, which draws as Per unit while nothing is picked: one axis for each unit and one for all with none, except a signal with no unit whose chart's `axis_groups[id].own` is set); the payload's `axis_links` is as before (pairs of signal ids), only more often there. A trial recorded before is read exactly as it was.
---

## 2026-12-12 — signals with no unit: one axis, or an axis each (shared `ui/js/070-signals.js`, `055-ctxmenu.js`; server `app/routes/bodies.py` AxisGroupBody, `app/signalset_file.py`)

`PUT /api/pane` `axis_groups[<a signal's node id>]` may hold `{ "own": true }`: a signal with no unit given an axis of its own in the chart's Per unit mode (Per unit draws every signal with no unit on one "no unit" axis, as it did; nothing said = that). Kept only while true, beside `off` for a signal alone; carried by signal sets (`charts[...].axis_groups`). An older build ignores the key and draws the one axis. The phone's chart menu and signal menu get the lines through the shared files (Own axis, Share the no-unit axis, No-unit signals: one axis / an axis each) - nothing to do unless the phone has its own copy of the axis rules (`axisLeaders` in `070-signals.js`: a no-unit signal whose id has `own` in its chart's `axis_groups` leads itself in Per unit).
---

## 2026-12-12 — a calculated signal can be a trigger signal (server: `app/recording/trigger.py`, `calc_rec.py`, `app/routes/recording.py`; no new field, no new endpoint)

The trigger's rows (`signal` / `more[].signal`, the stop's `stop_signal` / `stop_more[].signal`) may hold a calculated signal's node id (`calc:N`) - the Trigger card's signal box listed them already, and a rule on one never fired; now the server works it out from the rings (whether or not its `record` tick is on) and judges it as any signal: a gap (no reading, a bad one, a window not full) is `null` in the trigger frame's `now` / `now_stop` and fires nothing. `PUT /api/trigger` and `POST /api/trigger/arm` answer 422 with `the trigger signal reads X, which is not read (not recorded, not seen) - it can never fire: record or show it, or choose another` for a calculated signal over inputs that are neither recorded nor seen (the phone shows the 422 text as it shows any). The trial it starts has a longer pre-trigger than set by the calculated signal's age (about 0.3 s): `pretrigger_s` in its meta is what it was asked, `pretrigger_actual_s` what it got. Nothing to do on the phone unless its own trigger form hides `calc:` ids - then show them.


## 2026-12-12 — Analyse's A/B table of a trial asks for every signal's figures (shared `ui/js/220-analysis-chart.js`, `210-analysis.js`; server `app/recording/blocks.py` range_stats)

`GET /api/trials/<f>/stats?t0_ms&t1_ms&ids=` is unchanged and now answered about twice as fast (same numbers to the last bit); the page asks it for the signals of the table that have no figures yet - a signal ticked after the markers were placed used to keep a dash for lowest / highest / mean - and says "…" while they are on their way. A phone with its own A/B table: ask for the signals shown that you have no figures for, merge the answers, drop an answer for a pair the markers have left.
---


## 2026-12-12 — a quiet nudge to put a unit on a signal (shared `ui/js/261-unitnudge.js`, `ui/css/140-late.css`; small edits in `ui/js/040-picker.js`, `120-sigtable.js`, `130-tree.js`, `105-engineering.js`, `ui/index.html`; no server change)

The signal's `unit` is optional and stays so; nothing is written until the user picks or types. A signal with no unit (an analog one - not a digital, a string, a BYTE/WORD kind, an INT named step/state/status/mode/count..., nor a calculated one, whose unit is in its formula editor) says "+ unit" in its Unit box and opens a small pick list on entering it (a suggestion from the name - Level_pct, Pressure_bar, Temp_C -, the units the project uses, common ones); `PATCH /api/signals` (`/bulk` for several picked) as ever. After an add the message counts the new signals that have none and offers "Set units…" (one list, a suggestion beside each). `NO UNIT n` filters the table (kind `nounit`). "Needs no unit" is kept in the browser's localStorage (`unit_none`), not in the project. The phone and tablet use the same table and chips (touch-sized); the phone repo needs nothing but to keep the script (`261-unitnudge.js`) loaded.

## 2026-12-11 — an opened trial's Export… dialog and a picture of what is shown (shared `ui/js/248-export-choice.js`, `ui/js/249-trial-picture.js`, `ui/css/146-export-choice.css`; server `app/recording/export_csv.py` Choice, `export_dat.py`, `app/routes/exports.py`)

`POST /api/export/trial` (the job the phone's export popup already uses) takes `format` ("csv" | "dat"), `ids` (the signals' node_ids; omitted = all), `t0_ms` / `t1_ms` (the trial's own epoch ms; omitted = the whole trial): the file is the whole export's rows and columns for that choice, named `_part`. `GET /api/trials/<f>/export.csv|dat` take `ids` (comma-separated), `t0_ms`, `t1_ms` too. New: `POST /api/export/picture {file, png}` keeps a PNG beside the exports and answers `{name, url}`; `GET /api/export/picture/<name>` serves it. A phone's trial bar gets Export… with the picker; it needs js/248, 249, css/146 and js/263 current.

## 2026-12-12 — less memory in the server (server only: `app/hub.py`, `app/routes/ws.py`, `app/routes/trials.py`; nothing on the wire changes)

The rings the init frame's backfill and the live stream are made from hold 9 bytes a sample instead of 17 with every value and stamp as before; a page's init frame is not kept while it stays connected; `GET /api/trials/<f>/data` answers with the same bytes made without a second copy. No page or phone change (docs/RAM-SERVER.md).

## 2026-12-12 — a long trial's open is read faster by the server (server only: `app/recording/trial_read.py`, `viewer.py`; the payload of `GET /api/trials/<f>/data` is equal to the last bit)

Nothing on the wire or in the pages changes. A phone opening a long trial waits for the server's read, which is about four times shorter (docs/TRIAL-OPEN-SPEED.md).

## 2026-12-11 — Analyse's signal menu offers Between samples (shared `ui/js/220-analysis-chart.js`, `ui/js/240-viewer.js`; no server change)

A trace's right-click (or a hold) in Analyse now has Between samples: Line | Steps after Line, Live's own row. For a Live signal it patches the signal's `between` (as Live's menu does); for a trial's signal it is kept in this browser's `trial_between:<file>` (or the signal's own `between` while it is in the list). Analyse already drew through the shared `pathOf`/`drawHowOf`; a phone's page needs 220 and 240 current.

## 2026-12-11 — calculated signals recorded as channels of a trial (new `app/calcstream.py`, `app/recording/calc_rec.py`; `store.py`, `viewer.py`, `calc_trial.py`; the Rec tick in `ui/js/120-sigtable.js`, `070-signals.js`)

A calculated signal has a Rec tick of its own: `record` on its signal row (`PATCH /api/signals {node_id, record}`, calculated signals only; locked while a trial records like `active`; in the signals payload). A trial that records one stores it as an ordinary row of its `signals` table (node_id `calc:N`, rate_ms its step, pane/grp as its chart) with its samples (a gap = good 0 / no value), and a new table `calcs(signal_id, formula, inputs JSON, step_ms, between_readings, warm_ms)` created only then. WHAT AN OLDER READER SEES: one more signal and its samples - nothing breaks; it lacks the formula. THE TRIAL PAYLOAD (`GET /api/trials/<file>`): such a signal is in `signals` like any recorded one, plus `calc_recorded: {formula (the editor's text), step_ms, between, warm_ms}`; the project's calculated signal of the same node id is NOT worked out again for that trial (no `src: "calc"` twin). A phone that draws every signal of the list needs nothing; to mark it ƒx, read `calc_recorded`. Calculated signals of trials recorded before are still worked out at view time, as ever.

## 2026-12-12 — the page builds the Signals page's table and the Live list only while they are shown (shared `ui/js/130-tree.js` renderSigTable, `070-signals.js` renderSignalList, `140-connections.js` setModule)

No wire change. `renderSigTable()` while the Signals page is hidden only marks it stale (`sigTableStale`); `setModule("signals")` draws it. `renderSignalList()` while `#signal-list` has no box (the Engineering look) marks `sigListStale`; a ResizeObserver draws it when it appears (a phone's drawer, the layout switched). If the phone's page reads those rows while hidden, it finds them empty until shown.

## 2026-12-12 — easier first minutes: words changed in shared pages (`ui/index.html`, `ui/js/040-picker.js`, `030-status.js`, `070-signals.js`, `180-panes.js`, `175-timelink.js`, `055-ctxmenu.js`; new `ui/js/269-firstcard.js`)

No wire change. Words, so a phone or tablet reads them the same: a chart's default name is "Chart N" (was "Pane N"; a name the user typed is theirs and stays); the add-signals dialog's line, the signal list read ("245 signals found") and the search box are in plain words; the phone's "charts on the screen". New: a small first-steps card (guide offered once per PC - `localStorage.guide_offered` - and the first project's name as a row, not a dialog). If the phone has its own texts for these, use the same words (docs/STANDARD-TEXTS.md, "Changed (2026-12-12, easier first minutes)").

## 2026-12-11 — the AI's one-at-a-time guard lets go (server `app/assistant/conversation.py`, `app/routes/assistant.py`; `ui/js/114-assistant.js`)

`POST /api/assistant/cancel` now answers `{cancelled, was}` - `was` what was being written ("An answer", "A Live comment", "A Live question", "" when nothing held the guard) - ends a request from ANY page, lets go of a guard a finished request left behind, and returns once the request has ended. The 409 `busy_here` words name what is written. An answer that never finishes ends after 20 minutes with `kind: "timeout"`. The page's refusal draws **Stop it and ask again** (calls cancel, then asks); a phone's page needs js/114 current.

## 2026-12-11 — a shared axis speaks for the members drawn on it (shared `ui/js/170-plugins.js` traceDrawn / axisDrawnLead, `180-panes.js`, `220-analysis-chart.js`)

Nothing server side. A Y axis' colour is now a function read at every draw (uPlot's `stroke(u, i)`): the first member of its scale that is drawn - not hidden and, while the chart holds traces (`u._held`), one of the held ones - else the first shown, else the leader. The value tags skip a trace that is not drawn, and `axisNamePlugin`'s names callback takes the chart as a second argument (`namesOf(key, u)`) so it can name the drawn members only. A phone's page needs the three files current.

## 2026-12-11 — the REC chip says the history the recording got (shared `ui/js/015-timefmt.js` recPreText, `230-trial.js`; the Engineering look's `105-engineering.js`)

While a trial records, the chip and the trial bar (the phone's `tb-elapsed` too) read "Recording 01:33 (00:30 history)": the clock counts from the trigger as before; the parenthesis is the history the recording really got, from `pretrigger_actual_s` in the active trial the server sends (the `recording` of the `init`/status frames and of `POST /api/trial/start`; seconds as a number). Do: if the phone draws its own REC chip, show it the same way - nothing in parenthesis when the field is missing, 0 or under half a second; whole seconds, mm:ss.

## 2026-12-11 — the /ws init frame is made off the main loop (server only: `app/hub.py` page_backfill, `app/routes/ws.py` _backfill_bulk / _backfill_join)

Nothing on the wire changes: the `init` frame carries the same keys and the same `backfill` points (the value in force first, then the thinned history), made from the signals' buffers in a worker thread; the live frames that follow start exactly after it (the samples that came in while it was made are in it). What a phone may notice: the socket is accepted, and then the init frame takes a little longer to start (the work now happens before the page joins the live stream, not while it holds the loop), up to a few hundred ms for 300 signals - a page must not time out on an init frame that is slower than the accept. A joining phone no longer stalls BEGIA's PLC reads.

## 2026-12-11 — a trial's length in minutes and hours (shared `ui/js/015-timefmt.js` lengthText, used by `260-trials.js`, `240-viewer.js`, `250-report.js`)

Nothing server side (`duration_s` is still seconds in the trial list's JSON). The page's one new function `lengthText(seconds)` is in `015-timefmt.js`, which every page already loads: "35.5 s" under a minute, "14 min 9 s" from a minute, "3 h 48 min 57 s" from an hour, "—" for none. The phone's trial card, its list rows and the report take it from there; nothing is needed beyond the three files being the current ones.


## 2026-12-11 — the words of a mark on its red line (shared `ui/js/170-plugins.js` eventPlugin, `ui/css/140-late.css`)

Nothing server side. `eventPlugin(getMarks, opts)` now adds a box (`.u-tt.u-tt-mark`) in the plot with each mark's moment and full words: a mouse within 6 px of a line (`markHits`, `markTipHtml`), a finger TAP within 14 px (pointerdown/up, no armed A/B marker, shown at the foot of the plot for 5 s); Live's marks carry their words as `liveMarks.words`, a trial's strings' strip and Analyse pass `{ words, time }`. The phone's page needs the two files current; the rules for `.u-tt-mark` are at the end of `css/140-late.css`.

## 2026-12-11 — a question in Live commentary, answered with rates BEGIA works out (new `app/assistant/rates.py`, `POST /api/assistant/commentary/ask`; `ui/js/116-commentary.js`, `ui/css/140-late.css`)

New route, behind the beta's gate and the PC's like the rest of Live commentary: `POST /api/assistant/commentary/ask` `{id, ids, title, question}` -> NDJSON lines: `{"rates": [...], "t0_ms", "t1_ms"}` first (per analog signal: key, name, unit, now, age_s, windows [{seconds 10|30|60|300, readings, change, per_s, per_min, why}]), then `{"text"}`..., then `{"done", "usage", "session": {used, budget, comments, left, asks}, "keys", "names"}` or `{"error"}`; 409 `{kind: "budget"|"busy_here"}` / `{again}` before any request. The preview carries `per_question`. A page's script list needs nothing new (js/116 and css/140 are the same files); the panel's question box, the figures table and the curve button are in them (`aiComAskBox`, `aiComAsk`, `aiAskTable`, `aiComCurve`), the box shown on a tablet and a phone with finger-sized controls.

## 2026-12-11 — A/B markers and their table in Live, a Live button and the time axis in Analyse (new shared `ui/js/186-live-ab.js` after `185-steps.js`; `ui/js/220-analysis-chart.js`, `170-plugins.js`, `180-panes.js`, `ui/css/140-late.css`, `ui/index.html`)

Nothing server side. The payload's script list must carry `js/186-live-ab.js` right after `185-steps.js`; the page needs the `#live-ab` section (bar and `#live-ab-table`) between `#time-ruler` and `#scrub`, and the rules at the end of `css/140-late.css`. Live has one A/B pair for all its charts (click = A, shift+click = B, or press A / B then tap; a finger drags a marker through `installTouchGestures` opts `markerAt` / `markerMove` / `onTap` that `liveABTouchOpts()` passes to `wheelZoomPlugin` in js/180); marking pauses the follow (`setPanesLive(charts, false)`). The table is `abTableHtml(o)` (js/220), now ONE builder for Analyse's table and Live's. Analyse with Live data: a Live button in its bar (`analysis.liveBtn`, presses `#btn-live`) and `liveTimeAxis` (js/170) in place of the pinned strip (`showRuler(false)`). On the phone the A/B bar is always there, the table once marked, and Analyse's Live button shows only while held (css/120 `.pane-live.on` rule).

## 2026-12-11 — the Signals panel in Analyse: "Collapse all" / "Expand all" in words (shared `ui/js/220-analysis-chart.js` palFoldPaint and the head's title, `ui/css/118-signals.css`)

Nothing server side. The panel's head title is now "Signals" (the sentence is its tooltip) and the fold button holds `<span class="tf-words">` beside the icon; `css/118-signals.css` shows the words only under `:root[data-device="desktop"]`, so the phone's page keeps the icon alone - it needs the new rules at the end of that sheet's `.an-pal-head button.treefold` block and nothing else.

## 2026-12-11 — a formula's [Name] on Save: shown name, else stored name (server only: `app/signalnames.py` name_lookup, `app/routes/calc.py`, `app/recording/trial_calc.py`)

Nothing client side. POST /api/calc and a trial's formula routes now resolve each `[Name]` as the page's check does: the name a signal is shown by (the PLC variable name, without the picker's Static / Input sections), else its stored name. Before, only the stored name matched, so a name the page accepted could be refused with 422 "no signal is called [...]". A phone's editor needs no change.

## 2026-12-10 — several trigger sets: the screens of the Start trigger card (new `ui/js/061-trigsets.js` after `060-setup.js`, `ui/css/149-trigsets.css` (also in `ui/boot.html`), hooks in `060-setup.js`, `020-api.js`, `index.html`)

Nothing server side (part A's routes and frame are what this uses). The payload's script list must carry `js/061-trigsets.js` right after `060-setup.js`, and the stylesheet `css/149-trigsets.css`. The card now edits ONE set (`trigSelId`, kept in `localStorage` as `trig_set_sel`): the init frame's `trigger_sets` fills it (`trigSetsInit`), every trigger frame's `sets[i].cfg` keeps each set's rule (`trigSetsTake`), the form PUTs to `/api/trigger-sets/{id}` (the first set's old `PUT /api/trigger` while the project has one set), `btn-arm` arms or disarms the set in the card by `/api/trigger-sets/{id}/arm|disarm`; `setTrigger(frame)` reads the chosen set's frame over the top-level fields (`trigSetView`) and the header's `#armed-chip` says `trigSetsChipWord` ("Armed, 2 sets"). New markup in the card: `#trig-sets` (hidden below two sets) with `#trig-sets-all` and `#trig-set-list`, and `#trig-set-add` beside `#btn-arm`. The pure model (`trigSetsOf`, `trigSetSelected`, `trigSetView`, `trigSetsChipWord`, `trigSetRuleWords`, `trigSetsRows`, `trigSetMenu`, `trigSetOrderAfter`, `trigSetPath`, `trigSetPutPath`) is what BEGIA-Windows draws the Engineering band from. On the phone the rows are 44 px and the rule wraps (`:root[data-layout="phone"] .trig-set-*`).

## 2026-12-11 — derivative(x, seconds) (shared `app/calc.py`, `ui/js/075-calc.js`, `076-calc-ui.js`, `tests/vectors/calc.json`)

Nothing server side to call: a calculated signal's formula may now be `derivative(x, seconds)` (arity 1 or 2; `FUNCTIONS` / `CALC_FUNCTIONS`), evaluated by `app/calc.py` `_Eval.slope` and the page's `calcSlope` - the same bits (run the shared vectors, 4 parse and 5 eval cases were added). A phone that evaluates calculated signals must carry the new `calcSlope`, the arity, `CALC_WHY.fewReadings` ("too few good readings in the window"), `calcHistoryMs` reading `[window, false]` for the windowed form (nothing from the start of the data) and the help rows of `CALC_FN_HELP`. Plain `derivative(x)` is unchanged. An older build given a formula with a window answers "derivative() takes 1 value" for that signal and nothing else is affected.

## 2026-12-10 — easier first steps: the door's ticks, the Next line, the saved message, Arm's tooltip (shared `ui/js/091-welcome.js`, `090-doors.js`, `020-api.js`, `060-setup.js`, `ui/css/070-doors.css`, `140-late.css`)

Nothing server side. What a phone's page must carry: (1) `welcomePlcRows` ticks a PLC only from `ticks.memory` (what was on air last time) or `ticks.edits` - no first-visit "active PLC" tick - and `welcomePlcsSummary` says "Nothing is ticked: tick a PLC to connect it, or use the Simulator."; the door's PLC rows (`js/090 paintPlcs`) are `.cv-pick` rows whose click ticks (`row.onclick` -> the box), the Simulator's row connects, `#gate-go` has a `title` while it is disabled. (2) `css/140-late.css`: `.trial-next` is no longer `display: none` while empty (`min-height: 1.5em`, `line-height: 1.5`) so `#btn-trial` does not move when `js/230 paintTrialNext` fills it; and `body:has(#backdrop.show) #banner` floats above the open drawer. (3) `js/020`: `exportedSaid(m, nameOf)` -> `{text, tip, file}` ("Saved to Trials: <name>"), the `exported` frame handler calls `toastAction(text, "Open", () => openTrial(file), tip)`; `toastAction` takes a fourth argument, the banner's tooltip, and `toast` clears it. (4) `js/060`: `trigPlaceWords(layout, device)` and `paintArmTitle()` set `#eng-arm-btn`'s tooltip by the look (once a second and a half).

## 2026-12-10 — several trigger sets: the trigger frame, the routes and the trial file (shared `app/config.py`, `app/recording/trigger.py`, `app/state.py`, `app/routes/recording.py`, `app/routes/ws.py`, `app/recording/viewer.py`, `export_csv.py`, `ui/js/250-report.js`, `260-trials.js`; part A - the screens still show one set)

Nothing on the phone has to change for a project of ONE set: the frame, the routes and the files are what they were. What is new: (1) the `trigger` frame keeps its fields (they are the project's FIRST set's; `state` is "recording" while any set records and "armed" while any is armed) and gains `armed_sets` and `sets`, a frame for each set in the list's order - `set` (its id), `name`, `state`, `fires`, `now`, `groups`, `refused`, `cfg_rev`... - with the set's rule in `cfg` the first time its `cfg_rev` changes; the init frame carries `trigger_sets`, every set's rule (the first included). (2) Routes: `GET /api/trigger-sets`, `POST /api/trigger-sets` (`{name, copy_of}`), `PUT` and `DELETE /api/trigger-sets/{id}`, `POST /api/trigger-sets/order` (`{ids}`), `POST /api/trigger-sets/{id}/arm` and `/disarm`; `PUT /api/trigger` and `POST /api/trigger/arm|disarm` with no body act on the first set, a body `{"all": true}` or `{"set": id}` on every set or one; `GET /api/trial/next-name?set=<id>` asks a set's file name. A PUT of a set takes the rule as `PUT /api/trigger` does and its `name` when it is a new one; the `id` is never changed by a body. (3) A trial a project of several sets started has the meta rows `trigger_set` (the name) and `trigger_set_id`, and `GET /api/trials` rows carry `trigger_set` ("" for any other); the marks of such a trial read "start trigger [Cool test]: ..." and end "... [Cool test]". A phone that shows the Start trigger card keeps working on set 1 until part B gives it the list of sets. An older phone build ignores the new keys.

## 2026-12-10 — the welcome door's project rows: the folder shortened in the middle (shared `ui/js/090-doors.js`, `ui/js/091-welcome.js`, `ui/css/070-doors.css`)

Nothing server side. A phone that shows the door's step 1 (a phone's own BEGIA opens no projects, so it normally shows step 2 only) needs `js/091-welcome.js`'s new pure `welcomeFolderParts(folder, keep = 2)` -> `{head, tail, cut}` and `js/090-doors.js`'s row: `span.gp-name`, then `span.gp-folder` holding `span.gp-fhead` (the drive and "...", quiet) and `span.gp-ftail` (the last two folders); the `.gate-row` grid is now "name when" / "folder folder" and the card `.gate.gate-wide` is 480 px (css/070). The whole path stays the row button's `title`; on the phone the folder wraps (`:root[data-layout="phone"] .gp-folder`).

## 2026-12-10 — a calculated signal's formula in colours (new `ui/js/079-calc-colors.js`, `ui/css/148-calc-colors.css` (also in `ui/boot.html`), `076-calc-ui.js`, `070-signals.js`, `120-sigtable.js`, `180-panes.js`, `220-analysis-chart.js`, `242-trial-calc.js`, `ui/index.html`: install with the next payload)

Nothing server side. The payload's script list must carry `js/079-calc-colors.js` (right after `078-sigchoose.js`) and the stylesheet `css/148-calc-colors.css`. The formula editor's textarea (`.calc-formula`) sits in `.calc-fwrap` over a painted mirror (`pre.calc-hl`, aria-hidden); a calculated signal's formula in the lists, the Signals row, a chart's readout, Analyse's row and a trial's table is `span.cf` with `cf-var / cf-num / cf-op / cf-br / cf-fn / cf-const / cf-err` children (the plain text is the same as before; `el.dataset.formula`). Touch: nothing changed in sizes; a tablet's and a phone's Live cards have no second line, as before.

## 2026-12-10 — a new trial's file keeps the project's shared Y axes (shared `app/config.py`, `app/recording/store.py`, `viewer.py`, `trigger.py`, `app/routes/recording.py`, `ui/js/240-viewer.js`: install with the next payload)

The trial file has one more table, `axis_links (signal_id INTEGER PRIMARY KEY, lead_id INTEGER)`, written at the start by the recorder (`config.trial_axis_links`, called by both starts through `store.Recorder.start(..., axes=...)`): a signal that shared a Y axis in Live with the first recorded signal of that axis, by the file's signal ids; empty when no axis was shared, absent in a file recorded before. It is the last table, after `charts`: a reader that names the tables and columns it knows - every build before this one, the phone's payload until it is updated - never sees it, and the CSV and the iba .dat of a file are the same with it or without (tests/py/test_trial_axes.py). The trial's payload (`GET /api/trials/<file>`, `trial_data`) has one key more, `axis_links`: `[[signal id, lead signal id], ...]` - only for a trial that has some; the page (ui/js/240-viewer.js `trialRecordedLinks`, `trialAxisLinks`) starts each chart from them, and Analyse's list shows them as its axis rows - a phone's or a tablet's too, the same page. The reader's own first change to a chart's axes makes them the reader's (`trial_axes:<file>` in the browser, an empty list kept for a chart that let every axis go). Nothing else moved: no route, no existing key.

## 2026-12-10 — loading a signal set with Replace keeps a folder shut (`app/chart_tree.py`, `app/routes/signals.py`: install with the next payload)

Server side only: the chart tree a Replace rebuilds from the set's paths takes each folder's `open` from the old tree's folder of the same path of names. No route, key or file shape changed; the set file carries nothing new.

## 2026-12-10 — the Signals page's By chart view shows the project's chart folders; "group" is "folder" (shared `ui/js/120-sigtable.js`, `130-tree.js`, `105-engineering.js` (one line), `135-sigedit.js`, `136-tagtable.js`, `137-sigpage.js`, `268-guide.js`, `077-calc-suggest.js`, `210-analysis.js`, `220-analysis-chart.js`, `ui/index.html`, `ui/css/118-signals.css`: install with the next payload)

Nothing changed server side. What a phone and a tablet see on the Signals page, By chart: a row for each chart folder of the project (`tr.sig-cfolder[data-cfolder]`, `data-fd`, `--fd` = how many folders it is in) before its charts, in the project's order - `engChartTree` (js/105) read through `cfListPlan` (js/104, the Live list's own) - with the Project tree's mark, its name, "N charts", a twisty; the chart rows, their signal folders and their lines in folders carry `data-fd` / `--fd` and stand a step in for each (css/118: the compact skin of a desktop pointer; the base rules for every other look, finger-sized on the tablet and the phone; the Engineering look's own). The fold is the project's (`engFolderToggle`, `cfOpen`): the page's one Collapse all / Expand all (`SIG_FOLDS`) has a fold kind for them with a `batch` (all folders in one `PUT /api/chart-tree`); `sigFoldersRedraw` (js/120) draws the table again when js/105 `engChartTreeTake` says the folders changed. A phone has the words too: "folder" where it said "group" (New folder..., Name of the new folder, Create a folder from it..., the tooltips), and Not in a folder where it said Ungrouped. Every id, route and stored name (`group`, `/api/groups`, `sig_groups_folded`) is as it was.

## 2026-12-10 — every search takes all the words typed, in any order (new `ui/js/025-findwords.js`, `120-sigtable.js`, `220-analysis-chart.js`, `221-pal-hierarchy.js`, `078-sigchoose.js`, `260-trials.js`, `280-iocheck-words.js`, `289-ioproject.js`, `295-pnid.js`, `ui/index.html`: install with the next payload)

Nothing changed server side. What the shared `ui/` has now, and a phone and a tablet see: (1) `ui/index.html` loads a new script, `js/025-findwords.js`, right after `020-api.js` - the payload's script list must carry the new file - with three pure functions, `findWords(q)` (lower case, split at blanks), `findHas(text, words)` (every word is in the text, any order, each anywhere) and `findChartHit(own, num, words)` (a chart by its own name, or its number written `#4`, exactly); (2) the boxes that filter by what is typed look for its WORDS, not the phrase: the Signals page's filter (`#sig-filter`, `sigMatches(sg, q)` - `q` may now be the words already, an array), Analyse's list filter (the list's own box; in the charts mode a folder, a chart and "Not in a chart" are found by their words, `palHierarchyKeep(nodes, kindOk, words, sigHit)` replaced `(nodes, kindOk, q, sigHit, hit)` and a chart node carries `find` - its own name, "" for none - and `num`, its place), the trigger chooser's box and tree search (`sigChooseFind`, the Setup page), the trials list filter (`#trial-filter`), and the I/O check's inputs filter, project map search and P&ID tag box; a search of one word finds what it found; (3) the filters have a tooltip - `#sig-filter` and `#trial-filter` in the markup, the other two built by the page - "Type words in any order: ...". Every id, handler and route is as it was.
## 2026-12-10 — one vocabulary, and a set drawn as the project is (`ui/js/180-panes.js`, `ui/js/105-engineering.js`, `ui/js/070-signals.js`, `ui/css/115-engineering.css`: install with the next payload)

Nothing changed server side - no route, no file, no stored shape. What the shared `ui/` has now: (1) the axes list's button "Group by unit" (`js/180-panes.js` openAxesList, opened from a chart's menu - the page a phone or a tablet is served too) says **One axis per unit**; it does the same thing (`axesRelink(sigs, true)`), only the word changed - if the Android shell, a test or a screenshot of the phone names the button, change it there. (2) `js/070-signals.js` `axisGroupsOf(paneSigs, there)` and `axisGroupSets(paneSigs, there)` take an optional second argument (`there`: another place's axis settings and links); called with one argument, as the phone's page calls them, they are exactly as they were. (3) `loadSetNamed` (`js/070-signals.js`, the Load question's Add) says the places of the charts an Add made - "(charts #14, #15 and #16)" after the note's first clause - through `engSetAddWords` and `engSetAddPlaces` (`js/105`, guarded by `typeof`): the same page on the phone says it too; the server's answer is the same as ever. (4) The rest is the PC's Engineering look only (the Project tree, the Properties card, the Signals table's toolbar): a set read from its file is drawn by the project's own builder, its charts numbered by place; Properties' card for a shared axis is headed Axis; an Add says the places of the charts it made. The word the owner chose for what the Signals list called a group is **Folder** - BEGIA-Local renames its Signals page to it; the phone's Signals page shares those words (js/120, js/135, js/137) and gets them with the same payload.

## 2026-12-10 — the welcome door's PLC step puts the PLCs the project uses first (shared `ui/js/091-welcome.js`, `090-doors.js`, `ui/css/070-doors.css`, `ui/index.html`: install with the next payload)

Nothing changed server side. The door a phone or a tablet also gets (step 2, "Connect to the PLCs"): its rows are now in the order js/091 `welcomePlcParts` says - the PLCs with signals in the project first (`welcomePlcRows(..., sigs)` marks `used`; none used: the ticked ones), `div.gate-part` headings between the parts (only when both exist), `.gate-plc.lead` / `.gate-plc.parted` on the rows, the used ones with an accent edge; the line under the rows lost "the first is the first PLC, the others join it". Every id and route is as it was; Setup's list is as it was.

## 2026-12-10 — the lower Signals table follows the Project tree (new `ui/js/111-tablescope.js`, `105-engineering.js`, `ui/index.html`, `ui/css/115-engineering.css`: install with the next payload)

Nothing changed server side. `ui/index.html` loads a new script, `js/111-tablescope.js`, after `110-options.js`; it only does something where the Engineering look's lower table (`#eng-table`, `.eng-only`) exists - a phone or a tablet does not draw it. Nothing to do on the phone's side except carrying the file.

## 2026-12-10 — a calculated signal's formula shown in the Engineering look (new `ui/js/115-formulashown.js`; `105-engineering.js`, `180-panes.js`, `ui/css/115-engineering.css`: install with the next payload)

Nothing changed server side. `ui/index.html` loads one more script, `js/115-formulashown.js`, after `114-assistant.js`; its function is only called in the Engineering look (the head's formula is guarded by `data-layout="engineering"`), so a phone or a tablet draws nothing new. The colours are BEGIA-Local's (`js/079`, `css/148`).

## 2026-12-10 — a search in the Engineering look's Project tree (new `ui/js/109-treefind.js`, `120-sigtable.js`, `105-engineering.js`, `ui/index.html`, `ui/css/115-engineering.css`: install with the next payload)

Nothing changed server side, and a phone or a tablet does not draw the Project tree (it is the Engineering look's, the PC's): the search is the PC's only. What the shared `ui/` has now: (1) `ui/index.html` loads a new script, `js/109-treefind.js`, right after `108-project.js`, and has the box's markup (`#eng-tree-find` with `#eng-tree-q` and `#eng-tree-qn`) inside `#eng-tree` - the payload's script list must carry the new file; (2) `ui/js/120-sigtable.js` has a new function, `sigFindText(sig)` - the text a search of signals looks in, lower case - which `sigMatches` now calls: the same fields, the same result, so the Signals list's filter (the phone's too) is exactly as it was; (3) `engTreeModel` takes one more optional source field, `findOff`, which only the PC's page sets. Every id, handler and route is as it was.

## 2026-12-10 — Analyse of a trial lists its signals as the Project tree shows the project: chart folders > charts > shared axes > signals (shared `app/recording/viewer.py`, `ui/js/220-analysis-chart.js`, `ui/js/221-pal-hierarchy.js` (new), `ui/index.html`, `ui/css/080-modules.css`: install with the next payload)

The trial payload (`GET /api/trials/<file>`, `charts` in it) now carries each chart's folder: `charts[].folder`, the names from the top as a list, only for a chart that was in a folder (the file has kept it since 2026-12-04, `charts.folder`; a chart at the top level and a trial recorded before have no `folder` key; a damaged value is none). Everything that read `pane`, `name`, `ord` reads them as before. What a tablet and a phone see (the phone's Analyse has the same list): the trial's list has a third mode button, **charts** (`an_pal_mode_trial`, kept apart from Live's `an_pal_mode`), and a trial's list starts in it: branch rows for folders, charts and shared axes (`.an-pal-branch.an-pal-folder|chart|axis|none`, `data-palkey`), twisties, a tick on each (all beneath on the chart, a dash for some), the list's own signal rows - and a trial's strings, in the strip or out of it, in the chart they were recorded in - indented under them, a tick counting the strings, the filter keeping the path; the open / shut of each node is kept per trial file (`an_pal_hier`). The page loads the new `js/221-pal-hierarchy.js` right after `220-analysis-chart.js` - the payload's script list must carry it. A string's row keeps its whole name in the strip or out of it (`.an-pal-item.an-pal-str > .an-c-name`, css/080: it has no Axis or Y range for the grid to keep room for). Finger sizes: the tablet's own rules for `.an-pal-branch` / `.an-pal-item` (css/130) apply to the new rows - measured on the real page, 44 px for a folder's and a chart's row on the tablet and the phone, a signal's or string's row as high as in the list mode (52 px on the tablet, the phone's own 23 px).

## 2026-12-09 — the Signals page is compact on a desktop pointer, and every tree has one Collapse all / Expand all button (shared `ui/js/018-treefold.js` (new), `130-tree.js`, `070-signals.js`, `220-analysis-chart.js`, `ui/index.html`, `ui/css/118-signals.css`, `030-layout.css`: install with the next payload)

Nothing changed server side. A phone and a tablet keep their finger-sized rows: the compact skin of css/118 is scoped to `<html data-device="desktop">` outside the Engineering look. What a phone sees: (1) a new button in the Signals page's header (`#btn-sig-foldall`, after the views), in the Live list's header (`#btn-live-foldall`, before Tree) and - on a tablet - in Analyse's list header: an icon, tooltip and `aria-label` "Collapse all" / "Expand all" (`treeFoldWords`, `treeFoldIcon` in the new `ui/js/018-treefold.js`, which the page now loads right after `017-plcs.js`: the payload's script list must carry it), finger-sized by the `.btn` touch rules; (2) the Live list's ⋯ menu lost its two text buttons (Collapse all, Expand all: `#btn-tiles-fold`, `#btn-tiles-unfold` are gone; the tile menu's "… in this list" items stay), the header's tooltip reads "fix names / import / export"; (3) a Tree branch row of the Signals table carries `data-depth`; (4) a card's heading takes a second line when its buttons do not fit, and `.h2-tools` is one group at its right end on every device now (css/030-layout.css: `.card h2 { flex-wrap: wrap }`) - a finger's heading had both already (css/130). The folds behind the buttons are the existing ones (`sig_plc_folded`, `sig_charts_folded`, `sig_groups_folded/opened`, `sig_arrays_opened`, `sig_tree_open`, `tiles_folded`, `live_tree_folded`, `unrec_open`, `an_pal_open`, the project's chart folders and chart's signal folders): none is new.

## 2026-12-09 — a Collapse all / Expand all toggle in the PLC browsers and the chooser (shared `ui/js/018-treefold.js`, `040-picker.js`, `078-sigchoose.js`, `266-dbview.js`, `287-iocheck-tree.js`, `ui/css/040-sidebar.css`: install with the next payload)

The owner's "wherever a tree hierarchy is shown": the phone shows the Add signals picker, the I/O check's browsers, the trigger's signal chooser and View a DB, and each now has one icon-only button (class `pk-tfold`; `sigch-foldall` in the chooser) whose tooltip and `aria-label` say what a press does - "Collapse all" while a branch is open, "Expand all" once all are shut; Expand all opens only what is already read and asks the PLC for nothing. What to know: (1) `ui/js/018-treefold.js` is new and loads right after `017-plcs.js` - `treeFoldWords(anyOpen, part)` and `treeFoldIcon(anyOpen)`, no DOM; (2) a PLC browser branch's state is now its list's own - `sub.style.display` shown or hidden, flipped by `pkFlip(sub, tw)` - not a closure variable, so a click and the toggle agree; (3) the button is a `.btn.small`, so the phone's finger-size rules apply to it as to every small button; (4) the Engineering look's Project tree toggles (`.eng-tfold`, js/105, css/115) are the PC's only. Every id, handler and route is as it was.

## 2026-12-09 — the welcome door asks in two steps: the project, then its PLCs with ticks (shared `ui/js/090-doors.js`, `091-welcome.js` (new), `ui/index.html`, `ui/css/070-doors.css`, `100-ui-pass.css`: install with the next payload)

Nothing changed server side (the routes were there: `GET /api/projects/recent` - loopback only, `POST /api/project/open`, `POST /api/connections/connect`, `/join`, `POST /api/welcome/skip`). What a phone or a tablet sees: the old single-PLC form (protocol, address, user, password: ids `gate-host`, `gate-proto`, `gate-user`, `gate-pass`) is gone. A page that is not on the PC itself - the phone's browser or app reaching the PC's BEGIA - is asked step 2 alone: "Connect to the PLCs", "Project: <name> - open on the PC" under it (a project is opened on the PC), a row for each saved PLC in Setup's own row (name, driver, address, state, and a tick: the PLCs that were on air last time, the browser's `conn_last_on`, the memory Setup's list keeps), the Simulator's row with its own Connect, a password field on a row whose saved login has none, "Connect: …" words under the rows, `Connect` (the first ticked PLC by `/api/connections/connect`, the others by `/join`, as Connect all does) and `Not now`. A phone's or a tablet's own BEGIA (the Android app; `opens_projects` false) is asked the same step 2 without "open on the PC". Step 1 (recent projects, Open project…, New project…) is for a page on the PC itself. `#gate-skip` (Not now) is kept; `#gate-go` is Connect, a submit button shown at step 2. While the door is open `<body>` carries `door-open` (css/070-doors.css): the page's own dialog (`#dlg`, `#dlg-back`) and toast (`#banner`) stand over it, and the "Opening <project>…" cover (`#proj-cover`, css/100) over both. Options → Ask at start-up: label kept, hint reworded.

## 2026-12-09 — the left Connection card lists every PLC on air in every look, the first PLC marked, with Reconnect, Disconnect and Edit on each (shared `ui/js/150-sidebar.js`, `140-connections.js`, `ui/index.html`, `ui/css/040-sidebar.css`, `115-engineering.css`: install with the next payload)

The owner's bug (build 1264): with two PLCs on air the Engineering look's Connection card drew the first PLC alone. `updateConnCard` (js/150) now draws a block for each entry of `status.links` whenever there is more than one, in every look: the state is `connRowState(...)`'s words (Setup's PLC list: connected / connecting… / reconnecting… / not answering / not connected), the first PLC carries a `first PLC` tag (`CONN_FIRST_TITLE`, js/140), and each block has Reconnect (`POST /api/connections/reconnect {name}`, the first PLC's is `POST /api/connect`), Disconnect (`POST /api/connections/leave`) and Edit (`connEditHere(id, name)`, js/140: Setup's form of that PLC, as the tree's "Edit in Setup"). The title `#conn-title` reads "Connections" with more than one. No endpoint changed. The phone shows this card at the top of its Signals sheet, so it now lists every PLC; its connection chip already said "2 PLCs" and is as it was. One PLC: nothing changes.

## 2026-12-09 — Analyse with AI: the user chooses how many signals go (shared `ui/js/114-assistant.js`, `116-commentary.js`, `117-aireport.js`; `app/assistant/analysis.py`, `app/routes/assistant.py`: install with the next payload)

The AI is the beta, on the PC only (the gate refuses a phone: `/api/beta` and every `/api/assistant*` route are loopback and Windows) and the page shows nothing of it on a phone: nothing in a phone's flows changes, and nothing is asked of the phone. For whoever reads the routes: `GET /api/assistant` gains `limit: { value, steps, per_signal, ids_max }` - how many signals go in a request, the user's choice (24 by default; 50, 100, or 0 for every signal on the chart), kept on the PC beside the model; `PUT /api/assistant/limit { limit }` sets it (422 `that many signals are not offered` for anything but a step). Every payload the server builds - Analyse with AI's preview, the AI report's, Live commentary's - reads it: each signal keeps the allowance it has at 24 (`analysis.TOKENS_PER_SIGNAL` 1,250; a Live comment's 500), so the data's bound is `limit x allowance`, never under the default's, and a request names 200 signals at most (`analysis.IDS_MAX`, the rest counted). The preview's answer gains `max_signals` and `max_tokens` (the limits it was built to), `asked` and `over_ids` (the signals the page named, and the ones past what a request names), `limit`, and `ceiling` - null, or `{ model, context, room, tokens, words }` where the data would pass what the model reads: the page offers no Send then and the ask is refused (422, the same words) before anything is sent. A conversation's data cap (`conversation.data_cap`) grows with its first block's bound. No request to Anthropic is made to know any of it.

## 2026-12-09 — Analyse opens with nothing selected on Live too, and a trial's strings start unticked in Analyse, which has its own strings choice - Panes' setting is untouched (shared `ui/js/210-analysis.js` openCombined / anStash, `240-viewer.js` trialStringsShown / setTrialStrings, `267-tiles.js`: install with the next payload)

The owner's answer to the two open points of the morning. Nothing changed server side. (1) `openCombined` no longer seeds Live's chart (`AN_SEED` is gone): Live's Analyse opens with no signal on it, as a trial's does; `anStash` keeps an emptied chart, Live's too (a chart with nothing on it has its div, no uPlot), so taking everything off is kept over a trip to another module; the home tile (`tileState("analyse")`) says "0 on the chart" until signals are picked. The phone shows the same page: "Tap a signal in the list to put it on the chart". (2) A trial's strings: `trialStringsShown(d, sigs)` and `setTrialStrings(d, sigs, on)` read and write the entry of the view that is up - in a trial's Combined chart (`viewMode === "trial-analysis"`) Analyse's own `localStorage` key `trial_strings_an:<file>` (the strings put in its strip: none until some are), everywhere else Panes' as always, `trial_strings_off:<file>` (the strings taken out; every string shows until one is). The two are no longer one shared set. Panes' entry is never read or written from Analyse, so Panes shows what it showed before.

## 2026-12-09 — Setup's connections are two columns on a wide page, and the stacked page scrolls (shared `ui/css/100-ui-pass.css`, `120-phone.css`, a comment in `ui/js/140-connections.js`: install with the next payload)

A phone sees nothing change: its Setup stacks as it did, its view already scrolled, and the new rules are for `:root:not([data-layout="phone"])`. What to know: (1) `#conn-view` is now a size container (`container: conn / inline-size`) and a flex column that scrolls (`overflow-y: auto`); `.cv-wrap` is `flex: 0 0 auto` stacked - it was `height: 100%`, which pushed its bottom past the view's edge under the Project card - and the phone's own rules keep `flex: 0 0 auto` on the wrap and on its cards; (2) `@container conn (min-width: 71em)` - the Setup page's own width, 1,143 px at the default text size, not the screen's - puts the list (`.cv-list`, `flex: 0 1 54em`) on the left and the form (`.cv-form`: the address form `#cv-edit` and the Simulator's card `#cv-sim`, `flex: 0 0 28em`) on the right, each scrolling inside itself; a tablet gets it when its Setup page is that wide - on its side, at the default text size, a 1280 px one does (the phone check of a 1280 x 800 tablet passes with 0 findings), held upright it stacks; (3) `.cv-list` is no longer `flex: 0 1 auto`: stacked, neither card is squeezed to make room for the other. Every id, handler, word and route is as it was. A phone app that keeps its own copy of `100-ui-pass.css` should take the `#conn-view`, `.cv-wrap`, `.cv-list` rules and the `@container conn` block.

## 2026-12-09 — a trial opens in Analyse with nothing selected: the signals are the person's to pick (shared `ui/js/210-analysis.js` openCombined / anStash, `220-analysis-chart.js` Clear A/B, `114-assistant.js` aiChartEmpty: install with the next payload)

The owner, 2026-12-09: "in Analyse nothing is selected by default when a trial is opened - today some signals of the first group come ticked. The user picks what to see; a choice the user made for that trial is kept as today." Nothing changed server side. In the shared page: `openCombined` (js/210) gave a trial it opened with no choice carried over its first six signals (`AN_SEED`, `list.slice(0, 6)`) on the chart and ticked in the palette; it now gives it none, so Review > Combined of a trial comes up with the empty chart ("Tap a signal in the list to put it on the chart" on a phone) and no tick in the list. A choice made is kept as before - Panes and back, the next trial opened beside it (the signals that one has) - and now an emptied chart too (`anStash` also stashes a trial's chart with nothing on it: its `chartDiv`, no uPlot); a closed trial carries nothing. Live's Analyse (no trial) is seeded as it was. A trial's Strings (the last group of the list) are not signals on the chart and are unchanged: the strip's own per-trial setting (`localStorage` `trial_strings_off:<file>`, shared with Panes), ticked unless taken out. Two things the empty chart needed: "Clear A/B" no longer throws when no chart is drawn, and Analyse with AI on an empty chart says "No signal on the chart to analyse." (`aiChartEmpty`) where it said to open a trial. A phone that shows Analyse from this page needs only the payload. A phone that draws its own Analyse of a trial: put no signal on the chart when the trial opens, keep what the person ticked while the trial stays open (through Panes and back, and on to the next trial - the signals it has), forget it when the trial is closed, and say what to do on the empty chart.

## 2026-12-09 — the routes that act on a signal go to its own PLC; the .dat, the report and the AI panel know the PLCs (shared `ui/js/120-sigtable.js` shortName / sigBlockOf / repointSignal, `040-picker.js`, `250-report.js`, `114-assistant.js`, `116-commentary.js`, `117-aireport.js`, `251-aireport-doc.js`; `POST /api/signals/import`, `/resolve-names`, `/change-block`, `/repoint`, the assistant's notices: install with the next payload)

A phone with one PLC sees nothing change. With several: `POST /api/signals/import` takes `conn` (a connection's id; none = the first PLC) and a CSV row may name its PLC with `@id:` in front of its node_id (what `GET /api/signals/export.csv` writes for a PLC beside the first); each row is read from its own PLC and kept under its key; a PLC that is not connected refuses the file (409, "PLC B is not connected - connect it first"; with one PLC still "not connected to the PLC"), a row of a PLC not on air is in `skipped` with the reason. `/resolve-names`, `/change-block` and `/repoint` act on the signal's own PLC: `node_id` of a re-point is that PLC's own id (a key naming another PLC is a 409, "a signal stays on its own PLC"), the answers' `node_id`s are keys. `shortName` and `sigBlockOf` read the PLC's own id out of a key: a phone that draws an address from a node_id should do the same (`sigKeyNative`, js/016). The assistant's notices (`/api/assistant/analyse/preview`, `/add`, `/commentary/preview`) carry `plc_words` - `{ "PLC 1": "A", ... }` - for the page only: the AI is told "PLC 1: Level", "PLC 2: Level" where two PLCs have a signal of one name and never a connection's name; `aiOwnPlcs` (js/114) puts each PLC's own name back where an answer is shown. A trial's meta `plcs` (several PLCs only) names its PLCs for the report (`reportPlcs`, js/250); the .dat names its channels by label and has `begia_plcs`.

## 2026-12-08 — the Signals table filtered and sorted by PLC, presets on a second PLC (shared `ui/js/120-sigtable.js`, `130-tree.js`, `017-plcs.js`, `040-picker.js`, `140-connections.js`, `ui/index.html`, `ui/css/118-signals.css`; `POST /api/signals/preset`: install with the next payload)

With more than one entry in `status.links`: the Signals page has `#sig-plcs` (a drop-down `#sig-plc` of the PLCs and the toggle `#sig-plc-sections`); `sigPlcOnly` filters the rows by `signal.conn`, `sigPlcSections` (kept in `localStorage.sig_plc_sections`) is the sections of `plcSections` or one list, and the list has a `plc` column (`COL_DEFAULT`, drawn only when the rows of several PLCs stand in one list) that sorts by `plcRank(sig)` - the PLCs' order on air. `POST /api/signals/preset` takes `conn` (a connection's id; none is the first; a node id that names its PLC - `@id:node` - is enough) and keeps the signals under that PLC's key; the picker sends it from `PICK.conn` and no longer switches the presets off on a PLC beside the first. `switchPlcProto(link, proto)` (js/140) leaves a PLC beside the first and joins the saved connection over the other protocol, or saves one (`POST /api/connections` with `connect: false`) and joins it; joins the PLC again if the other will not come. Nothing else for the phone to do.

## 2026-12-09 — loading a signal set asks Replace or Add; routes to read a set, add a part of it and store a part of the project into it (shared `ui/js/070-signals.js` loadSetNamed / loadSetAsked; `POST /api/signalsets/load` takes `mode`, new `GET /api/signalsets/content`, `POST /api/signalsets/add`, `POST /api/signalsets/store`: install with the next payload)

`POST /api/signalsets/load` takes `mode`: `"replace"` (the default - what every build did, except that the project's chart folders now go with its charts: the tree is the set's folders, or none for a set that says none) or `"add"` (the set's signals and charts come in after those here, folders of the same name reused, a signal here already left and listed in `skipped`; the answer has `added`, `skipped`, `charts` - the numbers the set's charts have here - and a `note`). `GET /api/signalsets/content?name=` is a set read and not loaded, in the shapes the project has: `signals` (rows), `panes` (chart settings by the number the set gives), `chart_tree` (the charts' folders: `{"v": 1, "items": [{"folder", "name", "open", "items"}, {"chart": n}]}`), `groups`, `axis_links`, `plc`, `other_plc`, `links`. `POST /api/signalsets/add` `{name, folders: [path], charts: [n], signals: [node_id], into_folder: path, into_chart: n}` adds a part of a set to the project; `POST /api/signalsets/store` `{name, folders, charts, signals, into_folder, into_chart}` puts a part of the project into a set (made when there is none). A folder is named by its path - the names from the top down. The phone's page asks Replace or Add through `loadSetNamed` (js/070) as the desktop's does: a screen of its own that loads a set should call `loadSetNamed(name)`, or `loadSetAsked(name, "add")` to add without asking. A set made on another PLC still asks first (409, `other_plc`, then `anyway`) in every one of them.

## 2026-12-09 — the Signals page on a phone is laid out in blocks that fit: the empty page whole, the table inside the screen (shared `ui/css/120-phone.css`, `130-tablet.css`, `118-signals.css`, `ui/index.html`, `ui/js/130-tree.js`: install with the next payload)

The owner's phone picture of 2026-12-08 ("Fix the layout design here"): the Signals page with no signals sat inside the wide, sideways-scrolling table, cut at the edge, under column heads with no row, over ragged buttons and an orphaned kind tab. What changed in the shared files, and only these: `renderSigTable` (js/130) now sets two attributes on `#signals-view` - `data-empty` (no signal and no pasted draft) and `data-offline` (no PLC connected); `ui/index.html` has a `<span class="sig-quick-hint">` after Quick add's box, the same words as its placeholder (css/118 hides it; css/120 shows it on a phone and makes the placeholder transparent, because a box cannot wrap its placeholder); the rest is CSS. On a phone, with `data-empty`: the filter, the kinds, the views and the count are not shown, the table is a block with no column heads, and the empty card is the page (its buttons stacked, their words wrapped); with `data-offline` Quick add is not shown. With signals: `#signals-view` is a container (`container: sigpage / inline-size`) and its columns follow its width in em, the text's own - the four commands 2 columns, 4 from 36 em, 1 under 16 em; the kinds 3, 6 from 44 em, 2 under 20 em - so every phone width at every text size keeps every word whole; the count and ⋯ one line. `#sig-table-wrap` is a container too (`sigwrap`): it drops the name under 28 em of its own width, Parameter under 21.5 em (30 em where the chart's select is a column - One list, the Tree), that select under 14 em (all in the signal's menu); the heads are capped at 12 px (`--ph-head-t`), a reading at 8 characters with an ellipsis (6 at large text), an address and a branch's, folder's or chart's name break anywhere. Held sideways (`max-height: 500px`) and at large text (`data-bigtext`) the page scrolls as one and `.sig-work`, the grid that held the table, has the table's height (it was 0 px and 27 px). A tablet's empty page (`data-empty` under `data-device="tablet"`) is the same block, and the chip's Retry and Edit connection on a tablet are `--ph-tap` high. If the phone draws this page itself: nothing breaks, no route and no payload changed; but the two attributes and the order are the whole idea - with no signal, the page is the card. Check: `tools/phone_check.py` (SIGNALS_AUDIT; `--only signals,signals-empty,signals-empty-offline,signals-offline,signals-list,signals-tree`).

## 2026-12-09 - Setup's connections are a list of PLCs: a row each with its own Connect / Disconnect / Edit, Connect all, + Add PLC…, the form shut until asked (shared `ui/js/140-connections.js`, `ui/index.html` #conn-view, `ui/css/100-ui-pass.css`, `120-phone.css`: install with the next payload)

The owner, 2026-12-07 (several PLCs): the connection screen is a list of the project's PLCs, not one form. Nothing changed server side. A phone that shows Setup from this page needs nothing but the payload (the rows stack on a phone: name over address, the state in words, the buttons under them; the list's head wraps). A phone that draws its own Setup: a row for each `connections[]` entry (`name`, `id`, `protocol`, `url`, `signals` (an array: its length is the count), `on_air`) with its state from `status.links[]` matched by `id` (`state` connected / connecting / reconnecting, `error` the driver's words - a link that is reconnecting with an `error` is "not answering"); Connect = `POST /api/connections/connect {name}` when no PLC is on air (or the simulator is), else `POST /api/connections/join {name}`; Disconnect or Cancel = `POST /api/connections/leave {name}` with several on air, `POST /api/disconnect` with one; Connect all = connect the first, then join each of the others, a refusal said and the rest going on. The form (`POST /api/connections`) opens only for Add or Edit and shuts after Save, Save & connect, Delete. Each row has a tick for Connect all: the PLCs that were on air (connected or still trying) are remembered by the browser in `localStorage.conn_last_on` (their names; it only grows, through a restart, a lost link and Go offline, and a PLC disconnected on purpose is taken out), ticked by default; Connect all connects the ticked ones that are not on air. Nothing about it is on the server.

## 2026-12-09 — Options is one form: a row is the name, its control, a quiet Kept on tag and what it does (shared `ui/css/110-themes.css`, `117-pages.css`, `040-sidebar.css`, `116-network.css`, `ui/index.html`, `ui/js/110-options.js`, `114-assistant.js`: install with the next payload)

The owner's "fix the design in options": the page the phone shows as Options is the same markup and the same CSS, so it changes with the laptop's. What to know: (1) the table is gone - no `.ov-thead`, no Kept on column, no `--ov-val`/`--ov-kept`; a row (`.ov-row`) is two columns (`.ov-lab` | the control) and two lines (the control, then the `.ov-kept` tag and `.ov-what`); on a narrow page (the container query, `max-width: 50em`, which is every phone) it stacks: the name with its tag at the end of its line, the control the width of the page, then what it does; (2) a row kept nowhere has no `.ov-kept` at all (the empty ones were removed; `.ov-kept:empty` takes no room anyway) and the classes `ov-top` and `ov-pc` are gone; (3) one type scale on `#opt-view` (`--ov-fs-tag/help/value/part/group/title`, the app's own 11/12/13/15/18/20 px times the Text size) and one control (a field, a choice and a button: one padding on one line height; no height of its own, so the phone's 44 px `min-height` rules still decide the finger's size); (4) the codes and addresses are one data face (`.ov-code`, `.ov-url`, `.ov-path`) and the one-time codes one chip (`.pages-code`, `.pair-code`: `css/117-pages.css`; `.pair-code` left `css/040-sidebar.css`); (5) `optKeptTitles()` (js/110) gives each `.ov-kept` a tooltip from the key under the tabs. Nothing behind it moved: every id, handler and route is as it was. A native shell that hosts the page needs nothing; one that carries its own copy of these files takes them with the next payload.

## 2026-12-08 — a reading is written into the text node it has (shared `ui/js/010-core.js` setNodeText, `070-signals.js` paintReading, `170-plugins.js` axis tags, `190-scrub.js`, `105-engineering.js` paintEngTable: install with the next payload)

The owner's nine-chart page made and dropped about 6,000 DOM nodes a second: a reading painted with `el.textContent = text` makes a Text node and drops the old one at every change. `setNodeText(el, text)` (js/010) writes into the one text node an element has (the value of a node is no new node), writes nothing when the text is the same, and falls back to `textContent` for an element with more than its text node. paintReading, the axis tags, the strings' readings in a chart's header and the Engineering table's value cells use it: 6,010 nodes a second became 5, one core 74 % to 62 % on the simulated page. A phone that paints readings of its own should do the same. Nothing in a route or a payload.

## 2026-12-08 — the trigger's signal is typed or chosen from a tree (shared `ui/js/078-sigchoose.js`, `060-setup.js`, `ui/css/040-sidebar.css`, `ui/index.html`: install with the next payload)

The owner's bug report 10: a condition's signal (the start trigger's and the stop's rows, `#trig-signal` / `#trig-stopsignal`) was a flat `<select>`. The select is still there and still HOLDS the choice - `condEls(row).sig.value`, its `change` event and `fillSignalSelect` are as they were - but `sigChooseWire(select)` puts a box in front of it (`.sigch-in`: type a name, suggestions by `sigChooseFind`) and a button (`.sigch-treebtn`) that opens the signals as a tree (`sigChooseTree`, one fixed popup `#sigch-pop`, a node per PLC with several on air); the select is hidden by `.sigch > select { display: none !important; }`. A phone that has its own trigger screen: keep the select, or offer the same two ways. Nothing in a route or a payload changed.

## 2026-12-08 — a signal is named by its real variable name on screen, no Static / Input / Output in it (shared `ui/js/120-sigtable.js` sigShown / sigAddrShown / sigSymbol / sigSectionless, and every place a name is shown; install with the next payload)

The owner's bug report 9: the picker's tree shows a block's interface sections (Input, Output, InOut, Static) between a block and its members, and a signal added through it over S7comm-plus was named and addressed by that view path - the PLC's variable has no section in its name. Changed in the shared files: `sigShown(sig)` (js/120) is a signal's name for the eye - the stored name without the section words the node id's symbol does not have, a typed name left alone, a stored name kept where the cut would make two signals' names the same; `sigAddrShown(sig)` is its address so. Every display of `sig.name` in `ui/js` (except js/105, which BEGIA-Windows takes up) now reads them: if the phone draws a signal's name anywhere of its own, use the same rule (a segment of the stored name that is a section word, between two others, and that the symbol - the node id, or the quoted elements of an OPC UA id - has not at that place, is cut). Not changed: `name`, `path` and `node_id` as stored and sent, the trial files, the CSV and the .dat. Server: `POST /api/signals` and the bulk add name a new S7comm-plus signal by its symbol (`default_address`, routes/signals.py), and the assistant's payload is told the shown names (`app/signalnames.py`, the twin of the JS); a trial's range read carries each signal's `node_id` (`viewer.read_range`). Nothing else for the phone to do.

## 2026-12-07 — a Live chart of several traces is drawn on one time grid and the charts share a draw budget (shared `ui/js/190-scrub.js`: install with the next payload)

The owner's page of nine charts (38 to 4 traces, 245 signals read every 10 ms) made 187 MB a second of garbage and kept a core busy: `thinForPixels` made an array per column, and a chart's traces, each thinned on its own times, made `uPlot.join` a table of every trace by the union of all times. Changed in the shared file: `thinForPixels` allocates nothing per column; `thinToGrid` / `displaySeries(..., grid)` / `liveSeries(..., grid)` thin the traces of a chart of more than one onto the chart's own grid (`redraw` passes `true`; Analyse and a chart of one trace are as they were); `budgetCellsGap` / `budgetGapFor` share `BUDGET_CELLS_PER_S` cells a second between the charts that follow the clock (a chart's `u._cells` is set where `redraw` hands uPlot its data); `gcNudge` (from `budgetDrew`) makes and lets go a buffer every `GC_NUDGE_CELLS` cells drawn. Nothing for the phone to do: no route, no payload, nothing on screen but that a phone showing many charts of many traces draws the heavy ones less often and uses less of its CPU and memory. `tools/page_memory_check.py --scenario live --plan` counts it on a PC.

## 2026-12-07 — a section per PLC in the Signals table and the sidebar list, several PLCs on air (shared `ui/js/017-plcs.js` plcSections, `120-sigtable.js` plcHeaderRow / plcSideHead, `130-tree.js`, `070-signals.js` buildSignalList, `ui/css/118-signals.css`: install with the next payload)

With `status.links` of more than one entry the Signals table and the sidebar list draw a header for each PLC (the first first; `signal.conn` is the PLC's connection id) and the signals of that PLC under it; `plcSections(rows, all, links)` is the pure part, null with one PLC. The sidebar's list is
built once for each section by `buildSignalList(into)` with `signals` set to the PLC's signals for the build. Fold state is kept in `localStorage.sig_plc_folded`. A phone that draws its own list can group by `signal.conn` the same way.

## 2026-12-07 — a signal's PLC as a tag on its row in the Signals table and the sidebar list, several PLCs on air (shared `ui/js/017-plcs.js` plcTagOf, `120-sigtable.js`, `070-signals.js`, `ui/css/118-signals.css`: install with the next payload)

With `status.links` of more than one entry, a row of the Signals table and of the sidebar list shows its signal's PLC (`signal.plc`, its connection `signal.conn`) as a small tag: `plcTagOf(sig)` (class `pk-tag plc-row-tag`, `data-hue` by the PLC's place among those on air, the picker's hues now defined for
`[data-hue]` anywhere). Nothing for a signal with no `plc`, nor with one PLC. A phone list that draws its own rows can read `signal.plc` and `signal.conn` the same way.

## 2026-12-07 — a chart's Live chip and a signal's reading are by their own PLCs; the Connection card says each PLC; a new route, POST /api/connections/reconnect (shared `ui/js/017-plcs.js`, `030-status.js`, `070-signals.js`, `150-sidebar.js`, `140-connections.js`, `app/routes/connections.py`: install with the next payload)

With `status.links` of more than one entry the page no longer reads a chart's state from `status.state` (the worst of the PLCs): `paneFeed(sigs)` gives a chart "Live", "No data" or "No data: PLC C" from the PLCs its signals are read from (`signal.conn`, a calculated signal's
inputs'), `plcSigUp(sig)` says whether a signal's PLC is connected, and a reading shows a dash only when its own PLC is down; `body.link-down` is set only when no PLC is up. `POST /api/connections/reconnect {name}` starts the driver of a PLC held up beside the first over on its
address and login (409 for the first PLC, which is `POST /api/connect`, and for a PLC that is not on air; allowed while a trial records). The Connection card draws a block for each PLC, with its own Reconnect and Disconnect (`POST /api/connections/leave`). One PLC: nothing changes.

## 2026-12-07 — the Setup list, the top bar chip and the no-live-data strip say every PLC on air (shared `ui/js/030-status.js`, `070-signals.js`, `140-connections.js`: install with the next payload)

With `status.links` of more than one entry: the chip's text is "N PLCs: names" (a phone "N PLCs"; the PLC that is down, named, when one is); `linkBanner` names the PLC that is down; a Setup row of a connection with `on_air` true has the dot
of its own link, and its menu offers Connect too (`POST /api/connections/join`) and Disconnect (`/leave`). One PLC: unchanged.

## 2026-12-07 — the ways in to a calculated signal: a "Calculated signal…" button in the Signals toolbar and the picker, a CALCULATED kind, a double-click for the editor (shared `ui/index.html`, `ui/js/040-picker.js`, `055-ctxmenu.js`, `120-sigtable.js`, `130-tree.js`, `137-sigpage.js`, `077-calc-suggest.js`: install with the next payload)

The pages the phone uses too: `#btn-sig-calc` in the Signals toolbar and `#pk-calc` in the picker's head open the editor (`openCalcEditor(null, calcNewPane())`); the kinds row has `data-kind="calc"` (CALCULATED); the table's filter and the editor's list also
find a calculated signal by the signals in its formula; a calculated signal's row opens its editor on a double-click. A chart's menu says "Add a calculated signal to this chart…". Nothing to do for a phone that loads `index.html`; a toolbar of its own should keep room for one more button.

## 2026-12-07 — Add signals with several PLCs on air: a button for each PLC, the Picked by key with its PLC, one Add to each; POST /api/plc/refresh?conn= (shared `ui/index.html`, `ui/js/040-picker.js`, `ui/js/120-sigtable.js`, `ui/js/030-status.js`, `app/routes/signals.py`: install with the next payload)

With `status.links` of more than one entry the picker (`#picker`) has `#pk-plcs`, a button for each PLC (`PICK.conn` is the PLC asked, as its connection's id - "" the first); `GET /api/browse` and `/api/search` take `conn` (they did), so do `POST /api/signals` and `/api/signals/bulk` (a
request for each PLC picked from), and now `POST /api/plc/refresh?conn=`. A Picked entry is keyed by the signal's key (`@id:node` for another PLC), carries `native` and `conn`. `sigAddOpen(chart, conn)` opens the picker on a PLC. One PLC: nothing changes.

## 2026-12-07 — a second per-signal flag, `seen`: read and drawn without being recorded (shared `app/config.py`, `app/routes/signals.py`, `ui/js/070-signals.js`, `ui/js/180-panes.js`: install with the next payload)

A signal row has `seen` (false when absent) beside `active`. A signal is read and given live values when `active` OR `seen`; recording, a trial's columns and "Records N of M" still look at `active` alone. `PATCH /api/signals` (one signal) and the bulk
patch take `seen` like `active`. A phone that draws every signal it is given needs nothing; one that hides a signal when `active` is false should draw it when `seen` is true.

## 2026-12-07 — a signal set of several PLCs is format 2; the project file may be format 2 (shared `app/signalset_file.py`, `app/project.py`, `app/routes/signals.py`: install with the next payload)

A `.signalSet` made from a list with signals of several PLCs has `"v": 2`, a `links` list and portable keys `#<n>:<id>` (see `signalset_file.portable_key`); this build reads format 1 and 2, an older one refuses 2 in its own words. A set of one PLC is
format 1 as ever. The project file's `v` is 2 while a connection beside the first has `on_air` true. Nothing to do for a phone with one PLC.

## 2026-12-07 — the calculated signal's editor suggests, hints and groups (shared `ui/js/076-calc-ui.js`, new `ui/js/077-calc-suggest.js` loaded after it, `ui/css/140-late.css`: install with the next payload)

The editor the phone uses too: under the Formula box a list of the signals and functions that fit the word at the caret (`calcWordAt`, `calcSuggest`; taken with a tap, or Enter/Tab on a keyboard), a hint after "unexpected ." or "unknown name" for a
name typed without its [ ] (`calcHint`), and the picking list under folder headers in natural order (`calcPickGroups`). A page that loads `index.html` gets the new script; nothing else changes.

## 2026-12-06 — the Trial card's "Time from" lists each PLC's clock with several PLCs on air (shared `ui/js/060-setup.js` paintTrialClockPlcs: install with the next payload)

With one PLC the select is what it was. With several (`status.links` has more than one) the page adds an entry `plc:<connection id>` for every PLC beside the first and names the first's; choosing one sends `PUT /api/trial/clock {clock: "plc:<id>"}`
(the server accepts it since step 6). Nothing to do on the phone unless it shows the Trial card.

## 2026-12-06 — a trial of several PLCs: `# plc:` lines and `PLC name: name` labels in the CSV (shared `app/recording/export_csv.py`, `live_export.py`: install with the next payload)

Only the CSV the desktop makes (a trial's, and Live's): a trial with `meta.plcs` has one `# plc: <name> | key= | endpoint= | driver= | time= | offset_ms= | pretrigger_actual_s=` line each in its preamble, and a signal whose name another
signal of the file shares on another PLC is labelled `PLC B: name` in the header and the `# signal:` lines (`export_csv.signal_labels`, `plc_lines`). A trial of one PLC is unchanged.

## 2026-12-06 — the trigger frame has `links_down` (shared `app/state.py` trigger_payload, `app/recording/trigger.py`, `ui/js/060-setup.js`: install with the next payload)

Additive: the trigger frame (`type: "trigger"`) has `links_down` - the connection ids of the PLCs a condition reads that are down; `link_down` is unchanged (true when any is). Ignore it with one PLC. With several PLCs on air the trigger's marks in a trial
say which PLC ("link lost, PLC B - ...") and `POST /api/trigger/arm` can answer 409 "PLC B is not connected - connect it or take its conditions out". `ui/js/060-setup.js`'s two cards say which PLC's link is down (`links_down` + `plcName` from `ui/js/017-plcs.js`).

## 2026-12-06 — every signal row says its PLC: `conn` and `plc` (shared `app/routes/common.py` `_signals_payload`, `app/routes/signals.py`, `ui/js/017-plcs.js`, `ui/js/040-picker.js`: install with the next payload)

Additive: each row of the signal list (the init frame's `signals`, and wherever `_signals_payload` is sent) has `conn` - its connection's id, the first PLC's too - and `plc` - the connection's name; both `""` for the fast
channel's (`udp:`) and a calculated signal's (`calc:`). Ignore them with one PLC. `GET /api/browse`, `GET /api/search` and `POST /api/signals` take an optional `conn` (none = the first PLC); a new page script
`ui/js/017-plcs.js` (loaded after `016-sigkey.js`) has `plcLinks/plcCount/plcSeveral/plcName/plcUp/signalLabel`. Nothing changes for one PLC.

## 2026-12-06 — a trial of several PLCs: `meta.plcs`, `link.conn`, events that name the PLC, a gap per PLC in the CSV (shared `app/recording/store.py`, `export_csv.py`, `export_dat.py`, `live_export.py`, `app/routes/recording.py`, `app/push.py`: install with the next payload)

Nothing on screen yet, and the phone joins no second PLC: it only has to read what it is given. A trial recorded with several PLCs on air has `meta.plcs` (a JSON list: `key`, `id`, `name`, `endpoint`, `driver`, `state`, `time`,
`offset_ms`, `pretrigger_actual_s`) and `meta.plc_offsets`; a trial without them is one PLC, as every file before. Its signals' `node_id` carry `@<id>:` in front for every PLC but the first (`signalkey`). The `link` table has a
new last column `conn` (the PLC's key, `""` for the first): **read it by its column names** (`SELECT t_ms, up FROM link` still works), and `meta.link_record` is still `1`. A trial's events say which PLC when there are several
("link lost, PLC B (reason)", "link restored, PLC B"); with one PLC they are the words they always were - do not parse them, the link table is the record. `meta.time_base` may be `plc:<id>` (every row moved by that PLC's offset).
A CSV has one `# gap:` line per outage and, for several PLCs, names the PLC; a cell is blank only inside its own PLC's outages. `PUT /api/trial/clock` takes `plc:<id>`. Nothing else changed for one PLC.

## 2026-12-06 — the Engineering look's signal table says which PLC each signal is from (desktop only: `ui/js/105-engineering.js`, `ui/css/115-engineering.css`)

Nothing for the phone or the tablet. The rule it uses is the shared one (`ui/js/017-plcs.js` `signalLabel`: the name, or "PLC B: name" only where another signal of the list has the same name on another PLC); the Engineering look computes it once
for the whole list (`engClashNames`, `engSigLabel`) and a test holds the two to each other - a phone list of many signals can do the same.

## 2026-12-06 — the Engineering look with several PLCs (desktop only: `ui/js/105-engineering.js`, `ui/css/115-engineering.css`)

Nothing for the phone or the tablet: this is the Engineering look's status bar, Project tree, Info card and Connection menu, which the phone does not wear. What it reads, so the phone's session can do the same: the status frame's `links`
(`key`, `id`, `name`, `primary`, `protocol`, `state`, `error`, `endpoint`, `achieved_rate_ms`) for each PLC on air; a signal's PLC by its connection's id (`conn`, until the server says it by its key, js/016 - never by parsing a key); `POST
/api/connections/join` and `/leave` with `{name}` for Connect and Disconnect of one PLC. The words for the phone's own chips and lamps are the same: "PLC B, reconnecting to OPC UA 10.0.0.2:4840", "5 PLCs connected, 1 reconnecting".

## 2026-12-05 — the stop's rate measurement is counted while recording (shared `app/recording/store.py`, `app/recording/samples.py`, `app/recording/blocks.py`: install with the next payload)

Nothing on screen. What the phone has to know: a trial's `signals.actual_rate_ms` is still the median of every gap between a signal's readings, written at the stop - but it is taken from a count of the gaps that the recorder
keeps while it writes the rows (`store._GapCount`, `Recorder._rate_of`; counted once a flush has landed), so the stop of an hour's trial takes seconds, not four minutes. The figure is the same as reading every row of the
file (`tests/py/test_stop_rate.py` holds it to that in both layouts); `store._median_gap(con, sid)` still does exactly that - it is the fallback for a signal the recorder could not count (a seed row put in late, more than 1024
different gaps) and the reference. `samples.gap_counts(con, sid)` is the seam's new reader ({gap in ms: how many}; in blocks a count of the steps the blocks keep). Whatever records a trial through `Recorder` gets it.
## 2026-12-05 — a folder's and a chart's header in the Signals table select their signals, and are renamed by a second click or F2 (shared `ui/js/119-rename-click.js` new, `ui/js/120-sigtable.js`, `ui/js/130-tree.js`, `ui/js/260-trials.js`, `ui/css/118-signals.css`, `ui/index.html`: install with the next payload)

Visible on the phone: a **tap** on a folder's or a chart's header in the Signals table now selects the signals in it (as a tap on a tree-mode block row did), and the header reads as selected; a tap on a folder's NAME still opens it for
typing at once, as it did (a finger has no slow second click); a chart's name is renamed from its menu, as before - a double tap no longer does. The slow second click and F2 are the PC's. Nothing else on the phone changes. A new script,
`js/119-rename-click.js` (its identifiers begin `rnc`), loads before `js/120`: the phone's payload must carry it, and the page's script list in `index.html` names it.

## 2026-12-05 — a new trial's samples are in `blocks`, one module reads them, the RAM rings are typed arrays (shared `app/hub.py`, `app/recording/samples.py`, `app/recording/blocks.py`, `app/recording/store.py`, `app/recording/opened.py`, the readers in `app/recording/`: install with the next payload)

Nothing changes on screen. What the phone has to know: (1) a trial recorded by this build has a `blocks` table (a row per signal per flush: stamps as steps, deflated; values float32 when exact; flags only where bad; a header of
figures) instead of `samples`; a trial recorded before keeps its `samples` table and is read as it was; **a build before this cannot open a trial this one recorded**, so the phone and the PC must carry the same payload. Whatever
reads a trial's samples - the viewer, the exports, the AI's range, the calculated signals worked out over a trial, the rate measured at the stop - asks `app/recording/samples.py` (create, insert, stamps, readings, range_rows,
totals, range_stats, bounds, ...), never the table; `store.SCHEMA` is unchanged text (the rows layout), `samples.schema()` swaps in the blocks for a new trial, `opened.check` accepts either. `BEGIA_TRIAL_LAYOUT=rows` makes new
trials the old way. (2) `SignalBuffer` (`app/hub.py`) keeps its window in typed arrays (18 bytes a sample against ~136): `since`, `history`, `last`, `maxlen`, `.samples` (a read-only deque-like view) answer as before, a
buffer has no `len()` (use `.count`) so an empty one stays true. (3) Tests that read a recorded trial by SQL read it through `samples.count / rows / clear`.

## 2026-12-05 — a chart that follows the clock is drawn at most every three times what a draw of it costs (shared `ui/js/190-scrub.js`, `ui/js/180-panes.js`, `ui/js/020-api.js`: install with the next payload)

Nothing to do but install the payload; no frame, endpoint or key changes. A heavy chart - dozens of dense traces on a device that paints in software, which a phone or a tablet may well be - is drawn at most every three times its own
draw's cost (about 5 a second for 30 traces), by a data frame's redraw with its data; a light chart as before. The budget measures the page's frames (`budgetFrame`, `budgetDrew`, js/190) and never holds a hand on a chart (`handBusy`:
pointerdown, pointermove, the wheel), a changed window or a chart that does not follow. A page of your own that draws a live chart every animation frame should wait the same way.

## 2026-12-05 — a following chart is drawn when it has moved a pixel, with its data, from the pixels of its plot (shared `ui/js/190-scrub.js`: install with the next payload)

Nothing to do but install the payload. `smoothTick` set every following chart's window on each animation frame (60 a second) and `redraw` drew again for each data frame; a trace is drawn on whole pixels, so the window is set (`smoothSet`) when it
has moved a device pixel - 25 times a second for a minute over 1,500 pixels, 2 to 3 for ten minutes - and a data frame sets it with its data (one draw). The traces are thinned to the plot's pixels (`plotCols`), not the chart's whole width. On a phone,
where the plot is narrow and the CPU slow, that is the larger saving; the picture is the same.

## 2026-12-05 — a status frame rebuilds the sidebar's signal list only when the link's state or its missing signals changed (shared `ui/js/030-status.js`, `ui/js/010-core.js`: install with the next payload)

Nothing to do but install the payload; no frame changes. `setStatus` built the signal list on every status frame - the server sends one for each hundred blocks of a PLC index, for a rate, a subscription - and the phone's page paid
for each (97 ms with 245 signals on a laptop; more on a phone). The list is built again when `status.state` or `status.missing` changed (`statusListKey`); the readings are painted on their own. A page of your own that builds
rows from a status frame should do the same.

## 2026-12-05 — the page keeps every sample only of the signals something draws or works from (shared `ui/js/010-core.js`, `ui/js/020-api.js`, `ui/js/180-panes.js`: install with the next payload)

Nothing to do but install the payload; no frame, endpoint or key changes. The page's sample store (`store`, node id -> `{t, v}`) kept every sample of every signal, up to 250,000 each; on the phone that is
the page's memory (the A17 and the tablet are tighter than a laptop). A signal in no chart (`pane === NO_CHART`) keeps one sample a second and its newest now (`appendThin`); a chart's signals, Analyse's on live
data, a calculated signal's inputs and a parameter's keep every sample (`storeKeeps`, `storeFullIds`). A page of your own that reads `store` for a signal in no chart gets a sample a second, and its newest last.

## 2026-12-05 — the value tags on a chart's axes are said once a draw, not once for every scale (shared `ui/js/170-plugins.js`: install with the next payload)

Nothing to do but install the payload. `axisTagPlugin` (the coloured last-value tag at each trace's axis) listened to uPlot's setScale and setData hooks, which uPlot fires once for each scale that moved - a chart
of thirty traces, thirty scales - and wrote every tag's text, display and place each time, reading its size back in between (a layout for each tag). It listens to `draw` (once a draw) and `setCursor` (only when the pointer
is on another sample) now, and writes only what changed; a page of your own that draws tags the same way should do likewise. On the phone's chart the tags look and stand as before.

## 2026-12-05 — the I/O check goes by the first PLC alone when another is joined beside it (shared `ui/js/287-iocheck-tree.js`, `ui/js/288-iocheck-inputs.js`, `app/routes/iocheck.py`: install with the next payload)

Nothing to do but install the payload: with one PLC nothing changes on screen, and no frame changes. With a PLC joined beside the first (only the join route does that so far,
nothing on the phone) the Inputs tab's two browsers read the FIRST link's own state - the `status.links` entry with `primary: true` - instead of `status.state`, which is the
worst of every link on air (`ioiFirstLinkState(status)` in js/287; a server that sends no `links` has the one state), and the I/O check's search limit over S7 is planned from the
first link's signals alone, no longer counting the keys that start `@<id>:`. A page of your own that asks "is the PLC connected?" for a tree or a picker should ask the same way.

## 2026-12-05 — the S7 poll reaches 10 ms: a finer Windows timer, several sessions, a request of 64 items (`app/drivers/s7plus/`, `app/wintimer.py`, `app/config.py`, `app/state.py`: PC side only)

The owner's target (10 ms now, 1 ms later, about 300 signals; `tools/acq_bench.py`, docs/ACQUISITION-RATES.md). Nothing for the phone to do: the S7 driver, the timer call (Windows only; off Windows `app/wintimer.py` does
nothing) and the sessions run on the PC. What the phone can see: two new keys in the configuration payload, `s7_sessions` on the app (default 2) and on each saved connection (`0` = the app's), which an older page ignores;
`State._s7_sessions` and the new driver arguments are internal. A signal key without the `@` prefix now skips the pattern in `app/signalkey.py` (same answers, `tests/vectors/signalkey.json` unchanged).

## 2026-12-05 — folders for a chart's signals; the Live list draws them (shared `ui/` and `app/`: install with the next payload)

The owner: "allow lower down the hierarchy for example within charts or axess" - folders for the SIGNALS of a chart, and of one shared Y axis of it, in the Engineering
look's Project tree. The classic look's Live list - the phone's and the tablet's too, they share it - draws them:

- Kept with the chart: `panes[n].sig_tree` = `{ v: 1, folders: [{ id, name, open, parent, axis }], of: { <node id>: <folder id> } }`, written by `PUT /api/pane` (the body has a
  new field `sig_tree`; `savePane` sends it with every write - a client that writes `/api/pane` on its own must send it back, the route keeps only what it is sent) and read
  from `panes` (the `init` frame and the `panes` frames). `app/sig_tree.py` checks it: short ids, one-line names, 500 folders and 20000 signals at most, a signal that is not
  in the chart is left out. It only groups and folds: the order of the chart's signals and the Y axis of each are not changed by a folder (a folder under the chart - `axis`
  null - holds signals alone on their axes, one under a shared axis - `axis` that axis's id, `axisGroupsOf` - the signals on it; the page decides where a folder stands: where
  its first signal stands).
- A signal set carries it: a chart in `charts` may have `sig_tree`, and the file has `"sig_folders": true` (format version stays 1). A build before drops both; a set from before
  says nothing and its load leaves the project's folders (those of the signals still in the chart). The answer to loading says "its signals in their folders".
- In a chart's tile of the Live list a heading button before a folder's first signal: its name, how many signals, a caret - a tap folds it, the project's fold (`open`), so on
  every device; a folded folder's signals have no rows. The signals are a step in for each folder (10 px on the desktop, `--ph-3` on a phone and a tablet), one more under a
  shared axis's row; a heading is a finger high on touch (`--ph-tap`) and ends at the tile's edge (`tools/phone_check.py`, state `list-sigfolders`). `js/070`
  `listSigFolderHead` and `renderSignalList` (`sfListPlan`), `js/106-sig-folders.js` (new, pure), `css/040`, `css/130`. With no folder in a chart nothing changes. The folders are
  made, moved and deleted in the Engineering tree only: the phone shows and folds them.

## 2026-12-05 — the Signals table's views come back as they were left (shared `ui/js/120-sigtable.js`, `ui/js/130-tree.js`, `ui/js/105-engineering.js`: install with the next payload)

The owner's bug, build 1067 ("when i switch between group/chart/list i lose the group view"): after a trip to another view and back to One list the folders were gone, a flat list of
numbered rows. The Engineering bar's One list called `sigGrouped(false)` (the folders off, `sig_grouped` in localStorage) every time it was pressed; no view touches the folders now -
only `sigGrouped`, from More > Folders in One list. The three views have ONE setter, `sigViewSet("chart" | "list" | "tree")` in js/120 (`sigByChart(on)` and the page's own
`#sig-view .sview` buttons call it, `sigViewNow()` says which is in force), which also keeps the table's scroll per view while it is away (`sigViewScroll`, this page's memory,
not stored) and puts it back on return. The keys are as they were (`sig_by_chart`, `sig_tree`). Nothing for the phone to do but install the payload; a browser that pressed the old
button keeps `sig_grouped` = "0": More > Folders in One list > On, once.

## 2026-12-05 — groundwork for several PLCs at once: a key can name its PLC, the frames gain keys, nothing changes on screen (shared `app/signalkey.py`, `app/links.py`, `app/state.py`, `app/clock.py`, `ui/js/016-sigkey.js`: install with the next payload)

Nothing to do but install the payload: BEGIA still reads one PLC at a time and no screen changes (docs/MULTI-PLC-DESIGN.md; the owner said go on its steps 0 to 5). What the
phone's page and its own copy of the app can now meet, all additive: the `status` frame has `links` (an entry for each link on air - one while the first is the only one; its
other keys are the first link's, as before, `state` the worst of the links); the `connections` frame's rows have `id` (made once for every saved connection) and `on_air`;
a signal's key may start `@<id>:` (only when a PLC is joined beside the first - nothing on the phone does that yet - and then every key the page keeps, `series`, `backfill`,
`missing`, `unsubscribed`, is that key); a new script `js/016-sigkey.js` (`sigKeySplit`, `sigKeyConn`, `sigKeyNative`, `sigKeyJoin`; no page calls them yet). The payload gains
two modules, `app/signalkey.py` and `app/links.py` - the builder walks `app/`, nothing to list. A trial start and the trigger's Arm answer 409 with "recording and triggering from
more than one PLC at once is not built yet - disconnect the extra PLC first" while two PLCs are joined, which only the join route can do.

## 2026-12-05 — the start and the stop conditions are rows, an AND or OR on every row (shared `ui/js/060-setup.js`, `ui/index.html`, `ui/css/040`, `ui/js/070`; `app/config.py`, `app/recording/trigger.py`, `app/state.py`: install with the next payload)

The owner's later list (L7). `PUT /api/trigger` and the trigger frame carry new keys; everything an older page sends still works. Start: `group` (the first condition's, beside
`signal` / `op` / `value`) and `group` on each of `more` - 0 for a rule `join` can say (all AND: `join: "all"`, all OR: `join: "any"`, as always), 1, 2, ... on EVERY row for AND and OR
mixed (the rule is any of the groups, each all of its own; an older build reserved the key and refuses to arm it). Stop: `stop_text`, `stop_part`, `stop_group`, `stop_join`
(`all` / `any`) and `stop_more` [{signal, op, value, text, part, group}] beside `stop_signal` / `stop_op` / `stop_value`; the stop of "when" is stored `stop_mode: "rule"` once it
has several rows or groups (the server writes it: send "signal"; an older build refuses the unknown word), up to 8 rows, strings allowed. The trigger frame has `groups`
(places in `now`), `stop_join`, `stop_conditions`, `stop_now`, `stop_now_of`. In the page: the rows of `#trig-conds` and `#trig-stopconds` are the same markup (`.trig-cond`, its
joiner `.trig-cond-join`), `#trig-join` and its words are gone, the comparison's list shows signs for a number or a BOOL and words for a string (the values sent are the six ops and
"contains" as `==` with `part`, as before). Nothing else for the phone to do but install the payload: the Setup card is the same markup and takes the same classes. The
Engineering look's rules for the rows are in the grid's own, `css/115` (each row has its own AND / OR select there; the "and" / "or" the grid drew between rows is gone).

## 2026-12-05 — an array's elements stand under one parent in the Signals table and the Analysis palette (shared `ui/js/120-sigtable.js`, `ui/js/130-tree.js`, `ui/js/220-analysis-chart.js`, `ui/js/210-analysis.js`, `ui/js/105-engineering.js`, `ui/css/100-ui-pass.css`, `ui/css/080-modules.css`: install with the next payload)

The owner's later list (L8, "group arrays": one parent per array). The folders an add of a whole array makes (`Valves[1]` ... `Valves[50]`, the server's `element_folder`) are drawn under ONE
header row, `Valves`, shut until opened: a `tr.sig-group.sig-arr` with a fold, one tick (every signal of its elements, one `PATCH /api/signals/bulk`) and a count, with no `data-group`, and
`sigTableGrip` leaves `.sig-arr` out of its drop targets (a drop on a `sig-group` is where a signal goes). Two or more elements of an array gather (`sigArrayPlan`, `sigRunArrays`; a folder of the
array's own name, a single element and every other folder keep the old flat look); each element stays a folder - its name, fold and signals - as a `tr.sig-group.in-array` labelled with its index
(`[3]`; the whole name in its tooltip; typed over with another index it stays in the array, with anything else it is a folder of that name). Nothing is stored or sent: a signal's `group` is still
`Valves[3]`, the parent's fold is the page's own (`sig_arrays_opened`, localStorage). The Analysis / Review palette draws the same plan over its folder headings (js/220 `buildPalette`: `.an-pal-arr`, and
`.an-pal-elem` for an element, whose fold is the folder's own `sigGroupFolded`; the parent's tick asks first past a hundred, `palSetBranch`); a trial's `groupsOf()` carries `folders: true` for it. The
Engineering look's Project tree (js/105 `engTreeArrays`, the model only) gathers a block's signals by the array in their names - the phone has no such tree. Nothing else for the phone to do but install
the payload: its Signals page and its Analyse list are the same table and palette, and css/120's and css/130's `:has(input[type="checkbox"])` touch rows hold for the new headings.

## 2026-12-05 — the chart's right-click / long-press menu has "Its axes list…" (shared `ui/js/055-ctxmenu.js`: install with the next payload)

W7 of the owner's later list: a standing way back to a chart's axes list. `paneMenu` (js/055: a chart's right-click or long-press menu, a chart header's) gets an item "Its axes list…" -
`openChartAxes(paneNo)` (js/180: List chosen first where another way is, the list opened) - after the Y axes items and before "Axes shown…", for a chart that draws numbers. Nothing else
changes; the item is in the long-press menu of a phone's chart as well.

## 2026-12-05 — AI conversations archived with a trial, and the AI's comments in the Ctrl+Shift box (shared `ui/` and `app/`: new `js/118-aiarchive.js`, `js/114`, `js/170`, `js/220`, `js/240`, `css/140-late.css`, `index.html`; four new routes: install with the next payload)

The owner's later list (L6). New on the server: `app/recording/ai_archive.py` keeps `<trials>\ai\<sha256>.json` beside a trial (a layer by the hash of the trial
file, like marks and calculated signals: never in the trial, a delete takes it, a backup carries it as `<name>.db.ai.json`) and `POST /api/assistant/archive`
{id, file} (the only thing that keeps anything: the Archive button), `GET /api/assistant/archive?file=&whole=0|1`, `GET /api/assistant/archive/{id}?file=` and
`DELETE /api/assistant/archive/{id}?file=`. All four are behind the assistant beta's gate: the beta open, on this PC (loopback, Windows) - a phone gets the
gate's refusal, and the page shows nothing of it. `js/118` is the AI panel's bar (Archive, Archived (n), the list and a conversation read over the live one) and
the "The AI, about here" part of the Ctrl+Shift box (js/170 `outsideTooltipPlugin` gained the option `extra(u, idx)`, used only by js/220 `anChartBuild`, drawn only
with Ctrl+Shift held; a click on one of its comments goes through `aiAboutClick`). Nothing in a phone's flows changes. If the phone ever gets the AI panel: the box's
part reads stored text only and must never ask for an answer to be drawn.

## 2026-12-05 — the Line choice has a fourth state, "Each signal's own", and overrides each signal's own Between samples (shared `ui/`: `js/070`, `js/100`, `js/110`, `index.html`: install with the next payload)

The owner's later list (W3). `drawMode` (js/100, kept as `draw_mode`) is `"own"` (new, the start state), `"linear"`, `"stepped"` or `"smooth"`; Options' `#draw-sel`
has the new first option, "Each signal's own", and its words (`OPT_LINE_WORDS`). New `drawHowOf(sig)` (js/070) says how a trace is drawn - `"steps"`, `"line"` or
`"smooth"`: under Linear, Stepped and Smooth every number is drawn so whatever its own `between` says; a BOOL, a string and a parameter keep their own; `"own"` leaves it to
the signal, as before. `pathOf` and `drawnAsLine` go through it; `pathFor` (js/100) is just the two shapes now (the choice between them moved out of it), so a caller that
read the global through `pathFor(false)` must ask `drawHowOf` instead. A `draw_mode` of `"linear"` kept on a device before this build, with no `draw_mode_v2` flag, reads as
`"own"` once (Linear was the start state before; it did not override). The phone's Options carries the same row; nothing else to do on the phone's side.

## 2026-12-05 — derivative(x) is the slope between x's last two changes (shared `app/calc.py`, `ui/js/075-calc.js`, `ui/js/076-calc-ui.js`, `tests/vectors/calc.json`: install with the next payload)

The owner's later list (L5): a stepped base gave a one-step spike at each change and 0 between. `derivative(x)` = the slope between the last two CHANGES of x (a
step where x differs from the step before; the first step of a run of good steps is the first of them), held until the next change, 0 while nothing has changed
and once x has held longer than 3 x the interval between its last two changes; a gap gives itself, the step after it the gap before it, and the next step starts
the base again; a base that changes at every step gives (x[i] - x[i-1]) / dt as before. `calcHistoryMs` (js/075) and `history_ms` (app/calc.py) now say "from the start
of the data" for a derivative as for an integral (the offset of a step is gone), and Live's tail carries its two changes on as it carries an integral's total
(`carry.at`, js/075). `tests/vectors/calc.json` has five new cases: if the phone ever has an evaluator of its own, it must run them. Nothing else for the phone to do
but install the payload.

## 2026-12-05 — the Trial name box has BEGIA's own list of earlier names, and the browser's is off (shared `ui/`: `index.html`, new `js/231-name-suggest.js`, `css/140-late.css`: install with the next payload)

The owner: the list under the trial name "does not fit the theme" - it was the browser's own autofill list. `#trial-name` has `autocomplete="off"` now and the
page draws a list of its own as its menus are drawn (`.ctx-menu`): the names the Trials list holds (`lastTrials`, newest first, each once, the ones that hold
what is typed), under the box - or above it where there is more room above, which a phone's trial bar at the foot of the screen will use. Down/Up/Enter/Esc
and a tap work; a name taken fires an `input` event on the box as typed text would, so the next trial's file name (js/230) follows. Nothing to do on the
phone's side; the box and its list are the page's.

## 2026-12-05 — a click on an axis or a chart's header greys out the other signals in a trial's Panes and in Combined (shared `ui/`: new `js/246-axis-focus.js`, `js/170`, `js/220`, `js/240`, `index.html`: install with the next payload; a mouse or a pen only)

The owner's later list (L9). `axisPickPlugin` (js/170) takes a plain left click on a Y axis's column of a chart that asks for it (`opts.axisFocus` of `anChartBuild`:
a trial's Panes charts and Combined/Analyse) and calls `axisFocusPick(u, key)` (js/246); a click on a Panes chart's header (its `.ph-chart` title or the empty line)
calls `axisFocusChart(id)`. The look is the series' `alpha`/`width` - `holdTraces` for the picked axis's chart (as Live's picked signals), the new `dimTraces(u, true)` for the other
charts - repainted by `axisFocusPaint()` after any chart of the view is built again; Esc, the same click again, another trial or the viewer closing let go. A finger on an
axis keeps panning and zooming it (no click is made of a touch there): nothing for the phone to do but install; if it wants the same on touch, `axisFocusPick` is the one
call. `axisNamePlugin(namesOf, focus)` takes the click's hint (a mouse only: `(pointer: fine)`).

## 2026-12-05 — a chart header's readouts are fitted without taking the "+N" out and making it again (shared `ui/js/180-panes.js`: install with the next payload)

`engFitStrip` (the Engineering look's headers and the tablet's) measured the readouts with the "+N" button in the strip, so it took the old one out and made a
new one at every fit - two changes of the page a fit, about three a second over a chart's readouts. It now measures the readouts first, makes a "+N" only
when something is cut, keeps the one that is there across fits, and leaves a strip alone while it is not drawn (a ResizeObserver fits it when it is shown).
What you see is the same; a phone's own header is not this function. Nothing to do on the phone's side.

## 2026-12-05 — the Live list's drawer holds its shape on a phone and a tablet (shared `ui/`: install with the next payload)

tools/phone_check.py opens the drawer now (state "drawer"). Fixed in css/130-tablet.css: a tablet's tile header has the phone's shape (`.pt-head
.pt-shade` and `.pt-head .pt-count-w` hidden on `data-device="tablet"`: the fill switch is in the tile's menu, the count the number alone); under a
finger the header has no right padding (the ✕ ends at the tile's edge) and its buttons and name field are one height (`align-self: stretch`); a tablet's
card heading wraps (`.card h2`), and a string reading's minimum width is capped at its row (`min(var(--wide), 100%)`). ui/index.html: the Live list's
Tree and menu buttons are inside one `<span class="h2-tools">` (their ids are the same; `display: contents` on a desktop, a pair at the right under a
finger). Nothing for the phone to do but install: no route, no payload.

## 2026-12-05 — a Combined chart made again keeps its joined axes (shared `ui/`: install with the next payload; the phone's Combined is the same code)

js/210 `anStash()` kept a Combined chart's keys, hidden, markers, side and yZoom - not `link`, the map of who shares whose axis - and `openCombined()`
read `prev.link` all the same: `undefined`. So every time Analyse's chart or a trial's Combined chart was made again - a calculated signal added,
changed or removed (js/242 `trialCalcRedraw`), Panes and back, Analyse left and entered, the next trial - it came up with no map: every join
gone, and a join made afterwards threw (`analysis.link.set`) or did nothing (`anRegroupJoin`: no map). `anStash` holds `link` now, and
`openCombined` gives the new chart `anLinkKept(prev.link, the keys on it)` (js/220): the joins between the signals that are on it, a chain followed
to its end, a group whose lead was taken out kept together under the first of its members, never `undefined`. Live's charts (`monLink`, the
project's) and a trial's Panes (`trial_axes:<file>`) keep their joins elsewhere and were not affected. Nothing for the phone to do but install: no
route, no payload.

## 2026-12-05 — a flat signal is centred on its axis (shared `ui/`: install with the next payload; the phone draws it the same)

js/170 `easedRange(key, lo, hi)`, the one place Live's panes (js/180 rangeFor), Analyse's chart and a trial's charts (js/220 anChartBuild) take their
automatic Y range from: a zero range (every value equal, or one reading in view) was made `[v, v + 1]` - the line on the bottom of its axis - and is
`[v - 0.5, v + 0.5]` now (then the 0.4%-of-size floor widens it, still centred). A typed or zoomed range is returned before it is asked. Nothing for
the phone to do but install: no route, no payload.

## 2026-12-04 — the Live list draws the charts' folders as headings; ordering the charts goes through the tree (shared `ui/` and `app/`: install with the next payload)

The owner: "i need folders inside folders". The classic look's Live list - the phone's and the tablet's too, they share it - shows them now:

- Before the tiles of each folder a heading button: the folder's name and the number of charts with a tile in it. A tap folds or unfolds it - the project's
  fold (`open` in `chart_tree`), the one the Engineering tree has, so it holds on every device. A folded folder has no tile and no rows in the list (the charts
  keep their plot). On the desktop a tile is a step in for each folder it is in (10 px a level, four at most). On a phone and a tablet it is NOT moved in - its
  header's 44 px buttons fill the drawer to the pixel, and moved in the buttons were cut at the tile's edge (`tools/phone_check.py`, state `list-folders`) - a rule
  down its left side shows the levels (3 px each, two at most), and the heading moves in 6 px a level; a heading is a finger high (`--ph-tap`). With no
  folder in the project nothing changes. `js/070` `listFolderHead`, `listTiles`; `js/104` `cfListPlan`; `css/040`, `css/130`.
- Move up / Move down in a chart's menu (a long press on a tile's header, the chart's `#n` menu): with folders in the project, one place among the things in the
  chart's own folder (`js/105` `engChartStep`; none past either end); with none, one place in the line as before. A chart dragged by its grip (not on a phone) or by
  its `#n` goes next to the chart it is dropped on, in that chart's folder. All of it is a move in the tree now (`engChartTreeBeside`), so `PUT /api/chart-tree` writes
  the order; before, these wrote each chart's `order` alone (`PUT /api/pane`) and left the tree behind. A client that orders charts on its own should change the
  tree, not `order`: the next change of the tree derives `order` back from it.
- Loading a signal set saved before folders (`POST /api/signalsets/load`, no `folders` in it): with folders in the project the tree keeps the charts' order - the set's
  own `order` is not applied, and the answer's `note` says "the charts keep the order of the project's folders" when the set says its axes; with none, the tree is
  rebuilt from the set's order. Every page then gets a `chart_tree` frame `{ chart_tree, panes }` after the `panes` frame.

## 2026-12-05 — a scrolled column or list keeps its place when it is drawn again (shared `ui/`: install with the next payload; the phone's columns are the same code)

js/010 has `scrollMark(root)` (where `root` and the places in it that are scrolled stand, found again by id or by tag and first class), `scrollBack(root,
marks)` (puts them back at once and as the page settles - the next frame, the drawing's own timers, a tenth of a second on - with the browser's scroll
anchoring off meanwhile and a place the user moves left alone) and `scrollKept(root, draw)`. Used by js/180 `buildCharts` (Live's column; not under the
Engineering look's slots), js/240 `buildTrialCharts` (the same trial drawn again; `chartsEl._drawn` says what the column holds, js/170 `clearCharts`
empties it), js/220 `buildAnalysisChart` and js/210 `showReviewSub("combined")` (Analyse's and Combined's view, drawn whole), the axes list
(`renderAxesList`) and a trial's marks and calculated signals windows. A phone or a tablet keeps its Live column and its palettes where they were when
a chart is joined, folded or redrawn. Nothing for the phone to do but install: no route, no payload. tools/scroll_check.py (in the suite) is the check.

## 2026-12-04 — signal sets and trial files carry the charts' folders (`app/`: install with the next payload)

The folders of the Project tree (the entry below) reach two files; nothing to do on the phone:

- A signal set (`.signalSet`, format version stays 1): the document has `"folders": true` and each chart in `charts` may have `"path": ["Hydraulics", "Axes"]` (the
  folder names from the top). A build before drops both (its chart check keeps what it knows); a set from before has neither, and its load leaves the folders as they are.
- A trial file: `charts` has a LAST column `folder TEXT` - the same names as a JSON list, `''` at the top level. A reader that names its columns (every build before,
  the phone's payload) never sees it; `trial_data`'s `charts` are `{pane, name, ord}` as before - the folders are recorded now and shown later.

## 2026-12-04 — the charts' folders, in the project (shared `ui/` and `app/`: install with the next payload)

The owner: "i need folders inside folders". The Engineering look's Project tree has them; nothing on the phone changes but the order of its charts:

- `config.json` has a new top-level key `chart_tree` (`app/chart_tree.py`): `{ "v": 1, "items": [ { "folder", "name", "open", "items": [...] }, { "chart": n } ] }`,
  nested, in the tree's order; a build before keeps it (AppConfig is extra=allow) and ignores it. `PUT /api/chart-tree { items, note }` checks it against the
  charts that exist (unknown or doubled charts dropped, ids and names made, twenty levels at most) and answers `{ chart_tree, panes }`.
- Every change rewrites the charts' `panes[n].order` from the tree's order - what the phone, a trial's charts table and a signal set already read - and tells every
  page with a `chart_tree` frame `{ chart_tree, panes }`; the init frame has `chart_tree` too. A page that does not know the frame ignores it (handleMsg has no else).
- js/104-chart-folders.js (new, pure) and js/105 (the tree, the menus, the drag). The classic look's Live list, the phone's too, draws them as headings (the entry above).

## 2026-12-03 — a chart can be saved as a picture: "Save picture (PNG)" in the chart's menu (shared `js/170`, `js/055`, `js/220`, `js/241`)

`chartPictureCanvas(u, meta)` (js/170) puts a band - title, what it is of and when, each signal's swatch, name and unit - over a chart's own canvas;
Live's pane menu, a trial pane's menu and the Combined chart's menu offer it (a long press on a phone opens them). It saves through an `<a download>`
click, as the Engineering toolbar's button did: NOT checked in the Android shell's WebView - if the shell does not take a download from a page,
this item does nothing there (the toast says the picture could not be saved only when the canvas fails).

## 2026-12-03 — a trial's charts write their own time axis; the pinned strip is gone while a trial is open (shared `js/170`, `js/180`, `js/220`, `js/240`: install with the next payload)

The phone shows trials, so it gets this: each chart (Panes) and the Combined chart draws its time under its plot (`trialTimeAxis`, js/170),
on its own x scale - on a phone ONE line (the seconds; the clock was never room there), ticks as the plot's width lets them. The pinned
`#time-ruler` is hidden for a trial (`showRuler(false)`); Live and Analyse's Live view are as they were. A chart is made 46 px taller
(`trialChartH`) for the axis. No route, no payload field.

## 2026-12-04 — the page lets go of a chart that has left it (shared `ui/`: install with the next payload)

Memory, not looks: every Panes -> Combined -> Panes trip in a trial (and Combined on the phone, which is the same code) left the
Combined chart alive for the life of the page - its canvases, palette and the data joined for it - held by `scaledPanels` (js/100: the
panels that follow the text size) and by the torn-down `analysis` object. Changed in the shared files:

- js/100: `scaledPanels` entries carry their panel (`apply.panel`); `dropScaledPanels()` takes out those whose panel is off the page.
- js/200 `makeResizable` calls it before it registers a scaled panel; js/210 `teardownCombined` calls it after the page is cleared
  and sets `analysis.chartDiv` and `analysis.tableEl` to null (both are checked for null where they are read).
- js/170 `clearCharts` empties `readRateEls` (js/180) - Live's header rates held the dead Live charts while a trial was open.
- Nothing for the phone to do: no route, no payload, nothing on screen. `tools/page_memory_check.py` (a dev copy and Edge on a PC)
  counts it; a phone WebView would show the same growth by what it keeps, now flat.

## 2026-12-04 — Analyse opened while Live is held draws its window (shared `ui/`: install with the next payload; the phone shows Analyse)

The owner's bug on a PC ("i have analyze open but it doesnt show anything"), the same on a phone: with Live held (the Live button off), a new
Analyse chart had no x window - a new uPlot's x scale is empty, js/220 `updateAnalysis` only set one while Live followed - so it drew no curve
and its Y axes ranged on single values. `updateAnalysis` now gives a chart of a following source that is held and has no window the last
`analysisWin || windowSec` seconds up to the newest reading (`anNewest`). Nothing for the phone to do but install: no route, no payload.

## 2026-12-03 — combining axes in a trial: a signal's menu lists the axes to share with (shared `ui/`: install with the next payload; the phone gets it by a hold)

The owner: "allow me to combine axes in trials". Dragging an axis onto another already worked on a PC (the join kept with the trial in
`localStorage` `trial_axes:<file>`), but a phone does not drag axes, and the menu had one entry that opened a box. What the shared files now do:

- js/243 `trialAxisMenuItems(st, sig, redraw)`: a trial chip's menu (a hold, on the phone) lists each other axis of the chart - up to six - as
  "Same axis as <the signals on it>", one tap (`anRegroupMove`, js/220); with more, Share an axis with… (the box) as before; Own axis for a
  shared one. js/240 calls it in place of `anAxisMenuItems`; Analyse's chart menu is unchanged. A digital signal and a string have none.
- js/070 `AXIS_GROUP_WORDS.same` / `.dragHint`; js/170 `axisNamePlugin` draws a row `{hint: true}` as a line of words, js/220 adds it under an
  axis's names - only where an axis can be dragged and a mouse can drag it (`(pointer: fine)`), so a phone never shows the hint.

## 2026-12-03 — a signal's colour dot is its colour picker in a chart's readouts (shared `js/070`, `js/180`: nothing for the phone)

`dotPicker(host, sig)` (js/070) puts an invisible colour input over a dot; the Engineering look's tree and Signal table use it and so does
a chart's readout and Analyse's signal list (js/220 anSetColor) - on a desktop only (`data-device="desktop"`): a phone's or tablet's rows and readouts keep their own taps and 44 px
targets (tools/phone_check.py found the picker's 16 px wide). Nothing the phone or tablet shows changes.

## 2026-12-04 — a signal moved to another chart in a trial, for viewing (shared `ui/`: install with the next payload; the phone does it by a hold)

The owner: "allow me to move signals between panes". What the shared files now do - nothing is written to the trial file, nothing on the server:

- js/243 `trialMoveMenuItems(d, sig, every)`: any signal's menu in a trial (a hold, on the phone; every chip has one now - a digital signal, a string and
  a parameter too) has Move to chart - a row of choices: the other charts by title (cut at 18 characters), New chart (named Chart N) - and, once
  something is moved, Charts as recorded. A mouse can also drag a signal's name onto another chart (`trialMoveWirePane`; a finger has the menu).
- The moves are kept with the trial in this browser: `localStorage` `trial_moves:<file>` = `{moves: {signal id: chart key}, news: {"n:<N>": title}}`,
  next to `trial_axes:<file>`, `trial_order:<file>`. They are applied in js/240 `trialChartGroups(d, today, recorded)` - the one place the charts are
  read from - so the hover box, Combined's groups (js/220 palTrialGroups), the AI's scope and its report, and the compare trial follow.
- Nothing for the phone to do but install: no route, no payload.

## 2026-12-03 — a trial's pane header: the signals as chips on one line, "+N" for the rest, the figures on a tap (shared `ui/`: install with the next payload; the phone and the tablet show it)

The owner, 975 (a trial open in Panes): a pane of five signals had a header of five lines - each signal's whole name, all starting with the
same device prefix, and "min, max, avg" after it - about 150 px over a plot of 165. A trial's pane header is now the chart's title and its
signals as chips (a swatch and the name), and what the phone and the tablet do with it:

- js/243 (new) fits the chips: `trialFitHeads()` after the charts are built (js/240) and on every resize (js/190 `resizeCharts`). One line
  while they fit; a second at the most; past that the chips that did not fit are cut and said as "+N" - a tap lists them, one to a row
  (a finger's height; `.th-over-list`, closed by a tap elsewhere, Esc or a scroll). A chip's least is the swatch, a numeric parameter's DEC
  button (a finger's width here) and five em of name - so the name of a parameter is not left a few pixels. A name is cut at its START
  (`…Instance.DataHMI.PV`), as before; the whole name, its unit and min, max, average are one TAP on the name away (`trialTipShow`: a box
  under the chip, gone on a tap elsewhere), and in the chip's hold menu (its head carries them). Strings and parameters have no figures.
- css/130 gives a chip ONE line on every touch screen (`flex-wrap: nowrap`: it wrapped a parameter's DEC button under the name and the chip
  was 90 px tall) and css/120 sets no `display` on it (it outranked `.cut`, so every chip the fit had cut was drawn again: a 16-signal
  pane's header was 724 px tall on the A17 until `tools/phone_check.py` was taught to look - states `trial-many`, `trial-many-list`, kind
  `header`). Measured on the A17's size (384 x 832) at 115% and 200% text and on the tablet's 800 x 1280: every header 48-100 px (phone),
  50-96 px (tablet), the lists inside the screen.
- The "+N" list is placed inside the window (js/243 `openTrialHeadList`: under its button, over it when there is more room there, else as tall as
  the room and scrolling): at 200% text on the A17 an 18-signal list ran off the bottom of the screen - found once `tools/phone_check.py`
  waited for a trial's opening before it clicked "+N" (below).
- A new bar button, Numbers (`#vb-numbers`, off at first, kept in `localStorage` `trial_numbers`): each pane's min, max and average as a
  table under its header, for all panes; a pane of hundreds of signals scrolls its table (11.5 em), it does not push the chart away.
- Nothing for the phone to do but install: no route, no payload (a trial's chip has no `.stats` element any more - its figures are the tip's).
## 2026-12-03 — Trials is a module of its own: Analyzer / I/O check / Trials (shared `ui/`: install with the next payload)

The module's name stays `review` (the Trials tab, `#/trials`, the phone's `[data-mod="review"]` rules, the shell's `noteModule`), so the
shell, the watch and the phone's pages see nothing renamed. What the phone gets with the shared files:

- The top bar's ONE suite button goes round three: AN, I/O, TR (a tap goes to the next; its `aria-label` says which). The rail and the
  tablet's switch have three buttons, the pill in thirds.
- Trials is its own suite (`data-suite="trials"`): no Setup tab there (a trial is read with no PLC; the `c` key and the connection chip go to
  the analyzer's Setup), and no link banner on its page. A phone still opens no trial file of its own (the PC's Open box); it follows the PC's
  project and its list. The front door's Open trial file… and Recent files are the PC's page only.
- The Close cross of a trial goes back to the Trials list - on a phone it always did; every device does now. `markModule` keeps the suite with
  the module (a trial opened from Live takes the page to Trials).
- Nothing for the shell to do: no route the phone calls changed (`GET /api/trials/opened` has a `recent` list, empty off the PC).

## 2026-12-03 — the One chart: the axes selected in several charts drawn as one (shared `ui/`: install with the next payload; the phone never shows it)

The Engineering look's desktop Live only (js/105 `engOneChart` asks for it where the tree's selection spans charts - `engSelNow`
is null on a phone, so a phone never builds it). What the shared files now do:

- js/070: `ONE_CHART` (-3) is a chart number no chart has; `axisGroupsCfgOf(list)` is the settings of every chart a list of signals
  is in - a chart's own list answers its chart's, as `axisGroupsCfg(pane)` did; `axisModeOf` answers List for a list that spans
  charts; `monPlan` asks the unit rule per chart for such a list; `paneLabel(ONE_CHART)` is "3+4". Nothing changes for a chart's own list.
- js/180: `savePane(ONE_CHART)` writes nothing; `buildCharts` makes ONE entry of the selected charts' signals when the switch is on
  (the signals keep their chart); `panesNow()` is 1 for it; `foldHeld(ONE_CHART)` is true; `oneAxisTexts` tells two axes that read the
  same apart by their chart. The group's range and unit are read from `axisGroupsCfgOf(sigs)` now (the same object for a chart's own).
- Nothing for the phone to do: no route, no payload.

## 2026-12-04 — an L / R for a signal alone on its Y axis (shared `ui/`: install with the next payload)

The owner: "i need L/R selector for single signals if they use own axis". Shared files, nothing on a route or in a payload:

- js/070: `axisSideRows(paneSigs)` - { side, own } by signal for a chart (own: the only trace on its scale); `axisSideSet(sig, paneSigs, side)` -
  the one write (a group's side to the group, else on the first trace of its scale: what the Live list's L and R write).
- js/105 (the Engineering look: tree rows, the Signals table's Axis cell, Properties' Y axis); js/180: a chart of ONE signal has the
  header's L / R too (`ph-side`, it was only where a chart held more than one - the phone's and the classic look's header shows it now).
- js/210 `anAxisSide / anAxisSideSet / anAxisOwn` and js/220's list: a signal on a shared axis says the axis's side (the leader's), one
  letter for all, a move takes them all; js/240: a trial's header has the L / R for a signal alone, kept per trial and chart in the
  browser's storage (`trial_axis_sides:<file>`).
- Nothing for the phone to do but install: a chart of one signal now shows the L or R in its header on the phone as in a chart of several.

## 2026-12-02 — the addresses BEGIA gives a phone are the PC's as they are now (the server, `app/`: install with the next payload)

The owner's bug report 5 (S23): "I found Belgia on physical adapter address but I'm on wifi that's in another range". The
`https` list in the answer to "BEGIA?" (and Options' list) was made once, when the PC started.

- The answer now lists the PC's addresses as they are WHEN ASKED: an adapter with a default gateway first (lowest interface
  metric first - where a phone's WiFi most likely is), then those without one, link-local (169.254.x.x) last, loopback never;
  no adapter name is used. `GET /api/sharing` has `addresses` and `address_rows` ([{url, ip, network: "192.168.7.x", gateway,
  first, linklocal}]); `/api/hosting` has `lan` and `lan_rows`.
- The shell needs no change: it already picks the address on the phone's own subnet ("best", js/160); with the fresh list one
  of them is. Two things to keep doing: try the answer's other addresses in order if its pick does not answer, and ask
  "BEGIA?" again after the phone's network changes instead of reusing an address from an earlier answer.
- The HTTPS certificate follows the PC's addresses: when one appears after start the leaf is reissued from the SAME CA and
  loaded into the running server within ~10 s (app/net/certfollow.py). The CA never changes - a phone that trusts it needs
  nothing new; a phone that checks the host name against the leaf will accept the new address once it is named.

## 2026-12-03 — the charts box says what the centre shows; a chart alone or held open has no fold to click (shared `ui/`: install with the next payload)

The owner (Engineering look, 948): "the number of panes has to be consistent with number of panes seen. selected axes dont
show correctly." The charts' files are the phone's too, so what the page now does:

- js/180 `panesNow()` is the number of charts the centre draws - 1 for a chart alone (`maximizedPane`), as many as the
  charts the Engineering look's selection is in (js/105 `engSelNow`, desktop Live only: no phone), else the operator's
  number. A phone answers the operator's number as before (its own count is the chip, `phonePanes`); `paintPanesN()`
  repaints the desktop's `#panes-n` after every Live build (hidden on the phone). `setPanesPerPage` leaves a chart shown
  alone before it builds (the box did nothing then).
- js/180 `foldCaret(paneNo, folded)` is the one fold caret - a chart's header, and the strings chart's (js/185
  `stepsHead`). A chart shown alone - on a phone, the sideways screen's chart (js/190 maximizes one there) - or held open
  by the selection gets a quiet caret (`.pane-fold.held`, `aria-disabled`, a tooltip that says why) and `setFolded` saves
  nothing for it: it saved a fold that showed nothing, and the chart came back folded later. The chart's menu greys
  Collapse chart for it. The tap target (css/120, css/130) is unchanged.
- Nothing for the phone to do: no route, no payload.

## 2026-12-02 — a trial's timeline and marks: the pinned ruler follows the chart on screen, the marks are named (shared `ui/`: install with the next payload)

The owner (Engineering look, 940): "in trials i don't see the created marks. i also can't see trial's timeline". Found
with a 262 s trial in both desktop looks; the viewer's files are the phone's too, so what the page now does:

- The pinned ruler (js/180) is the time axis of every trial chart. It kept the whole trial's window while the Combined
  chart showed a minute of it (a programmatic zoom - a time link of an AI answer - was never carried to it): the Combined
  chart's setScale hook (js/220 anChartBuild, option `rulerSync`) now syncs it while Combined or Analyse is on screen, and
  `applyXRange` leaves it alone while they are (Panes' charts are built but hidden then). A trial's ruler labels
  (`rulerTrial`, `trialRulerValues`) are seconds from its start, the pre-trigger negative, with the clock under them - a
  phone's stays one line, the seconds, as it was.
- The operator's marks are named on their lines (js/170 `eventPlugin` takes `{ t, text }` as well as a time; js/241
  `trialMarkList`; the viewer's and Combined's `marks()` return them). Combined's `marks()` (js/210) is the operator's
  events ONLY: it also returned every string change - 160 in one trial - drawn as the same red dashed lines, so a trial's
  three marks drowned; the changes stay the faint step guides, as in Panes. The event plugin is always there for a source
  with `marks` (a mark added to a trial that had none is drawn).
- Nothing for the phone to do: no route, no payload. The same fix would be needed in a page of its own that draws trial
  charts by other code.

## 2026-12-02 — the Ctrl+Shift box lists what its chart draws (shared `ui/`: install with the next payload)

The owner: "the ctrl+shift window showing all signals should only show the ones that are selected for the
view" (the phone's tap on the hover box opens the same list), and, asked which: "live when only 2 signals are
SELECTED, not eye on/off". One rule: a signal is listed if and only if its trace - or its lane in the strip - is
drawn in that chart and, when the chart has signals picked (held out, the others drawn faded), it is one of them.

- js/170 `ttDrawn(rows, series, held, picked)` (new, pure): `tooltipPlugin` and `outsideTooltipPlugin` drop a
  row that names a series (`row.series`, its index in `u.series`) the chart does not show; and with traces held
  out in the chart (`u._held`, set by js/180 `holdLiveSignals` from the Live list's and the tree's picks) they
  list only those and the strings picked. js/185 `stepTooltipRows` rows carry `sig`, their signal's node id.
  The phone picks no signals in Live (a pick needs Ctrl or Shift), so there the box is as before.
- A trial's chart (js/240 trialChartSteps) carries `st.rowTexts` - the strings its own strip draws - beside
  `st.texts` (the guides, an older trial's loose strings too); js/220's rows read `st.rowTexts || st.texts`;
  js/185 `trialStepRowsAt` leaves a numeric parameter out of the step rows (it is listed once, as its trace,
  as Live's box does, js/180 `!paramLine`). Before: a trial from before trials kept their charts listed its
  strings in every chart, and a numeric parameter twice.
- tools/hover_check.py + tests/py/test_hover_check.py (a real browser, Ctrl+Shift held over each chart);
  tests/js/test_hover_shown.js. Nothing to do on the phone but take the payload.

## 2026-12-02 — the History fields are greyed while a trial records (shared `ui/` and the server: install with the next payload)

The owner: "the pretrigger period that i set shouldnt be possible to change after a recording has started".

- js/060 `paintPretriggerLocks()`, called from js/230 `setRecording` beside the Recorded boxes' `paintRecordedLocks`:
  `#pretrigger` (the trial bar) and `#trig-pre` (the Start trigger, in the Record drawer) are disabled while
  `recordedLocked()` (a trial records, also while it stops); tooltip and label title "Fixed while a trial records -
  its history was taken at its start". On the phone the trial bar's own History is not shown while it records (the
  bar changes shape); the trigger's, in the Record drawer, is greyed.
- `PUT /api/trigger` refuses a changed `pretrigger_s` while a trial records: 409, "the pre-trigger is fixed at the
  trial's start - stop the trial to change it"; the form toasts it and puts the server's number back (js/060
  `pushTriggerCfg`, `trigPreServer`).
- app/recording/trigger.py `reset(start_changed, stop_changed)`: a save of the trigger form no longer drops the edge
  baselines it did not change (a stop that rose between a save and the next tick used to be swallowed).
- Nothing to do on the phone but take the payload.

## 2026-12-02 — calculated signals in a trial: added, edited and removed for ONE trial (shared `app/`, `ui/`: install with the next payload)

The owner: "add/remove/edit calculated curves in trials". A trial's own calculated signals are kept
beside the trial in a layer by the file's hash (as the marks' are) - the trial file never changes.
What the phone's page and its server see:

- Trial data (`GET /api/trials/{file}/data`) - a calculated signal has `calc_scope`: `"project"`
  (as it is), `"changed"` (a project's changed for this trial: its copy takes its place), `"trial"`
  (this trial's own, id `calc:t1`, `calc:t2`... never a project's `calc:N`); and `between`. The
  payload adds `calc_layer` (`{own, changed: [ids], hidden: [{node_id, name}], at_ms}`, null: none)
  and `calc_edit` (false for the trial still recording: its calculated signals are changed on Live).
- New routes (routes/calc.py): `GET /api/trials/{file}/calc-data` (only the calculated part: signals,
  series, stats, calc_gaps, calc_layer), `POST .../calcs/check` (`{text, key, t_ms}`: the formula
  read by THIS trial's names, and its value at t_ms), `POST .../calcs` (add), `PATCH .../calcs/{key}`
  (a trial's own, or a project's changed for this trial), `DELETE .../calcs/{key}` (an own goes; a
  project's is hidden), `POST .../calcs/{key}/show`, `POST .../calcs/{key}/project` (back to the
  project's), `DELETE .../calcs` (every change undone). Each change answers the calculated part.
- Page: js/242-trial-calc.js (new, loaded after js/241): `openTrialCalcEditor(sig|null, pane)`,
  `trialCalcEditAsk(sig)`, `trialCalcRemoveAsk(sig)` - one call each - and `trialCalcChartItems(d,
  pane)` / `trialCalcSigItems(d, sig)` (menu rows); the bar's `#vb-calc` (ƒx Calculated…) is in the
  trial's card, so a folded phone card shows it when opened. js/076: `openCalcEditor(sig, pane, ctx)`
  takes a context (the signals, the check, the preview, extra rows, the save) - none: Live's own;
  `calcCheck(text, list)`, `calcText(sig, nameOf)`, `calcPool(sig)`, `calcBetweenWords(inputs, pool)`.
  The trial's chip menu (a hold on a name on a touch screen) has Edit formula…, Remove calculated
  signal… and Add calculated signal…; Analyse's list and chart menu too. `charts[i].group` is the
  trial chart's key (js/240).
- Exports: the CSV says `| this trial only` in a calculated signal's `# calculated:` line and one
  `# calculated signals of this trial only (...)` line; the .dat channel's comment2 likewise; a
  signal hidden in the trial is not exported. The report's formula list says it too.
- tools/phone_check.py: the states `trial-calc-editor` and `trial-calc-list` (A17 and tablet sizes).
- The layer is in the project's `trials\views\<sha256>.json` on the machine that serves the page: the
  backup copies it as `<file>.view.json`. Nothing to do on the phone but take the payload.

## 2026-12-02 — Y axes: a shared axis in every mode, an axis can be left undrawn (shared `ui/` and `app/`: install with the next payload)

The owner, on 929: a pressure axis set to the right did not show (Selected), and "allow me to
select/deselect axes". Shared code, so the phone's charts get it:

- js/070 `axisLeaders`, `monPlan`: a group (signals sharing one axis) is drawn on its own scale at
  its side and range in EVERY Y axes mode (it was List only); the mode is the rule for the signals in
  no group, Normalized's 0-100 % included. `axisGroupJoin` no longer turns the chart to List; the
  toast words `toList`, `toListUnits`, `notDrawn` are gone from `AXIS_GROUP_WORDS`. The L/R buttons
  of a grouped signal set the group's side (`axisGroupSet`), in the header and the Live list.
- A scale can be left undrawn, its traces stay: `axis_groups[<its first or a signal alone>].off`
  (true only; PUT /api/pane's `axis_groups`, `AxisGroupBody.off`; a signal set carries it with its
  charts). Older clients ignore the key. js/070 `axisScales`, `axisScaleSet`, `axisOffIds`.
- js/180 `openAxesShown` (a tick list), the chart's menu item "Axes shown…" (js/055) and, on a
  right-click or long press on a Y axis, "Hide this scale".
- js/170 `axisFoldPlugin`, css/060 `.axis-fold`: a "+N" chip at a plot's top right for the axes with
  no room. A phone's budget is two columns, so it shows with three axes there: its tap opens Axes
  shown…. Look at it at large text, and give it a finger-sized box in css/120 if it is too small.
- Nothing to change in the phone's own layout files; tests/js/test_axes_every_mode.js and
  test_axes_shown_ui.js hold the plan, the word and the menus.

## 2026-12-02 — live commentary on Analyse (shared `ui/`: install with the next payload; the phone never opens it)

- ui/js/116-commentary.js is new, loaded by index.html right after js/114; css/140
  `.ai-com*`, `.ai-seg`; js/114 `aiNotice` (a button), `aiMoment` (a comment card's scope holds
  what it read) and `aiAnalyseRebuild` (Analyse's chart drawn again keeps its window - a held live
  chart came back with no traces after a moment's focus). The assistant is the PC's own on every
  route (`/api/assistant/*`: loopback, Windows, the beta unlocked), so the phone's page loads the
  file and never runs it: nothing to do but install the payload.
- Server: app/assistant/commentary.py and `/api/assistant/commentary/{preview,start,comment,more,stop}`
  (app/routes/assistant.py); `conversation.answer` and the connectors' `talk` take a `system`, a
  token cap and `one_off` (a live comment: its data not cached, its system text cached).

## 2026-12-02 — phone and tablet: the tablet on the phone's scale, a trial's header, a tag clear of its axis (shared `ui/`: install with the next payload)

- css/130-tablet.css: every size is a `--ph-*` variable now (css/120 defines
  them; tests/py/test_phone_scale.py holds the tablet's sheet too - five
  pixel sizes stay, named there). Nothing for the phone's own layout, which
  already was; a tablet's bars follow `--ph-bar-t` / `--ph-icon` (capped).
- css/100 `.cv-form { min-width: 0 }`, `.cv-row` / `.cv-two` columns
  `minmax(0, 1fr)`, `.cv-actions` wrap: Setup's connection form stays on a
  narrow screen at large text (the phone's stacked form was fine).
- css/120, css/130, js/240 `trialSigHead`: a trial's readout chip on a touch
  screen - the name in `.ph-trial-nm` (a left-to-right `.nm-run` inside, cut
  at its start with an ellipsis), its colour swatch (a tick's box, a tap
  opens the picker - it was 8x8) and ƒx on the chip's first line, a finger
  high; its figures on the next line on the phone (css/120), beside the name
  where a tablet's chip is wide (css/130). Before, the phone drew the name
  over its figures.
- css/120 `.trial-row`: no side padding on the phone, so a trial's last
  button ends where the card's own buttons do.
- css/120: `.ph-sigs.ph-2rows` columns `minmax(min-content, max-content)`,
  readouts `min-width: 7em` (was 8em): a third column that missed the strip
  by pixels gave its unit's last glyph to the edge.
- js/170 `tagClearOfEnds` / `axisNumberRows`: a value tag (`.axis-tag`) steps
  clear of the highest and lowest number of its axis. It reads uPlot's
  `axis._splits` and `_values` (the same internals the plugins already use).
- js/240 `sigStats`: "1 edge drawn" (a count of one).
- tools/phone_check.py: a recorded trial opened in Review (state
  `trial-open`), and the kind `over` (text drawn over other text in a
  chart's header - only the part that is drawn, inside its clipping
  ancestors); a trial's chart is not asked for the tablet's 160 px of plot
  under a long header (its height is its own, js/240 `trialChartH`; the 140
  floor still holds). Nothing to do on the phone but install the payload.
- css/010 `:root { color-scheme: dark }` and css/110 `color-scheme: light`
  for `daylight`, `eng-light`, `hmi`: the browser's own controls (unchecked
  boxes and radios, `<select>` lists, scrollbars) follow the theme - they were
  white on every dark theme (the Signals tab's Parameter boxes, Analyse's
  palette, Setup, Options). A WebView in the app draws them the same way.
  tests/js/test_color_scheme.js holds the light themes against THEME_META.
- **The open trial's card on the phone is one line** (`data-layout="phone"`
  only; the app's WebView is that layout): ui/index.html `#vb-len`, `#vb-fold`
  and `.vb-keep` on `#vb-title`, `#vb-len`, `#vb-fold`, `#vb-close`; js/240
  `vbFoldSet(on)` (the class `folded` on `#viewer-bar`, the chevron's
  `aria-expanded`, label and title) and one click handler on the bar - the
  folded line opens on a tap anywhere but `#vb-close`; an open card folds on a
  tap on any of its buttons, and `#vb-overlay` on `change`; `openTrial` folds
  it as a trial begins to open, `settleViewerBar(note)` opens it so a note is
  read, a Cancel puts it back (js/245 `topenBefore` / `topenUndo`);
  `paintTrialSeal` paints `#vb-len` ("21.9s" or "⚠ TRUNCATED"). css/120 hides
  all but `.vb-keep` under `.viewer-bar.folded` (`!important`: `#vb-sub` is
  shown by an id's rule). 60 px on the A17, was 256. **If the shell reads the
  card (`#vb-marks`, `#vb-report`, `#vb-seal`, `#vb-overlay`), they are in the
  DOM but `display: none` until it is opened - nothing was renamed.**
- tools/phone_check.py: the kind `native` (a checkbox, radio or select drawn
  with the browser's light scheme on a dark page) and, on a phone, the state
  `trial-card` (the card opened, besides `trial-open`, which is the line).

## 2026-12-02 — calculated signals polished (shared `ui/`: install with the next payload)

- js/070 `readSig(s)`: read from the PLC (and so recorded) - active and not
  `src: "calc"`. `recordedCount` leaves a calculated signal out of both
  numbers; js/030 the chip's rates, js/267 the home tile's "read", js/130
  the Signals tab's "reading" and js/120 a group's Read tick use it.
- js/075 `calcInfix(node)`: the editor's "Reads as" in bracketed infix
  (× ≤ ≥ ≠, and / or / not); `calcShow` stays the vectors' prefix form.
- css/140: the formula's box the theme's field (panel2, line, ink, mono).
- js/076 `calcNameCut(el, name)`: the editor's list keeps a name's last part
  whole and cuts the rest at its end (`.cut`, `.cut-head`, `.cut-tail`);
  `calcFindWords` / `calcFound`: Find by every word; a long press (finger,
  pen) toasts the whole name and puts nothing in.
- js/076 `calcGapText(sig, v, t, src)`: "none: why" for a calculated signal
  with no value at the cursor - a trial's from `calc_gaps` (t seconds from
  its start), Live's from `calcWhyAt`; the hover boxes of js/180 and js/220
  ask it (a tablet's hover box too).
- css/140 `#dlg.calc-ed`: no part shrinks (`> * { flex-shrink: 0 }`), the
  dialog scrolls and its `.dlg-btns` sticks to its foot on the panel - on the
  phone at 200% the title was cut, the Formula box a line, the lists under
  the buttons. tools/phone_check.py opens the editor (state `calc-editor`)
  and has a rule `squeezed`: a dialog part shorter than what it holds.
- js/240 `calcGapsWord(sig)`: a calculated signal's left-out steps are "with
  no value"; js/250 `L.noValue` ("no value" / "sin valor") in its Samples.

---

## 2026-12-02 — calculated signals in the report, the exports and the AI payload (shared `app/`, `ui/`: install with the next payload)

- js/070 renderSignalList (the left list, a tablet's signal cards too): a
  calculated signal's row carries `calcTag(sig)` after its name and "= " +
  `calcText(sig)` where a read signal's address is.
- js/250: a calculated row of the statistics marked "fx", each one's
  formula under them (`calcNote`, `calcLine` in both languages).
- CSV (export_csv.py): a column per calculated signal after the recorded
  ones, `# calculated: Name = formula | unit= | step_ms= - ...` above;
  .dat (export_dat.py): a channel each, `comment2` "calculated in BEGIA as
  ..., every N ms - not in the trial file". The same grid rules: last step
  held, a gap empty/NaN, blank in an outage a recorded input went quiet in.
  Both read the project's formulas through `calc_trial.project()` (set by
  routes/trials.py) - an export at stop or from a job included.
- GET /api/trials/{file}/data and /stats read them the same way now - the
  route's call to the recorder is as it was.
- AI payload (app/assistant/analysis.py `Signal.formula`): "calculated in
  BEGIA as [A] * [B] (never read from the PLC)" in its line, its gaps "steps
  it could not work out"; a trial's `calc:N` ids (viewer.calc_points), and
  Live's from the hub's histories of its inputs (copied on the loop, worked
  out in the payload's thread).

---

## 2026-12-02 — calculated signals in a trial (shared `app/`, `ui/`: install with the next payload)

- GET /api/trials/{file}/data: after the recorded signals, the project's
  calculated signals whose inputs the trial recorded (app/recording/
  calc_trial.py) - `{id: "calc:N", node_id, name, unit, rate_ms (its step),
  src: "calc", calc: {formula, inputs}, calc_why ("" or why it was not
  worked out), pane, group}`; `series["calc:N"]` (the same min/max envelope),
  `stats["calc:N"]` from every step (the average time-weighted: even steps),
  `calc_gaps["calc:N"]`: `[[first_ms, last_ms, why]]`. Worked out from every
  reading over the inputs' data, each input's between by today's choice
  while in the list; at most 2,000,000 steps (else `calc_why`). Never
  written into the file.
- GET /api/trials/{file}/stats: `ids` takes `calc:N` too (from the steps the
  view worked out, kept for a few trials).
- js/076: `calcTag(sig)` carries `data-id`; `calcTagsNow()` after each Live
  run says on each mark why it has no value now (`calcWhyNow(id)`); a
  calculated signal's store entry gets `at` - its inputs' newest arrival -
  so js/070 readingAge no longer calls it stale on S7/UDP. js/220 and js/240
  mark a trial's calculated signals (Analyse's list, a trial chart's header);
  js/240 trialColor picks by place where an id is no number.

---

## 2026-12-02 — between samples per signal (shared `app/`, `ui/`: install with the next payload)

- `SignalCfg.between`: "" (the default: a number a line, a BOOL and a
  Parameter in steps), "line", "steps"; a BOOL is always in steps. PATCH
  /api/signals and /api/signals/bulk take `between` (422 for anything else;
  422 "a BOOL is always in steps" for a BOOL's line; a selection's BOOLs
  keep their steps); not refused while a trial records. A set's rows carry it.
- js/070: `BETWEEN`, `BETWEEN_TITLES`, `betweenOf(sig)` ("line" | "steps" in
  force), `pathOf(sig)` (uPlot's path: steps stepped; a line chosen straight,
  or smooth where Options draws smooth; the default as `drawMode` says),
  `drawnAsLine(sig)`, `setSigBetween(sigs, kind)`, `betweenMenuItem(sig,
  group)`. Live (js/180), Analyse and a trial's charts (js/220
  `anBetweenSig`: today's choice while in the list) draw by `pathOf`; js/190
  holds a long silence where `drawnAsLine`.
- The evaluators (app/calc.py `held`, js/075 `calcHeld`): an input with
  `between: "line"` is the straight line between two good readings at most
  max(250 ms, 3 x its rate) apart; held past its last reading, next to a bad
  one, and across a longer silence. `calcLiveInputs` hands each input's
  `between`; `calcBetweenWords(inputs)` says it in the editor and the tooltip.
- The signal menu's row (Between samples: Line / Steps) and the Signals
  table's column come with ui/.

---

## 2026-12-02 — calculated signals: Live works out only what came (shared `ui/`: install with the next payload)

- js/076: each data frame works a calculated signal out only after its last
  final step - `calcLive` per node_id holds the formula read once, its step
  and history, `done` (ms) and the integrals' carry; the window starts at
  `done` less the formula's history, never before its first step. All of it
  again the first time, when its formula, its inputs, their rates or a
  calculated input's own whole run changed, or when Live's memory starts
  again. A step is final once every input's readings are in up to it; an
  input quiet for `CALC_LIVE.quietMs` (30 s, or ten of its periods) holds
  the others back no further. The calculated store is trimmed as js/020
  trims a read one (`CALC_LIVE.keep` 250,000, `cut` 60,000).
- js/075: `calcEvaluate(node, inputs, t0, t1, stepMs, carry)` - `carry` lets
  an integral carry on from its value and total at each step up to
  `carry.upTo` (an error with `calcNoCarry` when one is missing: all of it
  again). `calcLiveInputs(sig, fromMs)`: from fromMs on with the reading
  before it; each input says `last` (ms), up to when its readings are in.
- Measured in Edge 158: three calculated signals over 250,000 steps, 0.2 ms
  a frame (median; 0.7 ms the worst); all of it at once 330-460 ms.

---

## 2026-12-01 — calculated signals, step 1 and 2 (shared `app/`, `ui/`: install with the next payload)

- New: `app/calc.py` and `ui/js/075-calc.js` - one grammar, two evaluators,
  tested on one vector file (tests/vectors/calc.json); `ui/js/076-calc-ui.js`
  - Live's working out (`calcLiveRefresh` from each data frame), the editor
  (`openCalcEditor(sig or null, pane)`), `calcCheck(text)`, `calcTag(sig)`.
- A calculated signal is a row of the signal list: `src: "calc"`,
  `node_id: "calc:N"`, `calc: {formula: "#1 * #2", inputs: [{id, name}]}`,
  `rate_ms` its step. `cfg.polled()` and `recorded_signals` leave it out: the
  driver never subscribes it, a trial never records it. POST /api/calc
  `{node_id ("" new), name, unit, text, pane}` - the editor's text with
  [Name]s; 422 `{detail, at}` where it does not read or reads itself. Removed
  with DELETE /api/signals. The phone gets it in the signals frame; its
  readout's tag is `.calc-tag`.

---

## 2026-12-01 — a parameter drawn as a line; a line type per signal (shared `app/`, `ui/`: install with the next payload)

- `SignalCfg.line`: "" (the default: solid, a numeric parameter dashed),
  "solid", "dash", "dot", "dashdot". PATCH /api/signals and
  /api/signals/bulk take `line` (422 for anything else); not refused while a
  trial records (a way of looking, like the colour). A set's rows carry it.
- js/070: `inPlot(sig)` - what a chart's plot draws: every signal but a string
  and a BOOL marked Parameter; `paramLine(sig)` - a numeric parameter, drawn
  in its strip AND as a stepped line (`pathFor(true)`); `LINES`,
  `LINE_DASH` {dash [8,4], dot [2,3], dashdot [9,3,2,3]}, `lineOf(sig)`,
  `dashOf(sig)`, `lineSwatch(dot, kind, color)` (the swatch a 16x3 px line,
  css/060 `.dot.ln`), `setSigLine(sigs, kind)`, `lineMenuItem`.
- js/180 buildCharts: the plot's signals are `inPlot` (a numeric parameter
  among them, with a readout of a trace's; the strip still `inStrip`, the
  header's strip chips only strings and BOOLs marked); series get `dash`.
  `stringsOnlyChart`: a chart with nothing `inPlot`. js/240: a trial's
  `trialLineOf` (today's signal's own line, else localStorage
  `trial_lines:<file>`, else the default), `setTrialLine`; trialSource
  `lineOf`. js/220 anChartBuild: `anLineOf(src, sig)` for `dash`, a
  parameter stepped. js/120: a `line` column after `colour`.

---

## 2026-12-01 — the I/O check's step 1 is radios; a tablet's rows stack (shared `ui/`: js/280, js/286, css/150; install with the next payload)

- Step 1's signal choice is radios on the phone too (the select behind them
  carries the choice); under 1300 px the check's list is the phone's rows with
  was / now on the name's line. No API change. Nothing to do on the phone.

---

## 2026-12-01 — a signal set carries its charts' axes (shared `app/`, `ui/`: install with the next payload)

- A .signalSet (`app/signalset_file.py`, still `v: 1`) may carry
  `axis_links` (a trace's node id -> the one it shares a Y axis with, both
  the set's own rows), and each chart under `charts` may carry `axis_mode`
  (`unit`, `norm`, `list`; none = Selected), `axis_groups` (by the group's
  first node id: `{id, name, unit, side, ymin, ymax}`) and `order`. A file
  without `axis_links` is one from before (`knows_axes` false): its load
  leaves the project's axes as they were.
- POST /api/signalsets/load: with such a set the project's `panes` of the
  same numbers lose `axis_mode`, `axis_groups` and `order` before the set's
  charts go over them, and `axis_links` becomes the set's. The answer may
  carry `note` (what it did with the charts). Every page gets a `panes` and
  an `axis_links` frame before the `signals` frame.
- ui/js/070: the load's toast says the note.

---

## 2026-12-01 — a trial's marks added, edited, removed; mark names on fixed keys (shared `app/`, `ui/`: install with the next payload)

- The trial file has a new table, `marks (event INTEGER)`: the rowids in
  `events` of the operator's own marks (POST /api/trial/mark only, i.e.
  `Recorder.mark(text, own=True)`). Every other writer is BEGIA's. A reader
  that names its tables sees nothing new. An older file has no such table:
  app/recording/marks.py tells its marks by BEGIA's own words (`begia_wrote`).
- After the stop the file is never written: marks added, edited (words, time)
  and removed go into `<trials>/marks/<sha256>.json` (by the file's hash,
  `marks.layer_path`); the backup copies it beside the .db as
  `<file>.marks.json`; a deleted trial's goes with it.
- Endpoints: GET `/api/trials/{f}/marks`, POST `/api/trials/{f}/marks`
  `{t_ms, text}`, PATCH `/api/trials/{f}/marks/{key}` `{text?, t_ms?}`,
  DELETE `/api/trials/{f}/marks/{key}`, POST `/api/trials/{f}/marks/{key}/restore`,
  DELETE `/api/trials/{f}/marks` (all as recorded) - each answers the marks
  as shown: `{events, marks, removed, recorded, edited, told}`. 403 for
  BEGIA's own event, 404 no such mark, 409 the trial still recording, 422 an
  empty mark or a time outside the trial. While recording: PATCH
  `/api/trial/marks/{key}` `{text}`, DELETE `/api/trial/marks/{key}`.
  PUT `/api/trial/mark-names` `{names: [...]}` (at most 9, index i = key
  i+1, "" none; 422 past 9).
- `/api/trials/{f}/data`: `events` is the marks AS SHOWN now; new
  `marks` ([{key, t_ms, text, own, added, was}] in the same order),
  `marks_removed`, `events_recorded` (the file's own), `marks_edited`
  ({added, edited, removed, at_ms} or null), `marks_told`. The list's
  `n_events` counts them as shown.
- Frames: `event` carries `key` and `own`; the init frame's
  `recording_events` too, and `mark_names`; new `mark_edit` {key, text},
  `mark_remove` {key}, `mark_names` {names}.
- ui/: js/241-trial-marks.js (new, its script tag after 240's), js/230 (quick
  marks = `markNames`, chips by `data-key`; a page's localStorage `marks`
  moves to the project's names once and is removed), js/080 (keys 1-9 by
  `data-key`), js/020, 055, 185, 210, 240, 250; css/140 `.marks-win` (a phone
  stacks a mark's buttons under it at <= 560 px), css/060 `.qm-edit`. The
  phone's trial bar still hides `#quick-marks` (css/120).

---

## 2026-12-01 — the I/O check's setup is five steps (shared `ui/`: index.html #ioc-steps, js/280, js/286, css/150; install with the next payload)

- The I/O check's Check setup (the same page on the phone) is five steps with
  Next / Skip; step 2 is radios whose words wrap. No API change. Nothing to do
  on the phone.

---

## 2026-12-01 — the I/O check's search leaves out plain static members (shared `app/` and `ui/`: js/280, js/286; install with the next payload)

- The I/O check's search (the same server on the phone) leaves out the plain
  static members of instance data; `/api/iocheck`'s search and the scope's
  area / every figures carry `static` (left out) and `unknown` (not said by the
  PLC, searched) counts; the phone's search line shows both. Nothing to do on
  the phone.

---

## 2026-11-30 — the tablet's chart header (shared `ui/`: css/130, js/180; install with the next payload)

- css/130-tablet.css, at its end: an unfolded chart's `.pane-head` wraps;
  its `.ph-sigs` one line (`flex-wrap: nowrap`, `overflow: hidden`) - upright
  (`orientation: portrait`) on a row of its own (`order: 99; flex: 1 0
  100%`), sideways in the chart's row (`flex: 1 1 0`); `.ph-row2` hidden;
  `.ph-sig.cut` hidden and `.ph-over` ("+N") shown; `.pane-live.on` outlined
  (no fill); `.pane-tools` gap `--ph-4`; on every device but the desktop,
  `.ph-addr.same` hidden.
- js/180: `tabletReadouts(el)` - fitReadouts hands a tablet's unfolded strip
  to `engFitStrip` with `data-rows="1"`; a tap on a tablet's readout opens its
  signal menu (Hide, Highlight, Y axis, Shown as) instead of hiding it;
  `.ph-addr` gets `.same` when the address reads as the name;
  `tabletUpright()` - fitPanes asks 180 px of plot (160 drawn) upright, 160
  (140 drawn) sideways; `panesOnPage` counts the Strings chart as one of a
  tablet's N charts a page (a PC keeps it besides its N).
- tools/phone_check.py: kinds `readout` (a readout past its clipping box's
  edge - a scrolling strip's too - or under its chart's buttons) and `twice`
  (a readout's address the same as its name); `plot` on the tablet too
  (under 160 px while the header takes more than one line, under 140 px
  whatever the header).

---

## 2026-11-29 — the phone at its largest text; the one switch button plain (shared `ui/`: css/120, js/180, js/185; install with the next payload)

- js/185 `fitTag(ctx, text, w)`: a lane's tag cut in the middle, keeping its
  end (`fitTagDrawn`, a WeakMap per canvas, for the check); js/180's strip
  look uses it.
- js/180: the phone's ruler `space` a function of the width left; its owner
  gutter at most a fifth of the width; a phone's chart's plot at least 140 px
  asked (120 drawn).
- css/120: `#topbar #suite` plain, its `::before` pill gone; at
  `data-bigtext` a readout's name and value on one line, its rate line hidden.
- tools/phone_check.py: kinds tags, ruler, plot.

---

## 2026-11-29 — the tablet's touch as the phone's (shared `ui/`: css/130; install with the next payload)

- css/130-tablet.css, at its end: `:root[data-device="tablet"]` gets the
  phone's 44 px minimum (`--ph-tap`, `!important`) for buttons, selects,
  fields, tabs and the switch (not `.mod-caret`), ticks `--ph-tick` on 44 px
  rows, `#sig-table input[type=color].swatch` a tick's box, `#picker .tnode`
  and `.ctx-menu` items 44 px, `.pane-head .pane-more` one look.
- tools/phone_check.py `--dpr` (1.65 the SM-X406B); tests/py/test_phone_check.py
  runs it upright (800 x 1280). The phone's words check is the phone's alone.

---

## 2026-11-29 — the phone's top bar one row of 44 px; the ruler one line (shared `ui/`: css/120, js/015, js/140, js/180; install with the next payload)

- js/140: `.suite-btn` click on a phone's top bar, on the active one, goes to
  the other suite; css/120 hides the inactive one there (`#topbar #suite
  .suite-btn:not(.active)`); the active one's `aria-label` names where a tap
  goes. `--ph-tap-bar` is 44 px; the bar's controls have the 44 px width too.
- js/180 `rulerH()`: `RULER_H_PHONE` (34) on a phone; js/015 `rulerLabels(...,
  phone)`: the top line alone.
- tools/phone_check.py: the top bar is checked as everything else (44 px both
  ways); a state "switch-tapped"; a button may wrap when alone on its line.

---

## 2026-11-29 — the phone's page, the misses of the first pass (shared `ui/`: css/120, js/220, js/260; install with the next payload)

- css/120: `.mod-caret` (Live's ▾) out of the 44 px rules - the tab is the
  target (js/252 opens the menu on a second tap); `#chip-conn .sc-label`
  never shrinks, `#conn-text` gives way; on Live and in an open trial
  (portrait) the chip is its lamp; Trials' filter row wraps rather than its
  button; `.ov-theme-now .nm` on one line.
- js/260 `renderTrialList`: the empty line names where this look records -
  "Live" on a phone. js/220: Analyse's empty chart on a phone, "Tap a signal
  in the list to put it on the chart".
- tools/phone_check.py: new kinds tabs, row, wrapped, edges, word, words.

---

## 2026-11-29 — the phone's page on one size scale (shared `ui/`: css/120, js/030, js/100; install with the next payload)

- css/120-phone.css: the scale on `:root` - `--ph-1`..`--ph-6` (gaps, x Density),
  `--ph-tap` 44 px (a finger's least), `--ph-tap-bar` 40 px (the top bar's
  controls), `--ph-tick` 22 px, `--ph-row` 48, `--ph-bar` 56, `--ph-rail` 64,
  `--ph-r`, `--ph-t1`..`--ph-t5` (text, x Text size), `--ph-bar-t` and
  `--ph-icon` (the bars' words and icons, up to a cap). Compact:
  `:root[data-density="compact"] { --ph-d: .75 }`. Every phone rule uses
  them; buttons, selects and fields are 44 px at least (`!important` over the
  modules' own sheets), the top bar's 40.
- js/100 `applyScale` sets `data-bigtext` on `<html>` from 150% text: the top
  bar wraps to a second row then (and always under 370 px wide).
- js/030 `setStatus`: on a phone `#conn-text` names the PLC (or the error)
  beside the chip's word, never the state twice.
- tools/phone_check.py (and tests/py/test_phone_check.py): every place at
  384 x 832, 115% and 200% text, and the menus, dialogs and sheets over them
  (`--theme` for the light one). Nothing for the shell; the page only.

---

## 2026-11-29 — shared Y axes on screen (shared `ui/`; install with the next payload)

- js/170 `axisDragPlugin(opts)` on Live's charts (js/180) and on Analyse's
  and the trials' (js/220 `anChartBuild`, `opts.regroup`): mouse and pen only
  (a finger on an axis still pans and zooms it); `axisColumnRect(u, key)`.
  On the phone the menus are the way: js/055 `signalMenu` takes js/070
  `axisGroupMenuItems(sig, picks)` (Share an axis with… -> the dialog
  `axisGroupJoinAsk(sigs)`; Own axis; Axis settings… -> `axisGroupSetAsk`),
  a hold opens it as before. Trials and Analyse: js/220 `anAxisMenuItems` on a
  trial chart's header readouts and on Analyse's list rows (a hold).
- `axisGroupJoin(sigs, onto, { alone: true })` moves the given signals by
  themselves (a group's first leaves its group together); a join while the
  chart's Y axes are Per unit keeps each unit's axis as a group
  (`axisGroupsFromUnits`) and says so.
- The Live list (js/070 `renderSignalList`, list view): a group's row
  (`.sig-axgroup`, `axisGroupRow`) over its signals (`.sig.in-axgroup`).
- A trial's regrouping is kept in this browser (`trial_axes:<file>`, js/240
  `trialAxisLinks`), never in the file. Nothing to do on the phone.

---

## 2026-11-29 — shared Y axes, the Engineering look's part (shared `ui/`: js/105, css/115; install with the next payload; nothing to do on the phone)

- The Engineering look is the PC's; on the phone this code is there and
  idle. What it does, for the record: the Project tree shows a chart's
  shared Y axes (two or more signals on one, js/070 `axisGroupsOf`) as an
  axis row with its signals under it; a signal's row takes a drop in its
  middle half onto its axis (`axisGroupJoin`), an axis row onto its, a
  chart's row gives its grouped signals their own axes back
  (`axisGroupSeparate`); an axis row selected shows its settings in
  Properties (`axisGroupSet`); the Signals menu and a signal's right-click
  in the tree have Share an axis with… and Own axis. Every write goes
  through BEGIA-Local's js/070 helpers - the same PUT /api/axis-links and
  PUT /api/pane the phone's own form will use; no endpoint or payload of
  its own.

---

## 2026-11-28 — shared Y axes, step 1: the model (shared `app/` and `ui/`; install with the next payload; nothing to do on the phone)

- js/070: `axisGroupsOf(paneSigs)` -> `[{ id, lead, members, name, label,
  unit, side, ymin, ymax, auto }]`, `axisGroupOf(sig, paneSigs)`,
  `axisGroupWhyNot(sig)`, `axisGroupJoin(sigs, onto)`,
  `axisGroupSeparate(sigs)`, `axisGroupSet(group, patch)`,
  `AXIS_GROUP_WORDS`. A group is a share (`monLink`, the project's
  `axis_links`) of two or more of a chart's numeric signals; its settings are
  the chart's: `panes["<pane>"].axis_groups` = `{ <first node id>: { id,
  name, unit, side, ymin, ymax } }`, written with PUT /api/pane (js/180
  `savePane` sends `axis_groups`), checked by the server (side left/right,
  lowest below highest, finite, names up to 80 characters). The `panes`
  frame carries it. Drawn in List (js/070 `monPlan` the side, js/180 the
  range and the unit under the axis) once a group's settings are set; nothing
  sets them on screen yet.

---

## 2026-11-29 — one sharing part in Options; the payload refusal names it (shared `app/` and `ui/`; install with the next payload)

- GET /api/payload/file refused while the PC is not sharing (403) now says
  "the laptop is not sharing its payload right now - on the laptop, Options
  > Share on the network > Update the phone app > Share" (was "... Options >
  Phones on the WiFi > Share"). Where the app shows that text, it shows the
  new place; nothing else changes - the code, the window and the share work
  as before.
- Options > Access and sharing: "Share on the network" is one part with
  three rows - Open BEGIA on another device (#ov-pages), Update the phone
  app (#ov-payload, #btn-share-payload), Signal sets (#ov-net) - the parts
  "Sharing" and "BEGIAs on this network" are gone. The PC's own page only, as
  before: a phone or tablet does not show it.
---

## 2026-11-28 — a trial's strings shown or not (shared `ui/`; install with the next payload)

- js/240 `trialStringsShown(d, sigs)` and `setTrialStrings(d, sigs, on)`: the
  strings a trial's strips show, kept in this browser under
  `trial_strings_off:<file>` (by node, or the recorded id), as
  `trial_colors:` and `trial_order:` are. js/185 `mountCombinedSteps`,
  `buildTrialSteps`, `trialStepRowsAt` and `trialStepMarks` draw only those;
  none, and a chart's strip is not drawn (a strings chart keeps its header).
- Analyse's list ends with a Strings group for a trial (js/220
  `palStringsGroup`); a string's name in a trial chart's header (js/240
  `trialSigHead`) and in a strings chart's header (js/185 `stepsHead`) is a
  tap each way. Nothing to do on the phone: the same page.

---

## 2026-11-28 — "Caps Lock is on" under a password box (shared `ui/`; install with the next payload)

- js/050 `capsWatch(document)`: keydown, keyup and mousedown read
  `getModifierState("CapsLock")`; while it is on and an
  `input[type=password]` has the focus, `#caps-line` ("Caps Lock is on",
  css/140 `.caps-line`, fixed just under the box) shows; focusout and Caps
  Lock off hide it. Every password box, those made later too. A phone's soft
  keyboard reports no Caps Lock, so there it shows only with a hardware
  keyboard; nothing to do.

---

## 2026-11-28 — Shown as for all the selected signals (shared `ui/`; install with the next payload)

- js/070 `fmtMenuChoices(ref, after, group)`: with `group` (the selected
  signals, more than one) a choice goes to each where `fmtFits` and it is not
  already shown so, in one `patchSigs` write, and toasts "Shown as HEX: 2 of
  the 3 selected" (or "Shown as HEX: none of the 3 selected changes"). js/055's
  signal menu passes the selection. The phone's long-press menu gets it with
  the shared `ui/`; nothing to do unless it builds its own Shown as.

---

## 2026-11-28 — the next trial's file name (shared `app/` and `ui/`; install with the next payload)

- GET /api/trial/next-name?name=&template= -> {manual, trigger, n}: the file a
  Start press makes now (an empty name is trial_HHMMSS) and the trigger's next
  fire's (the template given, else the saved one), as `_new_trial_file` names
  them (store.next_trial_file; trigger.name_from_template), nothing made.
- js/230 `trialNextName`, `paintTrialNext`: the Trial card's
  `#trial-next` "Next: <file>", asked as the name or the template is typed
  and every 10 s while `#trial-name` is on screen; `#trial-name`'s title says
  the same. In a bar (`#tb-slot`: the rail's and the phone's trial bar;
  `#eng-slot-trial`) the line is hidden (css/140) and the title alone says
  it. The phone gets it with the shared `ui/`.

---

## 2026-11-27 — "Not in a chart" asks before it is recorded or not (shared `ui/`; install with the next payload)

- js/070 `setChartRec(NO_CHART, on)` asks first (`askConfirm`: the count and
  what it means; Cancel resolves false, nothing sent). A chart is not asked.
  The phone gets it with the shared `ui/`.

---

## 2026-11-27 — the Engineering look's Parameter and chart-recording parts (shared `ui/`; install with the next payload; nothing to do on the phone)

- In the Engineering look only (`data-layout="engineering"`, the desktop
  app): a chart's strip drawn compact, its parameters one shared row "+N"
  where its slot is too short (js/180 `engStripFit`, `stripPx`, `stripRows`,
  `engStripLook`); a parameter's readout out of the chart's header
  (css/115); the Project tree's chart rows with the Rec switch (js/105).
- Shared: js/185 `stripLanes(sigs, paneNo, hidden, rows)` and
  `mountChartStrip(paneEl, before, paneNo, sigs, au, rows)` take an optional
  `rows`; left out, they are as before. Every other look, the phone and a
  trial's strip draw as they did.

---

## 2026-11-27 — record a whole chart, or none of it (shared `ui/`; install with the next payload)

- js/070, the one truth for every look and the Engineering tree:
  `chartRecState(paneNo)` -> "all" | "some" | "none", null for an empty
  chart (NO_CHART is "Not in a chart"; a UDP signal counts as recorded);
  `chartRecWords(paneNo)` -> "" | "Not recorded" | "3 of 8 recorded";
  `setChartRec(paneNo, on)` - refused while a trial records, else js/120
  `patchSigs` of the ones that change (one bulk PATCH of `active`), then a
  toast "…: recorded / not recorded from now"; `chartRecItem(paneNo)` - the
  menu entry; `chartRecSign(paneNo, cls)` - the quiet sign.
- In: js/055 `paneMenu`, js/180 `openPaneMenu` (a button), js/070 `tileMenu`;
  the sign in Live's header (`.pane-rec`, hidden in the Engineering look),
  in a strip-only chart's header, on the left list's tile (`.pt-rec`).
- js/070 `tilePanes()` keeps a tile for every chart - one none of whose
  signals is recorded says so, its empty body "its signals not recorded"
  (`.pt-unrec`). js/175 `chartTitle` names a shared row's own parameters.
- The phone gets it with the shared `ui/`: the long press on a chart and the
  drawer's tiles.

---

## 2026-11-27 — a parameter's held value inside one late batch is still an event (shared `app/`; install with the next payload)

- app/recording/params.py: `ParamWatch.owed` keeps a value that held
  `HOLD_MS` by the readings' own times and moved on inside one batch;
  `ParamWatch.due(now)` returns a list `[(t_ms, text)]`, oldest first (the
  owed, then the waiting one if it has held), and `take()` applies that
  offer once (a second call does nothing). `ParamWatches.due` flattens
  them. Nothing to do on the phone.

---

## 2026-11-27 — the simulator's PID tuning can be written (shared `app/`; install with the next payload)

- app/sim/plant.py `_pid_block`: `"<block>"."Gain"`, `"TI"`, `"TD"` and the
  DataHMI's `Gain`, `TI`, `TD` are writable (`set_writable`), as an HMI
  tunes a CPU's; the model never writes them back. Nothing to do on the
  phone unless it runs the simulator: then a client can tune it there too.

---

## 2026-11-27 — a signal marked Parameter in a trial and its report (shared `app/` and `ui/`; install with the next payload)

- js/185: `trialParamHist(d, sig)` - a trial's parameter from `data.series`
  (as today's signal of its node shows it, with the recorded unit);
  `trialHistOf(d)` - one history function for a trial's lanes (a string's
  texts, a parameter's samples, a shared row's); `trialParamChanges(d, sig)`
  - the value at the start and every change. `buildTrialSteps` and
  `mountCombinedSteps` draw lanes (`stripLanes`); `trialStepMarks` gives a
  parameter's changes as ticks; `trialStepRowsAt` says a parameter's value.
- js/240: a recorded chart's plot takes `!inStrip(s)`, its strip
  `inStrip(s)` - by the trial's own `parameter` (False in a trial from
  before: traces, as recorded); a parameter's head has no statistics.
- js/250: Statistics leave a parameter out; "Parameters" (en/es) after them,
  `reportParamRows` - 50 a parameter at most, then a "more" row; a string
  marked leaves the Text signals' table.
- app/recording/params.py: `shown_as(sig, area)` and `view_text` say a number
  as the page does (ui/js/070 fmtNow): an input's INT in mA, a chosen hex or
  binary. The recorder asks the driver where a signal lives
  (`Recorder.area_of`, set in app/state.py), as the page is told.
- For the phone: a trial opened there draws the same strip and ticks; its
  report has the same section.

---

## 2026-11-27 — a signal marked Parameter in Live (shared `ui/`; install with the next payload)

- js/070: `inStrip(sig)` - a string or a parameter, drawn in the strip and
  not the plot; `paramRow(sig)` - a number or a BOOL marked (a string marked
  stays the lane it was); `paramText(sig, v)` (as the readout: `numText`
  plus the unit; TRUE / FALSE); `paramHistOf(sig)` - Live's history of a
  parameter from the store, `[t_s, text, good]` at each change of the value
  shown; `paramChanged` / `paramChangedText` ("since 10:42:05", "before
  10:32"); `paramReading`; `chartParams(paneNo)`; `openParamsList(paneNo)`;
  `setParams(sigs, on)` (one bulk PATCH; a UDP signal its own);
  `repaintParams()`.
- js/185: `stripLanes(sigs, paneNo)` - the strings, then the parameters; past
  four, the first three and one shared row `{ is_group, members, name: "+N" }`;
  `stripTags`, `groupHistOf`, `laneShade`, `liveParamMarks`; `liveHistOf`
  serves strings, parameters and shared rows; `stepGuidePlugin` draws a mark
  with `tick` as a short tick at the plot's top; `stepRowsAt` gives a shared
  row's parameters a row each. Both strips (`mountChartStrip`,
  `buildStepsPane`) are built from the lanes; the chart record's `sigs` (a
  chart of the strip alone) and `strip.sigs` are the lanes.
- js/180 `buildCharts` splits the plot and the strip by `inStrip`; a
  parameter's readout in the header is `.ph-sig.ph-param` with its unit;
  `liveExport` sends the chart's parameters too.
- js/055 `paramMenuItem(sig, picks)` in the signal's menu; "Parameters…" in
  the chart's menu. js/120: the column `param` after `value`; `BULK_FIELDS`
  gains `parameter`. js/050 `ask()` takes `table: { head, rows }` and
  `noCancel`.
- The phone gets all of it with the shared `ui/`: check a chart's strip rows
  and the menus' long press there. A list of the phone's own can say a
  parameter's value with `paramReading(sig)` and its time with
  `paramChangedText(paramChanged(sig))`.

---

## 2026-11-27 — a signal marked Parameter, the server's part (shared `app/`; install with the next payload)

- `SignalCfg.parameter` (bool, default False; `UdpSignalCfg.parameter` too,
  passed through `AppConfig.all_signals()`): a set value, not a
  measurement. PATCH /api/signals and PATCH /api/signals/bulk take
  `parameter`; allowed while a trial records - the trial keeps the marks
  it started with.
- The trial file's signals table has `param INTEGER DEFAULT 0` after `grp`;
  the viewer's signals carry `parameter` (False for a file from before). A
  reader that names its columns never sees it.
- `app/recording/params.py`: a parameter's change that held still for
  `HOLD_MS` (2000) is an event at the moment of the change ("Gain: 0.8 to
  0.95"; a REAL to its 7 digits, a string in quotes, a BOOL TRUE / FALSE,
  the unit after a number); `EVENTS_MAX` (20) a parameter a trial, then
  "Gain: more than 20 changes - the rest are in its strip", then none. The
  recorder's flush writes them with its rows and tells the pages as any
  `event` frame.
- The CSV's head: `# parameters: Gain, TI - …` when the trial has any.
- For the phone: nothing to do yet. The strip, the menus and the list come
  with the shared `ui/` in the next steps; a list of the phone's own can
  show the mark from `parameter` in the signals frame.

---

## 2026-11-27 — the trigger's form follows the rule after a reconnect too (shared `ui/`; install with the next payload)

- js/060 `trigCfgFresh()` forgets the rev the form held (`trigCfgRev`) and a
  rule waiting under the fingers (`trigCfgWaiting`); js/020's first frame
  calls it right after `fillTriggerCfg(msg.trigger_cfg)`. The rev is a
  digest of the rule: kept across a reconnect, a change back to the rule of
  before the drop matched it, and the form went on showing the rule it was
  filled with at the reconnect.
- A first-frame handler of the phone's own calls `trigCfgFresh()` the same
  way, right after it fills the form.

---

## 2026-11-27 — one hover box at a time; a string's line ends not shown (shared `ui/`; install with the next payload)

- js/170 `clearCharts()` destroys a Live chart's strings strip (`c.strip.u`)
  with its plot. It did not: every rebuild left the old strip in the cursor
  sync, its outside box on `document.body`, drawn from the other charts'
  cursor at the page's top-left once its plot was off the page.
- js/170 `outsideTooltipPlugin`: one box on screen at a time (`ttHideShown`,
  `ttShownOver`); Esc hides it until the next `mousemove` (`ttEscaped`); a
  scroll of the page or of a view the plot is in hides it (the box's own
  list does not); a pointerdown off the box and its plot hides it; a plot
  off the page or not `:hover` is not hovered, whatever its last
  `mouseenter` said. On the phone and the tablet the tap rules are as before.
- js/185 `showText(s)`: a string for the screen - line ends at its end
  dropped (a real CR/LF, or a written `\n` / `\r` / `\r\n`), real ones inside
  a space; a written `\n` inside stays. `stepLabel` and js/070 `textReading`
  use it, so the strip, its hover box, the readouts and a trial's charts say
  it so. Recorded values are untouched. The phone's own views of a string
  should show it the same way.

---

## 2026-11-27 — the trigger's form follows the rule (shared `app/` and `ui/`; install with the next payload)

- The trigger frame gains `cfg_rev`: a digest of the rule as stored
  (`State.trigger_rev()`), in every frame. `broadcast_trigger` adds `cfg`
  (the rule, as the first frame's `trigger_cfg`) to the first frame after
  the rev changed; the frames after it carry the rev only.
- js/060 `takeTriggerCfg(frame)` (from `setTrigger`): the first frame's rev
  is the form's; a newer one with its `cfg` fills the form - unless the focus
  is in it (`trigFormBusy`): then it waits for the focus to leave the form.

---

## 2026-11-27 — what a trial records, said one way (shared `app/` and `ui/`; install with the next payload)

- A signal's `active` is said "Recorded" (the Signals table's column, the
  Signals page's row and menu, Analyse's tooltip). Nothing in what it does
  changed.
- `Recorder.active` gains `n_signals`: how many signals the trial records,
  fixed at its start - in the recording frame and in POST /api/trial/start's
  answer.
- PATCH /api/signals during a trial: the 409 for `active` alone says "what a
  trial records is fixed at its start - stop it to change Recorded" (with
  another field, "stop the trial before changing gain, Recorded").
- `recording/trigger.py validate_trigger(..., unrecorded=)`: Arm, an edit of
  a live trigger and an armed tick refuse - or disarm - a condition or a
  stop on a signal not recorded (never read, it can never be met).
- The page: js/070 `recordedCount(list)` ("15 of 17 signals": the Acquiring
  chip, the trial bar) and `paintRecordedLocks()` (every `.rec-box` locked
  while a trial records; js/230 setRecording calls it); js/060's lists mark
  a signal not recorded "(not recorded)", disabled; js/070
  `unrecordedTile` at the end of the left list (folded; localStorage
  `unrec_open`), the list's header counting every signal.
- The phone: the same; nothing to do beyond the next payload.

---

## 2026-11-27 — a start trigger of several conditions (shared `app/` and `ui/`; install with the next payload)

- `config.TriggerCfg`: the first condition stays in `signal` / `op` /
  `value`, plus `text` and `part` (a string's). New: `join` ("all" | "any")
  and `more` (a list of `ConditionCfg`: signal, op, value, text, part) for
  the conditions after the first, at most `config.MAX_CONDITIONS` (8) in
  all. An old config is a list of one; `config.trigger_conditions(trig)`
  gives every condition.
- A string's "contains" is `op: "=="` with `part: true` - never an op of its
  own. Build 783's page (and every page before) threw in its first frame on
  an op its select has no choice for: no charts, no signal list, no trials
  (the going-back check, 2026-11-27). Every saved op is one of the six.
- Taken for later builds: a condition's `for_s` (true for at least that
  long) and `group`. This build refuses to arm a condition that carries
  either (`recording/trigger.py validate_trigger`), so going back never runs
  another rule without a word.
- PUT `/api/trigger` (`config.edited_trigger`): a body without `text` /
  `join` / `more` keeps the stored ones; a condition keeps the keys a newer
  build gave it while its signal is the same one.
- The engine: each condition True / False / None (no value: none read, a bad
  reading, NaN, its transport down), joined by `combine(join, states)`.
  "any" goes on with the conditions it sees through an outage, "all" waits;
  a transport going or coming back makes the next reading a baseline.
  Strings: == / != with `part` on `hub.texts`, case and end spaces aside
  (`text_key`, `text_holds`).
- The trigger frame gains `join`, `conditions` (how many), `now` (one
  True / False / None per condition) and `now_of` (the node id each was read
  from - mark a row only while it is on that signal). Told through
  `TriggerEngine(notify_now=...)` when they change, 0.25 s apart at most,
  armed or not.
- The start mark is in words now (CHANGELOG); nothing parses it.
- Every place that unbinds or repoints the trigger's signals goes through
  `config.unbind_trigger_signals` / `repoint_trigger_signals` (every
  condition and the stop).
- The page (`ui/js/060-setup.js`, `ui/index.html`, `ui/css/040`): each
  condition is a `.trig-cond` row of `#trig-conds` (`.trig-cond-head` =
  `.trig-cond-mark` + `.trig-cond-sig`, then `.trig-cond-op`,
  `.trig-cond-value` = `.trig-cond-num` / `-bool` / `-text` + `-unit`, and
  `.trig-cond-del`); the first row keeps the old ids (`trig-signal`,
  `trig-op`, `trig-value`, `trig-boolvalue`, `trig-unit`; new `trig-text`).
  `#trig-join` (all / any) and `#trig-add`; `.several` on `#trig-sentence`
  with two or more. `collectTriggerCfg` sends `text`, `join` and `more`;
  `fillTriggerCfg` takes them (the select's "contains" is collected as op
  "==" with `part`); `fillSignalSelect(sel, keep, strings)` lists
  strings for a condition, never for the stop. `paintCondMarks(frame)`
  paints the marks from `now` / `now_of` (+ `link_down`, new `udp_down`).
- The comparisons' words changed (is above ... is not, contains); a BOOL's
  condition is "is" + TRUE / FALSE only.
- Words in every look, the phone's too: the Trial card's heading "Next
  trial", placeholders "Trial name" and "Event note", the pre-trigger's
  label "History"; `label.trig-l` per field (hidden
  outside the Engineering look) and the sentence's words in `span.trig-w`.
- On a finger, the × and "+ Add condition" are 44 px targets (css/040).
- `stop_mode` gains "start_ends": the trial the trigger started ends when the
  start rule is known false (a state, read every tick; None is no end), with
  `duration_s` as its cap as for "signal" ("stop trigger: the start
  condition(s) ended"). `validate_trigger` refuses a stop mode outside
  `trigger.STOP_MODES` at Arm. The page: option `start_ends` in
  `#trig-stopmode` (worded by the count of conditions), the cap moved into
  its own `#trig-cap-bit` (shown for "signal" and "start_ends",
  js/060 `STOP_CAPPED`).
- The phone: nothing to do beyond the next payload. The trigger tests pass on
  the phone's stack (pydantic 1.10.26, Python 3.11.9).

---

## 2026-11-27 — "time from" shows the clock the next trial uses (shared `ui/`; install with the next payload)

- ui/js/060 `trialClockShown(c, protocol)` (new): the Trial card's select
  shows the clock the next trial is on, by the recorder's rule (the PLC's
  where it is chosen and an offset is measured). Over S7 it shows the
  laptop's, its `plc` option disabled with a title saying why; where the
  connection gives the PLC's clock, the choice as before.
- `trialClockNote` over S7 with the PLC's chosen now says only "S7 does not
  give the PLC's clock" (it said "- trials use the laptop's", which the
  select now shows).
- Nothing is sent: `trial_clock` in the config stays as chosen. Nothing to do
  on the phone beyond the next payload.

---

## 2026-11-26 — strings are in their charts (shared `app/` and `ui/`; install with the next payload)

- A string's `pane` is a chart number (>= 0) or -2 (no chart), as any
  signal's. -1, the one Strings chart, is given to nothing any more:
  `config.migrate_strings_charts` moves the strings of a list from before
  into one new chart named Strings at the old chart's place, at the start,
  a profile or signal set loaded, and the simulator's starting list.
  `routes/common.py _placed` is gone; the adds keep the chart they are given.
- A trial records each string's chart, and its `charts` table lists charts
  of strings only. An older trial's strings stay at -1 (or have no pane):
  js/185 `trialLooseStrings` draws them as before, one strip over the charts.
- ui/js/180 buildCharts groups every signal by chart; a chart with readings
  gets its strings in a strip on top of its plot (js/185 `mountChartStrip`,
  `.pane-strip`, recorded as `c.strip` on the chart and given its data by
  js/190); a chart of strings only is `buildStepsPane(paneEl, paneNo, ...)`
  with a chart's header (number, name, menu `paneMenu`, drops `paneDrops`).
  `stringsShown`, `stringsMenu`, `deleteStringsChart`, js/175 `stripFollow`
  and the left panel's `textTile` are gone; js/070 `stringsOnlyChart(p)` is new.
- The phone's rule hiding a strings chart's LIVE while free is gone: a chart
  of strings only has a window of its own now.
- What to do: nothing. If the shell reads `pane === -1` as "a string", read
  `is_text` instead.

---

## 2026-11-26 — the Interlock block preset is gone (shared `presets.json`; install with the next payload)

- presets.json has four presets: PID loop, Analog measurement, Valve /
  actuator, Drive. "Interlock block" (match `Intlk|Intlk08_CP|Intlock`) is
  out: its button showed on any picker row named Intlock or Intlk, a
  controller block's Intlock member among them. `GET /api/presets` answers
  four; `POST /api/signals/preset` with "Interlock block" answers 404
  (unknown preset), as any unknown name does.
- Intlock stays a member of Valve / actuator and Drive.
- Nothing stores a preset's name: the picker loads the list at boot, and a
  signal added by a preset is saved like any other.
- What to do: nothing. The phone's picker loses the button with the next
  payload. A presets.json in the phone's data folder, if one was ever put
  there, wins over the payload's and keeps the preset.

---

## 2026-11-26 — Analyse's signal list and A/B table are tables (shared `ui/`; install with the next payload)

- ui/js/220-analysis-chart.js buildPalette: the list has a heading row
  (`.an-pal-cols`: Signal, Axis, Y range) and its rows in `.an-pal-rows`; each
  signal row is a grid of the same columns (`data-col` name, side, tools,
  range, on). Off the chart, the name spans to the mark. One line a signal.
- The A/B table: `.an-table` is now a box (a div) round a real `<table>` with
  `data-col` cells; js/210's height budget reads its rows either way.
- Column widths dragged at a heading's edge are kept in localStorage
  `an_col_w` and applied by a stylesheet scoped to `data-device="desktop"`:
  on the phone and the tablet nothing is dragged, and the columns share the
  width as before.
- What to do: nothing. If the shell reaches into the palette's rows, they are
  under `.an-pal-rows` now, and the A/B table's rows are inside `.an-table > table`.

---

## 2026-11-26 — Options shows one group at a time (shared `ui/`; install with the next payload)

- ui/index.html, ui/js/110-options.js, ui/css/110-themes.css: Options'
  groups are tabs (role tablist / tab / tabpanel, set by js/110), and only
  the group chosen is on the page (`.ov-off` on the other `.ov-sec`s). On a
  narrow page - the phone, the tablet - the tabs are a row over the page,
  each at least 44 px tall on a touch screen; Find a setting sits over them.
- On the phone the row holds Display, Licence and updates and Help, and
  Start-up with Advanced settings on. The group is remembered per screen in
  localStorage `opt_group`. A group the screen hides is never the one shown;
  the first one that shows is.
- Find a setting looks in every group while it has text; a tab tapped clears it.
- New: `optionsAt(target)` - an element or its id - opens Options with that
  place's group chosen and the place at the top. `markOptionsGroup` and
  `optGroupHeld` are gone.
- What to do: nothing. A link of the shell's into a place in Options calls
  `optionsAt(id)`.

---

## 2026-11-25 — the hover box lists every signal on Ctrl+Shift, not Ctrl (shared `ui/`; install with the next payload)

- ui/js/170-plugins.js, the hover box (tooltipPlugin `outside`, used by
  Live, the Strings strip, Analyse and a trial's charts): with a keyboard -
  a tablet with one - every signal of the chart shows while Ctrl AND Shift
  are held (`ttAllKeys`); Ctrl alone changes nothing. AltGr (Ctrl+Alt) does
  not count; letting go of either key, or the window losing focus, goes back
  to the one signal. The line under the box says "Ctrl+Shift: all N" on a
  mouse; a touch screen keeps "tap: all N", and the tap is unchanged.
- The open list scrolls under the wheel with Ctrl or Shift held (sideways
  deltas taken as up and down), as before never zooming.
- ui/js/105-engineering.js: a plain wheel over the desktop's Live charts
  (the Engineering layout's slots, or a chart maximized) no longer steps
  from chart to chart. That layout is never used on the phone or the tablet.
- What to do: nothing. A finger works as before; a tablet's keyboard user
  holds Ctrl+Shift for the list.

---

## 2026-11-25 — Move to chart moves every selected signal (shared `ui/`; install with the next payload)

- ui/js/055-ctxmenu.js signalMenu: its Move to chart is built by
  `moveToChartItem(sig, picks)` now. When the signal is one of several
  selected (heldSigs - Ctrl/Shift in the Live list, so a tablet with a
  keyboard), it moves them all: to a chart, or New… to one new chart for
  them all, named as it is made. A string or a UDP signal among them stays
  where it is, and the toast says so; a chart past what it draws keeps the
  rule it had (chartMaxTraces: 16 on a phone), said in the toast.
- ui/js/070-signals.js: `moveSelectionToChart(group, pane)` does it with one
  PATCH /api/signals/bulk (patchSignalsPane, as a drag of several already
  did) and one redraw; `pane` null is the new chart. One signal alone still
  sends its own PATCH /api/signals, as before. No endpoint changed.
- What to do: nothing. A long press on one signal reads and moves as before.

---

## 2026-11-25 — the assistant (beta): nothing on the phone (shared `app/` and `ui/`; install with the next payload)

- New app/assistant/ and app/routes/assistant.py (`/api/beta*`,
  `/api/assistant*`): on the PC only (loopback - 403 from the network), on
  Windows only (404 elsewhere), and behind the owner's beta password. The
  payload carries the modules but never imports the provider's SDK
  (`anthropic` is in requirements.txt for win32 only, and imported inside
  the functions that call it): it boots as before.
- ui/js/114-assistant.js: its GET /api/beta is refused on the phone, so
  Options' Beta features group and the Signal sets row stay hidden (their
  `hidden` attributes; the group is `.ov-desktop` too).
- routes/signals.py: POST /api/signals/bulk's expansion and row making are
  functions of their own now (expand_ticked, signal_row), shared with the
  assistant's Make; the add answers exactly as before.
- drivers: `tag_listing()`, read-only - what the index or the tag table
  already holds, nothing read from the PLC.
- What to do: nothing.

---

## 2026-11-25 — the simulator's valves stand still under hold (shared `app/`; install with the next payload)

- app/sim/plant.py: `sim.hold` (the boot check's held simulator) stopped
  the two sequences only; the fifty valves of DB_Valves.Valves[1..50]
  (since payload 756) ran on, so a held simulator still changed a valve
  member every fraction of a second. Now the valve array has a clock of
  its own (`valve_t`) that stops under hold, and its positions stand still
  with it.
- What to do: nothing in the phone's code. Until the next payload, the
  phone's boot check on payload 756 can map an input to a valve member by
  chance (DB_Valves.Valves[n].Opened or .Cmd_Open first, the cabinet's
  in_NN second) about one run in six: run it again; the next payload fixes
  it.

---

## 2026-11-25 — an array added whole is read every 100 ms (shared `app/` and `ui/`; install with the next payload)

- POST /api/signals/bulk: `rate_ms` is optional now (`BulkAddBody.rate_ms`,
  default null). Null: 10 ms (signals.ADD_RATE_MS), and 100 ms
  (signals.ARRAY_RATE_MS) for a member of an array taken whole - the array
  ticked (`expand`), or a block or structure holding it, at any depth
  (signals.in_whole_array). A rate sent is used for all of them, as before.
  The answer adds `at_array_rate` (how many came at the array's rate) and
  `array_rate_ms` (100). The 422 question's `detail` adds "An array added
  whole is read every 100 ms." when it applies.
- ui/js: the message after the picker's add adds the same sentence
  (js/040 pkAddedRate) and stays up 8 s; `toast(msg, ms)` takes how long
  (js/020), 4 s when not given.
- What to do: if the phone's own add sends `rate_ms: 10`, leave it out (or
  send null), so a whole array comes at 100 ms; after the add, say the
  sentence when `at_array_rate` > 0.

---

## 2026-11-25 — an array or structure added whole: a folder per element, Not in a chart when many (shared `app/` and `ui/`; install with the next payload)

- POST /api/signals/bulk: a ticked structure's members (`expand`) get
  `group` = their element's folder (app/routes/signals.py element_folder:
  Valves[3]; an array of plain values one folder; a struct its own), made in
  `groups`. New body field `new_chart` (bool, default false): `pane` is a new
  chart for them all - members past CHART_DRAWN (32) go to pane -2 (no
  chart) instead. `pane: null` with members of a structure: a chart per
  element. The answer adds `groups` (the folders filled, in order) and
  `no_chart` (how many went to no chart). An add without `new_chart` is as
  before, but for the folders.
- ui/js: an element's folder (a name ending in "[...]") starts collapsed
  (sigGroupFolded; the ones opened kept in localStorage sig_groups_opened);
  the By chart view shows the folders inside a chart (sigRunFolders); sigTail
  keeps an element with its member (Valves[3].Cmd) in the phone's readout
  and the axes list.
- app/sim/plant.py: "DB_Valves"."Valves"[1..50] of a 10-member UDT, 500
  nodes more in the simulator.
- What to do: nothing - unless the phone's own add sends `pane` for a new
  chart: send `new_chart: true` with it, so that an array does not land 500
  in one chart.

---

## 2026-11-18 — a trial file keeps its charts; Review draws them as recorded (shared `app/` and `ui/`; install with the next payload)

- Trial files: two columns at the END of `signals`, `pane INTEGER` (the
  chart's number: -1 the Strings chart, -2 none) and `grp TEXT` (the
  folder, "" none); and a new table `charts (pane INTEGER PRIMARY KEY, name
  TEXT, ord INTEGER)` with the charts its signals were in, named as Live
  showed them ("Chart #n" when unnamed) and ordered by their place among
  Live's charts.
- Readers that name their columns - every older build, and the phone's
  payload until it is updated - open new files unchanged. Files from before
  have neither.
- GET /api/trials/{file}/data: each signal gets "pane" and "group" (null in
  a file from before), and the payload gets "charts" ([] before).
- Review and the list on the phone (shared ui/) draw as above once it has
  the payload with this build.
- What to do: nothing; install with the next payload.

---

## 2026-11-18 — booleans named in a mixed chart, and the chart tall enough for them (shared `ui/`; install with the next payload)

- ui/js/100-theme.js: digitalLabels names each boolean band in the column
  beside a mixed chart (boolNames, nameDiffAt, fitName), where it wrote TRUE
  and FALSE at both levels. The column is as wide as the names
  (digitalColW: 46 to 160 px at 100 % text, at most 64 on a phone); past
  five booleans their share of the plot grows (digitalBandH, nine tenths at
  twenty); digitalPlotFloor(n) is the least plot that gives each band a lane
  (22 px at 100 % text).
- ui/js/180-panes.js (boolFloorH: fitPanes, fitSlots' floors, the grip),
  ui/js/210-analysis.js (anChartNeed in analysisHeight) and
  ui/js/220-analysis-chart.js (analysis.boolBands, the names): a chart is not
  made shorter than its bands need where its layout can grow. On the phone
  the column is at most 64 px, so two names that differ only in their path
  can be cut alike there - as the phone's readouts already shorten them.
- What to do: nothing. A phone-only layout of your own that sizes a mixed
  chart should take boolFloorH(c) as its least height.

---

## 2026-11-18 — Review's list groups a trial by Live's charts by the tag's name too (shared `ui/`; install with the next payload)

- ui/js/220-analysis-chart.js palPaneGroups: a trial's signal is matched to
  Live's chart by node id, else by the symbol both drivers show
  (shortName). A trial recorded over OPC UA (ns=3;s="DB"."Member") now
  groups into Live's charts with Live on S7 (DB.Member), on the phone's view
  of the laptop's pages too; only a signal Live really lacks stays under
  "Not in a chart now".
- What to do: nothing.

---

## 2026-11-12 — Share on the network: BEGIA's pages only on the PC's word (shared `app/` and `ui/`; install with the next payload)

- app/access/pageshare.py, app/gates.py (BACKGROUND, share_refusal in the
  HTTP middleware), app/routes/sharepages.py: the BEGIA server refuses its
  pages, API and /ws to every other device unless the PC shares them. On the
  phone it stays off (Options' Share on the network is on the PC's desktop
  layout only); the phone's own app view is loopback and untouched.
- A phone opening a PC's BEGIA as a companion needs Start sharing on that
  PC. The door then offers the code beside the app password:
  `POST /api/login/code {"code": "123456"}` sets the session cookie (kept in
  memory only on the PC; it ends at Stop sharing or when BEGIA closes).
- New: /ws close 4403 with a `{"type": "share", "shared": false, "detail":
  ...}` frame means "not shared now" (no redial). /api/auth has `code`
  (bool). /api/state has `share` (`{"on"}` for a device). A refused page is
  403 text/html; a refused API call is 403 `{"detail", "shared": false}`.
- Kept open for the phone while not shared: /api/licence/box/...,
  /api/payload/info, /api/payload.
- What to do: nothing in the phone's own app. A companion test that reaches
  a PC's BEGIA from another address presses Start sharing on that PC first
  (POST /api/sharing/start on the PC's loopback), or expects the 403s above.

---

## 2026-11-12 — a trial's read, faster (shared `app/`; install with the next payload)

- app/recording/viewer.py: the trial's read (GET /api/trials/<file>/data)
  takes its time-weighted averages from the rows it fetches for the trace
  (_time_weighted), not from a second LEAD() pass. The answer is the same,
  the averages to about 1e-14; the phone's own reads get faster with the
  payload.
- What to do: nothing.

---

## 2026-11-12 — a trial being opened says how far it is (shared `ui/` and `app/`; install with the next payload)

- ui/js/245-trialopen.js (new, loaded after js/240): openTrial and the
  viewer's overlay read `GET /api/trials/<file>/data?progress=<name>` (the
  name: letters and digits, up to 40) and show a box (#topen, the export's
  look) after 1 s. Meanwhile `GET /api/trial-progress/<name>` answers
  `{stage, done, total}` - the signals read - and 404 once the read is over;
  `POST /api/trial-progress/cancel {token}` stops the read between two
  signals (its request answers 409). The cancel is open to a read-only copy.
- ui/js/020-api.js: api() takes a fourth argument `{signal, onBytes}`;
  ui/js/050-dialog.js: dlgOpen() is true while the box is up;
  buildTrialCharts(drive) draws through trialChartSteps(), a chart a step
  when an opening drives it - every other caller as before.
- What to do: nothing, unless a phone test stubs api() by its argument
  count, or matches /data's address exactly (it carries ?progress= now). The
  box needs fetch streams and MessageChannel - the WebView has both.

---

## 2026-11-11 — the DB view's 16-bit rows in 4-20 mA and percent (shared `ui/`; install with the next payload)

- ui/js/252-dbview.js: a 16-bit row (js/070 MA_TYPES) has the views dec, hex,
  bin, ma, pct, pctc (localStorage "dbv_base", per row); its value reads as
  Live's anText plus the unit ("10.451 mA"). The row menu's "Show as" is
  "Shown as" now, with "Rows beside it shown as" next to it.
- What to do: nothing, unless a phone test reads the DB view's menu.

---

## 2026-11-11 — the licence vectors once more: refusal cases (`tests/vectors/`)

- tests/vectors/licence-vectors.json is the Licence Manager's 385ab4f now
  (sha256 d2677f47511463f63809ebab79d265021dd582301ff8616ed0f2adbeaecce7cd,
  throwaway key 9403c7e93ba86a2b). It replaces 973e900's of this morning:
  every signature changed again, every case means what it meant, and a
  top-level `refusals` list is new (13 cases, replayed here through the
  licence box's own check).

- What to do in the phone repo: take THIS file, not 973e900's, with
  `python tools/sync_vectors.py --to <the phone repo>`. The phone's replayer
  reads no refusals, so the new list needs nothing there. What the entry
  below says about the shell's port (grace_days, 1e999, RecursionError)
  still holds.

---

## 2026-11-11 — the I/O check and I/O project, the engine review (shared `app/` and `ui/`; install with the next payload)

- `/api/ioproject/share` is three steps now (hello, swap, give, each with a
  single-use nonce; both sides prove the password before a record moves).
  The old one-step form answers 426 "update BEGIA on both devices": a phone
  that shares I/O projects must run this payload, and so must the PC.
- Project records carry their own wall time `at`, and ids are
  `<device>~<key>:<n>`; share rows may carry `said`. A record more than a
  day ahead of the receiver's clock is not taken, and the share line names
  the device.
- The `/api/ioproject` state has `plc_asked` and `open.plc`; new
  `POST /api/ioproject/plc_is {check?}`; `fromchecks` may answer
  `other_plc`; a check's `source` has `plc` (fingerprints). A project takes
  a check's answers only from its own PLC.
- `POST /api/ioproject/plc`: the host is a host or IP with an optional port
  (never this device or loopback), else 400. `POST /api/ioproject/note`:
  `on` is "", `cabinet:<n>` or `module:<n>`, else 400.
- The `/api/iocheck` summary may carry `unsaved` (text, for the count line).
  `POST /api/iocheck/reset` answers 409 on a stopped check.
- `/api/iocheck/export.csv` starts with a BOM (`text/csv; charset=utf-8`);
  cells opening with `=`, `+`, `-` or `@` (not STATUS) get a leading `'`.
- Tag-table imports are bounded (256 columns, 200 000 rows, a 64 MB inflated
  part, a 32 MB upload) and parsed off the loop; a bad file is a sentence.

- What to do: nothing in the shell, unless a phone test shares an I/O
  project in the old one-step form or resets a stopped check.

---

## 2026-11-11 — a failing start-up step no longer ends BEGIA; the UDP port is checked (shared `app/`; install with the next payload)

- app/main.py: each lifespan step (the I/O check's resume, the PLC's dial,
  the network announce) is guarded. A failure is logged and kept in
  `start_problems`, which the status payload now carries; BEGIA comes up
  without that step.
- app/drivers/udp.py: `start()` says why the channel is not listening
  (`S.udp.error`, and "error" in its stats: "not listening: port N is in
  use") and raises to its caller; the start-up logs it and goes on.
- `PUT /api/udp`: the port must be a number from 1 to 65535, checked before
  anything is kept; a failed bind puts the setting and its listener back as
  they were.

- What to do: nothing in the shell. The page does not show `start_problems`
  or the UDP error yet.

---

## 2026-11-11 — review fixes, round 5: drivers, Reconnect, the update route, the I/O check (shared `app/` and `ui/`; install with the next payload)

- ui/js/030-status.js `connFieldsFrom(st)`: the hidden `#endpoint` and
  `#opc-user` that Reconnect posts follow the status's PLC and user, so
  Reconnect goes to the PLC the page shows (on the phone's page too).
- app/drivers/opcua.py `on_bad`: a data change with a Bad status and no value
  is recorded not good, at the node's last value.
- app/drivers/s7plus: an idle poll loop reads one known tag every 5 s
  (`KEEPALIVE_S`) and reconnects on a link error; `read_values` keeps only
  lasting refusals, and only for the session; an empty BOOL answer decodes to
  None; a flatten that returns after a reconnect writes nothing; a section
  view scans the tags once.
- `POST /api/update/install`: on a PC it needs loopback, and another device
  gets 403 "an update is installed on the PC BEGIA runs on". On the phone it
  is unchanged (the request is the phone's own).
- app/routes/update.py: a stamp `vX.Y` counts as N = 0 and `-dirty` is left
  out of the comparison; the MSI and payload name patterns take a tag-exact
  name. No version is cut.
- app/state.py `polled()` and `bulk()`, app/routes/iocheck.py: an I/O check
  row is "read anyway" only by a TICKED signal; a row that is an unticked or
  removed signal is read by the check itself, after a restart too.
- app/iocheck/store.py `not_a_check`: a damaged or foreign check file is no
  check to resume (a log line); the I/O project's lists skip damaged files.
- app/pnid/store.py: a drawing's id is its folder's name;
  ui/js/295-pnid.js encodes the id in every path.
- Options: the signal-set sharing switch says that it trusts every device on
  the network.

- What to do: nothing in the shell.

---

## 2026-11-11 — the licence vectors made again; a request whose version is no number (`tests/vectors/`, `app/access/licence.py`)

- tests/vectors/licence-vectors.json is the Licence Manager's 973e900 now
  (sha256 ca2ec65bca01341e04f4e5125286b976187d95a654dde9f72ba8e014eea549ba).
  A new throwaway key signs it (c077b153b0cb4467 for c8d8fc5c4297cdd2), so
  every signed case has a new signature; the request case's host name is
  TEST-LAPTOP-3; two cases are new: `v-1e999-refused` (a licence whose `v` is
  1e999: not ok, "carries a date that is not a date") and the request
  `request-version-1e999` ("not a BEGIA licence request"). The other cases
  mean what they meant.
- `licence.read_request()`: a version that is no number raises
  ValueError("this is not a BEGIA licence request"), not OverflowError.

- What to do in the phone repo (the Licence Manager replayed the new file on
  a scratch copy of it): the phone pins the vectors of two versions back
  (ea6d8031). Take the new file with `python tools/sync_vectors.py --to <the
  phone repo>`. The shell's port (runtime/begia_shell/licence.py) then fails
  the five grace cases (it has no `grace_days`, in the format since
  2026-10-14), raises OverflowError on `v-1e999-refused`, and its parse and
  its file read do not catch RecursionError (around lines 156-157 and
  194-195): port those from app/access/licence.py.

---

## 2026-11-11 — review fixes, round 4: the recorder, the files, the licence box, the page (shared `app/` and `ui/`; install with the next payload)

- app/recording/store.py: a change stamped at or before a trial's start that
  reaches the ring after it corrects the trial's start row in place (an
  UPDATE of the seed row, or an INSERT where the start had no value), for
  texts and for seeded samples; rows stay in time order.
- app/state.py `send_all`: each page has an outbox drained by a task of its
  own; a page that has not taken a frame in 5 s (`SEND_BOUND_S`), or has 200
  frames waiting, is dropped and reconnects (its init frame brings it up to
  date). send_all waits for no page's socket any more.
- app/hub.py `walk_back`: since(), history(), texts_since() and text_history()
  walk a copy when another thread appends during the walk; no more
  "deque mutated during iteration" from the flush thread.
- Trial files have a table `link (t_ms, up)` and the meta `link_record` = "1":
  the recorder writes the PLC link's downs and ups there
  (`Recorder.mark(text, link=...)`, from push.py), and the CSV and .dat
  exports take their gaps from it alone. A file without `link_record` is
  read by the recorder's own words only: "link lost (why)", "link lost",
  "link restored".
- app/recording/trigger.py `_eval`: a last reading with good = 0 counts as
  "not looking" (None), as during a link outage: the condition keeps its last
  state.
- A new frame `{"type": "notice", "text": ...}`, toasted by every page: a
  trial that stopped unsealed ("<name>: the end of the trial could not be
  folded into the file ..."). The phone may show it the same way, or ignore it.
- `POST /api/live/export` (the old route; the page uses `/api/export/live`)
  clips its window to what Live holds (`window_s` before t1) and builds the
  file in a thread from a copy of Live's memory, as the job route does.
- `SignalCfg`: gain and offset that are not finite numbers become 1.0 and
  0.0, and ymin/ymax become None, wherever a signal comes in; PATCH
  /api/signals refuses a non-finite gain or offset with 422 ("the gain has
  to be a number").
- app/config.py: a missing config.json with its config.json.prev still there
  starts on .prev, with the same warning as the rescue (`LOAD_ERROR`).
- PATCH /api/signals/bulk refuses a non-finite gain or offset with 422, as the
  single PATCH does; a stored NaN gain saves as null and loads back as 1.0.
- app/config.py: a project's trials, csv and exports parts that name a file
  or hold a character Windows refuses fall back to the defaults; the
  recorder makes the trials folder with its parents and never raises at
  import.
- app/config.py: pc.json is written at the first start that finds none; with
  none, this PC's own fields come from the first project's config.json;
  a project file's PC fields (`tls`, `auth`, `licence`, `backup`,
  `discovery`, `startup_gate`, `window_s`, `push_ms`) are never taken.
- POST /api/signals/restore never stores a udp: row; a stored one is dropped
  at load (config._opened).
- app/hub.py `ensure`: a charted signal's ring too small for its rate (a
  rate made faster, the I/O check's small ring) is grown, its samples kept.
- The exports of a file opened with Open trial file... are named
  "<stem> (from <folder>)_grid<N>ms.csv" (`paths.export_stem`).
- POST /api/trial/start and /api/trigger/arm answer 409 while a project job
  runs ("a project is being saved or opened - start the trial when that is
  done"); a project switch checks recording/trigger/I/O check again right
  before its restart.
- PUT /api/licence/box/licences/{code} with a refusal answers 409 while the box
  holds a licence that holds for the code, unless the refusal carries a signed
  "made" date after the licence's "issued"; a refusal's "made" is part of its
  signed record now (the Licence Manager can date its refusals).
- GET /api/licence/request: off this PC and not signed in, the request comes
  with `"usage": null` (the Licence Manager reads such a request).
- Every request body is capped as it arrives (app/main.py BodyCap): 64 MB,
  1 MB on /api/licence*; over it, 413 with a sentence, chunked or not.
- The page shows the UDP stats' `error` on Setup's UDP card, and toasts each of
  the status payload's `start_problems` once ("Not started: ...").

- What to do: nothing, unless a phone test reads one of these.

---

## 2026-11-11 — review fixes, round 3: peers, the Host check, sockets, PLC logins, stamps, the licence (shared `app/`; install with the next payload)

- `/ws` closes with 4401 after a sign-out, a change of the app password or
  user name, or a session's expiry (within 5 s), after the same "auth" frame
  as at connect; the page shows the door. Loopback sockets hold no session
  and are left alone.
- A request from the device itself (loopback) must name the device in its
  Host header: `127.0.0.1`, `localhost` (or `*.localhost`), any IP literal,
  or the device's own name. Anything else gets 403 "refused: the address in
  the browser does not name this PC", and `/ws` closes with 1008 before it
  is accepted. The WebView's `http://127.0.0.1:8080` passes; a request with
  no Host header passes.
- app/net/peers.py `plain_url` / `urls`: another BEGIA is asked only at the
  address its answer came from (http or https, host and port only), never at
  loopback or one of this device's own addresses. app/net/tracking.py reads
  an answer up to 1 MiB within its time and ends its look after 10 s;
  app/iocheck/sharing.py skips a search answer over 4096 bytes.
- app/routes/connections.py: `POST /api/path/check` and `POST /api/connect`
  use a saved login only for the address it was saved for (`_saved_login`);
  an S7 connection keeps its PLC password through a save and a Reconnect.
- app/drivers/opcua.py `_not_ahead`: a source stamp more than 5 s ahead of
  the device's clock is stamped now, and the offset is measured again at the
  watchdog's next tick. app/drivers/s7plus/driver.py: each value of a sweep
  carries its own request's answer time.
- app/access/licence.py: on the phone and in the exe `status()` takes the
  device, the day and "a licence is asked" from nobody. It works the device's
  codes out itself, once a run (`_own_codes`), so `refresh()` keeps the
  device found at start. `verify()`, `load()` and `parse()`: a number that
  reads as infinity (1e999) or a text nested too deep is a sentence or "no
  licence", never an exception (`POST /api/licence` answers 400 for it).
- app/recording/origin.py: on the phone and in the exe it asks the licence
  module for the device's codes instead of taking its caller's list; a pack
  is read in the order of the device's codes, as `pick_from_pack` does.

- What to do: nothing, unless the shell or a phone test (a) opens BEGIA
  under a name that is not `127.0.0.1`, `localhost` or an IP, (b) calls
  `licence.status()` with a device of its own choosing - on the phone that
  is ignored now, so hand the identity over as the shell does
  (`BEGIA_DEVICE_ID`) - or (c) expects a socket to stay open after a
  sign-out.

---

## 2026-11-11 — review fixes, round 2 (shared `app/` and `ui/`; install with the next payload)

- app/recording/paths.py `ro_uri`: every read-only trial URI is escaped now
  (`file:///...?mode=ro`, through `opened.file_uri`), app/push.py,
  app/routes/ws.py and app/recording/backup.py included. A "#" or a "%" in
  the data folder's path no longer breaks reading trials.
- app/drivers/udp.py: a NaN or infinite REAL is dropped, never put into the
  hub, as the S7 and OPC UA drivers already drop one; a live frame no longer
  carries a NaN from the UDP channel.
- `SignalCfg.color` keeps only a colour: `#rgb`, `#rgba`, `#rrggbb`,
  `#rrggbbaa`, or a colour's name (letters only, at most 20). Anything else
  becomes "" (the palette's colour) wherever a colour comes in: PATCH
  /api/signals, a CSV, a signal set, a shared set, a project. The page
  escapes a colour wherever it writes one into markup.
- ui/js/220-analysis-chart.js: the A/B marker table escapes a signal's name,
  unit and colour.
- app/recording/trigger.py: the stop condition's baseline is taken at the
  fire itself, so a stop that rises before the next tick stops the trial.

- What to do: nothing, unless a phone test reads one of these.

---

## 2026-11-10 — a bug report's id is a UUID; two trials in one second keep both (shared `app/`; install with the next payload)

- `POST /api/bugs`: `report_id` is a UUID (8-4-4-4-12 hex digits) or left
  out (the server makes one). Any other id is refused with 422, "the
  report's id is not one BEGIA makes". The outbox writes, reads and removes
  only its own files.
- app/recording/store.py: a start whose file name is taken (same name, same
  second) takes `<name>_2.db`, `_3`; a failed start removes only the file it
  made itself.
- What to do: if the phone queues bug reports with an id of its own, make
  it a UUID.

---

## 2026-11-09 — Open trial file…: a loose trial read where it lies, on the PC only (shared `app/` and `ui/`; install with the next payload)

- New endpoints: `GET /api/trials/opened` answers `{here, files}`;
  `POST /api/trials/open-file` (`{path}`, or the PC's Open box) and
  `POST /api/trials/close-file` (`{file}`) answer 403 unless the page is on
  the PC's loopback, and 403 on Android (`licence.on_android()`), so on the
  phone `here` is false and the Trials list's "Open trial file…" button
  stays hidden.
- A file opened on the PC has a name of its own, "~" and 12 hex digits and
  ".db". Every `/api/trials/{fname}/...` read route takes it; PATCH and
  DELETE answer 403 for it. The list of the project's trials
  (`GET /api/trials`) does not change.
- app/recording/paths.py: `trial_file(fname)` and `ro_uri(path)`; the
  readers (viewer, export_csv, export_dat) go through them. For the
  project's own trials nothing changes.
- What to do: nothing. A phone viewing the PC's BEGIA would see a file the
  PC opened on its own line, and can read it like any trial.

---

## 2026-11-09 — Setup's Rack/Slot row, and three choices without a dash (shared `ui/`; install with the next payload)

- ui/css/100-ui-pass.css: Rack and Slot are one row of four columns
  (`.cv-two`, its labels `display: contents`), so Rack's box starts where the
  other boxes start; a tap on "Rack" or "Slot" still focuses its box.
- The texts: the protocol's option reads "S7comm-plus" (its old
  " — SIMATIC S7-1200/1500" is the option's title now), an empty choice
  reads "None" (Setup's signal set, the trial view's overlay), and a saved
  password's placeholder reads "Saved; type to replace".
- What to do: nothing, unless a phone test reads one of the old texts.

---

## 2026-11-09 — a second licence check before a trial; the payload without docstrings (shared `app/`; install with the next payload)

- app/recording/origin.py: before a trial starts (the Start button and the
  trigger both), the licence file is checked again with its own copy of the
  keys: signed by MG Victus, a BEGIA licence, naming one of the device's
  codes. On the phone it runs too (Chaquopy is "needed"). It never refuses
  what app/access/licence.py accepts (tests/py/test_origin.py replays the
  vectors). If a phone ever shows "No trial starts: this copy of BEGIA or its
  licence has been changed", send me the licence.json it holds.
- tools/make_payload.py compiles with optimize=2: the payload's .pyc carry
  no docstrings and no asserts. Nothing in app/ reads either. If the shell
  ever read a module's __doc__, it would now get None.

---

## 2026-11-09 — examples without one plant's names (shared `ui/`; install with the next payload)

- Words only:
  - js/090: the licence door's "type the laptop's address first, e.g. …"
    now gives 192.168.20.114.
  - js/160: the phone card gives the same address.
  - js/135: Change block's help reads "1MKL908 to 1MKL909".
  - js/288 and index.html: the I/O check reads "such as 1PIT940".
  - js/295: the P&ID page's help reads "1PIT 101, ZSO 913".
- Nothing to do beyond the next payload.
- If the phone repo's tests or docs hold a real plant's addresses, site
  names or tag numbers, the desktop's rules apply there too:
  - addresses: 10.6.70.N becomes 192.168.20.N, and 10.249.188.N becomes
    192.168.30.N;
  - site names: Site A, Site B, Office;
  - a tag's 3-digit number takes 9 as its first digit (1ABC923 becomes
    1ABC923);
  - the simulator's own names (HPU_1ZSO101 and the rest) stay.

---

## 2026-11-09 — commas instead of " · " (shared `ui/`; install with the next payload)

- js/267: the home tiles' lines ("Connected, Simulator", "38 signals, 38
  read", "2 trials, newest: Run 2", "Licence: Plant A, 120 days"); js/260:
  a trial's line in the list ("252.6 s, 0 events, 672 kB") and its hints.
- Every other line of BEGIA-Local's too: the recording line (js/230), a
  trial's header and stats (js/240), hover times "+1.234 s, 12:00:01"
  (js/210, 185, 240), the connection's line (js/150), the licence card
  "Valid, ends in 14 days" (js/095) and the door's licence line (js/090),
  toasts and hints. The phone card (js/160): "BEGIA 0.9, 640, shell 1.2
  (APK …)"; a laptop found on the network "LAPTOP-A (PC) at
  10.0.0.20:8443".
- What to do: nothing, unless a phone test reads one of these lines: it
  says ", " (or "; ", or " at ") where it said " · ".

---

## 2026-11-08 — a trial's signals take a colour (shared `ui/`; install with the next payload)

- js/240: a trial chart's swatch is a colour picker (PATCH /api/signals
  color for a signal in the list; else kept per trial in localStorage
  "trial_colors:<file>"). trialColor() says a chosen colour first.
  That redraw, and the head's format chip, go through
  redrawTrialInPlace(): the time span and the scroll are kept.
- Bug report #2 (tablet): on 640 a chart's "No data" sits clear of its
  header at tablet and phone size, and a WORD or INT's views are in the
  signal's long-press menu ("Shown as"). Nothing changed for it.
- What to do: nothing.

---

## 2026-11-08 — the I/O check selects and clears, never ticks (server + shared `ui/`; install with the next payload)

- The I/O check's words: tick / ticked / untick are now select / selected
  / clear in js/280-289, js/295 and the Inputs tooltips in index.html.
- Some answers' `detail` texts changed with them:
  - `POST /api/iocheck/start`'s 422: "nothing is selected on the right of
    the Inputs tab … - select the DBs to search there first", "the selected
    DBs … clear some on the right", "select the DBs to search on the right
    of the Inputs tab, and search those";
  - `POST /api/iocheck/areas/remove`'s 404: "none of those is selected on
    the right";
  - a skip reason: "… - select its parts"; OPC UA's "an array - select its
    elements";
  - `POST /api/pnid/drawing/{id}/use`'s 422: "no tag is selected".
- js/289 (the I/O project) joins its lines with commas and colons ("note,
  who"; "12:01, Anna (LAPTOP-2): OK"; "Unsure: to be checked again").
- **To do on the phone:** a test that reads one of these texts needs the
  new words; nothing else.

---

## 2026-11-08 — the last standard words in Signals, Setup and the P&ID (shared `ui/`; install with the next payload)

- Load…, Select all shown, Not in a chart, (not found), Expand / Collapse
  its tags, Search the PLC…, and the New chart box with Create.
- No CSS capitals: the Signals table heads, Analyse's list heads, "Picked
  (3)", "Not writing" and the like read as written.
- What to do: nothing.

---

## 2026-11-08 — the words on chips and states (shared `ui/`; install with the next payload)

- The phone shows the new words: Armed / Disarmed / Off chips, Arm and
  Live buttons, "Recording 00:04", "Stopping", a chart's "Live" / "No
  data", commas in the Acquiring chip and the Signals summary, and the
  heads "The laptop" / "This phone" (js/160 writes `This ${device}`).
- What to do: nothing, unless the shell reads one of these texts.

---

## 2026-11-08 — the I/O check's words without capitals and dots (shared `ui/`; install with the next payload)

- The I/O check's labels are in sentence case: css/150, 155 and 159 no
  longer set `text-transform: uppercase` or letter-spacing. That covers
  the phone's suite switch (still AN / I/O on a phone), its "To check"
  list title and the popup's chip and labels. The check table's heads are
  written in sentence case in index.html.
- Words joined by " · " now use a comma; counts in headings go in
  brackets ("1. What to check (12)", "To check (nothing yet)"). js/280-289
  and 295; `ioiOverlapLabel` (the tracking question) reads "DI_01:
  LAPTOP-A's I/O check".
- No endpoint, payload or CSV changes.
- **To do on the phone:** a boot or UI test that reads these words needs
  the new ones; nothing else.

---

## 2026-11-08 — Options as a parameter list (shared `ui/`; install with the next payload)

- The phone's Options is the new page: stacked rows (the name, the control,
  then Kept on as a small tag and What it does), Find a setting at the top,
  no "?" buttons. Every control keeps its id; the `ov-q-*` note ids are
  gone, and the layout, time, date and text size choices are names only.
- The theme "system" is now named "Engineering, as Windows".
- What to do: nothing, unless the shell's own screens point at an `ov-q-*`
  id or read a choice's label.

---

## 2026-11-08 — leaving the simulator asks before any PLC (server + shared `ui/`; install with the next payload)

- `POST /api/sim/stop` no longer starts the driver on the PLC parked behind
  the simulator: the state stays `disconnected`, the answer is
  `{"ok", "endpoint", "asks"}`. The status gains `sim_left` (bool) and
  `plc_name`; while `sim_left` is true every page shows the start-up door
  (after the start, in an overlay, `#plc-overlay`), whatever `startup_gate`
  says. `POST /api/welcome/skip` and any connect clear it.
- `POST /api/profiles/load` over a running simulator stops it and dials
  nothing; a profile saved on the simulator starts the simulator. A start
  whose simulator does not come back dials nothing either.
- What to do: nothing - the phone runs the same server and the same door.

---

## 2026-11-08 — the connection's mark without a dot (shared `ui/`; install with the next payload)

- The connection strip's words (js/030 `connMark`) read "S7
  192.168.30.7:102", "OPC UA 10.0.0.5:4840", "Simulator localhost:4875";
  they had " · " between the protocol and the address.
- Everything else in this change is the desktop's Engineering layout,
  which the phone does not show.
- **To do on the phone:** a boot test that reads the strip's text needs
  the new words; nothing else.

---

## 2026-11-06 — two new themes, Graphite and Fieldbus lilac (shared `ui/`; install with the next payload)

- The phone's Options > Theme list grows by two: ids `graphite` and
  `fieldbus` (js/100 `THEMES`, js/110 `THEME_DEFS`, css/110). `ui/boot.html`
  knows both ids too, so a shell that hands one to the boot page shows it in
  that theme rather than the house palette.
- What to do: nothing, unless the shell keeps its own list of theme ids or
  colours (the splash, the status bar colour): then add the two - their
  page colours (`THEME_META`) are `#20201e` and `#201f23`.

---

## 2026-11-06 — shown or hidden is an eye, a tick is Read (shared `ui/`; install with the next payload)

- The phone sees it: Live's signal list (js/070) draws its show/hide boxes
  as eyes - `input.eye-tick` (css/030), still checkboxes, the hidden state
  unchanged (`hiddenSigs`, this device's localStorage). On a phone the eye
  is 22x34 px, on a tablet 26x34 px - the tick's size.
- The signal table's tick column is headed "Read"; the Read ticks' tooltips
  changed. Live's tree view is no longer capped at 300 px.
- What to do: nothing.

---

## 2026-11-06 — a trial records only the selected signals (server + shared `ui/`; install with the next payload)

- The phone records the same way: `POST /api/trial/start` and the trigger's
  start hand the recorder only the signals with `active` true
  (`config.recorded_signals`); a signal not selected has no column in the
  trial file. Files recorded before are unchanged.
- js/220 + css/080 (shared): Analyse's min / max / Auto sit on the signal's
  own line.
- What to do: nothing.

---

## 2026-11-06 — standard words on buttons, menus and dialogs (shared `ui/` + one route; install with the next payload)

- Many visible labels changed (docs/STANDARD-TEXTS.md has every one): for
  example Rename, Remove, Replace, Add all, Reset zoom, Resume live,
  Collapse / Expand, Select / Clear, "…" on commands that ask first.
- js/050 `ask()` takes a field with `browse` (a path box + Browse…).
- `POST /api/project/pick` (Browse…: Windows' own box, on the PC only; a
  phone gets 403).
- **To do on the phone:** a boot test that finds a button by its old text
  needs the new one; nothing else.

---

## 2026-11-05 — S7 or OPC UA beside the connection, not on every row (shared `ui/` only; install with the next payload)

- js/030 `connMark(status)`: "S7 · host:102", "OPC UA · host:4840",
  "Simulator · host:port". The header's `#conn-text` says it while
  connected, in place of the raw endpoint.
- Live's signal list (js/070) and the chart headers (js/180) carry no S7 /
  UA chip any more. On the Signals page a row keeps it only when the list
  mixes S7 and OPC UA (js/120 `protoMixed` / `protoMixedNow`).
- **To do on the phone:** nothing; a boot test that looked for `.proto` in
  Live's list finds none now.

---

## 2026-11-05 — the File menu's projects, and every page starts again in a new project (shared `ui/`; install with the next payload)

- `ui/js/108-project.js` gains the File menu's commands: `projectNew`,
  `projectOpen`, `projectRecentItems`, `projectSave`, and the cover
  `projectCover`. They are the Engineering window's, on the PC itself; the
  phone shows none of them.
- **The phone sees one thing:** `js/020 handleMsg` now reloads the page when
  an init frame's `project.file` is another than the one it shows
  (`projectSwitched`). After the PC opens another project, a phone's page
  reconnects and starts again in it, as after an update.
- js/108 is the one owner of the project for every layout: `projectNow`,
  `projectTake`, `projectSwitched`, `projectCover`, `projectJob` /
  `projectJobTake`, `projectPost`, `projectSize`. js/139's Project card uses
  them. js/020 hands the init frame's `project`, the `project` frame and
  `project_job` to js/108 only.
- **To do on the phone:** nothing, if a reload of the page on reconnect is
  fine in the shell, as it is after an update (`build` changed).

---

## 2026-11-05 — the Project card (shared `ui/`: js/139-project.js, css/119-project.css; install with the next payload)

- New shared files: `ui/js/139-project.js` and `ui/css/119-project.css`,
  and the card's markup at the top of Setup (`#proj-card` in
  `#conn-view`). The card shows only on the PC's own pages: never in the
  phone layout, never on a page of another device, and never when `GET
  /api/project`'s new `opens_projects` is false - which it is on the phone's
  own BEGIA (a phone or a tablet).
- js/020: the init frame's `project` is taken first - a page that reconnects
  onto ANOTHER project (a switch's restart) loads again, whole; the
  `project` frame (a rename) and the `project_job` frame are taken too.
- What to do: nothing. The phone's pages never show the card.

---

## 2026-11-05 — a project saved as, packed, unpacked: the PC's jobs (server; install with the next payload)

- New routes, the PC's own (403 from another device and on the phone):
  `POST /api/project/save-as {name, parent?, trials, from?}`, `POST
  /api/project/pack {dest?, trials}`, `POST /api/project/job/cancel`; and
  `POST /api/project/open` takes a packed `.zip` too.
- Read anywhere: `GET /api/project/trials` ({count, bytes}), `GET
  /api/project/job` ({kind, name, done, total, state, error} or {}).
- The status frame gains `project_job` (the same, or null), and a
  `{"type": "project_job", "job": {...}}` frame goes out twice a second at
  most while one runs. A phone following the PC may show it; it starts none.
- What to do: nothing.

---

## 2026-11-05 — projects opened and made: the PC's routes, and `ask_first` (server and page; install with the next payload)

- `GET /api/project` and the init frame's `project` gain `default_parent`
  (where a new project's folder goes: Documents\BEGIA projects, or where
  the last one was made).
- New routes, the PC's own - 403 from another device and on the phone
  itself: `POST /api/project/open {file?, name?, parent?}`, `POST
  /api/project/new {name, parent?}`, `GET /api/projects/recent`, `POST
  /api/projects/recent/forget {file?, all?}`. A refusal carries `why`
  (recording, trigger, iocheck, held + `who`, readonly + `offer`, share,
  exists, gone, not-project) beside `detail`.
- The status frame gains `ask_first`: true only in a BEGIA restarted into a
  project, never on the phone. js/090 (shared) shows the welcome door while
  it is true, whatever `startup_gate` says.
- `projects.json` in the data folder lists the projects opened: on the
  phone, only its first project.
- What to do: nothing.

---

## 2026-11-05 — the open project's name on screen, Show in folder (shared `ui/` + one route; install with the next payload)

- `ui/js/108-project.js` (new): `projectNow` and `projectTake(p)`, fed by
  the init frame's `project` and by `{"type": "project"}` frames (js/020
  `handleMsg`). The phone shows none of it:
  - the Project tree's row and the status bar's place are the Engineering
    window's;
  - Options > This machine is the desktop's (`ov-desktop`);
  - the name box is the Engineering window's, on the PC itself. A phone's
    project is named after the phone and never asks.
- `POST /api/project/show`: Explorer at the project's file, on the PC
  itself. 403 from another device; 400 where there is no desktop - a
  phone's own BEGIA answers 400.
- `app/filedialog.py` (new): Windows' Open, Save and folder boxes for the
  File menu's routes (BEGIA-Local's next steps). On a phone it raises
  `Unavailable`, and those routes answer 400 "give a path".
- **To do on the phone:** nothing.

---

## 2026-11-05 — signal sets are files in the project (server; install with the next payload)

- The phone's sets are files now: `<data folder>/Signal sets/<name>.signalSet`,
  in the .signalSet format. The first start of this build writes them from
  the configuration's sets; from then on the folder is the list. The routes
  (`/api/signalsets*`) are as they were.
- A `.signalSet` the shell copies into that folder is listed at the next
  `GET /api/signalsets` - another way in for the share sheet beside `POST
  /api/signalsets/import` (which asks when the name is taken; a copy into
  the folder replaces a file of the same name).
- A configuration loaded in place (`POST /api/profiles/load`) moves the sets
  it replaces into `Signal sets/Set aside/<date time>/`, never deletes them.
- What to do: nothing required.

---

## 2026-11-05 — the configuration in two parts, and linked Y axes in the project (server and page; install with the next payload)

- Every save writes three files in the data folder: config.json, whole and
  first, as before; `pc.json`, this device's own settings (`tls`, `auth`,
  `licence`, `backup`, `discovery`, `startup_gate`, `window_s`, `push_ms`);
  and the project's `<name>.begiaproject`, the rest. The phone's first
  project still reads config.json, with pc.json's settings laid over it
  unless config.json is the newer (an older build put back wrote it).
- Linked Y axes are the project's: `axis_links` in the configuration (a
  trace's node id -> the one it shares a Y scale with). `PUT
  /api/axis-links {links}` saves them all, and every page gets
  `{"type": "axis_links", "links": {...}}`; the init frame carries
  `axis_links`. The page (js/070, js/020) takes them from there. What a
  browser kept in its localStorage `axis_links` goes into the project
  once, while the project has none. Shown or hidden traces stay in the
  browser.
- Loading a saved configuration (`POST /api/profiles/load`) keeps this
  device's own settings.
- `POST /api/project/save` writes it all now (the PC's Save project,
  Ctrl+S): 403 from another device.
- What to do: nothing; the page's side is in the shared ui/ files.

---

## 2026-11-05 — CSV exports as jobs, with a popup (shared `ui/` + new routes; install with the next payload)

- Every trial CSV and Live's CSV is now made as a job, with a popup while it
  runs (`ui/js/263-export.js`, `exportCsv` / `exportTrialsCsv`; styles
  `#xp` in css/100). The popup shows only when the export takes longer than
  600 ms.
  - The page starts the job with `POST /api/export/trial {file, grid_ms,
    sep, decimal}` or `POST /api/export/live` (Live's body, as
    `/api/live/export` takes it). Both answer 202 with the job:
    `{id, state, done, total, name, size, error, secs, url, cancelling}`.
  - It asks `GET /api/export/jobs/{id}` after 120 ms, then every 400 ms.
    `state` is running, ready, failed or cancelled; `done` of `total` are
    rows of the grid.
  - `POST /api/export/cancel {id}` stops the job between two rows.
  - When the job is ready, the page clicks a link to `url`
    (`/api/export/jobs/{id}/file`): a plain GET, served as an attachment
    with a `Content-Disposition` name.
- **The file can be fetched again** for 10 minutes, so the shell's
  DownloadListener (3.9: it fetches BEGIA's own address a second time,
  after the WebView's request) gets the whole file. No blob is used
  anywhere.
- Fixed: Live's old `GET /api/live/export/{xid}` gave its file only once:
  if the WebView's own request reached BEGIA first, the shell's fetch got a
  404. It now serves the file as often as asked for 5 minutes.
- **To do on the phone:** nothing for the shell, if 3.9's DownloadListener
  saves `/api/export/jobs/{id}/file` as it saves a trial's CSV.
  - A boot test can press a trial's CSV in the Trials list. It should see the
    popup or the toast "exported "<name>" as CSV", and a file in Downloads.
  - A read-only copy (the lock refused) takes the three POSTs, as it takes
    `/api/live/export` (`READ_ONLY_OPEN`).
  - The plain `GET /api/trials/{f}/export.csv` stays.

---

## 2026-11-05 — the open project: `GET /api/project`, and `project` in the init frame (server; install with the next payload)

- A project is a folder with a `<name>.begiaproject` file in it
  (docs/PROJECT-DESIGN.md, docs/PROJECT-CONFIG-PATHS.md). The phone's data
  folder is its first project: at the first start of this build its file is
  written there, named after the phone (`BEGIA_DEVICE_NAME`, as a licence
  request names it), never asked (the owner, 2026-11-05).
- `GET /api/project` answers `{name, file, folder, first, format,
  needs_name, parts}`. The init frame carries the same as `project`, and a
  `{"type": "project", "project": {...}}` frame follows a rename.
- `POST /api/project/name {name}` belongs to the PC: from another device it
  answers 403. On the phone's own BEGIA it works, but nothing asks for it.
- Nothing else changes yet: config.json is read and written as before. New,
  Open, Save as and Pack come in later steps, and the phone gets none of
  them (design section 6).
- What to do: nothing now. The shell may show the project's name later.

---

## 2026-11-05 — a search finds a tag by its TIA comment (server; install with the next payload)

- `GET /api/search` adds, after the hits found by name or address and
  before the near ones, the tags whose TIA comment holds the query's words
  (app/search_match.py's rules). Such a hit has `"by": "comment"` and
  `comment`; the answer gains `by_comment` (how many), and `total` and
  `near` count them. A comment that holds the query as typed sends the
  near names away, as a name does. A query starting with % is an address
  only, as before.
- Where the comments come from (app/iocheck/comments.py,
  routes/tiacomments.py): `tia-comments.json` beside config.json, per PLC
  (its tracking fingerprint), filled by `POST /api/iocheck/import` (every
  commented row of the table, before the tags are added - kept even when
  the PLC is not connected; not on `dry`), the I/O project's tag list and
  CAx imports on apply; plus the open I/O project's and the Inputs list
  rows' own comments.
- Both drivers gain `rows_for(names, show)`: the search's own row for a tag
  by its TIA name.
- The comment pass never fails a search: failing (the PLC gone between the
  search and `rows_for`, the book unreadable), `/api/search` answers what
  the names and addresses found - the driver's answer untouched, no
  `by_comment` - and begia.log says it once while it lasts. A spoilt
  `tia-comments.json` is begun again by the next import, never stopping it.
- `/api/browse` and `/api/search` rows without a comment of their own take
  the one known by name (as they took the open project's).
- `taglist.parse` returns `comments` beside `tags`.
- **What a phone sees:** the same search. It finds tags by their comments
  once a tag table was imported on that phone (Inputs > Import a tag
  table) or its open I/O project holds them - the book is the phone's own
  data folder's, under the PLC it was imported for. With none imported
  there, a phone finds by name and address only, as before.
- `tia-comments.json` is a site's own, as config.json is: tools/make_payload.py
  and make_handout.ps1 refuse it (and `share-log.json`), and .gitignore
  keeps both out of the repo.
- **To do on the phone:** nothing.

---

## 2026-11-05 — Add signals redesigned (shared `ui/` + one server field; install with the next payload)

- The `#picker` markup is new: `.pk-main` holds `.pk-left` and `.pk-right`.
  - `.pk-left` holds the search, `#pk-count`, `#search-view`, and
    `.pk-body` with `#search-results` / `#tree`.
  - `.pk-right` holds `#pk-sheet`, `#pk-chips`, the radios `name="pk-to"`
    (chart | one | each | none), `#pk-to-chart`, `#pk-to-name`, `#pk-to-note`
    and `#btn-add-selected`.
  - `.pk-foot` holds `#index-status`, `#btn-plc-refresh` ("↻ Read again")
    and `#pk-cancel`. `#pk-proto` is the S7 / OPC UA link.
  - Gone: `#add-paneto`, `#btn-browse-plc`, the picker's `nav.conn-proto`.
- js/040: `pkTo()`, `pkPaneFor()`, `pkChartChoice()`, `pkChartNow()`,
  `paintPkChips()`, `pkRowExtras()`, `paintPkProto()` (called from js/140
  paintConnProto), and `pkBodyKey()` (the rows' keys).
  - localStorage `add_paneto` is now one | each | none | chart, with
    `add_paneto_chart`.
  - A bulk add may send `pane: -2` (no chart).
- Server: `/api/search` hits and `/api/browse` rows carry `comment` when the
  open I/O project knows the tag's TIA comment
  (routes/signals.py `with_tia_comments`). Nothing else in their shape
  changed.
- **To check on the phone:** the picker is stacked with the sheet at the
  bottom, the sheet's line opens it, and Add is thumb-sized. Rows hide the
  node id and the protocol chip.

---

## 2026-11-05 — the Signals page redesigned (shared `ui/` only; install with the next payload)

- ui/index.html `#signals-view` is new:
  - One `.sig-toolbar`: `#btn-sig-add`, `#btn-tag-table`, `#btn-sig-sets`,
    `#sig-filter`, `#sig-kind`, `#sig-view` (data-view chart | list |
    tree), `#sig-summary`, `#btn-sig-more`.
  - `.sig-sets` is a panel now, under Signal sets ▾.
  - Quick add is the line `.sig-quick` (`#sig-new-name`).
  - `.sig-work` holds `#sig-table-wrap` and `#sig-props`.
  - Gone: `#btn-new-group`, `#sig-activate-all` and `#sig-deactivate-all`
    (now ⋯ items), the page's `nav.conn-proto`, and `tr.addrow`.
- New files: ui/js/137-sigpage.js (the commands, the sets menu and panel,
  ⋯, Columns…, the picked signal's panel, the live values) and
  ui/css/118-signals.css. The payload carries every file under ui/, so
  nothing to list; a shell with its own list of scripts must add them.
- The table (js/120, js/130) is grouped by chart by default:
  - Rows `tr.sig-chart[data-chart]`, `tr.sig-add[data-add]` and
    `tr.sig-chart-empty`.
  - Columns are kept as localStorage `sig_columns` {order, hidden}.
    `sig_cols` is no longer read.
  - New keys: `sig_by_chart`, `sig_sort`, `sig_charts_folded`.
- `openPicker({kind: "add", chart})` presets the chart: `#add-paneto`
  gains "→ into <chart>" for that opening only, and bulk and single adds
  send that `pane`.
- No server or endpoint change.
- **To check on the phone:**
  - The toolbar wraps to the width. The chart rows fold.
  - The phone hides the right panel and the Scale, Unit, Rate, Type and
    Colour cells. Edits there go through the row's menu as before
    (a long press).
  - Signal sets ▾ opens as a menu, and its panel takes the screen's width.

---

## 2026-11-04 — the BEGIAs on this network and the signal sets they share (server + shared `ui/`; install with the next payload)

- The "BEGIA?" answer (routes/hosting.py) gains `shares` (true/false):
  this configuration's signal sets are shared on the network
  (`AppConfig.share_sets`, off by default). Nothing else in it changed.
- New routes (app/routes/netshare.py; docs/NETWORK-SHARING.md has the
  table): `GET /api/network/begias[?fresh=1]`, `GET /api/share`, `POST
  /api/share/switch {on}` (this machine only), `POST /api/share/fetch {id}`
  (the sharer's set names, asked by this BEGIA) and `{id, set}` (that set's
  .signalSet file, `other_plc` beside it), `GET /api/share/log`, and `POST
  /api/share/sets {id, name, device}` / `POST /api/share/set {..., set}` -
  open to the network, served only while the switch is on and only to a
  licensed BEGIA whose "BEGIA?" answer has that id, name and device, from
  the address the request comes from. A set taken is written down
  (share-log.json beside config.json).
- A phone asks and is asked as a PC is: its id, its licence's name, device
  "phone". For a phone to be served, it must answer "BEGIA?" (discovery
  on) and be licensed.
- New ui/js/112-network.js and ui/css/116-network.css: Options' part in
  Access and sharing, which the phone hides with the rest of that group.
- `BEGIA_DISCOVERY_ASK` (ports, comma-separated): the search asks on each.
  Unset, the one port, as before.
- **To do on the phone:** nothing now. Later (design section 6): load the
  sets a laptop shares, through `POST /api/share/fetch`.

---

## 2026-11-04 — a signal set as a file (.signalSet) (server + shared `ui/`; install with the next payload)

- New: `GET /api/signalsets/file?name=` downloads a set as `<name>.signalSet`.
  The file is JSON, made by app/signalset_file.py: `{"begia":
  "signal-set", "v": 1, name, made, build, signals, groups, charts, plc}`.
- New: `POST /api/signalsets/import` with `{file, taken: "" | "replace" |
  "keep"}`. A name already taken answers 409 `{taken, keep}`.
- `POST /api/signalsets/load` now takes `anyway`. A set made on another PLC
  answers 409 `{other_plc: true}` without it.
- A saved set now also keeps `charts` and `plc`.
- js/070: Save to file… and Open from file… beside the sets; a `.signalSet`
  dropped on the window opens; Load goes through `loadSetAsked`.
- **To do on the phone** (PROJECT-DESIGN.md §6, BEGIA-Android): open a
  `.signalSet` from the share sheet or the file chooser, handing its text
  to `openSetFile` or POSTing it to `/api/signalsets/import`. A load from the
  phone that answers 409 `other_plc` should ask, then send again with
  `anyway`.

---

## 2026-11-04 — a signal set saved on the simulator before its new names loads with them (`app/`; install with the next payload)

- New in app/config.py: `move_sim_rows(rows)`. It makes the same move as
  `migrate_sim_cabinet_names`, but for any rows: an old cabinet id
  (`"DB_Cabinet"."DI_01"`, `DO_01`) goes onto its new one, with name and
  path. `POST /api/signalsets/load` uses it while the simulator is the
  connection (`cfg.sim.enabled`). The stored set is unchanged, and a real
  PLC's load moves nothing.
- **To do on the phone:** nothing. A set saved on the phone's simulator
  before 2026-11-02 now loads with the new names.

---

## 2026-11-04 — units under the Y axes in Analyse and the trial viewer (shared `ui/`; install with the next payload)

- New in js/170: `unitRowAxis(axisStyle)` and `unitRowH()`. This is a time
  axis with no times, ticks or grid, one line of text tall, for
  `axisUnitPlugin` to write the units in. Analyse (js/220) and the trial
  viewer (js/240) use it as axes[0] where they have an analog axis.
- A trial's analog chart is now `trialChartH()` tall: 160 plus that row.
- `axisUnitText(onAxis, mode, unitOf = liveUnit)` now takes a reader for
  the units; Analyse and the viewer pass `shownUnit`.
- `axisTagPlugin` keeps a tag inside its plot's height.
- **To do on the phone:** nothing, unless a phone test measures a trial
  chart's height: it is about 21 px taller now.

---

## 2026-11-03 — readings keep their width (shared `ui/`; install with the next payload)

- js/070 `paintReading(el, text, sig)` now writes every reading: a chart
  header's `.val`, a card's `.sig-val` and the rate `.ph-rate`. It holds
  the widest text shown so far as the CSS variable `--wide`, in ch.
  `holdWidest` sizes a first value from the widest of the store's minutes,
  and a BOOL starts at FALSE's width. Each layout's CSS, the phone's too,
  takes `var(--wide, 0px)` into its min-width.
- **To do on the phone:** nothing, unless a phone test reads a reading's
  width or sets a min-width on `.val` itself.

---

## 2026-11-03 — deleting a chart asks which; a signal in no chart is pane -2 (server + shared `ui/`; install with the next payload)

- A signal's `pane` may now be **-2: in no chart** (js/070 `NO_CHART`). It
  is still read and recorded. `buildCharts`, `chartPanes` and `panesInUse`
  leave it out. The Live list shows it in a "Not in a chart" tile
  (`.none-tile`) after the charts' tiles, and Analyse groups it under "Not
  in a chart now". `PATCH /api/signals` and `/api/signals/bulk` take -2.
  The server's repoint and change-block keep -2; only a string's -1 gets a
  chart again.
- js/070 `deletePane` asks through the new js/050
  `askChoice(text, choices, opts)` (`ask({ choices })`: buttons one under
  the other, the answer `{ choice }`, Cancel focused). "chart" sends
  `PATCH /api/signals/bulk` with pane -2; "all" runs `removeSignals` and
  then `PUT /api/pane`. The Strings chart asks the same question (js/185
  `deleteStringsChart`).
- **To do on the phone:** if the Android app reads `/api/signals` itself
  (outside the shared `ui/`) and groups signals by `pane`, skip -2 as it
  skips -1.

---

## 2026-11-03 — a signal's menu deletes it from the signal list (shared `ui/`; install with the next payload)

- js/055 `signalMenu(sig, chart, opts)` has a new item before the chart's
  own link: "Delete from the signal list…" (danger). When `sig` is one of
  several picked it covers them all. `deleteFromSignalList(sigs)` asks
  through `askConfirm` with the new `cancelFocus` (js/050: the dialog starts
  on Cancel), then calls `removeSignals` (js/120: `DELETE /api/signals` or
  `/api/signals/bulk`; its Undo is `/api/signals/restore`). Not offered for
  UDP; greyed out while recording. The Signals table's own row menu passes
  `{ inTable: true }` and keeps its Remove.
- **To do on the phone:** nothing. A long press on a reading or a list row
  shows the new item.

---

## 2026-11-03 — a drag of picked signals carries them all (shared `ui/`; install with the next payload)

- js/070: `dragGroup(sig)` is every `heldSigs` signal when the one dragged
  is picked, else that signal alone. `moveSignalsTo(group, pane, before)`
  moves them with one `PATCH /api/signals/bulk`, one reorder and one rebuild;
  `patchSignalsPane` does the write. `moveSignalTo` is now
  `moveSignalsTo([sig])`. When the Live list's grip carries several, its
  ghost says "N signals"; a chart's drop (js/180) and the Project tree's
  (js/105) carry the same group.
- **To do on the phone:** nothing. A phone has no Ctrl/Shift picks, so its
  drags still carry one signal.

---

## 2026-11-03 — a tablet's chart header keeps its readings (shared `ui/`; install with the next payload)

- A chart header's name is now a `.nm-run` span inside `.nm` (js/180
  buildCharts, every layout; `.nm`'s text is unchanged). With
  `data-device="tablet"` (css/130-tablet.css) an open chart's readout
  strip is a size container (`ph-sigs`) and a readout is at most its width
  (`max-width: 100cqi`), the name cut at its start; under 320 px the
  address (`.ph-addr`) is hidden. Phones and PCs are unchanged.
- **To do on the phone:** nothing, unless the Android tablet's tests read a
  header name's child nodes or expect a readout wider than its strip.

---

## 2026-11-03 — each chart reading's read rate (shared `ui/`; install with the next payload)

- A chart header's readout (js/180 buildCharts) ends its address line
  (`.ph-row2`) with `.ph-rate`: "every N ms" from
  `status.achieved_rate_ms[node_id]`, else "asked N ms" from the signal's
  `rate_ms`; painted again with every status (js/030 setStatus calls
  `paintReadRates`). On a phone (css/120-phone.css) the address line shows
  again, holding only that rate: a readout is a line taller there.
- **To do on the phone:** nothing, unless a test expects `.ph-row2` hidden
  on a phone or counts a readout's lines.

---

## 2026-11-03 — a tablet's signal cards (shared `ui/`; install with the next payload)

- With `data-device="tablet"` the Live list's card puts the reading on its
  second line (js/070 renderSignalList: the value element in `.sig-row2`;
  still `sigValEls` by reference); the name is one line cut at its start
  (css/130-tablet.css, a `.nm-run` span inside `.name`), the address and
  the protocol badge hidden. The drawer's default width is 380 px there
  (js/200, `drawer_w`). Phones and laptops are unchanged.
- **To do on the phone:** nothing, unless a test on the Android tablet
  looks for the value in `.sig-row1`.

---

## 2026-11-03 — charts per window counts a folded chart (shared `ui/`; install with the next payload)

- A PC's or tablet's page (the 1-4 by LIVE; js/180 `panesOnPage`,
  `paneHeights`, `fitPanes`) is the first N charts, folded ones included:
  a folded chart's header is charged, and it takes no share of the height.
  The Strings strip is still outside the count. The phone's page
  (`phonePerPage`) is unchanged.
- **To do on the phone:** nothing.

---

## 2026-11-03 — the DB view's bases; the space bar holds Live (shared `ui/`; install with the next payload)

- js/252 View a DB: a whole number's base per row (Dec/Hex/Bin, localStorage `dbv_base`), by a click on the
  value or its menu's Show as.
- js/080: the space bar presses LIVE (hold / resume) instead of the trial button.
- **To do on the phone:** nothing, unless a boot test presses space to start a trial.

---

## 2026-11-02 — the simulator's cabinet: new names and node ids, and a sample P&ID (server + shared `ui/`; install with the next payload)

- The cabinet's node ids spell their names now, as a CPU's do
  (app/sim/names.py); the browse names are the same names, and rows are
  named by them:

  | Was | Is |
  |---|---|
  | `ns=3;s="DB_Cabinet"."DI_01"` .. `"DI_08"` | `ns=3;s="HPU_1ZSO101"`, `"HPU_1ZSC101"`, `"HPU_1ZSO102"`, `"HPU_1ZSC102"`, `"HPU_1LSH104"`, `"HPU_1LSL104"`, `"HPU_1PSH105"`, `"HPU_1TSH106"` |
  | `ns=3;s="DB_Cabinet"."DI_09"` .. `"DI_16"` | `ns=3;s="DI_09"` .. `"DI_16"` |
  | `ns=3;s="DB_Cabinet"."AI_01"` .. `"AI_04"` | `ns=3;s="HPU_1PIT103"`, `"HPU_1TIT106"`, `"AI_03"`, `"AI_04"` |
  | `ns=3;s=DO_01` .. `DO_04` | `ns=3;s="HPU_1YVH101.A"`, `"HPU_1YVH101.B"`, `"HPU_1YVH102.A"`, `"HPU_1YVH102.B"` |

  `FB_Cabinet` (the DB side: `in_xx`, `raw_01`, `pv_02`, `cmd_01..04`) is
  unchanged.
- A config saved before is moved onto the new ids at start
  (`config.migrate_sim_cabinet_names`, called in routes/common.py with the
  other migrations; a plain function, fine on pydantic 1.10): `cfg.sim`'s
  lists, and `cfg.signals` / `cfg.iocheck_inputs` while `cfg.sim.enabled`.
  Named signal sets and a check saved on disk are not moved.
- `GET /api/sim/cabinet` (and the press's answer) gains `names`:
  `{DI_01: "HPU_1ZSO101", ..., DI_09: "DI_09", ..., DO_04: "HPU_1YVH102.B"}`;
  `inputs` and `analogs` stay keyed by the old ids. `POST
  /api/sim/cabinet/press {name}` takes either name (`HPU_1PSH105` or
  `DI_07`).
- New `ui/samples/demo-hpu-pnid.pdf` (65 KB; in the payload with the rest
  of `ui/`). js/295: the button `#pn-sample` ("Open the sample drawing"),
  shown while `GET /api/sim/cabinet` says `running`; it reads the sample
  through the usual `pnRead` (`POST /api/pnid/read`). js/286 `paintCabinet`
  labels each button by `names` (the old id when there is none).
- **To do on the phone:** the boot test. Its I/O check steps search
  `DI_07`, `DI_08` and `DI_11` and expect a node id ending
  `"DB_Cabinet"."DI_07"`: search `HPU_1PSH105` (was DI_07) and
  `HPU_1TSH106` (was DI_08) and expect `ns=3;s="HPU_1PSH105"`; `DI_11`
  keeps its name, its node id is `ns=3;s="DI_11"`. Pressing by the old
  names still works.

---

## 2026-11-02 — the Engineering window's I/O check tools (shared `ui/`; nothing shows on the phone)

- New js/290-iocheck-frame.js (after js/289): the Engineering frame's I/O
  check group (`#eng-ioc-tools`), its search (`engFindInputs`) and the
  picked input's card (`#eng-input-card`, `data-card="input"`). It all lives
  in `.eng-only` markup, which the phone never shows. The analyzer's groups
  and cards carry `.eng-anz`, the I/O check's `.eng-ioc` (css/150 swaps them
  on `:root[data-suite]`).
- js/105 `engToolSpec(connected, io)`: no Add signals when `io`
  (`engIocOn()`, js/290).
- `iocView` gains `picked` (a click on a Check row or an Inputs row),
  `inputs` (the Inputs list's rows, js/288) and `find` (the search's words).
  js/286 `paintRow` keeps the row's `eng-picked` / `eng-miss` classes. On
  the phone a click only sets `picked`; nothing reads it there.

---

## 2026-11-02 — the I/O check: each input's TIA comment and the operator's own (server + shared `ui/`; install with the next payload)

- `SignalCfg` (the Inputs list's rows) gains `own_comment`, beside `comment`
  (TIA's, the entry below). GET /api/iocheck/inputs rows and frames carry
  `tia_comment` for showing: the row's `comment`, else the open I/O
  project's - its signal at the row's TIA address, else its one signal by
  that name, else the CAx export's tag at the address (routes/ioproject.py
  `tia_lookup`) - never saved into the list.
- A check's rows gain `tia_comment` and `own_comment`, filled at Start.
- POST /api/iocheck/inputs/comment `{node_ids, comment}` -> `{own_comment,
  rows, ...the lists}`; every page gets the inputs frame and a rows frame.
  "" takes it away.
- /api/ioproject/hardware keeps the CAx export's commented tags in the
  hardware record (`value.tags`, `[address, name, comment]` each); the
  project's state says `hardware.comments` (a count), never the tags.
- The check's CSV ends with "Own comment"; the project report's CSV
  and Excel end with "TIA comment", "comment"; its PDF says them on a line
  under each signal.
- Page: js/280 `iocComments` / `iocCommentText`; js/284 `iocAskComment`
  ("Comment..." in `iocItemMenu`) and the popup's comment lines; js/286
  `.ioc-cmt` under a row's name; js/288 the list rows' `.cmt` and
  "Comment..." in their menu; css/150 and css/155.

---

## 2026-11-02 — the I/O check's CSV in new columns; a tag's TIA comment kept (`/api/iocheck/export.csv`, `/api/iocheck/import`; install with the next payload)

- `GET /api/iocheck/export.csv` writes STATUS, TagName, Comment, Absolute
  address, DB, Type, Checked by, Time and date ("HH:MM, DD.MM.YY"),
  Baseline, Related to, Note. STATUS is OK, NOK or --- (not checked). A
  field can hold a comma, so read it with a CSV reader, never by splitting
  lines.
- `POST /api/iocheck/import` (a TIA tag table) keeps each tag's comment on
  its row of the list (`SignalCfg.comment`), on rows already there too, and
  answers `commented` (how many rows got one).
- **To do on the phone:** nothing, unless a boot test reads the CSV's old
  columns.

---

## 2026-11-02 — the I/O check: answered inputs stay quiet, the answers keep one order (server + shared `ui/`; install with the next payload)

- A check row gains `after_mark` (int): its edges since it was answered
  (`ok`, `nok`, `unsure`, `skipped`), 0 again on a new answer or Again
  (app/iocheck/check.py). The push frame's `edges` no longer lists an
  answered row, so no page announces it; js/286 `announce` skips
  `iocAnswered(it)` rows too (js/280), and js/280 `iocStatusText` adds
  "changed N× after marked".
- js/284 `iocPopActions`: the answers in `IOC_MARK_ORDER` (ok, unsure,
  nok, skipped) always; the suggested one keeps `.primary` and its Enter
  badge, ringed (css/155). The popup's list rows: OK then Not OK. On the
  phone the primary is no longer `flex: 1 0 100%` - it stays in the row.

---

## 2026-10-31 — the ◎ flash and the held highlight redraw the look only (shared `ui/`; install with the next payload)

- js/170-plugins.js: `flashTrace`, `unflashTrace` and `holdTraces` call the
  new `lookRedraw(u)`, which is `u.redraw(false)`. uPlot 1.6.32's plain
  `redraw()` sets x again from the scale as it stands. On a chart just built,
  a held one's window is still waiting for uPlot's next tick, so x was set to
  nothing, and the chart drew no traces, grid or times until it was built
  again. js/220-analysis-chart.js's flash uses `lookRedraw` too.
- On the phone: a ◎ pressed on a held chart right after the charts were
  built again (a maximize swaps the chart shown first) could blank that
  chart. That is gone with this payload.
- **To do on the phone:** nothing. If you call `u.redraw()` after only
  changing a series' look (alpha, width, stroke), use `lookRedraw(u)`.

---

## 2026-10-31 — Live's Y axes after the 544 test copy (shared `ui/`; install with the next payload)

- Per unit groups by unit alone: a share made in List (`axis_links`) no
  longer pulls a signal with no unit onto a unit's axis, and the chart
  header's drag-to-share is not offered in Per unit or Normalized. An
  axis's first is its first SHOWN signal.
- L/R in Per unit and Normalized is still a `PATCH /api/signals` `axis`,
  now on the axis's first shown signal whose `axis` is not "none" (js/070
  `axisSideSig`, `sideHolders`), so List's Hidden is kept.
- A Per unit axis's range takes every shown signal's limits (js/070
  `axisLimits`): exact where all agree, a reach otherwise.
- The time axis keeps at least one label (js/170 `timesInPlot`, the inset
  only beside a written unit), has 2 s, 20 s and 2 min steps
  (`CLOCK_INCRS`), and `clockSpace()` is now a function of the span and the
  plot's width.
- No endpoint or payload changed. **To do on the phone:** nothing, unless a
  boot test counts time labels or drags one trace's header onto another's
  in Per unit.

---

## 2026-10-31 — units under the Y axes; Per unit's one "no unit" axis (shared `ui/`; install with the next payload)

- Per unit - and Selected with nothing picked, which is how the phone's
  charts draw (nothing to pick with there) - puts every analog signal with
  no unit on ONE axis, said "no unit". A signal read in an analog view (mA,
  %) goes on that unit's axis (js/070 `liveUnit`, `axisLeaders`). The
  List's "Group by unit" groups the same way (js/180 `axesRelink`).
- Each drawn Y axis writes its unit under its numbers, on the chart's
  canvas, in the time labels' row (js/170 `axisUnitPlugin`,
  `axisUnitLabels`; the words from js/070 `axisUnitText`). buildCharts adds
  it to every analog chart: nothing to wire.
- A chart's time labels are written only over its plot, a letter and a half
  in from the edges (js/170 `timesInPlot`, the time axis's filter;
  `clockTicks` passes its nulls through). The steps strip does the same.
- No endpoint or payload changed. **To do on the phone:** nothing, unless a
  boot test counts a chart's axes in Per unit or its time labels: a chart
  of signals with no unit now draws one axis, and a time at an edge is not
  written.

---

## 2026-10-31 — a chart's Y axes, four ways (`PUT /api/pane` `axis_mode`, a signal's `axis` "none", shared `ui/`; install with the next payload)

- `PUT /api/pane` takes `axis_mode`: "unit", "norm" or "list". "selected",
  or none, is the default and is not stored; anything else is a 422. The
  `{"type": "panes"}` broadcast carries it with the chart's other settings.
- A signal's `axis` can be "none" now (List: its traces drawn, no axis),
  beside "left", "right" and "" (auto). `PATCH /api/signals` stores it as
  given, as it always did; a page that knows only left and right reads
  "none" as auto.
- The page: the switch (js/070 AXIS_MODES, js/180 setAxisMode) is at the
  top of each chart's ⋯ menu - on the phone, its only place - and in the
  long-press menu. List opens a panel (js/180 openAxesList) where a signal
  is moved by a tap on it, then a tap on its new axis.
- Shared axes are kept in the page's localStorage ("axis_links"), beside
  the hidden traces ("hidden_traces").
- Selected, the default, draws the picked signals' axes. The phone has
  nothing to pick with (the tree is the desktop's, Ctrl+click a mouse's),
  so its charts draw one axis a unit until another mode is chosen.
- `live_export` holds at most 20 prepared files now (KEEP_N), the oldest
  dropped first.
- **To do on the phone:** nothing, unless a boot test pins a chart's ⋯
  menu: it now opens with "Y axes" and a select.

---

## 2026-10-30 — Live's export: what a chart shows, as a CSV (`/api/live/export`, shared `ui/`; install with the next payload)

- `POST /api/live/export {node_ids, t0_ms, t1_ms, label, grid_ms, sep, decimal}`
  makes the CSV from the hub's memory (app/recording/live_export.py) and
  answers `{url, name, rows, signals, note}`. `GET` on that url sends it
  once, as an attachment.
- The page: `liveExport(c)` in js/180. Each chart's menu has
  "Export what it shows (CSV)", the phone's too. The page clicks a link
  with `download`, as a trial's CSV link does.
- **To do on the phone:** the shell must save that download as it saves a
  trial's CSV. If it does, nothing else changes. A boot test may press it
  from a chart's menu and expect a CSV.
- 2026-10-31: the file names its source in a trial's lines (`# plc_endpoint`,
  `# plc_connection`, `# driver`, `# udp_sender`, `# time_base: pc`), made
  by the trial's own helper (routes/recording `_provenance`), not the
  configured address. Nothing to do on the phone.

---

## 2026-10-30 — the PLC passwords sealed in BEGIA's files, on Windows (`app/plc_passwords.py`, `app/config.py`; install with the next payload)

- On Windows, every file holding a configuration now holds each PLC password
  sealed with DPAPI for the running login: config.json, .prev, configs\*.json
  and a set-aside .bad. The stored form is `"password": "dpapi:<base64>"`, in
  the same fields. In memory the configuration keeps the clear text, so no
  route or driver changed, and the API still sends only `has_password`.
- **On the phone nothing changes**: `ON_WINDOWS` is false under Chaquopy, so
  passwords are written as they were, and the files stay private to the app.
- **One case to know**: a "dpapi:" value met on the phone - in a
  configuration or profile carried over from a PC - cannot be opened there.
  It reads as no password saved (`has_password` false). The standing warning
  (`config_warnings()`, in the status payload) then says "The saved PLC
  password for <name> can't be read on this device - type it again". It goes
  at the next save once the password is typed.
- **To do on the phone:** nothing in the shell. A boot test that loads a
  configuration made on a PC should expect that warning and an empty
  password; one made on the phone is unaffected.

---

## 2026-10-29 — Add signals' search forgives (the server's `/api/search` and shared `ui/`; install with the next payload)

- `/api/search`, both drivers, through the new `app/search_match.py`:
  - the words in any order, case and separators aside, in the name or the
    address ("1234.5" finds %I1234.5);
  - the best first;
  - a typo forgiven, but only when nothing matched as typed. Such a hit
    carries `"near": n`, its slips, and the answer carries `"near"`, how
    many hits came that way.
  - A query starting with % is an address alone, as before.
- js/040-picker.js:
  - `appendHighlighted` lights each word where it was found. The I/O
    check's tree shares it.
  - The address column (`.ioi-abs`) is lit too.
  - A near row has `span.hit-near-mark` "≈" just before its name.
  - `searchFootText` adds "· N by a similar name (a typo forgiven)".
- The search box's hint is now "a name or an address, words in any order:
  temp c, IW64, 12.3… (Enter)". The 2026-10-21 entry quotes the old one.
- **To do on the phone:** nothing in the shell. A boot test that searches by
  an exact name still finds it first, with no ≈ rows beside it. A search
  that found nothing before may now come back with ≈ rows.

---

## 2026-10-29 — a maximized chart fits the column, off the phone (shared `ui/`; install with the next payload)

- js/180-panes.js: `fitPanes` sizes a maximized chart with `fitMaxPane()`
  when `!isPhone()`. That is the column's room less the pane's own header
  and frame, measured, instead of `clientHeight - 60`. `dropSlots()` is
  the old slots clean-up, now a function.
- js/190-scrub.js `resizeCharts`: the `clientHeight - 60` guess is kept
  for the phone only.
- **To do on the phone:** nothing. A phone's maximized chart is sized as
  before. A tablet is not a phone (isPhone), so a tablet's maximized chart
  now fits its column exactly. Look at one if you test the tablet.

---

## 2026-10-29 — the pointer and the traces on a held chart (shared `ui/`; install with the next payload)

- js/190-scrub.js `redraw`: after `setData(data, false)`, a chart that does
  not follow sets x to its own window again. uPlot recomputes the index
  range it draws and points with (series idxs, the cursor's idx) only when
  x is set. A held chart kept the old range, so the box said NaN and the
  traces drew part of their points or none (to-dos 58, 29).
- js/220-analysis-chart.js `updateAnalysis`: the same, off the live edge.
- js/170-plugins.js `ownSampleIdx(u, si, idx)`, used as `cursor.dataIdx` on
  Live's and Analyse's charts: each trace's dot is on its last sample at or
  before the pointer, inside the window. No such sample: no dot.
- The phone's Live and Analyse run the same code, so they get the same
  fixes.
- **To do on the phone:** nothing. If you saw NaN in the box, or a held
  chart's traces half drawn, they should be gone with this payload.

---

## 2026-10-29 — Live's charts can hold traces out (shared `ui/`; install with the next payload)

- js/170-plugins.js: `holdTraces(u, idxs)` keeps the ◎ flash's look
  (others at alpha 0.1, the held ones `standOut` = max(3.4, 2x) thick)
  until it is called again with an empty Set. `flashTrace` now puts a chart
  back on its held look after its 2 s, and both start from `chartLook(u)`,
  the look as drawn, which is kept in `u._look`.
- js/180-panes.js: `heldSigs` and `holdLiveSignals(nodeIds)`. Every chart
  `buildCharts` makes is held again (`paintHeldSigs`), on Live only.
- Only the desktop's Project tree (js/105, Engineering layout) calls it, so
  nothing changes on the phone or the tablet.
- **To do on the phone:** nothing. If the phone ever wants a held
  highlight, call `holdLiveSignals([...])` and mark what is chosen.

---

## 2026-10-29 — a test copy's title says TEST first (shared `ui/`; install with the next payload)

- ui/index.html's first script and js/105-engineering.js: off ports 8080
  and 8443 the page's title is now `TEST <port> · <title>`. It used to be
  `<title> (<port>)`. js/105 has `engTestPort(port)` and `ENG_TEST` (the
  port as a string, or "").
- The phone serves on 127.0.0.1:8080 (Recorder.PORT), and a laptop is
  reached on 8080 or 8443, so nothing changes there. Only the shell's
  DEV_PORT 8081 build would say TEST 8081, in a title the WebView does not
  show.
- **To do on the phone:** nothing, unless something of yours reads
  `document.title` and expects the old ` (port)` ending.

---

## 2026-10-28 — the welcome door fits a phone on its side (shared page; with the next payload)

- The start-up door (`#splash` > `#gate`) scrolls when it is taller than
  the screen - a phone on its side (780x360), the keyboard up - instead of
  losing both ends out of reach (`overflow-y: auto`, `justify-content:
  safe center` after the plain `center`). Where it fits nothing moves.
- `.gate-actions` wraps (`flex-wrap: wrap`): at a large text size Not now
  and Connect go to two lines inside the card rather than past its edge.
- Still two buttons, Not now and Connect: a Simulator button was offered
  and the owner kept their rule ("Remove it (keep my rule)" - the sim is
  one connection in Setup and nowhere else); test_sim_connection.js now
  checks the door has none.
- **To do on the phone:** nothing; try the door on its side at 360 px.

---

## 2026-10-28 — signal sets live in the configuration (server side; install with the next payload)

- The sets are no longer files in `signalsets/` shared by every
  configuration: they are `AppConfig.signal_sets` (`{name: {signals, groups}}`)
  in config.json and in each saved profile, with `AppConfig.profile` (the
  profile it was last saved or loaded as). Loading a profile brings its sets.
- **The API is unchanged**: `GET /api/signalsets` (names), `POST
  /api/signalsets/save|load|rename`, `DELETE /api/signalsets?name=`. Save,
  delete and rename may now answer a `note` (the configuration's profile file
  was not found or did not take the change - the set is saved all the same).
  Names match regardless of case, as the files did on Windows.
- New: `GET /api/profiles/current` -> `{ "name": "<profile>" }` ("" when the
  configuration was never saved under a name).
- Migration, on the phone's service too: a configuration without sets of its
  own (every one from before) gets a copy of the old `signalsets/*.json` the
  first time it starts or is loaded; a profile gets them written into its
  file at that load. The files are left on disk.
- Nothing to do in the phone's UI; check that Signals' set row lists, saves
  and loads as before.

---

## 2026-10-28 — Options, one page in one order (shared `ui/`; install with the next payload)

- `#opt-view` is rebuilt as six `section.ov-sec` groups:
  - `#ov-display`;
  - `#ov-start`, which is `.ph-adv`: behind Advanced on a phone, as its two rows were;
  - `#ov-lu`, Licence and updates;
  - `#ov-access` and `#ov-machine`, which are `.ov-desktop`: hidden on a phone or tablet, as before;
  - `#ov-help`.

  A `nav.ov-index` of the groups shows only on a wide view.
- Every control keeps its id and its handler. `.ov-card` is gone.
- The BEGIA app's block `#cv-phone` is inside `#ov-update`, now a
  `section.ov-sub`. Its head `#ov-update-head` still says "Laptop &
  updates" in the app.
- `#ov-licence` is a `section.ov-sub`, hidden until painted, as before.
- There is still one `.adv-toggle`, at the end of `#ov-display`.
- The notes sit behind "?" buttons: each `.ov-q` toggles a `p.ov-more[hidden]`.
- `#upd-current` says `pageBuild` from the start, not "press Check".
- **Nothing to do in the shell.** If the boot test finds an Options card by
  `.ov-card` or by its old `<h3>`, find the group by its id instead
  (`#ov-display`, `#ov-lu` …). Tests: tests/js/test_options_design.js.

---

## 2026-10-28 — signal sets can be renamed; the Rate select's code shared (server + shared `ui/`; install with the next payload)

- New endpoint `POST /api/signalsets/rename` `{ "name": "<set>", "to": "<new name>" }`
  -> `{ "ok": true, "name": "<the name kept>" }`. The new name is cleaned
  as on save (letters, digits, space, dash, underscore). 404 for an unknown
  set, 422 for an empty name, 409 when another set has that name (a change
  of case alone is allowed). The phone may offer it; nothing else changed in
  `/api/signalsets*`.
- js/070: the Rate select's change is now `setAllRates(r)` (same question,
  same PATCHes), and its list `SET_RATES`. Behaviour unchanged.
- js/105: the desktop's Signal sets window, and `localStorage`
  `eng_set_current` (the set last loaded or saved on that PC). Desktop only.
- Nothing to do on the phone.

---

## 2026-10-28 — the desktop's chart slots and its table's height (shared `ui/`; install with the next payload)

- js/180: `isFolded` answers false, and `fitPanes` hands over to the new
  `fitSlots`, only while `chartSlots()` answers a number. Only js/105
  defines it, and it answers 0 outside the engineering layout (and on a
  phone), so **on the phone nothing changes**: folds, `paneHeights`,
  `phonePerPage` and `fitPanes` work exactly as before.
- js/180 `buildCharts`: in slots, the Strings strip is sorted first. Again
  engineering only.
- js/105: the wheel, PgDn/PgUp/Home/End and `scrollend` listeners on
  `#chart-scroll` act only while it carries the class `slots` - never on the
  phone. The signal table's fold and height are kept in localStorage
  `eng_table`; the table is desktop-only.
- Nothing to do on the phone; check that Live scrolls and folds as before.

---

## 2026-10-28 — the tiles: the browser version's way round, the phone's too (shared `ui/`; install with the next payload)

- js/100 `placeNav`: the layout `"tiles"` (`data-nav="tiles"` on the root)
  is the default on every browser device, the phone and the tablet
  included; `data-layout` stays `"phone"` on a phone. `#modules` stays in
  the top bar, hidden; `#phone-tabs` is empty and hidden, and its height
  goes to the page. A stored `layout_choice` of classic or rail gives way
  to the tiles once (localStorage `tiles_offered`); one chosen after that
  is kept. The shell's own window (`?app=window`) is never offered them.
- js/267 (rewritten): the home is a module of its own, `setModule("home")`
  → `data-mod="home"` - so `BegiaShell.noteModule` now also gets `"home"`.
  Every module change in the tiles pushes a history entry: `#/setup`,
  `#/signals`, `#/live`, `#/trials`, `#/analyse`, `#/io`, `#/io/inputs`,
  `#/io/project`, `#/options`, and `#/` the home; `popstate` goes back to
  the place named. Live's three pages and the I/O check's are a switch at
  the top of their place (`#place-switch`).
- **Do, in the shell:** the back gesture should call the WebView's
  `goBack()` while `canGoBack()` - it walks back a place at a time to the
  tiles - and do what it does today once there is nothing left to go back
  to. `noteModule("home")`: the watch should take the home as "not in the
  I/O check".
- **Do, in the boot test:** the first screen is the tiles now, not Live, and
  the bottom tabs (`#phone-tabs .mod`) are hidden. Open a place by its tile
  (`#tiles-home .tile[data-place="live"]`, `"io"`, `"setup"` …), by its
  address (`location.hash = "#/io"`), or with `setModule(...)` as before.
- The bug's icon is in the phone's bar over the home (its bar on a page has
  no room for it). Tests: tests/js/test_tiles_home.js; the start in
  test_touch_rail.js.

---

## 2026-10-28 — a page of charts counts charts, not the Strings strip; chart groups (shared `ui/`; install with the next payload)

- js/180: new `panesOnPage(open, n)` - the first `n` charts, plus the
  Strings strip (TEXT_PANE) where it comes before the last of them.
  `paneHeights` and `fitPanes` use it on a PC. **The phone's page is
  unchanged** (`isPhone()`: `phonePerPage` and the old slice, exactly as
  before). `fitPanes` on a PC now charges each page pane its own measured
  overhead instead of the average.
- js/180 `buildCharts`: when nothing is maximized, entries are filtered by
  `chartsShownOnly()` if that function exists and answers a Set. Only
  js/105 defines it, and it answers only in the engineering layout, so on
  the phone it is always null.
- js/105: the desktop's chart groups, kept in localStorage
  `eng_chart_groups` and `eng_chart_view`. The phone never shows them.
- Nothing to do on the phone; check that the Live page looks as before.

---

## 2026-10-28 — BEGIA's clock follows a slew of the wall clock (server side; install with the next payload)

- app/clock.py: a slew of the wall clock - Windows or a VM's time sync
  running it a few % slow or fast - is followed smoothly. `now_ms()` keeps
  the wall clock's pace, never runs backwards, and stays within ~0.1 s of
  it at a 10% slew. Before, every 2 s a slew had built up was taken for a
  step: outside a trial a re-anchor 2 s back (the hub piled 2 s of samples
  1 ms apart), inside one a "the laptop's clock was set back 2 s" event,
  about every 20 s at 10%. A step - 2 s or more between two looks at the
  wall clock, 0.25 s apart - is followed (or noted in a trial) as before.
  `CLOCK.anchors` moves only on a step now.
- app/push.py `push_tick` reads `clock.now_ms()` every push, so the looks
  are 0.25 s apart whatever else reads the clock.
- app/sim/plant.py: the simulator's source times and its CurrentTime are
  `clock.now_ms()` (+ `clock_skew_ms`), not the wall clock; every write
  carries its SourceTimestamp.
- Nothing to do on the phone; the change is in the server it runs. Tests:
  tests/py/test_trial_clock.py, tests/py/test_push_cursor.py.

---

## 2026-10-28 — the desktop app's menu bar (shared `ui/`; install with the next payload)

- js/090 `quitBegia(quit)`: an optional `quit` function runs in place of
  `window.BegiaShell.quit()` after the same question. The BEGIA app's own
  `#cvp-quit` button calls `quitBegia()` with no argument, so it behaves
  as before.
- js/100 `placeNav`: in the engineering layout only, the suite switch goes
  to the start of `#modules`. Every other layout puts it before the brand,
  as before.
- js/105, css/115, index.html: the desktop app's menu bar, its keys, and the
  time window moved into the chart toolbar. All of it is under
  `data-layout="engineering"`, a PC's layout that a phone or tablet never
  shows. `#eng-slot-time` now sits inside `#eng-ctb`.
- New `POST /api/app/quit` (loopback only; 409 when the process was not
  started by `serve.run`). The phone never calls it; the BEGIA app quits
  through its shell.
- Nothing to do on the phone.

---

## 2026-10-28 — the I/O check's "late" is measured on one time base (server side; install with the next payload)

- app/drivers/opcua.py `_on_member`: the members' delay window
  (`_bulk_delay`, behind `read_pace()["stale_ms"]`) starts again whenever
  `clock.CLOCK.anchors` or `clock.CLOCK.plc_offset` changes
  (`_bulk_base`). Before, a re-anchor of BEGIA's clock (a 2 s step, every
  ~20 s on a PC whose wall clock Windows slews) or a new PLC clock reading
  mixed two time bases in the window: `stale_ms` ~2000, a "late" span, and
  an input pressed in it that nothing follows was "too slow" instead of
  "not mapped" - the boot test's first DI_08 press (480, 457).
- Nothing to do on the phone; the boot test's DI_08 step should pass again
  with the next payload. The boot test still searches for `Presion_Linea`,
  which the simulator no longer has (its names are plant-neutral: the line
  pressure is `"DB_Header"."Pressure_bar"`).

---

## 2026-10-27 — Analyse draws its window, not the session (shared `ui/`; install with the next payload)

- js/220 `updateAnalysis`, live: each signal is sliced to the x window on
  screen plus 5% (at least 1 s), two points a pixel column
  (`anLiveWindow` → `displaySeries(s, now, lo, hi, cols)`), as Live's
  panes are. Before, it joined the whole store (up to 250,000 points a
  signal) on every frame. `anCoverCheck` (the chart's x setScale hook)
  draws again at once when a zoom, a pan or the ruler moves the window past
  what was drawn.
- `statsBetween` starts at A by halving. The A/B cache is kept while both
  markers lie before the newest reading (`upto`).
- js/190 `redraw` times Analyse into `lastRedrawCost`, so a slow Analyse
  backs off as Live does.
- What to do: nothing in the shell. A phone in Analyse during a long
  recording no longer stalls.

---

## 2026-10-27 — Report a bug (server + shared `ui/`; install with the next payload)

- js/264 (new) `bugReportOpen()`: the dialog; Send waits for the
  description's rule (>= 10 characters and >= 3 words, as the server's).
  The name is kept in localStorage `bug_user_name`. At most 3 pictures,
  each shrunk to a longest side of 1920 px (JPEG 0.85 or PNG, whichever is
  smaller, at most 1.5 MB). `bugReportAddPicture(blob, name)` is the hook
  for a picture made elsewhere; it opens the dialog if it is shut.
- Where: `#btn-bug` beside LIVE in the header, hidden on the phone
  layout (its bar is full), and `#btn-bug-report` in Options > Guide.
- `POST /api/bugs` {description, user_name, screen, app, pictures: [{name,
  type, data(base64)}]} → {status: "sent" | "queued" | "refused", error
  (refused: the inbox's reason), report_id, waiting}. The inbox's 400 or
  413 sets the report aside in `bug-outbox/refused/`, never sent again; a
  429 (the day's cap) or 5xx is tried again.
- Licensed BEGIAs only (the owner, 2026-10-28): each report goes with this
  device's signed licence, `licence` = its own entry of licence.json
  ({licence, key_id, alg, sig}), added as it is sent. With no licence that
  holds, nothing is sent: `POST /api/bugs` answers `status: "unlicensed"`
  and the report waits; `GET /api/bugs` → {licensed, waiting} lets the
  dialog say so first. Installing a licence sends what waits at the next
  tick. The inbox's 403 is set aside like a 400. A phone sends its own
  licence; nothing for the shell to do.
  app/access/bugs.py adds build, kind ("phone" where
  licence.device_kind() is phone), device id/name and licence. It writes the
  report to `<data>/bug-outbox/<report_id>.json` and sends it to
  `config.BUGS_INBOX`, signed and sent over TLS the way the usage reports
  are (usage.sign, usage.post_json: Android's CA dirs included). A report
  that did not go is tried again by the push tick every 10 minutes and
  after a start. `BEGIA_USAGE_SEND=off` sends nothing.
- **What to do in the shell:** the picture's file input is
  `accept="image/*" multiple`. Shell 3's chooser (`onShowFileChooser`)
  must hand back several uris when `FileChooserParams.getMode()` is
  MODE_OPEN_MULTIPLE, and offer the gallery for `image/*`. On a phone the
  text says only "choose…" (no paste or drop). Below shell 3 the button
  is hidden (`shellHas("fileChooser")`) and the report goes without
  pictures.

---

## 2026-10-27 — the ◎ highlight easier to catch (shared `ui/`; install with the next payload)

- js/170 `FLASH_MS` = 2000 (was 1300), for Live's flashTrace and Analyse's
  flashSignal.
- js/180 flashLiveSignal: a chart out of view scrolls first and flashes
  after `FLASH_SCROLL_MS` (450). A maximized chart that isn't the signal's
  own is swapped for it.
- What to do: nothing in the shell.

---

## 2026-10-26 — the Signals table organises the charts (shared `ui/`; install with the next payload)

- js/070 `tablePaneMenu(paneNo)`: Move up/down, Rename…, New chart, Remove
  this chart. These are the shared functions a tile's menu uses
  (movePaneStep, renamePane, addPaneShown, deletePane), and the table
  redraws after each.
- js/120 puts a `.pane-org` ⋯ button beside each row's chart select.
- What to do: nothing in the shell.

---

## 2026-10-26 — a new chart is named as it is made (shared `ui/`; install with the next payload)

- js/070 `nameNewPane(paneNo)`: `askPrompt("Name", "Pane N")`, saved through
  `savePane` only when changed. It is called after the four ways into a new chart:
  js/040 bulkAdd (one new pane), js/055 moveToNewPane, js/070 addPaneShown,
  js/120 the table's "new pane".
- What to do: nothing in the shell; a phone's add asks the same.

---

## 2026-10-26 — Analyse's and the trial viewer's hover box as Live's (shared `ui/`; install with the next payload)

- js/220 (Analyse) and js/240 (the trial viewer's charts) pass
  `tooltipPlugin({outside: true})`, as Live does: off the plot, one signal,
  Ctrl or a tap for all. The viewer's rows carry `series` 1/2 (the signal
  and its overlay).
- js/170: the box's bound is the nearest ancestor of the chart that
  scrolls, no longer `#chart-scroll` alone, so it stays inside Analyse's
  and the viewer's own views.
- What to do: nothing in the shell.

---

## 2026-10-25 — Live's hover box: off the plot, one signal, a tap for all (shared `ui/`; install with the next payload)

- js/170 `tooltipPlugin({outside: true})`, used by Live's panes (js/180) and
  Live's Strings chart (js/185 `stepsTooltip(..., true)`). The trial and
  Analyse charts keep the old box.
  - The box is a `position: fixed` child of `<body>` (`.u-tt.u-tt-out`).
  - `tipPlace` puts it beside, above or below the plot, inside
    `#chart-scroll`. On the plot only when nothing else fits, on the side
    away from the pointer.
  - `tipRows` shows the one signal under the pointer: the nearest trace, or
    the lane at its height in the Strings chart.
- On a touch screen (`isPhone()`, or `data-device="tablet"`):
  - Only the chart a finger went down on shows a box (`ttTouched`, set on
    pointerdown). The box stays 4 s after the finger lifts.
  - A tap on it shows every signal, in a list that scrolls (`max-height:
    min(60vh, 420px)`). A tap elsewhere closes it.
  - It takes pointer events on a phone and a tablet.
- What to do: nothing in the shell. Phones used to show every signal at the
  top of the plot; now they show one, and a tap shows all.

---

## 2026-10-25 — the fourteen forwarding modules are gone from `app/` (payload; install with the next payload)

- Deleted: `app/auth.py`, `discover.py`, `driver.py`, `ibadat.py`, `iocorr.py`,
  `licence.py`, `pathcheck.py`, `recorder.py`, `s7plus.py`, `simulator.py`, `tls.py`,
  `trigger.py`, `udp.py`, `watch.py`. They held no code, only forwarded to
  `app/access/`, `net/`, `drivers/`, `recording/`, `sim/` and
  `iocheck/correlation.py`, where everything has lived since 2026-10-03. The
  payload has 14 fewer modules; nothing else changes. `app.main` is still
  the entry, with every `main.X` name it had.
- What to do: only if the shell imports one of those names itself
  (`app.recorder`, `app.licence`, ...): import the package module instead,
  e.g. `app.access.licence`, `app.recording.store`. BEGIA-Master runs
  BEGIA-Android's boot_test on a payload from this branch before the merge.

---

## 2026-10-25 — Add signals asks first when another BEGIA on this PLC tracks some (server + shared `ui/`; install with the next payload)

- `POST /api/signals/bulk` (`BulkAddBody`) takes `overlap` and `leave`:
  - `overlap` is `"keep"` by default: never asked, so an older page and the
    phone's are unchanged. `"ask"` gets a 409 first when another BEGIA on
    this PLC tracks some of the items.
  - `leave` is the node ids to leave out. Each one is listed in `skipped`
    with "left out - another BEGIA on this PLC tracks it".
  - The 409 is the I/O check's shape (routes/tracking.py `question`):
    `{detail, overlap: [{node_id, name, by: [{name, device, where}]}], total}`.
  - It comes after the too-many 422 (`anyway`), and before any node is read.
- js/040 `bulkAdd` sends `overlap: "ask"`. On the 409 it asks
  (`pkAskOverlap`): ticked, to leave out, where `where === "analyzer"`;
  unticked where only an I/O check has it. Then it sends again with `"keep"`,
  `leave` and whatever `anyway` it had. Cancel sends nothing.
  `ioiOverlapLabel` (js/280) names each row.
- What to do: nothing, once the payload is in. The phone's Add signals asks
  too, and its answer goes back with `leave`.

---

## 2026-10-25 — text contrast 4.5:1 in every classic theme (shared `ui/`; install with the next payload)

- Tokens:
  - `--muted3` raised to 4.5:1 on `--bg`, `--panel` and `--panel2` in
    `:root` (010), victus, blueprint, amber, daylight (110), carbon (100)
    and hmi (090).
  - `--rec` a shade lighter in `:root`, victus and amber (4.5:1 as text on
    `--panel2`).
  - `--accent-dim` a shade darker in `:root` and victus (the accent reads
    4.5:1 on it).
  - hmi: `--muted`, `--accent` and `--warn` a shade darker.
- Rules:
  - The red behind white text (`.tb-rec`, `.rec-err`, `.btn.rec.active`) is
    `color-mix(in srgb, var(--rec) 70%, #000)`.
  - `#rail .mod.active` text is `color-mix(in srgb, var(--accent) 50%,
    var(--ink))`.
  - On tinted surfaces (`#sig-table tr.selected`, `tr.sig-branch.selected`,
    `.viewer-bar`) `--muted` and `--muted3` are redefined as the ink a step
    back (80% / 72% ink over `--panel`).
  - `.card h2` has no letter-spacing.
  - `.chip`, `.pane-live`, `.cv-head` and `.rec-err` say
    `text-transform: uppercase` (their text already was).
- What to do: nothing. A shell that copied any of these colours into its own
  CSS should take the new values.

---

## 2026-10-25 — who else on this PLC tracks what; the I/O check asks before adding what another tracks (server + shared `ui/`; install with the next payload)

- **The "BEGIA?" answer** (UDP 4858, routes/hosting.py) gains `id` (random
  per run of BEGIA) and `plc` (a list of 12-hex fingerprints: the PLC this
  copy is on, `[]` while disconnected). The shell's "find laptop" must keep
  ignoring fields it does not know - check that its parser is not strict.
- **`GET /api/tracking`** - open to the network (access/auth.py OPEN), like
  the answer: `{begia: 1, id, name, device, plc, iocheck: [fp], analyzer:
  [fp]}`. No names, no values. The phone's own BEGIA serves it once its
  payload has the route, and is then found by the laptops on its PLC.
- **`GET /api/tracking/others`** (signed in, the page's): `{on_plc, others:
  [{name, device, iocheck, analyzer}], iocheck: {node_id: [by]}, analyzer:
  {node_id: [by]}}`; `?fresh=1` looks again now, else at most every 45 s.
- **`POST /api/iocheck/inputs`** takes `overlap` (`"ask"` | `"keep"`, the
  default - an older page never asks) and `leave` (node ids). With `"ask"`
  and another BEGIA on this PLC tracking some: 409 `{detail, overlap:
  [{node_id, name, by: [{name, device, where: "iocheck" | "analyzer"}]}],
  total}`, before anything is read or added. js/287 `ioiCommit` sends
  `"ask"`, and on that 409 `ioiAskOverlap` opens `ask()` with `checks` -
  ticked where `where` is "iocheck" - then sends again with `overlap:
  "keep"` and `leave`. Cancel adds nothing. Words in js/280 `ioiOverlap*`.
- js/288: `#ioi-others` (a `.ioi-note` over `#ioi-list`) names the others
  on this PLC (`ioiOthersText`); a row another tracks has *also on X*
  beside *in the running check* (`ioiAlsoOn`). Fetched when the tab opens
  and when the rows change, 400 ms after the last.
- The I/O project's PLC meeting point (`.iop-plc`) stays hidden unless
  `#iop-plc-show` - a tick in the open project's Members menu, localStorage
  `iop_plc_show` "1" - is on, or the project shares through a PLC
  (js/289 `iopPlcShown`, `iopPaintPlc`). Nothing to do on the phone.
- On a phone connected to a laptop's simulator: the laptop's PLC is its own
  addresses on the network, the phone's the laptop's address - they match,
  so the two warn each other. Different simulators never do.

---

## 2026-10-25 — a side panel's width is its stylesheet's until it is dragged (shared `ui/`; install with the next payload)

- js/200-side-panels.js `makeResizable`: with no stored width (`sidebar_w`,
  `palette_w`), the panel gets no inline width, so its CSS sizes it.
  `#sidebar` (320 px) and `.an-palette` (210 px) carry the same defaults, at
  the text size, so nothing looks different. A layout can now set its own
  width, as the engineering frame will. A dragged width is drawn inline as
  before. The drawer's `--drawer-w` (a `put()` sizing) is set at boot as
  before.
- What to do: nothing. A shell that styled the sidebar's width in its own CSS
  now sees that width until the panel is dragged.

---

## 2026-10-25 — a phone's chart headers: the readings on a line of their own (shared `ui/`; install with the next payload)

- css/120-phone.css: in `data-layout="phone"`, `.pane-head` is a size
  container (`container: pane-head / inline-size`) and wraps
  (`flex-wrap: wrap`). At 480 px or less, a strip with two or more
  readouts (`.ph-sigs:has(.ph-sig + .ph-sig)`) takes a row of its own
  (`order: 1; flex: 1 1 100%`), and its readouts go two to a row at 140 px or
  more each. At 360 px or less, a single readout does too. `.stats` gets
  `order: 2`, so it stays under the readouts.
- Found by BEGIA-Website on a 412 demo copy: rail on, 393 px, 115% text. The
  fold caret, the number, the count and the tools left the readouts 39 px of
  a 295 px header.
- js/175-timelink.js `paintRulerOwner`: on a phone (`isPhone()`) the ruler's
  gutter label is the chart's number alone ("#1"); the full title stays in
  `title`.
- What to do: nothing in the shell. Check a two-signal chart upright with the
  rail on (Options > Layout > Rail) and sideways.

---

## 2026-10-24 — the trial backup: each trial copied to a stick or a share (shared `ui/` and `app/`; install with the next payload)

- New app/recording/backup.py and app/routes/backup.py: `GET /api/backup`
  (`supported` = not on Android, `here` = loopback, the folder, whether it
  can be reached, `copied` {file: {folder: {to, at, seal}}}, `waiting`,
  `last`, `busy`); `PUT /api/backup` {folder, after_stop}, `POST
  /api/backup/check`, `GET /api/backup/drives` - all three loopback only
  (403 elsewhere); `POST /api/trials/backup` {files, folder?} - another
  folder than the one chosen only from loopback. cfg gains `backup`
  {folder: "", after_stop: true}; backup.json beside config.json.
- After a stop (push.py `_after_stop`, after the auto-export) a new frame
  `{"type": "backup", "results": [...], "waiting": [...], "why", "folder"}`;
  the push tick retries waiting trials every 20 s. On the phone nothing is
  configured, so nothing is copied or sent.
- New js/262-backup.js after js/260: `#backup-row` on the Trials card and
  `#trial-selcopy` on the selection bar, hidden where `supported` is false
  (the phone's own server); a "Copy to…" item in a trial's menu (disabled
  there); `.tcopied` marks; js/020 dispatches the frame to `backupFrame`.
- A guide step, "Backup" (#backup-row), after "Find a trial".

---

## 2026-10-24 — each Live chart its own time, and a Joined/Free switch (shared `ui/`; install with the next payload)

- New js/175-timelink.js, between js/170 and js/180 (docs/PANE-X-AXIS-SPEC.md).
  `timeJoined` from localStorage `panes_time_joined` ("1" joined, "0" or
  missing free); root `data-time="free" | "joined"`. Free: a gesture in a
  chart moves that chart (`xTargets(paneNo)`), and the Strings strip with
  it when it is the chart last touched (`touchedPane`, `activeChart()`,
  `stripFollow()`); joined: every chart. The gestures go through
  `paneZoomX`, `paneHoldX`, `paneWholeHistory`, `paneLiveToggle` /
  `paneLiveSet`, `paneShowLast`; `setTimeJoined(true)` puts every chart on
  the chart last touched's window (`joinCharts`).
- uPlot cursor sync of key "trend" has `filters: { pub: syncPub }`: the
  pointer always, a drag-zoom's mousedown/mouseup only while joined. The
  chart a drag was made in is the one with an anchor (js/170 `dragAnchorT`);
  `holdForDrag` / `releaseDrag` carry `dragGen`, so a release a frame late
  no longer clears the next drag's anchor.
- js/170 `setPaneLive(paneNo, on, batch)`: `batch` skips the redraw
  (`setPanesLive` draws once). The window choice (js/190) now sets every
  chart following live.
- `#btn-timelink` in `#time-controls` after `#window-sel`, Live only
  (setModule hides it elsewhere). On a phone: the link icon alone, 40x40;
  under 28em of the bar (Live) the bar tightens - gaps 4px, the spacer
  gone, the switch 34px wide, fit and LIVE a little narrower - and under
  21.5em the window says "1m". Measured with no overflow at 360/375/384/390/412
  and 100/115/130% text.
- Phone: a free chart's window text in its header (`.pane-win`) is not
  shown (the readings need the width); in free mode the Strings chart's own
  LIVE is not shown (the chart it follows has one).
- Free, the ruler and the scrub bar act on the chart last touched; the
  ruler's left gutter `.ruler-owner` names it. Nothing on the server; a
  phone with the new payload starts Free.

---

## 2026-10-26 — BEGIA Local's window: /?app=local (shared `ui/` and `app/`; nothing for the phone to do)

- js/105: a page opened with `?app=local` sets its title to "BEGIA Local —
  process data recorder" (the port added off 8080) and takes none of the
  Windows app's defaults (engDesktopDefaults returns at once). Only
  app/window.py opens that address; a phone never does.
- app/window.py: a `kind` ("window" | "local") through its functions -
  its own profile folder (window-local), page, title and taskbar id. Inert
  on Android.

---

## 2026-10-25 — the PC app window's defaults: engineering + "system" (shared `ui/` and `app/`; nothing changes on yours)

- js/100: `appWindow` (the page's address has `?app=window`, which only
  app/window.py opens) makes `defaultLayout()` "engineering" and the
  unchosen theme "system". `chooseTheme(t)` (Options' cards and select,
  the menu) records localStorage `theme_choice`="1" before applyTheme; a
  phone never opens ?app=window, so its defaults are as they were.
- /api/state gains `desktop_app` (frozen exe on win32); js/105
  `engDesktopDefaults` reads it once for a loopback page without the
  query. A phone's server says false.

---

## 2026-10-25 — app/serve.py: a time limit on the servers' shutdown; a Quit watchdog (shared `app/`; nothing for the phone to do)

- Both uvicorn.Config get `timeout_graceful_shutdown=GRACEFUL_S` (5 s):
  connections still open 5 s into a stop are cancelled and the ASGI
  lifespan runs. A shell that calls serve.run() stops at most 5 s later
  than before when a client hangs, and never hangs on one.
- `request_stop()` (the PC's tray Quit only) arms a daemon watchdog that
  ends the process 30 s after (120 s while a trial is being closed). Not
  reached on Android unless the shell calls request_stop.

---

## 2026-10-25 — routes/ws.py notes a loopback socket before the door (shared `app/`; nothing for the phone to do)

- `S.loopback_seen_ms` (app/state.py) is set in the socket route for a
  socket from 127.0.0.1 / ::1 before the licence and sign-in refusals;
  only app/serve.py's window opener reads it (to-do 20, a PC's restart).
  On the phone it is set and read by nobody.

---

## 2026-10-25 — the page's title carries its port off 8080; BEGIA_PORT (shared `ui/` and `app/`; install with the next payload)

- js/105-engineering.js, at load: `document.title += " (<port>)"` when
  `location.port` is set and not "8080". A PC's second BEGIA (a test copy)
  finds and fronts its own window by that title (app/window.py
  `page_title(port)`, `find_window(port)`). On the phone a WebView shows no
  title, so nothing is seen; if the shell serves on a port other than 8080
  the title string changes all the same - tell me if anything of yours
  reads `document.title`.
- app/state.py: `PORT = int(os.environ.get("BEGIA_PORT") or 8080)`; a shell
  that sets its own port by assigning `main.PORT` is unaffected (the
  variable is read at import, the assignment after).
- app/window.py `brand_window` (the taskbar identity through the window's
  property store) runs only in a frozen exe on win32: nothing on Android.

---

## 2026-10-24 — a third layout, Engineering, and the themes eng-light / eng-dark / "system" (shared `ui/`; install with the next payload)

- js/100: `THEMES` gains `"eng-light"` and `"eng-dark"` (THEME_META too);
  boot.html's `var THEMES` list has the same two, as test_theme_ids.js
  demands. `"system"` is a CHOICE, not a theme: `applyTheme("system")`
  saves `theme=system` and sets data-theme to eng-light or eng-dark by
  `prefers-color-scheme` (`resolveTheme`, `systemDark`), following a change
  live. `noteLook` hands the shell the theme WORN (`data-theme`), never
  "system", so the boot page needs nothing new beyond the two ids.
- js/100: the layout "engineering" (`applyLayout`, `wantedLayout`,
  `engineeringFits` = desktop and the rail fits). It is never chosen on a
  phone or a tablet (the Options row hides the option off a desktop,
  js/110), and `wantedLayout` falls back to classic where it does not fit,
  so nothing changes on yours. `placeNav` moves #chip-conn, #chip-acq,
  #rec-indicator, #armed-chip, #time-controls and #trial-controls into the
  command bar's slots in that layout and back into #topbar in their old
  order otherwise - the same elements, as the rail's trial bar does.
- New js/105-engineering.js (after js/100): the status bar's words
  (`engStatusWords`, pure) painted once a second while the layout is on;
  new css/115-engineering.css after 110-themes (also linked in boot.html);
  index.html gains #eng-menubar, #eng-cmdbar (slots #eng-slot-acq/-trial/
  -rec/-time), the sidebar's `.eng-ph` header and #eng-statusbar, all
  `.eng-only` (hidden except in that layout). js/010 `palette()` goes by the
  theme worn: eng-light is a light ground (COLORS_HMI), eng-dark a dark one.
- Phase 2 (same day): `#eng-cards` after `<main>` in #layout - the task
  cards Trial / Chart / Info with vertical tabs (js/105 `engCardShow`,
  `paintEngCards`; localStorage `eng_card`). In the engineering layout
  placeNav moves every `.card[data-group="record"]` into `#eng-slot-record`
  and back into #sidebar before the first `.card[data-mod="review"]`
  otherwise; `.tab[data-tab="record"]` is hidden there. Nothing on a phone.
- The signal table: `#eng-table` (`.eng-only`) after `#time-ruler` in
  `<main>`; js/105 `engTableRows` / `engTableSig` (pure), `buildEngTable`
  on a change of the signal list, `paintEngTable` on the tick reading the
  live `store` through `readingText`; hidden when `chartsShown()` is false
  or there are no signals. Reads `signals`, `store`, `status`,
  `touchedPane`, `paneLabel`, `colorOf`, `addressOf`, `touchPane` - all
  guarded with typeof. Nothing on a phone. 2026-10-25: the menu bar -
  `#eng-menus` inside `#eng-menubar`, built by js/105 `buildEngMenus()` from
  `engMenuSpec()` (every entry calls setModule / setSuite / livePage /
  openPicker / startGuide / applyLayout / applyTheme / applyScale or clicks
  btn-trial, btn-mark, btn-arm); placeNav now `prepend`s the brand and
  `append`s the modules in that row. Nothing on a phone. Shown only with
  `data-mod="monitor"` and `viewMode !== "trial"`; `.eng-table-wrap` is a
  size container (Address/Type hidden under 760 px of its own width).

---

## 2026-10-24 — the PC's exe is windowed, with a tray icon (shared `app/`; nothing for the phone to do)

- New app/tray.py (win32 only; serve.run starts it only on win32 with a
  window wanted) and app/winconsole.py `capture_output()` / `LogWriter`:
  where sys.stdout/stderr are None (the windowed exe) every print becomes a
  log record, and app/state.py then gives the root a NullHandler instead of
  a stream handler (the file handler is added as before). On the phone
  stdout is not None, so nothing changes: `output_captured()` is False and
  basicConfig is as it was. app/serve.py `_serve` now builds a
  uvicorn.Server for the HTTP listener too (no `uvicorn.run`) and exposes
  `request_stop()`; a shell that calls `serve.run()` sees the same two
  listeners as before.

---

## 2026-10-24 — the init frame names its build; a page on another build reloads (shared `ui/` and `app/`; install with the next payload)

- routes/ws.py: the init frame carries `"build": version.build()`. js/020
  `buildChanged(build)` keeps the first init frame's build as the page's
  own and, on an init frame from another build, `location.reload()`s before
  anything of the frame is taken. A frame without `build` (an older
  server) changes nothing.
- Why: on a PC BEGIA now opens in a window of its own (new app/window.py:
  Edge or Chrome in app mode; a second start brings it to the front; an
  update's restart leaves it there) and the page in that window reconnects
  to the new build. On a phone the same page reconnecting to its own BEGIA
  after a payload install reloads onto the new scripts the same way; a
  phone's page open on a laptop reloads when the laptop updates. Nothing
  for the shell to do. app/window.py is a no-op off Windows (`find_window`
  0, `app_path` None); nothing in it is reached on Android.

---

## 2026-10-23 — the rail is a PC's default; the layout choice has a key of its own (shared `ui/`; install with the next payload)

- js/100: a layout chosen in Options is kept as localStorage `layout_choice`
  (`applyLayout(l, true)` from js/110); the start no longer writes `layout`.
  None chosen: `defaultLayout()` - the rail where `deviceKind()` is
  "desktop", the tabs on a phone or a tablet, so nothing changes on yours.
  An old `layout` of "rail" counts as chosen (the default was "classic", and
  every start wrote it, so "classic" there says nothing).
- Options names the device's own: "Rail — down the side (default)" on a PC,
  "Bottom tabs (default)" on a phone or a tablet.
- The ruler (js/015 `rulerLabels(splits, incr, phone, at)`, `at.x(i)` /
  `at.w(text)` in canvas pixels; `rulerTop` / `rulerUnder`): the whole date
  also moves to the next tick when it would run into that tick's clock.

---

## 2026-10-23 — the time and the date as chosen in Options (shared `ui/`; install with the next payload)

- New js/015-timefmt.js, loaded right after js/010: `clockText(t, {ms,
  secs, fmt})`, `dayText(t, fmt)`, `dayClockText`, `stampText(iso)`,
  `monthDayText`, the ruler's `rulerLabels` / `rulerValues(phone)`, and
  `setTimeFormats(time, date)`. The choice is per browser, localStorage
  `time_fmt` ("24" | "12") and `date_fmt` ("iso" | "dmy" | "mdy" | "dot");
  nothing new on the server.
- Options > Display has `#time-fmt-sel` and `#date-fmt-sel` after the text
  size. Every `toLocaleTimeString` / `toLocaleDateString` on the page is
  gone: `fmtT`, `iocHms`, `dbvClock`, `iopWhen`, the readings' "since", the
  share "until", the trial line and the overlay list say it through them.
- The ruler's ticks (js/180 `buildRuler`): `rulerValues(isPhone())` in
  place of `PHONE_TIME_STAMPS` (removed). A phone keeps what that table
  did - the clock only under its seconds, the day without its year - and
  the whole date under the first tick now goes under the first tick it
  fits under instead of losing its first characters at the left end.
- js/170 `clockTicks` says its hours as chosen; `clockSpace()` spaces a
  12-hour axis wider (js/180, js/185).

---

## 2026-10-23 — a folded chart maximized shows its plot (shared `ui/`; install with the next payload)

- js/180 `isFolded(paneNo)` is false for `maximizedPane` (the redraw, the
  build and the sizing all read it); `foldKept(paneNo)` is the fold as
  saved, which js/055's pane menu offers to undo. The phone's landscape
  auto-maximize shows a folded first chart too.

---

## 2026-10-23 — live charts: thinned to the pane's pixels, not drawn while hidden (shared `ui/`; install with the next payload)

- js/190 `thinForPixels(t, v, a, b, cols)`: each pixel column's lowest and
  highest, in order, the ends kept, a null kept. `displaySeries(sig, now,
  lo, hi, cols)` / `liveSeries(..., cols)` thin when the window holds more
  than 2*cols+2 points (no `cols`: as before - Analyse); `holdAcrossGaps`
  then only across two columns or more. `redraw()` passes `cols` =
  max(200, pane width).
- `chartsShown()` (#chart-scroll not hidden): `redraw()` and the smooth
  slide skip the charts while a page is over them; js/252 `livePage("graph")`
  calls `redrawSoon()`. `redrawSoon` waits max(80 ms, 3 x the last
  redraw's cost).
- Why: Chrome closed the laptop's page, out of memory, with 80 signals at
  10 ms on a 10-minute window. A phone with many fast signals is helped the
  same way.

---

## 2026-10-22 — the website's licence key is trusted (shared `app/`; install with the next payload; the shell's own list is yours)

- app/access/licence.py `LICENCE_KEYS` gains `"1da9b85ebee83fdf":
  "6602191c1d0d46d57f1c79c0da75a5771167e1823b6387fb82dbcb25dde78727"` -
  the website admin page's key (docs/WEBSITE-ADMIN-DESIGN.md), made by the
  owner with the Licence Manager's tools/make_web_key.py.
- **The shell's own licence list** (`LICENCE_KEYS` in
  runtime/begia_shell/trust.py, on your local branch `licence/phone` - not
  on origin, so not touched from here) needs the same line, and its test
  `test_the_licence_key_is_the_managers` the second entry, when that branch
  goes in; then an APK. Until then a phone's payload accepts a web-signed
  licence and the shell's own check does not.

---

## 2026-10-22 — the I/O check holds "nothing found" until the DB could answer (shared `app/` + `ui/`; install with the next payload)

- app/iocheck/correlation.py `correlate(..., now_ms=None, gap_ms=0)`: with
  `now_ms`, an input that would be not mapped / too short / partial / too
  slow while its latest edge + its window's end + `gap_ms` (the members'
  read period) is still ahead stays `{"state": "searching", "to": [],
  "settling": true, "settle_until": ms}`. check.py passes `now_ms` and the
  search's `every_now`/`every_ms`, and correlates again at the earliest
  `settle_until` though nothing moves (`_settle_at`).
- js/280 `iocStripShort(st, short, settling)`, `iocState(...)` carries
  `settling`; js/284 says "waiting for the DB" (arrow, list, strip) and
  "Updates in place in a moment" for a settling input - the phone shows
  the same words. `iocStrip` and `iocPopFound` too: "both edges seen -
  reading the DB members, one moment", and no "release it" asked.

---

## 2026-10-22 — the guide (shared `ui/`; install with the next payload)

- js/268-guide.js (new, before 270-boot) + css/145-guide.css (after
  140-late; boot.html links it too): `startGuide()` from Options' new
  first card `#ov-help` / `#btn-guide`. `GUIDE_STEPS` [{sel, go, title,
  text, look}] - `go` is `guideTo(mod, tab)` (setModule + showTab);
  `guideSpot(rect, cw, ch, vw, vh)` places the card and the arrow (pure).
  While it is up it takes the document's click/dblclick/keydown in the
  capture phase: a `look` step's function is not pressed, the one-key
  shortcuts wait (Space), Escape ends it; it hides while `modal-open`,
  `pn-open`, the picker, a dialog, the report or a body-level menu is up.
  On the phone its targets are the bottom tabs (`.mod[data-mod=…]`).

---

## 2026-10-22 — a PC's code with its board; the internet's date (shared `app/`; install with the next payload)

- app/access/licence.py: a PC's identity is `win:<guid>|board:<SMBIOS UUID>`
  (`board_uuid()` reads GetSystemFirmwareTable 'RSMB'; `board_from_smbios`
  parses it; placeholders give ""). `identities()`, `machine_codes()` (the
  shown code first, then the MachineGuid's alone), `ledger_code(path)` (the
  code the installed licence names, else the first). `verify()` and
  `pick_from_pack()` take one code or a list; `status()` takes `codes` and
  adds `codes` and `ledger` to its dict. **On a phone nothing changes**: an
  `and:` identity is one code, as before.
- app/access/usage.py: the ledger is filed under `status["ledger"]`; the
  internet's date is asked (`_maybe_net`, a HEAD to config.BACKEND, its Date
  header, through `_tls()` - on a phone the Android roots) at the start and
  every 6 h, raising `clock_max`; BEGIA_USAGE_SEND=off and config
  `licence.net_date` false switch it off. routes/access.py installs a
  licence naming any of the codes and picks up online by each in turn.
- Nothing for the shell: its own `code_of` on the phone's id is unchanged,
  and the vectors are the same.

---

## 2026-10-21 — a list of names added at once, as a TIA tag table (shared `app/` + `ui/`; install with the next payload)

- `POST /api/signals/by-names {names: [..], group, pane_name, rate_ms, anyway}`
  (routes/signals.py `add_by_names`, bodies `ByNamesBody`): each name as
  `/by-name` takes one (`tia_query`, `find_tag`), the found ones probed and
  added at once into `group` (appended to `cfg.groups` when new; "" =
  Ungrouped) and one pane - the one whose `cfg.panes[n].name` is
  `pane_name` (letter case aside), else max+1, named `pane_name` (or its
  stale config dropped). Answers `{rows: [{name, node_id?, added?, why?}],
  added, group, pane}` - a row per non-empty name, in order. More than
  `ADD_ASK_OVER` found: 422 `{detail, anyway, count, total}`, as
  `/api/signals/bulk`. 409 not connected / a trial / the source moved.
- js/136-tagtable.js (new, after 135): `openTagTable(prefill)` - the window
  `#tag-box` over `#tag-back` (z 66/67: over the picker, under the dialog);
  `tagRows` [{name, state "" | "added" | "why", why}] outlive it;
  `tagPasteNames(text)` (a line a row, its first non-empty cell, a header
  left out), `tagPasteAt(i, text, whole)` (Excel-like: writes over row i
  and down). While open it takes the document's keydown and paste in the
  capture phase (Space starts no trial behind it). Button `#btn-tag-table`
  in the Signals toolbar. js/135 `sigNewRow`: a paste of several rows opens
  it with them; one tabbed row gives its first cell. css/080.

---

## 2026-10-21 — the percent views: 0..100 % and -100..100 % (shared `app/` + `ui/`; install with the next payload)

- `SignalCfg.fmt` takes "pct" (0..100 %, 0 % at 0 counts / 4 mA) and "pctc"
  (-100..100 %, 0 % at 13824 / 12 mA) too.
- js/070: the mA helpers became `AN_VIEWS` {ma, pct, pctc}: [unit, decimals,
  count->value, value->count]; `anOn(sig)` (Live) / `anView(sig)` (a trial's,
  by today's signal) give the view or ""; `anOf`, `anText`, `anLin`,
  `anCount`, `anUnit` take it. (maOn, maView, maOf, maText, maLin, maCount
  are gone.) `fmtChoices` lists ma, pct, pctc for `maFits` types;
  `fmtMenuChoices(ref, after)` makes the menu row - one % button, lit in
  either percent view, `again: true` so a press on it lit turns to the
  other - used by the readout chip (`AN_CHIP` text: mA, %, ±%) and
  `signalMenu`.
- js/055 `openCtxMenu`: a choice with `again` acts when it is the lit one.

---

## 2026-10-21 — a signal added by its exact name (shared `app/` + `ui/`; install with the next payload)

- `POST /api/signals/by-name {name}` (routes/signals.py `add_by_name`):
  `tia_query` takes the quotes off, the driver's new `find_tag(name)` gives
  the node ids it stands for (S7: the symbol, its block opened; IArea./
  QArea./MArea. + a tag's own name; a whole address; the letter case only
  as a fallback - OPC UA: the index's variable whose s7 name or browse path
  is it), one is added through `add_signal` (pane: a new one; group "").
  422 empty, 404 none, 409 several / already in the list / a trial / not
  connected.
- js/135 `sigNewRow`/`addByName`: the first row of the Signals table under
  its header (js/130 `renderSigTable`), an input `#sig-new-name` whose text
  (`sigNewText`) and caret survive a rebuild. css/080.

---

## 2026-10-21 — TIA's quotes off a search (shared `app/` + `ui/`; install with the next payload)

- `GET /api/search` takes every `"` off `q` before the driver sees it
  (routes/signals.py `tia_query`), so a name copied from TIA finds its tag
  whichever page asks. js/040 `runSearch` takes them off the box too and
  writes the cleaned text back into it.

---

## 2026-10-21 — the format by place: I/O WORD/INT mA, a DB's WORD binary, its INT decimal (shared `app/` + `ui/`; install with the next payload)

- The signal list carries `area` ("in", "out", "mem", "db", "other") from
  the driver's `area_of` - shown, not stored (routes/common.py
  `_signals_payload`). Over OPC UA it is known once the index is built: the
  driver now calls its status callback then, and `State._driver_status`
  sends the list again the first time `index_state` turns ready/partial.
- js/070 `fmtNow`'s own: WORD/INT/UInt16/Int16 of the inputs or outputs
  (`ioArea`: `area`, a %I/%Q `abs_address`, or IArea./QArea.) -> "ma"; any
  other WORD/UInt16, and a DWORD -> "bin" (unscaled); else "dec".

---

## 2026-10-21 — a format by type: WORD/INT mA, DWORD binary (shared `app/` + `ui/`; install with the next payload)

- `SignalCfg.fmt` "" is now the type's own (js/070 `fmtNow`: WORD, INT,
  UInt16, Int16 -> "ma" when `maFits`; DWORD -> "bin"; else "dec"); decimal
  chosen is stored as "dec" (`PATCH /api/signals {fmt: "dec"}` keeps "dec").
  `fmtChoices` values are "dec" | "hex" | "bin" | "ma"; `fmtNow` always
  returns one of them. `bitsText`, `maOn`, the axis tag and the sidebar's
  `.bits-row` read `fmtNow`, never `sig.fmt`.
- js/180: a binary reading's `.val` gets `.bits` (css/060: 13 px, breaks).

---

## 2026-10-21 — mA in Analyse; Add signals shows and finds the address (shared `app/` + `ui/`; install with the next payload)

- js/070: `maView(sig)` (Live's `maOn`, or a trial signal's by today's of its
  node, `fmtSource`, when its recorded gain/offset are 1/0), `shownNum`,
  `shownText`, `shownUnit`, `shownSeries`, `fmtShown` (was `liveSigVal`),
  `fmtDrawn` (a value already in mA), `fmtChip(ref, cls, after)` - the one
  chip for Live's readouts (`.ph-fmt`), Analyse's palette rows (`.sd.an-fmt`)
  and a trial's pane heads.
- js/220 `updateAnalysis` draws `shownSeries`; the tooltip `fmtShown`; the
  A/B table `shownText`, Δ/rate from `shownNum`, the mean via `maLin`, the
  unit `shownUnit`; js/210's extreme rings `shownNum`. js/240: a trial pane's
  series (and overlay) `shownSeries`, its tooltip `fmtDrawn`, its figures
  `shownStats` - `sigStats` (the report's) unchanged.
- js/040 `PICK.meta: true`: the type and the `abs` address on every row of
  Add signals; css/140 `.tnode .ioi-abs` ordered after the name. The search
  box says "a name, or an address like IW64 or %I12.3".
- app/drivers/s7plus/driver.py `address_query(q)`: IW4430, I3600.2, IX12.3,
  MD100 (no %) are addresses; `search()` then gives the tags at that address
  first and still the names; with % an address only, as before.

---

## 2026-10-21 — Live: a WORD's format on its chart; an analog word in mA (shared `app/` + `ui/`; install with the next payload)

- `SignalCfg.fmt` takes "ma" too (`PATCH /api/signals {fmt}`; 422 names it).
- js/070: `fmtChoices(sig)` ([value, label, words]: DEC/HEX/BIN for a
  `bitWidth` type, + "4-20 mA" for an unscaled WORD/UINT/UInt16/INT/Int16 -
  `maFits`), `fmtFits`, `fmtNow` (the format in force). `maOn`, `maOf`
  (a sample to mA: a WORD's 32768+ wraps negative; 16#7FFF/16#8000 -> null),
  `maText` (3 places, "overflow"/"underflow"), `maLin`/`maCount` (Y limits,
  kept in counts), `liveSigVal` (fmtSigVal in mA + " mA"). `numText` reads
  through `maOn`; `wholeType` (+ `INT_TYPES`): an INT/DINT's whole number
  without ".00" in numText, fmtVOf and the axis tag.
- js/190 `liveSeries` = `displaySeries` in mA for an `maOn` signal - Live's
  redraw only; Analyse keeps `displaySeries` (the count).
- js/180: a `.ph-fmt` chip on each readout's row 2 (hidden on a phone, where
  the readout's long-press menu has "Shown as"); the unit reads "mA"; the
  tooltip and the chart menu's Copy the values use `liveSigVal`; the ⋯
  menu's Y limits are typed in mA for an mA trace. css/060 `.ph-fmt`,
  css/130 its 36 px touch size.
- js/170 `fmtTick(v, dec, incr)`: k/M/G only where one decimal of it tells
  the ticks apart, else the whole number.

---

## 2026-10-21 — the I/O check project: the hardware's channels with the project's signals (shared `app/` + `ui/`; install with the next payload)

- app/iocheck/hardware.py `place()`: an output module's (DQ/DO/AQ/AO) input
  bytes are its outputs' value status - `status: True`, `channel` = the bit
  (None for a whole byte); before, they came back as input channels.
- js/289: `iopHwPaint(hw, sigs)` now takes the project's signals and is
  rebuilt on every draw (open stations in `iopHwOpen`, scrollTop kept);
  `iopHwPlaced(sigs)` maps station -> `slot|module` -> {values, qi, other};
  a module's `table.iop-hw-ch` has a row per channel: signal + status, its
  QI signal + status; `.iop-hw-sig` click = `iopPick`, contextmenu =
  `iopMenu`. By default only the stations carrying signals (the
  `.iop-hw-all` tick shows all).
- css/159: on `data-layout="phone"` the address goes under the name and the
  table's padding shrinks - it fits 375 px with no sideways scroll.

---

## 2026-10-21 — the I/O check project: Show the hardware; its menus close (shared `ui/`; install with the next payload)

- js/289: the hardware line gets a `.iop-hw-toggle` button; `iopHwPaint(hw)`
  fills `#iop-hw-view` (index.html) - stations by `group`, `details` per
  station, its modules' table made when opened; rebuilt only when the
  hardware changes. css/159 `.iop-hw-*`.
- The toolbar's `details.iop-dd` menus: one open at a time; closed by a
  pointerdown outside, Esc, an item clicked or a file picked.

---

## 2026-10-20 — the I/O check's hardware read from a real export (shared `app/` + `ui/`; install with the next payload)

- app/iocheck/hardware.py: a `System:Device` inside a device is a module of
  it; a station's `name` is its head module's own name when it has one
  (`device` keeps TIA's), plus `group`, `pn_name`, `ip`; a module has
  `kind` and `channels`; `place()` returns `status: True` (and the channel
  it is the status of, or None for a whole byte) past a module's channels.
- js/289: `iopChannel(hw, words)` for the Ch column and the tooltip; a
  station header shows `pn_name`, its tooltip TIA name / folder / IP.
  Reports: `project._channel_text` ("QI n").

---

## 2026-10-20 — the phone shows its hidden four; shell 3.3 has googleIdToken (shared `ui/`; Begia-Mobile branch `shell/google-signin`)

- css/120-phone.css no longer hides `.pane-fold`, `#vb-seal`,
  `#vb-overlay` (and its label), `#tb-file` or `#chip-conn .sc-acts`. On a
  phone the connection's Retry/Edit are built into `#linkbar` as
  `.lb-acts` (`connActs(into, st)`, js/030); the chip's `#conn-acts` stays
  hidden there. `tests/js/test_phone_shows.js`.
- **Shell 3.3** (versionCode 6; SHELL_VERSION still 3), built by the
  desktop session on Begia-Mobile branch `shell/google-signin` (51eabd3,
  from `licence/grace-per-licence`, so it carries grace_days too):
  `BegiaShell.googleIdToken(nonce)` per the 2026-10-14 contract -
  Credential Manager (androidx.credentials 1.3.0 + googleid 1.1.1, the
  callback API), `window.begiaGoogleIdToken({token} | {error})`,
  `"cancelled"` on back-out. Release APK signed with the release key
  (SHA-1 06:B6:73:7D:F6:40:EB:D5:A5:7C:D6:9E:E6:36:CB:79:FA:27:AB:86). The
  owner adds the Android OAuth client; the real sign-in is theirs to try.
  Merge the branch into your line when you are next on it.

---

## 2026-10-20 — the project map's menu is openCtxMenu (shared `ui/`; install with the next payload)

- js/289: `iopMenu` opens `openCtxMenu(x, y, iopMenuItems(id))`; the old
  `#iop-menu` element, `iopMenuClose` and `.iop-menu*` CSS are gone. A
  finger's long press on the map is still a run (iopPress), as before.
- js/055: an item may carry `cls` (its own class); css/159 draws the
  verdict dots for `.ctx-item.st-*` (`st-unchecked` a ring), over the touch
  padding of css/140.

---

## 2026-10-20 — Live: the scrollbar's room kept; a count on every chart (shared `ui/`; install with the next payload)

- `#sidebar` and `#chart-scroll` (css/030) have `scrollbar-gutter:
  stable`. On a phone's overlay scrollbars it takes no room.
- `tileCount` (js/070) is always shown now (not only folded); `paneCount(n)`
  (js/180) beside a chart's name, `.pane-count` (css/060), in Live's panes
  and the Strings chart (js/185). On a phone the tile keeps the number
  alone, the chart header keeps the word (`.pane-count .pt-count-w`).

---

## 2026-10-20 — Live's tree fixed: the list again at link-up; sections as levels (shared `app/` and `ui/`; install with the next payload)

- `State._driver_status` (app/state.py): a link that comes up broadcasts
  the `signals` frame after the status - over S7 `block`/`section`/`dtype`
  are known only once connected, and a page that got its list before had
  `block: ""` everywhere (Live's tree flat). Pinned in
  tests/py/test_link_up_signals.py.
- `liveLevels(sig)` (js/070) for Live's tree: sigLevels, and over S7 the
  name's levels after the block when the name starts with `sig.block` and
  ends in the node id's member (`1YPH907.Input.areaLocal` for node id
  `1YPH907.areaLocal`). `sigTreePlan` takes it as a 6th argument
  `levelsOf` (default sigLevels; the Signals table unchanged).

---

## 2026-10-20 — Live's tree of blocks and members; the dialog's long label (shared `ui/`; install with the next payload)

- `#btn-sig-tree` in the Signals card header and *Show as a tree* in
  `tileMenu` (js/070): `setLiveTree(on)` (localStorage `live_tree`);
  `renderSignalList` gathers a tile's rows and `liveTreeFill(body, items)`
  places them by `sigTreePlan(items, group, pool, liveTreeOpen, true)`
  (js/130 - new `isOpen` and `compactTop` arguments, branch entries carry
  `path`). Branch rows `.sig-node` (fold, `.sig-node-tick` -
  `setTracesHidden(ids, hide)` in js/180, `.sig-node-name`, `.sig-node-n`);
  rows indented by `--tree-depth`; folds in localStorage `live_tree_folded`.
  On the phone the Tree button wraps under Rate - checked at 375 px.
- js/050: a field label longer than `DLG_LABEL_CH` (11) gets `.dlg-stack`
  (above its box); `.dlg-field`'s first column is `11ch`, nowrap.

---

## 2026-10-20 — A trial's time: `app/clock.py`, the PLC's clock, bad readings (shared `app/` and `ui/`; install with the next payload)

- New `app/clock.py`: `CLOCK.now_ms()` stamps every sample, trial and mark
  (`recording/meta.now_ms`, the OPC UA / S7 / UDP drivers, the push and
  socket floors, the trigger's elapsed time, IoCheck's clock). Steady from
  an anchor on `time.time()`: a step of the wall clock is followed outside
  a trial (`CLOCK.steps`) and noted inside one (`hold()`/`release()` from
  `Recorder.start/stop`, the notes written by `flush`). A sleep is detected
  with `CLOCK_BOOTTIME` on Linux/Android (GetTickCount64 on Windows): the
  phone's suspend counts as time that passed. Nothing past Python 3.11.
- OPC UA: `_measure_clock()` reads `Server_ServerStatus_CurrentTime` (three
  reads 0.3 s apart) at connect and every 60 s; `_quality_and_time` moves
  each SourceTimestamp by `CLOCK.plc_offset`. A server whose CurrentTime
  does not run with the laptop's is not believed.
- Config `trial_clock` (`"pc"` | `"plc"`), `PUT /api/trial/clock {clock}`;
  the status frame carries `clock: {trial, plc_offset_ms, plc_source}`.
  Trial meta: `time_base`, `plc_offset_ms`, `time_base_note` (in
  `PROVENANCE_KEYS`, so in the CSV preamble).
- Trial card: `#trial-clock-row` (`#clock-sel`) and `#clock-note`, painted
  by `paintTrialClock(st)` from `setStatus` (js/060, js/030). The phone's
  Trial card gets them too - look at it there.
- Bad readings: `state.page_points` sends a bad sample as `[t, null]`; the
  charts' series are `spanGaps: false` now (js/100 `laneSeries`, js/180,
  js/220, js/240) - a null is a gap, uPlot.join's undefined still spanned.
  `trial_data`'s series carry null for bad rows; its stats and
  `range_stats` are over good rows, `n_bad` in both. CSV: an empty cell and
  `# bad_quality:` lines; .dat NaN.
- Report (js/250): a *Times from* row after Time zone (`reportClockText`);
  the Time zone line says "in the time zone of the PC" now.
- `SimCfg.clock_skew_s`; PlantSim writes its CurrentTime every tick.

---

## 2026-10-19 — Analyse: one digital column; the empty chart said (shared `ui/`; install with the next payload)

- `buildAnalysisChart` (js/220): the first digital group gets
  `digitalAxis(...)` (js/100), the others `{scale, show: false}`;
  `digitalAxisPlugin` draws every band's FALSE/TRUE in that column. The
  grid goes to the first shown analog column. The axis budget counts the
  digital column once (`analysis.axesShown/axesTotal` are columns now).
- `anNoData(u, src)` / `anNoDataText(data, src, connected)`: a `.an-nodata`
  line in the plot while no series has a sample. No route changes.

---

## 2026-10-19 — Analyse's tree: a branch's tick (shared `ui/`; install with the next payload)

- `renderPalTree` (js/220) puts a `.pal-tick` checkbox on every
  `.an-pal-branch`: `palSetBranch(keys, on, label)` -> `anSetMany`; asks
  (`askConfirm`) before adding more than `PAL_ASK_OVER` (100). Tri-state
  (indeterminate when some are on). No route changes.

---

## 2026-10-19 — I/O check: a tolerance for analog signals (shared `app/` + `ui/`; install with the next payload)

- **`POST /api/iocheck/tolerance {tol, node_ids?}`**: without `node_ids`
  the general tolerance (`AppConfig.iocheck_tol`, every input's own
  cleared); with them, those inputs' own (`SignalCfg.tol`; `tol` null back to
  the general one). Answers `{tol_all, check}`; saves and sends the
  `iocheck_inputs` frame, and the whole check when one runs.
- **New fields:** the inputs payload's **`tol_all`**; each input's **`tol`**;
  the session's **`tol_all`** and each row's **`tol`** (null for a digital
  input). A number with a tolerance moves when it is that far from where it
  last moved, so frames may carry fewer edges for jittery analog rows; an
  analog edge `[t, v, 1, up]` after a connected reading is a move while
  wired (`iocAnalogMoved`, js/280).
- **The CSV** gains a last column, **`tolerance`**.
- **The page:** `#ioc-tol-box` (`#ioc-tol`, `#ioc-tol-set`,
  `#ioc-tol-says`) on the Check tab's setup panel; *Tolerance...* in the row
  menus (`iocAskTol`, js/284). A digital input has none.
- **Do:** nothing for the shell or the boot test (no key changed meaning;
  the CSV's columns grew by one at the end).

---

## 2026-10-19 — the check's popup minimizes to a bar; skipped stays skipped (shared `ui/`; install with the next payload)

- `iocPopMin()` (`localStorage.ioc-pop-min`) and `iocPaintMini(q)` (js/284):
  minimized, the popup is `.ioc-pop.mini`, a bar at the bottom with
  `.ioc-mini-open` (data-act `min`, opens it again) and ×. Each view's head
  has `.ioc-min` (data-act `min`). New `IOC_ICON.down` / `.up` (js/282).
- `announce()` (js/286) passes over a row whose status is `skipped`: no
  popup, no `#ioc-last` line, no vibrate. `POST /api/iocheck/reset` (Again)
  is the way back, as before. No route changes.

---

## 2026-10-19 — the P&ID reader marks what is on the check list (shared `ui/`; install with the next payload)

- `pn.listed` (js/295) holds the node ids of the Inputs tab's left list:
  filled by `GET /api/iocheck/inputs` when the panel opens and by every
  `begia-iocheck-inputs` event (the `iocheck_inputs` frames). A hit on it
  gets `.pn-sig.listed` and a `.pn-listed` "to check" badge; its tag a
  `.pn-listed-n` count. No route changes.

---

## 2026-10-19 — the P&ID reader: outputs found, the find box in the PLC's names; .A / .B names kept (shared `app/` + `ui/`; install with the next payload)

- S7 `index_map()` flattens the native areas (IArea, QArea, MArea ...) before
  it answers, as `search()` does: `POST /api/pnid/drawing/{id}/match` can
  now return `out` hits (a valve's -Cmd) it never could on a CPU whose QArea
  nothing had opened.
- `pnShown` (js/295) also lets a tag through when one of its PLC hits'
  name, path or address holds what was typed.
- `iocShort` (js/280) keeps `1PIT972.B-Fbk` whole: a last element of one
  letter or digit (with an optional -suffix) belongs to the tag before it.

---

## 2026-10-18 — the group header's tick fixed; + New group asks a name (shared `ui/`; install with the next payload)

- `.sig-group .gtick` gets `width: auto` - the table's inputs are 100% wide,
  so the tick spanned the header (v0.9-379/380), hid `.gname` past the edge
  and caught every tap on the header. Take this payload over 379/380.
- `#btn-new-group` asks the name (`askPrompt`) before `POST /api/groups`.

---

## 2026-10-18 — grips on the signals, dragged by finger (shared `ui/`; install with the next payload)

- `gripDrag(grip, {start, over, drop, done, scroller})` and `sigGrip()`
  (js/040): a drag by pointer events with pointer capture, so it starts from
  a finger in the WebView, where HTML5 drag and drop never does. The grip
  (`.sig-grip`, `touch-action: none`) stops the row's mousedown, touchstart
  and pointerdown, so no selection, sweep, native drag or long-press menu
  starts from it. A `.grip-ghost` label follows the pointer.
- Live's rows (`#signal-list .sig`): the grip ends the row (grid column 4;
  on the phone layout column 5, after the tools); it drops onto a
  `.pane-tile` (a place in its list, `tileInsertAt`) or a `.pane[data-pane]`
  - `moveSignalTo(sig, pane, before)`, the same move the tile's HTML5 drop
  makes now.
- The Signals table: the grip is in `td.act` before the tick
  (`sigTableGrip`); it drops the selection (or the row) on a
  `tr.sig-group`, which now carries `data-group`. No route changes.

---

## 2026-10-18 — the signal search: own-name hits first, block totals, 1000 in the picker (shared `app/` + `ui/`; install with the next payload)

- `GET /api/search` (S7 driver): tag hits whose own name (after the block)
  holds the query come before those found only through the block's name;
  natural order within each; an address query is unchanged. New field
  `block_totals: {block: n}` for the blocks on screen - how many hits each
  holds of all of them. OPC UA answers without it.
- The picker asks `limit=1000` (`PICK_HITS`, js/040); `drawHits` puts a
  `.tree-more` line above a list cut short, and `hitTree(node, q, ctx,
  totals)` shows a top-level block as "36 of 1200".

---

## 2026-10-18 — the Signals table's groups: from a selection, dragged whole, one tick, folding (shared `ui/`; install with the next payload)

- The group header (`tr.sig-group`, js/120 `groupHeaderRow`) gets a fold
  button (`.gfold`, folded groups kept in `localStorage.sig_groups_folded`,
  their rows not rendered) and a tri-state tick (`.gtick`) that sends
  `PATCH /api/signals/bulk {node_ids, active}` for the whole group.
- The row menu (`sigTableMenu`) has *Create a group from these…*
  (`sigGroupFrom`: `askPrompt`, then `POST /api/groups {name}` and
  `POST /api/groups/assign`). No new routes.
- `sigRowPress`: a mouse press on a row of a selection of several no longer
  selects that row alone on the way down; it does so on the button up
  without a drag (`sigPressUp` / `sigPressSettled`). Touch is unchanged.

---

## 2026-10-18 — the hover box marks the signal under the pointer (shared `ui/`; install with the next payload)

- `tooltipPlugin` (js/170) rows may carry `series` (the trace's index in
  `u.series`); `nearestSeries(u, idx, top, candidates)` picks the shown one
  whose line is nearest the pointer's height (within `TT_NEAR_PX` = 24 px),
  and that row gets `.u-tt-on`. Live's and Analyse's rows set it. On a phone
  the finger's height counts the same way. No route changes.

---

## 2026-10-18 — the P&ID reader: .A / .B tags, a page at a time (shared `app/` + `ui/`; install with the next payload)

- **`app/pnid/tags.py`**: a loop may end in a letter after a dot, dash or
  underscore (`1YVH 933.A`, `1PIT973.B`, `YVH 935-C`); each is a tag of its
  own, its norm without the dot (`1YVH933A`), so a drawing read again lists
  more tags than before. `match.py` is unchanged: `HPU_1YVH933.A`'s words
  already made the key `1YVH933A`. A kept drawing from before
  (`drawing.json` without `tags_version` 2) is found again from its
  `words.json` the first time it is loaded and written back: `GET
  /api/pnid/drawing/{id}` may answer more tags than the last time, the
  review's `ticked` grown by the new ones.
- **`PUT /api/pnid/drawing/{id}/review`** takes **`page`** (0 every page) and
  keeps it in the review; an older page that sends none keeps 0.
- **The panel**: `#pn-only` (a select: every page, or one) in the list bar;
  on one page the list, a letter code's box and count, and **Send** are that
  page's (`Send page 6…`), and the cabinet offered is `P&ID <name> p.6`.
  `#pn-view` takes Ctrl + wheel (a non-passive `wheel` listener that calls
  `preventDefault` only with Ctrl or Cmd held) to zoom about the pointer.
- **`POST /api/pnid/drawing/{id}/match`** answers each tag's **inputs and
  outputs only** (`area` "in" / "out"; `match.FIELD`) - no DB member, no
  %M, where it listed them after the I/O. A project row for a tag with none
  says *no input or output found in the PLC*.
- **Do:** nothing for the shell or the boot test.

---

## 2026-10-18 — the laptop and the updates in one card: Options › Laptop & updates (shared `ui/`; install with the next payload)

- **`#cv-phone` moved from Setup into Options' Updates card** (`#ov-update`,
  after the internet check), whose head (`#ov-update-head`) reads *Laptop &
  updates* wherever the block shows (the BEGIA app, or the phone layout) and
  *Updates* on a laptop. Every id inside is the same (`#cvp-laptop`,
  `#cvp-find`, `#cvp-check`, `#cvp-pair`, `#cvp-laptop-install`, `#cvp-watch`,
  `#cvp-app`, `#cvp-update`, `#cvp-restart`, `#cvp-quit` ...); the laptop's
  address is still `localStorage.laptop`, and `begia-found` /
  `begia-laptop` are unchanged.
- **It is rendered, and the quiet laptop search runs, when Options opens**
  (`setModule("options")` → `renderPhoneCard()`, `findLaptops(true)` once),
  no longer when Setup opens. Setup is the PLC connections only.
- *Check the laptop for an update*, its code row and *Install it* are out
  of `.ph-adv` (always in view); the block's own *Advanced settings* switch
  is gone - the one in Options' Display card covers it.
- **Shell strings:** anything that sends the user to *Setup* for the laptop
  (second screen, the laptop's build, This phone) should now say *Options ›
  Laptop & updates*.

---

## 2026-10-18 — the P&ID reader: no switch, a button on each I/O check tab (shared `ui/`, `app/`; install with the next payload)

- **`POST /api/pnid/switch` is gone**, and with it `pnid/settings.json`'s
  meaning: the reader is always on, and no `/api/pnid*` route answers 404
  for being off. `GET /api/pnid` still says `"on": true` for an older page.
- **No Options card** (`#pn-card`, `#pn-on` are gone). The entries are
  `#pn-open-inputs` (Inputs, step 1), `#pn-open-project` (the project's bar,
  before `#iop-more`), `#pn-open-check` (the Check tab, after `#ioc-csv`) -
  all *P&ID drawings…* - and `#pn-open-import` (*A P&ID drawing…*, the
  project's Import menu). None is hidden any more; all call `pnOpen()`.

---

## 2026-10-17 — the same menus on every device: Options and Analyse on the phone, the licence in Options only, the app's Setup block on a tablet (shared `ui/`; install with the next payload)

- **The phone layout hides no module**: the rule in `ui/css/120-phone.css`
  that hid `.mod[data-mod="analysis"]` and `.mod[data-mod="options"]` is
  gone; six tabs along `#phone-tabs` (checked at 375 px, none clipped).
  `#cvp-options` (the Options button inside Setup) is removed.
- **The licence is said in Options only**: Setup's LICENCE block
  (`#cvp-lic`, `#cvp-lic-state`, `-note`, `-facts`, `-scan`, `-door`,
  `-usage`, `-online`) is removed, and `LICENCE_VIEWS` (js/095) has one
  view, `#ov-licence`. Options paints it from the shell's reading as before
  (`paintDeviceLicence`, called by Options and by `renderPhoneCard`).
  **Shell strings to change:** `second_unlicensed` and the courtesy check
  said *(Setup › This phone)*; the page now says *(Options › Licence)* -
  please say the same in `strings.xml`.
- **Setup's app block (`#cv-phone`) shows wherever the BEGIA app runs**
  (`phoneCardShown()` = phone layout or `window.BegiaShell`), so a **tablet**
  in the app gets *Second screen* (`#cvp-watch`, Find, the laptop address)
  and the update from the laptop - before, it was the phone layout's alone
  and a tablet had no way to start companion mode or take the laptop's
  build. Its head is now `#cvp-dev-head` (*THIS PHONE* / *THIS TABLET*, from
  `data-device`), and the page's words say *this tablet* on a tablet
  (`appDevice()`; `laptopOffer(i, mine, dev)`). Nothing changes in the
  shell's API; `watchLaptop`, `checkLaptop`, `installFromLaptop` are called
  as before. Please check companion mode and the laptop update on the tablet
  once this payload is on it.
- The P&ID reader's Options card (`#pn-card`, js/295) has a second note
  saying where the reader opens. No route changes.

---

## 2026-10-17 — I/O check and P&ID reader: sweeps, step 2's ticks, row menus (shared `ui/`; install with the next payload)

- **Sweeps and Shift ranges** (`dragTicks` / `shiftTicks`, js/040) on
  `#ioi-l-tree`, `#ioi-l-results`, `#ioi-list`, `#ioi-r-tree`,
  `#ioi-r-results`, `#ioi-dblist`, `#ioc-pre-list` and the P&ID reader's
  `#pn-groups` - a mouse or a pen; a finger scrolls, as before.
- **One request a gesture** in the browsers (`ioiTick`, js/287): the routes
  and bodies are the same - `POST /api/iocheck/inputs`, `/inputs/remove`,
  `/areas`, `/areas/remove` - but they now carry many items at once where a
  range sent one request a box; a sweep's goes at the lift.
- **Step 2's list keeps its ticks**; new `#ioi-db-sel-all`,
  `#ioi-db-sel-none`, `#ioi-db-sel-count`; Ctrl+A / Esc / Delete on the step
  shown. The Inputs tab's and the popup's keys do nothing while the P&ID
  panel (`body.pn-open`) or a menu (`.ctx-menu`) is up; the panel's Esc stops
  there.
- **Menus** (`onCtxMenu`, js/055): a long press opens them on an Inputs row,
  a browser's row, a P&ID tag or letter code - and, in the Check table and
  the popup's list, **on the name only** (`td.ioc-name`, `.ioc-er-name`),
  never on a mark button: the field end's thumb held on OK stays an OK. The
  pre-check's list is no longer drawn again on every frame.
- **Do:** nothing for the shell or the boot test.

---

## 2026-10-17 — I/O check: a pre-check sets aside what flickers on its own (shared `app/` + `ui/`; install with the next payload)

- **`POST /api/iocheck/start`** takes `precheck: true`. The session gains
  **`precheck`**: `null`, or `{state: "watching" | "review" | "done", since,
  done, moved, discarded}`. While it is watching or under review the check
  searches nothing and **every `iocheck` frame's `edges` is empty**: nothing
  pops up, buzzes or takes the big line; rows still come, with their counts.
- **New routes:** `POST /api/iocheck/precheck/stop` (the whole check plus
  `moved`, the busiest first), `POST /api/iocheck/precheck/done {node_ids}`
  (those discarded, the rest waiting again), `POST
  /api/iocheck/precheck/back {node_ids}` (none: all back). 409 outside a
  pre-check / with none discarded.
- **Each row gains `discarded`** (bool). A discarded row is not drawn, never
  queued or announced, no longer read (`watched_rows`), counted apart:
  **`summary.discarded`**, only when there are any - the watch's
  `iocheck.summary` too - and the watch's `last` never picks one.
- **The page:** `#ioc-pre-start` under Start; `#ioc-pre` (watching: the text,
  `#ioc-pre-stop`) and `#ioc-pre-review` (the list, `#ioc-pre-all`,
  `#ioc-pre-none`, `#ioc-pre-done`) in the Check view; `#ioc-pre-back` in the
  setup panel. On a phone the list takes the width, a 20 px box a row.
- **Do:** nothing for the boot test (no key changed meaning). If the watch
  shows the I/O check's counts, `summary.discarded` is new.

---

## 2026-10-17 — The zoom window: a box drawn on a chart zooms it (shared `ui/`; install with the next payload)

`.pane-zoom` in a chart's header arms `zoomBoxArm` (js/180): a `.zoom-catch`
over the plot (`touch-action: none`) takes one pointer drag, then
`zoomToBox` sets x and every non-`d_` Y scale (kept in `yZoom`) and holds the
pane. Chart menu: *Zoom back out*. Nothing for the shell to do.

---

## 2026-10-17 — The Strings chart is a chart; the text panel is gone; Live's arrow in the rail (shared `app/` + `ui/`; install with the next payload)

- Pane -1 (`TEXT_PANE`) takes a name and an order like any pane, and
  `hidden` (new in `PaneBody`, `PUT /api/pane`): removed from Live, its
  signals still read. `chartLine()` (js/070) is the order of the charts with
  it; `stringsMenu` (js/185). The text panel (`#text-panel`) stays hidden.
- A tablet's or a phone's rail: Live's tile wraps, its arrow beside its name
  (css/158). Nothing for the shell to do.

---

## 2026-10-17 — The Signals table by finger: taps add and take out, a long press selects a run (shared `ui/`; install with the next payload)

`sigRowPress` (js/135): a tap whose mouse events say `sourceCapabilities.
firesTouchEvents` (else the last `pointerdown` was touch/pen) toggles its
row while anything is selected. `sigTableMenu(row, e)` keeps the selection
under a finger and starts with `sigSelectItems` (the run from the anchor,
all shown, clear). `#sig-selinfo` carries a Clear button. If the WebView's
compat mouse events lack `sourceCapabilities`, the pointerdown fallback
covers it. Nothing for the shell to do.

---

## 2026-10-17 — A folded chart: one row of readings, scrolled sideways (shared `ui/`; install with the next payload)

`:root .pane.folded .pane-head .ph-sigs` is one flex row (over `.ph-2rows`
and the tablet/phone wrap), `.ph-row2` hidden; `fitReadouts` leaves a folded
pane alone; `readoutWheel` turns the wheel sideways. Nothing for the shell
to do.

---

## 2026-10-16 — Analyse: Shift+click ranges, and a Panes view of the signal list (shared `ui/`; install with the next payload)

`anSetMany(keys, on)` (js/210) and `palRange` / `palPaneGroups` (js/220);
`palMode` takes "panes" (localStorage `an_pal_mode`). Nothing for the shell
to do.

---

## 2026-10-16 — Live's list: Shift ranges and sweeps over the show/hide ticks (shared `ui/`; install with the next payload)

`input.sig-show` carries `data-id` (the node id); `shiftTicks` and `dragTicks`
are bound once on `#signal-list` (js/070). A sweep never starts the row's
HTML5 drag. Nothing for the shell to do.

---

## 2026-10-16 — Digital signals drawn as states: bands, one TRUE/FALSE column, TRUE/FALSE beside each lane (shared `ui/`; install with the next payload)

Front end only (`ui/js/100-theme.js`, `180-panes.js`, `070-signals.js`,
`220-analysis-chart.js`); no route or payload changed. In a Live chart with
analog traces each shown digital signal draws on its own scale `d_<i>`,
ranged by `digitalBand(j, m)` (a band low in the plot, the first on top),
looking `digitalLook` (stepped, filled down to FALSE where TRUE). One
`digitalAxis` column (`digital: true`, first among the Y axes) carries every
band's FALSE and TRUE, drawn by `digitalAxisPlugin`, boxed in each signal's
colour. `monPlan` gives all of a chart's bools that one slot, keyed by the
first, wanting the left; the axis budget gives it first place, so on
`data-layout="phone"` (two columns) a mixed chart shows the TRUE/FALSE column
and its first analog axis. Y gestures leave the `d_*` scales alone,
`monDoLink` refuses a bool either way, and a bool's readout has no L/R. Lane
strips: `lanePlugin` also draws `laneLevels` (TRUE and FALSE in the gutter,
inside each lane - Review's lanes too), and a Live lane strip takes
`padding: lanePadding(true)` as the Strings strip does, so a lane is about
22px at 100% text again. Analyse ranges a bool's group by `digitalBand`
among its bool groups and labels it with `digitalSplits`/`digitalValues`.
`readingText` and `fmtSigVal` are unchanged. Nothing for the shell to do.

---

## 2026-10-16 — Live's left panel: a chart tile folds and moves, and "+ New chart" is over the list too (shared `ui/`; install with the next payload)

The owner, from a screenshot of the Live left panel. In `ui/js/070-signals.js`
a tile's header has a fold switch (`.pt-fold`, `aria-expanded`); folded
(`.pane-tile.folded`) its rows are not built at all and the header shows
`.pt-count`. Kept per browser in `localStorage["tiles_folded"]` (pane numbers
as strings, `"text"` for the Text tile), apart from the chart's own fold
(`panes_folded`). A tile is dragged by `.pt-grip` onto another tile's top or
bottom half - a drag of its own (`dragTile`), so signal rows still drag as
before. The grip is hidden where `data-device` is not `desktop`: under a
finger the header's `.pt-more` (or a long press on it, off the name field)
opens `tileMenu` (fold, Move up, Move down, rename, remove, fold all, the
chart's own menu, and *Fill under the traces* On/Off - the ◪'s switch);
`paneMenu` has Move up and Move down too. On `data-layout="phone"` the
tile's `.pt-shade` is hidden (the menu has it) and a folded tile's count is
the number alone, so the name field keeps about 100px. `reorderPane` now orders every pane in `paneOrder()`,
empty ones included, and PUTs `/api/pane` only for the panes whose order
changed - no route changed. `#btn-add-pane-top` over `#signal-list` does
what `#btn-add-pane` does; Fold all / Unfold all are `#btn-tiles-fold` /
`#btn-tiles-unfold` in `#sig-menu`. Nothing for the shell to do.

---

## 2026-10-16 — Signals table: a Block column, %I addresses, Change block, copy and paste with duplicates held as drafts (shared `app/` + `ui/`; install with the next payload)

- **New route** `POST /api/signals/change-block {old, new, node_ids: [...],
  copies: [{key, signal}], anyway}` -> `{changed: [{old, node_id}], added:
  [{key, node_id}], skipped: [{node_id, key?, why}], signals: [...]}`. The
  first `old` in each address becomes `new` (over OPC UA inside the quoted
  identifier; a dotted `old` also matches across the quotes). `node_ids` are
  signals in the list, re-pointed in place keeping their settings (as
  `/api/signals/repoint`, which now shares the code); `copies` are added
  under the new address with the settings they carry (`old` empty: added as
  they are). Each new address is probed; what the PLC has not got, what is
  already in the list and two landing on one address are skipped with a
  reason, the rest go through. 409 while a trial records or the PLC is not
  connected, and the source guards of the other adds. More than 100 copies:
  the same 422 `{anyway: true, ...}` question as `/api/signals/bulk`.
- **The signal payload** carries `abs_address` (%I12.3) live from the S7
  driver (`absolute_for`) where it can say, the stored one otherwise; the
  adds and the re-point now store it from the probe (`"abs"`).
- **The page:** a `block` column in `#sig-table` (`data-col="block"`, hidden
  under `data-layout="phone"` like the section); the Name cell shows the name
  without its block (display only: the stored name is unchanged). New
  `ui/js/135-sigedit.js` (index.html loads it after `130-tree.js`): the row
  menu is `sigTableMenu` (Change block..., Copy, Paste, Duplicate, Remove,
  then the signal's own), Ctrl+C / Ctrl+V on the table (`copy` / `paste`
  events, never in a field), pasted duplicates held per connection in
  localStorage `sig_drafts:<connection>` and drawn as `tr.sig-draft` rows
  under `tr.sig-drafts-head`; rows are focusable (Up/Down, Space,
  Shift+Up/Down), Escape clears the selection, a press on the # or Type cell
  sweeps a selection. `ask()` takes `focus: <field key>`.
- Nothing for the shell to do.

---

## 2026-10-16 — Right-click / long-press menus in more places (shared `ui/`; install with the next payload)

`onCtxMenu` (js/055, a long press under a finger) on: Add signals' rows
(`pickRowMenu`, bound in js/055), Setup's saved connections (`connMenu`,
js/140), Compare DBs rows (`dbcRowMenu`, js/265), View a DB rows (js/252),
the Strings readouts in Live (js/185). The menu now listens to its keys as
it opens. Nothing for the shell to do.

---

## 2026-10-16 — Selecting: drag over ticks, the Trials list's keys, the menu by keyboard (shared `ui/`; install with the next payload)

`dragTicks(box)` (js/040) sweeps ticks with a mouse or a pen - never a
finger, which scrolls; the picker and `ask({checks})` lists use it. Trials:
`trialSweep` (mouse only - a finger keeps its long press to select) and
`trialKeys`; rows have `tabIndex = 0`. The context menu (js/055) takes the
arrows, focuses its first item, and opens from the Menu key / Shift+F10 on a
focused element registered with `onCtxMenu`. Ticked rows: CSS `:has()`
(the WebView must be Chromium 105 or later). Nothing for the shell to do.

---

## 2026-10-16 — Many signals: an add of more than 100 asks first; a chart and the page draw a bounded number (shared `app/` + `ui/`; install with the next payload)

The owner added a block of 3,319 members to Live by mistake; the page froze,
and again at every start. `POST /api/signals/bulk` with more than 100 new
signals answers 422 `{detail, anyway: true, count, total}` before anything
is probed; the page asks (`askConfirm`) and sends the same add with
`anyway: true`. A chart draws its first `chartMaxTraces()` traces (16 under
`data-layout="phone"`, 32 elsewhere) with *+N not drawn* in its header,
and the page its first `chartMaxPanes()` charts (12 / 40). The axis plan is
linear in its pane (`monPlan`). Nothing for the shell to do.

---

## 2026-10-15 — The P&ID reader (new `app/pnid/`, `app/routes/pnid.py`, `ui/js/295-pnid.js`, `ui/css/160-pnid.css`; install with the next payload)

- **A new module, laptop work first.** It reads a P&ID (PDF or picture) into
  its instrument tags, finds them among the PLC's names and sends them to the
  I/O check project and the Inputs list. Spec: `docs/PNID.md`.
- **What it needs to read:** pypdfium2 for a PDF and Windows' own text
  recognition (through PowerShell) for a picture - both new in
  `requirements.txt` with Pillow. Neither is imported when the module loads,
  so a phone without them still starts: `GET /api/pnid` then says
  `pdf: false, pictures: false`, and reading a PDF fails with *this BEGIA
  cannot read PDFs - pypdfium2 is not installed*. Viewing a drawing read on
  the laptop needs pypdfium2 too (its pages are drawn by it).
- **Routes:** `GET /api/pnid`, `POST /api/pnid/switch {on}`,
  `POST /api/pnid/read {file_b64, filename}` -> `{job}`,
  `GET /api/pnid/job/{job}`, `GET /api/pnid/drawing/{id}` (+ `/page/{n}?w=`),
  `PUT .../review`, `DELETE /api/pnid/drawing/{id}`, `POST .../match`
  (409 not connected), `POST .../use`. Off (the switch), all but the status
  and the switch answer 404.
- **What it writes elsewhere:** the Inputs through the same path as the
  Inputs tab (`iocheck_inputs_add`: the usual `begia-iocheck-inputs` and
  socket frames), and the open I/O project through its own records (*add*,
  *labels*, *note* - a new cabinet *P&ID <drawing>*). Nothing new for a
  member's share.
- **The page:** the module adds its own buttons (beside *Import a tag list...*
  and in the project's Import menu), its panel and an Options card with the
  switch. On a phone the panel is the whole screen with *Drawing* / *Tags*
  tabs. `index.html` and `boot.html` link `css/160-pnid.css`; `index.html`
  loads `js/295-pnid.js` last.
- **Do:** nothing for the boot test. If the phone should not offer reading,
  switch it off there (Options; kept per install in `pnid/settings.json`), or
  leave it - without pypdfium2 it says why when used.
---

## 2026-10-15 — I/O check Inputs: two steps, each a browser beside its list (shared `ui/`, `app/routes/ioinputs.py`, `app/iocheck/rules.py`; install with the next payload)

- **The layout:** `#ioi-sides` is no longer phone-only: its two buttons are
  the steps' tabs on every layout (`role="tab"`, `aria-selected`, *1 · What
  to check · N* / *2 · Where to look · M*), first in the tab's bar. One step
  at a time everywhere (`#ioinputs-view[data-side]`, remembered as before in
  localStorage `ioi-side`). Each `.ioi-side` is a grid of `.ioi-browser` (the
  head, the bar, the tree) and the list (`details.ioi-chosen`), side by side;
  on `data-layout="phone"` a column, as before. Beside the browser the list
  is always open.
- **Moved:** `#ioi-r-count` and `#ioi-r-every` are in step 2's list now (with
  a new bar, `#ioi-r-pace`), no longer in its head.
- **New:** `#ioi-suggest` and `GET /api/iocheck/areas/suggest` -> `{dbs:
  [{node_id, name, path, tag}], more, tags}` (409 not connected) - the DBs
  named after the left's tags; the page ticks them through `POST
  /api/iocheck/areas` as any tick.
- **Do:** on the tablet and the phone, check the tabs read well in the bar
  and the right's list scrolls. The boot test is unaffected (no route or key
  changed).

---

## 2026-10-15 — I/O check Inputs: what is ticked scrolls on the right too (shared `ui/css/150-iocheck.css`; install with the next payload)

- **A CSS fix, nothing else.** A `<details>`' content sits in a box of its
  own (`::details-content`); only the left's long-list mode gave it the height
  to hand on, so the right's list of what is ticked (`#ioi-dblist`) - and the
  left's while browsing - grew past the panel instead of scrolling. Now
  `.ioi-chosen[open]` clips and its `::details-content` is a flex column with
  `min-height: 0`, on both sides.
- **Do:** on a phone the lists are full height (`max-height: none`), so the
  change shows mostly on a laptop or tablet; check that the right side's list
  scrolls on the tablet after the payload.

---

## 2026-10-14, late night — I/O check: hide inputs by name while checking (shared `app/` + `ui/`; install with the next payload)

- **New `POST /api/iocheck/hide`** `{words: ["QB", ...]}`, for a running check
  or a stopped one. The words are trimmed and kept once each whatever their
  case, up to 20 of 40 characters. No words clears the filter. Without a
  check it answers 409 *no I/O check to filter*. It answers with the whole
  check and sends the same full `iocheck` frame to every page.
- **The session gains `hide`** (the words) and **each row gains `hidden`**
  (bool): true when the row's name or address holds one of the words, in any
  case. A file from before resumes with `[]` and `false`.
- **`summary`** counts only the rows not hidden (`total`, `waiting`,
  `changed`, ...) and adds **`hidden`**, only when there are any. That
  includes the watch's `iocheck.summary`: a new key, and the others keep
  their meaning for what is shown.
- **An `iocheck` frame's `edges` never name a hidden row**, so a hidden input
  never opens the popup, buzzes or takes the big line. Its row still comes
  in `rows`, flagged `hidden`.
- **`GET /api/watch`**: the `iocheck` block's `last` never picks a hidden row.
  No key changed.
- **The page:** a "Hide while checking" box (`#ioc-hide`, with
  `#ioc-hide-show` "N hidden · show them") on the Check tab's setup panel.
  Hidden rows are not drawn and never queued. On the phone the box is in the
  setup panel, above the simulated cabinet.
- **Do:** nothing for the boot test. If the watch shows `summary.total`, it is
  now the count of rows shown.

---

## 2026-10-14, late night — Compare DBs and View a DB: the whole member name on a phone (shared `ui/`; install with the next payload)

The owner: "the db comparison in android phones makes it impossible to see
full name of the members". Compare DBs (`ui/js/265-dbcompare.js`,
`ui/css/157-dbcompare.css`) is a row per member under `data-layout="phone"`:
the whole name across the screen (`td.dbc-rel`, wrapped), then A's value and
B's in two columns under the A / B titles, *missing* for a side without it;
the types and the second name go. Under `data-device="tablet"` the two
tables stay and a long name wraps; View a DB's names wrap on both
(`ui/css/158-dbview.css`). Nothing for the shell to do.

---

## 2026-10-14, night — I/O check: a DB search too slow for the link asks, no longer refuses; the simulator's `hold` (shared `app/` + `ui/`; install with the next payload, with the entry below)

- The owner prefers nudges to hard stops. Past this link's pace (S7: too
  many members, a PLC too slow for any search, no time beside the rows;
  OPC UA: a slow sampling), the start row's option is offered in amber
  (*... or start anyway*), and `POST /api/iocheck/start` answers 422 with
  `{detail, anyway: true, members, every_ms, budget_ms, hold_ms}`. The page
  asks (*Start anyway* / *Cancel*, `askConfirm`) and sends Start again with
  `anyway: true`. Past this host's ceiling (5,000 on the phone) or the OPC
  UA server's items it is still a plain 422. `api()` (js/020) now keeps
  `status` and `body` on the error it throws.
- **For the boot test (`tools/boot_test.py`):** the new simulator's step
  registers (`DB_Sequence.SEQ_MAIN.SubStep` every 0.7 s) sometimes land in
  a press's half second, and the check then names them before `in_07`. Two
  runs in four failed that way here. Set `sim.hold = True` on the
  `PlantSim` before starting it: both sequences stay at rest, and the rest
  of the plant runs on. `tests/py/test_iocheck_sim.py` does this.
Nothing else for the shell to do.

---

## 2026-10-14, evening — I/O check: the DB search's limit follows the link (shared `app/` + `ui/`; install with the next payload)

The owner, at a plant over S7comm-plus: the search refused past 5000
members - "can we lift this limit?". The fixed 5000 is gone. BEGIA times
its own S7 reads and allows as many DB members as it can read again within
the 500 ms a member has to follow its input (OPC UA: the server's own item
limits); on a slow link that is fewer than 5000, on a fast one more. The
phone's own ceiling stays 5,000 (`licence.device_kind() == "phone"`), the
laptop's is 10,000: a tick on the right past it is refused with
*holds more than 5,000 members* on the phone.

- **How the members are read.** Over S7 they are no longer in the signals'
  sweep: a request of 32 between two sweeps, round robin, so the check's
  rows and any recorded signal wait for one member request at most; over
  OPC UA they get subscriptions of their own, made after the signals'.
  `State.bulk()` is new beside `polled()`; both drivers take
  `get_bulk=`. With no check running nothing changes.
- **`GET /api/iocheck/scope`** gains `list_cap`, `pace` (`proto`,
  `measured`, `host` pc | phone, `host_members`, S7 `request_ms`) and
  `limits`: per pick of the start row (`""` everything on the left, else a
  cabinet) the link's figures and, for `area` / `every`, `{every_ms,
  verdict, hold_ms, requests}`; `area` gains `total`, both gain `requests`.
  `cap` is now this machine's listing ceiling (10,000; 5,000 on the phone).
- **Start** refuses with the reason and the figures (*every DB and %M hold
  5,000 members in 157 reads, each member read about every 9.4 s on this
  PLC - too slow for the search to follow (it has time for 4 reads, about
  128 members): ...*), and times an S7 link not timed yet with up to three
  reads first - never while a trial records or a trigger is armed. A 409
  if the link drops while it is timed.
- **The check's file** (`session.search`) gains `proto`, `every_ms`,
  `every_now`, `budget_ms`, `limit`, `hold_ms`, `measured`, `slow` (spans
  `[start, end | null, unread | late]`), `refused`, `unread`, `late`; a row
  gains `read_ms`, a member `within[]`. A file from before resumes. A new
  mapping state **`too slow`** (with `slow_to`): an input moved while the DB
  was not read in time - the popup says *DB read too slowly* and suggests
  *Do it again*; *nothing found* says *among the rest* when the PLC refused
  members; a lag off a DB read slowly reads *within 85 ms*.
- **The words**: the start row's options, the Inputs tab's counts and the
  running panel say *N members, each read about every X* (`iocEvery`,
  `iocSearchClause`), in amber when too slow. On the phone the panel's
  "Search the DB" value can end in an ellipsis; its title holds the rest.
- **Recording beside a search** (review fixes). Over OPC UA a DB member
  ticked as a signal while a check searches is written by the signal's
  subscription alone - the members' own item, kept for it, also wrote it,
  unscaled, between the signal's samples. A Stop and a Start the driver
  did not see between make the members' items again, so each sends the
  value it holds (the check's seed). Over S7 a member request whose every
  item was refused is no sign of life: a session that refuses everything
  is reconnected within a second, not after every member wore out its
  five refusals.
- **The search's words over time** (review fixes). A press is *too short*
  by how often the DB was read when it was made - a row gains `short[]`
  beside a bool's edges - so a stall a minute later no longer turns an
  input's *nothing found* into *too short* and back. While the DB is read
  too slowly the panel says how slowly (`session.search.late_ms`), never
  the last round that was in time beside *too slow*; over OPC UA *the
  server sends the DB's changes up to X late now*. Over OPC UA how late the
  changes come is judged over the last ten seconds: one slow moment, or a
  clock set right, no longer keeps the search *too slow* for the rest of
  the check. An output that moved just after a slow span is *too slow*
  too: its command may have moved inside it.

Nothing for the shell to do.

---

## 2026-10-14, evening — I/O check Inputs: selecting on the left (shared `ui/`; install with the next payload)

The owner: "better selection methods, with shift here to make deleting
easier, ctrl+a etc". On a keyboard (a laptop; a tablet with one): Shift+click
ticks a range on the left list - over the byte and cabinet ticks too, a range
keeping to the clicked box's kind (rows, bytes or cabinets; `data-level` on a
group's tick); Ctrl+A ticks every row shown, Esc unticks them, Delete takes
the ticked off after an in-page "Remove" question. Never in a text field.
On a phone nothing changes (no Shift, no keys). Nothing for the shell to do.

---

## 2026-10-14, evening — I/O check popup: a second review of the queue (shared `ui/`; install with the next payload, with the three entries below)

All in `ui/js/284-iocheck-popup.js` and `ui/css/155-iocheck-popup.css`.
**On the phone**, *Answered: OK · A17* (an input answered elsewhere while
the popup shows it) was hidden by the phone's rule that hides the popup's
small notes: only **Next waiting** said anything. It now shows over the note
and the marks. Its Enter button's word follows the queue (*Done* turned
*Next waiting* when one came in behind a note being typed), and a note given
with the other answer is said too. A new check closes the popup left on the
last one's list or *Nothing waiting* (it covered the panel before the first
press); its *N waiting* still opens it. A button still focused by its click
outside the popup (the simulated cabinet's) lets the focus go when an input
moves, so Enter marks the one shown instead of pressing that button again.
In the list, a row whose input moves again or is found keeps its own
**Not OK** / **OK** (its words are redrawn around them): before, the whole
row was rebuilt and a tap landing as it changed was lost.
No API or payload change; nothing for the shell to do.

---

## 2026-10-14, later afternoon — I/O check popup: answered elsewhere, and the way back to the queue (shared `ui/`; install with the next payload, with the two entries below)

- An input answered on another device (or from the table) while this popup
  shows it: the popup says *Answered: OK · A17*, **Next waiting** / **Done**
  takes Enter (`data-act="onward"`), and the marks stay without Enter - a
  team member's answer is never overwritten by a key pressed out of habit.
- With the popup closed and inputs waiting, a **N waiting** button
  (`#ioc-queue`) beside the check's count opens the first one waiting.
Nothing for the shell to do.

---

## 2026-10-14, afternoon — I/O check popup: review fixes to the queue (shared `ui/`; install with the next payload, with the midday entry)

Found by a review of the queue below, all in `ui/js/284-iocheck-popup.js`.
**The phone over Wi-Fi was the likely victim of the first:** when a mark's
answer reached the page before its frame on the socket (or the socket was
away), the input just marked came straight back - after the last one, in
place of *Nothing waiting* - and Enter would answer it a second time, the
suggested note over the one typed. The popup now takes the row the server
answers with at once (a frame already in, with a newer row, is kept). Also:
← → and Enter no longer step or mark the popup while another module is up
(the popup is out of sight with its tab); *OK all found* sends a note typed
for one of them; the list moves no rows when one in the middle is answered,
and a row rebuilt under the keyboard keeps its focus. No API or payload
change; nothing for the shell to do. With hundreds waiting, the queue under
the popup's header takes two lines at 360 px - it wraps, nothing overflows.

---

## 2026-10-14, midday — I/O check: the popup queues what comes in, Back / Next and a list (shared `ui/`; install with the next payload)

The owner, at a plant: "i want to stack incoming changes, browse with
next/back buttons and a list view". The Check tab's detection popup
(`ui/js/284-iocheck-popup.js`, `282`, `286`, `ui/css/155-iocheck-popup.css`)
no longer jumps to a new input while one is shown: the new one waits in a
queue (the inputs not yet marked, in the order they first moved), and a
note half typed, the focus and the caret stay where they were. Under the
header: **‹ Back**, **3 of 21**, **Next ›**, **N new** (a dot on the side
they are) and **List**; after any mark it moves on to the next one waiting,
and at the end it says **Nothing waiting** until the next input moves.
**List** shows every one waiting, each row with its state, address, edges,
time, and **Not OK** / **OK** - the old "Earlier · not marked yet" stack under
the popup is gone into it, *OK all found* too. On the phone the queue sits
in the card under the header, Back / Next / List as 44 px icons on one line
at 360 px; the list's answers are 44 px under each row; *Nothing waiting* is
a card over the table, as small mode is. The keyboard's ← → step on a
laptop. No API or payload change; nothing for the shell to do.

---

## 2026-10-14, morning — Live: a chart's analog traces can be shaded (shared `ui/` + `app/`; install with the next payload)

The owner: "the colored area below the graph", as digital lanes have it,
for analog charts too. Each chart's tile in Live's left panel (the drawer on
a phone) gets a **◪** switch between its name and its number; on, the area
under each analog trace of that chart is filled in the trace's colour, down
to the bottom of its own scale. Hidden on a chart of digital lanes only.
Stored with the chart's other settings: `PUT /api/pane` takes `shade: true`
(off is sent as null and not kept), and the `panes` frame carries it; a page
that receives a change of shade rebuilds its charts. On touch devices the
switch is as large as the ✕ (36 px). Also: the off-scale "auto" tag and the
Y min/max boxes now save the chart's whole state - they used to send the
range alone, which wiped the chart's name, height and order. Nothing for the
shell to do.

---

## 2026-10-14, night — Setup: room for the device search; the Quit button's colour (shared `ui/`; install with the next payload)

- Setup > This phone's **Quit BEGIA** button had its red outline from
  `var(--bad)`, which no sheet declares - it fell back to the text colour.
  It is `var(--rec)` now (BEGIA's red). Nothing to do.
- Setup gets an empty, hidden `<section id="nsc-card">` under the
  connections list and `setModule("connect")` fires `begia-connect-open` -
  the host for the device search's card when it is integrated
  (docs/PROFINET-SEARCH-HANDOFF.md). Nothing shows yet; on the phone's own
  BEGIA it stays hidden (the search runs on a laptop only).

---

## 2026-10-14, later — a grace period per licence: merge `licence/grace-per-licence` (the shell's verifier; shared `app/` too)

The Licence Manager can now give a licence its own grace period
(`grace_days`, 0 to 365, signed in the record; written only when it is not
14). BEGIA's verifier (`app/access/licence.py`, in the payload) and the
reference honour it. **The shell's own verifier needs it too**, or the shell
and the payload disagree after the end date: it is done for you on the
branch **`licence/grace-per-licence`** (e3f00a0, from
`shell3/quit-and-chooser`): `runtime/begia_shell/licence.py` gets
`GRACE_MAX`, `grace_of()`, check 2a and check 10 with the licence's own
number; `tests/vectors` are the new run (key `c8d8fc5c4297cdd2`) and
`tests/test_shell_licence.py` pins that key. 42 tests pass there. Merge it
where `shell3/quit-and-chooser` goes; nothing else to do.

`/api/licence` now carries `grace_days` (the licence's, else 14), and the
licence card's "keeps running N more" uses it.

---

## 2026-10-14 — Google sign-in inside BEGIA: the page's half is in (shared `ui/`; the shell's half is yours)

The licence door's **Request online...** now signs in without leaving BEGIA
and sends the request from the door itself (`ui/js/097-signin.js`; plan:
docs/IN-APP-SIGNIN.md). On a PC: a small Google window over BEGIA. In the
BEGIA app it uses Google built into the shell **when the shell has
`BegiaShell.googleIdToken`**; without it (every shell today) the request page
opens in the phone's browser exactly as before - nothing breaks.

**What the shell does, when you build it** (shell 3.x, Credential Manager,
`com.google.android.libraries.identity.googleid`):

- `BegiaShell.googleIdToken(nonce: String)` - returns at once; shows the
  account picker with `GetGoogleIdOption.Builder()
  .setServerClientId("118369397450-ohlnklbd4j5ls2pjr7l0c1e4l5q7qo7f.apps.googleusercontent.com")
  .setFilterByAuthorizedAccounts(false).setNonce(nonce)` (the **Web** client
  ID; `nonce` is already the SHA-256 hex the page wants in the token - set it
  as it is, and skip `setNonce` for an empty string).
- Then, on the UI thread: `window.begiaGoogleIdToken({token: "<idToken>"})`,
  or `window.begiaGoogleIdToken({error: "cancelled"})` when the person backs
  out, `{error: "<message>"}` for anything else. An object or its JSON string
  both work. The page exchanges the token with MG Victus's backend itself;
  the shell keeps nothing.
- Prerequisite (the owner, once): an **Android** OAuth client in the same
  Google Cloud project for `com.mgvictus.begia` and the release keystore's
  SHA-1 (read with `keytool -list`; never print the keystore's passwords).
- The licence card offers Request online on a shell with `googleIdToken`
  even without `openUrl`.

---

## 2026-10-13, night — a new built-in simulator: a small generic plant (shared `app/`; install with the next payload)

`app/sim/plant.py` (`PlantSim`) replaces `app/sim/slagdoor.py`, which is
gone; `app/simulator.py` still forwards, now to the new module. Same
endpoint, port, ns=3 and S7-form node ids; the root folder is
**`SIM_PLANT`** (was `SIM_EAF`) and the namespace URI `urn:begia:sim:plant`.
The I/O check's cabinet (`DB_Cabinet` inputs, `FB_Cabinet`, `DO_01..04`) is
unchanged, faults and all - the boot test needs nothing.

New tags, plain English: `DB_Thermal`, `DB_Tank`, `DB_Pump`, `DB_Axis_1/2`,
`DB_Injection`, `DB_Header`, the PID blocks `HYD_AXIS_1_PID`,
`HYD_AXIS_2_PID`, `INJ_FLOW_PID`, `PRESS_PID`, and `DB_Sequence` with
`SEQ_MAIN` / `SEQ_AXIS` structs (Step, SubStep, Step_Text, ...).

**What the phone sees:** joining the simulator with no list of its own now
brings a starting set of 17 signals (the toast says "a starting set of 17
signals"); a saved simulator list naming the old blocks (`DB_SlagDoor`,
`1YSD901_PID`, `1YSD902_PID` - the tablet's 46, for one) has those removed
on the join ("N signals of the old simulator removed"). New config field
`sim.seeded` (bool). Nothing for the shell to do.

---

## 2026-10-13, evening — I/O project: the hardware (ET200 stations), view only (shared `ui/` + `app/`; install with the next payload)

Import > **Hardware (TIA CAx)...** reads TIA's CAx export (`.aml`, Tools >
Export CAx data) with `app/iocheck/hardware.py` (standard library XML): the
stations, their modules, slots and I/O addresses. Each project signal then
carries `hw` = {station, module, slot, order, channel}; the map groups **by
station** (module headings select a whole card), Details has Station /
Module / Ch, a check can cover a station, the report has the four columns.
A `hardware` record shares it with every member. The file input needs
shell 3's file chooser, as the other imports. Nothing for the shell to do.

---

## 2026-10-13, later — I/O project: checks inside it, and Delete (shared `ui/` + `app/`; install with the next payload)

The project holds all the I/O; a **check** is a piece of the work - a cabinet,
a map selection, or what is not checked yet - with its progress, Map (only
its signals), **Check tab** (its signals on the I/O check's left as a cabinet
named after it; `POST /api/ioproject/checks/{id}/run`), Done / Again.
**Delete...** offers the PDF report, asks the password (an in-page field), and
lets the maker delete for every member (a `project_deleted` record at the
next share; the others see a banner and Remove it here). New record kinds
`check`, `check_state`, `project_deleted` - an older build ignores them.
Nothing for the shell to do; the report offer is a download link.

---

## 2026-10-13 — the I/O check's left list, grouped and filtered (shared `ui/`; install with the next payload)

The owner imported 614 inputs and the Inputs tab became unusable. Now, once
the left has rows: the PLC browser folds behind a **Browse the PLC** button,
the list takes the panel, grouped by cabinet then by byte (bits) or runs of
words (analog), each group folding with a tick for all of it; a filter
(text, kind, hide spares), Select shown / None, the ticks kept through every
repaint. On a phone the list opens by itself when a list appears. Uses
`::details-content` (Chrome 131+) so the list scrolls inside the panel; an
older WebView only loses that height limit. Nothing for the shell to do.

---

## 2026-10-11, evening — the I/O check project: a new tab and peer sharing (shared `ui/` + `app/`; install with the next payload)

The owner wants one I/O check project per test that the whole team marks
(design: `docs/IOCHECK-PROJECT-DESIGN.md`). New: `app/iocheck/project.py`,
`app/iocheck/sharing.py`, `app/routes/ioproject.py` (`/api/ioproject*`),
`ui/js/289-ioproject.js`, `ui/css/159-ioproject.css`, a third I/O check tab
**Project** (`data-mod="ioproject"`, with a phone tab icon). Projects are
kept in `ioprojects/` beside `trials/`.

What the phone needs to check, nothing to build yet:
- **Sharing goes out as a UDP broadcast** ("BEGIA?" to 255.255.255.255:4858,
  from Python, `sharing.find_begias`) and then HTTPS POSTs to the members'
  `/api/ioproject/share`. Check that a broadcast leaves the phone (no
  multicast lock should be needed to *send*; the answers come back unicast).
  The phone's own `/api/ioproject/share` is open to the network (it proves
  itself with the project's password) - reachable only if the phone's BEGIA
  listens on its WiFi address; if it does not, the phone still shares by
  asking the PC (the asker gets and gives in one exchange).
- **Import a tag list** uses a file input: needs shell 3's file chooser, as
  the I/O check import does.
- Tiles: a tap selects one; with something selected a tap adds or removes;
  a long press selects the run from the last one picked (e428605).
- Seen on the A17 (v0.9-302): joined a project made on the PC, shared both
  ways through `adb reverse` (the phone's BEGIA listens on 127.0.0.1 only,
  so a phone always *asks*; that is enough). The phone marks as its
  licence's name ("A17"). On a phone the tools sit behind **More...**.
- Later the same evening: earlier checks, hand-kept checklists, a CSV
  report (`<a download>` - check the shell saves it), byte groups, and
  **Share via the PLC** (`app/iocheck/plcbox.py`: HTTPS to an S7-1500's web
  server - outbound only, nothing for the shell to do).

---

## 2026-10-11, later — "BEGIA?" says what answers (shared `ui/` + the answer; install with the next payload)

The owner: "find laptop finds only the phone. Make sure running BEGIA
instances on the network are recognized correctly (android/PC)". The UDP
4858 answer (`app/routes/hosting.py` `_discovery_answer`) gains
`"device": "pc" | "phone"` (`licence.device_kind()`) and, on a phone, the
licence's device name as `name`. `laptopsOnly()` (js/160-phone-card.js):
PCs first, an answer without `device` (an older build) after them, phones
never; `noLaptopSaid()` names the phones that did answer. Discovery.kt
passes the answer's fields through unchanged - nothing to do in the shell.

---

## 2026-10-11, after the end — the page side of shell 3 (shared `ui/`; install with shell 3)

From the Android session's shell 3 (branch shell3/quit-and-chooser,
cd33558): `info().fileChooser` / `info().quit`, `BegiaShell.quit()`.
- `shellHas(key)` (js/090-doors.js) reads info(); `#cvp-quit` (Setup >
  This phone, above LICENCE) shows with `quit` and calls `quitBegia()`,
  which asks first (a running recording named) and then `BegiaShell.quit()`.
- `#ioi-import` shows in the app when `fileChooser`; the Signals CSV import
  needed nothing - it simply works now.

---

## 2026-10-11, the end — the I/O check imports a tag table (shared `ui/` + a route; nothing to do but install)

`#ioi-import` + `#ioi-import-file` on the Inputs page; `ioiImport` (js/288)
posts the file as base64 to `POST /api/iocheck/import` (`dry` first, then
the cabinet from a prompt) and hands the answer to the
`begia-iocheck-inputs` event. Server: `app/iocheck/taglist.py` (TIA's
.xlsx via the standard library - its first sheet part is `sheet.xml` - or
a CSV), tags found as `<I|Q>Area.<name>` over S7 or by the last step of
their path over OPC UA, then the same add as a tick. **Not on the phones
yet:** the shell has no WebChromeClient, so a page's `<input type="file">`
opens no picker and `window.prompt` / `confirm` show nothing - the button
is hidden where `window.BegiaShell` exists. **Wanted for the next shell:** a
WebChromeClient with `onShowFileChooser` (the system picker, the uri
handed back) and `onJsPrompt` / `onJsConfirm` / `onJsAlert` (native
dialogs); then the tag list import and the Signals CSV import work on a
phone, and the page shows the button again (feature: `info().fileChooser`).

---

## 2026-10-11, very last — Shift-click ticks a run (shared `ui/`; nothing to do but install)

`shiftTicks(box)` (js/040-picker.js): Shift + click ticks every box between
the last clicked and this one, by node (`data-node-id` / `data-id`), after
the clicked box's own tick, one change each, found afresh (the I/O check
redraws on every tick); listening in the capture phase, as the tree's boxes
stop their clicks. On `#tree`, `#search-results`, the I/O check's
`#ioi-l-tree`, `#ioi-l-results`, `#ioi-list`, `#ioi-r-tree`,
`#ioi-r-results`. A touch screen has no Shift; nothing changes there.

---

## 2026-10-11, last — no text cursor outside fields (shared `ui/`; nothing to do but install)

`css/010-base.css`: `body { caret-color: transparent }`, back to `auto` in
input/textarea/select/[contenteditable]; buttons, tabs and switches are
`user-select: none`. The owner saw a blinking bar on clicking beside a
button on the PC (caret browsing).

---

## 2026-10-11, evening — icons, the folding rail, the rocker, DB names (shared `ui/`; nothing to do but install)

The owner: symbols beside the names (rail, top bar, "android too"), a rail
that folds to symbols, a prettier Analyzer / I/O check switch with icons,
no Live leftovers in the I/O check, and DB names instead of codes.
- The `--tab-icon` rules in 120-phone.css / 130-tablet.css are now plain
  `.mod[data-mod="..."]` (every device); the desktop draws them in
  020-nav.css; `.mod-sub` has `--sub-icon`. Each `.mod`'s name is in a
  `span.mod-label` (tests pin it).
- `#rail-fold` (one handle, a child of `#rail`, absolutely on its right edge
  halfway down; desktop/tablet rail only) sets `data-rail="slim"` on
  <html> (localStorage `rail_slim`, applied in 100-theme.js).
- `#suite` is a grid with a sliding `::before` pill (across; down in the
  rail); `.suite-btn::before` has `--suite-icon`.
- `#live-subs` is hidden in the I/O check suite.
- The block fields keep the node in `data-node` and show `dbcNice(node)`.
- (caead56) The page open in Live's menu (`.mod-sub.active`) has the accent fill
  and an inset bar on every device; the PC rail is 152px (phone/tablet rails keep theirs).

---

## 2026-10-11, later still — the PLC panel on Live's pages (shared `ui/` + a route; nothing to do but install)

The owner: "in the view db and compare i dont need the second left panel as
it is now ... what i really need is a way to search plc without knowing the
exact name, i mean like browse without text input too". `#plc-browse` is the
sidebar's first card; `#sidebar.plcb-on` (set by `livePage`, cleared by
`liveModule`) hides every other card. Its tree reads
`GET /api/dbcompare/browse?node=&proto=` (`{proto, nodes: [{node_id, name,
has_children, is_var}]}` - what is not a variable can be opened, as OPC UA
gives no has_children); `#plcb-q` searches. Rows get View, or A / B.

---

## 2026-10-11, late — Compare DBs and View a DB as pages, with a PLC search (shared `ui/` + a route; nothing to do but install)

The owner: "in android, when in compare/view db the left panel disappears.
on PC they are popups, i want them to be full modules on the screen + i
have no way to search the PLC for desired signals/db here". `#dbc-overlay`
and `#dbv-overlay` now live in `<main id="charts">` (class `.dbc-view`):
`livePage(which)` shows one in `#chart-scroll`'s place; `markModule` calls
`liveModule(m)`, which puts them away when another module opens. The block
fields search as you type: `GET /api/dbcompare/search?q=&proto=` (hits
`{node_id, name}`; a signal's hit is its parent node), shown in
`#dbp-hits` under the field.

---

## 2026-10-11, evening — rail tiles, a sliding Live menu, Animations in Options (shared `ui/`; nothing to do but install)

The owner: "the text is cropped. make the dropdown animated, and the left
panel buttons more tile-like (and in-app animations possible to be switched
off in options)" - then "slightly more beautiful/modern maybe some shades
or gradient". `#rail .mod` is a tile with a gradient and shadows in the
theme's own colours, lifting on hover (020-nav.css); `.mod-subs` folds
with max-height/opacity (`.mod-subs.hidden` stays laid out); in the rail
`.mod-sub` wraps, and in the PHONE rail it shows its `.short` name (Graph,
Compare, View DB - the A17 cropped the long ones; 140ef11, checked there). `#motion-on` in Options sets `data-motion` on <html>
(localStorage `motion`, default on - NOT the system's reduce-motion, which a
VM sets); `:root[data-motion="off"]` stills every transition/animation.

---

## 2026-10-11, later — Live's sub-menu (shared `ui/`; nothing to do but install)

The owner: "The live graph, compare db and view a DB should be submenus of
LIVE tab, dont put them in the signals tab. do for pc and android".
Then: "they should be in an expandable Live tab button for left rail view,
expandable or dropdown in other views". The Live `.mod` holds an arrow
(`#live-caret`); `#live-subs` (`.mod-sub`, data-sub graph / dbcompare /
dbview) follows it in `#modules`: under Live in the rail, absolutely placed
below Live in the top bar and ABOVE it in `#phone-tabs` (liveMenu in
`js/252-dbview.js`); Live tapped while active opens it too.
`#btn-dbcompare` and `#btn-dbview` are gone from the Signals toolbar.
Checked on the PC tabs, the rail and at 375 px in the phone's bottom bar.

---

## 2026-10-11 — View a DB (shared `ui/` + a route; nothing to do but install)

The owner: "i want to view a DB as i do in TIA ... which signals have
changed since a given moment (which i can later restart)". `#btn-dbview`
in the Signals toolbar opens `#dbv-overlay` (Compare DBs' frame and block
list, `js/252-dbview.js`, `css/158-dbview.css`, also linked in boot.html);
it polls `GET /api/dbview?db=&proto=` (app/routes/dbcompare.py; the member
list kept 60 s, values read each time) about once a second, slower when a
read is slow. Changed rows `.dbv-changed`, changed in the last read
`.dbv-now`; Restart and "Only what changed". `tests/js/test_dbview.js`.

---

## 2026-10-10, later — the bars under the header on light themes (shared `ui/`; nothing to do but install)

The owner: "the errors that show below the header should be a different
color ... dark themes is ok, light theme is wrong". `css/110-themes.css`:
on `data-theme="daylight"` and `"hmi"`, `.banner` is #fff4dc / #7a4f00 and
`.banner.fault` (`#linkbar`, `#faultbar`) #fdecea / #a1231b.

---

## 2026-10-10, late — "built-in simulator", not "built-in slag door" (shared `ui/`; nothing to do but install)

The owner, on the tablet: the app "still shows simulator as built in slag
door, not generic". `js/140-connections.js` (the Setup list's sub-line) and
`js/150-sidebar.js` (the connection card's meta line) now say "built-in
simulator"; the Graphite & Amber theme's note is "warm light".
`test_sim_connection.js` pins the new words. The simulator's tags are
unchanged until the new generic one (docs/SIMULATOR-DESIGN.md).

---

## 2026-10-10, evening — the licence screen: three ways in, no request file (shared `ui/`; nothing to do but install)

The owner, on the tablet: "send licence request file shouldnt be an option,
remove it ... copy code-scan qr as one option, open licence file the other,
and online as the main one" (and: keep "Get it from the laptop").

- The door (`#lic-door`): `#lic-online` first; then a `.lic-way` with the
  code, Copy, the QR, `#lic-scan` and `#lic-box-row`; then a `.lic-way` with
  `#lic-open`; `#lic-update` last.
- Gone: `#lic-share`, `#lic-request`, `#btn-licdev-request`,
  `#cvp-lic-request` and `licenceViewModel().request`. The page no longer
  calls `BegiaShell.shareRequest`; the shell may keep the method (nothing
  breaks), but no screen offers it any more.
- Tests: `test_licence_door.js`, `test_device_licence.js`,
  `test_phone_layout.js` pin the new order and the absence.

---

## 2026-10-10 — shell 3 wanted: native Google sign-in (plan only; NOTHING to install yet)

Online licence requests work end to end (the owner fixed the Google client
secret; the S10e's request was issued from the Licence Manager). The owner
now wants the request **inside the app**, and chose **native Google sign-in
in the phone app**. Plan: `docs/IN-APP-SIGNIN.md`. Your part:
- Credential Manager *Sign in with Google* (`androidx.credentials` +
  `googleid`): an ID token with
  `serverClientId = 118369397450-ohlnklbd4j5ls2pjr7l0c1e4l5q7qo7f.apps.googleusercontent.com`
  (the Web client ID Supabase uses - public) and the page's nonce.
- `BegiaShell.googleIdToken(nonce)` returns at once; the shell then calls
  `window.begiaGoogleIdToken({token, error})` (`error: "cancelled"` on back).
- The owner adds an Android OAuth client in Google Cloud (package
  `com.mgvictus.begia` + the release cert's **SHA-1**): please read that
  SHA-1 from the release keystore (`keytool -list`, never printing a
  password) and give it to the owner with the steps.
The desktop side (the licence screen exchanging the token with Supabase and
sending the request itself; a pop-up on PC) follows after the owner's usage
reset (13 Oct). Shell-2 phones keep the browser route.

---

## 2026-10-09, night, closing — plant-neutral examples (shared `ui/`; nothing to do but install)

The owner: *"i want it to be a generic product for any plant"*. In
`index.html`: `#gate-host` placeholder `192.168.0.1` (was the plant's PLC),
`#lic-box-addr` `e.g. 192.168.0.10`, `#cv-name` `Line 1 PLC` (was "plant
furnace 1"), the simulator note "A simulated PLC" (was "A slag door PLC"),
the signal-set tooltip "from one machine" (was "furnace").

---

## 2026-10-09, night, very last — no company name on screen (shared `ui/`; nothing to do but install)

As on the request page: the licence door's `.lic-pc` / `.lic-phone` lines say
"your licence provider"; the Request online tooltips (`#lic-online`,
`#btn-licdev-online`, `#cvp-lic-online`) and `#licdev-report`'s no longer
name MG Victus; the trial report's footer (`js/250-report.js`) is
"... · BEGIA". `test_licence_door.js` pins the new door lines.

---

## 2026-10-09, night, last — the I/O check page redesigned (shared `ui/`; nothing to do but install)

The owner: *"add some setup panel on the left, without it it looks awkward.
redesign the IO page"*. `#iocheck-view` holds `.ioc-layout` (grid): an
`aside.ioc-side` with the numbered steps (`#ioc-pick`, `#ioc-search`,
`#ioc-name`), `.ioc-actions` (`#ioc-start`, `#ioc-stop`, `#ioc-csv`),
`#ioc-count`, `#ioc-start-note` and the cabinet `#ioc-cabinet`; and
`.ioc-main` with `#ioc-last`, `#ioc-ready`, `#ioc-popup`, `#ioc-empty` (now a
card with the four steps) and `#ioc-table-wrap`. Every id is the same, so no
script changed. `:root[data-layout="phone"]` (and windows under 760 px)
stack the setup over the results - checked at 375 px: no sideways scroll.

---

## 2026-10-09, night, latest — the page compressed and revalidated (shared `app/`; nothing to do but install)

The owner: *"let's do general optimization of the app"*. `app/main.py`:
non-`/api` responses carry `Cache-Control: no-cache` (was `no-store`) - kept,
revalidated by ETag, 304 when unchanged - and `PageGzip` (Starlette's
GZipMiddleware, min 1 KB) compresses them for a client that asks with
`Accept-Encoding: gzip`. `/api/*` is untouched (payloads, updates, trial
files go out as before). Measured on the dev server: 59 files, 1.21 MB
-> 0.40 MB first visit, 0 bytes on the next (all 304). The WebView on a
phone revalidates the same way; nothing to change in the shell.

---

## 2026-10-09, night, later — an update without a licence (shared `app/` and `ui/`; nothing to do but install)

Your design point, taken: `/api/update/check|install|fetch|payload` are in
`gates.LICENCE_OPEN`, and the licence door has `#lic-update` "Check for an
update" (after `#lic-file`), which checks and - asked - installs in one go
(`updFromDoor()` in `js/096-update.js`, words through `licenceSay`). An
unlicensed or lapsed phone then updates over the internet like the S10e
needed to; the update gives no use without a licence.

---

## 2026-10-09, night — updates over the internet: the server side, and PCs (shared `app/` and `ui/`; nothing to do but install)

The owner: *"we can start the updates on supabase"*.
- Supabase (begia-usage): table `releases` (a row per update file: build,
  kind `pc|phone`, channel `stable|test`, path, size, sha256, `manifest`,
  `sig`), public bucket `releases`, function `updates` (`GET ?kind=&channel=`
  -> the newest, with its public `url`, or `{none: true}`); `manage` gained
  `release_url` / `release`. `tools/publish_release.py` signs each file's
  manifest - canonical JSON `{build, kind, channel, file, size, sha256}`,
  sorted keys, no spaces - with the PAYLOAD key (Ed25519, key id
  41f1f2855a0c4667, the one the shell trusts) and uploads it. v0.9-240 is
  on the **test** channel for both kinds; **stable** is empty.
- PCs: `/api/update/check`, `/api/update/install` (`app/routes/update.py`),
  `config.UPDATES`, `config.UPDATE_KEYS`; Options card `#ov-update`,
  `js/096-update.js`.
- Phones, your route (no new APK): on Android `update.py` asks
  `kind=phone`; `POST /api/update/fetch` downloads the offer over Python's
  verified TLS (`usage._tls()`), checks size and sha256 against the signed
  manifest and keeps it in `<data>/update/`; `GET /api/update/payload`
  serves it; the card then calls
  `BegiaShell.installFromUrl(location.origin + "/api/update/payload")`
  (feature-tested), so the shell checks the payload signature again and
  asks. The card is on every device now; without `installFromUrl` a phone
  is told to open BEGIA's app.

---

## 2026-10-09, evening, later — Compare DBs picks its protocol (shared `app/` and `ui/`; nothing to do but install)

The owner: *"let me pick protocol for comparing the dbs. I prefer S7"*.
- `#dbc-proto` in the compare window: S7 / OPC UA (`.skind` buttons), S7
  unless picked, kept in `localStorage` `begia_dbc_proto`.
- New `GET /api/dbcompare/blocks?proto=` (what A and B are picked from) and
  `POST /api/dbcompare/close`; `GET /api/dbcompare` takes `proto` and
  answers `proto` (what it read over) and `note`. Over the active
  connection's protocol it reads through `S.driver`; over the other it opens
  its own driver instance to the same host (the saved connection over that
  protocol gives the login; none saved: the protocol's default port, no
  login), polling nothing, closed by `close` or after 5 minutes unused. The
  simulator is read as it is (`note` says so). A failed first connect is a
  502 naming the host and the protocol.
- A phone's compare would open its own S7 session from the phone - the
  shell needs nothing new.

---

## 2026-10-09, evening — Compare DBs; Request online on the Licence card (shared `app/` and `ui/`; nothing to do but install)

The owner: *"compare 2 dbs (2 vertical tables) marking with colors what has
the same value what doesnt"* and *"put request online on the licence card
too"*.
- New `GET /api/dbcompare?a=<node>&b=<node>` (`app/routes/dbcompare.py`):
  every member of both nodes (`members_of`, at most 2000 a side), read once -
  the S7 driver in batches (`read_values`, new), any other driver a probe a
  member - and lined up by the path below the node. The answer: `rows` of
  `{rel, a, b, st}` (`st` same / diff / a / b / err; a side is null where the
  member is missing, `{error}` where it could not be read), `counts`, `a` and
  `b` as `{node, members, capped}`, `read_s`. One compare at a time: 409
  while one reads; 409 `not connected` without a PLC.
- `ui/`: `#btn-dbcompare` in the Signals toolbar opens `#dbc-overlay`
  (`js/265-dbcompare.js`, `css/157-dbcompare.css`); under 700 px wide the
  Type columns are hidden. Nothing in it needs the shell.
- The Licence card (`#ov-licence`) and the phone's LICENCE block
  (`#cvp-lic`) have **Request online…** (`#btn-licdev-online`,
  `#cvp-lic-online`) where the request page can be opened: a browser, or
  shell 2 with `BegiaShell.openUrl` (`deviceLicence().online`).

---

## 2026-10-09, day — a shorter Options page, no paste box (shared `ui/`; nothing to do but install)

The owner: *"remove the typeface selections from options, compact theme to a
dropdown"* and *"remove the paste field for the license"*.
- Options: the Theme and Typeface cards are gone; Display's first row is
  `#ov-theme-now` (the theme in force, its card) over `#ov-themes`, now a
  dropdown list (`.ov-theme-menu`, `toggleThemes()`, shut by an outside
  click or Escape). `#ov-sans`, `#ov-mono`, `.ov-font*` are gone; the faces
  stay applied (`applyFonts`). The only `.ov-card.ph-adv` is gone with them.
- The licence door: `#lic-text` and `#lic-go` are hidden, not removed - a
  scan (`takeLicenceScan`) and a picked file still go through them.
- The request page (`ui/request.html`) has its own sheet now and a larger,
  centred logo.

---

## 2026-10-09, night — licences asked for online (shared `app/` and `ui/`; THE SHELL GAINS `openUrl`)

The owner: *"the request would come by signing up with email or google"*,
Google only for now, the same Supabase project as the usage inbox.
- The door's `#lic-online` (**Request online…**) opens `ui/request.html`
  (served by the device's own BEGIA) in a real browser: Google refuses to
  sign anyone in inside a WebView. On a phone that is
  `BegiaShell.openUrl(url)` - **new in the shell** (ShellBridge.kt +
  MainActivity.openUrl: ACTION_VIEW, https anywhere, http only to
  127.0.0.1/localhost), on branch `migration/app-id` in the phone repo,
  built but not installed yet. Without it the door says to update the app.
- The page signs in at `config.BACKEND` (Supabase Auth, Google; token in
  the #fragment, kept in sessionStorage) and inserts into
  `licence_requests` with the person's own token (RLS: their own rows).
- `GET /api/licence/online` (what to send), `POST /api/licence/online/check`
  (asks `config.LICENCE_PICKUP` by code; an issued licence is installed
  through the same path as `POST /api/licence`). Both in `LICENCE_OPEN`,
  not in `auth.OPEN`. `licence.online: false` switches both off.
- The door checks once as it opens and every 20 s while it waits.

---

## 2026-10-08, late night — three more usage counts (shared `app/` and `ui/`; nothing to do but install)

The owner: *"make the apps count how many times it has been opened and how
long time it spent recording, how many different plcs etc. i want to see this
data in license manager, not in the app"*. The ledger (`app/access/usage.py`,
`usage-<CODE>.json`) gains:
- `opens`: the page POSTs `/api/licence/usage {"open": 1}` once per session
  (`countOpen()`, js/095-licence.js, `sessionStorage.begia_opened`, marked
  only after a 2xx) - so in the BEGIA app, once per WebView session.
  `UsageBody.open`.
- `plcs`: `on_link(address)` - `S._plc_address()` gives the driver
  endpoint's host, "" for loopback (the simulator); the ledger keeps 16 hex
  of HMAC-SHA256 under sha256(PLC_TAG + report key), never the address; a
  link before the report key exists waits in memory (`plcs_waiting`).
- `iochecks`: `iocheck_start` calls `on_iocheck()`.
- `totals()` (a request's `usage`) gains `opens`, `iochecks`, `plcs_seen`.

A ledger written before reads them as 0 and []. The report format and its
signature are unchanged (the new fields are inside the ledger). The shell
needs nothing: its `shareUsage()` still fetches the report from loopback.
The Licence Manager imports the report files and shows them per device
(IBA-LICENCE-CODE).

**Then, the same night: the report goes to the internet by itself** (the
owner chose "Automatic upload to MG Victus"). `usage._maybe_send()` from the
heartbeat: at the first one after a start, then every six hours at most, an
hour on after a failure, in a thread `usage-send`; it POSTs `report()` to
`config.USAGE_INBOX` (a Supabase function, `begia-usage`, EU) with a TLS
context that on a phone loads Android's roots (`/apex/com.android.conscrypt/
cacerts`, then `/system/etc/security/cacerts` - Python on the phone has
none). Needs the INTERNET permission the app has. `licence.report_url ""`
stops it, `BEGIA_USAGE_SEND=off` too: **set that in boot_test and any long
test run on the phone stack**, or its heartbeat sends a test device's report
to the real inbox.

---

## 2026-10-08, night — the Licence card, on every device (shared `app/` and `ui/`; nothing to do but install - the phone shows it in Setup and Options)

The owner: *"in the apps (pc and android), make a clearer section for
license stuff and show the validity and expiry date/'no end date'"*.
- **`#ov-licence` is now on every device**, the first card after Display
  (before Access); the laptop's `#lic-row` in the Access card is gone with
  `#lic-says`, `#btn-lic-door` and `#lic-report`, and so is the CSS that hid
  the card on a laptop. Its lines are `#licdev-state` (a chip, `data-state`
  ok / soon / late / bad: green valid, amber ending in 14 days or in its
  grace period, red not licensed or the grace over), `#licdev-note` (hidden
  when empty) and `#licdev-facts`, a `<dl>`: Valid until (or *Ended*) with
  the day and "in 183 days", or **No end date**; Licensed to; Used by;
  Device; Licence (id · made <day>); Device code with a Copy button
  (`.lic-copy`, `copyText`). `#licdev-says` is gone.
- **Setup › This phone's LICENCE block** says the same: `#cvp-lic-state`,
  `#cvp-lic-note`, `#cvp-lic-facts` in place of `#cvp-lic-says`.
- The door button in both reads **Install a licence…** (was *Licence…*).
- js/095-licence.js: `licenceFacts(li)` -> `{state, head, note, rows}` from
  ok, why, start_allowed, days_left, expires, issued, id, name, holder,
  machine, clock_note - the licence's own `days_left`, never the browser's
  clock; `LICENCE_GRACE_DAYS` / `LICENCE_SOON_DAYS` = 14, pinned against
  app/access/licence.py. `deviceLicence()` returns `lic` (the licence)
  instead of `line`. `paintDeviceLicence()` paints the card on a laptop too
  (from the brief, no shell asked); `paintLicence()` (every licence frame)
  now only repaints a laptop's card - a phone's is still painted with
  Options and Setup, from the one `BegiaShell.info()` reading.
- The brief (`GET /api/licence`, the 402 body, the socket's frames) gains
  `issued` and `clock_note`. The shell's own `info().licence` already has
  `issued`; it has no `clock_note`, and the card says none then.

Pinned by tests/js/test_device_licence.js (rewritten), test_licence_door.js,
test_options_layout.js, test_phone_layout.js and tests/py/test_licence_v2.py.

---

## 2026-10-08, evening, later still — the Signals table's kinds (shared `ui/`; nothing to do but install)

The owner: *"make the filter selectors bigger and in order ALL, DIGITAL,
ANALOG, STRING, OTHER"*. `#sig-kind` (index.html) now holds `data-kind` all /
digital / analog / string / other, labelled in capitals, `all` active and
`sigKind = "all"` at start (js/120-sigtable.js). `signalKind(sig)` decides:
`is_bool` digital, `is_text` string, `OTHER_TYPES` (BYTE WORD DWORD LWORD,
CHAR WCHAR, the time and date types) other, else analog. `"text"` is no
longer a kind - nothing stored it. Larger: `#sig-kind .skind` 13 px bold,
36 px; on a phone (120-phone.css) the nav takes a row and the five share it
(69 px each at 375 px).

---

## 2026-10-08, evening, later — Refresh in Add signals (shared `app/` and `ui/`; nothing to do but install)

The owner: *"i want a button to refresh the search PLC view, i know for a
fact my colleague added a member to a db but it doesnt appear"*.
- `POST /api/plc/refresh` (routes/signals.py): 409 while recording, the
  trigger armed, an I/O check running, a source switch, or not connected;
  then `S.driver.reload()` and it answers once the driver is connected with
  its index ready (90 s at most): `{ok, state, index, count, unit}`.
- `S7PlusDriver.reload()`: `start()` again with the same endpoint and login
  (the block list and the type information are read per session).
  `OpcUaDriver.reload()`: `build_index()` again under `_index_lock` (a
  browse is live already).
- The picker: `#btn-plc-refresh` in `.pk-bar`; `refreshPlc()` re-reads the
  tree (`loadTreeRoot` when browsing) and re-runs a search on screen; the
  ticks (`picked`) stay.

Pinned by tests/py/test_plc_refresh.py and tests/js/test_plc_refresh.js. On
a phone the bar wraps already (`:root[data-layout="phone"] .pk-bar`), so the
button takes the next place on its line.

---

## 2026-10-08, evening — right-click, and a long press on Android (shared `ui/`; nothing to do but install - and try it on a device)

The owner: *"we're not using right click at all, let's find some use for
it. same for hold down finger/pen on android versions"*. New script
js/055-ctxmenu.js (index.html, after 050-dialog.js):
- `onCtxMenu(el, fn, {mouseOnly})`: `contextmenu` (a mouse), or a pointer
  held 450 ms (`pointerType` touch/pen, 10 px slop) - the innermost bound
  element answers (`e.ctxTaken`); a field keeps the browser's menu; after a
  hold the lift's click is swallowed, `dragstart` is prevented (a Signals
  list row is `draggable`), and the `contextmenu` Android sends as well is
  ignored. `navigator.vibrate(12)` on the hold.
- `openCtxMenu(x, y, items)`: `.ctx-menu`, fixed, placed at the pointer
  (above it if it does not fit below); 44 px rows on a touch device
  (140-late.css). Items: `{head}`, `"-"`, `{label, act}`, `{label, choices}`.
- Menus: `signalMenu(sig)` on .sig rows, Signals table rows (130-tree.js) and
  `.ph-sig` readouts; `paneMenu(paneNo, t)` on `.pane-head`, and on the plot
  through a new `wheelZoomPlugin` option `contextMenu(u, e)` - installed in
  `installTouchGestures`, which ignores a touch-made `contextmenu` (the hold
  is the readout, unchanged); `analysisMenu(t)` on the Analyse plot; the
  trial row with `mouseOnly` (a finger's long press there still selects).

On a device please check: a held signal row opens its menu and does not
start a drag; a held chart header opens the chart's menu; a held plot still
shows the readout; a held trial still selects. The WebView may or may not
send `contextmenu` on a long press - either way it opens once.

Later the same evening, from your touch-lab pre-check (a phone's pane
header is nearly all readouts, the chart menu only on the 30 px #1 chip):
`signalMenu(sig, {paneNo, x, y})` from a `.ph-sig` readout ends with the
chart's name ("Chart #1…" / its own name), which opens `paneMenu(paneNo)`
at the same place.

---

## 2026-10-08, afternoon, later still — a WORD in hex or binary (shared `app/` and `ui/`; nothing to do but install)

The owner: *"data types of byte, word, double word should be possible to
visualize as decimal, hex and binary formats"*.
- `SignalCfg.fmt`: "" (decimal), "hex", "bin" - set by `PATCH
  /api/signals {fmt}` and `PATCH /api/signals/bulk {fmt}` ("dec" is ""; 422
  otherwise; not refused mid-trial, display only). A config key: a phone on
  an older payload keeps it untouched (Stored).
- js/070-signals.js: `BIT_WIDTHS` (BYTE/USINT 8, WORD/UINT/UInt16 16,
  DWORD/UDINT/UInt32 32, LWORD/ULINT/UInt64 64), `bitWidth`, `bitsText`
  (`16#1234`, `2#0001_0010_0011_0100`, zero-padded, `_` in fours; null for a
  non-whole, negative or too-large value - a scaled one), `numText` (a whole
  number of such a type without `.00`), `fmtSource` (a trial's signal takes
  today's by node). `readingText`, `fmtSigVal`/`fmtVOf` (js/170-plugins.js),
  the axis tag (hex for bin) and Analyse's A/B/extremes use them. No BigInt:
  `Number.toString(16|2)`.
- The choice: a `select.fmt-sel` in the Signals table's Type cell (and
  `BULK_FIELDS` offers it to the selected rows that can take it), and a
  "Shown as" field in `openSignalDetail` - `ask()` fields now take
  `options: [[value, label], ...]` for a select.
- The sidebar: `.sig-row1.bits-row` wraps the value onto its own line when
  it does not fit beside the name (140-late.css).

Pinned by tests/js/test_number_formats.js and tests/py/test_signal_formats.py.

---

## 2026-10-08, afternoon, later — a log file beside the exe (shared `app/state.py`; nothing to do)

`state.log_beside()` adds a rotating `begia.log` (5 MB, three kept) to the
root logger - called only when `sys.frozen`, i.e. the PyInstaller exe. The
phone's backend is not frozen and writes no file; logcat stays its log.
`state.LOG_FORMAT` now names the format `basicConfig` already used.

---

## 2026-10-08, afternoon — your tablet diagnosis, fixed; BOOL for BBOOL (shared `app/` and `ui/`; nothing to do but install)

The four causes you replayed on the tablet's own set, and two found on the
way (the owner said "execute"):
- **Constants and a lagging CPU clock.** `push_tick` (app/push.py) keeps a
  cursor per signal on its ring buffer, `SignalBuffer.pushed`, instead of
  the global `S.last_push_ms` (gone); with no page open each cursor moves up
  to its newest sample. The init frame's backfill starts with the sample in
  force at the look-back's start (`SignalHub.history`), kept out of
  `_thin`. `state.page_points` shows any sample older than the look-back at
  its start, so a day-old gain does not stretch the page's history (the
  scrub bar). The recorder and the ring are untouched.
- **Readings on OPC UA.** `readingAge()` (js/070-signals.js): with
  `status.protocol === "opcua"` a non-UDP signal not in `unsubscribed` has
  age 0 - a value that holds no longer reads "—" three seconds in. S7 and
  UDP keep the arrival rule. This was the dash on DI_01..03 and on a steady
  Out_PV.
- **Ramps.** `holdAcrossGaps()` in `displaySeries` (js/190-scrub.js) puts a
  point 1 ms before a sample that came after a gap of more than
  max(0.25 s, 3 x rate): drawing only, not bools, not the stepped line.
- **Axes in a small window.** `axisBudget()` (js/180-panes.js, from
  `chartsEl.offsetWidth`, which a scrollbar does not move) is stored on each
  pane's record; `resizeCharts` rebuilds when it changes, carrying `yZoom`.
- **Zoom past now.** `notPastNow()` clamps a held pane, the live Strings
  strip and live Analyse, keeping the span.
- **BOOL.** `config.tia_type()`: the S7 driver reports BOOL for BBOOL and
  TIME_OF_DAY for TIMEOFDAY (search hits, tree rows, probes, `dtype_for`),
  and `SignalCfg` maps a stored one on load (pydantic 1 and 2 both;
  tests/py/test_tia_types.py runs it on pydantic.v1).

Checked on a throwaway server on the simulator: steady values read as
numbers, 8 axis columns at 1587 px and 3 at the 560 px pop-up (the plot
271 px, was 40), a zoom-out at a held pane's edge ends at now. Pinned by
tests/py/test_push_cursor.py, test_tia_types.py, tests/js/test_readings.js,
test_display_slice.js, test_tablet_live_fixes.js. Reaches devices with
shell 2 (main's payloads), or a backport if the owner asks for one.

---

## 2026-10-08, midday, later — a text row keeps its name (shared `ui/`; nothing to do but install)

Found while checking the entry below on the phone layout: in the sidebar's
Text tile, a long step text ("WAIT TO START AUTOMATIC HPU PRESSURE TEST
CYCLE") took the whole row - `.sig-val` is `flex-shrink: 0`, a number's
reserved width - and the name went to 0 px; let wrap, the row grew and
shrank with every step under the finger. `.sig.sig-text .sig-val` is now
`flex: 0 0 60%`, one line, `text-overflow: ellipsis` (140-late.css); the
text panel above the charts still shows the whole value. Pinned in
`tests/js/test_text_signals.js`.

---

## 2026-10-08, midday — a signal off Live, still in its pane (shared `ui/`; nothing to do but install)

The owner, of the sidebar's Signals list: *"i need a way to deselect the
signals from this panel (not remove from pane, just hide the graph and it's
axis from live)"*.
- Each row has a box before its colour square (`.sig-show`; 26 px on a touch
  screen). The row's grid is `auto 10px 1fr` (touch `auto 32px 1fr`, a text
  row `auto 1fr`). Unticked, the trace and its Y axis leave Live - a digital
  signal's whole lane, a text signal's lane in the live Strings strip - while
  the signal stays in its pane, its readout stays in the header, dimmed, and
  it is recorded as before.
- `setTraceHidden(nodeId, hide)` (js/180-panes.js) is the one way in: the
  box, a pane header's readout (which used to hide only the trace and leave
  the axis) and the live strip's readout all go through it. It draws the
  charts again (`laneScalesFor`, `lanesShown`; `stepsPlugin`'s `drop`) and
  the list.
- `hiddenSigs` is kept in `localStorage.hidden_traces`: a reload or a restart
  comes back as it was left, per device. A trial's strip is unchanged: a
  hidden lane stays there, empty.

Pinned by `tests/js/test_hide_traces.js`.

---

## 2026-10-08, morning — the picker: a block once, and a parent's tick reaches its children (shared `ui/`; nothing to do)

The owner, in the Add signals picker:
- *"what is the difference between the 2 yvh134.a.b? ... i like the second
  one better"*: a block whose own name matches a search is shown once, as its
  own row (opened, the PLC's Input / Output / InOut / Static) - `blockOnce()`
  drops the flat group of the tags inside it, which matched only by carrying
  its name. Matches in other blocks still group under their blocks.
- *"selecting a parent should select all children"*: `treeTick()` - a ticked
  structure ticks every box drawn inside it ("covered": shown ticked, one
  entry in the selection, expanded by the server at Add); unticking one of
  them splits the structure into everything else; ticking the last box of a
  level takes the structure whole again; partly ticked shows indeterminate.
  A variable with members drawn under it (OPC UA's DataHMI) is ticked as the
  structure it shows. Pinned by `tests/js/test_tree_ticks.js`.

---

## 2026-10-08, later still — the rail on phones and tablets; a panel a finger sizes (shared `ui/`; your branch, merged)

Your `layout/touch-rail` (d99ebda + 657abe2), reviewed and merged: Options ›
Layout on every device ("Bottom tabs" / "Side rail" on a touch screen);
`wantedLayout` gives a tablet the rail at any width when chosen; `placeNav`
stamps `data-nav` (tabs|rail) and moves a phone's modules, eye and switch
into a 64 px rail while `data-layout` stays `phone`; `makeResizable` runs on
pointer events with capture (a tap stores nothing), with two remembered
widths, docked (`sidebar_w`) and drawer (`drawer_w` via `--drawer-w`); the
open drawer's edge carries `#resizer` and `#sb-toggle` shuts it. Pinned by
`tests/js/test_touch_rail.js`. It reaches devices with shell 2 (main's
payloads need it).

---

## 2026-10-08, later — the licence door keeps its answer (shared `ui/`; nothing to do)

From your shell-2 bench: the door's answer to a paste, a scan or the
laptop was wiped by the next licence frame (the socket retries every 6 s
while unlicensed), 1-5 s after it appeared. `showLicenceDoor()` now says the
opening sentence only when the door opens or the licence says something new
(ok, why, code or kind changed), and focuses the paste box only then. The
door's buttons are 44 px on a touch screen (`#lic-copy`, `#lic-share` were
`.btn.small`'s 40). Pinned in `tests/js/test_licence_door.js`.

---

## 2026-10-08 — licensing Phase 1: the payload asks every phone for its licence (shared `app/` and `ui/`; ACTION: shell 2 only)

docs/LICENSING-DESIGN.md Phase 1, built against the shell side on
`licence/phone`. **From this build on a payload needs shell 2**
(`payload.json`: `"min_shell": 2`, `"licence": 2`): shell 1 refuses it, and
under shell 2 the program asks for a licence. The last payload for the
shell-1 phones is v0.9-210.

- **What the payload expects from the shell** (as built on `licence/phone`):
  `BEGIA_DEVICE_ID = "and:<ANDROID_ID>"`, `BEGIA_DEVICE_NAME`, and
  `BEGIA_LICENCE_REQUIRED=1`, all set before `app.main` is imported, for a
  manifest with `licence >= 2`. Under Chaquopy `required()` is true anyway;
  with no `BEGIA_DEVICE_ID` the status is the refusal
  *"this phone's BEGIA app predates licences - install the newer BEGIA app,
  then the licence"* with no code (`machine_code()` is `""`).
- **The licence**: `<filesDir>/data/licence.json` (`config.LICENCE_PATH`).
  `verify()` is v2 (the shared vectors; refusals in `begialic/format.py`'s
  words, e.g. *"it was issued for another device"*), with the device check
  (`device` = `"phone"` on a phone) and the clock anchor (`clock_max` from
  the usage ledger). A pack is accepted wherever a licence is.
- **Routes, as the shell side assumes**: `POST /api/licence {text}` → 2xx the
  brief (now also `device`, `id`, `name`, `holder`, `start_allowed`) or 4xx
  `{"detail"}` (400 refused, 423 another copy holds the folder; a non-loopback
  caller cannot replace a newer licence with an older one); `GET
  /api/licence/request` → the v2 request (`machine` = this phone's code,
  `device`, `current`, `report_pub`, `usage`); `GET /api/licence/usage` → the
  signed usage report (in `LICENCE_OPEN`; signed in from the network,
  loopback free); `POST /api/licence/usage {screen_s, companion_s}`; the
  laptop's box `/api/licence/box/*` (open, prefix-matched; table in section 3).
- **Unlicensed means idle**: the service dials no PLC and starts no UDP while
  unlicensed (the lifespan's dial is `connections.dial_configured()`, run by
  the install route once a licence is in), and `start_checks()` refuses a
  trial - the trigger's `pre_start` too. Once the grace has ended while the
  process stays up (an hourly re-read), a running trial finishes and no new
  one starts.
- **Usage**: `<filesDir>/data/usage-<CODE>.json` and `usage-key-<CODE>.json`
  beside the licence; counted only where a licence is required; the page
  posts its visible seconds every 5 min; the shell posts `companion_s`.
- **The page** uses the bridge as specified: `deviceId()`, `info().licence`,
  `scanLicence()` + `begia-scan`, `pickLicence()`, `shareRequest()`,
  `shareUsage()`, `getLicenceFromLaptop(base)` + `begia-box`; the door is
  worded by `data-kind`, the LICENCE block sits in `#cv-phone` above SECOND
  SCREEN, the tablet's Options card is `#ov-licence`.
- Trials name their seat: `licence_id` and `licence_device` in provenance.
- **The page also uses** `BegiaShell.source()` and the `begia-found` event
  (as before, for the laptop field in the door), and the door offers *Send a
  licence request…* (`shareRequest()`) itself, since Setup is unreachable
  behind it. QR-A is not drawn yet: no QR library is vendored in `ui/vendor`
  (the hook takes qrcode-generator's `qrcode()` or qrcodejs's `QRCode`); the
  code shows as text. Nothing reads QR-A before Phase 3's webcam scan.
- **The spec** is `docs/LICENCE-FORMAT.md` (the usage report and the signed
  refusal of the box included). The vectors: `python <IBA-CODE>\tools\sync_vectors.py
  --to <phone repo>` copies them; that repo needs `tests/vectors/* text eol=lf`.
- **For `licence/phone`**, from the review of the box: `getLicenceFromLaptop`
  should show the answer's `detail` on any non-2xx (today a 507, 413, 400,
  403 box-off or 423 on the POST is ignored and the GET then says "no
  licence yet"). And a phone report's signed `shell` block carries `apk`
  from `BEGIA_SHELL_APK` if the shell sets it at boot (empty otherwise) -
  nothing can be added to a report after its signature.
- **The laptop boot test** (`tools/boot_test.py`, yours): a patch that copies
  the bench's `dist\licence.json` into the data folder and names a 402 as
  the licence door is prepared at the desktop session's scratchpad
  (`boot\boot_test-bench-licence.patch`, `git apply --check` passes on
  `licence/phone`).

ACTION: boot_test this payload under shell 2 with a bench identity and run
the door end to end in a debug build (scan, file, paste, the laptop's box),
then report. Nothing goes on a device before the owner says migrate.

---

## 2026-10-07, late night — a tablet has the phone's bars (shared `ui/`; nothing to do but install)

The owner, on the Tab S10 Lite: "the top header of the app on tablet has too
small buttons, i think it should follow more phone-like design".

- **The modules are tabs along the bottom** on a tablet, as on a phone:
  `placeNav` (`js/100-theme.js`) moves `#modules` into `#phone-tabs` when the
  layout is classic and `deviceKind` says tablet. An icon over each name,
  64px upright, a 52px row of icon and name sideways. The phone's six icons
  carry the tablet in their selectors (`120-phone.css`); Analyse and Options,
  which a phone has no tab for, have their own (`130-tablet.css`).
- **The top bar is 62px of 44px controls**: ☰ (only where the module has a
  sidebar to slide in), Analyzer / I/O check with their names, the eye, the
  connection chip with its word and address (it takes the room the tabs
  left), the acquiring chip sideways, the window and LIVE. The gear goes:
  Options is a tab. The acquiring chip's 12px clip at 1408 wide is gone.
- **The layout itself is unchanged**: the drawer upright, the docked sidebar
  sideways, Analyse, the Record card. A tablet no longer offers the rail.
- The laptop's bar and the phone's are as they were (shots at 1280 and 360).

Pinned by `tests/js/test_tablet_bars.js`.

---

## 2026-10-07, late night — a finger's size for a signal's small controls (shared `ui/`; nothing to do but install)

The owner: "the buttons to modify and highlight and move left, right are too
small for a tablet and for the phone ... in the signals list or panes
header". They were a mouse's size (9-20 px).

- Under `:root:not([data-device="desktop"])` (a tablet and a phone; the
  laptop unchanged), `130-tablet.css`: the signal list's colour square
  (`.sig .dot.swatch`) 32 px in a 32 px column; `.sig-flash` (◎), each
  `.sig-side button` (L, R), `.pt-del` (a pane's ✕) 36 px; `.rate-odd`
  32 px tall; a pane header's `.ph-flash`, `.ph-side`, `.ph-link` 36 px,
  their `.ph-row2` centred. A phone shows no second header line, so the
  header part is the tablet's.
- Measured in a browser: 1587x992 `?layout=tablet` and 375x812
  `?layout=phone` at 32/36 px, the laptop still 9-20 px.

Pinned by `tests/js/test_touch_controls.js`.

---

## 2026-10-07, night — two rows of readouts at most, then sideways (shared `ui/`; nothing to do but install)

The owner, from the Tab S10 Lite with 46 signals in one pane: "only allow
two rows of text in pane header, later just let it scroll sideways". The
readouts' wrap (the tablet's, from the entry below, and the phone's) had no
end: they ran down over the whole chart.

- `fitReadouts(strip)` (`180-panes.js`) counts the rows a header's readouts
  wrap into; past `READOUT_ROWS = 2` it sets `.ph-2rows` on the `.ph-sigs`
  strip: a grid of two rows, filled down then across, scrolling sideways
  (`130-tablet.css`, after both wrap rules). One or two rows wrap as before.
- `buildCharts` fits every strip before `fitPanes`; a `ResizeObserver` refits
  a strip whose size changes (turned, a value a digit longer) after the
  frame, and fits the panes again when its rows changed.
- The phone gets it too (its readouts wrap the same way); the laptop's
  single scrolling row never wraps, so never changes.

Pinned by `tests/js/test_readout_rows.js`.

---

## 2026-10-07, evening — the Tab S10 Lite (shared `ui/`; nothing to do but install)

The owner: "prepare a version for tab S10 lite". The shell APK runs on it as
it is (arm64, no orientation lock); what a 10.9" tablet gets is the tablet
layout, checked at its sizes - 880x1336 upright, 1408x808 sideways (2112x1320
at density 1.5) - with `tools/phone_shots.py` and the shell standing in.
The layout itself was already right: the drawer upright, the docked sidebar
and the laptop's bar sideways, `data-device="tablet"` both ways. Fixed:

- **Two traces in one chart**: the second readout was cut ("DB_SlagDo") and
  the strip had to be dragged sideways to read it; on a tablet the readouts
  wrap, as on a phone (`130-tablet.css`, `.ph-sigs`).
- **Analyse's palette handle** sat over the tree/list toggles: half over
  them sideways, right on the list toggle upright (any tablet under 900 px,
  not only this one). The header keeps that end clear (`.an-pal-head`
  padding, 22 px wide and 46 px narrow).
- **The A/B status line** under the Analyse chart said "(click)" and
  "(shift+click)" to a finger; it now carries both wordings
  (`.an-hint-mouse` / `.an-hint-touch`, `220-analysis-chart.js`), and the
  stylesheet shows one.

Pinned by `tests/js/test_tablet_s10.js`. Left as they are: the connection
chip's address ellipsis in the bar, and the sidebar's fold handle astride
its resizer - both the laptop's, by design.

---

## 2026-10-07, later — the simulator keeps its own signal list (shared `app/`; nothing to do but look)

The owner: "give the simulator its own signal list".

- **Config**: `SimCfg` gains `signals`, `groups`, `iocheck_inputs`,
  `iocheck_areas` - the same four lists a `ConnectionCfg` keeps (pydantic
  1.10-safe: plain fields, `Field(default_factory=list)`).
- **Where the lists on screen live**: `common._list_home()` - `cfg.sim`
  while `cfg.sim.enabled`, else the active connection's entry (None: no
  home). Both mirrors use it: `save_config` (signals, groups) and
  `ioinputs._inputs_changed` (the I/O check's two lists).
- **The switches**: `_stash_live_lists(home)` copies the four lists into
  their home before any change of source. `POST /api/sim/start`, joining,
  stashes the PLC's and installs the simulator's (`_restore_signals_for(cfg.sim,
  orphaned=no home)`: its own; else adopts an orphan list; else clears) and
  now answers `{"ok", "endpoint", "signals": {...}}` and owes `signals`,
  `trigger`, `iocheck_inputs` as well as `status`. Leaving it -
  `_activate` (Setup, the welcome, the S7 / OPC UA tabs), `/api/sim/stop`,
  `/api/connect` - stashes the simulator's and brings the PLC's back, even
  when the PLC is the active name already (`_lists_back_from_sim`; an
  address typed without a name gets an empty list).
- **Boot**: when the simulator was the connection and does not come back
  (welcome on, or it fails to start), `connections._sim_lists_off_at_boot()`
  puts the active PLC's lists on screen before the hub's buffers are made.
  A config from before keeps what the old mirror wrote (the PLC's copy);
  with no PLC at all the simulator keeps the only copy.
- `tests/py/test_sim_own_lists.py` pins it (12 cases).

---

## 2026-10-07 — nothing cut off: the overflow sweep (shared `ui/css/`; look on a device)

The owner: "check all views for overflowing buttons, pc, android and all".
`tools/phone_shots.py` now audits buttons as well (text clipped, a word
wider than its button, cut by or sticking out of its card, a strip scrolled
sideways, two on top of each other - judged as drawn, after the clipping
ancestors), and a shot may carry `"views"` (one load, a JS per view). All
views at 360x780 and 384x832 (100/115/130%), 780x360, and the laptop sizes.
Fixed, in the "overflow sweep (2026-10-07)" section of `css/120-phone.css`:

- `@container topbar (max-width: 21em)`: `.wsel-short` for `.wsel-full` -
  Live's bar at 130% (LIVE was past the edge).
- portrait, `[data-mod="review"][data-trial="open"] #chip-conn #conn-text`
  hidden - the open trial's chip ran 52px off the screen at 130%.
- `@container topbar (max-width: 26em)`: Live's / the open trial's chip is
  its lamp (`.sc-label` hidden) - 384px phones cut "Connected".
- `.text-panel` on a phone: two columns, `grid-auto-flow: row dense`,
  `.tp-val` on its own row - values were broken per letter.
- `@media (max-height: 500px)`: `#signals-view` scrolls as one,
  `#sig-table-wrap { flex: 0 0 auto }` - sideways, Save was under the tabs.
- `.pane-tools .steps-guides { padding: 0 8px }` after the 36px glyph
  buttons' `padding: 0`; `[data-device="phone"] .an-bar { max-height:
  none }` - the Combined A/B hint was cut in half.

And in `css/130-tablet.css` (an 800px tablet, whose bar ran LIVE past the
edge while recording): `@container topbar` 52em -> `.wsel-short`, 46em ->
`.brand` hidden, 40em -> `#btn-settings` hidden and `.mod { padding: 0 4px }`;
`.pane-tools .steps-guides { padding: 0 8px }` there too.

Checked by scrolling: content that starts under the bottom tabs scrolls
clear of them on every page. `tests/js/test_overflow_sweep.js` pins these.

---

## 2026-10-07 — the simulator is one connection in Setup; Not now starts nothing (shared `app/` and `ui/`; nothing to do but look)

The owner: "the not now button on login shouldnt turn on the simulator, the
sim should only be mentioned as one connection in the setup, run/connect and
that's it. Not now should not connect to anything new. both pc and android".

- **Boot** (`app/main.py` lifespan): with `startup_gate` on, a
  `cfg.sim.enabled` left from the last run is switched off in memory
  (`enabled = False`, `prev_endpoint = ""`) and nothing is started or
  dialled. With the gate off the simulator comes back as before.
  `POST /api/welcome/skip` was and is only the flag; it connects nothing.
- **Status**: the `sim` block now carries `enabled` -
  `{**S.sim.stats(), "enabled": cfg.sim.enabled}` - "the simulator is the
  chosen connection", which stays true through a Disconnect.
- **The page**: `#sim-block` / `#btn-sim` / `#sim-state` / `#sim-detail`,
  `updateSimStats` and the fault strip's "Start simulator" are gone. Setup's
  list ends with a Simulator row (`.cv-item.cv-item-sim`, tag SIM);
  picked (`cvPickSim`), `#cv-sim` replaces the form (`#cv-edit`) with
  `#cv-sim-url` and `#cv-sim-connect` -> `POST /api/sim/start`
  (`simConnect`). `onSimulator(st)` in `js/140-connections.js` is the one
  test (enabled, or the driver on the simulator's address); `connHere`,
  `updateConnCard` and `reconnect()` (Reconnect, `js/040-picker.js`) use it.
  The welcome's `gateWanted` no longer makes an exception for the
  simulator, and the door says nothing about it.
- The phone's drawer and Setup take it as they are (shared markup);
  `tests/js/test_sim_connection.js` pins it.

---

## 2026-10-06, night — the welcome picks the protocol (your branch welcome/protocols, merged; nothing to do)

Your b19ad50, merged into main as 20c272e after review (checked live at
1280 px: one line each, the default port dropped from the address, the fields
following the choice).

- **`POST /api/welcome/connect`** takes an optional `protocol`: `"s7plus"`,
  `"opcua"`, or `""` (as before: a bare address takes the scheme of the
  endpoint in use). Anything else is a **422**. It picks the scheme for a
  bare address (`resolve_endpoint(text, current, protocol)`); a URL is taken
  as written. The order inside is unchanged: the trial refusal, the running
  I/O check's PLC (`_refuse_if_check_elsewhere`), `_activate`.
- **S7**: a `username` sent with S7 is dropped, and an empty password keeps
  the saved PLC password (it used to be wiped on every confirm).
- **The gate**: `#gate-proto-s7plus` / `#gate-proto-opcua` radios,
  `.gate-port` spans filled from `default_ports`, `#gate-pass-label`;
  `gateProtoOf` and `gateFields` in `js/090-doors.js`.

---

## 2026-10-06, evening — the phone cleaned up (your branch phone/cleanup, merged; nothing to do)

Your a3de574, merged into main as 3dbd5a9 after review. For the record:
`#btn-menu` hidden on the phone off Live; Live's bar paddings; `.ph-sigs`
wrapping with `.ph-sig` 150 px; `.cv-actions` wrapping; `setBreakable`
(`<wbr>` after "." and "_") on the drawer's names and the Signals table's
addresses; `.ph-adv` behind `.adv-toggle` / `setPhoneAdvanced`
(`localStorage` "phone_adv", `<html data-adv="on">`); `#cv-phone` reordered,
every id kept; `tools/phone_shots.py` takes an `init` script.

---

## 2026-10-06, later — Y axes under a finger, the highlight, the selected-only sidebar, trial panes that move (shared `ui/`; check on a device)

All page-side; it reaches the phone with the next payload:

- **A finger on a Y axis** (Monitor and Analyse): each chart gets two
  `.u-axis-touch` areas over its Y axis columns (`touch-action: none`,
  placed by `placeAxisTouch`, re-placed on every `setSize`). A one-finger
  drag offsets the axis under it, a two-finger pinch zooms it - no hold any
  more. The old hold-then-drag lost to finger jitter on a real phone (the
  page's `pan-y` scroll took the move). The page still scrolls from the plot
  and the headers. **Please check on the S23/S10e**: in Monitor and in
  Analyse, drag a Y axis up and down, and pinch it.
- **Monitor's Y gestures** now find the axis column under the pointer
  (`axisKeyAt: axisColumnAt`, as Analyse) - before, they asked for a scale
  "y" the per-signal panes do not have, and did nothing.
- **Axis names**: hovering a Y axis (or a finger on it) shows `.u-axis-name`
  with the signal(s) it measures.
- **Highlight**: `.ph-flash` on a pane header readout, `.sig-flash` on a
  sidebar row (flashTrace / flashLiveSignal). The sidebar's `.sig-act`
  (●/○ acquire switch) is gone; the sidebar lists only `active` signals.
- **Review**: Combined gets the Strings strip (`mountCombinedSteps`) and
  step guides; Panes' charts move by a grip, the order kept in
  `localStorage` under `trial_order:<file>`.

---

## 2026-10-06 — a running I/O check keeps its PLC: switches refused while it runs (shared `app/` and `ui/`; show the 409's detail)

- **New 409s while an I/O check runs**, when the switch goes to another PLC
  (another protocol, host or port; a port left out is the protocol's own):
  `POST /api/connect`, `/api/welcome/connect`, `/api/sim/start`,
  `/api/sim/stop`, `/api/connections` with `connect: true`, and
  `/api/connections/connect`. The detail is *stop the I/O check before
  changing the connection*. `POST /api/profiles/load` answers *stop the I/O
  check before loading a profile* whatever the address. A reconnect to the
  same PLC passes, so does a check from before this build, and so does any
  switch when no check runs.
- **The session gains `source`** `{connection, endpoint}`: the connection and
  the address the driver dialled at Start. A file from before resumes with
  `{}`.
- **`POST /api/iocheck/start`** answers **409** during a switch. It also
  answers **409** when the connection changed (*the PLC connection changed
  while the DBs were listed*) or the link dropped (*the link to the PLC
  dropped while the DBs were listed - start again*) during the listing.
- **Over S7**, `/api/iocheck/start` with `search: "area"`,
  `/api/iocheck/scope`'s `area_error` and `POST /api/iocheck/areas` answer
  *the PLC's block list is still loading - try again in a moment* until the
  block list is complete.
- **The page's S7 / OPC UA tabs** refuse with the same words before asking
  anything while a check runs.
- **Do:** if the phone shell switches connections on its own, expect these
  409s while a check runs and show the detail. The boot test is unaffected:
  it connects before it starts its check.

---

## 2026-10-06 — the S7 driver's stop no longer hangs on Python 3.11; the slim landscape bar (shared `app/` and `ui/`; nothing to do)

All of it reaches the phone with the next payload:

- **S7, Python 3.11**: every request deadline in `app/drivers/s7plus/driver.py`
  (each read, the connect, the goodbye) is `asyncio.timeout` now, not
  `asyncio.wait_for` - on 3.11 the latter drops a cancel that lands in the
  same loop turn as the answer, so `stop()` waited for ever with the source
  lock held (every switch and start behind it). Reproduced 5 of 5 on CPython
  3.11.16 before, cancelled 5 of 5 after; an unanswered request still raises
  `TimeoutError("no answer from the PLC in ... s")`. `stop()` also cancels
  until the task is done. The same race as the OPC UA watchdog's (entry
  below). Test: `tests/py/test_s7_cancel_race.py`.
- **Phone, landscape**: `#topbar` is 44 px (+ safe area) sideways, as the
  landscape block in `css/120-phone.css` always meant - the safe-area rule
  after it set 56 px and won.
- **Picker rows**: the `.proto` chip has `order: 2`, after the name.
- `tests/py/test_bug_hunt_config.py` reads the model's fields the pydantic-1
  way too (`__fields__`), so it passes on the phone stack.

---

## 2026-10-05, night — one name per tag in the CSV and on the watch (shared `app/`; nothing to do)

- **`GET /api/watch`**: the `iocheck` block's `last.name` for an S7 area tag
  reads `TEST_NH`, not `IArea.TEST_NH`. `last.node_id` (what OK / Not OK post)
  and `last.address` (`%I12.3`) are unchanged, and no key changed.
- **The CSV's** *name* and *together with* columns, and the member names in
  *found in the DB*, drop the `IArea.` / `QArea.` / `MArea.` prefix. The
  *address* column keeps the full node path. `app/iocheck/rules.py
  display_name()` does it, as the page's `iocLabel` does.

---

## 2026-10-05, night — the Inputs tab's Left and Right: two browsers, references on the right, one label per tag (shared `app/` and `ui/`; do: ship `js/287-iocheck-tree.js`, drop the old Inputs ids)

**The page:**
- **New script `ui/js/287-iocheck-tree.js`**, loaded between 286 and 288.
  **Do:** add it wherever the phone lists the page's files. The boot test's
  284/155 checks are unchanged.
- **New `#ioinputs-view` markup.**
  - Gone: `ioi-q`, `ioi-search`, `ioi-hits`, `ioi-hits-count`, `ioi-add`,
    `ioi-add-db`, `ioi-to-db`, `ioi-to-io`, `ioi-db-cabinet-set`.
  - New: `ioi-sides`, `ioi-left`, `ioi-right`, and per side
    `ioi-{l,r}-{title,show,count,q,clear,view,results,browse,tree,foot,chosen}`,
    plus `ioi-l-all` and `ioi-r-every`.
  - Kept: `ioi-cabinet`, `ioi-list`, `ioi-list-title`, `ioi-cabinet-set`,
    `ioi-remove`, `ioi-dblist`, `ioi-dblist-title`, `ioi-db-remove`.
  - `data-side="l|r"` sits on the view. The Check toolbar gains
    `#ioc-start-note`.
  - **Do:** update anything of yours that reached for the old ids.
- **The module names `ioinputs` and `iocheck` are unchanged** (markModule),
  so the shell and the watch follow as before.
- **The phone shows one side at a time.** The side is remembered in
  localStorage `ioi-side`; the lists start closed; rows are 40 px with a
  20 px box; the node-id, type and protocol chips are hidden. Checked at
  360 px with no sideways scroll.
- **localStorage:** new keys `ioi-show-l`, `ioi-show-r` and `ioi-side`.
  `ioc-search` is no longer used.
- **Labels:** an S7 area tag shows as `TEST_NH` plus `%I12.3`. No key or node
  id changed.
- **`080-shortcuts.js`:** outside the analyzer suite only `c`, `o` and `i`
  act on a hardware keyboard.

**The server:**
- **`GET /api/iocheck/inputs` and the `iocheck_inputs` frame** gain `rev`
  (counted up on every change, starting from the boot time in ms; keep the
  highest), `areas` (the right's references), `area_total`, `area_capped` and
  `connection` (the active connection's name). `inputs` is the left only.
  `db_count` is now `len(areas)`, and `db_cabinets` comes from the
  references' `group`. `cabinets` is unchanged.
- **`POST /api/iocheck/inputs`** `{items:[{node_id,path,expand}], cabinet,
  rate_ms, side}`:
  - `side: "db"` answers **422** *this page is older than the laptop's BEGIA -
    reload it*.
  - `expand` rows carry `via` (the container's id).
  - The list holds at most 1000 rows after expansion; over that, **422** with
    the advice.
  - More than one item is read with `describe()`, one with `probe()`. Rows
    store `area` and `abs_address`; an S7 row is named by its node id.
  - New skip reasons: *already on the right*, *nothing inside it to check*.
  - It no longer resubscribes or makes buffers.
- **`POST /api/iocheck/inputs/remove`** answers **409** *<name> is in the
  running check - stop it first*. A container's id removes the rows ticked
  through it.
- **`/api/iocheck/inputs/side`** answers **410** with the reload sentence, for
  any method.
- **New `POST /api/iocheck/areas`** `{items:[{node_id,path}]}` returns
  `{added, skipped:[{node_id,why}], absorbed:[{node_id,name,into}], total,
  capped, ...payload}`, or 409 when the source moved or the link dropped.
- **New `POST /api/iocheck/areas/remove`** `{node_ids}`: the payload, plus
  `note` while a check runs. **404** when none of them is ticked.
- **New `POST /api/iocheck/areas/covered`** `{node_ids}` (at most 600):
  `{covered:{id: ref_id}, rev}`. It reads nothing from the PLC and is open in
  a read-only copy.
- **`GET /api/iocheck/scope`**: `area` is `{members, blocks, capped, refs}`
  from the references, and `area_error` is new. Over S7 there is a `batch:
  32`. `every` includes %M.
- **`POST /api/iocheck/start`**: the body is unchanged. `"area"` means the
  references, with `with_group` filtering them by `group`; over 5000 members
  it answers **422** *the ticked DBs hold more than 5000 members - untick some
  on the right*. Left rows are never candidates. A row's `area` is filled in
  at Start.
- **`config.json`**: `iocheck_areas: [AreaRef]` is new on the config and on
  every connection. Old `side: "db"` rows become references (`kind:
  "member"`, `count: 1`, cabinet kept) at start, on a profile load and as a
  connection's lists come on. An old file still loads, and unknown keys
  survive. A connection switch carries the references with the rows.
- **Do:** nothing for `tools/boot_test.py` (POST /inputs side io, then start
  every). Its scenario passes in-process on the phone's stack
  (`tests/py/test_iocheck_sim.py`).

---

## 2026-10-05, late — the OPC UA driver's stop no longer hangs on Python 3.11 (shared `app/`; nothing to do)

- **`OpcUaDriver.stop()` could wait for ever on the phone's Python 3.11.**
  It hung when a `request_resubscribe()` landed in the same turn of the event
  loop as the stop's cancel. 3.11's `asyncio.wait_for` returned normally and
  swallowed the cancel, and the watchdog ran on. The watchdog now waits with
  `asyncio.timeout`, which is right on 3.11 and later.
  `tests/py/test_opcua_watch_cancel.py` drives that exact turn, and it fails
  on 3.11 with the old code. The laptop's 3.14 was never affected.
- **Still open, in the S7 driver:** it uses `asyncio.wait_for` inside its
  poll loop (`driver.py`, the request wrapper), so a stop that lands as a
  read completes could in principle be swallowed the same way on 3.11.
  Reported to the desktop session; not changed here.

---

## 2026-10-05, late — the I/O check reads a row by where it lives: "value" rows, outputs, "moves on its own", rows read only during a check, a trial mark at Start and Stop (shared `app/` and `ui/`; nothing to do for the boot test)

All of it reaches the phone with the next payload. No route, body or frame key is removed or renamed.

- **Rows** (`session.items[]` in `GET /api/iocheck` and in `iocheck` frames)
  gain `area` (`in`, `out`, `mem`, `db`, `other`, or `""` for a row from
  before), `rate_ms`, `lo`, `hi` and `noisy`.
  - `kind` can be `"value"`: a number that is not a raw input word (a %QW, a
    %M word, a DB REAL).
  - A value row's `edges` are `[t, value, up]`, three elements like a DB
    member's. A bool's are `[t, 0|1]` and an analog row's are
    `[t, word, connected, up]`, as before.
  - A file from before resumes with `area: ""`, `noisy: false`, `lo`/`hi`
    null and `rate_ms: 10`.
  - **Do:** allow the new keys if anything parses frames strictly.
- **`config.json`:** `SignalCfg` gains `area` and `via`, both `""` by
  default. The next step fills them in. An old file loads as before, and an
  unknown key still survives a save.
- **The Inputs list is read only while a check runs, and only the rows in
  it.**
  - `AppConfig.polled()` is the signal set alone.
  - `IoCheck.watched()` adds the running check's rows at their own `rate_ms`
    (10), and its DB members at 100 ms, the DB area's included.
  - Start empties a row's old buffer, so its baseline is its first good
    reading after Start. Stop drops the buffers nothing else reads. A check
    resumed at boot reads its rows again.
  - **Do:** nothing for the boot test: it waits for `learn_until + 500`
    before its first press. Its scenario also runs in-process on the
    simulator, on the phone's stack, in `tests/py/test_iocheck_sim.py`.
    Anything that presses straight after Start must first wait for a reading
    (`baseline` not null).
- **An output's member may move first.** For a row with `area: "out"` the
  mapping looks either side, ±500 ms. So `lag_ms` and `lags` can be negative
  (the member moved first), and so can the CSV's *lag ms*.
- **`noisy` means the row moves on its own.** A row whose area is `mem`,
  `db` or `other` and that moves in the first 3 s of a check, or of its
  *Again*, gets `noisy: true`.
  - It stays in an `iocheck` frame's `rows` but **never appears in its
    `edges`**, so there is nothing to announce.
  - It has no entry in `mapping`, never joins `together` and never explains
    a member.
  - The CSV's *found in the DB* reads *moves on its own*.
- **`GET /api/watch`:** the `iocheck` block's keys are unchanged. `last`
  never picks a noisy row, which would otherwise hold the wrist for good. A
  value row's `value` is a number written like the pane header (`27648`,
  `160.4`).
- **A recording trial gets a mark** when a check's Start or Stop changes what
  the driver reads: *I/O check started - the PLC subscriptions were rebuilt,
  a gap of up to N ms*, or *I/O check stopped - ...*.
  - It also goes to the pages as an `event` frame and counts in the watch's
    `marks`.
  - Over OPC UA, N is 1000 plus the slowest recorded interval. Over S7 it is
    that interval, plus 3000 when a block has to be read first.
- **`session.aside`** (at most 200 members set aside) is sorted by name, as
  the ready panel lists them. It now holds the alphabetically first 200.
- **`ui/` (280, 284, 286):** a value row reads *Input · value*, *the PLC saw
  it change*, *QW_Speed → 27648*, *went up at …* and *3 changes*. Its
  was/now cells are wide like an analog row's. The popup's stack of rows
  still to be marked, and the panel before the first press, ignore noisy
  rows.

---

## 2026-10-05, night — browse and search take `show`; "every" takes %M; the simulator's Inputs and Outputs folders (shared `app/` and `ui/`; nothing to do yet)

All of it reaches the phone with the next payload. A page that does not ask for the new parameter gets the same answers as before.

- **`GET /api/browse?node=&show=all|io|rest`** and
  **`GET /api/search?q=&limit=&show=`**.
  - `all` is the default and unchanged. `io` keeps %I and %Q. `rest` keeps the
    data blocks, %M, the timers and counters.
  - Any other value, an empty one included, answers **422** "show must be
    all, io or rest".
  - S7 root rows and every search hit carry `area` (`in`, `out`, `mem`, `db`,
    `other`). S7 tag rows carry `type` and `abs` (`%I12.3`, or `""` for a DB
    member), and S7 tag hits carry `abs`.
  - A filtered OPC UA root lists each PLC's own folders (Inputs and Outputs,
    or Memory, Timers, Counters and the two DB folders). Each row has a
    `path` (`PLC_1.Inputs`), and with two PLCs it reads `PLC_1 › Inputs`. A
    server without the SIMATIC folders gives `[]` for `io` and its whole root
    for `rest`.
  - A filtered search counts `total` after the filter.
- **An S7 search that starts with `%` is an address.** `%I12` finds
  `%I12.0`–`%I12.7`, never `%I120.0`.
- **"Every DB" includes %M**, after the data blocks, filed under the block
  `"%M"` (never `MArea`). That holds on S7 and for an OPC UA server's Memory
  folder. `/api/iocheck/scope`'s `every` counts can grow.
- **The simulator.** The cabinet's `DI_01..16` and `AI_01..04` now sit in
  **SIM_EAF > Inputs**, with their node ids unchanged
  (`ns=3;s="DB_Cabinet"."DI_01"`), so saved lists, the press route and the
  strip work as before. New: `FB_Cabinet.cmd_01..04` and **SIM_EAF > Outputs >
  DO_01..04** (`ns=3;s=DO_01`), which follow their command one cycle
  (100 ms) later; `tools/sim_cabinet.py --command N` sets a command. "Every
  DB" on the simulator no longer lists the cabinet's inputs, and it gains
  the four commands. **Do:** the boot test's I/O check scenario is unchanged;
  only the member count it prints moves.
- **Driver calls the next I/O check routes will use** (no route uses them
  yet): `db_members(cap, roots=[...])` with `per_root`,
  `area_covers(refs, ids)` and `describe(ids)`.
- **`ui/js/040-picker.js`**: the row functions take an owner object, the
  analyzer's `PICK` by default, and the analyzer's requests are unchanged.
  New helpers: `browseUrl`, `searchUrl`, `drawHits`, `searchFootText`.
- The guards `_probe_source`, `_refuse_mid_switch` and
  `_refuse_if_source_moved` now live in `app/routes/common.py`, and
  `routes/signals.py` re-exports them.

---

## 2026-10-05, evening — the I/O check as the canvas draws it: on the phone the popup is the Check screen (shared `ui/`, `app/iocheck/`; look at it on the phone)

All of it reaches the phone with the next payload. There is no new script and no new route.

- **The popup is a sheet on the phone** (`ui/css/155-iocheck-popup.css`). It
  is fixed between the top bar and the bottom tabs, 56 px each way upright,
  with the tabs at 40 px on its side, plus `env(safe-area-inset-*)`. On its
  side the top bar measures 56 px too, because the safe-area rule in
  `120-phone.css` outranks its 44 px landscape rule. A card holds the input
  over the member, the search in one line, and the earlier stack. The marks
  sit under it: the suggested one full width at 56 px, the others at 52 px,
  held at the foot of the sheet when the card is long. Small mode (−) is a
  floating card over the table. **Do:** if the shell changes the bar or tab
  heights, or starts drawing under the status bar, the sheet's insets must
  follow. Check it once on the phone, upright and on its side.
- **The I/O module hides `#time-controls`** in the phone's top bar. The
  Inputs tab's icon is a framed list (`120-phone.css`,
  `.mod[data-mod="ioinputs"]`).
- **The module switch** (`#suite`, the AN | I/O pair) is `role="group"`, with
  `type="button"` and `aria-pressed` on both buttons, and `setSuite` keeps
  `aria-pressed` current. Nothing to do unless the shell finds it by role.
  The module names `iocheck` and `ioinputs` are unchanged.
- **Frames:** the session's `search`, in `iocheck` frames, gains `learn_ms`
  and `block_names` (the first 24 DB names, sorted). A file from before
  resumes with `0` and `[]`. **Do:** allow both if anything parses frames
  with a strict schema.
- **Marks:** *OK all found*, and *Skip* on two inputs pressed together, post
  `POST /api/iocheck/mark` once per input, one after another, with the same
  body as before.

---

## 2026-10-05, later — the S7 / OPC UA tabs switch the connection; a `connections` frame after every switch (shared `app/` and `ui/`; nothing to do)

All of it reaches the phone with the next payload:

- **The S7 / OPC UA tabs** now sit in the picker's search bar, the I/O
  check's search bar and the Signals toolbar, and they **switch the
  connection**: `POST /api/connections/connect` to this PLC's saved
  connection over the other protocol (same host), or `POST /api/connections`
  with `connect: true` to save one for the same host first. Both after a
  confirm. The Signals table's protocol *filter* from the entry below is
  gone - the list is always the active connection's own.
- **Every switch sends a `connections` frame** (after the source lock is let
  go): `/api/connections/connect`, `/api/welcome/connect` and
  save-and-connect. Only a save did before, so a page kept marking the old
  connection as live. The page that asked also applies the answer at once.
- **A page event**, `begia-source-changed` on `window`, when the status's
  protocol or endpoint changes: the picker's search and the I/O check's
  hits are cleared, as an address found over one protocol is none over the
  other.
- The strip over the charts is called **Strings** (the owner's word).
- **A connect to a PLC switches the simulator off** (`/api/connect` to a
  non-simulator address, and every switch through a saved connection):
  `sim.enabled` false, `sim.prev_endpoint` empty, its server stopped - a
  restart comes back on the PLC, not the simulator. `GET /api/sim/cabinet`
  answers `running: false` unless the driver is reading the simulator.

---

## 2026-10-05 — step texts on the time axis, S7 strings, types, protocol tabs (shared `app/` and `ui/`; run the boot test)

All of it reaches the phone with the next payload. What it can see:

- **A new page script**, `ui/js/185-steps.js`, loaded from `index.html`
  right after `180-panes.js`. `tools/boot_test.py` reads the list from
  `index.html`; run it on the payload.
- **Frames**: `init` gains `text_backfill` - `{node_id: [[t_ms, text, good],
  ...]}`, what each text signal said over the backfill's look backwards,
  oldest first, the change in force when it begins included (capped at
  20 000 changes across all signals). `data` frames gain `text_log` - every
  change since the last push, same shape - beside `texts` (still the latest
  only). The shared page draws them; nothing else needs to read them.
- **The page**: a *Strings* strip (lanes, like the digital ones) over the
  charts when there are text signals; on a phone its header is just its
  name and *in charts*, as for a digital strip. Step lines through the
  charts and step rows in their readout. The Signals table has S7 / OPC UA /
  All tabs, on their own row on a phone. A trial's digital lanes draw in
  Review (they were -2 px high).
- **Routes**: `GET /api/diag/texts` (gated like every other route) - what
  the S7 CPU last answered for each text tag. The block, import and preset
  adds store `dtype`; `GET /api/signals` may save the configuration once
  when the driver reports types it did not have.
- **S7**: a text tag is read in a request of its own, at most every 100 ms.
  The hub never stamps a text change earlier than the one before it.

---

## 2026-10-04 — the bug hunt's remaining defects (shared `app/` and `ui/`; one thing done on your side)

All of it reaches the phone with the next payload. What it can see:

- **Configuration**: the stored models keep unknown keys (a `Stored` base,
  `class Config: extra = "allow"` on v1) - your `keep_unknown_check.py`
  passed 15/15 on the phone venv. `app.main` can raise
  `app.config.StartupError` at import when the data folder cannot be made or
  written, or config.json cannot be opened; your `2662a6f` (boot.py, not yet
  pushed) treats it as the data folder's problem, not the payload's.
- **Events**: the recorder writes "recording degraded" / "samples lost" /
  "recording resumed" itself (resumed after 5 s of landed flushes), and
  every mark written to a running trial is sent as `{"type": "event"}`;
  the `init` frame gains `recording_events` (the running trial's marks from
  its file). The shared page handles both.
- **Exports**: CSV preamble lines are raw `#` lines; a quote, apostrophe or
  line break as the separator is a 422; the zone line is reworded.
- **S7**: more types decode (S5TIME, DATE_AND_TIME, LDT, TIME_OF_DAY,
  WCHAR, LTOD); a type that cannot is listed in `unsubscribed` and refused
  by the Start checks.
- **Routes**: PUT `/api/trigger` drops unknown body keys and merges into the
  stored trigger; GET `/api/trials` runs off the event loop.

---

## 2026-10-04 — trials start only on evidence they can stand behind (shared `app/` and `ui/`; nothing to do)

The phone runs the same `app/` from the payload, so all of this reaches it
with the next one. What it can see:

- **The trigger frame** gains `refused` (the reason a fire did not start a
  trial, `""` when none) and `refused_ms`. The shared page toasts each
  refusal once and keeps the reason under the chip while armed. A trigger
  fire now passes the Start button's checks (`start_checks()` in
  `app/routes/recording.py`): every signal missing, a refused signal, under
  100 MB free, not connected - including a UDP trigger while the PLC link
  is down, which used to start a trial of flat PLC columns.
- **New 409s.** `POST /api/trial/start` while the PLC source is being
  changed (*the PLC connection is being changed - start the trial when it is
  done*); the signal adds (`/api/signals`, `/bulk`, `/import`, `/preset`,
  `/repoint`) and `POST /api/iocheck/inputs` when a switch is under way or
  the source changed (or a trial started) while they probed - nothing is
  added, retry. A negative pre-trigger with no PLC now answers 422 before
  the 409.
- **423 from a refused copy**: a BEGIA that is the second copy on its data
  folder answers 423 with a sentence to every non-GET `/api/*` except
  `/api/login`, `/api/logout`, `/api/path/check` and `/api/welcome/skip`.
  On the phone that only happens if the shell ever runs two recorders on
  one `TRIALREC_DATA_DIR`. `config_warnings()` can carry a `LOCK_WARNING`
  where the folder cannot be locked at all.
- **The Signals table at 320 px**: under 400 px the pane select gets the
  width left after the tick, the address and the delete button, and the
  add-signals row wraps (`ui/css/120-phone.css`) - the overflow you measured.
- **`/api/watch`** carries the `iocheck` block when a check exists (your
  `1ab0a7c`), and discovery answers again (your `f672aab`); both are on main
  under this entry and in the next exe and payload.

---

## 2026-10-03 — the I/O check finds the DB member by its pattern; the CPU's %I address (shared `ui/`, `app/`; the payload and a config field)

- **The popup is new** (`ui/js/284-iocheck-popup.js`, `ui/css/155-iocheck-popup.css`): an
  input that moves opens a panel that stays until the next one - the input's
  name, symbol and CPU address, what it did, the DB member **found** for it
  (no list, no pairing: every DB is watched and what moves with both edges
  of the input is named), the lag, the search in three numbers, the
  evidence lanes, and the marks. On the phone (`data-layout="phone"`) it is
  the full width above the bottom tabs and the marks are a sticky row under
  the thumb (52 px). Enter / Esc are wired for the laptop only (a hardware
  keyboard); nothing there for a phone to do.
- **One edge is not a pattern**: after the first edge the popup waits for
  the edge back and names nobody; a member is named only after it followed a
  rising and a falling edge.
- **New route** `GET /api/iocheck/scope`; `POST /api/iocheck/start` takes
  `search: every|area|none` (`with_group` alone still works and means
  `area`). Socket frames of type `iocheck` carry `search` and `aside` beside
  `mapping` when the search moves; `session.members` in a full frame is only
  the members still searched that moved - the file keeps them all.
- **Config:** `SignalCfg.abs_address` (string, default `""`) - the absolute
  address the CPU gives over S7comm-plus (`%I12.3`). Old configs load without
  it. **Do:** if the phone shell parses `config.json` or the signal payload
  with a strict schema, allow the field; nothing else changes.
- **The module is restructured** the way BEGIA was: `ui/js/280-iocheck.js`
  is five scripts, `280-iocheck-words.js`, `282-iocheck-state.js`,
  `284-iocheck-popup.js`, `286-iocheck-check.js`, `288-iocheck-inputs.js`,
  loaded last from `index.html`; the popup's styles are
  `ui/css/155-iocheck-popup.css`, linked after `150-iocheck.css` in
  `index.html` **and `boot.html`**. On the server `app/iocheck.py` is the
  package `app/iocheck/` and its routes are three modules - nothing the phone
  calls changed. **Do:** nothing if the payload carries `ui/` whole (it does:
  `tools/make_payload.py` walks the folders); if anything of yours names
  `280-iocheck.js`, name the five.

---

## 2026-10-03 — stopping a trial runs off the event loop (shared `app/` and `ui/`; nothing to do)

The phone runs the same recorder from the payload, so this reaches it with
the next one. What changed at the edges:

- The `recording` frame carries `stopping` (bool): true from the moment Stop
  is pressed until the file is sealed, with `active` still the trial. The
  `init` frame carries `recording_stopping` for a page that connects
  meanwhile. The shared page shows *Stopping…* and disables Stop, Mark and
  the quick marks; nothing in the shell needs to change.
- `POST /api/trial/stop` answers when the trial is sealed - seconds on a
  long trial - but the service keeps streaming meanwhile. Three new 409s:
  a second stop (*the trial is already being stopped*), a mark
  (*the trial is being stopped*) and a start (*the last trial is still being
  stopped - try again in a moment*) while one runs.
- The final `recording` frame (active null) now comes from the recorder's
  after-stop hook, for every stop - the operator's, the trigger's, the
  shutdown's - so it arrives once per stop.
- A trial the stop could not fold its -wal into (something held the file
  open for the whole wait) is stopped but left unsealed, and the stop
  record says why in `seal_error`.

---

## 2026-10-03 — `ui/style.css` is `ui/css/*.css` (shared `ui/`; nothing to do unless you name the file)

- The stylesheet is 15 files, `ui/css/010-base.css` … `150-iocheck.css` (the
  I/O check's blocks, gathered; they shared no selector with what sat
  between them), linked
  in that order from `index.html` **and `boot.html`** (the boot page draws the
  splash with them). Cut at the sheet's own banners, nothing moved: one
  cascade, a later file wins a tie as a later rule did. The payload carries
  the folder; `OwnUi.response` serves any path under the slot's `ui/`.
- If anything of yours names `ui/style.css` (a grep, a test, a doc), it means
  `ui/css/*.css` now; the desktop tests read it through
  `require("./lib/ui").cssSource()` (joined in `index.html`'s order).
- A rule you add goes in the file it belongs to, but never before a rule it
  must beat: `100-ui-pass` and `140-late` are late on purpose.

---

## 2026-10-01 — the I/O check tab (on main since 2026-10-03; shared `ui/`, new routes)

A loop-check list for digital inputs: the ticked bool signals are scanned for
edges from the moment the check starts, each change is named as it arrives,
rows get OK / not OK / skipped. `docs/IOCHECK.md` is the brief.
It is on main now (merged 2026-10-03, after the restructure below), so this
reaches you with the next payload:

- A new tab, `data-mod="iocheck"`, between Signals and Setup, **shown on the
  phone too** (the field end is who needs it); its phone tab icon sits with
  the others in `style.css`. `markModule` sets `data-mod="iocheck"` on the
  root like any module; the view `#iocheck-view` replaces the chart area the
  way Signals does.
- A new file `ui/js/280-iocheck.js`, the last of the page's scripts (after
  `js/270-boot.js`; it is in the `<script>` list like the others). It is in
  the payload if the payload carries all of `ui/` (`tools/make_payload.py`
  zips the directory); say if your shell lists files by name instead.
- New routes `GET /api/iocheck`, `POST /api/iocheck/{start,stop,mark,reset}`,
  `GET /api/iocheck/export.csv`, all behind sign-in and licence - the
  phone's own BEGIA is loopback and never asked. A new socket frame
  `type: "iocheck"` (and `iocheck_inputs`), handed by `js/020-api.js` to
  `js/280-iocheck.js` as a `begia-iocheck` (`begia-iocheck-inputs`) window
  event. Later entries on the branch added the module switch left of the
  eye (`#suite`; the root carries `data-suite`), the Inputs tab
  (`data-mod="ioinputs"`, `#ioinputs-view`), the routes under
  `/api/iocheck/inputs*` and `/api/sim/cabinet*` - all in `docs/IOCHECK.md`.
- On a change the page calls `navigator.vibrate(120)`, guarded: without the
  VIBRATE permission in the shell nothing happens. Add it if you want the
  buzz in the field end's hand.
---

## 2026-10-03 — the restructure: `app/` is packages, `ui/app.js` is `ui/js/*.js` (shared `app/` and `ui/`; one thing to do)

- `ui/app.js` is gone. The page's code is `ui/js/010-core.js` … `270-boot.js`,
  classic scripts `index.html` loads in order (the number is the order; one
  global scope; the split cuts at the section banners, nothing moved, two
  spots guarded for the load order). The payload carries the folder as it
  carries `ui/` (`tools/make_payload.py` walks it), and `OwnUi.response`
  serves any path under the slot's `ui/`, so companion mode draws the new
  page unchanged.
- **Do:** `tools/boot_test.py` asserts `b"app.js" in page`; make it
  `b"js/010-core.js"`. *Done for you on a branch:* `restructure/desktop-ui-split`
  (`ff810b9`) in Begia-Mobile has that fix plus the comments in
  `MainActivity.kt`, `OwnUi.kt`, both `colors.xml` and `design/s23` that
  named `ui/app.js` / `ui/style.css`; your 27 tests pass on it. Comments and
  the test only, no Kotlin code - merge it when you next build. Anything else of yours that names `ui/app.js` (a
  grep, a doc, a test) means `ui/js/*.js` now. The desktop JS tests read
  the scripts through `tests/lib/ui.js` (`appSource()` joins them in
  `index.html`'s order) if you want the same.
- `app/` is packages now (phases 1-4 of `docs/RESTRUCTURE-PLAN.md`):
  `app/recording/`, `app/drivers/` (`opcua.py`, `s7plus/`, `udp.py`),
  `app/access/`, `app/net/`, `app/sim/`, and `main.py` split into
  `state.py`, `push.py`, `gates.py`, `serve.py` and `routes/*`. Every old
  name (`app.recorder`, `app.s7plus`, `app.driver`, `app.licence`,
  `app.discover`, `app.main.X` …) still imports and forwards reads *and*
  writes, so the phone's `app.main` boot and anything that patches through
  an old name keep working. The payload ships the packages as bytecode as
  before; `app/main.pyc` is still the entry. The map: `docs/ARCHITECTURE.md`.

---

## 2026-10-03 — protocol badges and protocol-specific login fields (shared `ui/`; nothing to do)

- `_signals_payload` carries `proto` (`s7plus` | `opcua` | `udp`, from the
  node id) and the status frame carries `protocol` (the driver that is on);
  the shared page shows S7 / UA / UDP beside every signal (`protoOf`,
  `protoChip`, `.proto` styles).
- The Setup form (`#cv-user-row`, `#cv-pass-label`) and the welcome door
  hide the User field for S7 and call the password *PLC password*; the S7
  driver sends a legitimation only when a password is set. If your shell
  fills the welcome door itself, follow the same rule.

---

## 2026-10-02 — `POST /api/path/check` and a *Check the path* button in Setup (shared `ui/`; nothing to do)

`app/pathcheck.py`: the steps to the PLC - route, ping (advisory), port,
session, and for S7 the type-information read - as one JSON answer
`{"ok", "protocol", "host", "port", "took_ms", "steps": [{"step", "ok":
true|false|null, "took_ms", "text", "hint"}]}`, stopping at the first hard
failure. Behind sign-in and licence. The shared Setup form (`#cv-check`,
`#cv-path`, `pathCheckLines`) posts the typed address and login; the phone
runs it against its own path to the PLC like the laptop does (the ping
step shells out to `ping`, which exists on Android; if it does not on a
build, the step says "ping could not be run here" and the check goes on).

---

## 2026-10-02 — the laptop answers "BEGIA?" on UDP 4858: build the phone half

**Your side to build:** a *Find the laptop* action on the Setup screen (and,
if you like, a quiet search when the screen opens). The laptop side is on
main (`app/discover.py`, started from the lifespan; `AppConfig.discovery`,
default true).

The protocol, one datagram each way:

- The phone sends the six bytes `BEGIA?` (or `{"begia":"probe"}`) by UDP to
  port **4858**, to the subnet broadcast address (and/or 255.255.255.255;
  on Android, `WifiManager.MulticastLock` is not needed for a broadcast
  *send*, but some phones need it to *receive* the unicast reply - test on
  the plant phone). Collect replies for about a second; send again if none.
- Every BEGIA that hears it answers the sender, unicast, with one JSON
  datagram:

      {"begia": 1, "name": "TEST-LAPTOP", "build": "v0.9-82-g...",
       "https": ["https://192.168.20.120:8443", "https://192.168.70.135:8443"],
       "port": 8443, "licensed": true, "auth": "set" | "unset"}

  `https` is the same list the Options page shows (every non-loopback
  address, HTTPS port included); prefer the one on the phone's own subnet.
  `licensed` false means the exe's door is up (it still answers); `auth`
  "unset" means no app password is set yet - say so before the operator
  tries to sign in, since nothing from the network gets in until it is.
- The reply's source address is the laptop; `https` carries it already, so
  nothing needs resolving.

`GET /api/hosting` (signed in) carries `discovery` (bool) and
`discovery_port`, for the Options page. `tests/test_discover.py` has a
real-socket round trip you can mirror. Nothing else moved.

---

## 2026-10-02 — text signals are recorded into trials (`trial_data` payload, CSV, shared `ui/` viewer)

Follow-up to the Text category: a trial now records its text signals, so
`/api/trial/start` no longer leaves them out, and:

- The trial file has a `texts (signal_id, t_ms, value, good)` table and
  `signals.is_text`; `Recorder.flush` writes a row per change from the hub's
  `text_log` (`hub.texts_since`), and the start writes the value the string
  had then.
- `GET /api/trials/{fname}/data` carries `texts: {signal_id: [[t_ms, value,
  good], ...]}` and `signals[].is_text`; a text signal has no `series` and
  no `stats` entry. A trial from before has `texts: {}`.
- The CSV has one column per text signal after the numeric ones (header =
  the name, no unit), last-value-hold, empty while the read was bad; the
  `# signal:` preamble line says `is_text=1`.
- Shared `ui/app.js`: the viewer draws no pane for a text signal, marks its
  changes on the charts (`textChanges`, also in the trial analysis), counts
  them in the info line (`textNote`), and the report has a "Text signals"
  table (`REPORT_T.*.texts/value`). If your shell renders trial data itself,
  skip `is_text` signals when drawing.

`tests/test_text_record.py`, `tests/test_text_record.js`.

---

## 2026-10-01 — the licence: a grace period, `GET /api/licence/request`, a door button (nothing to do)

The phone is not licensed, so none of this reaches it in practice; for
completeness, since the routes and the shared `ui/` moved:

- `GET /api/licence/request` (open, like `/api/licence`) answers a JSON
  download `licence-request-<code>.json` - the machine code, the computer's
  name, the build; nothing secret. The licence door (`#lic-request`, shared
  `index.html`) links to it.
- `app/licence.py`: an expired licence verifies for `GRACE_DAYS` (14) more
  days; `status()` then carries `grace_days_left` and a `warning` with the
  day it stops. The 402/4402 gate is unchanged otherwise.
- `tools/licence.py`: `issue --request FILE`, `backup`, `restore`.

---

## 2026-10-01 — a stopped trial's CSV goes into Trials_DDMMYY (shared `ui/`, a new socket frame)

Every stop - `/api/trial/stop`, the trigger, the shutdown - now writes the
trial's CSV (and the `.dat` where iba's library exists, never on the phone)
into `<base>/Trials_DDMMYY/` (`app/recorder.py` `dated_export_dir`,
`auto_export`; `Recorder.on_stopped` is the hook), in a worker thread after
the stop has answered, and then sends one socket frame:

    {"type": "exported", "file": "<trial>.db", "dir": "<abs path>",
     "folder": "Trials_011026", "csv": "<name>.csv" | null, "dat": ... | null,
     "errors": [..]}

The shared `ui/app.js` toasts it (`exportedText`). On the phone the base is
the app's own data directory, so the folder lands there; if your shell lists
or shares trial files, the CSV is now in `Trials_DDMMYY/`, not only under
`trials/exports/` on demand. `AppConfig.auto_export` (default true) switches
it off. `tests/test_auto_export.py`, `tests/test_auto_export.js`.

---

## 2026-10-01 — Text signals: STRING tags are read and shown (shared `ui/`, `data`/`init` frames, `SignalCfg`)

A third signal category, Text, for STRING/WSTRING (S7) and String (OPC UA)
tags; in your payload if the phone acquires. Nothing to do unless your shell
reads `signals` or the socket frames itself:

- `SignalCfg` carries `is_text` (bool). A text signal has `pane: -1`, is
  never charted, never recorded (`/api/record/start` leaves it out), never
  a trigger signal. Anything that filters on `!is_bool` to mean "analog"
  must also exclude `is_text`.
- The `init` frame carries `texts: {node_id: [changed_ms, text, good]}` for
  every text signal with a value; the `data` frame carries the same map for
  the ones that changed since the last frame, beside `series` (which is now
  always present, possibly `{}`). A text is sent on change only: a string
  that does not change is not stale.
- `POST /api/signals` (and bulk, import, preset, re-point) accept a string
  tag now - the probe answers `is_text: true` and the value as a string -
  where it used to answer 422 "not a recordable scalar".
- Shared `ui/`: a `Text` button in `#sig-kind`, `#text-panel` above the panes
  in `#chart-scroll` (built by `renderTextPanel`), a `Text` tile in the
  sidebar for the text rows (no swatch, no L/R, not draggable).
- The simulator has `"DB_SlagDoor"."Paso_Texto"` (follows the step text) and
  `"DB_SlagDoor"."Receta"` (constant), for trying it.

`tests/test_text_signals.py`, `tests/test_text_signals.js`.

---

## 2026-10-01 — the payload share: 15 or 30 minutes, or until BEGIA closes (`/api/payload/*`, shared `ui/`)

The laptop's Options → *Phones on the WiFi* row now asks how long to share:
15 min, 30 min, or until BEGIA closes. What reaches you:

- `GET /api/payload/info` carries `until_closed` (bool). While it is true,
  `shared` is true and `shared_until` is **null** - there is no time to give.
  Until now `shared_until` was null only when nothing was shared, so if your
  shell reads it, test `shared` for "is it shared", never `shared_until`.
- `POST /api/payload/share` takes `{"until_closed": true}` as well as
  `{"minutes": n}` (still 1 to 120); its answer carries `until_closed`, and
  `seconds` is null for the open-ended share. Still loopback only.
- The code and the five-wrong rule hold for an open-ended window as for a
  timed one. The window lives in the laptop's memory: when BEGIA closes there,
  it is gone.
- The 403 for a fetch with nothing shared now says "Options > Phones on the
  WiFi > Share" (it said "Options > Share the payload with phones") - the row
  and the button as they read on the laptop. If you show the server's
  `detail`, nothing to do; if you wrote your own words, use these.
- Shared `ui/`: the Setup card's laptop line (`laptopOffer`) says "shared
  until BEGIA closes on the laptop" for the open-ended share, and its
  not-shared hint names the same row and button.

`tests/test_payload_share.py`, `tests/test_share_choice.js`.

---

## 2026-09-30 — `app/winconsole.py`: QuickEdit off for the exe's console (nothing to do)

New module, imported first by `trial_recorder.py` and at the start of
`run()`. It switches Windows' console QuickEdit off - a click in the console
used to freeze the whole program, because the log writes from the event-loop
thread - and restores it at exit. It is a no-op off Windows (`sys.platform`)
and without a console, so on the phone it does nothing.
`tests/test_winconsole.py`.

---

## 2026-09-30 — the S7comm-plus driver reconnects in seconds (`app/s7plus.py`; nothing to do)

In your payload if the phone acquires. What changed, in case you read the
driver or its state:

- Every request the S7 client sends has a deadline (`deadline_requests`):
  2 s while polling, 3 s to connect, 20 s while the index loads. An
  unanswered request closes the socket, so the queue behind it fails at once.
- Link errors (`is_link_error`: any OSError, EOFError, the library's
  S7ConnectionError) re-raise into the reconnect instead of being counted
  against a tag, and no longer switch batched reads off.
- Retries after a link error: 0.25 s, 0.5 s, then every 1 s
  (`LINK_RETRY_S`); a wait also ends early when the route to the PLC changes
  (`route_source`, a UDP-connect route lookup, nothing sent). Other failures
  still back off to 30 s.
- `status.index.state` can now be `"building"` while `state` is
  `"connected"`: the configured signals' blocks are indexed before polling
  starts and the rest in the background (`_index_rest`), for about two
  seconds on the plant CPU. The UI already shows it as "indexing PLC… N
  blocks" beside a connected chip; if your phone layout hides the browse
  tree until the index is ready, it is ready slightly later than connected.

`tests/test_reconnect.py`.

---

## 2026-09-29 — the trigger's stop clause shows its number only where it means something (shared `ui/`; nothing to do)

The trigger sentence used one seconds box for every stop mode, shown right
after the mode: "Stop when [30] s when [signal]" and "Stop manually [30] s".
The engine reads that number as the duration under *after*, as a cap under
*when* (the trial stops on the condition, or after that many seconds at
most; 0 = no limit), and not at all under *manually*. Now:

- *after*: `Stop [after] [30] s.` - the box is `#trig-duration` in
  `#trig-dur-bit`.
- *when*: `Stop [when] [signal] [drops below] [0], or after [30] s at most.`
  - the cap is a second box, `#trig-maxdur`, after the condition; the
  repeated word "when" inside the condition is gone.
- *manually*: `Stop [manually].` - neither box.

Both boxes carry the one `duration_s` and are kept equal as you type;
`syncStopMode()` decides what shows, from both `fillTriggerCfg()` and
`pushTriggerCfg()`, and `collectTriggerCfg()` reads the box on screen. The
read-back under the sentence now says the cap too ("until X drops below 0,
or for 30 s at most" / "with no time limit"). The stop value and its comma
are one `.trig-bit`. `tests/test_trigger_stop.js`.

---

## 2026-09-28 — a saved theme the build does not offer opens as Victus Blue (shared `ui/`; replaces `7fe9c67`'s fallback)

`7fe9c67` kept a saved house-palette choice by matching the palette's old
id - and that id is the old company's name, which the product no longer
writes anywhere (the entry below). The rule is generic now and does the
same thing: in `app.js`, a saved theme id not in `THEMES` opens as
`victus`; `boot.html` carries the same list and the same rule for the id
the shell hands it. No theme id other than the house palette's has ever
been dropped, so that is the only id the rule meets.
`tests/test_theme_ids.js` keeps the two lists equal and runs both.

Please keep the old company name out of code, comments, tests and commit
messages; `7fe9c67`'s message names it.

---

## 2026-09-28 — the vendor is MG Victus, and no other company is named (ACTION for the shell)

The product names **MG Victus** as its vendor and licensor, and no other
company - not in code, strings, ids, docs, tests or commit messages. The
desktop side is done: the licence door says to send the machine code to
MG Victus, the house theme is **Victus Blue**, the report footer reads
`BEGIA · MG Victus`, new HTTPS certificates carry `O=MG Victus`, and the
licence on the build laptop is issued to MG Victus.

What moved in shared files, so you can follow it:

- **The house theme's id is `victus`** (`THEMES`, `THEME_META`,
  `THEME_DEFS`, `:root[data-theme="victus"]`, the colour-blind-safe list).
  A WebView that saved the old id falls back to the default theme once;
  if your boot page (`noteLook`) keeps a theme id of its own, it gets
  `victus` from the page from now on.
- The brand file is `ui/brand/colour/wave-victus.svg` (renamed; its
  internal ids too). Nothing in `ui/` links it.
- The simulator's OPC UA namespace URI is `urn:begia:sim:slagdoor`. Its
  index is unchanged (`ns=2`), so saved simulator signals still resolve.
- `tools/payload_keys.py` labels a new key `mg-victus` by default.

**ACTION - the shell still carries the old company name:**

1. Your `applicationId`, `namespace` and Kotlin package use it as the
   segment after `com.`. Rename that segment to `mgvictus`
   (`com.mgvictus.begia`), moving the source folders to match. **A new
   applicationId installs as a new app**: the old one must be uninstalled,
   and its installed payload slots, policy and paired watch do not carry
   over - the Wear app's applicationId has to change in the same release
   or the Data Layer link breaks.
2. `runtime/begia_shell/trust.py` labels key `41f1f2855a0c4667` with the
   old name followed by `-dev`; make it `mg-victus-dev`. The key and its id
   do not change, so signed payloads still verify.
3. `boot-test-data/slots/` holds a payload unpacked from an older build and
   carries the old name in its `ui/`; regenerate it from a current payload
   or delete it.
4. `docs/FROM-DESKTOP.md` is fixed by this mirror.

The old plant password contained the name too; it was quoted in two places
in this file and is not any more. It still has to be rotated on the PLC.

---

## 2026-09-28 — Options: an Access card, a checkbox that is a box (shared `ui/`; nothing to do)

The sign-in, licence and phone-sharing rows left the Display card for a card
of their own, **Access** (`#ov-access`, `ov-desktop`, so not on a phone),
each row a sentence over its control (`.ov-row.ov-top` + `.ov-stack`,
`.ov-says` for the sentence in the interface face). The welcome animation's
note is back under the welcome animation. Every id is unchanged
(`auth-row`, `auth-says`, `auth-new`, `btn-auth-set`, `btn-auth-out`,
`lic-row`, `lic-says`, `btn-lic-door`, `btn-share-payload`,
`share-payload-says`), so `paintAuth()`, `paintLicence()` and the share
button's `paint()` are untouched.

One rule to know about: `.ov-chk input[type="checkbox"] { width: auto;
height: auto; min-height: 0 }`. The global `input { width: 100% }` reached
the Options checkboxes and made each one fill its value column, with its
label text pushed outside the card one word a line; if your phone Options
view has a checkbox in an `.ov-chk`, it is fixed there too. The Options grid
is `max-width: 1800px` now (five cards in one row at 1920), and the This
machine card wraps with `overflow-wrap: anywhere` instead of `break-all`.

---

## 2026-09-28 — a DAT link beside CSV: an iba .dat through iba's library (nothing to do; the link is muted on the phone)

Every trial row has a **DAT** link now (`ui/app.js` `datLink()`), for an
iba `.dat` file ibaAnalyzer opens: `GET /api/trials/{file}/export.dat?grid_ms=`.
The file is written by iba's own ibaFiles COM library (`app/ibadat.py`),
because the format is iba's own; where the library is not installed the
route answers 501 with what to install, and the page asks
`GET /api/export/formats` once at boot and shows the link **greyed with that
reason on its tooltip**.

On the phone `available()` says *"iba .dat export runs on Windows, through
iba's ibaFiles library"*, so the link is muted there and that is the tooltip.
`app/ibadat.py` imports pywin32 only inside `available()` / the writer, under
a try, so the payload's bytecode runs on the phone as before. Nothing to do
unless you want the DAT word gone from the phone's rows - `.tlink.muted` is
the class, `ov-desktop`-style hiding would be yours.

---

## 2026-09-28 — the API asks a stranger to sign in (loopback never; nothing for the phone to do, two things to know)

`app/main.py` now refuses any `/api/*` request from anywhere but the
machine it runs on unless it carries a session cookie, and the socket does
the same: one `{"type": "auth"}` frame, then close 4401. The password is set
on the laptop (Options, *App password*; `PUT /api/auth/password`, loopback
only, no old password asked), signed in
with `POST /api/login` (`{username, password, remember}` → cookie
`begia_session`, HttpOnly, SameSite=Lax, Secure over HTTPS), and asked about
with `GET /api/auth` (`{enabled, required, user, username}`). Until a
password is set nothing from the network gets in. `app/auth.py`, README
*Signing in from another machine*.

**The phone is never asked**: its page talks to the phone's own server on
loopback, and `required` is false there - no door, and the `#auth-row` in
Options is `ov-desktop`. The phone's relay reads `/api/watch` on loopback:
exempt.

Two things to know:

- **If the shell ever calls the laptop's API over the network** for anything
  but `/api/payload` and `/api/payload/info` (both open, with the pairing
  code), it would get 401 and need a session. Today it does not.
- **A laptop that upgrades to this build has no app password yet**, so an
  HMI panel or a second laptop that used to open the page over HTTPS now
  gets the sign-in door saying to set one on the laptop. That is the
  feature; say so if anyone asks why the panel stopped.

Shared `ui/` additions, all inert on loopback: `#auth-overlay`/`#auth-door`
(next to the licence door), `authDoor()` in `app.js`, and the row + note in
Options.

---

## 2026-09-28 — the packaged exe runs under a machine-bound licence (nothing for the phone to do, one thing to know)

`BEGIA.exe` now runs for the machine its `licence.json` names: an Ed25519
signature by the vendor's key over `{product, customer, machine, issued,
expires}`, checked against this machine's code (base32 of the Windows
MachineGuid, `XXXX-XXXX-XXXX-XXXX-XXXX`). Without it the exe serves the page
and refuses the API with 402; the page shows a licence door with the code to
send and takes the file. `app/licence.py`, `tools/licence.py`, README *The
licence*.

**The phone is not asked.** `licence.required()` is `sys.frozen` - the
packaged exe - so the same `app/main.py` running under your shell answers
`required: false` and gates nothing. Deliberately: a phone gets its program
only from a licensed laptop, with the pairing code, and a phone-side licence
would be the shell's to check against an Android id, not this module's. If a
site ever wants that, the public key and the verify function are in
`app/licence.py` (`verify(doc, machine)`), and `tools/licence.py issue` can
sign a licence for any code you hand it.

Things that are now in the shared files and harmless on the phone:

- `GET /api/licence` answers `{required: false, ok: true, ...}` on the phone;
  `status.licence` carries the same; a `{"type": "licence"}` socket frame is
  only ever sent by an unlicensed exe. The page's `licenceDoor()` hides the
  Options row and the door when `required` is false.
- `#lic-overlay` / `#lic-door` are in `index.html` outside `#splash`
  (`.lic-overlay`, z-index 1100), hidden. `#lic-row` in Options is
  `ov-desktop` and hidden until an exe says it is required.
- `BEGIA_LICENCE_REQUIRED=1` makes a source run ask too - do not set it on
  the phone unless you want the door.

---

## 2026-09-28 — the payload fetch needs a pairing code; the payload is bytecode, not `.py` (ACTION for the shell)

Two changes to what a phone gets from a laptop. The first needs a change in
`Installer.kt`; the second needs none.

**1. `GET /api/payload` needs the six-digit code the laptop shows.** The
sharing window (Options, *Share the payload for 15 min*) is still there, but
a window is what anyone in WiFi range can see, so the fetch now also presents
the pairing code the laptop shows beside the button while it is open - which
only someone at the laptop can read.

- Send it as the header `X-Begia-Pair: 123456` or as `?code=123456` on the
  URL (a plain download link). Spaces are ignored, so "123 456" typed as
  shown is fine.
- Without it: 403, detail *"the laptop is sharing, but the fetch needs the
  pairing code shown on its Options page (X-Begia-Pair header, or ?code=)"*.
  Wrong: 403 *"wrong pairing code - six digits, on the laptop's Options
  page"*. **Five wrong codes shut the window** (403 *"... sharing is closed;
  open it again on the laptop"*), so do not retry a code the operator did not
  retype.
- `GET /api/payload/info` now carries `pairing: true`. It never carries the
  code over the network. (To the laptop's own page it does, as `code`, while
  the window is open - that is how the page shows it.)
- `POST`/`DELETE /api/payload/share` answer 403 from anywhere but the
  laptop itself. The phone's own share switch (your commit `10590b0`) still
  works: on the phone the page talks to the phone's own server on loopback.
- From loopback the fetch needs nothing, as before: your relay and the boot
  test are unaffected.

What the Setup screen should do: after `info` says `shared`, ask for the
code ("the six digits on the laptop's Options page"), fetch with it, and show
the server's `detail` on a 403 - the five-tries rule means the operator has
to walk back to the laptop, and the words say so.

**2. The payload is bytecode.** Every `.py` under `app/` and `vendor/` is a
sourceless `.pyc` compiled by CPython 3.11 - your Chaquopy runtime - named
where the `.py` was (`app/main.pyc`, `vendor/snap7/__init__.pyc`). The
manifest says so: `"python": "3.11"`, `"sources": false`, `"bytecode":
{"cpython": "3.11", "magic": "a70d0d0a"}`. Nothing in `begia_shell` needs
to change: `payload.py` verifies hashes and extracts, `boot.py` imports
`app.main:app`, and a sourceless `.pyc` beside where the `.py` would be is
what the import system loads (tested against 3.11 in
`tests/test_payload.py`). Two things to know:

- **The payload loads on 3.11 only.** If the shell ever moves to another
  Python, `tools/make_payload.py` must compile for it (`BYTECODE_PY`), or
  every import fails at boot with a bad-magic error. A payload built with
  `--source` (development) still carries `.py` and runs on any 3.11+.
- Tracebacks on the phone still say `app/main.py` (the compile names the
  file), but there is no source to show beside them.

The laptop needs a Python 3.11 at hand to build the payload (the exe build
runs it): `.venv\Scripts\pip install uv` and `.venv\Scripts\uv python
install 3.11`, once per build machine. README, *Packaging the phone payload*.

---

## 2026-09-25 — shared `ui/`: the panels hold at every text size; a bool in a mixed pane takes an axis slot

At 130-160 % text the laptop's sidebar kept its 320 pixels and everything in
it came apart: the trigger sentence broke mid-clause, the connection card
wrapped its address one word a line, the top bar wrapped "30" over "s" and
cut "Start simulator" mid-word, and the charts kept 100 % gutters, tick pitch
and ruler height under labels drawn 60 % larger. All in shared `ui/`, so all
yours with the next payload.

- **Panel widths are stored at 100 % and drawn at the text size.** `#sidebar`
  is `calc(320px * var(--fs-scale))` with a scaled floor and ceiling, and
  `makeResizable({scaled: true})` does the same for a dragged width (the
  sidebar and the analysis palette). A `sidebar_w` / `palette_w` your WebView
  has in localStorage now means "at 100 %" - it draws wider at a larger
  text size, which is the point. **The drawer is exempt**: inside the
  drawer media block the sidebar has `min-width: 0 !important; max-width:
  none !important`, so a phone's drawer is still `min(86vw, 340px)`.
- **Chart pixels that hold text go through `chartPx()`**: the axis gutters
  (56 live / 52 analysis), the per-pane time axis (`paneXAxisH()`, was the
  bare `PANE_X_AXIS_H`), lane heights (`laneHeight`), the ruler (`rulerH()`)
  and the tick pitch (`space`). At 100 % every number is what it was. The
  phone page-fit (`phonePageCount`) uses `paneXAxisH()`, so a page holds the
  same panes at 100 % and fewer at 160 % - do not pin those counts in a test
  without setting `uiScale`.
- **The top bar's narrow mode is a container query, in em.** Short window
  chips, the state label hidden, the simulator button hidden: this used to be
  `@media (max-width: 1500px)` and is `@container topbar (max-width: 107em)`
  now (`#topbar` carries `container-type: inline-size` and the body's
  font-size, so nothing inside it changes). 107em is the old 1500px at 14px;
  at 160 % it fires at 2400px. Needs container queries - Chrome/WebView 105+
  - which your shell has; on anything older the bar simply never enters
  narrow mode.
- **`monPlan()`: a bool among analog traces takes an axis slot.** It is drawn
  as a 0..1 trace with its own axis column, so it counts toward five a side
  and ten a pane; a pane of nothing but bools is a strip of lanes and plans
  no axis. Skipping every bool let a pane of feedback bits draw eleven axes on
  the left. The pane header's L/R and the sidebar's follow the same plan.
- **Trigger sentence:** `.trig-bit` spans keep a value with its unit and
  punctuation (`[3] s`, `[0.5],`, `Stop [after]`, `[trial_{n}].`) so the
  sentence breaks only between clauses; the name field has `max-width:
  calc(100% - 1.4em)` so its full stop stays beside it. Every `trig-*` id is
  unchanged.
- **`tools/phone_shots.py`** takes `"touch": false` (a desktop window: a fine
  pointer, no mobile viewport) and `"probe": "<js expression>"` (its value
  goes into `audit.json` and the console). Use `touch: false` to see the
  laptop's sidebar at all - with touch emulation on, `(pointer: coarse)`
  under 1366px is the drawer layout at every width.

Tests: `tests/test_scale_panels.js` (the width maths, the wiring, the bits),
`tests/test_axis_plan.js` (the bool rule), and the `test_pane_page.js` /
`test_phone_layout.js` contexts now carry `uiScale` and `chartPx`.

---

## 2026-09-25 — shared `ui/`: two typefaces, an Options grid that holds, signal sets on the Signals page, a shorter warning

Four changes in the shared `ui/` folder; the phone runs the same files, so
they are yours the moment you take a payload from a `v0.9-53` or later exe.

- **The typeface picker offers two faces, not fourteen.** Interface: Franklin
  Gothic (Windows) falling to IBM Plex Sans, which ships in `ui/`. Data and
  addresses: DejaVu Sans Mono falling to JetBrains Mono, also shipped. On a
  phone neither first choice is installed, so you get the shipped fallbacks -
  that is intended, nothing to add to the shell. A `ui_font` / `data_font`
  saved in the WebView's localStorage under an old id (`plexsans`,
  `plexmono`, ...) falls back to the one offered; no migration needed.
- **The Options grid cannot be grown by its content any more.** `.ov-row`'s
  value track is `minmax(0, 1fr)` and a select or input fills it and no more
  (`ui/style.css`). At 130 % text the Layout select used to push its track
  past the card and lose its arrow; re-render Options at 145-160 % on a 360 px
  phone once, and if anything still sticks out it is a phone-only rule of
  yours, not this file.
- **The signal-set controls live on the Signals page** (`#signals-view`, the
  `.sig-sets` row under the toolbar): the dropdown, Load, delete, the name
  field and Save. They were a sidebar card shown only in the Trials module,
  and the Signals module hides the sidebar - so from the one place the list
  is managed there was no way to save or load it. The card (`<h2>Signal
  sets`) is gone; the element ids (`set-sel`, `btn-set-load`, `btn-set-del`,
  `set-name`, `btn-set-save`) are unchanged, so a phone rule that targets
  them still applies. If your layout hides `#signals-view`, the sets are now
  hidden with it.
- **The standing warning names six signals and counts the rest.** `#warnbar`
  used to list every missing or unacquired signal; 291 of them filled a
  laptop screen at 160 % and would fill a phone at any size. It now says six
  names and "… and 285 more (hover for all)", with the full roll call on the
  bar's `title`. A phone has no hover, so the full list is unreachable there
  by design; the *remove N from this PLC's list* button beside it is the
  action, and it asks before it acts. If you want the names on the phone,
  read `document.getElementById("warnbar").title` on tap - do not widen the
  bar.

Tests: `tests/test_faces.js`, `tests/test_signal_sets_place.js`,
`tests/test_banner_names.js` (Node, no server).

---

## 2026-09-25 — `GET /api/payload` is refused unless the laptop is sharing (403)

The payload is the full source, readable, and it was one GET away for anyone
in WiFi range at any time. Now the operator opens a window on the laptop
(Options → *Share the payload with phones*, 15 minutes by default,
`POST /api/payload/share {"minutes": n}`, `DELETE` closes it) and only then does
`GET /api/payload` answer from the network; from loopback it always answers,
so the boot test and your relay are unaffected.

**What your shell should do:** `GET /api/payload/info` stays open and now
carries `shared` (bool) and `shared_until` (ISO time or null). If `shared` is
false, say so on the Setup screen *before* the operator taps Install -
"the laptop is not sharing its payload; on the laptop, Options → Share the
payload with phones" - rather than letting the fetch fail. The 403's `detail`
says the same words if you prefer to show the server's.

---

## 2026-09-25 — the handout ships no source, and takes your APK

`make_handout.ps1` is the customer deliverable now: `dist\BEGIA.exe`, the
APK, an example `config.json`, a `README.txt` - and it refuses to seal with
anything but an exe, an apk, a json or a txt inside. It used to carry `app\`
and `ui\` in full. `-WithSources` is the old project handover, for a
colleague only.

It picks up the newest APK from **your** repo's
`shell/app/build/outputs/apk/release/*.apk`, then `.../debug/*.apk`, then the
legacy `android-app\` here. A release build, when you make one, is preferred
over a debug one by that order, not by name.

---

## 2026-09-24 — no readings while the link is down; Reconnect and the simulator; five axes a side

Three things from the first hour of the door on the exe, all in shared code:

- **Readings are dashes when not connected** (`ui/app.js`, `readingText`).
  The store keeps the last minute, and a value two minutes old sat on the tile
  and in the pane header as if it were live; a bool read FALSE. Now: not
  connected, or no sample ARRIVED in the last 3 s (5× the rate if slower) →
  `—`, never a number, never 0. Freshness is by arrival time (`e.at`), not the
  sample's own stamp, which on OPC UA is the PLC's clock. `body.link-down`,
  `#linkbar` ("No live data since 17:43:35: reconnecting to … — the PLC did not
  answer in time"), and the LIVE chips read NO DATA. `repaintReadings()` runs
  every second and on every status, because the redraw loop only runs when
  frames arrive - exactly when nothing needs to change.
- **`POST /api/connect` with the simulator's own address dials it
  anonymously and writes nothing**; before, Reconnect posted whatever the
  driver was on, so with the simulator up the plant's login went to
  `localhost:4855` (`BadIdentityTokenRejected`), the address went into
  `cfg.endpoint` and the park the simulator restores, and the named connection
  was dropped. It also keeps `active_connection` when the address is the
  active connection's. The hidden endpoint the Reconnect button posts is
  `status.plc_endpoint` now.
- **At most five Y axes a side, ten a pane** (`axisPlan`, `monSideOf`,
  `monAxisShown`). A trace whose side is full is drawn on the other side while
  that has room; past ten its axis is not drawn (the trace still plots to its
  own range and the header carries its value). The pane header and the sidebar
  L/R show the side actually drawn.

---

## 2026-09-24 — the welcome asks for the PLC and the login (boot behaviour change)

After the eye has opened, the welcome screen now stays and asks for the PLC
address, the user and the password, pre-filled from the saved config, before
the tool connects. Three things you need to know:

- **The server no longer dials the saved plant on its own at boot** while this
  is on (`AppConfig.startup_gate`, default `true`). The simulator still comes
  back if it was on. If the phone acquires and you relied on the boot
  auto-connect, either turn the switch off (`PUT /api/startup {"ask": false}`,
  also in Options → "Ask at start-up") or connect from the gate. Off, the
  behaviour is exactly what it was.
- **The door shows once per launch.** The server keeps an in-memory
  `gate_passed`, set by `POST /api/welcome/connect` and by the new
  `POST /api/welcome/skip` (Not now), and reports it in `status`; a browser
  that finds it set - a second tab, the phone as a second screen - goes
  straight in. It also skips when the tool is connected to a real PLC, or when
  the switch is off. It does NOT skip for the simulator any more: the simulator
  coming back at boot is not an operator's connection, and on a config with it
  enabled the door never showed at all. The decision is `gateWanted(status)`.
- **The door posts to `POST /api/welcome/connect`** `{host, username,
  password}`, not to `/api/connect`: that one clears `active_connection` and
  with it the connection's own signal list, so confirming the same PLC would
  have arrived at empty charts. The new route finds the named connection the
  address belongs to (or makes one), takes the login as typed, and activates
  it the way Setup does. A bare host takes the scheme of the endpoint in use
  (`main.resolve_endpoint`): `"192.168.20.153"` → `s7plus://192.168.20.153` or
  `opc.tcp://192.168.20.153:4840`; anything with a scheme is taken as written.
  `/api/connect` accepts a bare host the same way, and refuses an empty one.
- `status.endpoint`, `status.username` and `status.has_password` now fall back
  to the active named connection (or the only one) when `cfg.endpoint` is
  empty. **The door pre-fills its address from `status.plc_endpoint`**, a new
  field: the plant (`cfg.endpoint`, else the named connection) whatever the
  driver is dialling right now - with the simulator up, `status.endpoint` is
  `localhost:4855` and the first exe offered exactly that as the PLC. Use
  `plc_endpoint` for anything that means "the PLC", `endpoint` for "what the
  driver is on".

The gate is markup inside `#splash` (`form#gate`) and lives in shared `ui/`,
so it is on the phone too; the markup was added after the `data-el="tag"`
line so `tests/test_boot_page.js` still holds. On the packaged Windows exe the
console window minimises itself two seconds after the browser opens.

---

## 2026-09-17 — five recorder/trigger bugs fixed in `app/` (it ships in your payload)

From an adversarial bug hunt; the write-up is `docs/BUG-HUNT-2026-09-16.md`
(34 verified defects, 29 still open - worth reading if the phone ever acquires).

- **A trial has a third sidecar now: `<file>.db.name`.** Renaming a SEALED
  trial used to rewrite its meta table, which changed the bytes the `.sha256`
  describes - every renamed trial carried a stale seal. The label now lives
  beside the file; `list_trials`, `trial_data` and the CSV preamble read it
  through `recorder.read_name()`. `_delete_trials` removes it. **If anything on
  the phone copies, syncs or deletes trial files, it must carry `.name` the way
  it carries `.sha256`.** `PATCH /api/trials/{fname}` keeps its contract.
- `Recorder.flush()` moves its watermarks only after the commit lands. On a
  full disk sqlite rolled the whole flush back but the watermarks had already
  moved, and the trial stopped normally with a hole in it. A phone's storage
  fills more readily than a laptop's; this one mattered more for you than for us.
- New 422s: `POST /api/trial/start` with a negative `pretrigger_s`;
  `PUT /api/trigger` with `stop_mode: duration` and `duration_s <= 0`.
  `POST /api/trigger/arm` now also refuses a signal stop with no stop signal or
  an unknown `stop_op`, and an armed trigger disarms itself if its stop signal
  leaves the signal list. If the phone UI has its own trigger form, surface
  the `detail` string - it says what is wrong in the operator's words.
- **Payload additions, all optional to consume:** the trigger payload carries
  `disarm_reason` (non-empty when the engine disarmed itself - show it, the
  chip alone just reads DISARMED); `GET /api/trials` rows and
  `GET /api/trials/{f}/data` carry `recorded_name` beside `name` (the label);
  `.../data` also carries `seal_ok` - `true`, `false` when the file was changed
  after it was sealed, `null` when there is no seal. It is a re-hash on open,
  so a very large trial opens a second or two slower.
- `PUT /api/trigger` validates as a DRAFT while disarmed (a stop mode chosen
  before its signal is accepted) and fully while armed or recording (422, and
  the trigger keeps the rule it had). NaN and Infinity are refused everywhere
  a number is taken. One validator: `app.trigger.validate_trigger`.
- Labels are one printable line, at most 120 characters (`recorder.clean_label`).

---

## 2026-09-15 — seven fixes from a RENDERED audit (shared `ui/`; `RULER_H` = 58)

Headless Chrome at 1280/1366/1920, pictures read by the auditors. Two of
these touch things you share:

- **`RULER_H` in `app.js` is 58 now, not 46** — the desktop value you had
  already changed on the phone side, for the same reason (uPlot draws two
  label lines under a tick). If your branch overrides it, the override is
  redundant now.
- Under 1500px the topbar's connection chip hides its state text and the
  third action (Start simulator) and clips at its own border, so the buttons
  never paint over the gear and the window selector. If the phone layout has
  its own chip rules they win by specificity; check `#chip-conn` once.

The rest: `.pane-name` is 116px (a named pane no longer cuts mid-glyph), the
Signals Pane select is width auto (min 74, max 168), the Analyse palette
heading is nowrap, `.cv-form` grows to 760px at 1920, `.wsel-opt` is nowrap
above 1500px so "1 min" is one chip.

---

## 2026-09-15 — a desktop polish pass over shared `ui/` (no behaviour change)

Sixteen small consistency fixes from a five-lens audit, all in `ui/style.css`,
`ui/index.html` and three strings in `ui/app.js`. None changes behaviour or
any id/class app.js relies on. The ones that could show on a phone:

- `input:focus-visible, select:focus-visible` replaces `:focus` — a checkbox
  or select tapped no longer keeps the keyboard ring.
- `.btn.small` follows `--fs-small`, and the compact-density rule is now
  `.btn:not(.small)` — it used to make small buttons LARGER in Compact.
- `.sig-val` reserves `min-width` and right-aligns, like `.pane-head .val`,
  so a value gaining a digit no longer moves the name's ellipsis.
- `.pane-tools .pane-more` padding matches the LIVE chip's box.
- `.trial-row .tools button` is 13px with a 20px min-width and 16px line box
  (the Open button's); TRUNC badge weight/tracking match the other badges.
- Trial-row info reads "148.9 s · 0 events · 1764 kB" (was "148.9s · 0ev ·
  1764kB"); the empty state says what to do next; toolbar buttons are
  Sentence case ("Fix names", "Export CSV").
- Buttons/tabs/headings use `--ui-font` instead of a hardcoded Segoe UI.

Second box, same day, thirteen more from the same audit: the `panes` select
now matches the window segment's face, height and corner; `--ok` is declared
once in `:root` as `var(--confirm-fg)` (resolves per theme); folder rows in
the signal table use `--accent-dim` like signal rows; the chart drag-select,
the Analyse drop target and the connection fault chip follow the theme's
accent/warn via `color-mix` instead of hardcoded teal/amber; the palette flash
icon has a 15px hit box; the pane-header dot sits on the name's baseline; the
CSV/Grid labels share one column; `#sig-hint` scales with the density.

---

## 2026-09-13 — delete several trials at once (shared `ui/`, new endpoint)

The operator's one open request from use: a tuning session leaves a dozen
throwaway recordings and the per-row trash can meant a dozen confirms.

**New endpoint:** `DELETE /api/trials/bulk` with body `{"files": [...]}`.
It answers per file, never rounded to "done":
`{"ok": bool, "deleted": [names], "failed": [{"file", "error"}]}` — `ok` is
true only when nothing failed. Errors are `"unknown trial"`, `"still
recording"`, or the OS's message. Declared *above* the `{fname}` route on
purpose, or FastAPI reads "bulk" as a file called `bulk.db`. The single
`DELETE /api/trials/{fname}` keeps its status codes (404 / 409) and now runs
through the same helper. **The sidecars are removed with the file** by both
routes: the `.sha256` seal, which was left orphaned before and the next
trial to reuse the name would have inherited; and, from `cd92a14`'s
follow-up, SQLite's own `-wal` and `-shm` — every reader opens `mode=ro` and
cannot checkpoint, so they outlived the file by 32 KB apiece. That one was
your finding, on the demo; thank you.

**In `ui/`:** the Trials rows select on the Signals table's keys — ctrl-click
toggles, shift-click extends a run, a plain click still opens the trial. A
bar above the list (`#trial-selbar`) shows "N selected · Delete · Clear". The
confirm is one dialog naming what goes, with count and size, and it leaves
out (and says so) the trial being recorded and the one open in the viewer.
The pure parts are `pickTrial()` and `trialDeletePlan()` in `app.js`, and
`tests/test_trial_select.js` pins them.

**On a phone:** ctrl-click and shift-click do not exist under a finger. If
the phone layout shows the Trials list, it needs its own way in — a long
press to start selecting is the usual answer — and then the same
`trialSel` / `paintTrialSelection()` / `deleteSelectedTrials()` path works
unchanged. The endpoint and the plan logic need nothing from you.

---

## 2026-09-11 — the pane "..." menu now fits the window (shared `ui/`)

`ui/app.js` + `ui/style.css`, so this is yours too, and it matters more on a
phone than on a laptop.

The pane's y-limit menu was `position: fixed`, clamped horizontally and not at
all vertically. On a pane with many signals — 68 on one is a real config — the
column of rows ran off the bottom of the screen, nothing scrolled, and the
maximize button at the end of it went off the edge with them.

Now `placePaneMenu(el, list, btn)` caps the list to the room actually
available, opens the menu upward when it does not fit below and there is more
room above, and clamps the whole thing inside the window. The rows are a
scrolling box (`.pane-menu-list`); the rule and the button below stay put, so a
long list costs scrolling rather than the button. The list keeps a 72px floor
so a short window gives something usable instead of a sliver.

**If you have your own placement for this on a phone, check it against the same
cases** — a short viewport and a button near the bottom are where it broke.
`placePaneMenu` takes an optional fourth argument (a window-like
`{innerWidth, innerHeight}`) purely so it can be exercised without a browser;
`tests/test_pane_menu.js` uses it.

---

## 2026-09-11 — the launcher icon is the kit's eye (settled)

Both modules now carry the real mark instead of the hand-drawn stand-in, and
the phone side is where it was finished. `begia-wave-through.svg`: the stepped
trace at full strength outside the lens and at 40% seen through it, the lens
ring, the amber iris. Scaled 0.48 and centred so the trace's tails end 30dp
from the centre.

**Do not "fix" that 0.48.** It is the result of two rounds against real masks:
at 0.58 the tails were cut by the phone's squircle *and* by the tighter circle
Wear crops to. A launcher keeps only the central 72 of the 108 and scales it to
fill, so previewing the whole canvas makes the mark look far smaller than it
lands — which is exactly how an icon gets talked into being too big again.

The file is hand-written and the desktop side has no generator for it any more:
one existed briefly on the `icon/brand-eye` branch, that branch was merged and
the artwork then taken further by hand, so the generator was deleted rather than
left in the tree to overwrite the better version. The icon lives on the phone
side now. If it should ever be driven from the brand kit again, say so and it
can come back pointed at the asset that actually ships.

Two facts about the format worth keeping, since both fail silently rather than
erroring: Android has no `<circle>` or `<ellipse>`, so each becomes a pair of
arcs; and Android gradients are absolute, so SVG `objectBoundingBox` gradients
must be resolved against each shape's own box.

---

## 2026-09-11 — `design/ui-refresh` is merged; base on `main`

`main` is now `78160b9`, a `--no-ff` merge of the 63-commit branch. `main` and
`design/ui-refresh` have identical trees.

**Do this:** branch from `main`, not from `design/ui-refresh`. The branch is
kept only as history. 209 Python tests and 18 Node tests pass at the merge.

Tags `v0.1 v0.3 v0.8 v0.8.1 v0.9` are all on origin now (they were local-only
until 2026-09-10). This matters to you: `git describe` on a fresh clone
resolves properly again, so a build made on another machine stamps
`v0.9-17-g…` instead of falling back to `v0.3-…`. If you saw nonsense build
stamps in a clone, that was why, and it is fixed. Version is still **0.9** —
it is not bumped without the user asking.

---

## The acquisition rewrite — matters only if the phone ACQUIRES (option A)

The sweep is now **one** `GET_MULTI_VARIABLES` request per cycle instead of one
read per tag: 19.11 ms → 1.07 ms for 18 tags, a 17.9× speedup, which is what
made a 10 ms rate real rather than aspirational. In `app/s7plus.py`.

If you port or reimplement the driver, these are the facts that cost real time
to establish, all of them measured against a plant CPU 1517F:

- **Framing.** The payload is
  `[0u32][item count][TOTAL address-field count][all addresses][qualifier][0u32]`.
  The total is summed across every item. Writing a per-item field count — the
  obvious first guess — is refused with error `0xA201BB0005A6FF88`.
- **Batch size.** 32 ✓, 64 ✓, **128 resets the TCP connection.** `MAX_BATCH = 32`
  and `MAX_BATCH_BYTES = 4096` (`app/s7plus.py:83`) are where that landed. Cost
  per item is `16 + 4 * (len(lids) + 4)`.
- **Fallback.** `S7PlusDriver._batch_reads` is a *class* attribute
  (`app/s7plus.py:372`) and flips to `False` on a CPU that refuses the multi
  read, so per-tag reads still work. Keep that escape hatch if you reimplement.
- TLS is **mandatory** for s7comm-plus. There is no plaintext mode to fall back
  to on a phone.

**A coupled bug went with it, and this one bites option B too.** Per-tag reads
gave every signal its own timestamp, so `uPlot.join` expanded the table 1.79–4×
before drawing. Batched reads give one timestamp per sweep and the expansion is
1.00×. If you build a viewer on a *different* chart library, keep the same
property — one timestamp per sweep, shared by every signal in it — or you will
rediscover the 4× memory and the sluggish redraw on a phone, where it hurts
considerably more than on a laptop.

Background and the measurements: [ACQUISITION-RATES.md](ACQUISITION-RATES.md).

---

## Endpoints the phone side already depends on

Listed so a desktop change never breaks one of these silently.

| endpoint | who asks | what it is for |
|---|---|---|
| `GET /api/payload/info` | the shell, on first contact and from Setup | version/build/bytes before offering an update — lets it say "0.10, and you have 0.9" |
| `GET /api/payload` | phone Setup screen | the `.begia` zip itself |
| `GET /api/watch` | the phone's relay, on loopback, a few times a minute | recording or not, since when, marks so far, one analog signal's latest reading |
| `GET /api/state`, `WS /ws` | the page, once loaded — phone or laptop | unchanged contract |

The payload carries `app/`, `ui/` and presets and **refuses config, trials and
passwords** (`tools/make_payload.py`). That refusal is a security property, not
a convenience — the port must not start bundling `config.json`, which holds the
plant password. Anyone who can reach the port can fetch the payload.

`TRIALREC_HTTP_LAN=1` makes the service bind `0.0.0.0` (`app/main.py`), which is
what lets a phone reach it at all.

---

## UI fixes worth knowing about, since `ui/` is shared

The phone and the laptop run the **same** `ui/` folder, so these are yours too.

- **Window chips blank under 1500 px.** A later base rule `.wsel-short
  { display: none }` (1 class) outranked nothing and won over the narrow-window
  rule at every width below 1500 px, so the chips were empty on a 1280 px
  laptop. Fixed by raising the specificity to `.wsel-opt .wsel-short` (2
  classes) in `ui/style.css:607-614`. This is the bug your session found — it
  is in, and verified over HTTP against the built exe.
- **Panes.** `sig.pane` is an **identity** and is never renumbered, because
  recorded trials refer to it; the number shown to the operator comes from
  `paneLabel()` and is gapless from 1. Do not "tidy" pane ids.
- Panes fold to their header, and 1–4 fill a page with the rest a scroll away
  (`panesPerPage`, localStorage `panes_per_page`); digital signals draw as
  named lanes at a fixed height rather than as half-height charts.
- A Y axis can sit on either side, per signal, chosen from the sidebar.

Two traps that cost this session time and will cost yours the same:

- **Byte-searching `BEGIA.exe` for a UI string proves nothing** — PyInstaller
  compresses the bundle, so not even `uPlot` is findable. To check what a built
  exe actually serves, fetch `/style.css` over HTTP from the running exe and
  compare it to source.
- **The build stamp needs a clean tree when the build STARTS**, and the running
  exe must be stopped first. `build_exe.bat` now saves and restores `BEGIA.spec`
  in the same try/finally as `version.py`, because `--noconfirm` regenerated the
  spec on every build and left the tree dirty — which then stamped the *next*
  exe `-dirty` for a tree whose only change was the last build's own leaving.

---

## Standing constraints

- **Never stop `BEGIA.exe` while it is recording.** Check `GET /api/state` for
  `recording: true` first.
- The repo is **private**. The plant credential (`LINE_Admin` /
  `<the LINE_Admin password>`, `opc.tcp://192.168.20.153:4840`) is quoted in plaintext in
  `docs/BACKLOG.md` (the FIX item 1 write-up) and has been on origin since
  `ca23472`. The packaging leak itself is fixed; **rotating the credential does
  not remove it from git history**, and rotation is the user's call and the
  user's action, not ours. Do not carry that credential into anything the
  Android port ships.
- Versions are not bumped and tags are not cut unless the user asks.
