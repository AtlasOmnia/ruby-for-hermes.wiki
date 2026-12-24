## Set a pace you can live with

[Install Ruby Controls](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/controls/README.md#install--rollback) alongside Ruby if you want the settings page. It changes settings. It doesn't run the assistant.

For a short break, choose **Home → Pause Ruby** and a duration. **Rest of today** asks first because it cancels pending questions. **Resume now** ends a pause early. For fewer interruptions rather than silence, choose **Give me space** on Home, pick a duration and **Save**.

### Pick a level on Schedule

![Schedule with five level cards, hours and a weekly preview. Fictional example.](https://raw.githubusercontent.com/AtlasOmnia/ruby-for-hermes/main/docs/images/controls-schedule.png)

| Level | What Ruby looks for | Most texts, weekday / weekend day | Questions a day |
| --- | --- | --- | --- |
| Quiet | Something time-sensitive or a decision needed today | 4 / 2 | 1 |
| Balanced | Something that clearly needs you soon | 8 / 4 | 1 |
| Active | A few days ahead, including things you keep putting off | 12 / 6 | 2 |
| Close | One open item to move forward on most checks | 12 / 6 | 3 |
| Max | The most useful thing to ask or offer, when there is a reason to | 16 / 8 | 3 |

These are ceilings, not targets. The day's first morning brief, first day plan and first digest come on top. About a quarter of the limit is kept for check-ins and urgent events. If Ruby goes live on the day you install it, it sends at most two messages that day.

Its own suggestions and questions are at least an hour apart, unless an event starts within the hour or it's time to leave. Practice mode skips the text limit and the hourly gap, so it prepares more than Ruby would send. The question limit still applies.

At Max, Ruby checks every 30 minutes but asks its model only when something relevant changed or three hours have passed. The last few texts of the day are kept for urgent events. No level turns on live messages, gives permission to act or overrides a pause. [What each level does](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#what-each-level-does)

### Example: more help at work, shorter messages

1. On **Schedule**, choose **Balanced**. Under **When is Ruby on?**, cover the hours you want help. You can turn weekends off.
2. Under **Busier or calmer times**, choose weekdays, 9 am to 5 pm and **Max**, then **Add this time**. Choose **Off** instead for a quiet stretch.
3. On **Style**, choose **Brief** for shorter wording or **Gentle** for a softer tone. Choose **Quick replies** for a menu with each check-in.
4. In the bar at the bottom, wait for **Ruby checked these changes**. Read **See what will change**, then **Save** or **Undo changes**.

![The Save bar for Home, Schedule and Style.](https://raw.githubusercontent.com/AtlasOmnia/ruby-for-hermes/main/docs/images/controls-save-bar.png)

### Tell Ruby what to bring up

Under **Style → What Ruby should bring up**, add topics to mention and topics to leave alone. **Anything else Ruby should know** takes a sentence, such as "Lead with the deadline and give me one next step". Choose **Save these notes → Yes, save these notes**, then check that the line below says Ruby is using them. Notes guide what Ruby says. They don't block a subject completely or grant permission to act.

If you have no goals or topics yet, **Setup → First goal and topics** walks you through one of each, and asks for your time zone if Ruby has never saved settings. If it says they're turned off, [turn them on](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#turn-goals-and-topics-on-or-off).

### Goals and routines

Under **Goals & routines → Goals**, select **+ New goal**, type "Prepare for my renewal meeting" and choose **Add goal**. Open it to add a step or log progress.

For something that repeats, open **Routines → Add a routine**. You can pick a morning summary, a bill check, a habit or savings check-in, or write your own. Set the time, select **See what will happen**, then **Turn it on**. Results appear on this page, not in a message.

**Overnight ideas** appear here too if you [turn them on](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#review-rubys-overnight-ideas). Mark each one **Useful** or **Not useful**. Ruby sends none unless you turn on [**Send me one idea a day**](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#get-one-overnight-idea-a-day), which becomes available after enough useful reviews.

### Morning brief, midday check and wrap-up

These daily messages start off. They need your sources and a model. From the repository root, with `HERMES_PY` from the [Quickstart](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/QUICKSTART.md):

```sh
"$HERMES_PY" core/rubyctl.py rhythm status
"$HERMES_PY" core/rubyctl.py rhythm set-mode shadow
```

`shadow` prepares them without sending. Use `live` when you're happy with them, or `off` to stop. They're sent only if Ruby itself is also in live (`pilot`) mode.

- **Also today** and **This week** list dated commitments, up to seven days ahead. If Ruby couldn't read everything, the brief says so. Check the original before assuming something is done.
- To add something no source shows, such as a form someone owes you, use the [commitments command](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#deadlines-and-commitments-in-the-morning-brief).
- The brief says when a source couldn't be checked or checks were missed. Ruby doesn't replay checks it missed.
- The [day plan](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/morning-plans.md) is a separate message that proposes times. It works with any one connected task list. `go` accepts it, so don't use it just to acknowledge the brief.
- For a list without due dates, such as Kanban, tick today's tasks under **Goals & routines → Routines → Today's tasks**, then press **Save today's tasks**.
- To put accepted plans on a calendar, set up **Setup → Ruby calendar**. Ruby makes a separate Google calendar and changes only that one. It has been tested with a stand-in for Google, not a real account. [Setup and removal](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/CALENDAR.md)

Some [connection choices](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Connections#before-you-switch) stop all of these. With a Hermes model, the daily messages run only through [your main assistant or another relay](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/HOST-RELAY.md).

### Use your own time zone

Under **Schedule → When is Ruby on?**, select **Change** beside the time zone, choose a name such as `Europe/London`, then **Save**. Saving doesn't move existing jobs or routines, so then run:

```sh
"$HERMES_PY" core/rubyctl.py reschedule --dry-run
"$HERMES_PY" core/rubyctl.py reschedule
"$HERMES_PY" core/rubyctl.py verify
```

Until you do, reminders and overnight jobs can miss their window. If a zone is refused, use its current `Area/City` name rather than an older alias such as `US/Eastern`. [What happens on the day you change](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#change-rubys-time-zone)
