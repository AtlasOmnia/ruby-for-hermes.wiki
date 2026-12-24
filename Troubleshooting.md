## Ruby is quiet. Is something broken?

Open **Home → For you**, then **Setup → Is everything working?** **Not known** means Ruby can't tell, not that everything is fine. A check can also run correctly and decide there's nothing worth saying.

For more detail, run `"$HERMES_PY" core/rubyctl.py status` with the same Hermes Python and home as when you installed it. Check the mode, hold and jobs before changing anything.

### No messages

| Symptom | First check |
| --- | --- |
| Chat works but reminders don't | Are the jobs resumed? Is the mode `pilot` rather than `shadow`? Then check the model, sources and active hours. [Messaging](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Messaging) |
| No morning brief | Run `rubyctl.py rhythm status`. Daily messages start off, and [some connection choices stop them](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Connections#before-you-switch). |
| Messages stopped by themselves | Ruby may have [paused or returned to practice mode](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Privacy-and-Recovery#if-ruby-stopped-by-itself). `status` shows which. |
| Nothing about work | Work messages are off until you [allow them](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Messaging#work-messages) for that chat. Kanban cards and folders you didn't map count as work. |
| A chosen Discord or Matrix chat gets nothing | Press **Check my channels** under **Setup → Connections → Full messages and work**. The chat must be private with you, and Matrix rooms must be unencrypted. |
| Nothing arrives through your main assistant | The **Speak through your main assistant** card says why. Restart that assistant after installing the plugin. |
| No day plan | Kanban and undated tasks need [today's picks](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#day-plans-with-any-task-list). Day plans also need a chat that can take replies. |
| No checks at all | A calendar Ruby can't read stops the whole check. Fix it or leave it out. |
| Much quieter at Max | Max asks its model only when something relevant changed or three hours have passed. To look sooner, set [`max_silence_h`](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#beta-114-changes). |
| Checks at odd hours | Compare the schedule with Ruby's time zone, then [reschedule](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Daily-Rhythm-and-Controls#use-your-own-time-zone). |
| No day suggestions or web lookups | Both need Active or higher. Todoist suggestions also need its changes at `ask`; other lists and lookups each have their own switch. [What else they need](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Suggestions-and-Web-Lookups) |

**Want to know when Ruby stops?** Turn on the check monitor. It sends one alert to a Hermes home channel if scheduled checks stop running:

```sh
"$HERMES_PY" core/rubyctl.py monitor enable --to telegram
"$HERMES_PY" core/rubyctl.py monitor test
```

It can't tell you that the computer is off, asleep or offline. [What it can't detect](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#get-an-alert-when-checks-stop)

### Installing and updating

| Symptom | First check |
| --- | --- |
| `DEMO FAILED` or a `TypeError` in an example | Run `python3 --version`. Ruby needs 3.11 or newer. |
| `profile 'ruby' does not exist` | Create it with `hermes profile create ruby`. |
| `redirected Hermes home` | The path goes through a symbolic link. Use the real one from `pwd -P`. |
| `SETUP INCOMPLETE (installed correctly)` | Not a failure. `ruby-hands` still needs what the line names, such as the Todoist token. |
| `plugin enable failed` | Leave the jobs paused and follow the partial-install steps in the [Quickstart](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/QUICKSTART.md). |
| `VERIFY FAILED: profile job count` | The files are installed. [Move jobs you added yourself](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#if-verify-fails-after-an-upgrade). |
| Controls refuses with `target_exists` | Move the old plugin folder out first. [Upgrading](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#upgrading) |

### Connections and models

| Symptom | First check |
| --- | --- |
| Model shows `offline` | For llama.cpp, check its [endpoints](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Sources-and-Models#which-model-does-ruby-use). For Ollama or LM Studio, set `"client": "openai-local"`. |
| Checks fail as `truncated`, or replies are refused as `invalid_output` | Often a thinking model that ran out of room, or too small a context. [Recipes](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/LOCAL-INFERENCE.md#recipes-for-ollama-and-lm-studio) |
| Apple Calendar or Reminders shows `no_access` | Allow **osascript** in macOS. [Steps](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Almanac#read-calendar-and-reminders-without-almanac) |
| `data_use_restricted` | Your Google account doesn't allow Ruby's reader. [What to do](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/CONNECTORS.md#if-google-reads-fail-with-data_use_restricted) |
| `provider:model:host_capability_missing` | The `ruby_model` plugin isn't enabled for the Ruby profile. `rubyctl.py status` names the missing step. |
| `model permission: stale` or "the model permission no longer matches" | The permission text changed in Beta 11.10. Run `rubyctl.py providers permit model …` again and confirm once. [Steps](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#what-a-hermes-model-never-sees) |
| `secret_detected` (in `status`, or `model:refused:secret_detected` in `dream status`) | Ruby found what looks like a password, key or other secret in a request for your Hermes model, so she sent nothing for that check. Find the item that holds it and move the secret out of it, for example to a password manager. The next check tries again. [Details](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#what-a-hermes-model-never-sees) |
| `provider:<role>:…` | A saved choice can't be used. Run `rubyctl.py providers status`, then choose again or disconnect. |
| `providers status` offers nothing | Run it with the [environment shown here](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/PROVIDERS.md#command-line). |
| `notices status` shows no options | Hermes must have one exact home channel for that platform. Threads and relays aren't offered. |

### Settings and actions

| Symptom | First check |
| --- | --- |
| **Save** is unavailable | Wait for Ruby to check the changes. Fix what the bar describes or choose **Undo changes**. |
| Goals or topics are turned off | [Turn them on](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#turn-goals-and-topics-on-or-off). |
| `held` or a firewall error | Check the hold reason. [Recovery steps](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Privacy-and-Recovery) |
| `stale_revision` in Prep work | Reload and review changes made in another window. |
| A calendar block didn't appear | Ruby's next message says whether the change was confirmed. Check **Setup → Ruby calendar**: its poll job must be on. |
| Todoist change says "Not done" | Check the task in Todoist. Ruby couldn't confirm the change and won't repeat it. |
| A reminder has the wrong date | Check the original. Ruby's date checks read English and can miss context. |

### Report a problem

Include the version or `main` commit, your operating system, practice or live mode, what you expected and a short error. Try fictional data first. Remove names, identifiers, private paths, message text and credentials. [Search existing issues](https://github.com/AtlasOmnia/ruby-for-hermes/issues) or read [Contributing](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/CONTRIBUTING.md).
