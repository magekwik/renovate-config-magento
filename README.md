# Renovate preset for Magento 2

Renovate treats every new release as safe. A Magento store only works inside Adobe's compatibility matrix, so a bot that bumps one `magento/*` module, or moves MariaDB from 10.6 to 11.x, opens pull requests that break the store.

This preset stops that:

- **Magento and Mage-OS packages** (`magento/**`, `mage-os/**`) get no Renovate pull requests. Upgrade Magento as a whole, on purpose, with Adobe's release notes in hand.
- **PHP, MariaDB, MySQL, Percona, OpenSearch, Elasticsearch, Redis, Valkey, RabbitMQ, Varnish and Composer images** get patch updates only. Minor and major versions move with the Magento upgrade, because each Magento release supports specific versions of them.

Everything else (other Composer packages, npm, GitHub Actions, other images) keeps your normal Renovate behaviour.

## Use

In `renovate.json`:

```json
{
  "extends": ["config:recommended", "github>magekwik/renovate-config-magento"]
}
```

To pin a release:

```json
{
  "extends": ["config:recommended", "github>magekwik/renovate-config-magento#v1.0.0"]
}
```

## Check what Renovate allows

[Magekwik FitCheck](https://github.com/magekwik/fitcheck) checks every pull request against Adobe's compatibility matrix and blocks the ones that would break the store. Its check MK010 points here when a Renovate config has no Magento rules.

Dependabot has no shared presets. Copy the ignore rules from [`presets/dependabot/magento.yml`](https://github.com/magekwik/fitcheck/blob/main/presets/dependabot/magento.yml) in the FitCheck repository instead.

## Licence

MIT. See [LICENSE](LICENSE).
