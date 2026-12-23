## Do I need Almanac?

Only if you want **Apple Calendar, Apple Reminders or Apple Maps travel times**. [Almanac](https://github.com/AtlasOmnia/almanac) is a separate, optional Mac app. Ruby doesn't include or install it. You don't need it for the demo, for Google Calendar or to run Ruby on Windows or Linux.

### If you don't have Almanac

In `collectors.json` in Ruby's data folder, leave out `reminders` and `travel`. Leave out `calendar` too, unless you use the [Google Calendar reader](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/CONNECTORS.md). A calendar that fails can stop the whole check, even when other sources work.

### Connect it

1. [Build Almanac](https://github.com/AtlasOmnia/almanac#build-and-try-it) and put it in `~/Applications` or `/Applications` on the Mac that runs Ruby.
2. Open **Ruby Controls → Setup** and find the **Almanac** card. **Detected** means only that the app was found.
3. Select **Turn on…** for one source, read its effects, then **Confirm**.
4. Allow Almanac under **System Settings → Privacy & Security → Calendars** or **Reminders** when Ruby first reads that source.
5. Compare one event or reminder with the original before turning on the next source.

Turning on a source doesn't start Ruby's jobs. Turning off Calendar also turns off travel. Reminders can't be used beside another task list. [Details and settings](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/PROVIDERS.md#almanac-on-macos)

**Privacy:** these are real records, even in practice mode. Apple Calendar can include synced Google and work calendars. Travel estimates can send locations to Apple Maps. Anything you don't map to a category counts as work.
