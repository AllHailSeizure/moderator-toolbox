# Moderator Toolbox

Moderator Toolbox enforces posting and comment rules in the background. When a thread needs a mod, you can clean up a whole comment chain or pull up a saved reply from the menu.

## From the Mod Menu

- **Chain Mop** can remove and lock a whole comment chain in one go. You can spare distinguished comments.
- **Saved Responses** gives your team a shared set of replies. Edit one before sending it as yourself or as the bot.
- **Flood Quota** shows which posts count toward a user's quota and when their next slot opens up.

## In the Background

- **Flood Moderator** removes posts that put someone over your posting limit in a rolling window.
- **Nonresponder Check** warns people who keep posting without replying to commenters on their previous posts. Repeat cases can go to the mod queue.
- **Depth Cap** locks replies that hit your comment depth limit. **Self-Response Moderator** removes and locks top-level comments from the post author.
- **Length Moderator** caps post length for a selected flair and can require a minimum write-up on posts with links.
- **Flair Transfer** awards user flair after someone makes enough posts with a chosen post flair.
- **Report Moderator** ignores reports on posts and comments from specific bot accounts, including AutoModerator.

## Fetch Domains

- `eimdgqymjwfljtapnuyl.supabase.co` - Optional operational log mirroring to the operator's Supabase `bot_logs` table (REST). This provides off-platform relational log storage beyond Devvit's local Redis logs; it is used only when both global logging settings are configured. Log entries may include moderation event metadata and IDs. See the [privacy policy](https://allhailseizure.github.io/moderator-toolbox/privacy/) and [logging configuration](docs/settings.md#optional-global-log-mirroring).

## Documentation and development

- [Moderator guide](moderator-onboarding-guide.md) - using the tools and automatic rules.
- [Module reference](docs/modules.md) and [settings reference](docs/settings.md) - implementation, configuration and defaults.
- [Cutover runbook](CUTOVER.md) - read before replacing the combined app; journal checks and `!define` are now separate apps in the source tree.

With Node.js 24, install locked dependencies and run the local checks (no Reddit login):

```sh
npm ci
npm run check
```

See [contributor setup and testing](CONTRIBUTING.md) and the shared [Devvit app template](https://github.com/AllHailSeizure/devvit-app-template#offline-testing-brief). Live playtesting is reserved for Nate. Publishing is separate: the [release workflow](.github/workflows/release.yml) is manually dispatched on `master` only after Nate approves the release and the version bump is merged.

Built by AllHailSeizure.

[Moderator Guide](https://github.com/AllHailSeizure/moderator-toolbox/blob/master/moderator-onboarding-guide.md) · [Terms of Service](https://allhailseizure.github.io/moderator-toolbox/terms/) · [Privacy Policy](https://allhailseizure.github.io/moderator-toolbox/privacy/)
