## Set a pace you can live with

[Install Ruby Controls](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/controls/README.md) alongside Ruby if you want a Desktop panel. The panel changes settings. It doesn't run the assistant. Daily Rhythm starts off and requires configured sources and a model router.

For a short break, choose **Home → Pause Ruby** and a duration. **Rest of today** asks first because it cancels pending questions. Use **Resume now** to come back early. Want fewer interruptions rather than silence? Choose **Give me space** or **Stay close** on Home, choose a duration and **Save**. Your schedule takes over when it ends.

### Pick a level on Schedule

![Schedule with five level cards, hours and a weekly preview. Fictional example.](https://raw.githubusercontent.com/AtlasOmnia/ruby-for-hermes/main/docs/images/controls-schedule.png)

| Level | Weekday / weekend maximum | Try it for |
| --- | --- | --- |
| Quiet | 4 / 2 | Focus time |
| Balanced | 8 / 4 | A first week |
| Active | 12 / 6 | A busy day |
| Close | 12 / 6 | More evening and weekend follow-up |
| Max | 16 / 8 | Time blocks and agreed check-ins |

These are ceilings, not quotas. Startup limits can be lower. Max doesn't enable delivery or override a pause.

### Example: more help at work, shorter messages

1. On **Schedule**, choose **Balanced**. Under **When is Ruby on?**, make sure your weekday hours cover the time you want help. You can turn weekends off.
2. Under **Busier or calmer times**, choose weekdays, 9 am to 5 pm and **Max**. Select **Add this time**. Check **Your week at a glance**. Choose **Off** instead for a quiet stretch.
3. On **Style**, choose **Brief** for shorter wording or **Gentle** for a softer tone. Choose **Quick replies** for a menu with each check-in.
4. In the shared bar, wait for **Ruby checked these changes**. Choose **See what will change**, then **Save**, or **Undo changes** to discard the draft.

![The Save bar for Home, Schedule and Style.](https://raw.githubusercontent.com/AtlasOmnia/ruby-for-hermes/main/docs/images/controls-save-bar.png)

For a more specific brief, try “Lead with the deadline and give me one next step” under **Style → What Ruby should bring up → Anything else Ruby should know**. Choose **Save these notes → Yes, save these notes**. Check whether the notes are in use. They don't grant permission to act.

### Goals and routines

Under **Goals & routines → Goals**, select **+ New goal**, type “Prepare for my renewal meeting” and choose **Add goal**. That saves it immediately. Open it to add a step or log progress.

For a repeating check, open **Routines → Add a routine**, pick one and choose **Set up**. Set the time and frequency, select **See what will happen**, then **Turn it on**. Results appear here, not in a message. For a meeting checklist, see [Prep work](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Missions).

### Use your own time zone

Under **Schedule → When is Ruby on?**, select **Change** beside the time zone, choose an IANA name such as `Europe/London`, then **Save**. Ruby defaults to New York. Saving doesn't move existing jobs. From the repository root, using `HERMES_PY` from [Quickstart](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/QUICKSTART.md):

```sh
"$HERMES_PY" core/rubyctl.py reschedule --dry-run
"$HERMES_PY" core/rubyctl.py reschedule
"$HERMES_PY" core/rubyctl.py verify
```

Until you reschedule, reminders and overnight jobs can miss their window. If a zone is refused, choose its current `Area/City` name rather than an older alias such as `US/Eastern`. Beta 5 accepts only `America/New_York`.

### Reading the morning brief

**Also today** adds dated commitments not already shown. **This week** looks ahead up to seven days. An incomplete-coverage warning means a missing item may still be due. Check the original source before assuming it's done. Missed checks are summarized, not replayed.

On `main`, Daily Rhythm (including the morning brief), Day Driver and Max support don't run while a task, model or messaging choice is saved in [Setup → Connections](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Connections).

The [morning brief and day plan](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/morning-plans.md) are separate. The brief tells you what's due. A plan proposes times and asks for a reply. Replying `go` to a plan can add blocks to your Ruby calendar; don't use it just to acknowledge the brief.
