# Changelog

## [0.2.0](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/compare/v0.1.5...v0.2.0) (2026-12-31)


### ⚠ BREAKING CHANGES

* **deps:** requires rafalmasiarek/dashboard-kit ^7.0 and PHP ^8.3.

### Bug Fixes

* complete license metadata for BUSL-1.1 ([#12](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/issues/12)) ([d598bd5](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/commit/d598bd5bd242ed47bd334c684f373399687cfb9d))
* complete truncated sentence in MailTrackingAddon docblock ([#14](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/issues/14)) ([3cf732b](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/commit/3cf732b6749f4399a038280a02db91a5bab8c9c9))
* rename includes to footer_includes in README.yml ([#15](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/issues/15)) ([bf5b34e](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/commit/bf5b34e81c4b66f88df130682d30cdc0aeb67b93))
* render license_contact as a markdown link via license_footer ([#16](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/issues/16)) ([ee9de3e](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/commit/ee9de3ef86e1365c45f5e958c0d7a18186bea63c))


### Miscellaneous Chores

* **deps:** bump actions/checkout from 4 to 7 ([b15293f](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/commit/b15293fd644aa6cab996c2bc8552fb899ff809a4))
* **deps:** bump actions/checkout from 4 to 7 ([bd287f2](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/commit/bd287f2c8863ac64135f1d79d6b03eb1b791913f))
* **deps:** bump stefanzweifel/git-auto-commit-action from 5 to 7 ([8469016](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/commit/84690168c84e5451dc6de1de3fe73ce41c8a54dc))
* **deps:** bump stefanzweifel/git-auto-commit-action from 5 to 7 ([e8619d3](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/commit/e8619d34d8759b2dd3630fc7da4815f663ffa3c1))


### Build System

* **deps:** require dashboard-kit 7 and PHP 8.3 ([743106b](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/commit/743106b760e61bf9d32994e20ba4584d9326e0fb))

## [0.1.5](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/compare/v0.1.4...v0.1.5) (2026-11-02)


### Bug Fixes

* **mail-tracking:** register as a mail_sending hook listener instead of decorating MailerInterface ([320e888](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/commit/320e8884b4d7c8f0e6986f5e1b5fa98d5e641a9a))
* register as a mail_sending hook listener instead of decorating MailerInterface ([d89b1d3](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/commit/d89b1d39d500eb0811ed2eaec0ed960013d627f0))

## [0.1.4](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/compare/v0.1.3...v0.1.4) (2026-11-01)


### Miscellaneous Chores

* **deps:** accept any dashboard-kit &gt;=5.3, not just the current major ([#7](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/issues/7)) ([1405d6a](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/commit/1405d6a28dfaf124419dca5147c3ba9805babc41))

## [0.1.3](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/compare/v0.1.2...v0.1.3) (2026-10-06)


### Bug Fixes

* drop static from the pixel route closure ([#5](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/issues/5)) ([8cc7c61](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/commit/8cc7c615dba583bea57bbd1e88fbf5047f9e71f9))

## [0.1.2](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/compare/v0.1.1...v0.1.2) (2026-10-06)


### Features

* carry MailMessage::correlationId() through to mail_tracking rows ([#3](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/issues/3)) ([7a29898](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/commit/7a298985e61bdf5f0be89d280aa265744fc7a7d8))

## [0.1.1](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/compare/v0.1.0...v0.1.1) (2026-10-05)


### Features

* add open-tracking pixel addon for dashboard-kit mail ([#1](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/issues/1)) ([c7331ce](https://github.com/rafalmasiarek/php-dashboard-kit-addon-mail-tracking/commit/c7331cef6a7a200b0b00b8561e0fef67a910664b))
