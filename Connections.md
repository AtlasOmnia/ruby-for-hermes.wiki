# What should I connect?

For the [sample brief](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Getting-Started), **nothing**. For your own reminders, start with one question: “What's due today?” Try a local bills file before giving Ruby access to mail. If you already use a task list, check one familiar due date against the original.

For today’s unfinished TickTick tasks, see [Beta 10.4: TickTick](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Beta-10.4-Preview).

For Gmail, Todoist, TickTick backups, iPhone Reminders and WhatsApp, see [Beta 10.3: Integrations & Feedback](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Beta-10.3-Preview).

## Choose the smallest option that helps

| I want… | Where to start | What it can and cannot do |
| --- | --- | --- |
| My Hermes tasks | **Setup → Connections → To-do list** | Hermes Kanban appears if the Ruby profile has the `kanban` toolset. Read-only. Cards count as work (WORK), not personal tasks. Choosing it stops Ruby reading the older Todoist and Reminders sources. It doesn't enable day plans or task edits. |
| Todoist, Google Calendar or Gmail | [Hosted readers](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/CONNECTORS.md), configured separately | Experimental reads, not permission to edit tasks or send mail. The ordinary Gmail reader sees unread inbox subjects, not bodies. Google Calendar can include titles and locations. The privacy category applies to the whole account: choose `work` for mixed or sensitive accounts to keep that text out of Telegram and the Hermes model. A private Google count in a terminal is a live read, not a chat alert. For accounts requiring no training, leave Google mail and calendar out of scheduled checks. |
| Apple events, reminders or travel times | **Setup → Almanac**, below Connections | [Separate Mac app](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Almanac). Turn on just the source you want. Travel requires Calendar and can send locations to Apple Maps. |
| Bills or notes | [Source settings](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Sources-and-Models) | Local bills file, Obsidian or Apple Notes on Mac. Choose only files you want Ruby to read. |
| Help deciding what to say | [Local model setup](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Sources-and-Models) or **Ruby's thinking** | The default uses a local llama.cpp router. Choosing the Ruby profile's Hermes model also needs a plugin and separate permission. Ruby treats it as remote, even on this computer. WORK and local-only content are excluded. Review the destination and spending limits first. |
| Private reminders | [Set up messaging separately](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Messaging) | **Where Ruby texts you** currently offers no private route. Telegram is for personal reminders. WORK needs a verified iMessage setup with a separate Mac plugin. Without it Ruby holds the message. |
| Just a heads-up | **Alert when a suggestion is waiting** | A fixed alert goes to one Hermes home channel, which could be a group. Read the suggestion locally. No WORK, action proposals, approvals or delivery receipt. This replaces other proactive messages, including the digest. |

**Which computer matters?** The one running Ruby, not your phone. The Connections options were checked offline on macOS, not with live accounts. On [Linux or Docker](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/LINUX.md), use non-Apple sources. [Windows 11](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/WINDOWS.md) is a practice preview; don't count on the Desktop interface or live messaging there.

## Choose one connection

![Setup showing health checks and the four Connections rows with fictional settings.](https://raw.githubusercontent.com/AtlasOmnia/ruby-for-hermes/main/docs/images/controls-setup.png)

1. Open **Ruby Controls** in the **ruby** profile. Go to **Setup → Connections**. Ruby lists supported options already set up in that Hermes profile. You don't enter passwords here.
2. Before switching, check what you rely on. **Saving a task, model or private messaging choice stops Daily Rhythm (including the morning brief), Day Driver and Max support in this preview.** A task or model choice also stops the overnight dream. If you need those features, keep your existing setup.
3. Select **Change**, pick an option and select **Review choice** (or **Review change**). Check the account, destination and effects. Choose **Confirm** only if they match.
4. Check **Setup → Is everything working?** A saved choice isn't proof of access. For a Hermes model, follow the [plugin and permission steps](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/HERMES-MODEL.md), including `rubyctl.py providers permit`. Controls cannot grant that permission.
5. Keep scheduled jobs paused while you check the source and recipient. [Quickstart](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/QUICKSTART.md) separates practice checks, resuming jobs and allowing live messages. A resumed Telegram digest can post even in practice mode.

**To disconnect:** choose **Change → Disconnect → Confirm**. This doesn't sign you out of Hermes. Ruby holds that role instead of silently restoring old settings. Disconnecting a model withdraws permission. An alert already handed to Hermes may still arrive.

**Returning to an existing task source?** Disconnect the task choice first. From `core/`, using the [provider guide’s Python environment](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/PROVIDERS.md), run `python rubyctl.py providers resume-collector todoist` or `python rubyctl.py providers resume-collector reminders` for the source you already configured.

## If you get stuck

- **Nothing to choose?** Check the Ruby profile, not your usual chat profile. For alerts, Hermes must identify one exact home channel. A thread or relay won't work. For private messages, an empty list is expected.
- **Changed or unavailable?** Check the account and destination again. If they are correct, review and select again. A changed model route needs new permission. Don't share tokens in support requests.
- **No brief after a switch?** Check the limits above before changing your hours. [Troubleshooting](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Troubleshooting) covers the status commands.
- **Looking for a mail or hotel watch?** **Setup → Practice watches** is for fictional records only in a strict synthetic practice profile. Opting in doesn't connect an inbox, start checks or change a booking. [Preview examples](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Beta-7-Preview).

[Provider details](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/PROVIDERS.md) · [Current limits](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/PROVIDER-RUNTIME.md#paths-that-are-fenced-not-wired) · [Privacy and recovery](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Privacy-and-Recovery)
