# Suggestions and web lookups

At the **Active**, **Close** and **Max** levels, Ruby can end a message with a suggested day or an offer to look something up. Both are optional and need extra setup. Ruby changes or looks up nothing until you reply `go` to that exact message, within 24 hours.

## Move a task to a better day

> Suggested day: Mon Nov 30. Reply go and I'll move 1 Todoist task to Mon Nov 30 (undo within 24 h).

- **What it can suggest:** a new day for one personal or business task, from any connected list whose tasks have due dates. In Todoist the task may also have no date, but not a time. Never work items. In Todoist, Ruby also skips repeating tasks and never goes past a deadline.
- **Which day:** Ruby's code picks it, not the model. It looks at tomorrow, then at later days in the next week with nothing else dated. It doesn't know how busy a day really is.
- **After you reply:** in Todoist, Ruby changes the task, reads it back and tells you whether it worked. If the task changed in the meantime, it leaves it alone.
- **Other lists:** the suggestion is advice only. Ruby doesn't check for a separate deadline or a repeating task there, so check the day, then move the task yourself in the app.

Ruby may also offer to move several tasks or change their priority, at any level. Those need your reply too, so read what the message says before you answer `go`.

**To turn it on for Todoist**, you need the optional [`ruby-hands` profile](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#set-up-ruby-hands-todoist-changes), and Todoist changes set to `ask`. Check with `"$HERMES_PY" core/rubyctl.py level`. Ruby expects two weeks of practice and useful ratings before it lets you raise the level, unless you [override that](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#day-suggestions).

**For another task list**, run `"$HERMES_PY" core/rubyctl.py suggestions on`.

**Apple Reminders (Mac):** when you reply `tomorrow` to a task in a day plan you accepted, Ruby can move the reminder to the next day, if it has a due date, doesn't repeat and isn't work. That needs `ruby-hands` and its own permission: `"$HERMES_PY" core/rubyctl.py hands reminders on`. You can undo it within 24 hours. [What it won't move](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#day-plans-with-any-task-list)

## Look up event dates on the web

> Look up event dates on the web? Exactly these words go to a search service: "Velvet Meridian" "Riverton". Reply "go" to this message to send them.

Ruby offers this when an item names a public event or performer and a city. The answer comes back like this:

> From the web, not verified: "Velvet Meridian" in Riverton: 2027-05-14, Lantern Hall. Source: events.invalid

- **What leaves your computer:** the words you were shown, then the addresses of up to three result pages. They go to the search and page-text providers you chose in Hermes, whose terms apply.
- **Never looked up:** work items, local-only items, and anything Ruby recognises as health-related. That check is a word list and can miss things, so read the words before you reply.
- **Take care with email.** The sender chooses the subject, so they choose the words a lookup would use.
- **The date isn't checked for you.** A page can be out of date or the event cancelled. Look at the source before you buy a ticket.
- **Limit:** three lookups a day.

**To turn it on**, install the separate `ruby-prep` profile, choose a web search provider and a page-text provider in Hermes, and resume its job. It installs paused. Then run `"$HERMES_PY" core/rubyctl.py lookups on`. If you had lookups before, they keep working without this. You also need a local model and a small `prep.json` file that says whose `go` counts. [Setup steps](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#install-the-prep-profile-paused) · [Exactly what goes where](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/SECURITY.md#optional-web-lookups-ruby-prep)

## What has been tested

Both were tested offline with invented data. No real Todoist or Apple Reminders change, and no web provider, was part of those tests.
