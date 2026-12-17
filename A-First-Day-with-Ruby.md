# A first day with Ruby

Start with the morning brief. The other examples are separate options, not a sequence you have to enable. This guide describes `main` (Beta 7 preview).

## Morning: would you want this message?

Run the [offline demo](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Getting-Started). It uses invented records and scripted model answers. Look for two lines under **prepared brief**:

> Your library card renewal is due today.
>
> The water bill is due today and is not on autopay.

The second line tells you why the bill needs attention. The more interesting part is the line you **don't** see. The model claimed an action was complete. Look for `completed_action_claim=1` to see that Ruby dropped it, and `messages sent: 0` to confirm the brief stayed local. This tests the filter, not a live model's judgment.

A separate [day plan](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/morning-plans.md) might propose time to renew the card. That's not part of the demo. In a configured plan, replying `go` can put blocks on your calendar. Read the proposed times first.

## Before a meeting: what should I bring?

A calendar reminder tells you when to show up. If you want a checklist instead, try the [renewal meeting Mission](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Missions). You supply the agenda, permitted sources and decision deadline. Open the resulting packet and pick one claim to check against its source. If a price is missing, look under **Missing evidence** before relying on the recommendation.

Missions start off. Preparing a packet doesn't send an email or book anything. Increasing the support level doesn't grant permission to act.

## Afternoon: what should reach my phone?

| If you want… | Choose… |
| --- | --- |
| No messages while testing | Stay in practice mode, keep jobs paused and leave the digest disconnected. |
| A heads-up in a connected Discord home channel | In **Setup → Connections → Alert when a suggestion is waiting**, review the destination before confirming. Anyone in that channel can see the alert. |
| The actual text in a private conversation | Read the [private messaging setup](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Messaging) before choosing a delivery method. Discord alerts are not private chat. |

The inbox alert says **“Ruby has a suggestion. Open Ruby to review it.”** Read the suggestion locally with `rubyctl.py notices review`. A reply or reaction grants no approval. Selecting alerts replaces other proactive messages, including the digest. For a walkthrough of the commands, see the [provider guide](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/PROVIDERS.md#inbox-notifications-through-hermes).

## End of the day: change one thing

If you liked the timing but found the messages long, try **Style → Brief**. If the wording was fine but you were interrupted too often, choose **Quiet** on **Schedule**. If the timing was off by several hours, [check the time zone and reschedule](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Daily-Rhythm-and-Controls) before changing the support level.
