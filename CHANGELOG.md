## {{ UNRELEASED_VERSION }} - [{{ UNRELEASED_DATE }}]({{ UNRELEASED_LINK }})

## v1.6.1 - [December 12, 2026](https://github.com/lando/mysql/releases/tag/v1.6.1)

* Fixed MySQL 8.4 startup failures by omitting `MYSQL_AUTHENTICATION_PLUGIN` when no authentication plugin is configured [#69](https://github.com/lando/mysql/issues/69) [#72](https://github.com/lando/mysql/issues/72)
* Updated bundled `lodash` from `4.17.21` to `4.17.23`

## v1.6.0 - [August 31, 2025](https://github.com/lando/mysql/releases/tag/v1.6.0)

* Switched images to [bitnamilegacy](https://github.com/bitnami/containers/issues/83267) namespace
* Updated `mysql:8.4` to `8.4.3`

## v1.5.0 - [January 6, 2025](https://github.com/lando/mysql/releases/tag/v1.5.0)

* Added support for MySQL 8.4
* Updated 8.0 to patch 40

## v1.4.4 - [December 7, 2024](https://github.com/lando/mysql/releases/tag/v1.4.4)

* Optimized for `midcore`

## v1.4.3 - [December 6, 2024](https://github.com/lando/mysql/releases/tag/v1.4.3)

* Updated the version index.md to get Docuverse page to build correctly.

## v1.4.2 - [December 4, 2024](https://github.com/lando/mysql/releases/tag/v1.4.2)

* Updated to [@lando/vitepress-theme-default-plus@v1.1.0-beta.24](https://github.com/lando/vitepress-theme-default-plus/releases/tag/v1.1.0-beta.24).

## v1.4.1 - [November 4, 2024](https://github.com/lando/mysql/releases/tag/v1.4.1)

* Updated to [@lando/vitepress-theme-default-plus@v1.1.0-beta.18](https://github.com/lando/vitepress-theme-default-plus/releases/tag/v1.1.0-beta.18).

## v1.4.0 - [October 25, 2024](https://github.com/lando/mysql/releases/tag/v1.4.0)

* Updated release process to generate an edge release when stable releases are created.

## v1.3.0 - [September 24, 2024](https://github.com/lando/mysql/releases/tag/v1.3.0)
  * Updated pinned versions to images with ARM releases. [#57](https://github.com/lando/mysql/issues/57)

## v1.2.0 - [March 11, 2024](https://github.com/lando/mysql/releases/tag/v1.2.0)
  * Updated to latest database services.

## v1.1.0 - [March 8, 2024](https://github.com/lando/mysql/releases/tag/v1.1.0)

### Fixes
* Allow empty password and other creds fields to pass healthcheck [lando/lamp#51](https://github.com/lando/lamp/issues/51)

## v1.0.0 - [December 7, 2023](https://github.com/lando/mysql/releases/tag/v1.0.0)

* Dialed fully for `lando update`

## v0.9.0 - [Oct 20, 2023](https://github.com/lando/mysql/releases/tag/v0.9.0)

* Added a new healthcheck that better assesses service readiness. [#33](https://github.com/lando/mysql/pull/33)
* Restructured to use builders/mysql.js.

## v0.8.0 - [July 3, 2023](https://github.com/lando/mysql/releases/tag/v0.8.0)

* Removed bundle-dependencies and version-bump-prompt from plugin.
* Updated package to use prepare-release-action.
* Updated documentation to reflect new release process.

## v0.7.0 - [December 12, 2022](https://github.com/lando/mysql/releases/tag/v0.7.0)

* Added bundle-dependencies to release process.
* Fixed bug in plugin dogfooding test.

## v0.5.1 - [April 21, 2022](https://github.com/lando/mysql/releases/tag/v0.5.1)

Lando is **free** and **open source** software that relies on contributions from developers like you! If you like Lando then help us spend more time making, updating and supporting it by [contributing](https://github.com/sponsors/lando).

* Clean up unused dependencies

## v0.5.0 - [November 9, 2021](https://github.com/lando/mysql/releases/tag/v0.5.0)

Lando is **free** and **open source** software that relies on contributions from developers like you! If you like Lando then help us spend more time making, updating and supporting it by [contributing](https://github.com/sponsors/lando).

* Initial Release
