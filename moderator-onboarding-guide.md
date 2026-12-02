# Moderator Toolbox — Moderator Onboarding Guide

Moderator Toolbox enforces subreddit rules in the background and gives the mod team menu tools for cleaning up comment chains, sending saved replies, and checking posting quotas.

Use the app's subreddit settings to change limits, exemptions, and bot messages. The defaults below are for a fresh install.

## Automatic Rules

### Responding to Commenters (Nonresponder Check)

When someone submits a new post, the bot looks for their two most recent qualifying posts in the subreddit. By default, each needs at least three comments from other users. If the author replied to another user on either post, the check stops. Otherwise, the bot leaves a distinguished, stickied, locked reminder on the new post and leaves the post open.

A surviving reply to another user's comment counts as engagement. A top-level comment from the author is outside this check. Comments from the app itself, comments with missing or deleted authors, and removed or spam comments are excluded from the three-comment minimum. A reply to a later-removed comment can still count if the other author's name is available. By default, the bot also skips locked comments when counting toward the minimum or checking for a reply to another user. A lock on the author's own reply has no effect.

Moderators are exempt by default. Approved submitters are checked by default, and the moderator setting takes precedence for users in both groups. The bot skips the warning if it cannot find enough qualifying posts or cannot read the comments it needs.

If every previous post used in the check already received a warning, **Report repeat nonresponders** also sends the new post to the mod queue. This is on by default. The bot tracks warnings for 180 days and can also recognize a distinguished warning that still starts with the current warning text. Clear **Warning comment** to suppress both the warning and report.

### Posting Quota (Flood Moderator)

The default is one counted post per person in a rolling 24-hour window. The bot removes new posts over the limit. Set **Max posts** and **Window (hours)** under **Flood Assistant** to change the quota. Fill in **Flood assistant triggered comment** if you want the bot to explain a removal.

By default, posts made by moderators and approved submitters stay out of the count, as do tracked bot removals, moderator removals, and author deletions. Each exclusion has its own setting. Use [Flood Quota](#flood-quota-checker) to see which posts count for a particular user.

### Comment Depth Cap (Depth Cap Moderator)

When a reply reaches the configured maximum depth, the bot leaves a notice and locks that reply. A top-level comment is depth 1. The default cap is 10, and moderators and approved submitters are exempt by default.

The bot also reports the capped comment to the mod queue by default. Turn off **Submit report to mod queue** to keep the lock and notice without the report. A blank notice field uses the built-in message. Set the maximum depth to 0 or turn off **Depth Cap — Enable** to disable the rule.

### OP Self-Replies (Self-Response Moderator)

The bot removes and locks top-level comments from the author of the post. They can still reply to other comments. Moderators and approved submitters are exempt by default. Set **Self-response triggered comment** if you want the bot to leave an explanation.

### Post Length Limits (Length Moderator)

Both limits start at 0. Set a character limit above 0 to turn on that check. The bot counts characters in the post body, excluding whitespace.

- **Max unhosted length (characters)** caps posts with the configured **Restricted flair template ID**. The cap is also checked when a post receives that flair later.
- **Min hosted length (characters)** sets a minimum for link posts and posts with a URL in the body. It applies regardless of flair.

The bot removes and locks posts that break either rule. Each rule has its own optional removal message.

### Flair Transfer

Award user flair when someone reaches a milestone, such as three posts that receive a **Verified** post flair. Turn on **Flair Transfer — Enable**, enter the source post flair and target user flair template IDs, and set **Required qualifying posts**.

The app counts a post when it receives the source flair through a flair update. Each post can count once, and moderators are exempt. Existing user flair is kept by default. Turn on **Overwrite existing user flair** if the award should replace it.

### Ignoring Bot Reports (Report Moderator)

The bot ignores reports on posts and comments by AutoModerator, FloodAssistant, Predatory Journal Watch, Define Bot, and the Toolbox account itself. This rule runs automatically.

## Menu Tools

### Chain Mop

Open **Chain Mop** from the comment where you want the cleanup to start. It acts on that comment and all replies below it.

- **Remove comments** is selected by default.
- **Lock comments** prevents new replies. Select both options to remove and lock the chain.
- **Skip distinguished comments** lets you leave distinguished comments alone while cleaning up the replies around them.

Select **Mop** to apply the changes. For removals, the app adds a mod note to the selected comment with your username and the number of comments removed.

### Saved Responses

Use **Saved Responses** in the subreddit menu to add, edit, or delete templates in the team's library. Choose whether each template is available on posts, comments, or both.

To use a template, choose **Saved Responses** on the post or comment, pick the response, and edit the message if needed. Under **Post comment as**, pick **Bot** to reply from the app account or **Moderator (you)** to reply from your own account. **Distinguish comment** applies to bot replies. **Lock target** locks the post or comment you're replying to.

| Shortcut | Fills in |
| --- | --- |
| `{get_username}` | The target author as `u/username` |
| `{get_post_flair}` | The post's flair text, even for a reply to a comment |
| `{modmail}` | A link to the subreddit's modmail |

> Hi {get_username}, your post was removed because it doesn't meet the requirements for the {get_post_flair} flair. Send us a {modmail} if you think we got it wrong.

### Flood Quota Checker

Choose **Flood Quota** from the subreddit menu and enter the username without `u/`. The checker shows tracked posts in the current window, which ones count, the user's total against the limit, and when the next slot opens. The checker requires **Flood Moderator — Enable**.

## Common Questions

**A post or comment was removed. Where can I see why?** Check the mod log and look for a bot notice on the item. The rules with optional removal messages only leave a notice when a message is configured.

**How do I make a quota exception?** Approve the individual post to restore it. For an ongoing exception, add the user as an approved submitter and leave **Ignore contributors** on. The quota uses the submitter status recorded when each post was made.

**I want to change what the bot does. Where are the settings?** Open Moderator Toolbox's settings for your subreddit. Look for the rule or tool by name. The quota and its exclusions are under **Flood Assistant**.

Questions about the app? Contact u/AllHailSeizure.
