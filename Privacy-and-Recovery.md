## Choose what you need to stop

| Goal | Action |
| --- | --- |
| Take a break | Use **Pause** or **Stop for today** in Controls. |
| Store proposed reminders instead of sending them | Switch to `shadow`. A configured evening digest can still post to Telegram and the chat gateway can still reply. |
| Stop regular checks from acting and suppress the shadow digest | Set `hold` and verify `hold: ON`. |
| Stop scheduled work | Pause the Ruby jobs by ID, including the optional Mission job if registered. Review the gateway and Mission permissions separately. |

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

### Keep demo and real data apart

A strict synthetic or demo workspace rejects production sources. Once the database is bound, changing the environment or removing the policy can hold checks. Restore the matching policy or start a fresh workspace. Don't reuse a demo database for real reminders.

Before downgrading, review [Mission rollback](https://github.com/AtlasOmnia/ruby-for-hermes/blob/v0.1.0-beta.5/docs/MISSIONS.md) and [Recovery](https://github.com/AtlasOmnia/ruby-for-hermes/blob/v0.1.0-beta.5/docs/RECOVERY.md). For a suspected vulnerability, follow the [private reporting policy](https://github.com/AtlasOmnia/ruby-for-hermes/blob/v0.1.0-beta.5/SECURITY.md) rather than posting logs publicly.
