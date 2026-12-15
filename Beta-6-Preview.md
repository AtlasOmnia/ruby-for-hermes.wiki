## What's changing after Beta 5?

**Development preview, not installation instructions.** The goal is to let Ruby fit the Hermes setup you already use. The items below are being explored or developed. They are not a release commitment.

| Question | In Beta 5 | Direction for Beta 6 |
| --- | --- | --- |
| Do I have to use Todoist? | No for the demo. Apple Reminders is another Mac source. Approved task changes are Todoist-specific. | Choose a task provider and distinguish reading from permission to make changes. |
| Can I use my existing model? | Scheduled checks expect a local llama.cpp router. | Broader model compatibility, keeping local use as the default and remote inference opt-in. |
| Can Ruby use my time zone? | Scheduling uses New York time. | Apply a chosen zone consistently to checks, quiet hours and overnight processing. |
| Can I use Discord or Matrix? | Don't rely on those channels for Ruby reminders. | Support more Hermes channels where private delivery and replies can be verified. This depends on Hermes capabilities. |
| Will Ruby find Almanac? | The Mac integration requires a separate app and manual configuration. | Detect the optional app in **Controls → Choices** and let you choose Calendar, Reminders and travel separately. Detection alone should not authorize access. |
| Can I provide background information without requesting a notification? | External intake already handles notification candidates. | Separate background context from a request to interrupt, with controls for expiry and removal. |

See [the community discussion](https://github.com/AtlasOmnia/ruby-for-hermes/issues/3) for the questions behind this work. Check [published releases](https://github.com/AtlasOmnia/ruby-for-hermes/releases) before changing a working setup.
