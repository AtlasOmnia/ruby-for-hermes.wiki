## Prepare for a decision before it's due

Use a reminder if you need a nudge to attend a meeting. Use a Mission if you need an agenda summary and a checklist before you walk in. Missions start disabled, including on upgrade.

In Beta 7, look under **Goals & routines → Prep work** in the Ruby profile. Setup happens on the computer running Ruby, not in that panel. If the section is missing, check that [Ruby Controls](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/controls/README.md) and Ruby are compatible. Review the permissions there before turning preparation on.

| Kind | What you can review locally |
| --- | --- |
| Meeting | Agenda, participants and a checklist in agenda order |
| Conference | Session choices, conflicts, a day plan and two unsent introductions |
| Deadline | Overdue, upcoming and undated requirements, plus a checklist |
| Comparison | Evidence by goal, costs, trade-offs and a recommendation |

### First example: a renewal meeting

Follow the [offline example with complete input files](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/MISSIONS.md#worked-example-a-meeting-brief-fully-offline). Use a fictional agenda and a future decision deadline. A **catalog** says what Ruby may read. An **event** says what to prepare and by when.

1. Create the synthetic workspace, select the permitted category and register the agenda and event. Setup alone leaves Missions off.
2. Enable local preparation with public research off. Use the current revision and the confirmation shown in your own terminal.
3. With `mission` and `WS` defined as in the example, check timing before running:

```sh
mission --data-dir "$WS" preview
mission --data-dir "$WS" run-once
```

`not_yet` means the preparation window hasn't opened. The default window starts less than 72 hours before the decision deadline. Ruby won't start later than 15 minutes before it. `outside_hours` means check your active hours too.

4. Open the packet using the guide's inspection step. Compare cited facts with **Sources**, then check **Missing evidence** and **Uncertainties and conflicts** before relying on the recommendation.

Preparing a packet doesn't book, send or edit anything. Scheduled runs need a separate job. An optional executor needs separate approval to change an existing Todoist task. [Permissions, retention and revocation](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/MISSIONS.md)
