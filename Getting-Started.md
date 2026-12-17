## Try a morning brief without connecting an account

Choose a version first:

- **Beta 5 (tagged prerelease, older controls):** download **Source code (zip)** from the [Beta 5 release](https://github.com/AtlasOmnia/ruby-for-hermes/releases/tag/v0.1.0-beta.5).
- **Beta 7 (unreleased preview, the screens in this wiki):** use **Code → Download ZIP** on [`main`](https://github.com/AtlasOmnia/ruby-for-hermes), or clone the repository. `main` can change at any time. The demo uses fictional data. You can stop after the demo without installing Ruby.

Extract it and open a terminal in the folder containing `core` and `demo`. Choose the machine that runs Ruby, not the phone where you want to read messages.

### macOS and Linux

With Python 3.11 or newer (no Hermes installation needed for this demo):

```sh
python3 -B demo/sample_briefing.py --workdir "$(mktemp -d "${TMPDIR:-/tmp}/ruby-demo.XXXXXX")"
```

Look for **DEMO OK** and **messages sent: 0**. The sample brief mentions a library card and a water bill. A third line claims an action was already completed. Ruby rejects that line. The model is scripted, so this checks the briefing logic, not your model server.

### macOS

To see what installation would change, stay in the same shell and preview a disposable profile:

```sh
HERMES_PY="$HOME/.hermes/hermes-agent/venv/bin/python"  # requires Hermes installed here
SANDBOX="$(cd "$(mktemp -d "${TMPDIR:-/tmp}/ruby-practice.XXXXXX")" && pwd -P)"
mkdir -p "$SANDBOX/hermes/profiles/ruby"
"$HERMES_PY" core/rubyctl.py install --dry-run --hermes-home "$SANDBOX/hermes"
```

Check for `DRY RUN`, the temporary path, `shadow`, and paused Tick, Shadow digest and Dream jobs. No mission job should be created. On `main`, installation also copies the opt-in `ruby_model` plugin into the Ruby profile but never enables it. For installation, continue with [Quickstart, Part A](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/QUICKSTART.md). Installing enables Ruby's `ruby_feedback` plugin, which can download dependencies and update Hermes even with a temporary home.

### Linux and Docker

Use [Linux setup](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/LINUX.md). Run commands inside the container if Hermes lives there. The documented container uses `/opt/hermes/.venv/bin/python` and `/opt/data` as the Hermes root, not `/opt/data/profiles/ruby`. Check your own mounts first. Apple collectors, Almanac and iMessage need a Mac.

### Windows 11 practice preview

In PowerShell with Python 3.14:

```powershell
py -3.14 -m venv .ruby-demo
.\.ruby-demo\Scripts\python.exe -m pip install tzdata
.\.ruby-demo\Scripts\python.exe demo\windows_smoke.py
```

Installing `tzdata` needs a download. The smoke test runs offline. **SMOKE OK** confirms a fictional brief and simulated Telegram replies, not live delivery or the Desktop UI. [Windows guide](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/WINDOWS.md)

### After the demo

[Read the sample day](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/A-First-Day-with-Ruby) or [tour the five places in Ruby Controls](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Home#five-places-in-ruby-controls). Controls is a separate [Desktop add-on](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/controls/README.md). Check [Connections](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Connections) before using a real account.
