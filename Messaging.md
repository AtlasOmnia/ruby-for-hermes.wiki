## Chat and scheduled reminders are separate

A reply to `/help` proves the bot can chat. It doesn't prove Ruby has a usable source, a working model or permission to send a scheduled reminder.

| Option | What it delivers | Replies |
| --- | --- | --- |
| Telegram (Beta 5 and `main`) | Ruby's personal reminders in a private chat with your own bot | Fixed reply words such as `done`, `skip` and `go` |
| iMessage (Beta 5 and `main`) | WORK and personal reminders, with the separate `ruby_imsg` plugin | As above |
| Inbox notifications (`main` only) | One fixed alert in a Hermes home channel. You read the suggestion locally. | None. Replies and reactions approve nothing. |
| Discord, Matrix, Signal private chat | Not available yet | — |

### Personal reminders with Telegram on a Mac host

1. Complete [Quickstart Part B through step 3](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/QUICKSTART.md). Keep jobs paused. Use a dedicated bot and start a private conversation with it.
2. Follow [Connect your phone](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/README.md#connect-your-phone) to set `TELEGRAM_BOT_TOKEN`, `TELEGRAM_HOME_CHANNEL` and `TELEGRAM_ALLOWED_USERS` in `~/.hermes/profiles/ruby/.env`. The home channel is the destination. Allowed users control who can reply. Use your numeric ID for the private chat, not a username or bot ID.
3. Run `hermes -p ruby gateway status`. If no Ruby gateway is running, start it with `hermes -p ruby gateway run`. Don't start a second copy. Test `/help` in the private chat.
4. Check practice results and your intended recipient. Follow Quickstart steps 4–5 to resume selected jobs and separately opt into live reminders. **Keep the digest paused unless you want a Telegram summary even in practice mode.**

### Inbox notifications through Hermes (`main` only)

For any platform already connected to the Ruby profile with a home channel, Hermes can post **“Ruby has a suggestion. Open Ruby to review it.”** No extra plugin or bot token is needed.

1. Open **Controls → Choices → Inbox notifications**, review the platform's home channel and confirm. From a terminal, `"$HERMES_PY" core/rubyctl.py notices status` shows the options and the exact `select` command.
2. Read the suggestions themselves on the Ruby computer with `"$HERMES_PY" core/rubyctl.py notices review`.

Before you choose it:

- **It isn't private delivery.** A home channel can be a group, and everyone there can see that you received an alert. Ruby gets no delivery receipt.
- **It replaces other proactive messages**, including the digest, while selected. Don't choose it if you rely on those.
- **WORK suggestions and action proposals are excluded.** Replies and reactions approve nothing.
- **Nothing is handed over** in practice mode or while Ruby's jobs are paused.
- **Disconnecting holds delivery.** It doesn't switch back to Telegram. A notice already handed to Hermes may still arrive. A changed home channel needs a new selection.

Only offline tests with stand-in chat adapters have exercised this; delivery through a live gateway hasn't been verified. [Inbox notifications guide](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/PROVIDERS.md#inbox-notifications-through-hermes)

### Discord, Matrix and Signal

Ruby can't use these for private reminders yet. Hermes doesn't yet let Ruby's scheduled check send through a gateway or confirm that a chat has only you in it, so **Controls → Choices** offers no private messaging option. [Why](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/CHANNEL-ADAPTERS.md)

### Reply in context

Reply `go` to an offer or plan. Reply `done` or `skip` to its check-in. A plain `yes` doesn't mark a task done. Use `pause 2h`, `stop today` or `resume` to manage interruptions. Don't assume a check-in updated an external task manager.

### Work reminders

Any WORK item makes the whole message iMessage-only. Without a verified binding, Ruby holds it rather than routing it to Telegram or an inbox notification. The separate `ruby_imsg` plugin isn't included. Signing into Messages alone isn't enough. Never post conversation identifiers, tokens or `.env` contents in an issue.
