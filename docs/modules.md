# Module reference

For moderator-facing examples and menu usage, see the [moderator onboarding guide](../moderator-onboarding-guide.md). All settings and defaults are listed in the [settings reference](settings.md).

## Architecture

[devvit.json](../devvit.json) declares Devvit triggers, menu items, forms, scheduler tasks and settings. The Hono server uses [registry.ts](../src/server/registry.ts) to dispatch events to trigger handlers. Each handler is wrapped independently in a try/catch so one failure does not stop the other handlers. Menu modules register their routes; the corresponding menu/form entries must also appear in the manifest. The flair-transfer scheduler is registered in the registry.

## Trigger modules

| Module and source | Devvit triggers | Behaviour and state |
| --- | --- | --- |
| [Nonresponder Check](../src/server/trigger-modules/nonresponder-check.ts) | Post submit | Warns if none of the qualifying previous posts have a surviving OP reply to another eligible user; can additionally report repeat cases. See bounded scan details below. |
| [Flood Moderator](../src/server/trigger-modules/flood-moderator.ts) | Post submit, mod action, post delete | Tracks posts even when enforcement is disabled, evaluates rolling quota, optionally removes and comments. Post flags reflect moderator/approved status at submission and later removal/deletion state. |
| [Depth Cap](../src/server/trigger-modules/depth-cap-moderator.ts) | Comment create | Walks parent links to measure depth, starting at 1 for top-level comments; notices, locks and optionally reports the triggering comment. |
| [Self-Response](../src/server/trigger-modules/self-response-moderator.ts) | Comment create | Removes and locks author's own top-level comments; nested replies remain outside this rule. |
| [Length Moderator](../src/server/trigger-modules/length-moderator.ts) | Post submit, post flair update | Two whitespace-excluded body length limits: flair-specific maximum and minimum for link content. Flair updates recheck the maximum with a separate dedup marker. |
| [Report Moderator](../src/server/trigger-modules/report-moderator.ts) | Comment report, post report | Ignores reports only on content by AutoModerator, FloodAssistant, predatory-journal-watch, define-bot or the app account. No configuration field. |
| [Flair Transfer](../src/server/trigger-modules/flair-transfer.ts) | Post flair update; scheduler retry | Counts each qualifying post once and tracks user progress. Failed awards retry via the queue, whose scheduler runs every five minutes. Existing user flair is preserved unless overwrite is enabled. |

### Nonresponder checks

The check scans up to 50 history posts, at most 10 candidate trees, and at most 500 comments / 50 listings per tree. Incomplete scans, API failures, missing app identity and insufficient qualifying history mean no warning. The app excludes its own comments plus unknown/deleted authors; removed or spam comments do not count toward the minimum. A removed parent can still be eligible for a surviving OP reply if the parent's known author qualifies. Locked parents are excluded by default, while a lock on the OP reply itself does not disqualify it. Moderators have their own exemption setting, which takes priority over approved-user status. Other bots/apps are checked like other users, not by a name allowlist.

Warnings are distinguished, stickied and locked; the new post stays open. If all checked posts were previously warned, repeat reporting is optional and occurs after the new warning. The seven-day handled marker prevents duplicate warning submissions; warning-comment IDs expire after 180 days. Distinguished app comments starting with the current warning text provide a fallback, which may miss older warnings if the text changed. Audit logs record requested/succeeded escalation. Invalid thresholds use defaults; a blank warning suppresses the action. Pure decision logic is isolated in [nonresponder-decision.ts](../src/server/trigger-modules/nonresponder-decision.ts).

## Action modules

| Module and source | Menu | Behaviour |
| --- | --- | --- |
| [Chain Mop](../src/server/action-modules/mop-tool.ts) | Comment | Confirm remove/lock and optionally skip distinguished comments. Traverses the subtree deepest-first; removal notes record the moderator and count. |
| [Saved Responses](../src/server/action-modules/response-tool.ts) | Subreddit (manage), post/comment (apply) | Shared templates can target post, comment or both. A moderator selects and edits a response before sending as themselves or the bot. Optional bot distinction and target lock. Macros `{get_username}`, `{get_post_flair}` and `{modmail}` expand at send time. |
| [Flood Quota Checker](../src/server/action-modules/quota-viewer.ts) | Subreddit | Reads the same tracked-post data as Flood Moderator; shows which posts count, quota and next slot. Requires Flood Moderator enabled. |

## Persisted state

Redis is scoped to the app's installed subreddit. Keep existing key names when upgrading; see [privacy retention](privacy.md) and the [cutover runbook](../CUTOVER.md) for data lifecycle. Relevant key families:

| Module | Keys |
| --- | --- |
| Nonresponder | `bot:nrmod:handled:{postId}`, `bot:nrmod:warned:{postId}`, `bot:nrmod:log` |
| Flood/Quota | `flood:post:{postId}` (hash), `flood:posts` (time-sorted set), `bot:flood:handled:{postId}`, `bot:quotaviewer:session:{mod}` |
| Depth Cap | `bot:dcmod:handled:{commentId}`, `bot:chainmod:depth-log` |
| Self-Response | `bot:srmod:handled:{commentId}`, `bot:srmod:log` |
| Length | `bot:lenmod:handled:{postId}`, `bot:lenmod:flair-handled:{postId}` |
| Reports | `bot:rf:comment:{commentId}`, `bot:rf:post:{postId}` |
| Flair Transfer | `flair-transfer:post:{postId}`, `flair-transfer:user:{userId}`, `flair-transfer:retry-queue` |
| Chain Mop | `bot:chainmod:session:{username}`, `bot:chainmod:log` |
| Saved Responses | `bot:savedresponses`, `bot:savedresponses:log`, `bot:savedresponses:apply:{username}`, `bot:savedresponses:edit:{username}` |
| Operational logging | `bot:log:info`, `bot:log:warn`, `bot:log:error` (500 entries each); optional Supabase mirror |

Flood hashes retain user ID, timestamp, moderator/approved flags and tracked moderator/automatic-removal and author-deletion flags; the [Redis helper](../src/server/helpers/redis-helper.ts) implements quota calculations. Menu sessions expire after five minutes; most event dedup markers expire after one hour. Flair progress and post dedup are persistent; module audit logs are capped. The privacy policy gives the current retention details.

The [signature helper](../src/server/helpers/signature.ts) appends the configured signature as superscript words preceded by a horizontal rule. Leave the signature blank to omit it.
