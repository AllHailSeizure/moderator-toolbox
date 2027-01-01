# Settings reference

All settings are declared in [devvit.json](../devvit.json). Subreddit settings are editable by moderators from the app's install settings page. Global settings belong to the app operator. The defaults below describe fresh installs, not any specific live subreddit.

For user-facing examples, see the [moderator guide](../moderator-onboarding-guide.md). The legacy Redis `settings:*` keys are no longer read by the app; use the installed settings.

## Optional global log mirroring

| Key | Type | Purpose |
| --- | --- | --- |
| `supabaseUrl` | string (not secret) | Project URL matching the allowed host in `devvit.json`. |
| `supabaseServiceKey` | string (secret) | Credential for inserting operational logs into `bot_logs`. |

Both settings must be present before the [logger](../src/server/helpers/logger.ts) attempts remote mirroring. Leave either unset to keep logs on Devvit only. The app posts to `/rest/v1/bot_logs` and does not retrieve data from this service. Mirroring is best-effort; Redis/console logging continues independently. Remote entries may contain action/reason, user/post/comment IDs, and additional event metadata. The [privacy policy](privacy.md) documents retention and removal requests.

Set credentials through the operator's Devvit global settings; never put actual credentials, personal tokens or session files in source, logs, issues or PRs. The separate release-only GitHub secret `DEVVIT_AUTH_TOKEN` is used by the [approved release workflow](../.github/workflows/release.yml), not by app settings or ordinary PR checks.

## Subreddit settings

A dash in the default column means no `defaultValue` is declared in the manifest (not set on a fresh install). For optional notice fields that normally means no custom message; Depth Cap uses a built-in fallback.

### General

| Key | Type | Manifest default | Purpose |
| --- | --- | --- | --- |
| `botSignature` | paragraph | I am a bot. This action was performed automatically. Contact the moderators if you have questions. | Appended to all bot comments. Leave blank for no signature. |

### Flood Moderator

| Key | Type | Manifest default | Purpose |
| --- | --- | --- | --- |
| `floodAssistantResponse` | paragraph | - | Commented when the flood assistant is triggered. |
| `floodAssistantMaxPosts` | number | `1` | Maximum number of posts allowed within the time window. Default: 1. |
| `floodAssistantWindowHours` | number | `24` | Time window in hours. Default: 24. |
| `floodAssistantIgnoreModerators` | boolean | `true` | If enabled, posts by moderators will not be removed. |
| `floodAssistantIgnoreContributors` | boolean | `true` | If enabled, posts by approved submitters will not be removed. |
| `floodAssistantIgnoreAutoRemoved` | boolean | `true` | If enabled, posts that are immediately removed will not count towards the quota. |
| `floodAssistantIgnoreRemoved` | boolean | `true` | If enabled, posts removed by moderators will not count towards the quota. |
| `floodAssistantIgnoreDeleted` | boolean | `true` | If enabled, posts deleted by the author will not count towards the quota. |
| `floodModEnabled` | boolean | `true` | Enable or disable the flood moderator. |

### Depth Cap Moderator

| Key | Type | Manifest default | Purpose |
| --- | --- | --- | --- |
| `depthCap` | number | `10` | Lock comment chains that reach this depth. Set to 0 to disable. Default: 10. |
| `depthCapResponse` | paragraph | - | Commented when a comment reaches the maximum depth cap. |
| `depthCapReport` | boolean | `true` | Submit the triggered comment as a report when the depth cap fires. Disable to prevent mod queue clogging. |
| `depthCapModEnabled` | boolean | `true` | Enable or disable the depth cap module. |
| `depthCapIgnoreModerators` | boolean | `true` | Moderators are exempt from the depth cap. |
| `depthCapIgnoreContributors` | boolean | `true` | Approved submitters are exempt from the depth cap. |

### Self-Response Moderator

| Key | Type | Manifest default | Purpose |
| --- | --- | --- | --- |
| `selfResponseResponse` | paragraph | - | Commented when a user responds to their own post. |
| `selfResponseIgnoreModerators` | boolean | `true` | If enabled, the self-response rule will not apply to moderators. |
| `selfResponseIgnoreContributors` | boolean | `true` | If enabled, the self-response rule will not apply to approved submitters. |
| `selfResponseModEnabled` | boolean | `true` | Enable or disable the self-response moderator. |

### Length Moderator

| Key | Type | Manifest default | Purpose |
| --- | --- | --- | --- |
| `lengthModEnabled` | boolean | `true` | Enable or disable the length moderator. |
| `lengthModFlairId` | string | - | Posts with this flair are subject to the maximum length limit. Leave blank to disable. |
| `lengthModMaxUnhostedLength` | number | `0` | Maximum character count for posts with the restricted flair. 0 = disabled. |
| `lengthModMinHostedLength` | number | `0` | Minimum character count for link posts. 0 = disabled. |
| `lengthModMaxUnhostedComment` | paragraph | - | Posted when a post exceeds the maximum length for its flair. |
| `lengthModMinHostedComment` | paragraph | - | Posted when a link post is below the minimum length. |

### Flair Transfer

| Key | Type | Manifest default | Purpose |
| --- | --- | --- | --- |
| `flairTransferEnabled` | boolean | `false` | Enable or disable the flair transfer module. |
| `flairTransferPostFlairTemplateId` | string | - | Post flair template ID that counts toward the transfer. |
| `flairTransferUserFlairTemplateId` | string | - | User flair template ID to award after the threshold is met. |
| `flairTransferRequiredPostCount` | number | `1` | Number of qualifying flaired posts required before awarding the user flair. |
| `flairTransferOverwriteExistingUserFlair` | boolean | `false` | Allow the module to replace an existing user flair when awarding the configured flair. |

### Nonresponder Check

| Key | Type | Manifest default | Purpose |
| --- | --- | --- | --- |
| `nonresponderModEnabled` | boolean | `true` | Enable or disable the nonresponder check (runs on post submit). |
| `nonresponderPostsToCheck` | number | `2` | Number of qualifying previous posts that must all lack an OP reply to another eligible user (1–10). Scans at most 10 candidate trees. Default: 2. |
| `nonresponderMinComments` | number | `3` | Minimum comments from other users, excluding OP, the app account, missing/deleted authors, removed/deleted/spam comments, and (by default) locked comments (1–100). Default: 3. |
| `nonresponderSkipLockedComments` | boolean | `true` | Locked comments (e.g. AutoModerator, mod notices, bots/apps) do not count toward minimum other-user comments, and OP replies to locked comments do not count as responses. Unlocked mod comments count normally. A lock on OP’s own reply does not affect engagement. |
| `nonresponderRunOnMods` | boolean | `false` | If off, moderator posts are not checked. For moderators, this setting takes precedence over Run on approved users. |
| `nonresponderRunOnApprovedUsers` | boolean | `true` | If off, approved users’ posts are not checked, except moderators when Run on moderators is on. |
| `nonresponderReportRepeat` | boolean | `true` | Reports the new post to moderators after warning when every qualifying previous post also received an app warning. |
| `nonresponderResponse` | paragraph | Responding to commenters is a subreddit rule. You did not respond on your recent qualifying posts. Please engage with the comments on this post by replying to commenters. | Commented (distinguished, stickied, locked) on the new post when the author is a nonresponder. Leave blank to post nothing. |

### Menu tools

| Key | Type | Manifest default | Purpose |
| --- | --- | --- | --- |
| `mopToolEnabled` | boolean | `true` | Enable or disable the Chain Mop action. |
| `responseToolEnabled` | boolean | `true` | Enable or disable the Saved Responses action. |

- Report Moderator has no configurable settings; it uses the built-in bot-account list.
- Flood Quota Checker uses the Flood Moderator configuration.
