## Start with one useful source

A reminder about a bill needs a due date. It doesn't need access to your inbox, calendar and entire notes collection. Start with the smallest source that answers your question, then check a practice brief before adding another.

| I want Ruby to see… | Option | What to check |
| --- | --- | --- |
| Tasks | Todoist, or Apple Reminders via [Almanac](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Almanac). In the Beta 7 preview: Hermes Kanban in **Setup → Connections → To-do list** | The hosted Todoist connector is read-only. Kanban is read-only and counts as WORK. Saving a task choice switches off the older Todoist and Reminders collectors. |
| Events | Google Calendar via Hermes, or Apple Calendar via Almanac | Omit an unavailable calendar. A configured calendar that fails can skip the entire check. |
| Mail | Apple Mail index by default, or the optional Gmail connector | Connecting Gmail does not turn on the proactive Google brief. |
| Notes | Obsidian or Apple Notes | Use Obsidian on Linux. Declare file sources under a strict firewall policy. |
| Bills | A local bills file | Check dates and missing amounts before relying on totals. |
| Background context (`main`) | Items or conversation summaries you import with `rubyctl.py context` | Off by default and stored locally. Conversation summaries are for your review only. |

[Connections](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Connections) explains what you can choose in Setup and what needs separate configuration. Before saving a task or model choice, note that this stops the morning brief and overnight dream in this preview.

Use the [configuration examples](https://github.com/AtlasOmnia/ruby-for-hermes/tree/main/core/config), the [connector guide](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/CONNECTORS.md) and, on `main`, the [provider guide](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/PROVIDERS.md). Hosted connectors are experimental. The optional Google brief shows Gmail and primary-calendar counts in a private terminal on macOS or Linux. It reads live accounts even in practice mode. It does not send a chat message.

### Does Ruby use my Hermes chat model?

Not unless you set it up. There is no automatic fallback between models, and none to a cloud service.

| Model option | Available in | Limits |
| --- | --- | --- |
| llama.cpp router (default) | Beta 5 and `main` | Needs `GET /models`, `GET /slots` and `POST /v1/chat/completions`. A server that only supports chat completions may appear offline. |
| [OpenAI-compatible client](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/LOCAL-INFERENCE.md) (`"client": "openai-local"`) | `main` only | Only a server at `http://127.0.0.1:<port>`, such as LM Studio, Ollama or vLLM. It can't prove the server is idle, so regular check-ins, the overnight dream and scan recovery do no model work with it. Tested with synthetic fixtures only. |
| [Ruby profile's Hermes model](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/HERMES-MODEL.md) | `main` only | Choose **Setup → Connections → Ruby's thinking**. Enable the `ruby_model` plugin and its trust settings yourself, then grant permission with `rubyctl.py providers permit`. Treated as remote even on localhost, with daily limits and a cost cap. WORK and local-only content, including Kanban cards, is never sent. Only regular check-ins use it. Tested against a synthetic local endpoint, not a live provider. |

If you have no model, try the [scripted demo](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Getting-Started). A regular practice check can record that no model was available. Increasing the support level won't fix connectivity.
