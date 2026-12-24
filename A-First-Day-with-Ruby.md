# A sample day with Ruby

These examples are separate options, not a sequence you have to turn on. All names and events are invented.

## Morning: would you want this message?

The [offline demo](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Getting-Started) prepares this brief:

> Your library card renewal is due today.
>
> The water bill is due today and is not on autopay.

The second line tells you why the bill needs attention. The more interesting part is the line you **don't** see. The scripted model claimed an action was complete. Look for `completed_action_claim=1` to see that Ruby dropped it, and `messages sent: 0` to confirm the brief stayed on your computer.

With real sources, the brief can also list what's coming up, such as "Waiting on: Send the signed lease — due Wed". A separate [day plan](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/morning-plans.md) might propose a time to renew the card. Reply `go` to accept it. No calendar is needed. The optional [Ruby calendar](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/CALENDAR.md) can add the times to Google Calendar.

## Midday: a better day for a task

You keep putting off a task. At the Active level or higher, Ruby might write:

> Suggested day: Mon Nov 30. Reply go and I'll move 1 Todoist task to Mon Nov 30 (undo within 24 h).

If you don't reply, nothing changes. [How suggestions work](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Suggestions-and-Web-Lookups)

## Before a meeting: what should I bring?

A calendar reminder tells you when to show up. [Prep work](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Prep-Work) gives you the agenda, a checklist and what's still missing. You read it on Ruby's computer. Ruby doesn't email anyone or book anything.

## Afternoon: what should reach my phone?

| If you want… | Choose… |
| --- | --- |
| No messages while testing | Practice mode, paused jobs and no Telegram setup. |
| The actual text in a private chat | [Telegram, Discord, Matrix, iMessage (Mac) or your main assistant](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Messaging). |
| An alert without the details | **Setup → Connections → Alert when a suggestion is waiting**. Anyone in that channel can see the alert, and on its own it replaces Ruby's other messages. |

If a message helped, react with 👍 or reply "That was helpful". If it didn't, 👎 works too.

## End of the day: change one thing

- Good timing but messages too long? Try **Style → Brief**.
- Good wording but too many interruptions? Choose **Quiet** on **Schedule**.
- Off by several hours? [Check the time zone](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Daily-Rhythm-and-Controls#use-your-own-time-zone) before changing the level.

## Overnight

If you turn on Ruby's overnight run, it sorts what it learned and ranks tomorrow's items. It sends nothing. Optional overnight ideas list things you may want ready, and you mark each one useful or not under **Goals & routines → Routines**.
