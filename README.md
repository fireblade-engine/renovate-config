# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets of the fireblade-engine organization.

## Use it

Add a `renovate.json` (or `.github/renovate.json`) to the repository:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>fireblade-engine/renovate-config"]
}
```

According to Renovate's documentation on [config presets](https://docs.renovatebot.com/config-presets/), Renovate suggests a preset named `renovate-config` of the organization in the onboarding pull request of new repositories. This has not been verified for the hosted app.

Repo-specific rules stay in the repository's own file, after the `extends`.

The dependency repositories (`swift-*`) use `github>fireblade-engine/shared-actions//renovate/dependency-repo.json` instead.

## What `default.json` contains

- `config:recommended`: Renovate's recommended base.
- `labels: ["dependencies"]`: every Renovate pull request is easy to filter.
- `suppressNotifications`: no noise for ignored or edited pull requests and failed branch automerges.
- `semanticCommits: "disabled"`: the organization writes plain imperative commit messages, without Conventional Commits prefixes.

## Validate a change

```sh
npx --yes --package renovate -- renovate-config-validator --strict default.json
```

The `Validate` check runs this for every `*.json` file in the repository root (plus a `jq` well-formedness check) on every pull request and on `main`. It uses the current Renovate release, so a preset that the hosted app would reject fails the check.
