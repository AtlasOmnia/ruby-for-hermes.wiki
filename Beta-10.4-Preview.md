# Beta 10.4: TickTick

Ruby can read today’s unfinished TickTick tasks without a manual export. For example, a task due today can be considered during a scheduled check. Ruby cannot mark it complete or change the due date.

1. Follow the [TickTick setup guide](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/TICKTICK.md) to connect the official server to the Ruby profile in Hermes. Use read-only permissions.
2. Open **Ruby Controls → Setup → Connections**, select TickTick and choose how Ruby should treat the privacy of these tasks.
3. Enable the reader. To stop future checks, disable it there. Revoking Hermes access is a separate step.

This [source preview](https://github.com/AtlasOmnia/ruby-for-hermes/tree/main) was tested offline, not against a signed-in account. The [manual CSV review](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/TICKTICK.md#review-a-ticktick-backup-locally) remains available. For other services see [Connections](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Connections).
