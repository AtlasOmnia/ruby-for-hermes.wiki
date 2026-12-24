## Try a morning brief without connecting an account

Download the [current source](https://github.com/AtlasOmnia/ruby-for-hermes/archive/refs/heads/main.zip) or clone the repository. Don't use the files under Releases, which are older and no longer get fixes.

Extract it and open a terminal in the folder containing `core` and `demo`. Use the computer that will run Ruby, not the phone where you want to read messages. The demo uses fictional data, and you can stop after it without installing anything.

### Mac and Linux

You need Python 3.11 or newer. Check with `python3 --version`. The one that comes with your system can be older, and the demo then ends with `DEMO FAILED`.

```sh
python3 -B demo/sample_briefing.py --workdir "$(mktemp -d "${TMPDIR:-/tmp}/ruby-demo.XXXXXX")"
```

Look for **DEMO OK** and **messages sent: 0**. The sample brief mentions a library card and a water bill. A third line claims an action was already completed, and Ruby rejects it. The model is scripted, so this checks the briefing logic, not your model server.

### Windows 11

In PowerShell with Python 3.14:

```powershell
py -3.14 -m venv .ruby-demo
.\.ruby-demo\Scripts\python.exe -m pip install tzdata
.\.ruby-demo\Scripts\python.exe demo\windows_smoke.py
```

Installing `tzdata` needs a download. The test runs offline. **SMOKE OK** confirms a fictional brief and simulated Telegram replies, not live delivery or the Desktop page.

## Install Ruby

| Computer | Guide | Good to know |
| --- | --- | --- |
| Windows 11 | [Windows guide](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/WINDOWS.md) | A practice preview. Live messages and the Desktop page haven't been checked. |
| Linux or Docker | [Linux guide](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/LINUX.md) | Run the commands inside the container if Hermes lives there. |
| Mac | [Quickstart](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/QUICKSTART.md) | Part A practises in a throwaway Hermes home. Part B sets up your real `ruby` profile. |

You need Hermes 1.0 or newer. Installing turns on Ruby's `ruby_feedback` plugin in the `ruby` profile, which can download files and update Hermes' own packages, even in a throwaway home.

After installing you should see practice (`shadow`) mode and three paused jobs: Tick (the regular check), Shadow digest (the evening digest) and Dream (the overnight run). Nothing runs until you resume a job, and nothing is sent live until you switch to `pilot` yourself.

1. Install [Ruby Controls](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/controls/README.md#install--rollback) if you want the settings page.
2. Open **Home**. It offers **Give Ruby a starting point**: your time zone, one goal, one topic to mention and one to leave alone. You can skip it.
3. On **Schedule**, set your hours, and your time zone if you skipped it. After choosing a zone other than New York, [run `rubyctl.py reschedule`](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#change-rubys-time-zone).
4. [Connect one source](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Connections) and check a practice result against the original.

## Update Ruby

Download the new source and follow [Upgrading](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#upgrading). Update Ruby first, then the optional `ruby-hands`, `ruby-prep` and `ruby-calendar` profiles, then Controls, all from the same source. Your mode, settings and paused jobs stay as they are. New options stay off until you choose them.

If `ruby-hands` ends with `SETUP INCOMPLETE (installed correctly)`, the update worked. It names what's still missing, such as the Todoist token.

If you use a Hermes model and come from a version before Beta 11.10, confirm its permission once more. Until you do, Ruby makes no check-in or daily-message model request; an overnight run you allowed keeps running. [How](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#what-a-hermes-model-never-sees)

If it ends with `VERIFY FAILED: profile job count`, the new files are already installed. You probably added a job of your own to that profile. [What to do](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#if-verify-fails-after-an-upgrade)
