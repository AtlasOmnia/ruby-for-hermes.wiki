## Ruby is quiet. Is something broken?

Start with `rubyctl.py status` using the same Hermes Python and home as installation. Check the profile, mode, hold state and job IDs before changing anything. A check can run successfully and decide there's nothing useful to say.

| Symptom | First check |
| --- | --- |
| `profile 'ruby' does not exist` | The temporary home needs `profiles/ruby` before the dry run. [Start here](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Getting-Started). |
| `redirected Hermes home` | Use `pwd -P` as in the practice example to resolve the physical path. |
| `plugin enable failed` or `VERIFY FAILED` | Leave jobs paused. Review the partial-install instructions in [Quickstart](https://github.com/AtlasOmnia/ruby-for-hermes/blob/v0.1.0-beta.5/docs/QUICKSTART.md) before trying again. |
| Chat works but reminders don't | Check job state and `shadow` versus `pilot`, then model, sources and active hours. [Messaging](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Messaging) |
| No morning brief | Check `rubyctl.py rhythm status`. Daily Rhythm starts off. A failed calendar read can also skip the check. |
| Checks arrive at unexpected hours | Compare your schedule to `America/New_York`, including daylight saving changes. |
| Model shows `offline` | Verify all three [router endpoints](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Sources-and-Models), not just chat completions. |
| `held` or a firewall error | Check the hold reason and workspace binding. [Recovery steps](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Privacy-and-Recovery) |
| `stale_revision` on a Mission | Read current status and review changes from other windows before resubmitting. |
| Todoist change says “Not done” | Check the task in Todoist before acting. Ruby couldn't verify the result and won't automatically repeat the write. |

### Reporting a reproducible problem

Include the release tag, host OS, container or native install, practice or live mode, expected result and a short sanitized error. Try fictional data first. Remove names, identifiers, private paths, message text and credentials. [Search existing issues](https://github.com/AtlasOmnia/ruby-for-hermes/issues) or read [Contributing](https://github.com/AtlasOmnia/ruby-for-hermes/blob/v0.1.0-beta.5/CONTRIBUTING.md).
