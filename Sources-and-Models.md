## Start with one useful source

You don't need a Mac or any Apple app for personal and business reminders. Messages about work are the exception: they go out only by iMessage, which needs a Mac. Options that need a Mac are marked **(Mac)**.

A reminder about a bill needs a due date. It doesn't need your inbox, calendar and notes. Start with the smallest source that answers your question, then check a practice brief before adding another.

| I want Ruby to see… | Option | What to check |
| --- | --- | --- |
| Tasks | Todoist, TickTick (not on Windows yet), Hermes Kanban or Apple Reminders (Mac) | Pick one. Kanban cards count as work. See [Connections](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Connections). |
| Events | Google Calendar through Hermes, or Apple Calendar (Mac) through [Almanac](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Almanac) | Leave out a calendar you can't reach. If a configured calendar fails, Ruby skips the whole check. |
| Mail | Gmail, or Apple Mail (Mac) | Normally inbox mail from the last day. Gmail gives unread subjects only. Apple Mail gives unread or flagged mail from the accounts set up in that app (Google accounts there haven't been tested), with the message text unless you turn `bodies` off. |
| Bills | A local bills file, plus dated tasks and calendar events. Ruby may also mention a bill it sees in new mail | Check dates and missing amounts. Ruby shows a missing amount rather than guessing. |
| Bills you already opened | [Deeper mail search](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#find-bills-youve-already-opened) | Off by default. Works with Apple Mail (Mac) so far. With other mail, use the bills file or your task list. It reads subjects in English, so treat it as an extra net. Run its preview first to check your spam folder. |
| Notes | Obsidian, or Apple Notes (Mac) | Folders you don't map count as work. A full date written in a short note, such as "Expires 20 May 2027", can appear in a message. |
| Weather | Open-Meteo | Sends your location to that service. |
| Travel times | Apple Calendar with Almanac (Mac) | Sends locations to Apple Maps, or to OpenStreetMap services if that fallback is on. Doesn't work with Google Calendar. |
| Conversations with your other assistants | [Your main, `business`, `work` and `work-email` Hermes profiles if they exist, plus any you add](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#what-ruby-reads-from-your-chats) | Read-only: their conversations and memory notes. Telegram and Discord: direct messages only, unless you change that. Discord is off until you add it. Needs a Mac, or [Linux 6.2 or newer](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/LINUX.md#conversation-scan-and-live-stores). |
| Background you hand over yourself | [Local context](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/CONTEXT.md) | Off by default. Check-ins can read it only with a model on this computer, and only if you turn that on. |

Most of these are set in `collectors.json` in Ruby's data folder. Start from the [example files](https://github.com/AtlasOmnia/ruby-for-hermes/tree/main/core/config) and remove the sections you don't use.

There's also a [private Google brief](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/CONNECTORS.md#google-proactive-brief-beta-4-opt-in-off-by-default) that shows Gmail and calendar counts in your own terminal on a Mac or Linux. It sends no chat message.

## Which model does Ruby use?

None until you set one up. Ruby never switches to another model by itself, and never falls back to a cloud service.

| Option | Good for | Limits |
| --- | --- | --- |
| **llama.cpp router** (default) | Everything Ruby does | Needs `GET /models` and `POST /v1/chat/completions`, plus `GET /slots` so Ruby can see when it's busy. |
| **[Ollama, LM Studio or a similar local server](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/LOCAL-INFERENCE.md)** (`"client": "openai-local"`) | Regular check-ins, daily messages, reading conversations and mail, and look-up questions | Must run at `http://127.0.0.1:<port>`. A very full day can make the morning brief fail. Ruby can't tell whether the server is busy, so the overnight run uses it only if you [allow it](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/LOCAL-INFERENCE.md#let-the-overnight-dream-use-this-server). Ollama was tried once with invented data. LM Studio hasn't been tried. |
| **[Your Hermes model](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/HERMES-MODEL.md)** | Regular check-ins, daily messages through the host relay only, and the overnight run with its own permission | Counts as remote, even on this computer. You approve what is shared, daily limits and a cost cap. Work and local-only items, work mail and notes Ruby may only point to, items without a lane, patterns learned from work, items in which Ruby recognises a secret, and earlier messages that may hold work content or such a secret are left out, and the rest is sent. A request in which Ruby still recognises a secret is not sent (`secret_detected`). Not tested with a live provider. Choosing it [stops some features](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Connections#before-you-switch). |

Pick a local model that answers without a long thinking step, and give Ollama a larger context than its default. The [recipes](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/LOCAL-INFERENCE.md#recipes-for-ollama-and-lm-studio) have the settings.

**Does Ruby write to you in another language?** Its wording checks read only English. To get a short English reminder instead of check-in wording they can't read, set [`english_only`](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#beta-113-changes).

No model yet? Try the [scripted demo](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Getting-Started). Raising the level won't fix a model that Ruby can't reach.
