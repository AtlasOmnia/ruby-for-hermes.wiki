# Ruby Beta 10.2: offline practice

[Download the current source](https://github.com/AtlasOmnia/ruby-for-hermes/archive/refs/heads/main.zip), extract it and open a terminal in the folder containing `core`. The older Beta 5 download does not contain these examples.

## Try follow-through in Beta 10.2

A vendor moves a deadline forward. Ruby flags the change, puts the most urgent task first and leaves a snoozed task out of the briefing. In a second example, a fictional calendar confirms an orchard visit. A chat message claiming the key was handed over is only a report, not proof.

From the extracted current source on **macOS or Linux**, with Python 3.11 or newer:

```sh
(
  cd core || exit 1
  python3 -B -m examples.followthrough_scope_demo &&
  python3 -B -m examples.followthrough_trial_demo
)
```

Look for the changed deadline at tick 7, a deadline alert at tick 8 and one grouped briefing at tick 10. Ticks are simulated time. The second demo starts with consent off, opts into a temporary practice workspace and retries after a lost acknowledgement. The receipt ID should stay the same and the count should be one. The demo revokes practice consent and discards the workspace on exit.

These are **experimental source examples**, not background features of installed Ruby. The commands above need no model or connected account. They use invented records and a simulated recipient. They do not read your inbox, change your calendar, send a message or confirm real-world delivery.

## Earlier previews

[Beta 9](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/core/docs/design/beta9-simulation.md) lets you practise approvals, refusals and recovery with fictional actions. [Beta 8](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/BETA8.md) covers optional personal meeting briefs. These are separate from the examples above.
