## Ruby is quiet. Is something broken?

In the Beta 7 preview, open **Home → For you**, then **Setup → Is everything working?** Check the line for the problem you're seeing. **Not known** means Ruby can't tell, not that everything is fine. If a connection is missing, [check the Ruby profile and available options](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Connections).

For more detail, run `rubyctl.py status` using the same Hermes Python and home as installation. Check the profile, mode, hold state and job IDs before changing anything. A check can run successfully and decide there's nothing useful to say.

| Symptom | First check |
| --- | --- |
| `profile 'ruby' does not exist` | The temporary home needs `profiles/ruby` before the dry run. [Start here](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Getting-Started). |
| `redirected Hermes home` | Use `pwd -P` as in the practice example to resolve the physical path. |
| `plugin enable failed` or `VERIFY FAILED` | Leave jobs paused. Review the partial-install instructions in [Quickstart](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/QUICKSTART.md) before trying again. |
| Chat works but reminders don't | Check job state and `shadow` versus `pilot`, then model, sources and active hours. [Messaging](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Messaging) |
| **Save** is unavailable | Wait for Ruby to check the draft. Fix any issue the bar describes or choose **Undo changes**. Connections and Prep work have separate confirmations. |
| No practice watches | These require a strict synthetic profile in shadow mode. Opting in doesn't start a feed. [How the examples work](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Beta-7-Preview) |
| No morning brief | Check `rubyctl.py rhythm status`. Daily Rhythm starts off. A failed calendar read can also skip the check. On `main`, Daily Rhythm doesn't run while a task, model or private messaging choice is saved. A day plan is a separate proposal, not part of the brief. |
| Checks arrive at unexpected hours | Compare your schedule with Ruby's time zone (New York unless you changed it), including daylight saving changes. After changing the zone on `main`, run `rubyctl.py reschedule --dry-run`, `reschedule` and `verify`. [Time zone](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Daily-Rhythm-and-Controls) |
| Model shows `offline` | For the default client, verify all three [router endpoints](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Sources-and-Models), not just chat completions. |
| `provider:model:host_capability_missing` (`main`) | The `ruby_model` plugin isn't enabled for the Ruby profile, or failed to load. `rubyctl.py status` names the missing step, such as trust settings. |
| `provider:<role>:…` holds (`main`) | A saved choice can't be used as chosen. Ruby never substitutes another provider. Check `rubyctl.py providers status`, then choose again or disconnect. |
| `providers status` offers nothing (`main`) | Run it with `HERMES_HOME`, `PYTHONPATH` and Hermes' Python as shown in the [provider guide](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/PROVIDERS.md#command-line). |
| `notices status` shows no options (`main`) | Ruby offers only a platform whose single home channel Hermes resolves exactly. Threads, named destinations and relays aren't offered. |
| `held` or a firewall error | Check the hold reason and workspace binding. [Recovery steps](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Privacy-and-Recovery) |
| `stale_revision` on a Mission | Read current status and review changes from other windows before resubmitting. |
| Todoist change says “Not done” | Check the task in Todoist before acting. Ruby couldn't verify the result and won't automatically repeat the write. |

### Reporting a reproducible problem

Include the release tag or `main` commit, host OS, container or native install, practice or live mode, expected result and a short sanitized error. Try fictional data first. Remove names, identifiers, private paths, message text and credentials. [Search existing issues](https://github.com/AtlasOmnia/ruby-for-hermes/issues) or read [Contributing](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/CONTRIBUTING.md).
