## Choose what you need to stop

| Goal | Action |
| --- | --- |
| Take a break | **Home → Pause Ruby** and a duration, or `pause 2h` in Ruby's own Telegram or iMessage chat. **Rest of today** also cancels pending questions. |
| Store messages instead of sending them | Switch to `shadow` (practice). The evening digest can still post to the chat Ruby uses, and the chat can still reply. |
| Stop checks and the digest | Set `hold` and check for `hold: ON`. |
| Stop scheduled work completely | [Pause the jobs by ID](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/RECOVERY.md#4-pause-the-scheduled-jobs). If you use the check monitor, turn it off first. |
| Stop using a connection | [Disconnect it](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Connections#choose-one-in-ruby-controls). Ruby doesn't go back to an older setting by itself. |
| Remove Ruby | [Uninstall](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/RECOVERY.md#7-uninstall). Ruby's records move to `ruby-archive/`. |

<a name="put-a-standard-mac-install-on-hold"></a>

### Put Ruby on hold

From the source folder on a Mac or a standard Linux install:

```sh
HERMES_PY="$HOME/.hermes/hermes-agent/venv/bin/python"
"$HERMES_PY" core/rubyctl.py hold
"$HERMES_PY" core/rubyctl.py mode shadow
"$HERMES_PY" core/rubyctl.py status
```

On Windows, from the source folder in PowerShell:

```powershell
$HermesPy = "$env:LOCALAPPDATA\hermes\hermes-agent\venv\Scripts\python.exe"
& $HermesPy core\rubyctl.py hold
& $HermesPy core\rubyctl.py mode shadow
& $HermesPy core\rubyctl.py status
```

In Docker, use the Python and Hermes folder from the [Linux guide](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/LINUX.md). Add `--hermes-home <path>` to each command for another Hermes home. `unhold` ends the hold.

### If Ruby stopped by itself

- **On hold and back in practice mode:** it does this after a wrong recipient, a duplicate or a privacy problem. Find out why, then run `unhold`, and `mode pilot` if you want live messages again.
- **Back in practice mode:** fewer than half of at least 15 rated messages were useful. Switch back with `mode pilot` when you're ready.
- **Service stop:** an iMessage went out as SMS, so Ruby stopped all sending. `unhold` doesn't clear this. [How to clear it](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/RECOVERY.md#3-imessage-service-stop)

## What leaves your computer

Practice mode isn't offline. Connected sources read real records. For a trial without accounts, use the [demo](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Getting-Started).

| If you use… | What leaves |
| --- | --- |
| A local model for check-ins | Nothing, as long as that server doesn't forward requests |
| Chat with Ruby | What you write, plus Ruby's recent open messages, including work ones. They go to the chat model set for the `ruby` profile in Hermes, which may be hosted. |
| A Hermes model for check-ins | Check-in content, and daily messages if your main assistant or another relay carries them. Work and local-only items, work mail and notes Ruby may only point to, items without a lane, patterns learned from work, items in which Ruby recognises a secret, and earlier messages that may hold work content or such a secret are left out. If Ruby still recognises a secret anywhere in a request, nothing is sent (`secret_detected`). The overnight run sends only with its own permission. Ruby treats every Hermes model as remote. You approve what is shared and the limits. |
| Telegram, Discord, Matrix, iMessage or your main assistant | The messages Ruby sends you, including work ones where you allowed them, and the evening digest if you leave it on |
| Ruby calendar | Plans you accept, as blocks with a fixed title, to Google |
| Notion, Evernote or live Google Keep | Read requests to that service |
| Prep work with public research on | Requests to the public pages you allowed |
| The alert | One fixed line. The suggestion stays on this computer. |
| Travel times or weather | Locations, to Apple Maps, OpenStreetMap services or Open-Meteo |
| [Web lookups](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Suggestions-and-Web-Lookups#look-up-event-dates-on-the-web) | The words you approved and the page addresses |
| The check monitor | One fixed line when checks stop |

Ruby collects no analytics. [The full list](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/SECURITY.md#network-access)

### Work and private items

- Work text goes only to a private chat where you [allowed it](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Messaging#work-messages), or by iMessage. Local-only items go by iMessage only. Check-ins send neither to a Hermes model. Notes and calendars you don't map count as work.
- Work task names in day-plan messages are hidden by default. Calendar titles have [their own setting](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/morning-plans.md#choose-where-names-can-appear).
- Ruby blocks messages that seem to hold a password or key. It can miss some, so replace real values before sharing a report.

### Local context

Items you [import yourself](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/CONTEXT.md) stay on this computer. Back up the **whole** `context/` folder, including `.tombstone-key`. Once you've deleted an item, Ruby refuses a store without its key. Uninstalling moves the folder into `ruby-archive/`, where expiry and deletion no longer reach it.

### Keep demo and real data apart

A workspace marked as demo or synthetic refuses real sources and never sends. You can't switch it to real use later, so start a new workspace instead. [How to mark one](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#keeping-demo-data-apart-opt-in)

### Go back to an earlier version

Follow [Recovery](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/RECOVERY.md#6-go-back-to-an-earlier-ruby-version). An older Ruby can refuse newer settings and pause its checks, so read the [changelog](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/CHANGELOG.md) for the versions you're crossing first.

For a suspected vulnerability, use the [private reporting policy](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/SECURITY.md#reporting-a-vulnerability) rather than posting logs publicly.
