## Choose what you need to stop

| Goal | Action |
| --- | --- |
| Take a break | Choose **Home → Pause Ruby** and a duration. **Rest of today** also cancels pending questions after confirmation. |
| Store proposed reminders instead of sending them | Switch to `shadow`. A configured evening digest can still post to Telegram and the chat gateway can still reply. |
| Stop regular checks from acting and suppress the shadow digest | Set `hold` and verify `hold: ON`. |
| Stop scheduled work | Pause the Ruby jobs by ID, including the optional Mission job if registered. Review the gateway and Mission permissions separately. |
| Stop using a task source, model or inbox notifications (`main`) | Disconnect it in [Setup → Connections](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Connections), or run `rubyctl.py providers disconnect <tasks\|model\|messages\|all>` or `rubyctl.py notices disconnect --revision <REV>` with the revision `notices status` shows. Disconnecting holds that role. Ruby doesn't switch back to an older setting on its own. |

### Put a standard Mac install on hold

From the release folder, for the default Hermes home only:

```sh
HERMES_PY="$HOME/.hermes/hermes-agent/venv/bin/python"
"$HERMES_PY" core/rubyctl.py hold
"$HERMES_PY" core/rubyctl.py mode shadow
"$HERMES_PY" core/rubyctl.py status
"$HERMES_PY" core/rubyctl.py firewall status
```

For a throwaway home, append `--hermes-home "$SANDBOX/hermes"` to **each** command, using the same shell and path as setup. Check the target before making changes.

If Ruby put itself on hold, investigate the recipient, duplicate delivery or privacy warning before using `unhold`. Don't remove a service stop just to make a message go through.

### What leaves the computer (Beta 7 preview)

Practice mode is not an offline guarantee. Connected sources can read real records. For a trial without account access, use the [scripted demo](https://github.com/AtlasOmnia/ruby-for-hermes/wiki/Getting-Started).

- **Hermes model.** Ruby treats every Hermes model route as remote, even on localhost, because a local server can forward requests. You confirm the provider, endpoint, what is shared and the cost limits. WORK and local-only content is never sent. Disconnecting or revoking the model withdraws Ruby's permission. `rubyctl.py providers rollback router` restores your earlier `router.json`.
- **Inbox notifications.** Only the fixed alert text goes to the home channel. The suggestion itself stays in Ruby's local store.
- **Local context.** Imported items stay on this computer. Back up the **whole** `context/` folder, including `.tombstone-key`: once you have deleted an item, Ruby refuses a store without its key rather than forget the deletion. Uninstalling moves `context/` into `ruby-archive/`, where expiry and deletion no longer reach it.

- **Plan titles.** Work titles in messages are protected by default. Calendar titles are a separate setting. Check [both settings](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/morning-plans.md) before sharing a screen, calendar or lock-screen preview.

### Keep demo and real data apart

A strict synthetic or demo workspace rejects production sources, including Almanac's Calendar, Reminders and travel. Once the database is bound, changing the environment or removing the policy can hold checks. Restore the matching policy or start a fresh workspace. Don't reuse a demo database for real reminders.

In Beta 7, **Setup → Practice watches → Revoke** stops the fictional checks and clears active practice evidence. This isn't a way to disconnect a real account.

### Going back to Beta 5 from main

Beta 5's `rubyctl.py` refuses to upgrade over an install from `main`, because the install includes the `ruby_model` plugin, and changes nothing. Run `rubyctl.py uninstall` from the `main` checkout before installing Beta 5. Keep the `ruby-archive/` folder that uninstall creates. Beta 5 has no local context feature.

Before downgrading, review [Mission rollback](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/MISSIONS.md#stopping-and-rolling-back), [Recovery](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/RECOVERY.md) and the [plugin rollback notes](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/HERMES-MODEL.md#install-upgrade-verify-and-uninstall-pack9). For a suspected vulnerability, follow the [private reporting policy](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/SECURITY.md) rather than posting logs publicly.
