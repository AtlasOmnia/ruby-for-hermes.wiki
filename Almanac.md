## Apple Calendar, Reminders and travel times (Mac)

Ruby reads **Apple Calendar and Apple Reminders** herself, with no extra app. You need [Almanac](https://github.com/AtlasOmnia/almanac), a separate Mac app, only for **Apple Maps travel times**. None of this is needed for the demo, for Google Calendar or to run Ruby on Windows or Linux.

### Read Calendar and Reminders without Almanac

1. Open **Ruby Controls → Setup** and find the **Apple Calendar and Reminders** card. On a new setup, choose **Use the built-in reader…** and confirm.
2. Select **Turn on…** for Calendar or Reminders, read its effects, then **Confirm**.
3. In Terminal, from the source folder, run this once and answer the question macOS shows for **osascript**. For Reminders, replace `calendar` with `reminders`:

   ```sh
   "$HERMES_PY" core/rubyctl.py apple setup calendar --ask
   ```

4. After the next check, run `"$HERMES_PY" core/rubyctl.py apple status` to see what Ruby could read. Compare one event or reminder with the original.

If you said no, turn on full access for **osascript** under **System Settings → Privacy & Security → Calendars** or **Reminders**. Ruby reports missing access. She never treats it as an empty day.

**Already using Almanac?** Ruby keeps using it until you switch, and you can switch back. Almanac needs its own permission in the same macOS settings; the one for **osascript** doesn't cover it. [Details](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/PROVIDERS.md#apple-calendar-and-reminders-without-almanac-mac)

### Travel times

- **With Almanac:** [build it](https://github.com/AtlasOmnia/almanac#build-and-try-it), put it in `~/Applications` or `/Applications` on the Mac that runs Ruby, then turn on Travel on the same card. Travel needs Calendar.
- **Without Almanac:** Ruby can use a rough estimate from public OpenStreetMap services, if you turn on `travel.osrm` in `collectors.json`.

[Almanac settings](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/PROVIDERS.md#almanac-on-macos)

### Good to know

- Turning on a source doesn't start Ruby's jobs. Turning off Calendar also turns off travel. Reminders can't be used beside another task list.
- If you don't use a source, leave it out of `collectors.json`. A calendar that fails can stop the whole check, even when other sources work.
- Reading is all this does. Moving a reminder to another day has [its own permission](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Suggestions-and-Web-Lookups#move-a-task-to-a-better-day).

**Privacy:** these are real records, even in practice mode. Apple Calendar can include synced Google and work calendars. Travel estimates send locations to Apple Maps or OpenStreetMap services. Anything you don't map to a category counts as work.

**Tested:** reading was compared with Almanac on one real Mac and gave the same events and reminders. The macOS permission question and reminders with due dates weren't tried for real.
