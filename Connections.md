# What should I connect?

For the [sample brief](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Getting-Started), **nothing**. For your own reminders, start with one question: "What's due today?" If you already use a task list, connect it and check one familiar due date against the original. Add another source only when you miss something.

## Choose the smallest option that helps

| I want… | Where to set it up | What it can and cannot do |
| --- | --- | --- |
| Todoist | [Todoist reader](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/INTEGRATIONS.md#gmail-and-todoist) | Reads tasks. Ruby can change a due date after your reply, with separate setup. |
| TickTick | **Setup → Connections → TickTick**, after [signing in through Hermes](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/TICKTICK.md) | Reads today's unfinished tasks. Needs Hermes 1.0.0 or later. On Windows it has been tested only with a pretend TickTick server. Ruby can't complete or move them. You can also review a backup file offline. |
| Hermes Kanban | **Setup → Connections → To-do list** | Appears if the Ruby profile has the `kanban` toolset. Read-only. Cards have no due dates, so you [pick today's yourself](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#day-plans-with-any-task-list). They count as work, so Ruby can message you about them only where you [allow work messages](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Messaging#work-messages). |
| Gmail | [Gmail reader](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/INTEGRATIONS.md#gmail-and-todoist) | Reads unread inbox subjects, not bodies. |
| Google Calendar | [Google Calendar reader](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/CONNECTORS.md) | Reads titles, times and locations. |
| Plans on a calendar | **Setup → Ruby calendar** | Optional. Adds a day plan you accepted to a separate Google calendar that Ruby creates. [How it works](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/CALENDAR.md) |
| Apple Calendar or Reminders (Mac) | **Setup → Apple Calendar and Reminders** | [No extra app needed](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Almanac). Apple Maps travel times need the separate app Almanac. |
| Notes | **Setup → Notes** | Obsidian or any Markdown folder, Apple Notes (Mac), Notion, Evernote or Google Keep. Read-only. OneNote can't be connected. [Notes guide](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/NOTES.md) |
| Weather or bills | **Setup → Weather and bills** | Search for a city, or point Ruby at a bills file. |
| Conversations with other assistants | **Setup → Conversations** | Choose which apps and assistants Ruby may read. |
| Apple Mail (Mac) | [Source settings](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Sources-and-Models) | Set in a local file. |
| Help deciding what to say | [Model setup](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Sources-and-Models#which-model-does-ruby-use) | A local model, or your Hermes model through **Setup → Connections → Ruby's thinking**. |
| Messages from Ruby | [Telegram, Discord, Matrix or iMessage (Mac)](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Messaging) | **Setup → Connections → Full messages and work** shows where personal and work messages go. |
| Messages through your main assistant | **Setup → Connections → Speak through your main assistant** | [How it works](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Messaging#speak-through-your-main-assistant) |
| Just an alert | **Setup → Connections → Alert when a suggestion is waiting** | One fixed alert in a Hermes home channel. You read the suggestion on Ruby's computer. |

Use one task list at a time. Choosing Kanban switches Todoist and Reminders off. TickTick is refused until you turn the others off.

**Which privacy category?** For Gmail, Google Calendar, Todoist and TickTick, one category covers the whole account. Choose `work` for a mixed account. Work goes only to a private chat where you [allowed work messages](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Messaging#work-messages), or by iMessage, and a Hermes model isn't asked about it. Without either, Ruby leaves work items out and still sends the personal ones.

**Which computer matters?** The one running Ruby, not your phone. You can read Telegram messages on any phone or computer. Rows marked **(Mac)** need Ruby to run on a Mac. [Linux and Docker](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/LINUX.md) are supported, and [Windows 11](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/WINDOWS.md) is a practice preview.

## Before you switch

Some choices stop features you may rely on:

| If you choose… | These stop |
| --- | --- |
| Hermes Kanban | The overnight run |
| A Hermes model | Daily messages (unless your [main assistant or another relay](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/HOST-RELAY.md) carries them), day planning, Max support, the overnight run, overnight ideas, sorting mail and reading your other assistants' conversations. You can [allow the overnight run separately](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/HERMES-MODEL.md#the-overnight-dream-off-by-default). |
| The alert, on its own | All of Ruby's other messages, including the digest, plus day planning and Max support. A private chat chosen under **Full messages and work** keeps the messages it can carry |
| The [host relay](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/HOST-RELAY.md) | Every other way of sending messages. Set up in a terminal, it also stops day planning and Max support. Set up in Controls through your main assistant, it carries them |

Todoist, TickTick, Apple Calendar and Reminders, Gmail, Google Calendar and a local model don't cause this. Discord and Matrix chats carry messages one way, so day plans and Max support don't run there.

**Regular check-ins carry on.** With a Hermes model, Ruby leaves work items out and asks about the rest.

**To go back after using the alert**, turn it off, then press **Send normal messages again** in the same row. Until you do, Ruby sends nothing, unless you chose a chat under **Full messages and work**.

## Choose one in Ruby Controls

![Setup showing health checks and connection rows with fictional settings.](https://raw.githubusercontent.com/AtlasOmnia/ruby-for-hermes/main/docs/images/controls-setup.png)

1. Open **Ruby Controls** in the **ruby** profile and go to **Setup → Connections**. Ruby lists what that Hermes profile already offers. You don't enter passwords here.
2. Select **Change**, pick an option and select **Review choice**. Check the account, destination and effects, then **Confirm**. TickTick has its own short form.
3. Check **Setup → Is everything working?** A saved choice isn't proof of access. A Hermes model also needs a [plugin and a permission](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/HERMES-MODEL.md) that Controls can't grant.
4. Keep scheduled jobs paused until you've checked the source and the recipient.

**To disconnect:** choose **Change → Disconnect → Confirm**. TickTick has its own **Turn off** button. This doesn't sign you out of Hermes. Ruby holds that role instead of going back to an older setting. To go back to a task list or local model you had before, run the matching line from the repository root:

```sh
"$HERMES_PY" core/rubyctl.py providers resume-collector todoist    # or: reminders
"$HERMES_PY" core/rubyctl.py providers rollback router
```

## If you get stuck

- **Nothing to choose?** Check the Ruby profile, not your usual chat profile. For alerts, Hermes must have exactly one home channel for that platform.
- **Google reads fail with `data_use_restricted`?** Some accounts connected through Hermes refuse Ruby's readers, and a refused calendar holds every check. [What to do](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/CONNECTORS.md#if-google-reads-fail-with-data_use_restricted)
- **Changed or unavailable?** Check the account and destination, then review and select again. A changed model route needs new permission.
- **No brief after a switch?** See [Before you switch](#before-you-switch), then [Troubleshooting](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Troubleshooting).

[Provider details](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/PROVIDERS.md) · [Privacy and recovery](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Privacy-and-Recovery)
