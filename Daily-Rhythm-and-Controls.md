## Set a pace you can live with

[Install Ruby Controls](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/controls/README.md) alongside Ruby if you want a Desktop panel. The panel changes settings. It doesn't run the assistant. Daily Rhythm starts off and requires configured sources and a model router.

![The Today panel and support slider, using fictional data](https://raw.githubusercontent.com/AtlasOmnia/ruby-for-hermes/main/docs/images/today-level-slider.png)

| Today level | Weekday / weekend maximum | Try it for |
| --- | --- | --- |
| Quiet | 4 / 2 | Focus time |
| Balanced | 8 / 4 | A first week |
| Active | 12 / 6 | A busy day |
| Close | 12 / 6 | More evening and weekend follow-up |
| Max | 16 / 8 | Time blocks and agreed check-ins |

These are ceilings, not quotas. Startup limits can be lower. Max doesn't enable delivery or override a pause.

### Example: more help during office hours, shorter messages

1. In **Today**, choose **Balanced**. Check **When is Ruby on?** The times are in Ruby's time zone, New York by default, even if your computer uses another zone.
2. Under **Advanced → Day by hour**, set weekdays from 9 am to 5 pm to **Max**. Leave weekends unchanged.
3. Under **Follow-through style**, choose **Brief** for short wording or **Gentle** for a softer tone. Choose **Quick replies** if you want a menu on every check-in.
4. Select **Review changes → Confirm**. Look for **Settings loaded** after the next check.

For a more specific brief, try “Lead with the deadline and give me one next step” in **Steering**. Confirm that Steering is active. To track a longer project, open **Goals**, add a title and why it matters, then select **Review new goal**.

### Use your own time zone (`main` only)

Under **When is Ruby on?**, use **Change time zone** to pick an IANA zone such as `Europe/London`, then **Review changes → Confirm**. Saving doesn't move existing jobs. From the repository root:

```sh
"$HERMES_PY" core/rubyctl.py reschedule --dry-run
"$HERMES_PY" core/rubyctl.py reschedule
"$HERMES_PY" core/rubyctl.py verify
```

Until you reschedule, reminders and overnight jobs can miss their window. If a zone is refused, choose its current `Area/City` name rather than an older alias such as `US/Eastern`. Beta 5 accepts only `America/New_York`.

### Reading the morning brief

**Also today** adds dated commitments not already shown. **This week** looks ahead up to seven days. An incomplete-coverage warning means a missing item may still be due. Check the original source before assuming it's done. Missed checks are summarized, not replayed.

On `main`, Daily Rhythm (including the morning brief), Day Driver and Max support don't run while a task, model or messaging choice is saved in **Choices**.
