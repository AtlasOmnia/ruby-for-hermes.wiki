# Suggestions and web lookups

At the **Active**, **Close** and **Max** levels, Ruby can end a message with a suggested day or an offer to look something up. Both are optional and need extra setup. Nothing happens until you reply `go` to that exact message, within 24 hours.

## Move a task to a better day

> Suggested day: Mon Nov 30. Reply go and I'll move 1 Todoist task to Mon Nov 30 (undo within 24 h).

- **What it can move:** one personal or business Todoist task with a date but no time, or with no due date. Never work items or repeating tasks. Ruby must be able to tell whether the task has a deadline, and never moves it past one.
- **Which day:** Ruby's code picks it, not the model. It looks at tomorrow, then at later days in the next week with nothing else dated. It doesn't know how busy a day really is.
- **After you reply:** Ruby changes the task, reads it back and tells you whether it worked. If the task changed in the meantime, it leaves it alone.

Ruby may also offer to move several tasks or change their priority, at any level. Those need your reply too, so read what the message says before you answer `go`.

**To turn it on**, you need the optional [`ruby-hands` profile](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#set-up-ruby-hands-todoist-changes), and Todoist changes set to `ask`. Check with `"$HERMES_PY" core/rubyctl.py level`. Ruby expects two weeks of practice and useful ratings before it lets you raise the level, unless you [override that](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#day-suggestions).

## Look up event dates on the web

> Look up event dates on the web? Exactly these words go to a search service: "Velvet Meridian" "Riverton". Reply "go" to this message to send them.

Ruby offers this when an item names a public event or performer and a city. The answer comes back like this:

> From the web, not verified: "Velvet Meridian" in Riverton: 2027-05-14, Lantern Hall. Source: events.invalid

- **What leaves your computer:** the words you were shown, then the addresses of up to three result pages. They go to the search and page-text providers you chose in Hermes, whose terms apply.
- **Never looked up:** work items, local-only items, and anything Ruby recognises as health-related. That check is a word list and can miss things, so read the words before you reply.
- **Take care with email.** The sender chooses the subject, so they choose the words a lookup would use.
- **The date isn't checked for you.** A page can be out of date or the event cancelled. Look at the source before you buy a ticket.
- **Limit:** three lookups a day.

**To turn it on**, install the separate `ruby-prep` profile, choose a web search provider and a page-text provider in Hermes, and resume its job. It installs paused. You also need day suggestions turned on, a local model, and a small `prep.json` file that says whose `go` counts. [Setup steps](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#install-the-prep-profile-paused) · [Exactly what goes where](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/SECURITY.md#optional-web-lookups-ruby-prep)

## What has been tested

Both were tested offline with invented data. No real Todoist change or web provider was part of those tests.
