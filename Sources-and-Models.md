## Start with one useful source

A reminder about a bill needs a due date. It doesn't need access to your inbox, calendar and entire notes collection. Start with the smallest source that answers your question, then check a practice brief before adding another.

| I want Ruby to see… | Beta 5 option | What to check |
| --- | --- | --- |
| Tasks | Todoist, or Apple Reminders via [Almanac](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Almanac) | The hosted Todoist connector is read-only. |
| Events | Google Calendar via Hermes, or Apple Calendar via Almanac | Omit an unavailable calendar. A configured calendar that fails can skip the entire check. |
| Mail | Apple Mail index by default, or the optional Gmail connector | Connecting Gmail does not turn on the proactive Google brief. |
| Notes | Obsidian or Apple Notes | Use Obsidian on Linux. Declare file sources under a strict firewall policy. |
| Bills | A local bills file | Check dates and missing amounts before relying on totals. |

Use the [configuration examples](https://github.com/AtlasOmnia/ruby-for-hermes/tree/v0.1.0-beta.5/core/config) and [connector guide](https://github.com/AtlasOmnia/ruby-for-hermes/blob/v0.1.0-beta.5/docs/CONNECTORS.md). Hosted connectors are experimental. The optional Google brief shows Gmail and primary-calendar counts in a private terminal on macOS or Linux. It does not send a chat message.

### Does Ruby use my Hermes chat model?

Don't assume so. Beta 5's proactive checks expect a local llama.cpp router with `GET /models`, `GET /slots` and `POST /v1/chat/completions`. A server that only supports chat completions may appear offline. Ollama and LM Studio are not verified replacements. There is no automatic cloud fallback.

If you have no model, try the [scripted demo](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Getting-Started). A regular practice check can record that no model was available. Increasing the support level won't fix connectivity.
