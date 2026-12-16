## What's in Beta 6 on main?

**Beta 6 is development work on `main`, not a release.** There is no Beta 6 tag or release download yet, and nothing here is a release date. The [Beta 5 prerelease](https://github.com/AtlasOmnia/ruby-for-hermes/releases/tag/v0.1.0-beta.5) remains available. Every Beta 6 item is opt-in and was tested offline with synthetic data, not with live accounts, live model providers or live message delivery.

| Question | In Beta 5 | On `main` (Beta 6 in development) |
| --- | --- | --- |
| Do I have to use Todoist? | No for the demo. Apple Reminders is another Mac source. Approved task changes are Todoist-specific. | You can choose Hermes Kanban as a read-only task source in **Controls → Choices**. Kanban cards count as WORK. Day plans and task changes remain Todoist-only. |
| Can I use my existing model? | Scheduled checks expect a local llama.cpp router. | Two opt-in additions: an OpenAI-compatible client for a server at `127.0.0.1`, which can't power regular check-ins because it can't prove the server is idle, and the Ruby profile's main Hermes model through the `ruby_model` plugin, which you enable yourself. Ruby treats every Hermes route as remote and never sends WORK or local-only content to it. |
| Can Ruby use my time zone? | Scheduling uses New York time. | Choose an IANA zone in Controls, then run `rubyctl.py reschedule`. New York remains the default. |
| Can I use Discord or Matrix? | Don't rely on those channels for Ruby reminders. | Not for private chat yet: Hermes doesn't yet let Ruby's scheduled check send through a gateway or confirm a one-to-one chat. Instead, **inbox notifications** let Hermes post one fixed alert to a connected platform's home channel. You read the suggestion locally. |
| Will Ruby find Almanac? | The Mac integration requires a separate app and manual configuration. | **Controls → Choices → Almanac** looks for the optional app and lets you choose Calendar, Reminders and travel separately. Detection doesn't open the app or grant access. Almanac stays optional. |
| Can I provide background information without requesting a notification? | External intake already handles notification candidates. | Local context is off by default. You can import short items or conversation summaries you exported, review them, and delete or revoke them. Conversation summaries never feed prompts or messages. |

### Known limits on main

- While a task, model or messaging choice is saved, Daily Rhythm (including the morning brief), Day Driver and Max support don't run. A model or task choice also holds the overnight dream.
- Only regular check-ins can use a Hermes model. Other model features stay off with it.
- Inbox notifications replace Ruby's other proactive messages, including the digest, while selected. They have no delivery receipt, and replies approve nothing.
- Provider choices were checked offline on macOS only.

Details: [provider guide](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/PROVIDERS.md) · [what is still missing](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/PROVIDER-RUNTIME.md#paths-that-are-fenced-not-wired) · [community discussion](https://github.com/AtlasOmnia/ruby-for-hermes/issues/3). Check [published releases](https://github.com/AtlasOmnia/ruby-for-hermes/releases) before changing a working setup.
