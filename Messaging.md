## Chat and scheduled reminders are separate

A reply to `/help` proves the bot can chat. It doesn't prove Ruby has a usable source, a working model or permission to send a scheduled reminder.

### Personal reminders with Telegram on a Mac host

1. Complete [Quickstart Part B through step 3](https://github.com/AtlasOmnia/ruby-for-hermes/blob/v0.1.0-beta.5/docs/QUICKSTART.md). Keep jobs paused. Use a dedicated bot and start a private conversation with it.
2. Follow [Connect your phone](https://github.com/AtlasOmnia/ruby-for-hermes/blob/v0.1.0-beta.5/README.md#connect-your-phone) to set `TELEGRAM_BOT_TOKEN`, `TELEGRAM_HOME_CHANNEL` and `TELEGRAM_ALLOWED_USERS` in `~/.hermes/profiles/ruby/.env`. The home channel is the destination. Allowed users control who can reply. Use your numeric ID for the private chat, not a username or bot ID.
3. Run `hermes -p ruby gateway status`. If no Ruby gateway is running, start it with `hermes -p ruby gateway run`. Don't start a second copy. Test `/help` in the private chat.
4. Check practice results and your intended recipient. Follow Quickstart steps 4–5 to resume selected jobs and separately opt into live reminders. **Keep the digest paused unless you want a Telegram summary even in practice mode.**

### Reply in context

Reply `go` to an offer or plan. Reply `done` or `skip` to its check-in. A plain `yes` doesn't mark a task done. Use `pause 2h`, `stop today` or `resume` to manage interruptions. Don't assume a check-in updated an external task manager.

### Work reminders

Any WORK item makes the whole message iMessage-only. Without a verified binding, Ruby holds it rather than routing it to Telegram. The separate `ruby_imsg` plugin isn't included. Signing into Messages alone isn't enough. Never post conversation identifiers, tokens or `.env` contents in an issue.
