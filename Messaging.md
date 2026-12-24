## Ways Ruby can reach you

| Option | What arrives | Replies |
| --- | --- | --- |
| **Telegram** | Ruby's text in a private chat with her own bot, on any phone or computer | Yes |
| **iMessage** (Mac) | Ruby's text through the Messages app | Yes, with the included `ruby_imsg` plugin turned on |
| **Discord or Matrix** | Ruby's text in a private chat, through Hermes | No, so no day plans or Max support |
| **Your main assistant** | Ruby's text, starting with "Ruby:", in a private Telegram, Discord or Matrix chat you already have with that assistant | Yes. Approving changes there is off until you allow it |
| **Alert in a Hermes home channel** (Discord, Matrix, WhatsApp and others) | One fixed line. You read the suggestion on Ruby's computer | No |

Matrix works only in rooms without encryption. Signal, WhatsApp and other services can carry only the alert. [Why](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/CHANNEL-ADAPTERS.md)

A reply to `/help` proves the bot can chat. It doesn't prove Ruby has a source, a model or permission to send reminders.

### Set up Telegram

1. Finish [Quickstart Part B through step 3](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/QUICKSTART.md) and keep the jobs paused. Create a bot just for Ruby and open a private chat with it.
2. Follow [Connect your phone](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#telegram-start-with-a-private-chat) to put the bot token, your chat ID and your user ID in `~/.hermes/profiles/ruby/.env`.
3. Run `hermes -p ruby gateway status`. If nothing is running, start it with `hermes -p ruby gateway run`. Don't start a second copy. Send `/help` in the private chat.
4. Check practice results, then resume the jobs you want and switch to live messages, as in Quickstart steps 4 and 5.

**Keep the evening digest (the Shadow digest job) paused** unless you want a summary sent to the chat Ruby uses. It can post even in practice mode.

### Set up iMessage (Mac)

You need a Mac signed in to Messages, an existing one-person iMessage chat and the free [`imsg`](https://github.com/openclaw/imsg) command, version 0.20.0. From the source folder, run:

```sh
"$HERMES_PY" core/rubyctl.py imessage setup
```

It lists your one-person chats, shows the one you pick and sends one test message only after you type `yes`. Ruby then sends by iMessage. Replies and reactions are a separate step. An iMessage setup you already have stays as it is. [Permissions, replies and removal](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/IMESSAGE.md)

### Use a private Discord or Matrix chat

1. In Hermes, make the private chat the home channel for that service in the `ruby` profile.
2. Open **Setup → Connections → Full messages and work** and press **Check my channels**. Ruby asks the service whether the chat is really private with you.
3. Pick the chat under **Private channel** and press **Use for personal messages**. Check the service and destination, then **Confirm**.

Ruby checks again before each message. If the chat stops being private, she sends nothing there, and nowhere else instead. [Details](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#work-messages-on-private-channels)

### Speak through your main assistant

If your main assistant is another Hermes profile on the same computer, it can deliver Ruby's messages in the chat you already use.

1. Open **Setup → Connections → Speak through your main assistant** and choose the assistant.
2. Press **Install the Ruby plugin in …**, then restart that assistant.
3. Choose its private chat, press **Send a test message** and reply to it. Your reply tells Ruby who you are.
4. Press **Refresh**, then **Turn on**, and confirm. If Ruby refuses, first turn off the alert or disconnect the chat you chose for full messages.

- While it's on, it's the only way Ruby sends messages. **Turn off** brings back your earlier Telegram or iMessage chat if nothing about it changed. Otherwise Ruby holds messages until you choose a way.
- Replies to a "Ruby:" message go to Ruby. So does an exact answer, such as `yes` or `go`, when just one of her messages is waiting, even if you don't quote it. Everything else goes to your assistant.
- `stop` and `pause` don't reach Ruby there. Use **Home → Pause Ruby** in Ruby Controls.
- Work and local-only items never go this way.
- **Allow approvals from …** is a separate choice, so `go` and `undo` can change things there. Leave it off if any of your assistants can run terminal commands, because such a program could send Ruby what looks like your reply.

[How it works](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/HOST-RELAY.md#through-your-main-assistant-ruby-controls). A relay set up in a terminal instead takes ratings and some answers, but no approvals.

### Get an alert instead

Hermes can post **"Ruby has a suggestion. Open Ruby to review it."** to a home channel you already use.

1. Open **Setup → Connections → Alert when a suggestion is waiting**, select **Change**, choose a platform and check the channel before you **Confirm**.
2. Read suggestions on Ruby's computer with `"$HERMES_PY" core/rubyctl.py notices review`.

- A home channel can be a group, and everyone there sees the alert.
- **On its own, it replaces Ruby's other messages**, including the morning brief and digest. A private chat chosen under **Full messages and work** can still carry them.
- Only personal suggestions trigger it. Work and business items, questions and offers to change something don't.
- **To go back to Telegram or iMessage**, turn the alert off, then press **Send normal messages again** in the same row. Until you do, Ruby sends nothing, unless you chose a chat under **Full messages and work**.
- Nothing is sent in practice mode or while Ruby's jobs are paused.
- WhatsApp's linked-device bridge is unofficial and can get an account banned. WhatsApp Cloud follows Meta's business rules. [WhatsApp details](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/INTEGRATIONS.md#where-should-ruby-alert-me)

### Reply to Ruby

Reply directly to the message you mean.

| Reply | What it does |
| --- | --- |
| `go` | Accepts that offer or plan. A late `go` applies only to what is still possible |
| `done`, `skip`, `later`, `+30` | Answers a check-in, and updates that block if you accepted the day plan |
| `tomorrow` | Takes the task out of today's accepted plan. In Todoist and Apple Reminders it can also move the due date, if you [allowed that change](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Suggestions-and-Web-Lookups#move-a-task-to-a-better-day) |
| `undo`, as a reply to the original suggestion, "Okay, doing it now…" or the "Applied" message | Undoes a task change, within 24 hours. If the change isn't confirmed yet, Ruby says so; reply `undo` to the "Applied" message when it arrives |
| `stop`, `stop today`, `pause 2h`, `resume` | Controls interruptions, in Ruby's own Telegram or iMessage chat |

A plain "yes" doesn't mark a task done, and `done` doesn't complete it in Todoist. If you don't answer a check-in for an accepted plan, Ruby can move that block later the same day.

### Tell Ruby what helped

React with 👍 or 👎, or reply "That was helpful" or "too much". If your channel can't do that, open **Ruby Controls → Home → Feedback → Review outputs** and choose **Useful** or **Not useful**.

![Feedback history with fictional reminders](https://raw.githubusercontent.com/AtlasOmnia/ruby-for-hermes/main/docs/images/feedback-preview.png)

Ruby stores the rating, not your sentence. A rating never approves an action. If you keep rating a daily message as unhelpful, Ruby pauses it. Silence after a confirmed delivery counts as slightly positive. [How feedback works](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/INTEGRATIONS.md#was-a-suggestion-helpful)

<a name="work-reminders"></a>

### Work messages

Work messages are off in Telegram, Discord and Matrix until you allow them:

1. Open **Setup → Connections → Full messages and work**.
2. Press **Check my channels** and pick the chat you use under **Private channel**.
3. Press **Allow work messages**, read the warning about the service and your employer's rules, then **Confirm**.

**Turn work messages off** takes one press. Until you allow them, Ruby leaves work items out and still sends the personal ones. iMessage carries work as before. Items marked local-only go by iMessage only.

Never post conversation identifiers, tokens or `.env` contents in an issue.

### What has been tested

These ways to send were tested with invented data and stand-in services. A real Telegram, Discord or Matrix message, a real assistant, and iMessage setup on another Mac weren't part of those tests.
