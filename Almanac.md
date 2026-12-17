## Do I need Almanac?

Only if you want **Apple Calendar, Apple Reminders or Apple Maps travel times** through Ruby's Mac integration. Almanac is a separate, optional macOS app. It isn't bundled with Ruby, Ruby never installs it, and you don't need it to try the demo, use Google Calendar, prepare a meeting from a local agenda or run Ruby on Windows or Linux.

### If you don't have Almanac

1. In the Ruby workspace's `collectors.json`, omit `reminders` and `travel`.
2. Omit `calendar` too unless you've set up the [Google Calendar connector](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/CONNECTORS.md).
3. Check the next practice run. A failed calendar read can prevent the whole check, even when other sources work.

### If you already have it on your Mac

**In the Beta 7 preview:** open **Ruby Controls → Setup → Almanac** in the Ruby profile. Ruby looks for the app in `~/Applications` or `/Applications`. **Detected** only means the app was found. Ruby doesn't open it, check its permissions or confirm it's the app you trust. Below [Connections](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Connections), select **Turn on…** for one source, read its effects, then **Confirm**. Almanac still needs the relevant macOS permission when Ruby reads that source. Repeat only for the sources you want. Nothing here starts jobs. Disconnecting Calendar also turns off travel. [Almanac on macOS](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/PROVIDERS.md#almanac-on-macos)

**On Beta 5:** use the [Beta 5 examples](https://github.com/AtlasOmnia/ruby-for-hermes/tree/v0.1.0-beta.5/core/config) for the Mac running Ruby.

Either way, start with one source. For Calendar, compare a known event time against the original. For Reminders, check one dated item. For travel, use an event with a location and check the estimate separately. A successful calendar read doesn't establish that the other two work.

**Privacy:** These collectors read live data. Calendar can include synced Google and work calendars, and travel estimates can send locations to Apple Maps. Unmapped items count as WORK. A strict demo workspace should reject these sources. Keep practice fixtures separate from your real workspace. See [Privacy and recovery](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Privacy-and-Recovery).
