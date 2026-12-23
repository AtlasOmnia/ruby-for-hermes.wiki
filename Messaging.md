## Ways Ruby can reach you

| Option | What arrives | Replies |
| --- | --- | --- |
| **Telegram** | Personal reminders in a private chat with your own bot, on any phone or computer | Yes |
| **iMessage** (Mac) | Personal and work reminders, with a separate `ruby_imsg` plugin that isn't included | Yes |
| **Alert in a Hermes home channel** (Discord, Matrix, WhatsApp and others) | One fixed line. You read the suggestion on Ruby's computer | No |
| **[Host relay](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/HOST-RELAY.md)** | Ruby's text, delivered by another assistant that already has a private chat with you | Ratings and some answers, no approvals |

Ruby can't yet send its own text to a private Discord, Matrix, Signal or WhatsApp chat. [Why](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/CHANNEL-ADAPTERS.md)

A reply to `/help` proves the bot can chat. It doesn't prove Ruby has a source, a model or permission to send reminders.

### Set up Telegram

1. Finish [Quickstart Part B through step 3](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/QUICKSTART.md) and keep the jobs paused. Create a bot just for Ruby and open a private chat with it.
2. Follow [Connect your phone](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#telegram-start-with-a-private-chat) to put the bot token, your chat ID and your user ID in `~/.hermes/profiles/ruby/.env`.
3. Run `hermes -p ruby gateway status`. If nothing is running, start it with `hermes -p ruby gateway run`. Don't start a second copy. Send `/help` in the private chat.
4. Check practice results, then resume the jobs you want and switch to live messages, as in Quickstart steps 4 and 5.

**Keep the evening digest (the Shadow digest job) paused** unless you want a summary in Telegram. It can post even in practice mode.

### Get an alert instead

Hermes can post **"Ruby has a suggestion. Open Ruby to review it."** to a home channel you already use.

1. Open **Setup → Connections → Alert when a suggestion is waiting**, select **Change**, choose a platform and check the channel before you **Confirm**.
2. Read suggestions on Ruby's computer with `"$HERMES_PY" core/rubyctl.py notices review`.

- A home channel can be a group, and everyone there sees the alert.
- **It replaces Ruby's other messages**, including the morning brief and digest.
- Only personal suggestions trigger it. Work and business items, questions and offers to change something don't.
- **To go back to Telegram or iMessage**, turn the alert off, then press **Send normal messages again** in the same row. Until you do, Ruby sends nothing.
- Nothing is sent in practice mode or while Ruby's jobs are paused.
- WhatsApp's linked-device bridge is unofficial and can get an account banned. WhatsApp Cloud follows Meta's business rules. [WhatsApp details](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/INTEGRATIONS.md#where-should-ruby-alert-me)

### Reply to Ruby

Reply directly to the message you mean.

| Reply | What it does |
| --- | --- |
| `go` | Accepts that offer or plan. A late `go` applies only to what is still possible |
| `done`, `skip`, `later`, `+30` | Answers a check-in, and updates that block if you accepted the day plan |
| `tomorrow` | Moves the task to tomorrow in Todoist, if you accepted the day plan and set up `ruby-hands` |
| `undo`, as a reply to the original suggestion, "Okay, doing it now…" or the "Applied" message | Undoes a task change, within 24 hours. If the change isn't confirmed yet, Ruby says so; reply `undo` to the "Applied" message when it arrives |
| `stop`, `stop today`, `pause 2h`, `resume` | Controls interruptions |

A plain "yes" doesn't mark a task done, and `done` doesn't complete it in Todoist. If you don't answer a check-in for an accepted plan, Ruby can move that block later the same day.

### Tell Ruby what helped

React with 👍 or 👎, or reply "That was helpful" or "too much". If your channel can't do that, open **Ruby Controls → Home → Feedback → Review outputs** and choose **Useful** or **Not useful**.

![Feedback history with fictional reminders](https://raw.githubusercontent.com/AtlasOmnia/ruby-for-hermes/main/docs/images/feedback-preview.png)

Ruby stores the rating, not your sentence. A rating never approves an action. If you keep rating a daily message as unhelpful, Ruby pauses it. Silence after a confirmed delivery counts as slightly positive. [How feedback works](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/INTEGRATIONS.md#was-a-suggestion-helpful)

### Work reminders

Anything involving work goes by iMessage only, which needs a Mac. Without a checked iMessage connection, Ruby holds the whole message, even if it also covers personal items. Signing in to Messages isn't enough. Never post conversation identifiers, tokens or `.env` contents in an issue.
