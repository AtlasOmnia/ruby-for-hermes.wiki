# Ruby Beta 10.3: Integrations & Feedback

Ruby reminds you, “The library books are due Friday.” You can react to the original message, reply “That was helpful” or send 👍 as a reply. If you received only a generic alert, use **Ruby Controls → Home → Feedback → Review outputs** instead. Pick **Useful** or **Not useful**. You can change your mind later. There is no feedback command to learn.

![Feedback history with fictional reminders](https://github.com/AtlasOmnia/ruby-for-hermes/raw/main/docs/images/feedback-preview.png)

## What Ruby learns

A positive or negative rating matters more than silence. If delivery was confirmed and you didn’t react, the suggestion category gets a little positive credit. An unconfirmed delivery gets none. A rating never authorizes a task edit. Repeated negative ratings on daily briefs can pause that slot. Some history entries keep a rating for review only.

Ruby needs to verify who replied and exactly which message they replied to. Original Telegram delivery and the optional iMessage adapter support reactions. Short direct replies work on verified paths, not as general sentiment analysis. A generic alert has no message receipt that Ruby can safely match. Output history shows retained records, not a full transcript. Text can be hidden if it’s protected, missing or cannot be verified.

## Connect one service at a time

- [Messaging](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Messaging): choose an eligible Hermes home destination. WhatsApp’s linked-device bridge is unofficial and carries account risk. WhatsApp Cloud is separate and subject to Meta’s business messaging rules. A group can see the generic alert. This replaces other proactive messages while selected.
- [Gmail and Todoist](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/INTEGRATIONS.md): connect in the Ruby profile, then preview and confirm the reader with the correct account alias and privacy category. Practice mode can still read real accounts.
- [TickTick](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/TICKTICK.md): review a CSV backup locally. This is not live sync.
- [Apple Reminders](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/INTEGRATIONS.md#apple-reminders): use Almanac on a Mac for scheduled checks or the optional Hermes Mobile skill for an on-demand iPhone check. Grant read access only. This does not add native feedback to iOS push notifications.

Use the [source on main](https://github.com/AtlasOmnia/ruby-for-hermes/tree/main) with the matching core and Controls. The [Beta 5 download](https://github.com/AtlasOmnia/ruby-for-hermes/releases/tag/v0.1.0-beta.5) predates these features. Offline tests with fictional data do not establish live delivery. [Setup and privacy limits](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/INTEGRATIONS.md) · [Earlier offline practice](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Beta-10.2-Preview)
