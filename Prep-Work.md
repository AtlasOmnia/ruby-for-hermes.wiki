Use a reminder if you need a nudge to attend a meeting. Use prep work if you want an agenda summary and a checklist before you walk in. Everything here starts off, stays on Ruby's computer and sends, books or edits nothing.

## Two ways to use it

| | Packets you ask for | Personal meeting briefs |
| --- | --- | --- |
| **You provide** | The sources, the event and a deadline | A 7-day permission |
| **Ruby prepares** | A packet with a source for each fact | A short note before personal meetings in the next 72 hours, at most 3 new ones a day |
| **Model** | Not needed | A local model |
| **Set up in** | The terminal | **Goals & routines → Prep work** and the terminal |

## What a packet contains

| Kind | What you can review |
| --- | --- |
| Meeting | The agenda, participants and a checklist in agenda order |
| Conference | Session choices, conflicts, a day plan and two unsent introductions |
| Deadline | Overdue, upcoming and undated requirements, plus a checklist |
| Comparison | Evidence by goal, costs, trade-offs and a recommendation |

### First example: a renewal meeting

Follow the [offline example with complete input files](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/MISSIONS.md#worked-example-a-meeting-brief-fully-offline). A **catalog** says what Ruby may read. An **event** says what to prepare and by when.

1. Create the practice workspace, choose the permitted category and register the agenda and event.
2. Turn on local preparation and leave public research off.
3. The commands use an older name, `mission`. With `mission` and `WS` defined as in the example, check the timing, then run it:

   ```sh
   mission --data-dir "$WS" preview
   mission --data-dir "$WS" run-once
   ```

   `not_yet` means it's too early. The default window opens less than 72 hours before the deadline and closes 15 minutes before it. `outside_hours` means check your active hours. `insufficient_evidence` means the sources don't hold enough for a useful packet.
4. Open the packet as the guide shows. Compare facts with **Sources**, then read **Missing evidence** before relying on the recommendation.

## Turn on meeting briefs

1. [Set up the local model and sources](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/BETA8.md) for briefs. This model setting is separate from Ruby's usual one.
2. Open **Goals & routines → Prep work → Personal meeting briefs** and approve seven days. It doesn't renew by itself.
3. Turn on the schedule. Approving briefs doesn't start it:

   ```sh
   "$HERMES_PY" core/rubyctl.py missions status
   "$HERMES_PY" core/rubyctl.py missions enable
   ```

Work meetings are left out. Turning briefs off deletes the previews and leaves the rest of prep work alone.

[Permissions, retention and stopping](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/MISSIONS.md)
