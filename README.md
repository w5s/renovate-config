<!-- AUTO-GENERATED-CONTENT:START (PKG_JSON:template=# W5S Renovate configuration) -->

# W5S Renovate configuration

<!-- AUTO-GENERATED-CONTENT:END -->

[![License][license-image]][license-url]

<!-- AUTO-GENERATED-CONTENT:START (PKG_JSON:template=> ${description}&unknownTxt= ) -->

> Renovate configuration presets

<!-- AUTO-GENERATED-CONTENT:END -->

## Getting Started - App Installation

- [for GitHub](https://docs.renovatebot.com/install-github-app/)
- [for GitLab](https://docs.renovatebot.com/install-gitlab-app/)
  - go to [Renovate Dashboard](https://app.renovatebot.com/dashboard) to add your project,
  - accept Renovate Bot PR

## Features

- ✅ Automerge only when safe
  - When a Dev-class dependency (npm `devDependencies` or pnpm named catalog `dev`) is self-validated by CI
  - When project is following semantic-versioning and well maintained
- 🚄 Focus on productivity
  - The configuration should not overburden the team by creating a great amount of PR, it should be a safe way to automate and save time
- ✓ Main Supported Technologies
  - NodeJS
  - Docker
  - React Native & Ionic (no upgrade for native dependencies)
- 🗓️ Scheduled to run outside working hours (night and weekend)

Lock file maintenance is exempt from Renovate's minimum release age check because
the package manager regenerates the lockfile without providing Renovate release
timestamps for each update. Configure a minimum release age in your package
manager as well if you want to protect lockfile and transitive dependency updates.
Digest updates (pinned GitHub Actions, Docker images) are exempt for the same
reason: a digest has no release timestamp, so the check would stay pending forever.
The usual Renovate release age rules still apply to regular dependency updates.
See [Renovate's minimum release age documentation](https://docs.renovatebot.com/key-concepts/minimum-release-age/)
for package manager support.

## Usage

### 1. Select repository archetype : Application / Library / Legacy ?

#### Legacy repository _(unmaintained or untested)_

For an unmaintained or untested repository include the configuration (will disable automerge and limit maximum PR). Add a safe guard that avoids too many pull request and disables auto merge.

```json title="renovate.json"
{
  "extends": [
    "github>w5s/renovate-config:safeLegacy"
  ]
}
```

Later, when the PR amount is lower and the application you should remove to `safeLegacy.json`

#### General purpose

For other kind of repository, libraries, monorepo, etc (dev dependencies, and all dependencies under `apps/`, will be pinned), use this configuration:

```json title="renovate.json"
{
  "extends": ["github>w5s/renovate-config:default"]
}
```

#### Monorepo with apps and libraries

By convention, deployable apps live in `apps/` and libraries in `packages/`. The `default` configuration includes the `pinApps` preset: every direct dependency under `apps/**` is pinned (exact versions), while libraries keep the default policy. The lock file already makes installs reproducible; pinning makes each direct upgrade a dedicated PR instead of riding along in lock file maintenance.

Renovate opens a "Pin dependencies" PR for any range already present in `apps/**`. To keep new dependencies exact, also set `save-exact=true` in `.npmrc`. `pinApps` can also be extended on its own: `github>w5s/renovate-config//preset/pinApps`.

> [Read the documentation](https://docs.renovatebot.com/configuration-options/) to improve your configuration.

## License

<!-- AUTO-GENERATED-CONTENT:START (PKG_JSON:template=[${license}][license-url] © ${author}) -->

[MIT][license-url] © Julien Polo <julien.polo@gmail.com>

<!-- AUTO-GENERATED-CONTENT:END -->

<!-- VARIABLES -->

<!-- AUTO-GENERATED-CONTENT:START (PKG_JSON:template=[package-version-svg]: https://img.shields.io/npm/v/${name}.svg?style=flat-square) -->
<!-- AUTO-GENERATED-CONTENT:END -->
<!-- AUTO-GENERATED-CONTENT:START (PKG_JSON:template=[package-url]: https://www.npmjs.com/package/${name}) -->
<!-- AUTO-GENERATED-CONTENT:END -->
<!-- AUTO-GENERATED-CONTENT:START (PKG_JSON:template=[license-image]: https://img.shields.io/badge/license-${license}-green.svg?style=flat-square) -->

[license-image]: https://img.shields.io/badge/license-MIT-green.svg?style=flat-square

<!-- AUTO-GENERATED-CONTENT:END -->

[license-url]: ../../LICENSE
