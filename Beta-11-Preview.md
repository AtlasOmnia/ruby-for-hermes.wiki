# Beta 11: Levels, suggestions and web lookups

This is a source preview on `main`, not a new download. The Beta 5 release does not include these changes.

Use Ruby and its feedback plugin at 0.21.0 together with Controls 0.11.0. To move an existing install forward, follow [Upgrading](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#upgrading).

### What changes when you pick a level

- **Each level now has its own rules**, not only its own numbers. Quiet keeps the original rules. Ruby may ask 1 question a day at Quiet and Balanced, 2 at Active, and 3 at Close and Max. **Schedule** shows what the chosen level does in one sentence. See [what each level does](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#what-each-level-does).
- **Max checks in every 30 minutes**, even when nothing changed. Once Ruby is live, its own suggestions and questions are at least an hour apart, unless an event starts within the hour or it is time to leave. Practice mode is not spaced.

### Suggestions you accept with one reply

- **A new day for a task.** From Active up, Ruby can suggest a new due day for one Todoist task while Todoist changes are set to ask. Code picks the day, not the model. Reply `go` to accept. See [day suggestions](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#day-suggestions).
- **Reminders written from the record.** When Ruby rewrites a message, the reminder line comes from the task or bill itself, for example “was due today at 8:15 AM”.
- **Fewer garbled messages.** Before a message goes out, Ruby removes sentences that promise an action nothing approved, offer a lookup that isn't set up, or claim urgency the item's own dates don't support. If it can't name the item afterwards, it sends nothing, except for something time-critical. These checks recognise English phrasings only.

### Web lookups for event dates (optional)

Web lookups run in a separate `ruby-prep` profile that installs paused. It uses the search and page-text providers you choose for that profile in Hermes. You read the exact words before anything is sent, and answers are labelled “From the web, not verified”. Ruby never looks up work, local-only, pointer-only or recognised health items. See [web lookups](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#web-lookups-for-events-optional-ruby-prep-profile).

### Your own profile names

If your Hermes profiles have their own names, set `profile_names` in `scan.json`. A profile that fills a work role is always treated as work. Ruby refuses profile folders that are symlinked or that overlap another profile. See [use your own Hermes profile names](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#use-your-own-hermes-profile-names).

### Before you upgrade

- **Checks take longer.** With the default llama.cpp client, Ruby's judge now asks its model to think before answering. Add `"thinking": false` to `judge.json` in Ruby's data folder to turn that off.
- **Extra jobs make verify fail.** `upgrade` copies the files and then runs `verify`, which expects only Ruby's own jobs in that profile. If you added jobs of your own there, the files are installed but verify reports a job-count mismatch. See [if verify fails after an upgrade](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/USER-GUIDE.md#if-verify-fails-after-an-upgrade).
- **Controls has no in-place upgrade.** Move the old plugin folder out first, as the upgrade guide describes.

### What was and wasn't tested

Tested offline on macOS with synthetic fixtures, a scripted model and fake web services. It was not tested with a real web provider or real Todoist changes, and not run on Linux or Windows.

Apart from the tests, it has been installed and run in one maintainer's profile on macOS, where messages delivered over iMessage were observed. Web lookups were not turned on there.

An evaluation with a real local model on fictional cases did not meet its own pass rule: at Max the model often sent a message where the case expected silence. A rerun with the hourly spacing in place gave the same result. Whether the level rules make Ruby more useful is not established.
