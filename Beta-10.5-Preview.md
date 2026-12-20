# Beta 10.5: Community updates

This is a source preview on `main`, not a new download. The Beta 5 release does not include these changes.

Keep Ruby and its feedback plugin at 0.20.1 together with Controls 0.10.1. You don’t need a relay to use these updates.

### After a Hermes update

- **Compatibility (PR [#7](https://github.com/AtlasOmnia/ruby-for-hermes/pull/7)).** From the repository root, run `"$HERMES_PY" core/rubyctl.py status` or `"$HERMES_PY" core/rubyctl.py verify` with `HERMES_PY` set to your Hermes Python interpreter. A newer, untested Hermes version can trigger a warning. If required hooks are missing, Ruby blocks installation, upgrades or rescheduling. Resolve the mismatch before retrying. See [Hermes compatibility checks](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/HERMES-COMPATIBILITY.md).
- **Hands (PR [#6](https://github.com/AtlasOmnia/ruby-for-hermes/pull/6)).** If approved changes stop moving, check the Hermes job log. A failed or refused run exits with status 1. Check the Hands configuration and data directory before retrying. A refusal for one request is not a failure of the whole run.
- **For contributors (PR [#9](https://github.com/AtlasOmnia/ruby-for-hermes/pull/9)).** Keep mission tests in a synthetic home. Use invented records, never a copy of your real profile.

### If a reminder looks wrong

- **Day Driver (PR [#8](https://github.com/AtlasOmnia/ruby-for-hermes/pull/8)).** A suppressed start nudge or end check can return on a later check. Ruby should not treat an unsent question as one you ignored.
- **Dates and conflicts (issue [#10](https://github.com/AtlasOmnia/ruby-for-hermes/issues/10)).** “Could we meet Friday?” is a proposal, not a booking. Ruby checks which obligation a date belongs to, filters expired evening slots and rechecks conflicts when records refresh. These are English-language heuristics. Check the original invitation or task before acting; don’t assume a correction in chat updates other suggestions.

### Sharing reports and changing settings

- **Privacy (issue [#1](https://github.com/AtlasOmnia/ruby-for-hermes/issues/1)).** Ruby masks more bearer tokens, signatures and share links, but redaction can miss secrets. Replace real values with fictional examples before sharing a report.
- **Controls and uninstall (issue [#2](https://github.com/AtlasOmnia/ruby-for-hermes/issues/2)).** Shorten oversized submissions. Back up your settings before uninstalling. If the file list changes, stop and investigate rather than forcing removal. Validation is not a rollback guarantee.
- **Host relay (PR [#11](https://github.com/AtlasOmnia/ruby-for-hermes/pull/11)).** Off by default. Use it only with a trusted host that checks the destination before every delivery. The [opt-in relay](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/HOST-RELAY.md) gives a trusted host responsibility for private delivery and returning receipts and replies. It can't be enabled while native notices or a saved private channel are selected; disconnect those first. While a relay is configured, it is Ruby's only message route. If already configured, `rubyctl relay disable` pauses handoffs but reserves the route. Use `rubyctl relay disconnect` before choosing another route.

**Windows:** Use a private Ruby data folder with a restrictive access control list (ACL) that new files inherit. Ruby checks these permissions but does not change them automatically.

Tested offline with synthetic fixtures and a simulated host. No live parent assistant or chat platform was part of those runs.

Windows testing covered 294 distinct checks across focused runs, including file permissions and concurrent stop requests. The full Windows suite was not run.

Thanks to [@Thaeland](https://github.com/Thaeland) for pull requests [#6](https://github.com/AtlasOmnia/ruby-for-hermes/pull/6), [#7](https://github.com/AtlasOmnia/ruby-for-hermes/pull/7), [#8](https://github.com/AtlasOmnia/ruby-for-hermes/pull/8) and [#9](https://github.com/AtlasOmnia/ruby-for-hermes/pull/9), and [@phoebsie](https://github.com/phoebsie) for pull request [#11](https://github.com/AtlasOmnia/ruby-for-hermes/pull/11).

Thanks to [@rpmalouin](https://github.com/rpmalouin) for reporting issues [#1](https://github.com/AtlasOmnia/ruby-for-hermes/issues/1) and [#2](https://github.com/AtlasOmnia/ruby-for-hermes/issues/2), and [@judah-hermes-agent](https://github.com/judah-hermes-agent) for reporting issue [#10](https://github.com/AtlasOmnia/ruby-for-hermes/issues/10).
