# amlmarketplaces/twilio

Claude Code marketplace federating all `@amlplugins/twilio-*` plugins.

## Install

Add to your project's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "aml-twilio": {
      "source": { "source": "github", "repo": "amlmarketplaces/twilio" }
    }
  },
  "enabledPlugins": {
      "twilio-conversations@aml-twilio": true,
      "twilio-flex@aml-twilio": true,
      "twilio-lookup@aml-twilio": true,
      "twilio-messaging@aml-twilio": true,
      "twilio-notify@aml-twilio": true
    }
}
```

Then launch Claude Code in the project. The marketplace is fetched from `amlmarketplaces/twilio`, cached under `~/.claude/plugins/cache/aml-twilio/`, and each enabled plugin is loaded from its `amlplugins` source repo.

## Plugins (11 total)

- `twilio-conversations` — [@amlplugins/twilio-conversations](https://github.com/amlplugins/twilio-conversations)
- `twilio-flex` — [@amlplugins/twilio-flex](https://github.com/amlplugins/twilio-flex)
- `twilio-lookup` — [@amlplugins/twilio-lookup](https://github.com/amlplugins/twilio-lookup)
- `twilio-messaging` — [@amlplugins/twilio-messaging](https://github.com/amlplugins/twilio-messaging)
- `twilio-notify` — [@amlplugins/twilio-notify](https://github.com/amlplugins/twilio-notify)
- `twilio-studio` — [@amlplugins/twilio-studio](https://github.com/amlplugins/twilio-studio)
- `twilio-sync` — [@amlplugins/twilio-sync](https://github.com/amlplugins/twilio-sync)
- `twilio-taskrouter` — [@amlplugins/twilio-taskrouter](https://github.com/amlplugins/twilio-taskrouter)
- `twilio-verify` — [@amlplugins/twilio-verify](https://github.com/amlplugins/twilio-verify)
- `twilio-video` — [@amlplugins/twilio-video](https://github.com/amlplugins/twilio-video)
- `twilio-voice` — [@amlplugins/twilio-voice](https://github.com/amlplugins/twilio-voice)

## Related

- npm packages: `@amlplugins/twilio-*` published to GitHub Packages (`https://npm.pkg.github.com`).
- Aggregating parent: [`amlmarketplaces/aml`](https://github.com/amlmarketplaces/aml) — federates every `@amlplugins/*` plugin under a single marketplace.
- AML topology: see `.claude/rules/definitions/ageni.md` § "GitHub Topology" — this repository is a Tier-4 HUB-INSTANCE under the `amlmarketplaces/` Tier-3 HUB-ORGANIZATION.

> Built by `.claude/skills/aml/metateam/marketplace/test/cross-org-amlmarketplaces-batch.mjs`.
