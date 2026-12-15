## Do I need Almanac?

Only if you want **Apple Calendar, Apple Reminders or Apple Maps travel times** through Ruby's Mac integration. Almanac is a separate macOS app. It isn't bundled with Ruby, and you don't need it to try the demo, use Google Calendar or prepare a meeting from a local agenda.

### If you don't have Almanac

1. In the Ruby workspace's `collectors.json`, omit `reminders` and `travel`.
2. Omit `calendar` too unless you've set up the [Google Calendar connector](https://github.com/AtlasOmnia/ruby-for-hermes/blob/v0.1.0-beta.5/docs/CONNECTORS.md).
3. Check the next practice run. A failed calendar read can prevent the whole check, even when other sources work.

### If you already have it on your Mac

Use the [Beta 5 examples](https://github.com/AtlasOmnia/ruby-for-hermes/tree/v0.1.0-beta.5/core/config) for the Mac running Ruby. Start with one source. For Calendar, compare a known event time against the original. For Reminders, check one dated item. For travel, use an event with a location and check the estimate separately. A successful calendar read doesn't establish that the other two work.

**Privacy:** These collectors read live data. A strict demo workspace should reject them. Keep practice fixtures separate from your real workspace. See [Privacy and recovery](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Privacy-and-Recovery).

Looking for **Controls → Choices**? That's [development work](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Beta-6-Preview), not a Beta 5 setup step.
